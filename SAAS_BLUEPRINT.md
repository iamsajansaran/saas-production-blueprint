# SaaS Blueprint — Complete Production Patterns Reference

> This file captures every hard-learned decision from building production SaaS systems —
> patterns that take 3-5 years to discover through experience, condensed into Day 1 knowledge.
> Copy this into any new project as part of CLAUDE.md. Claude Code reads it and applies
> these patterns automatically.

## HOW TO USE THIS

Add this to any project's `CLAUDE.md`:
```
Read and follow SAAS_BLUEPRINT.md for all architectural decisions.
```

When someone says "Build me a [X] SaaS", Claude Code will automatically apply every pattern
below — covering database architecture, security, billing, frontend, DevOps, legal,
scaling, and everything in between.

---

## 1. DATABASE ARCHITECTURE

### Multi-Tenancy (Non-Negotiable)
```sql
-- EVERY tenant-scoped table gets this:
company_id UUID NOT NULL REFERENCES companies(id),

-- RLS policy on EVERY table:
ALTER TABLE table_name ENABLE ROW LEVEL SECURITY;
ALTER TABLE table_name FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON table_name
  FOR ALL USING (company_id = current_setting('app.current_company_id')::uuid);
```
- Never trust application-level filtering alone
- RLS is the safety net that catches bugs
- Test: a query without company_id filter MUST return 0 rows

### Query Conventions
- **Always** parameterized: `WHERE company_id = $1 AND user_id = $2`
- **Never** string interpolation: `` `WHERE id = ${id}` `` — SQL injection
- Use `SELECT *` for plans/features tables (columns change often)
- Use explicit columns for everything else

### Timestamps & Soft Deletes
```sql
created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
deleted_at TIMESTAMPTZ  -- only on business-critical tables (users, invoices, companies)
```

### JSONB Usage
- **Use for:** settings, brand_config, metadata, feature_flags (shape varies per tenant)
- **Don't use for:** business data that needs filtering (status, amount, dates)
- **Always** add GIN index: `CREATE INDEX idx_table_settings ON table USING GIN (settings)`

### Naming
- Tables: `snake_case`, plural (`users`, `companies`, `invoices`)
- Columns: `snake_case` (`created_at`, `company_id`)
- Foreign keys: `referenced_table_singular_id` (`company_id`, `user_id`)
- Booleans: `is_*` or `has_*` (`is_active`, `has_payment`)
- Money: `DECIMAL(12,2)` always (never float)

### N+1 Query Prevention
```sql
-- BAD (N+1 queries — 101 queries for 100 invoices):
-- const invoices = await db.query('SELECT * FROM invoices WHERE company_id = $1');
-- for (const inv of invoices) {
--   inv.customer = await db.query('SELECT * FROM customers WHERE id = $1', [inv.customer_id]);
-- }

-- GOOD (2 queries total — batch loading):
-- const invoices = await db.query('SELECT * FROM invoices WHERE company_id = $1');
-- const customerIds = invoices.map(i => i.customer_id);
-- const customers = await db.query('SELECT * FROM customers WHERE id = ANY($1)', [customerIds]);

-- BEST (1 query with JOIN):
SELECT i.*, c.name as customer_name, c.email as customer_email
FROM invoices i
LEFT JOIN customers c ON c.id = i.customer_id
WHERE i.company_id = $1
ORDER BY i.created_at DESC
LIMIT 25;
```

Rule: Every list page query should be 1-2 queries max, never N+1.

### Connection Pooling (Critical at Scale)
```
WITHOUT pooling: Each request opens new DB connection (slow, hits limit)
WITH pooling:    Pool of 20 connections shared across all requests

PostgreSQL max_connections = 100 (default)
Your app pool size = 20 (leave room for admin, migrations, monitoring)

For serverless (Vercel, Lambda):
  Use PgBouncer or Supabase connection pooler
  Serverless creates hundreds of connections without pooling
```

### Pagination (Never Use OFFSET for Large Tables)
```sql
-- BAD (slow on large tables — scans and discards rows):
SELECT * FROM invoices ORDER BY created_at DESC OFFSET 10000 LIMIT 25;

-- GOOD (cursor-based — instant on any table size):
SELECT * FROM invoices
WHERE created_at < $1  -- cursor: last item's created_at
ORDER BY created_at DESC
LIMIT 25;
```

### Partial Indexes (Save Space, Speed Up Queries)
```sql
-- Only index non-deleted rows (most queries filter deleted)
CREATE INDEX idx_users_active ON users(email) WHERE deleted_at IS NULL;

-- Only index pending jobs (completed jobs rarely queried)
CREATE INDEX idx_jobs_pending ON job_queue(scheduled_for) WHERE status = 'pending';

-- Only index active subscriptions
CREATE INDEX idx_subs_active ON subscriptions(company_id) WHERE status = 'active';
```

### Zero-Downtime Database Migrations

**The problem:** The naive approach — ALTER TABLE, deploy new code — will lock the table for minutes on large datasets. At 100k rows this causes timeouts. At 10M rows it takes down production.

**Always use Expand/Contract:**

```
Phase 1 — EXPAND (backward-compatible change):
  Add new column as nullable (never NOT NULL + no default on large table)
  New code writes to both old and new column
  Old code still reads old column → zero downtime

Phase 2 — BACKFILL (background job):
  UPDATE table SET new_col = derive(old_col) WHERE new_col IS NULL LIMIT 1000;
  Run in batches of 1000 with 50ms sleep between batches
  Never UPDATE all rows in one transaction — it locks the table

Phase 3 — SWITCH (after backfill is 100% complete):
  New code reads from new column only
  Validate: SELECT COUNT(*) WHERE new_col IS NULL = 0

Phase 4 — CONTRACT (cleanup):
  Drop old column (safe now, nothing reads it)
  Add NOT NULL constraint if needed
```

**Concrete rules:**
- NEVER: `ALTER TABLE ADD COLUMN status VARCHAR NOT NULL DEFAULT 'active'` on a large table (rewrites every row)
- ALWAYS: `ALTER TABLE ADD COLUMN status VARCHAR` (nullable, then backfill, then constrain)
- NEVER: `CREATE INDEX name ON table(column)` on production (blocks all writes for minutes)
- ALWAYS: `CREATE INDEX CONCURRENTLY name ON table(column)` (non-blocking, takes longer)
- NEVER rename a column directly — add new, backfill, switch, drop old
- ALWAYS wrap multi-statement migrations in a transaction, EXCEPT for `CREATE INDEX CONCURRENTLY` (cannot run inside a transaction)

**Migration file conventions:**
```
migrations/
  001_create_users.sql          ← initial schema
  002_add_company_id.sql        ← additive only
  003_backfill_status.sql       ← backfill script (runs as job, not migration)
  004_constrain_status.sql      ← add NOT NULL after backfill
```

Every migration file must be:
1. Idempotent (`CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`)
2. Reversible (include `-- ROLLBACK:` comment with the undo steps)
3. Tested on a production-size data copy before applying

### Data Archiving

```sql
-- Hot table: last 90 days of audit logs
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY,
  company_id UUID NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  -- ... fields
);

-- Archive table: identical structure + when archived
CREATE TABLE audit_logs_archive (
  LIKE audit_logs INCLUDING ALL,
  archived_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Monthly archiving job:
INSERT INTO audit_logs_archive
  SELECT *, NOW() AS archived_at
  FROM audit_logs
  WHERE created_at < NOW() - INTERVAL '90 days';

DELETE FROM audit_logs
  WHERE created_at < NOW() - INTERVAL '90 days';
```

**For even larger scale — PostgreSQL table partitioning:**
```sql
CREATE TABLE audit_logs (
  id UUID NOT NULL,
  company_id UUID NOT NULL,
  created_at TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_logs_2024_q1 PARTITION OF audit_logs
  FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

-- Drop entire partition (instant) instead of DELETE (slow):
DROP TABLE audit_logs_2024_q1;
```

**What to archive vs delete:**
- Archive: audit logs (compliance, may need for disputes)
- Archive: old invoices (legal requirement, 7 years in most jurisdictions)
- Archive: completed job queue entries (debug value for 30 days)
- Delete permanently: expired sessions, expired OTPs, temp upload files, expired idempotency keys

### Seed Data for Development

```typescript
// seed.ts — runs: npx tsx seed.ts

async function seed() {
  // 1. Plans (your pricing tiers)
  const plans = await createPlans([
    { name: 'Starter', price: 999, features: {...} },
    { name: 'Professional', price: 4999, features: {...} },
    { name: 'Enterprise', price: 14999, features: {...} },
  ]);

  // 2. Two test companies (different plans)
  const acme = await createCompany({
    name: 'Acme Corp',
    plan: plans.professional,
    status: 'active',
  });

  const beta = await createCompany({
    name: 'Beta Ltd',
    plan: plans.starter,
    status: 'trialing',
    trial_ends_at: new Date(Date.now() + 7 * 86400 * 1000),
  });

  // 3. Users with different roles (for testing RBAC)
  await createUser({ company: acme, email: 'admin@acme.test', role: 'admin' });
  await createUser({ company: acme, email: 'member@acme.test', role: 'member' });
  await createUser({ company: beta, email: 'admin@beta.test', role: 'admin' });

  // 4. Sample business data
  await createSampleData(acme, { count: 50 });

  // 5. Super admin account
  await createSuperAdmin({ email: 'superadmin@localhost', password: 'dev-only-password' });
}
```

**Rules for seed data:**
- Use `@test` or `@localhost` email domains — never real email domains
- Use `faker.js` or similar for realistic names, addresses, amounts
- Make it idempotent (`upsert` not `insert`) — safe to re-run
- Separate seed from migrations — migrations run in production, seeds never do
- Document all test passwords in `README.md`

---

## 2. FEATURE GATING & ACCESS CONTROL

### 3-Layer Protection (Prevents All Feature Bypass)

```
Layer 1 — SIDEBAR HIDE
  If company doesn't have feature → don't show menu item
  Prevents confusion

Layer 2 — UPGRADE PROMPT
  If user navigates to feature URL → show custom styled modal
  "This feature requires Pro plan. Upgrade now."
  NEVER use browser native confirm() or alert()

Layer 3 — API 403
  If API endpoint called without feature → return 403 Forbidden
  { error: "UPGRADE_REQUIRED", feature: "export_pdf", required_plan: "Pro" }
  This catches direct API calls, token hijacking, URL sharing
```

