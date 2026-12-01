# Production practices reference

Shared reference for hmm-design-review, hmm-discuss, hmm-design and hmm-mentor.
Use it for pattern names, the checklist, and the "Rujukan" column. Cite the
pattern name plus its source, e.g. "idempotency key — DDIA ed. 2". Review the
sources yearly; last researched 2026.

Default stance: the simplest thing that holds at the current scale. Move up a
level only when the signal shows up, measured, not guessed.

## Patterns by area

Format: **Pattern** — problem it solves · use when · signal to move up · source.

### Business and domain
- **Invariant** — rules that must always hold · every feature touching money, stock, quota, reports · — · DDIA, FoSA
- **State machine** — illegal status jumps (paid → pending) · anything with a lifecycle: order, payment, job · many states owned by different teams → split by domain boundary · FoSA
- **Domain boundary / bounded context** — one model meaning different things to different teams · two teams define the same word differently · → modular monolith · FoSA
- **ADR (architecture decision record)** — forgotten "why" · any heavy, hard-to-reverse decision · — · FoSA

### Data correctness
- **Constraint in the database** (unique, foreign key, check) — app bugs writing bad data · always, before app-level checks · — · DDIA
- **Transaction / ACID, isolation level** — half-written changes · multi-row writes that must succeed together · contention or long locks → shorter transactions, queue · DDIA
- **Atomic conditional update** (e.g. stock = stock - 1 where stock > 0) — race on the last item · contested counters · DB hot row at peak → reservation in cache + reconciliation · DDIA
- **Optimistic vs pessimistic locking** — lost updates · optimistic when conflicts are rare, pessimistic when frequent · — · DDIA
- **Money as integer or decimal, never float; price snapshot on the order line** — rounding errors, history changing · always · — · DDIA
- **Reconciliation** — two systems silently disagreeing (payment gateway vs orders, ERP vs sales) · any data copied between systems · manual reconciliation weekly+ → automated with control totals · Release It!, Kimball
- **Control totals** (row count and amount per batch) — silent missing data · every import, sync, pipeline run · — · Kimball
- **Snapshot / versioned result** — past reports changing silently · results people sign off on · — · Kimball

### Failure and retries
- **Timeout on every outbound call** — one slow dependency freezing everything · always · — · Release It!
- **Retry with exponential backoff and jitter** — transient failures; retry storms · idempotent operations only · retries pile up → circuit breaker · Release It!, SRE Book
- **Idempotency key** — double click, duplicate webhook, retry creating a second record · any create/charge/send triggered by a network call · — · DDIA, Stripe API design
- **Circuit breaker** — hammering a dependency that is down · a dependency that fails often or slowly · — · Release It!
- **Queue + worker, dead letter queue** — slow work blocking users; poison messages · work over a few seconds, or spikes · queue backlog grows → more workers, backpressure · DDIA
- **Outbox pattern** — DB write succeeded, event/message lost · a DB change must reliably trigger another system · high volume → CDC · DDIA
- **Fail-open vs fail-closed** — wrong default when a check errors (OWASP 2025: mishandling of exceptional conditions) · decide per check: security fails closed · — · OWASP Top 10:2025
- **Saga** — multi-step process across services without one transaction · only after services are split · — · FoSA, DDIA

### Load and scale
- **Measure first: p50/p95/p99 latency, throughput, load test** — guessing the bottleneck · before any scaling work · — · SRE Book
- **Usual order:** measure → fix query and index → cache → async → bigger server → more instances → read replica → partition/shard. Stop at the first step that holds.
- **Index + query plan, avoid N+1** — slow reads · first fix for slow pages · write cost grows → fewer, better indexes · Use The Index, Luke
- **Cache with TTL; plan invalidation and stampede** — repeated expensive reads · read-heavy, tolerant of slight staleness · — · DDIA
- **Stateless app + load balancer** — cannot add instances · before horizontal scaling · — · FoSA
- **Read replica (watch replication lag)** — read load on the primary · reads dominate and can tolerate lag · — · DDIA
- **Rate limiting, waiting room** — spikes and bots · flash sales, public endpoints · — · SRE Book
- **Modular monolith before microservices** — premature distribution · default architecture · team or deploy cadence conflicts, measured scaling need → extract one service · FoSA

