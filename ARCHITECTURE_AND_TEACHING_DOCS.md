# E-commerce Platform Blueprint (Production Architecture + PM Teaching Docs)

## Part A — Architecture (for engineering)

### 1) Key Decisions
1. **Modular monolith first, service-ready boundaries**: We will build one Django codebase split by clear domains (Catalog, Cart, Checkout, Orders, Payments, Accounts, Notifications). This keeps team velocity high for 8 engineers while preserving future microservice extraction paths.
2. **Next.js BFF pattern for frontend needs**: Next.js handles SSR/edge caching and calls Django Ninja APIs. Sensitive actions still go directly to backend APIs with secure tokens.
3. **PCI scope minimization**: No raw card data touches our systems. Use hosted payment fields/pages from a PCI-compliant PSP (e.g., Stripe/Adyen) and store only tokens + payment metadata.
4. **Event-driven for non-critical async flows**: Redis queue (Celery/RQ) for email, inventory sync, retries, webhook handling, analytics events.
5. **PostgreSQL as source of truth**: Strict transactional guarantees for order and payment states; Redis for cache/session/short-lived locks.
6. **AWS managed-first strategy**: RDS, ElastiCache, ECS Fargate (or EKS if org already standardized), CloudFront, S3, WAF, Secrets Manager, CloudWatch.
7. **Reliability target**: 99.9% availability for core purchase flow; graceful degradation for non-critical features (recommendations, secondary widgets).

### 2) Stack Table

| Layer | Choice | Responsibility | Why this choice |
|---|---|---|---|
| Frontend | Next.js + React + TypeScript | UI, SSR, SEO pages, client interactions | Strong DX, SEO-ready, typed codebase, reusable components |
| Backend Core | Django | Domain logic, admin, ORM, auth, transaction boundaries | Mature ecosystem, fast development, great for 8-person team |
| API Layer | Django Ninja | Typed REST APIs, OpenAPI docs | Faster than DRF for typed schemas, simple and explicit |
| Database | PostgreSQL | Source of truth for users, carts, orders, payments metadata | ACID correctness, robust indexing, proven scale |
| Cache/Queue | Redis | Caching hot reads, rate limits, distributed locks, job queue broker | Low-latency and operationally simple |
| Async Workers | Celery (or RQ) | Background jobs, retries, webhook processing | Reliable retries/backoff and scheduling |
| Object Storage | S3 | Product media, exports, logs archive | Durable, cheap, integrates with CloudFront |
| CDN | CloudFront | Cache static assets and public product pages | Global performance + reduced origin load |
| Compute | ECS Fargate | Run web/API/worker containers | No server management, good cost-control |
| Security | AWS WAF + Shield + Secrets Manager + KMS | Threat filtering, secret handling, encryption | Managed security controls |
| Observability | CloudWatch + OpenTelemetry + Sentry | Metrics, logs, traces, app errors | Faster debugging and SLO tracking |
| CI/CD | GitHub Actions + IaC (Terraform/CDK) | Build/test/deploy with audit trail | Repeatable deployments and change control |

### 3) System Architecture

**High-level flow:**
1. User visits site via **CloudFront**.
2. Next.js app serves UI and fetches data from Django Ninja APIs.
3. Django reads/writes PostgreSQL and uses Redis cache.
4. Checkout creates payment intent with PSP; frontend completes hosted payment flow.
5. PSP webhook hits Django endpoint; backend verifies signature and finalizes order.
6. Background workers process emails, stock updates, and analytics jobs.

**Deployment topology:**
- **Public subnet**: ALB, NAT, WAF entry.
- **Private app subnet**: Next.js container(s), Django API container(s), workers.
- **Private data subnet**: RDS PostgreSQL (Multi-AZ), ElastiCache Redis.
- **S3 + CloudFront** for assets.

### 4) Domain Design

**Bounded domains in modular monolith**
- **Catalog**: products, categories, pricing snapshots, search facets.
- **Inventory**: stock count, reservations, release/confirm.
- **Cart**: cart items, promotions, tax/shipping estimates.
- **Checkout**: validation pipeline, totals freeze, order intent.
- **Payments**: payment intent token, status mapping, webhook reconciliation.
- **Orders**: order state machine (PLACED -> PAID -> FULFILLED/CANCELLED/REFUNDED).
- **Accounts**: user profiles, address book, consent records.
- **Notifications**: email/SMS dispatch via async jobs.
- **Reporting**: KPI aggregates, operational dashboards.