### Plan vs Addon Check
```
Is it a PLAN feature? (included in subscription tier)
  → Check: plans table columns (custom_fields, white_label, api_access, etc.)
  → Query: SELECT feature_column FROM plans WHERE id = company.plan_id

Is it an ADDON? (purchased separately, any plan can buy)
  → Check: company_addons table
  → Query: SELECT * FROM company_addons WHERE company_id = $1 AND addon_type = 'warranty'

NEVER check addon features in plans table. They are separate concerns.
```

### Audit Logging (Who Did What When)

```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  user_id UUID,                           -- null for system actions
  action VARCHAR(100) NOT NULL,           -- 'user.created', 'invoice.deleted', 'settings.updated'
  resource_type VARCHAR(50) NOT NULL,     -- 'user', 'invoice', 'company'
  resource_id UUID,

  -- What changed
  old_values JSONB,                       -- previous state
  new_values JSONB,                       -- new state (diff only, not full object)

  -- Context
  ip_address INET,
  user_agent TEXT,
  request_id VARCHAR(100),               -- correlate with request logs

  -- Immutable — no updated_at, no soft delete
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partition by month for performance (audit logs grow fast)
CREATE INDEX idx_audit_company_created ON audit_logs(company_id, created_at DESC);
CREATE INDEX idx_audit_resource ON audit_logs(resource_type, resource_id);
CREATE INDEX idx_audit_user ON audit_logs(user_id, created_at DESC);
```

**What to audit:**
```
ALWAYS audit:
  - User login/logout (security)
  - User created/deleted/role changed (compliance)
  - Billing changes (subscription, payment method)
  - Settings changes (company settings, security settings)
  - Data export (who exported what)
  - Permission changes (role assignments)
  - API key created/revoked

NEVER audit:
  - GET requests (too noisy, use request logs instead)
  - Internal system operations (use structured logging)
  - Sensitive data in full (hash PII, don't log passwords)
```

---

## 3. PAYMENT & BILLING

### Razorpay (Not Stripe) for India
- India requires: UPI, netbanking, wallets, cards — Razorpay handles all
- Stripe doesn't support UPI natively
- Webhook verification: `razorpay.webhooks.verify(signature, body, secret)`

### Indian Billing Rules
```
Currency:     INR (always)
Tax:          GST 18% (mandatory)
Fiscal Year:  April 1 — March 31 (NOT calendar year)
Invoice:      Must show: subtotal + GST amount + total
GSTIN:        Company GST number on invoice header
```

### Pricing Tier Structure (India)
```
Starter:      ₹999-2,999/month  (small teams, 5-25 users)
Professional: ₹4,999-9,999/month (growing teams, 25-100 users)
Enterprise:   ₹14,999-29,999/month (large orgs, 100+ users, custom)
```
Always show monthly price. Annual discount = 2 months free.

---

## 4. AUTHENTICATION & SECURITY

### Token Strategy
```
Access Token:  JWT, 15 min expiry, stored in memory (not localStorage)
Refresh Token: 7 days, httpOnly cookie (SameSite=Strict)
JWT Payload:   { sub: user_id, org_id: company_id, role, iat, exp, jti }
Revocation:    Increment token_version column on user table
Password:      bcrypt, cost factor 12 (never plaintext, never MD5/SHA)
```

### Auth Method Selection
```
India B2C:     email-password + OTP-SMS (MSG91) + OTP-WhatsApp (Gupshup)
India B2B:     email-password + Google OAuth + SAML (enterprise tier)
Global B2C:    email-password + Google OAuth + magic-link
Global B2B:    email-password + Google OAuth + SAML
Developer:     email-password + GitHub OAuth + API keys
Mobile-first:  OTP-SMS primary + email-password fallback
```

### Rate Limiting (Don't Stub It)
```
Auth endpoints:  5 requests/minute per IP
API endpoints:   100 requests/minute per user
File uploads:    5 requests/minute per user
```

**Lesson from production:** A stub rate limiter that returns `allowed: true` shipped to production. Implement real limits or fail closed (deny by default).

### Security Headers (5 Minutes, Prevents 50% of Attacks)
```typescript
// Add to EVERY response:
const securityHeaders = {
  // Prevent XSS
  'Content-Security-Policy': "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'",
  'X-Content-Type-Options': 'nosniff',
  'X-XSS-Protection': '0',  // disabled in favor of CSP

  // Prevent clickjacking
  'X-Frame-Options': 'DENY',

  // Force HTTPS
  'Strict-Transport-Security': 'max-age=31536000; includeSubDomains; preload',

  // Prevent information leakage
  'X-Powered-By': '',  // remove "Express" header
  'Referrer-Policy': 'strict-origin-when-cross-origin',

  // Permissions
  'Permissions-Policy': 'camera=(), microphone=(), geolocation=()',
};
```

### API Key Management
```sql
CREATE TABLE api_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  created_by UUID NOT NULL REFERENCES users(id),
  name VARCHAR(100) NOT NULL,           -- "Production Integration", "Zapier"
  key_prefix VARCHAR(10) NOT NULL,      -- "sk_live_" — shown in UI for identification
  key_hash VARCHAR(64) NOT NULL UNIQUE, -- SHA256 hash of the full key (never store plaintext)
  scopes TEXT[] NOT NULL,               -- ['invoices:read', 'customers:write']
  last_used_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ,               -- optional expiry
  revoked_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_api_keys_hash ON api_keys(key_hash);
CREATE INDEX idx_api_keys_company ON api_keys(company_id) WHERE revoked_at IS NULL;
```

```typescript
// Generate a new API key:
function generateApiKey(): { key: string, hash: string, prefix: string } {
  const randomBytes = crypto.randomBytes(32).toString('hex');
  const key = `sk_live_${randomBytes}`;  // full key, shown once
  const hash = crypto.createHash('sha256').update(key).digest('hex');
  return { key, hash, prefix: 'sk_live_' };
}

// Validate incoming API key:
async function validateApiKey(rawKey: string) {
  const hash = crypto.createHash('sha256').update(rawKey).digest('hex');
  const apiKey = await db.query(`
    SELECT ak.*, c.id as company_id
    FROM api_keys ak
    JOIN companies c ON c.id = ak.company_id
    WHERE ak.key_hash = $1
      AND ak.revoked_at IS NULL
      AND (ak.expires_at IS NULL OR ak.expires_at > NOW())
  `, [hash]);

  if (!apiKey.rows[0]) throw new UnauthorizedError('Invalid API key');

  // Update last_used_at (async, don't block the request):
  db.query('UPDATE api_keys SET last_used_at = NOW() WHERE id = $1', [apiKey.rows[0].id]);

  return apiKey.rows[0];
}
```

**API key scopes — use fine-grained permissions:**
```
invoices:read      → GET /api/v1/invoices
invoices:write     → POST/PUT/DELETE /api/v1/invoices
customers:read     → GET /api/v1/customers
customers:write    → POST/PUT/DELETE /api/v1/customers
webhooks:manage    → POST/DELETE /api/v1/webhooks
reports:read       → GET /api/v1/reports
admin:all          → Full access (only for owner-generated keys)
```

---

## 5. API DESIGN PATTERNS

### Endpoint Convention
```
GET    /api/v1/resources          → List (with pagination, filtering)
POST   /api/v1/resources          → Create
GET    /api/v1/resources/:id      → Read single
PUT    /api/v1/resources/:id      → Update
DELETE /api/v1/resources/:id      → Soft delete
POST   /api/v1/resources/:id/send → Domain action (not CRUD)
```

### Every Endpoint Must Have
1. Method + Path
2. Auth required (yes/no)
3. Roles allowed (super_admin, admin, team_lead, user)
4. Request body with field types + required/optional
5. Response body with field types
6. Rate limit (if different from default)
7. Plan gating (if feature-gated)

### Error Response Format
```json
{
  "error": "UPGRADE_REQUIRED",
  "message": "Export PDF requires Professional plan",
  "details": {
    "feature": "export_pdf",
    "current_plan": "Starter",
    "required_plan": "Professional"
  }
}
```

### Middleware Order
1. Request ID injection
2. Request logging
3. CORS
4. Body parsing
5. Auth (JWT validation)
6. Tenant context (set company_id)
7. Authorization (role check)
8. Rate limiting
9. Input validation (Zod)
10. Route handler
11. Error handler
12. Response logging

### API Versioning Strategy
```
URL versioning (most common, clearest):
  /api/v1/invoices   → stable, committed to backward compatibility
  /api/v2/invoices   → new version with breaking changes

Rules:
  - v1 endpoints are frozen: you can ADD fields but not remove or rename
  - Removing or renaming = new major version
  - Deprecate before removing: add "Deprecated" header + email customers
  - Support deprecated version for minimum 6 months
  - Sunset policy: clearly document "v1 will be removed on [date]"
```

### Per-API-Key Rate Limiting
```typescript
// Redis-based rate limiting per API key:
async function checkApiKeyRateLimit(keyId: string, plan: string) {
  const limits = {
    starter:      { requests: 100,   window: 60 },   // 100 req/minute
    professional: { requests: 1000,  window: 60 },   // 1000 req/minute
    enterprise:   { requests: 10000, window: 60 },   // 10000 req/minute
  };

  const limit = limits[plan];
  const key = `ratelimit:apikey:${keyId}`;

  const current = await redis.incr(key);
  if (current === 1) await redis.expire(key, limit.window);

  if (current > limit.requests) {
    const ttl = await redis.ttl(key);
    throw new RateLimitError({
      limit: limit.requests,
      remaining: 0,
      reset: Date.now() + ttl * 1000,
    });
  }

  // Return headers to include in every API response:
  return {
    'X-RateLimit-Limit': limit.requests,
    'X-RateLimit-Remaining': Math.max(0, limit.requests - current),
    'X-RateLimit-Reset': Date.now() + (await redis.ttl(key)) * 1000,
  };
}
```

### API Documentation Tooling
```
OpenAPI/Swagger specification:
  - Write as code (openapi.yaml in your repo)
  - Auto-generate from TypeScript types where possible
  - Publish using Swagger UI or Redocly

Recommended tooling:
  - zod-to-openapi: generates OpenAPI schema from your Zod validators
  - Scalar: beautiful API docs UI (free, self-hosted)

Minimum documentation per endpoint:
  - Description: what does this endpoint do?
  - Authentication: required, what type (API key, JWT)?
  - Request: all parameters with type, required/optional, example value
  - Response: all fields with type and description
  - Error codes: what errors can this return and what do they mean?
  - Rate limits: if different from default
  - Example: a complete curl command that works
```

---

## 6. USER INTERFACE PATTERNS

