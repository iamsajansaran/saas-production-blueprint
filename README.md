# SaaS Production Blueprint

> Patterns that take **3–5 years to discover** through production experience — condensed into Day 1 knowledge.

[![Stars](https://img.shields.io/github/stars/iamsajansaran/saas-production-blueprint?style=flat-square)](https://github.com/iamsajansaran/saas-production-blueprint/stargazers)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Built for India](https://img.shields.io/badge/Built%20for-India%20%F0%9F%87%AE%F0%9F%87%B3-orange?style=flat-square)]()

This is the document I wish existed when I started building SaaS products. It captures every hard-learned architectural decision — the kind you only discover after a production incident, a security review, or scaling past 10k users.

**India-first:** Covers Razorpay (not Stripe), GST invoicing, INR pricing tiers, OTP-SMS via MSG91, and other patterns specific to building SaaS for the Indian market.

---

## What's Inside

| Section | What You'll Learn |
|---|---|
| **1. Database Architecture** | Multi-tenancy with RLS, zero-downtime migrations, cursor pagination, N+1 prevention, connection pooling |
| **2. Feature Gating & Access Control** | 3-layer protection, plan vs addon checks, RBAC, audit logging |
| **3. Payment & Billing** | Razorpay integration, GST rules, Indian fiscal year, pricing tiers |
| **4. Authentication & Security** | JWT strategy, rate limiting, security headers, API key management |
| **5. API Design** | REST conventions, error formats, versioning, per-key rate limits |
| **6. Frontend Patterns** | Component architecture, state management, loading/error states |
| **7. DevOps & Infrastructure** | CI/CD, environment management, monitoring, alerting |
| **8. Legal & Compliance** | Privacy policy, terms of service, GDPR basics, data retention |
| **9. Scaling Patterns** | Background jobs, caching strategy, CDN, database read replicas |

---

## How to Use This

### Option 1 — With Claude Code (Recommended)
Add to your project's `CLAUDE.md`:
```
Read and follow SAAS_BLUEPRINT.md for all architectural decisions.
```
Claude Code will automatically apply every pattern when building features.

### Option 2 — As a Reference
Read the relevant section before making architectural decisions. Each section is self-contained.

### Option 3 — As a Code Review Checklist
Run through the relevant sections before shipping a feature to production.

---

## Who This Is For

- Developers building their first SaaS product
- Founders who are also the tech lead
- Teams moving from MVP to production-grade architecture
- Anyone building B2B SaaS for the Indian market

---

## Built From Real Production Experience

These patterns are extracted from building and running:

- **[TrueFio](https://truefio.com)** — AI ROAS analytics for D2C brands (live, multi-tenant SaaS)
- **WorkForce-Pro** — Internal ERP managing 21 employees, 35 clients, ₹10L+ MRR
- **Qorify** — Multi-tenant QR authentication platform for FMCG brands

Every pattern here has been tested in production. The mistakes documented are real mistakes that caused real incidents.

---

## Contributing

Found a pattern missing? Open a PR. Found something outdated? Open an issue.

The goal is to keep this as the most practical, India-relevant SaaS reference on GitHub.

---

## Author

**Sajan Saran** — Co-founder & Full-Stack Developer  
[@iamsajansaran](https://github.com/iamsajansaran) · [TrueFio](https://truefio.com) · BrandMonkey

---

## License

MIT — use freely, credit appreciated.

---

*⭐ If this saves you from a production incident, a star is all I ask.*