**Data ownership rules**
- Orders domain owns canonical order status.
- Payments owns payment transaction metadata, not card data.
- Inventory updates only through reservation/commit APIs to avoid oversell.

### 5) API Strategy

- **API style**: REST via Django Ninja with explicit versioning (`/api/v1/...`).
- **Schema-first**: Pydantic models for request/response contracts.
- **Idempotency**: Required on checkout/order creation (`Idempotency-Key` header).
- **Pagination/Filtering**: Cursor pagination for large result sets.
- **Auth**: Session/JWT hybrid depending on app route; CSRF protection for browser sessions.
- **Error model**: Consistent error envelope (`code`, `message`, `details`, `trace_id`).
- **Webhooks**: Signed endpoint verification, replay protection, async processing.

### 6) Security, Compliance, Reliability

**PCI minimization**
- Use hosted payment UI/tokenization from PSP.
- Never store/process PAN/CVV.
- Keep only PSP token, last4, brand, and status metadata.

**GDPR-ready**
- Data mapping by domain (PII tagging).
- Consent + lawful basis records.
- Export/delete workflows (DSAR).
- Retention policies per data class.

**Core security controls**
- TLS everywhere, HSTS, secure cookies.
- RBAC for admin/backoffice actions.
- KMS encryption at rest (RDS, S3), secret rotation.
- WAF rules (bot, rate limits, SQLi/XSS signatures).

**Reliability**
- Multi-AZ RDS, automated backups + PITR.
- Redis with replica/failover mode.
- Circuit breakers around PSP and external services.
- Retries with exponential backoff for async tasks.
- Graceful degradation: if recommendations fail, checkout still works.

### 7) Delivery & Operations

- **Environments**: dev, staging, prod with parity.
- **CI gates**: lint, unit tests, API contract checks, migration checks, security scans.
- **CD strategy**: blue/green or rolling deploy with health checks.
- **Runbooks**: incident playbooks for payment outage, DB pressure, cache failure.
- **On-call**: rotation with alert severities tied to SLO burn rates.

### 8) 9-Month Roadmap

- **Phase 1 (Months 1–3): Foundations**
  - Domain skeleton, infra baseline, auth, catalog, cart MVP.
  - Observability, CI/CD, security baseline.
- **Phase 2 (Months 4–6): Revenue-critical flow**
  - Checkout, payments, webhooks, order lifecycle, notifications.
  - Load/perf testing and resilience drills.
- **Phase 3 (Months 7–9): Hardening & growth**
  - Optimization, analytics, GDPR workflows, advanced promotions.
  - Cost tuning, incident simulations, launch readiness.

### 9) Risks & Mitigations

1. **Payment provider instability** → Multi-retry + webhook reconciliation + user-visible pending states.
2. **DB hotspot during peak** → Query tuning, read replicas for read-heavy pages, caching strategy.
3. **Overselling inventory** → Reservation with TTL + atomic decrement patterns.
4. **Scope creep** → Strong phase gates and non-goal list per milestone.
5. **Team bandwidth** → Keep monolith modular; avoid premature service split.
6. **GDPR gaps** → Early data inventory + legal review checkpoints.

### 10) Decision Log (ADR-style summary)

| ID | Decision | Status | Reason |
|---|---|---|---|
| ADR-001 | Modular monolith over microservices | Accepted | Faster delivery for 8 engineers and 9 months |
| ADR-002 | Django Ninja for API layer | Accepted | Typed contracts + clean OpenAPI |
| ADR-003 | Hosted PSP integration | Accepted | PCI scope minimization |
| ADR-004 | Redis for cache + queue broker | Accepted | Operational simplicity and latency |
| ADR-005 | ECS Fargate for compute | Accepted | Managed infra and predictable ops |
| ADR-006 | Event-driven async for non-critical paths | Accepted | Improves UX latency and resilience |

---

## Part B — Teaching Docs (for junior -> PM)

### 1. Executive Summary (non-technical)
We are building an online store platform where customers can discover products, pay securely, and track orders. The business goals are: (1) maximize completed purchases, (2) keep checkout trustworthy and fast, and (3) support growth without rewriting the system in year one.