### Theme Strategy
```
Admin Panel:       Gray theme (professional, neutral, dense)
Company Dashboard: Brand color theme (pull from company.brand_settings JSONB)
Marketing/Public:  Fixed brand colors
```

### Brand Colors: Never Hardcode
```typescript
// WRONG:
<Button color="#3B82F6">Submit</Button>

// RIGHT:
const { primary_color } = company.brand_settings;
<Button color={primary_color}>Submit</Button>
```
Pull colors, emails, phone numbers from `companies.brand_settings` JSONB.

### Modal Convention
- **Never** use `window.confirm()`, `window.alert()`, or `window.prompt()`
- **Always** use custom styled modal components
- Modals must match brand theme
- Include: title, message, primary action, secondary action, close button

### File Naming
- Use version increments: `export-v1.ts`, `export-v2.ts`, `export-v3.ts`
- Never overwrite same filename
- Import only the latest version

### Skeleton Screens (Not Spinners)

Skeleton screens feel 40% faster in user perception studies because the layout is already visible and the brain processes structure before content.

```typescript
// components/InvoiceListSkeleton.tsx
export function InvoiceListSkeleton() {
  return (
    <div className="space-y-3">
      {Array.from({ length: 8 }).map((_, i) => (
        <div key={i} className="invoice-row skeleton-row">
          <div className="skeleton-block w-32 h-4" />    {/* Invoice # */}
          <div className="skeleton-block w-48 h-4" />    {/* Customer name */}
          <div className="skeleton-block w-20 h-4" />    {/* Amount */}
          <div className="skeleton-block w-16 h-6 rounded-full" />  {/* Status badge */}
          <div className="skeleton-block w-24 h-4" />    {/* Date */}
        </div>
      ))}
    </div>
  );
}
```

```css
/* CSS (add to globals.css): */
.skeleton-block {
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 4px;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

**Skeleton rules:**
- Skeleton should match the shape and count of the real content
- Animate with shimmer (not pulse)
- Don't use skeletons for < 200ms loads (causes flash) — add a 200ms delay before showing
- Tables: show 6-8 skeleton rows, not 0

### Optimistic UI Updates

```typescript
const queryClient = useQueryClient();

const archiveInvoice = useMutation({
  mutationFn: (invoiceId: string) =>
    api.patch(`/invoices/${invoiceId}`, { status: 'archived' }),

  // STEP 1: Update cache immediately (before server responds)
  onMutate: async (invoiceId) => {
    await queryClient.cancelQueries({ queryKey: ['invoices'] });
    const previousInvoices = queryClient.getQueryData(['invoices']);

    queryClient.setQueryData(['invoices'], (old: Invoice[]) =>
      old.filter(inv => inv.id !== invoiceId)
    );

    return { previousInvoices };
  },

  // STEP 2: If server succeeds, do nothing (cache is already correct)
  onSuccess: () => {
    toast.success('Invoice archived');
  },

  // STEP 3: If server fails, roll back to snapshot
  onError: (error, invoiceId, context) => {
    queryClient.setQueryData(['invoices'], context?.previousInvoices);
    toast.error('Failed to archive invoice. Please try again.');
  },

  // STEP 4: Always refetch to ensure cache matches server
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['invoices'] });
  },
});
```

**Where optimistic UI is worth it:** List operations (archive, delete, status changes), toggle switches, starring/bookmarking.

**Where optimistic UI is NOT worth it:** Payment actions, creating new records (you don't know the new ID), file uploads, any action with complex server-side logic.

### Code Splitting and Lazy Loading
```typescript
// ROUTE-LEVEL splitting (automatic in Next.js App Router)
// app/dashboard/page.tsx    → chunk: dashboard
// app/admin/page.tsx        → chunk: admin (only admins load this)

// COMPONENT-LEVEL splitting (for heavy components):
import dynamic from 'next/dynamic';

const RevenueChart = dynamic(() => import('@/components/RevenueChart'), {
  loading: () => <ChartSkeleton />,
  ssr: false,  // chart libraries often break SSR
});

const ExportModal = dynamic(() => import('@/components/ExportModal'), {
  loading: () => null,
});

const RichTextEditor = dynamic(() => import('@/components/Editor'), {
  loading: () => <EditorSkeleton />,
});
```

**Bundle analysis — run this monthly:**
```bash
ANALYZE=true next build
```

### Form Persistence (Don't Lose User's Work)
```typescript
// hooks/usePersistedForm.ts
export function usePersistedForm<T>(key: string, defaultValues: T) {
  const methods = useForm<T>({
    defaultValues: () => {
      try {
        const saved = localStorage.getItem(`form_draft_${key}`);
        if (saved) {
          const { data, savedAt } = JSON.parse(saved);
          const ageMinutes = (Date.now() - savedAt) / 60000;
          if (ageMinutes < 60) return { ...defaultValues, ...data };
        }
      } catch {}
      return defaultValues;
    },
  });

  // Auto-save every 3 seconds while user is typing
  useEffect(() => {
    const subscription = methods.watch((data) => {
      localStorage.setItem(`form_draft_${key}`, JSON.stringify({
        data,
        savedAt: Date.now(),
      }));
    });
    return () => subscription.unsubscribe();
  }, [methods.watch]);

  const clearDraft = () => localStorage.removeItem(`form_draft_${key}`);

  return { ...methods, clearDraft };
}

// Usage:
const { register, handleSubmit, clearDraft } = usePersistedForm('new-invoice', defaultValues);

const onSubmit = async (data) => {
  await createInvoice(data);
  clearDraft(); // only clear after successful save
};
```

**Show the user their draft was restored:**
```typescript
{draftRestored && (
  <div className="draft-banner">
    Draft restored from your last session.
    <button onClick={() => { clearDraft(); reset(defaultValues); }}>
      Start fresh instead
    </button>
  </div>
)}
```

**Use for:** Multi-step forms, long forms (more than 5 fields), any form that takes more than 2 minutes to fill. **Not for:** login/password forms (security risk), search forms.

### Offline Support and Network Resilience

```typescript
// hooks/useNetworkStatus.ts
export function useNetworkStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  return isOnline;
}

// React Query global retry config:
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,
      gcTime: 30 * 60 * 1000,
      retry: 3,
      retryDelay: attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30000),
    },
    mutations: {
      retry: 1,
    },
  },
});
```

### In-App Help System
```
CONTEXTUAL TOOLTIPS:
  - (?) icon next to complex fields
  - On hover: explains what the field does, with example
  - Link to full documentation article

EMPTY STATES WITH GUIDANCE:
  Instead of: blank white screen
  Show: illustration + "You haven't created any invoices yet"
         + "Create your first invoice" button
         + "Watch how it works" link (2-min video)

COMMAND PALETTE (⌘K):
  - Power user feature
  - Search for any action, page, or help article
  - Navigate anywhere without using the mouse

IN-APP WALKTHROUGH (first session only):
  - Product tour for new users (Shepherd.js or Driver.js)
  - Highlights key UI elements in sequence
  - Can be skipped and re-launched from Help menu
  - Maximum 5 steps — users abandon long tours
```

---

## 7. SUBSCRIPTION LIFECYCLE

Most teams build: "user pays → gets access". Reality is a 12-state machine:

```
                    ┌─────────────┐
                    │   TRIAL     │ (7-14 days, full access)
                    └──────┬──────┘
                           │ trial expires
                    ┌──────▼──────┐
              ┌─────│  TRIAL_ENDED │ (show upgrade wall)
              │     └──────┬──────┘
              │            │ pays
              │     ┌──────▼──────┐
              │     │   ACTIVE    │ (normal usage)
              │     └──┬───┬───┬──┘
              │        │   │   │
              │  renew │   │   │ cancel
              │  fails │   │   │
              │  ┌─────▼┐  │  ┌▼──────────┐
              │  │PAST_  │  │  │CANCEL_    │
              │  │DUE    │  │  │SCHEDULED  │ (access until period end)
              │  └──┬────┘  │  └─────┬─────┘
              │     │       │        │ period ends
              │     │ 3 days│  ┌─────▼─────┐
              │     │       │  │ CANCELLED  │ (no access, data kept 90 days)
              │  ┌──▼────┐  │  └─────┬─────┘
              │  │DUNNING │  │        │ 90 days
              │  │(retry  │  │  ┌─────▼─────┐
              │  │payment)│  │  │  CHURNED   │ (data archived)
              │  └──┬─────┘  │  └───────────┘
              │     │        │
              │     │ all    │ upgrade
              │     │ retries│
              │     │ fail   │ ┌──────────┐
              │  ┌──▼─────┐  └─►UPGRADING │→ back to ACTIVE
              │  │SUSPENDED│    └──────────┘
              │  └─────────┘
              │
              └──→ (user never pays → data deleted after 30 days)
```

### Dunning (Failed Payment Recovery)
```
Day 0:  Payment fails → send email "Update your card"
Day 3:  Retry payment automatically
Day 5:  Second email "Your account will be suspended"
Day 7:  Retry payment, downgrade to free tier if fails
Day 14: Final email "Last chance to update payment"
Day 14: Suspend account (read-only access)
Day 30: Cancel subscription, start data retention countdown
```
This recovers 15-30% of failed payments. Without it, you lose that revenue silently.

### Grace Period and Downgrade Logic
- User cancels → keep access until billing period ends
- Don't cut off immediately (angers users, causes chargebacks)
- Show countdown: "Your Pro plan ends in 12 days"
- User on Pro (100 users) downgrades to Starter (25 users) with 80 users → Block new user creation, don't delete existing. Show warning.

### Database Schema for Subscriptions
```sql
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY,
  company_id UUID NOT NULL REFERENCES companies(id),
  plan_id UUID NOT NULL REFERENCES plans(id),
  status subscription_status NOT NULL DEFAULT 'trialing',

  trial_start TIMESTAMPTZ,
  trial_end TIMESTAMPTZ,
  current_period_start TIMESTAMPTZ NOT NULL,
  current_period_end TIMESTAMPTZ NOT NULL,
  cancel_at_period_end BOOLEAN NOT NULL DEFAULT false,
  cancelled_at TIMESTAMPTZ,

  -- Payment tracking
  payment_method_id VARCHAR(255),
  last_payment_at TIMESTAMPTZ,
  last_payment_failed_at TIMESTAMPTZ,
  dunning_attempts INTEGER NOT NULL DEFAULT 0,
  max_dunning_attempts INTEGER NOT NULL DEFAULT 4,

  -- Razorpay specific
  razorpay_subscription_id VARCHAR(255),
  razorpay_customer_id VARCHAR(255),

  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TYPE subscription_status AS ENUM (
  'trialing', 'active', 'past_due', 'dunning',
  'suspended', 'cancel_scheduled', 'cancelled', 'churned'
);
```

### Invitation Flow
```sql
CREATE TABLE invitations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  invited_by UUID NOT NULL REFERENCES users(id),
  email VARCHAR(255) NOT NULL,
  role user_role NOT NULL DEFAULT 'member',
  token VARCHAR(255) NOT NULL UNIQUE,
  status invitation_status NOT NULL DEFAULT 'pending',
  accepted_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TYPE invitation_status AS ENUM ('pending', 'accepted', 'expired', 'revoked');