### Data pipelines (OLAP)
- **Medallion (bronze/silver/gold)** — raw and cleaned data mixed · warehouse with several sources · — · Kimball, dbt docs
- **Grain written down** — double counting · every fact table · — · Kimball
- **Idempotent pipeline, incremental load, backfill plan** — reruns changing numbers · every scheduled pipeline · — · Kimball, DDIA
- **Data quality tests, severity warn vs error** — bad data passing silently, or one bad row stopping all reports · every model; error only for broken invariants · — · dbt docs
- **Freshness alert, lineage** — stale dashboards nobody notices · every source feeding a report · — · dbt docs
- **Master/reference data, single source of truth, data stewardship** — the same list (brands, SKUs) maintained in many places · lists used by more than one layer · non-IT owners must edit → editable table with UI · DAMA-DMBOK

### Security
- **Authorization checked on the server (broken access control is #1)** — users reading others' data · always · — · OWASP Top 10:2025
- **Least privilege, secrets out of code, audit trail** — leaked keys, untraceable changes · always · — · OWASP Top 10:2025
- **Input validation at trust boundaries, including file uploads** — bad files parsed silently, injection · every upload and public input · — · OWASP Top 10:2025
- **Supply chain: lockfile committed, dependency audit, review packages AI adds** — malicious or abandoned packages · always · — · OWASP Top 10:2025

### Operations
- **Structured logs, metrics, tracing (OpenTelemetry), alerts with an owner** — finding out from customers · production features · — · SRE Book, OpenTelemetry docs
- **SLI/SLO, error budget** — arguing about "reliable enough" · user-facing critical paths · — · SRE Book
- **Backup with tested restore, RPO/RTO** — backups that do not restore · any data you cannot recreate · — · SRE Book
- **Expand-contract migration, rollback plan, feature flag / kill switch** — deploys breaking running traffic · schema changes, risky launches · — · SRE Book, Release It!
- **Runbook, postmortem** — repeated incidents · after the first incident · — · SRE Book

### AI features
- **Structured output + validation** — free text breaking downstream code · any AI output consumed by code · — · AI Engineering
- **Evals: golden set, regression on prompt/model change** — silent quality drops · before shipping and on every change · — · AI Engineering
- **Guardrails, prompt injection defense, least privilege for tools (excessive agency)** — the model doing what it should not · any tool-using or user-facing AI · — · OWASP LLM Top 10 2026, OWASP Agentic Top 10
- **Fallback when the provider fails; token and cost limits** — outages and runaway cost · production AI features · — · AI Engineering

## Production checklist

- [ ] Normal flow and exceptions approved by the process owner
- [ ] Invariants enforced in the database or code, and tested
- [ ] Duplicate actions are safe; every outbound call has a timeout
- [ ] Authorization checked on the server
- [ ] Logs, alerts, and the person who responds are clear
- [ ] Restore tested; rollback available
- [ ] Peak load estimated and tested
- [ ] Monthly cost estimated
- [ ] New dependencies checked; lockfile committed
- [ ] AI features have evals, action limits, and a fallback

## Reviewing AI-written work

- Before: write the flow, invariants, acceptance criteria, and what must never happen.
- After: prove it with tests and break-and-measure experiments, not the agent's explanation. Read money, auth and deletion paths yourself.
- Red flags: new dependency without a reason, try/catch that swallows errors, queries inside loops, authorization only in the frontend.

## Sources

- DDIA: *Designing Data-Intensive Applications*, 2nd ed. (2026), Kleppmann & Riccomini
- FoSA: *Fundamentals of Software Architecture*, 2nd ed. (2025), Richards & Ford
- *Release It!*, Michael Nygard
- SRE Book: Google, sre.google
- OWASP Top 10:2025, owasp.org/Top10/2025
- OWASP Top 10 for LLM Applications 2026 and Top 10 for Agentic Applications, genai.owasp.org
- OpenTelemetry docs, opentelemetry.io
- *AI Engineering* (2025), Chip Huyen
- Kimball: *The Data Warehouse Toolkit*, Kimball & Ross
- dbt docs, docs.getdbt.com
- DAMA-DMBOK (data management)
- Use The Index, Luke, use-the-index-luke.com