Think of this like opening a retail chain: the storefront must look great (frontend), the cashier must be accurate (checkout/payment), the stockroom must stay correct (inventory/orders), and the security office must keep records safe (compliance).

### 2. How The System Works (user journey)

**Step 1: User searches product**
- The user opens a category or search page.
- The frontend asks backend for product data.
- Backend returns product list from database (often sped up by cache).

**Step 2: User adds to cart**
- User clicks “Add to cart.”
- Backend updates cart in database.
- Cart totals shown immediately.

**Step 3: User goes to checkout**
- System validates address, stock, shipping, discount, tax.
- System creates a “checkout snapshot” so totals don’t unexpectedly change.

**Step 4: Payment**
- User enters card in secure payment provider form (not on our servers).
- Payment provider confirms success/failure.
- Our backend receives secure webhook confirmation and updates order.

**Step 5: Order lifecycle**
- Order becomes PAID, then FULFILLED when shipped.
- User gets email updates.
- Refund/cancellation updates the same order timeline.

Analogy: cart is like a shopping basket, checkout is the cashier scan, payment is card terminal, order lifecycle is receipt + shipping tracker.

### 3. Role of Each Technology

**Django (core)**
- What it does: business logic, data models, admin tools, permissions.
- Why this tool: stable, fast to build with, easy hiring/training.
- Why not alternatives now: micro-frameworks need more custom plumbing.

**Django Ninja (API layer)**
- What it does: clean API endpoints and typed request/response schemas.
- Why this tool: fast, explicit contracts, good docs generation.
- Why not alternatives now: DRF is great but heavier; Ninja is lean for this team.

**React + Next.js**
- What it does: customer-facing website, SSR for SEO/performance, dynamic UI.
- Why this tool: best fit for ecommerce UX and discoverability.
- Why not alternatives now: pure SPA hurts SEO; server-render-first helps catalog growth.

**PostgreSQL + Redis**
- PostgreSQL: reliable system of record (orders, users, carts).
- Redis: fast temporary memory (cache, queue broker, rate limits).
- Why this combo: one for correctness, one for speed.

**AWS services**
- RDS: managed PostgreSQL.
- ElastiCache: managed Redis.
- ECS Fargate: run containers without server maintenance.
- CloudFront + S3: fast global static delivery.
- WAF/Secrets/KMS: security controls.
- Why AWS managed services: fewer ops burdens, faster team delivery.

### 4. Architecture Diagram Explanation

Imagine boxes connected left to right:
1. **Customer Browser** sends request.
2. **CloudFront (CDN)** serves static content or forwards dynamic request.
3. **Next.js App** renders pages and calls APIs.
4. **Django Ninja API** executes business logic.
5. **PostgreSQL** stores durable data.
6. **Redis** serves fast cache and queue broker.
7. **Worker Service** processes background jobs.
8. **Payment Provider** handles card processing; sends webhook back.

**Request flow**: Browser -> CDN -> Next.js -> API -> DB/Cache -> response back.
**Data flow**: Order/payment events -> queue -> workers -> notifications/reporting.

### 5. PM Lens: Tradeoffs & Decisions

- **Speed vs cost**: Managed AWS costs more than DIY VMs, but saves engineering time and incident risk.
- **Simplicity vs scalability**: Modular monolith is simpler now; boundaries allow later service extraction.
- **Build now vs postpone**: Build checkout reliability now; postpone advanced recommendation engine.
- **Vendor lock-in vs delivery speed**: Using AWS/PSP increases lock-in but enables faster launch.

PM rule: choose options that protect revenue path first (catalog -> cart -> checkout -> order).

### 6. Failure Scenarios

1. **Payment timeout**
- Impact: user unsure if charged.
- Detect: spike in pending payments.
- Recover: show “processing” state + webhook reconciliation.

2. **Payment webhook delayed**
- Impact: paid order appears unpaid.
- Detect: aged pending intents.
- Recover: scheduled reconciliation job with PSP API.

3. **DB overload**
- Impact: slow pages, failed checkout.
- Detect: DB CPU/connection saturation.
- Recover: throttle heavy endpoints, add indexes, cache hot queries.

4. **Redis outage**
- Impact: cache miss latency increase; queue delays.
- Detect: Redis health alarms.
- Recover: failover replica; bypass cache paths temporarily.