```

**The correct invitation flow:**
```
Admin invites user@email.com with role "team_lead"
    ↓
System creates: invitation record (token, email, role, expires_in_7_days)
    ↓
Email sent: "You've been invited to [Company] on [Product]"
    ↓
User clicks link → /invite/accept?token=xxx
    ↓
If user has account → link to company
If new user → signup form (pre-filled email, skip company creation)
    ↓
User lands in dashboard with correct role
```

### First-Time User Onboarding
```
Session 1: Show guided tooltips (point to key features)
Session 2: Show "Did you know?" tips
Session 3: Show "Explore these features" suggestions
Session 4+: No more prompts (user is onboarded)

Track: users.onboarding_step (0-4), users.onboarding_completed_at
```

**Onboarding wizard (3-5 steps, not 10):**
```
Step 1: Company name + logo
Step 2: Invite 2-3 team members (email)
Step 3: Connect first integration (if applicable)
Step 4: Create first [core object] (invoice, project, etc.)
  ↓
Dashboard (with guided tour for first 3 sessions)
```

---

## 8. IDEMPOTENCY & DATA SAFETY

### The Problem
User clicks "Pay" → network timeout → they click again → charged twice.

### The Solution
```
Client generates: idempotency_key = UUID before request
Server checks:    Does this key exist in idempotency_keys table?
  YES → return cached response (don't process again)
  NO  → process request, store key + response, return response
```

### Implementation
```sql
CREATE TABLE idempotency_keys (
  key VARCHAR(255) PRIMARY KEY,
  company_id UUID NOT NULL,
  endpoint VARCHAR(255) NOT NULL,
  request_hash VARCHAR(64) NOT NULL,  -- SHA256 of request body
  response_status INTEGER NOT NULL,
  response_body JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at TIMESTAMPTZ NOT NULL DEFAULT NOW() + INTERVAL '24 hours'
);

-- Auto-cleanup expired keys
CREATE INDEX idx_idempotency_expires ON idempotency_keys(expires_at);
```

### Client-Side
```typescript
// Generate key BEFORE the request, store it
const idempotencyKey = crypto.randomUUID();
localStorage.setItem('pending_payment_key', idempotencyKey);

const response = await fetch('/api/v1/payments', {
  method: 'POST',
  headers: {
    'Idempotency-Key': idempotencyKey,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ amount: 9999, plan_id: '...' }),
});

// Only clear after confirmed success
if (response.ok) localStorage.removeItem('pending_payment_key');
```

**Where to use:**
- **Always:** Payment processing, invoice creation, user creation
- **Usually:** Any POST that creates business data
- **Never:** GET requests (naturally idempotent)

---

## 9. BACKGROUND JOBS & QUEUES

### Priority Tiers
```
CRITICAL (run immediately):
  - Send OTP SMS/email (max 5 second delay)
  - Payment webhook processing
  - Password reset email
  - Invitation email

IMPORTANT (run within minutes):
  - Generate PDF invoice/report
  - Send notification emails (welcome, weekly digest)
  - Process file uploads (resize images, scan viruses)
  - Sync data with external services

SCHEDULED (run on cron):
  - Daily: dunning retry (failed payments)
  - Daily: trial expiration check
  - Daily: usage limit reset (if daily limits)
  - Weekly: analytics aggregation
  - Monthly: invoice generation
  - Monthly: usage report emails
```

### Job Processing Patterns
```
1. RETRY WITH BACKOFF
   Attempt 1: immediately
   Attempt 2: after 1 minute
   Attempt 3: after 5 minutes
   Attempt 4: after 30 minutes
   Attempt 5: after 2 hours
   Then: move to dead letter queue, alert admin

2. DEAD LETTER QUEUE
   Jobs that fail all retries go here
   Admin dashboard shows: job type, error, payload, failed_at
   Admin can: retry manually, delete, or investigate

3. IDEMPOTENT JOBS
   Every job must be safe to run twice
   Example: "Send welcome email" should check if already sent
   Use: job_id + processed_jobs table
```

### Database Schema
```sql
CREATE TABLE job_queue (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID,
  type VARCHAR(100) NOT NULL,        -- 'send_email', 'generate_pdf', 'process_payment'
  payload JSONB NOT NULL,
  status job_status NOT NULL DEFAULT 'pending',
  priority INTEGER NOT NULL DEFAULT 0,  -- higher = more urgent
  attempts INTEGER NOT NULL DEFAULT 0,
  max_attempts INTEGER NOT NULL DEFAULT 5,
  last_error TEXT,
  scheduled_for TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TYPE job_status AS ENUM ('pending', 'processing', 'completed', 'failed', 'dead');

CREATE INDEX idx_jobs_pending ON job_queue(scheduled_for)
  WHERE status = 'pending';
```

---

## 10. WEBHOOK PATTERNS

### Receiving Webhooks (From Razorpay, Stripe, etc.)
```
1. VERIFY SIGNATURE (critical — prevents fake webhooks)
   razorpay_signature = request.headers['x-razorpay-signature']
   expected = HMAC-SHA256(webhook_secret, request.body)
   if (signature !== expected) return 401

2. RESPOND 200 IMMEDIATELY (before processing)
   Webhook providers retry if they don't get 200 within 5-30 seconds
   Don't process the webhook in the request handler
   Push to job queue, return 200

3. PROCESS IDEMPOTENTLY
   Store: webhook_id, event_type, processed_at
   If webhook_id already exists → skip (duplicate delivery)

4. HANDLE OUT-OF-ORDER EVENTS
   payment.authorized might arrive AFTER payment.captured
   Use event timestamp, not arrival order
   State machine: only valid transitions allowed
```

```sql
CREATE TABLE webhook_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  provider VARCHAR(50) NOT NULL,         -- 'razorpay', 'stripe'
  external_id VARCHAR(255) NOT NULL,     -- provider's event ID
  event_type VARCHAR(100) NOT NULL,      -- 'payment.captured'
  payload JSONB NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'received',
  processed_at TIMESTAMPTZ,
  error TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(provider, external_id)          -- prevent duplicate processing
);
```

### Sending Webhooks (To Your Customers)
```
1. CUSTOMER REGISTERS WEBHOOK URL
   POST /api/v1/webhooks
   { url: "https://customer.com/webhook", events: ["invoice.paid", "user.created"] }

2. SIGN EVERY PAYLOAD
   signature = HMAC-SHA256(customer_webhook_secret, JSON.stringify(payload))
   Header: X-Webhook-Signature: sha256=<signature>

3. RETRY ON FAILURE
   Attempt 1: immediate
   Attempt 2: 1 minute
   Attempt 3: 5 minutes
   Attempt 4: 30 minutes
   Attempt 5: 2 hours
   After 5 failures: disable webhook, notify customer

4. LOG EVERY DELIVERY
   webhook_deliveries table: event_id, url, status_code, response_body, duration_ms
   Customer can see delivery history in dashboard
```

---

## 11. FILE UPLOAD PATTERNS

### Never Let Users Upload Directly to Your Server
```
WRONG:  Client → Your Server → S3 (server is bottleneck)
RIGHT:  Client → Presigned URL → S3 directly (server just generates URL)
```

### Flow
```
1. Client requests upload URL:
   POST /api/v1/uploads/presign
   { filename: "logo.png", content_type: "image/png", size: 245000 }

2. Server validates:
   - File type allowed? (whitelist: image/png, image/jpeg, application/pdf)
   - Size within limit? (max 10MB for images, 50MB for documents)
   - User has permission?

3. Server generates presigned URL:
   const url = s3.getSignedUrl('putObject', {
     Bucket: 'my-bucket',
     Key: `${company_id}/uploads/${uuid}.${ext}`,
     ContentType: content_type,
     Expires: 300  // 5 minutes
   });

4. Client uploads directly to S3 using presigned URL

5. Client confirms upload:
   POST /api/v1/uploads/confirm
   { key: "company_id/uploads/uuid.png" }

6. Server processes:
   - Virus scan (ClamAV)
   - Image resize (if image)
   - Generate thumbnail
   - Store metadata in uploads table
```

### File Organization in S3
```
bucket/
  {company_id}/
    uploads/          → user uploaded files
    exports/          → generated reports, CSVs
    invoices/         → generated PDF invoices
    avatars/          → profile pictures
    temp/             → presigned uploads pending confirmation (auto-delete after 24h)
```

### Data Export Patterns
```
1. SMALL EXPORTS (< 1000 rows): Synchronous
   GET /api/v1/invoices/export?format=csv
   → Generate CSV in memory → stream response
   → Response header: Content-Disposition: attachment; filename="invoices-2024-03.csv"

2. LARGE EXPORTS (> 1000 rows): Async job
   POST /api/v1/exports
   { type: "invoices", filters: { date_from: "2024-01-01" }, format: "csv" }
   → Return: { export_id: "xxx", status: "processing" }
   → Background job generates file → uploads to S3
   → Notification: "Your export is ready" with download link
   → Link expires in 24 hours

3. FEATURE-GATED EXPORTS
   Check plan: export_csv (boolean), export_pdf (boolean), export_excel (boolean)
   Free plan: CSV only, max 100 rows
   Pro plan: CSV + PDF, unlimited rows
   Enterprise: All formats + scheduled exports
```

---

## 12. CACHING STRATEGY

### What to Cache and for How Long
```
CACHE ALWAYS (Redis, TTL 5-60 min):
  - User session/profile (after JWT validation, cache user object)
  - Company settings/brand config (changes rarely)
  - Plan features (changes very rarely)
  - Dashboard KPI counts (expensive queries)
  - Permission matrices (role → permissions mapping)

CACHE WITH INVALIDATION:
  - Feature flags (invalidate on admin change)
  - User list (invalidate on user create/update/delete)
  - Navigation menu items (invalidate on role/permission change)

NEVER CACHE:
  - Authentication tokens (validate every time)
  - Payment amounts (always compute fresh)
  - Audit logs (always write fresh)
  - Real-time data (live counters, active users)
