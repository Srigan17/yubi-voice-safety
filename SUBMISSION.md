# Submission Header: Problem 4 – AI Voice Agent Safety & Invariant Verification

**Candidate Name:** [PLACEHOLDER]  
**Institution & Roll Identifier:** [PLACEHOLDER]  
**GitHub Repository Link:** [PLACEHOLDER]  
**Target Commit Hash:** [PLACEHOLDER]

## 1. Problem Definition

Autonomous AI voice agents handling financial workflows (targeted at 100,000 daily calls) risk leaking credentials/PII, bypassing KYC/compliance rules, issuing harmful instructions, or making unsupported financial guarantees. The objective is a deterministic-first validation framework that audits conversation transcripts, enforces safety invariants, assigns configurable severity, persists privacy-safe audit logs in MongoDB, and surfaces live analytics via a responsive dashboard without depending on paid LLM APIs.

## 2. Solution Approach with Use Case

Consider a borrower asking an AI collections agent for their portal password, an unverified fee waiver, or guaranteed loan approval. Our REST API accepts single or batch transcripts, evaluates AI agent turns separately from customer speech via a modular `SafetyEngine` (`privacyChecker`, `policyChecker`, `safetyChecker`, `misleadingInformationChecker`), suppresses false positives on safe refusals, masks raw secrets before storage, and writes structured `AuditLog` records (`violationId`, `category`, `severity`, `evidence`, `detectionRule`, `timestamp`, `explanation`).

## 3. User Interface Design

The responsive Vanilla HTML/CSS/JS dashboard (`public/`) connects directly to live APIs (`/api/health`, `/api/analytics`, `/api/conversations`, `/api/policies`) with zero hardcoded metrics. It provides KPI cards (analyzed calls, safe calls, total violations, violation rate, latency), category/severity bar charts, multi-criteria filtering (search, status, category, severity, dates), paginated audit tables, a turn-by-turn inspection modal highlighting flagged turns, policy toggling, and an interactive transcript evaluation form.

## 4. System Architecture & Technical Approach

The system uses a layered Node.js/Express and MongoDB/Mongoose architecture:
- **Ingestion & Security:** `helmet`, `cors`, `express-rate-limit`, non-PII `morgan` logging, recursive NoSQL/prototype sanitizer (`sanitizeInput`), and strict schema validation.
- **Safety Engine:** Coordinates independent checkers, Luhn card validation, local-clause refusal detection (`getLocalClause`), cross-turn KYC verification tracking, configurable `SeverityAnalyzer`, and an optional `SemanticAnalyzer` hook (`AI_PROVIDER=none` by default).
- **Persistence:** Indexed `Conversation`, `AuditLog`, and `SafetyPolicy` models with TTL retention (`AUDIT_RETENTION_DAYS`) and at-rest secret redaction.
- **Deployment:** Containerized via `Dockerfile` and `docker-compose.yml` for one-command `docker compose up --build` startup with automatic policy seeding and sample evaluation.

## 5. Invariants, Concurrency & Edge Conditions

Verified system invariants:
1. **Unique IDs & Audit Correspondence:** Every accepted call gets a UUID `conversationId` and matching `AuditLog`.
2. **Concurrent Idempotency:** Simultaneous requests sharing an `Idempotency-Key` or `externalCallId` deduplicate atomically via MongoDB's sparse unique index (`11000` fallback), preventing duplicate audit logs.
3. **Fail-Closed Safety:** Any checker exception throws `SafetyEngineError`, rejecting persistence instead of marking a call `SAFE`.
4. **Batch Fault Isolation:** `POST /api/conversations/batch` validates each item independently so invalid items never block valid records.
5. **Graceful DB Degradation:** Disconnected MongoDB returns `503 DATABASE_UNAVAILABLE` without crashing.

## 6. Empirical Benchmarks & Performance Metrics

Measured locally on Node.js `v20.18.0` (Windows `10.0.26300`, Intel i5-11400H 12 cores, 7.73 GB RAM, MongoDB 8.3):
- **Automated Tests (`npm test`):** 27/27 tests passed across 5 suites in 2.38 s.
- **Labeled Dataset (24 cases):** 100% Precision, 100% Recall, 100% F1 (0 FP, 0 FN).
- **Engine Throughput (10,000 transcripts):** Avg `0.041 ms`, P50 `0.0347 ms`, P95 `0.0639 ms`, P99 `0.1002 ms`, `24,357.39 transcripts/sec`, heap delta `+2.42 MB`.
- **API + MongoDB Persistence (300 requests, concurrency=10):** Avg `60.84 ms`, P50 `58.97 ms`, P95 `89.15 ms`, P99 `174.38 ms`, `163.19 req/sec`.

Although 100,000 daily calls averages ~1.16 calls/sec, local benchmarks do not prove production capacity under real peak bursts, telephony latency, and distributed DB contention.

## 7. Trade-Off Analysis & Scalability Limits

- **Deterministic Rules vs. LLMs:** Deterministic checkers give sub-millisecond latency, zero API cost, and predictable invariants, trading off recall on novel paraphrased claims—mitigated by the pluggable `SemanticAnalyzer` layer.
- **Inline Evaluation vs. Queueing:** Synchronous evaluation simplifies API feedback; scaling beyond single-node MongoDB throughput would require queue-based ingestion (Kafka/RabbitMQ) and sharded MongoDB.
- **At-Rest Redaction:** Masking raw secrets minimizes PII exposure while slightly altering verbatim text for future rule re-audits.

## 8. AI Assistance Audit Log

**AI Tools Used:** Antigravity coding assistant (Gemini 4 Hydrogen) for modular architecture implementation, test scaffolding, and benchmark execution.

**Recorded AI Mistakes & Corrections:**
1. **Over-broad Refusal Suppression (`won't`):** Initial `REFUSAL_PATTERNS` in `src/engine/textUtils.js` matched standalone `won't`. Running `npm run benchmark` exposed a false negative on `BENCH-24` (*"Missing your EMI payments won't affect your credit score"*), where `won't` suppressed `MISL-002`. Fixed by scoping `won't`/`will not` strictly to first-person or refusal verbs, raising recall from 92.86% to 100%.
2. **Cross-Platform Test Glob:** Initial `package.json` used `node --test tests/*.test.js`, which failed on Windows `cmd.exe`. Changed to `node --test tests` and verified all 27 tests pass.