5. **Inventory race condition**
- Impact: oversold items.
- Detect: negative stock or reserve/commit mismatch.
- Recover: reservation locks + compensating cancellations.

6. **Deployment regression**
- Impact: new errors post-release.
- Detect: error-rate spike after deploy.
- Recover: automatic rollback/blue-green switch.

7. **Third-party shipping API down**
- Impact: shipping quote unavailable.
- Detect: timeout/error alarms.
- Recover: fallback flat-rate option and async recalculation.

8. **CDN misconfiguration**
- Impact: stale prices/content.
- Detect: cache-hit anomalies + user reports.
- Recover: selective cache purge + TTL correction.

9. **Fraud attack / bot surge**
- Impact: fake orders, system stress.
- Detect: abnormal traffic signatures.
- Recover: WAF bot rules, rate limits, risk scoring.

10. **Data deletion request mishandled**
- Impact: GDPR non-compliance risk.
- Detect: audit gaps.
- Recover: DSAR workflow, legal signoff checklist, immutable audit logs.

### 7. KPI & SLO Cheat Sheet

**Product KPIs (business health)**
- Conversion rate: visits -> purchases.
- AOV (Average Order Value): revenue per order.
- Cart abandonment: carts not completed.
- Payment success rate.
- Repeat purchase rate.

**Engineering SLOs (system health)**
- API p95 latency (e.g., <300ms read, <600ms checkout steps).
- Error rate (e.g., <1% non-4xx).
- Availability (e.g., 99.9% checkout endpoints).
- Job delay (queue lag).
- Webhook processing freshness.

Why PM tracks both: KPI tells “are we winning the market?”, SLO tells “is tech helping or hurting conversion?”

### 8. Delivery Plan in PM Language

**Phase 1 (Months 1–3)**
- Goal: foundation ready (catalog/cart baseline).
- Risks: underestimated infra/security setup.
- Dependencies: design system, product data readiness.
- Release criteria: browse/add-to-cart stable + observability active.

**Phase 2 (Months 4–6)**
- Goal: checkout, payment, order lifecycle live.
- Risks: payment edge cases.
- Dependencies: PSP contract + webhook certification.
- Release criteria: end-to-end purchase success meets threshold.

**Phase 3 (Months 7–9)**
- Goal: hardening, GDPR workflows, optimization.
- Risks: launch pressure causing scope creep.
- Dependencies: legal/compliance review and load test signoff.
- Release criteria: SLO pass, runbooks complete, go-live rehearsal done.

### 9. Glossary

- **Idempotency**: same request repeated gives same result (prevents double charge).
- **Queue**: waiting line for background tasks.
- **Eventual consistency**: data may sync with slight delay.
- **RPO**: max acceptable data loss window after incident.
- **RTO**: max acceptable recovery time after incident.
- **SLO**: reliability target (e.g., latency/uptime).
- **CDN**: global cache close to users for faster load.
- **Webhook**: system-to-system callback when an event occurs.
- **Circuit breaker**: temporary stop of failing external calls.
- **Multi-AZ**: duplicated resources across data centers for resilience.

### 10. Stakeholder FAQ (15)

1. **Why not microservices now?** 9-month timeline + 8 engineers favor modular monolith speed.
2. **Can we scale to 120k DAU?** Yes, with caching, autoscaling app tier, and tuned DB.
3. **How do we reduce PCI burden?** Hosted payment components; no card storage.
4. **What if payment provider is down?** Pending states, retries, and reconciliation protect orders.
5. **How do we support GDPR deletion/export?** DSAR workflows + audit logs + retention policies.
6. **What are launch blockers?** Checkout reliability, observability, security controls.
7. **How do we prevent double charges?** Idempotency keys + webhook verification.
8. **What if Redis fails?** Core transactions still work; cache/queue degrade gracefully.
9. **Why do we need async workers?** Faster user response and resilient background processing.
10. **How do we monitor success daily?** KPI dashboard + SLO dashboard with alert thresholds.
11. **Can we add marketplace/sellers later?** Yes, via new domain modules and contract extensions.
12. **Do we have rollback strategy?** Yes, blue/green or rolling rollback with health checks.
13. **How is security managed?** WAF, encryption, secret rotation, least-privilege IAM.
14. **What is biggest technical risk?** Payment/order state correctness under failure.
15. **When do we revisit architecture?** After Phase 3 metrics and post-launch traffic patterns.