```

### Cache Invalidation Pattern
```typescript
// Cache key convention: {entity}:{company_id}:{identifier}
const CACHE_KEYS = {
  companySettings: (companyId: string) => `settings:${companyId}`,
  userProfile: (userId: string) => `user:${userId}`,
  planFeatures: (planId: string) => `plan:${planId}`,
  dashboardKPIs: (companyId: string) => `kpis:${companyId}`,
};

// Write-through pattern:
async function updateCompanySettings(companyId, settings) {
  await db.query('UPDATE companies SET settings = $1 WHERE id = $2', [settings, companyId]);
  await redis.del(CACHE_KEYS.companySettings(companyId)); // invalidate cache
}

// Read-through pattern:
async function getCompanySettings(companyId) {
  const cached = await redis.get(CACHE_KEYS.companySettings(companyId));
  if (cached) return JSON.parse(cached);

  const result = await db.query('SELECT settings FROM companies WHERE id = $1', [companyId]);
  await redis.setex(CACHE_KEYS.companySettings(companyId), 300, JSON.stringify(result));
  return result;
}
```

---

## 13. EMAIL & NOTIFICATIONS

### Transactional vs Marketing Email (Use Separate Providers)
```
TRANSACTIONAL EMAIL:
  What: Password resets, OTP codes, invoice receipts, account notifications
  Characteristics: User expects it, triggered by user action, 1-to-1
  Providers: Resend, Postmark, AWS SES, SendGrid (transactional)
  Requirement: Near-instant delivery (< 5 seconds), 99.99% deliverability
  Must NOT be affected by spam complaints on marketing emails

MARKETING EMAIL:
  What: Product updates, newsletters, feature announcements, onboarding drips
  Characteristics: User may or may not want it, bulk sending, 1-to-many
  Providers: Loops, Customer.io, Brevo (Sendinblue), Klaviyo
  Requirement: Unsubscribe handling, list management, analytics on opens/clicks
  Unsubscribes must sync back to your database

NEVER mix these two categories on the same IP/subdomain.
```

**Email subdomain setup:**
```
mail.yourapp.com          → transactional (password resets, OTPs)
news.yourapp.com          → marketing (newsletters, campaigns)

Each subdomain has:
  - SPF record
  - DKIM signature
  - DMARC policy
  - Separate IP pool
```

### Email Template Architecture

Use React Email (`react.email`):
```typescript
// emails/InvoicePaid.tsx
export function InvoicePaidEmail({
  customerName, invoiceNumber, amount, downloadUrl, brandColor, brandLogo
}: InvoicePaidEmailProps) {
  return (
    <Html>
      <Head />
      <Preview>Invoice {invoiceNumber} paid — {amount}</Preview>
      <Body style={{ fontFamily: 'Arial, sans-serif', backgroundColor: '#f6f6f6' }}>
        <Container>
          <img src={brandLogo} alt="Logo" style={{ height: 40 }} />
          <Text>Hi {customerName},</Text>
          <Text>We've received your payment of {amount} for Invoice {invoiceNumber}.</Text>
          <Button href={downloadUrl} style={{ backgroundColor: brandColor, color: '#fff' }}>
            Download Invoice
          </Button>
        </Container>
      </Body>
    </Html>
  );
}
```

**Template variables must come from the database, never hardcoded.** Pull `brand_settings.primary_color` and `brand_settings.logo_url` from the company record.

### Bounce and Complaint Handling
```typescript
// POST /webhooks/email — receives bounce/complaint notifications
app.post('/webhooks/email', async (req, res) => {
  const { type, data } = req.body;

  if (type === 'email.bounced') {
    const { to, bounce_type } = data;
    await db.query(`
      UPDATE users SET
        email_status = $1,
        email_bounced_at = NOW()
      WHERE email = $2
    `, [bounce_type === 'hard' ? 'hard_bounced' : 'soft_bounced', to]);
  }

  if (type === 'email.complained') {
    await db.query(`
      UPDATE users SET
        email_status = 'unsubscribed',
        unsubscribed_at = NOW()
      WHERE email = $1
    `, [data.to]);
  }

  res.json({ received: true });
});

// Before sending ANY email, check status:
async function canSendEmail(email: string): Promise<boolean> {
  const result = await db.query(
    `SELECT email_status FROM users WHERE email = $1`,
    [email]
  );
  const status = result.rows[0]?.email_status;
  return !['hard_bounced', 'unsubscribed'].includes(status);
}
```

**Users table additions:**
```sql
ALTER TABLE users ADD COLUMN email_status VARCHAR(20) NOT NULL DEFAULT 'active';
-- active, soft_bounced, hard_bounced, unsubscribed
ALTER TABLE users ADD COLUMN email_bounced_at TIMESTAMPTZ;
ALTER TABLE users ADD COLUMN unsubscribed_at TIMESTAMPTZ;
ALTER TABLE users ADD COLUMN unsubscribe_token VARCHAR(255) UNIQUE;
```

### Notification Matrix
```
NOTIFICATION MATRIX

Event                   | Email | In-App | Push | User Can Disable?
------------------------|-------|--------|------|------------------
Invoice paid            | Yes   | Yes    | No   | Email: Yes (except receipts)
Invoice overdue         | Yes   | Yes    | No   | Yes
Team member invited     | Yes   | No     | No   | No (always send)
Team member joined      | Yes   | Yes    | No   | Yes
Password changed        | Yes   | No     | No   | No (security — always send)
Login from new device   | Yes   | No     | No   | No (security — always send)
Trial expiring (7 days) | Yes   | Yes    | No   | No (billing — always send)
Trial expiring (1 day)  | Yes   | Yes    | No   | No (billing — always send)
Subscription renewed    | Yes   | Yes    | No   | Email: Yes
Payment failed          | Yes   | Yes    | No   | No (billing — always send)
Export ready            | Yes   | Yes    | No   | Email: Yes
Weekly digest           | Yes   | No     | No   | Yes (opt-in default off)
Product updates         | Yes   | No     | No   | Yes (opt-in)
```

**Schema:**
```sql
CREATE TABLE notification_preferences (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  notification_type VARCHAR(100) NOT NULL,
  email_enabled BOOLEAN NOT NULL DEFAULT true,
  in_app_enabled BOOLEAN NOT NULL DEFAULT true,
  push_enabled BOOLEAN NOT NULL DEFAULT false,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(user_id, notification_type)
);

CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id),
  type VARCHAR(100) NOT NULL,
  title VARCHAR(255) NOT NULL,
  body TEXT,
  action_url VARCHAR(500),
  read_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_notifications_user_unread ON notifications(user_id, created_at DESC)
  WHERE read_at IS NULL;
```

---

## 14. SEARCH PATTERNS

### PostgreSQL Full-Text Search (Start Here, Not Elasticsearch)
```sql
-- Add tsvector column for search:
ALTER TABLE invoices ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(invoice_number, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(customer_name, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(notes, '')), 'B')
  ) STORED;

-- GIN index for fast search:
CREATE INDEX idx_invoices_search ON invoices USING GIN(search_vector);

-- Search query (with ranking):
SELECT
  id, invoice_number, customer_name, total,
  ts_rank(search_vector, query) AS rank
FROM invoices, to_tsquery('english', $1) query
WHERE company_id = $2
  AND search_vector @@ query
ORDER BY rank DESC
LIMIT 20;
```

### Fuzzy/Typo-Tolerant Search (pg_trgm)
```sql
-- Enables "tnvoice" to match "invoice":
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX idx_invoices_trgm ON invoices USING GIN(customer_name gin_trgm_ops);

-- Fuzzy search:
SELECT id, customer_name,
  similarity(customer_name, $1) AS sim
FROM invoices
WHERE company_id = $2
  AND similarity(customer_name, $1) > 0.3
ORDER BY sim DESC
LIMIT 10;
```

### Autocomplete / Typeahead
```typescript
// hooks/useAutocomplete.ts
export function useAutocomplete(entity: string) {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 200);  // wait 200ms after user stops typing

  const { data: suggestions } = useQuery({
    queryKey: [entity, 'autocomplete', debouncedQuery],
    queryFn: () => debouncedQuery.length >= 2
      ? api.get(`/api/v1/${entity}/autocomplete?q=${debouncedQuery}`)
      : [],
    enabled: debouncedQuery.length >= 2,
    staleTime: 30 * 1000,
  });

  return { query, setQuery, suggestions: suggestions ?? [] };
}

// Backend endpoint (fast prefix search):
app.get('/api/v1/customers/autocomplete', auth, async (req, res) => {
  const { q } = req.query;
  if (!q || q.length < 2) return res.json([]);

  const results = await db.query(`
    SELECT id, name, email
    FROM customers
    WHERE company_id = $1
      AND (name ILIKE $2 OR email ILIKE $2)
      AND deleted_at IS NULL
    ORDER BY name
    LIMIT 8
  `, [req.companyId, `${q}%`]);

  res.json(results.rows);
});
```

---

## 15. ANALYTICS & METRICS

### Business Metrics (MRR, Churn, LTV)
```sql
-- MRR (Monthly Recurring Revenue):
SELECT
  SUM(
    CASE p.billing_interval
      WHEN 'monthly' THEN p.price
      WHEN 'annual' THEN p.price / 12
    END
  ) AS mrr
FROM subscriptions s
JOIN plans p ON p.id = s.plan_id
WHERE s.status = 'active';

-- Cohort retention:
SELECT
  DATE_TRUNC('month', s.created_at) AS cohort_month,
  DATE_TRUNC('month', NOW()) AS current_month,
  COUNT(DISTINCT s.company_id) AS active_customers
FROM subscriptions s
WHERE s.status IN ('active', 'trialing')
GROUP BY 1, 2;
```

**Store pre-computed metrics daily (don't compute on every dashboard load):**
```sql
CREATE TABLE mrr_snapshots (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  snapshot_date DATE NOT NULL UNIQUE,
  mrr DECIMAL(12,2) NOT NULL,
  arr DECIMAL(12,2) NOT NULL,
  active_subscriptions INTEGER NOT NULL,
  new_mrr DECIMAL(12,2) NOT NULL,
  expansion_mrr DECIMAL(12,2) NOT NULL,
  contraction_mrr DECIMAL(12,2) NOT NULL,
  churned_mrr DECIMAL(12,2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Populate daily via background job
```

**Key metrics to track:**
- MRR: Churn Rate target < 2% monthly for healthy B2B SaaS
- Net Revenue Churn: negative = expansion revenue exceeds cancellations = excellent
- LTV: should be > 3x CAC (Customer Acquisition Cost)

### Product Analytics — Funnels and Usage
```typescript
// Use Posthog (open source) or Mixpanel — do not build this yourself

// Track events at key product moments:
posthog.capture('invoice_created', {
  invoice_id: invoice.id,
  amount: invoice.total,
  line_items_count: invoice.line_items.length,
  company_plan: company.plan.name,
});

// Identify users for cohort analysis:
posthog.identify(user.id, {
  email: user.email,
  name: user.name,
  company_id: company.id,
  plan: company.plan.name,
  signup_date: user.created_at,
});
```

**Usage metrics in your own database:**
```sql
CREATE TABLE usage_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  user_id UUID,
  event_type VARCHAR(100) NOT NULL,  -- 'invoice.created', 'export.pdf', 'api.call'
  metadata JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE usage_daily (
  company_id UUID NOT NULL,
  date DATE NOT NULL,
  event_type VARCHAR(100) NOT NULL,
  count INTEGER NOT NULL DEFAULT 0,
  PRIMARY KEY (company_id, date, event_type)
);
```

**Key funnels to instrument from Day 1:**
```
SIGNUP FUNNEL:
  Visit landing page → Start trial → Complete onboarding → Create first record → Invite teammate

ACTIVATION FUNNEL (proves core value delivered):
  Account created → Core action completed (within 48 hours?)

CONVERSION FUNNEL:
  Trial → Sees upgrade prompt → Clicks upgrade → Enters payment → Subscribed

FEATURE ADOPTION:
  Has feature available → Sees it → Tries it → Uses it regularly (>3 times/month)
```

---

## 16. USER FLOWS & ONBOARDING

### Build Phase Structure (Always)
```
Phase 0: Foundation     (3-5 days)  — Monorepo, DB, CI/CD, auth, basic layout
Phase 1: Core Feature   (1-3 weeks) — The ONE thing that makes this product useful
Phase 2: Essential      (2-3 weeks) — Team management, notifications, settings, billing
Phase 3: Growth         (2-4 weeks) — AI features, integrations, analytics, admin
Phase 4: Launch Prep    (1-2 weeks) — Testing, monitoring, docs, performance
```

### Task Rules
- Each task: 2-8 hours (1 PR, 1 day max)
- Specific: "Create invoices table with migration" not "Set up database"
- Total estimate: multiply raw hours by 1.5 (bugs, testing, integration)

### What a Real SaaS Build Actually Looks Like
```
Month 1: Auth + company setup + core CRUD + basic dashboard
Month 2: Plans/billing + feature gating + payment + admin panel
Month 3: Advanced features (integrations, custom fields, exports)
Month 4: Bug fixes, performance, edge cases, polish, addons system
```
Month 4 is where 50% of the quality comes from. Don't skip it.

### GDPR Right-to-Erasure (Data Deletion Requests)
```
User says "delete my data" — what does that actually mean?

MUST DELETE (PII):
  - users.email, name, phone, avatar
  - users.ip_address (if stored)
  - audit_logs.ip_address
  - Any table with personal identifiers

MUST ANONYMIZE (not delete — breaks referential integrity):
  - invoices (can't delete — accounting records)
  - audit_logs (can't delete — compliance records)
  - Payment records (can't delete — financial records)

MUST KEEP:
  - Anything with legal/financial obligation (invoices, payments)
  - Aggregated analytics (no PII, just counts)
```

```sql
-- Anonymization function:
UPDATE users SET
  email = 'deleted-' || id || '@anonymized.invalid',
  name = 'Deleted User',
  phone = NULL,
  avatar_url = NULL,
  deleted_at = NOW(),
  anonymized_at = NOW()
WHERE id = $1;

-- Track deletion requests for compliance:
CREATE TABLE data_deletion_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL,
  user_id UUID NOT NULL,
  requested_by UUID NOT NULL,
  status VARCHAR(20) NOT NULL DEFAULT 'pending',
  -- pending → processing → completed → failed
  requested_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  completed_at TIMESTAMPTZ,
  notes TEXT
);
```

---

## 17. FRONTEND PATTERNS

### Real-Time Features Decision Tree
```
Do you need real-time?
  "Live dashboard with updating numbers" → Server-Sent Events (SSE)
  "Chat or collaborative editing" → WebSocket
  "Notifications that appear without refresh" → SSE or polling (10s interval)
  "Data that updates every few minutes" → Polling (30-60s)
  "Data that changes rarely" → Don't use real-time, just refresh
```

**SSE is almost always better than WebSocket for SaaS dashboards:**
- Works through proxies and CDNs, auto-reconnects, uses standard HTTP
- Use WebSocket only when you need true bi-directional communication

---

## 18. DEVOPS & DEPLOYMENT

### Multi-Environment Management
```
DEVELOPMENT (local):
  - Docker Compose: PostgreSQL + Redis
  - Seed data: 2 companies, 5 users, sample data
  - Mock external APIs (Razorpay sandbox, fake email)
  - Hot reload, verbose logging

STAGING (deployed):
  - Mirrors production exactly
  - Razorpay TEST mode (real API, fake money)
  - Real email (but to test mailbox, not customers)
  - Production-like data volume
  - Used for QA, demo, client review

PRODUCTION:
  - Razorpay LIVE mode
  - Real emails to real users
  - Error monitoring (Sentry)
  - Performance monitoring
  - Database backups every 6 hours
  - No seed data, no test accounts
```

**Environment variable pattern:**
```
.env.development    → local dev settings
.env.staging        → staging settings
.env.production     → production settings (NEVER in git)
.env.local          → personal overrides (gitignored)
```

### Feature Flags Per Environment
```typescript
const FLAGS = {
  ENABLE_AI_FEATURES: process.env.NODE_ENV === 'production',
  ENABLE_PAYMENT: process.env.NODE_ENV !== 'development',
  ENABLE_EMAIL: process.env.NODE_ENV !== 'development',
  VERBOSE_LOGGING: process.env.NODE_ENV === 'development',
  MOCK_EXTERNAL_APIS: process.env.NODE_ENV === 'development',
};
```

### Blue-Green Deployments
```
DEPLOY PROCESS:
1. Build new Docker image (Green)
2. Start Green containers — run health checks
3. Run smoke tests against Green (login, create record, check dashboard)
4. Traffic switch: route 100% of traffic to Green (takes ~1 second)
5. Keep Blue running for 15 minutes (instant rollback window)
6. If everything looks good: tear down Blue

ROLLBACK:
If Green has a critical bug detected within 15 minutes:
→ Switch traffic back to Blue instantly
→ All users seamlessly back on old version
→ Zero data loss (shared database)
```

**Simpler alternative for early-stage (fly.toml):**
```
[deploy]
  strategy = "bluegreen"
  wait_timeout = "5m"
```

### Deployment Rollback Procedure
```
ROLLBACK RUNBOOK

STEP 1: Assess (2 minutes)
  - What broke? (check Sentry, logs, monitoring)
  - Is data corrupted? (if yes: STOP, escalate to data recovery)
  - Is it a database migration? (if yes: see migration rollback procedure)

STEP 2: Code rollback (5 minutes)
  Railway: Dashboard → Deployments → Previous deploy → Redeploy
  Render: Dashboard → Deploys → Rollback to previous
  Fly: fly deploy --image registry.fly.io/app:previous-sha

STEP 3: Verify (3 minutes)
  - Check health endpoint: GET /health → 200
  - Login works: manually test

STEP 4: Communicate immediately after rollback confirmed
  - Internal Slack: "Rolled back to v1.2.3 — investigating root cause"
  - Status page: update to "Investigating"

STEP 5: Post-mortem within 24 hours
```

**Every migration file must include its rollback:**
```sql
-- migrations/043_add_invoice_template_id.sql

-- FORWARD:
ALTER TABLE invoices ADD COLUMN template_id UUID REFERENCES templates(id);

-- ROLLBACK (comment, run manually if needed):
-- ALTER TABLE invoices DROP COLUMN template_id;
```

### Preview Deployments
```yaml
# .github/workflows/preview.yml
name: Preview Deployment

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  deploy-preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to preview
        run: |
          npx vercel --token $VERCEL_TOKEN --env PREVIEW=true
          railway up --environment pr-${{ github.event.number }}
      - name: Comment PR with preview URL
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              body: `Preview deployed: https://pr-${context.issue.number}.yourapp.com`
            })
```

### Secrets Management
```
TIER 1 — Minimum (every project from day 1):
  - Never commit .env files (gitignore them)
  - Never put secrets in code comments
  - Use environment variables in CI/CD (GitHub Secrets, etc.)

TIER 2 — Month 3-6 (when you have a team):
  - Use a secrets manager: AWS Secrets Manager, or Doppler (easier)
  - Rotate all credentials quarterly
  - Audit who accessed what secret and when

TIER 3 — Month 9+ (SOC 2 goals):
  - Hardware Security Module (HSM) for encryption keys
  - Automatic rotation with zero-downtime
  - SIEM integration
```

**Secret rotation checklist (do this quarterly):**
```
[ ] Database passwords
[ ] JWT signing secret (requires token invalidation — forces re-login for all users)
[ ] Razorpay/Stripe API keys
[ ] S3/Cloud storage credentials
[ ] Third-party API keys (SMS, email, analytics)
[ ] Webhook secrets
[ ] Internal service tokens
```

**If a secret is leaked:**
```
1. Revoke the leaked secret IMMEDIATELY
2. Generate a new secret and deploy within 15 minutes
3. Check access logs: when was it first used maliciously?
4. Assess blast radius: what could have been accessed?
5. Notify affected users if their data may have been accessed
6. Conduct post-mortem
```

---

## 19. MONITORING & ALERTING

### The 5 Alerts Every SaaS Needs on Day 1
```
1. ERROR RATE > 5% for 5 minutes
   → Something is broken, wake someone up

2. RESPONSE TIME p95 > 3 seconds for 10 minutes
   → Database query gone bad or external service slow

3. PAYMENT WEBHOOK FAILURES > 3 in 1 hour
   → Customers paying but not getting access

4. DISK/DB USAGE > 80%
   → About to run out of space, need cleanup or upgrade

5. CERTIFICATE EXPIRY < 14 days
   → SSL cert about to expire, site will go down
```

### Structured Logging (Not Plain Text)
```json
{
  "level": "error",
  "message": "Payment webhook processing failed",
  "request_id": "req_abc123",
  "company_id": "comp_xyz",
  "user_id": null,
  "error": "Razorpay signature validation failed",
  "metadata": {
    "webhook_event": "payment.captured",
    "razorpay_payment_id": "pay_123"
  },
  "timestamp": "2024-03-18T10:30:00Z"
}
```

---

## 20. TESTING STRATEGY

### What to Test (and What to Skip)
```
ALWAYS TEST (automated):
  ✓ Authentication flows (login, signup, password reset, token refresh)
  ✓ Authorization (role X cannot access endpoint Y)
  ✓ Multi-tenancy isolation (company A cannot see company B data)
  ✓ Payment flows (create subscription, webhook processing, cancellation)
  ✓ State transitions (invoice draft→sent→paid, not draft→paid)
  ✓ API input validation (missing fields, wrong types, SQL injection)

TEST IF TIME ALLOWS:
  ~ Dashboard data aggregation (KPI calculations)
  ~ Email content and delivery
  ~ File upload/download
  ~ Search and filtering
  ~ Pagination edge cases

SKIP (test manually):
  ✗ UI pixel-perfect rendering
  ✗ Third-party library internals
  ✗ Static pages (marketing, docs)
```

### Multi-Tenant Isolation Test (Critical)
```typescript
test('Company A cannot see Company B data', async () => {
  const companyA = await createCompany('A');
  const companyB = await createCompany('B');
  const invoiceB = await createInvoice(companyB.id);

  const response = await api
    .get(`/invoices/${invoiceB.id}`)
    .set('Authorization', companyA.token);

  expect(response.status).toBe(404); // NOT 403 (don't leak existence)
});
```

---

## 21. SCALING PATTERNS

### The Scaling Decision Tree
```
PROBLEM: App is slow

STEP 1 — Profile first (never guess):
  Check: which endpoint is slow?
  Check: what does the query plan show? (EXPLAIN ANALYZE)
  Check: is it CPU, memory, disk I/O, or network?

STEP 2 — Fix code before scaling infrastructure:
  Slow query → Add index or rewrite query (10x improvement, $0 cost)
  N+1 queries → Use JOIN instead (10x improvement, $0 cost)
  No caching → Add Redis cache (5x improvement, $10/month)
  Large payloads → Paginate response (5x improvement, $0 cost)

STEP 3 — Vertical scaling (upgrade the box):
  When: CPU or memory is consistently > 70%

STEP 4 — Horizontal scaling (add more boxes):
  When: Vertical scaling maxed out, or you need geographic redundancy
  Note: App servers must be stateless (sessions in Redis, not in-memory)

STEP 5 — Database scaling:
  Read replicas first: Add read replica for heavy read workloads
  Connection pooling: PgBouncer if hitting connection limits
  Sharding: Only when single database can't handle write volume (>10k writes/sec)
  → Most SaaS never reaches this point
```

### What Must Be True Before Horizontal Scaling Works
```
STATELESS APP SERVERS (required):
  ✓ No in-memory session state (use Redis for sessions)
  ✓ No in-memory rate limiting (use Redis for counters)
  ✓ No in-memory job queues (use database or Redis queue)
  ✓ No local file storage (use S3 — files must survive instance restart)
  ✗ Don't store anything in process memory that another instance needs
```

### Auto-Scaling Configuration (fly.toml)
```toml
[http_service]
  auto_stop_machines = "suspend"
  auto_start_machines = true
  min_machines_running = 1
  max_machines_running = 10

[[services.concurrency]]
  type = "connections"
  hard_limit = 100
  soft_limit = 80
```

### Starting Infrastructure (0-1000 Users)
```
App servers:  1x $20/month instance
Database:     1x $25/month managed PostgreSQL
Redis:        1x $10/month managed Redis
File storage: S3 (~$5/month until millions of files)
Email:        Resend free tier → $20/month at scale
Total:        ~$60-80/month for a fully functional SaaS
```

### Cost Audit Checklist (Run Quarterly)
```
Database:
  [ ] Are all indexes actually used? (pg_stat_user_indexes — drop unused ones)
  [ ] Are there idle read replicas? (remove until needed)
  [ ] Instance right-sized? (check CPU/memory utilization)

Storage:
  [ ] Lifecycle policies on S3? (move old exports to Glacier after 90 days)
  [ ] Temp files being cleaned up? (presigned uploads that were never confirmed)

Compute:
  [ ] Unused staging environments running? (shut down when not in use)
  [ ] Preview deployments auto-deleted? (after PR is merged)
  [ ] Are background workers running when no jobs pending? (scale to zero)

Third-party services:
  [ ] Unused API subscriptions?
  [ ] Overlapping tools?
  [ ] Tier appropriate?
```

---

## 22. i18n & LOCALIZATION

### i18n Architecture (Next.js with next-intl)
```
src/
  messages/
    en.json      ← English (default)
    es.json      ← Spanish
    fr.json      ← French
    ar.json      ← Arabic (RTL)
  i18n.ts        ← configuration
  middleware.ts  ← locale detection
```

```json
// messages/en.json
{
  "invoice": {
    "create": "Create Invoice",
    "total": "Total",
    "status": {
      "draft": "Draft",
      "sent": "Sent",
      "paid": "Paid"
    }
  },
  "errors": {
    "required": "{field} is required"
  }
}
```

```typescript
// components/InvoiceHeader.tsx
import { useTranslations } from 'next-intl';

export function InvoiceHeader() {
  const t = useTranslations('invoice');
  return <h1>{t('create')}</h1>;
}
```

**The rule:** Every string that the user sees must come from the translation file, never hardcoded in the component. Include this in your code review checklist from Day 1.

**When to implement:**
- i18n architecture: Day 1 (configuration choice, not complex code)
- First translation: Month 6+ (once you have product-market fit and expansion plans)

### RTL (Right-to-Left) Layout Support
```css
/* Use logical properties (not physical left/right): */

/* WRONG (breaks in RTL): */
.sidebar { float: left; margin-left: 16px; border-left: 1px solid gray; }

/* RIGHT (works in both LTR and RTL): */
.sidebar { float: inline-start; margin-inline-start: 16px; border-inline-start: 1px solid gray; }

/* Set direction based on locale: */
html[dir="rtl"] { direction: rtl; }
html[dir="ltr"] { direction: ltr; }
```

```typescript
const RTL_LOCALES = ['ar', 'he', 'fa', 'ur'];
const dir = RTL_LOCALES.includes(locale) ? 'rtl' : 'ltr';
// <html lang={locale} dir={dir}>
```

### Locale-Aware Formatting
```typescript
// utils/format.ts — use these everywhere, never raw numbers

export function formatCurrency(amount: number, currency: string, locale: string): string {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
    minimumFractionDigits: 2,
  }).format(amount);
}
// formatCurrency(1000000, 'USD', 'en-US') → "$1,000,000.00"
// formatCurrency(1000000, 'EUR', 'de-DE') → "1.000.000,00 €"
// formatCurrency(1000000, 'INR', 'en-IN') → "₹10,00,000.00"

export function formatDate(date: Date, locale: string, format: 'short' | 'long' = 'short'): string {
  return new Intl.DateTimeFormat(locale, {
    year: 'numeric',
    month: format === 'long' ? 'long' : '2-digit',
    day: '2-digit',
  }).format(date);
}
// formatDate(date, 'en-US') → "03/18/2026"
// formatDate(date, 'en-GB') → "18/03/2026"
// formatDate(date, 'de-DE') → "18.03.2026"
```

---

## 23. WHITE-LABELING

### Custom Domains for Tenants
```
1. Customer adds CNAME in their DNS:
   app.acmecorp.com → acme.yourapp.com (your platform)

2. Your platform verifies ownership:
   Check: CNAME record exists and points to your domain
   Generate: DNS TXT record they must add for verification

3. Issue SSL certificate:
   Use Let's Encrypt via Caddy, or
   Use Cloudflare for SaaS (simplest — handles DNS + SSL automatically)

4. Route requests:
   When request arrives at app.acmecorp.com:
   → Look up which tenant owns this domain
   → Serve their data with their branding
```

```sql
CREATE TABLE custom_domains (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  company_id UUID NOT NULL REFERENCES companies(id),
  domain VARCHAR(253) NOT NULL UNIQUE,
  verified BOOLEAN NOT NULL DEFAULT false,
  verification_token VARCHAR(100) NOT NULL,
  ssl_issued BOOLEAN NOT NULL DEFAULT false,
  ssl_expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

**Cloudflare for SaaS:** Handles automatic SSL certificate provisioning and CDN for custom hostnames. Cost: $0.10 per custom hostname per month.

### White-Label Email (Send From Customer's Domain)
```
Customer provides: noreply@acmecorp.com

Your platform generates DNS records they must add:
  SPF:  v=spf1 include:mail.yourapp.com ~all
  DKIM: your-selector._domainkey.acmecorp.com → TXT record
  DMARC: _dmarc.acmecorp.com → p=quarantine

After verification:
  You send via your email provider (Resend/Postmark)
  From: noreply@acmecorp.com (their domain)
  Signed with DKIM using your key
```

```sql
ALTER TABLE companies ADD COLUMN custom_email_domain VARCHAR(253);
ALTER TABLE companies ADD COLUMN email_dns_verified BOOLEAN NOT NULL DEFAULT false;
ALTER TABLE companies ADD COLUMN email_from_address VARCHAR(320);
ALTER TABLE companies ADD COLUMN email_from_name VARCHAR(100);
```

---

## 24. LEGAL & COMPLIANCE

### India Compliance
- [ ] DPDP Act 2023 (Digital Personal Data Protection)
- [ ] IT Act 2000 (Information Technology Act)
- [ ] GST 18% on all invoices
- [ ] Indian FY (Apr-Mar) for billing cycles
- [ ] Data residency: store Indian user data in India (ap-south-1)
- [ ] CERT-In: 6-hour breach notification requirement

### Global Compliance
- [ ] GDPR (if serving EU users)
- [ ] SOC 2 Type II (if selling to enterprise)
- [ ] HIPAA (if healthcare data)
- [ ] PCI DSS (if handling card data directly)

### Terms of Service and Privacy Policy Infrastructure
```sql
-- Version your legal documents:
CREATE TABLE legal_documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  type VARCHAR(50) NOT NULL,      -- 'terms_of_service', 'privacy_policy', 'dpa'
  version VARCHAR(20) NOT NULL,   -- '1.0', '2.1', '3.0'
  content_url TEXT NOT NULL,      -- S3 URL to the actual document
  effective_date DATE NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(type, version)
);

-- Track every acceptance:
CREATE TABLE legal_acceptances (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  document_id UUID NOT NULL REFERENCES legal_documents(id),
  accepted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  ip_address INET NOT NULL,
  user_agent TEXT NOT NULL,
  UNIQUE(user_id, document_id)
);
```

**When ToS changes:**
```
1. Insert new version into legal_documents with future effective_date
2. On next login, check: has user accepted the current version?
3. If not: show interstitial — "Our terms have been updated"
4. User must accept before continuing
5. Record acceptance in legal_acceptances
```

### Cookie Consent
```
STRICTLY NECESSARY (no consent required):
  - Session cookies, security cookies, load balancing cookies

FUNCTIONAL (consent required):
  - Language preferences, UI preferences, form autofill

ANALYTICS (consent required):
  - Google Analytics, Posthog, Hotjar

MARKETING (consent required):
  - Facebook Pixel, Google Ads, retargeting pixels
```

---

## 25. FEATURE FLAGS

### Database-Backed Feature Flags
```sql
CREATE TABLE feature_flags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key VARCHAR(100) NOT NULL UNIQUE,
  enabled BOOLEAN NOT NULL DEFAULT false,
  rollout_percentage INTEGER DEFAULT 0,
  enabled_for_companies UUID[],
  disabled_for_companies UUID[],
  description TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

```typescript
async function isFeatureEnabled(key: string, companyId: string): Promise<boolean> {
  const flag = await getCachedFlag(key);  // cache for 60 seconds
  if (!flag) return false;
  if (!flag.enabled) return false;

  // Company-specific overrides (highest priority):
  if (flag.disabled_for_companies?.includes(companyId)) return false;
  if (flag.enabled_for_companies?.includes(companyId)) return true;

  // Percentage rollout (deterministic by companyId):
  if (flag.rollout_percentage < 100) {
    const hash = parseInt(crypto.createHash('md5').update(companyId + key).digest('hex').slice(0, 8), 16);
    const bucket = hash % 100;
    return bucket < flag.rollout_percentage;
  }

  return true;
}
```

### Gradual Rollout Pattern
```
Week 1: 1%  → watch error rate, latency, user feedback
Week 2: 5%  → fix any issues found
Week 3: 20% → check at scale
Week 4: 50% → half your users, good confidence
Week 5: 100% → full rollout
→ Remove flag from code (flags are technical debt if left too long)
```

**Two-track approach:**
- Use Posthog feature flags for A/B testing and user targeting (product experiments)
- Use database-backed flags for operational kill switches and plan gating

---

## 26. CIRCUIT BREAKER & RESILIENCE

### Circuit Breaker Pattern

Without circuit breakers, when your SMS provider goes down, every request hangs for 30 seconds waiting for a timeout — exhausting your connection pool and taking down the entire app.

```typescript
class CircuitBreaker {
  private state: 'closed' | 'open' | 'half-open' = 'closed';
  private failureCount = 0;
  private lastFailureTime = 0;

  constructor(
    private name: string,
    private failureThreshold = 5,
    private recoveryTimeout = 30000,
  ) {}

  async call<T>(fn: () => Promise<T>, fallback?: T): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailureTime > this.recoveryTimeout) {
        this.state = 'half-open';
      } else {
        if (fallback !== undefined) return fallback;
        throw new Error(`Circuit breaker open: ${this.name} is unavailable`);
      }
    }

    try {
      const result = await fn();
      this.failureCount = 0;
      this.state = 'closed';
      return result;
    } catch (error) {
      this.failureCount++;
      this.lastFailureTime = Date.now();
      if (this.failureCount >= this.failureThreshold) {
        this.state = 'open';
      }
      if (fallback !== undefined) return fallback;
      throw error;
    }
  }
}

// Usage:
const smsBreaker = new CircuitBreaker('MSG91-SMS', 5, 30000);
const emailBreaker = new CircuitBreaker('Resend', 3, 15000);

await smsBreaker.call(
  () => msg91.sendOTP(phone, otp),
  undefined  // no fallback for OTP — fail loudly
);

const analytics = await analyticsBreaker.call(
  () => fetchAnalyticsData(companyId),
  { pageViews: null, sessions: null }  // safe fallback
);
```

### Graceful Degradation Matrix
```
SERVICE DOWN          | WHAT USERS SEE                    | WHAT YOU DO
----------------------|-----------------------------------|---------------------------
SMS provider          | "OTP failed — resend or use email" | Switch to email OTP fallback
Email provider        | "Email queued, will send shortly" | Queue in DB, retry every 5min
File storage (S3)     | "Upload unavailable, try later"   | Queue upload, no silent fail
Payment gateway       | "Payment system maintenance"      | Queue order, manual processing
Analytics service     | Dashboard shows "Data refreshing" | Hide charts, show cached counts
Search service        | Search box shows SQL results      | Fall back to DB LIKE query
CDN                   | Slightly slower page loads        | Serve from origin (transparent)
External OAuth        | "Use email/password instead"      | Show alternative login options
AI/ML service         | Feature hidden or shows loading   | Disable AI feature gracefully
```

---

## 27. COST OPTIMIZATION

### CDN and Static Asset Optimization
```typescript
// next.config.js — enable all built-in optimizations:
module.exports = {
  images: {
    formats: ['image/avif', 'image/webp'],  // serve AVIF/WebP, 60-80% smaller
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    minimumCacheTTL: 60 * 60 * 24 * 30,  // cache optimized images for 30 days
  },
  compress: true,
  async headers() {
    return [
      {
        source: '/_next/static/:path*',
        headers: [
          { key: 'Cache-Control', value: 'public, max-age=31536000, immutable' },
        ],
      },
    ];
  },
};
```

**Image format rules:**
- Photos: AVIF (best compression) or WebP (wide support)
- Logos/icons: SVG (vector, infinitely scalable)
- Screenshots: WebP
- Never use BMP, TIFF, or uncompressed PNG for web

---

## 28. ERROR HANDLING

### 7-Level Error Handling Hierarchy
```
Level 1 — VALIDATION ERRORS (400)
  User input is wrong. Show field-level errors.
  { error: "VALIDATION_FAILED", fields: { email: "Invalid format", name: "Required" } }

Level 2 — BUSINESS LOGIC ERRORS (422)
  Input is valid but operation is not allowed.
  { error: "INVOICE_ALREADY_PAID", message: "Cannot edit a paid invoice" }

Level 3 — AUTH ERRORS (401/403)
  Not logged in (401) or not allowed (403).
  { error: "AUTH_TOKEN_EXPIRED" } → client should refresh token
  { error: "INSUFFICIENT_PERMISSIONS" } → show "Contact your admin"

Level 4 — NOT FOUND (404)
  Resource doesn't exist or user can't access it.
  Always return 404 (not 403) to avoid leaking existence of resources.

Level 5 — RATE LIMIT (429)
  Too many requests.
  { error: "RATE_LIMIT_EXCEEDED", retry_after: 60 }

Level 6 — SERVER ERRORS (500)
  Bug in our code. Log full error to Sentry. Show generic message to user.
  { error: "INTERNAL_ERROR", message: "Something went wrong. Our team has been notified." }
  NEVER expose stack traces, SQL errors, or internal details to client.

Level 7 — EXTERNAL SERVICE ERRORS (502/503)
  Razorpay, email provider, etc. is down.
  Queue the action for retry. Show: "Payment is being processed, we'll email you."
```

---

## 29. STATE MACHINES

### Invoice Lifecycle (Example)
```
  DRAFT → SENT → VIEWED → PAID
    ↓       ↓              ↓
  DELETED  OVERDUE      REFUNDED
              ↓
           DISPUTED
              ↓
           RESOLVED
```

### Implementation
```typescript
const INVOICE_TRANSITIONS: Record<string, string[]> = {
  'draft':     ['sent', 'deleted'],
  'sent':      ['viewed', 'overdue', 'paid'],
  'viewed':    ['paid', 'overdue'],
  'overdue':   ['paid', 'disputed'],
  'paid':      ['refunded'],
  'disputed':  ['resolved', 'refunded'],
  'refunded':  [],  // terminal state
  'deleted':   [],  // terminal state
  'resolved':  ['paid'],
};

function canTransition(currentStatus: string, newStatus: string): boolean {
  return INVOICE_TRANSITIONS[currentStatus]?.includes(newStatus) ?? false;
}

// In API handler:
if (!canTransition(invoice.status, newStatus)) {
  return res.status(422).json({
    error: 'INVALID_STATE_TRANSITION',
    message: `Cannot change invoice from ${invoice.status} to ${newStatus}`,
    allowed: INVOICE_TRANSITIONS[invoice.status],
  });
}
```

**Where to use state machines:**
- Invoices (draft → sent → paid)
- Orders (placed → confirmed → shipped → delivered)
- Subscriptions (trial → active → cancelled)
- Support tickets (open → in_progress → resolved → closed)
- Leave requests (pending → approved/rejected → cancelled)

---

## 30. KNOWN ANTI-PATTERNS

| Anti-Pattern | What Happened | Fix |
|-------------|---------------|-----|
| Stubbed rate limiter | `qrGenerationLimiter` always returns `allowed: true` | Implement real limits or fail closed |
| Export without plan check | Export controller skips plan flag check | Add Layer 3 API check |
| Plan form destroys addons | Sends hardcoded `canUseWarranty: false` on every save | Separate plan and addon forms |
| Dead columns left in schema | 8 dead columns in plans table | Document explicitly, clean up |
| Unmigrated tables | Tables exist in DB but no migration file | Consolidate schema from backup |
| N+1 queries | 100 invoices = 101 queries | Use JOINs + batch loading |
| In-memory rate limiting | Doesn't work with horizontal scaling | Use Redis for all shared state |
| Hardcoded brand colors | Admin changes brand, emails still show old color | Pull from `company.brand_settings` always |
| Blocking webhook processing | Webhook hangs → provider retries → duplicate processing | Respond 200 immediately, queue for processing |
| OFFSET pagination on large tables | Page 400 takes 30 seconds | Use cursor-based pagination |
| Not-null column on large table migration | Locks table for minutes | Use Expand/Contract pattern |
| Mixing transactional and marketing email | Newsletter spam complaints tank password reset deliverability | Use separate providers with separate IPs |
| No idempotency on payments | Double charges on network retry | Idempotency keys on all payment endpoints |
| Keeping all data in hot tables forever | `audit_logs` at 50M rows slows everything | Archive data older than 90 days |
| No dunning for failed payments | Silent revenue loss | Implement 5-step dunning sequence |
| No graceful degradation | SMS down = auth down = total outage | Define fallback for every external service |

---

*Total patterns: ~200 production patterns across database, frontend, DevOps, billing, security, compliance, and more.*
*Time to learn these through experience: 3-5 years.*
*Time to apply with this blueprint: Day 1.*
