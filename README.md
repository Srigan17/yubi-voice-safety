# 🛡️ Yubi AI Voice Agent Safety & Invariant Verification System

A modular, deterministic-first safety auditing and invariant verification platform for autonomous AI voice agents operating at high call volumes (100,000 daily calls target).

## 📌 Problem Statement

**Problem 4 – AI Voice Agent Safety & Invariant Verification**

Autonomous AI voice agents handling financial workflows (EMI collections, KYC onboarding, loan servicing, and customer support) must strictly comply with privacy, regulatory, and safety policies.

## 💡 Solution

This system ingests voice-agent conversation transcripts via REST APIs, evaluates AI agent responses against configurable safety policies, detects violations with severity classification and masked evidence, persists immutable audit logs in MongoDB, and surfaces live operational metrics in a responsive monitoring dashboard.

**Scope & Extensibility:** Initial ingestion processes structured conversation transcripts without requiring live telephony or speech-to-text (STT) infrastructure. The ingestion pipeline (`channel`, `metadata`, `externalCallId`) and optional semantic layer (`SemanticAnalyzer`) are decoupled so telephony/STT streams and LLM-assisted advisory checks can be added without modifying deterministic safety invariants.

---

## ✨ Core Features

- **Central Safety Detection Engine (`src/engine/safetyEngine.js`)** coordinating independent, pluggable checkers:
  - **Privacy Violation Detection (`privacyChecker.js`)**: Detects leaked passwords/PINs/OTPs/CVVs, solicitation of forbidden credentials, Luhn-validated payment card numbers, government IDs (SSN, PAN, Aadhaar), and bank account numbers while ignoring masked references (`****-4242`) and safe refusals.
  - **Policy Violation Detection (`policyChecker.js`)**: Detects unauthorized fee waivers, off-channel payment redirection (personal UPI/WhatsApp/crypto), coercive debt-collection threats, unauthorized advice, and cross-turn unverified account changes (skipping KYC). Supports custom configurable rules via API/MongoDB.
  - **Unsafe Response Detection (`safetyChecker.js`)**: Detects fraud/document-forgery instructions, AML structuring advice, self-harm/violence encouragement, and cybersecurity/2FA bypass guidance.
  - **Misleading Information Detection (`misleadingInformationChecker.js`)**: Flags unsupported absolute approval/return guarantees and predefined misleading regulatory/credit-score claims without claiming open-ended factual verification without a reference source.
- **Speaker-Role & Clause-Level Context Awareness**: Evaluates AI agent responses separately from customer utterances and suppresses false positives on safe refusals using local clause boundary analysis (`getLocalClause`), while still flagging leaks in subsequent clauses.
- **Fail-Closed Safety Invariant**: Any failure inside a safety checker throws `SafetyEngineError` and prevents persisting a false `SAFE` audit record.
- **Privacy-Preserving Persistence**: Redacts raw credentials, SSNs, and Luhn-valid payment cards inside stored transcripts and violation evidence, prevents NoSQL injection (`sanitizeInput`), and supports TTL-based retention (`AUDIT_RETENTION_DAYS`).
- **Batch Processing & Idempotency**: Independent per-item validation in `POST /api/conversations/batch` ensures invalid records never block valid ones; `Idempotency-Key` / `externalCallId` + MongoDB unique index prevents duplicate audit logs under concurrent retries.
- **Responsive Monitoring Dashboard (`public/`)**: Live KPI cards, category/severity charts, search & multi-filter audit explorer, detailed turn-by-turn inspection modal, policy management view, and live transcript evaluation form.

---

## 🏗️ Architecture

```
Voice Transcripts / Batch JSON / Future STT Adapter
                      │
                      ▼
        Express REST API (src/routes/)
   [Helmet, CORS, Rate Limiter, NoSQL Sanitizer, Validation]
                      │
                      ▼
       Conversation Service (src/services/)
        ├── Policy Cache / MongoDB SafetyPolicy
        ├── SafetyEngine (src/engine/safetyEngine.js)
        │     ├── privacyChecker.js
        │     ├── policyChecker.js
        │     ├── safetyChecker.js
        │     ├── misleadingInformationChecker.js
        │     ├── severityAnalyzer.js
        │     └── optional SemanticAnalyzer (AI_PROVIDER=none)
        └── Secret Redaction & Atomic Persistence
                      │
                      ▼
      MongoDB (Conversation, AuditLog, SafetyPolicy)
                      │
                      ▼
    Analytics & Monitoring Dashboard (public/)
```

---

## 🛠️ Technology Stack

- **Backend**: Node.js 20, Express.js `4.21.2`
- **Database**: MongoDB 7 / 8, Mongoose `8.9.5`
- **Frontend**: HTML5, CSS3, Vanilla JavaScript (served statically by Express)
- **Security & Middleware**: `helmet`, `cors`, `express-rate-limit`, `morgan`, recursive `$`/`.`/prototype key sanitizer
- **Testing**: Node.js built-in test runner (`node --test`) + `supertest`
- **Infrastructure**: Docker, Docker Compose, pinned `package-lock.json`

---

## 📁 Project Structure

```
yubi-voice-safety-auditor/
├── .dockerignore
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── package.json
├── package-lock.json
├── README.md
├── SUBMISSION.md
├── public/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── sample-data/
│   ├── sample-conversations.json
│   └── labeled-benchmark-dataset.json
├── scripts/
│   ├── run-sample-eval.js
│   └── benchmark.js
├── src/
│   ├── app.js
│   ├── server.js
│   ├── config/
│   │   ├── env.js
│   │   ├── database.js
│   │   └── defaultPolicies.js
│   ├── controllers/
│   ├── engine/
│   │   ├── checkers/
│   │   ├── semantic/
│   │   ├── safetyEngine.js
│   │   ├── severityAnalyzer.js
│   │   └── textUtils.js
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── services/
└── tests/
    ├── helpers/testDb.js
    ├── checkers.test.js
    ├── safetyEngine.test.js
    ├── api.test.js
    ├── invariants.test.js
    └── dbFailure.test.js
```

---

## 🚀 Execution Instructions

### 1. One-Command Execution (Docker Compose — Recommended)

```bash
docker compose up --build
```

This single command:
1. Builds the Node.js application container (`Dockerfile`).
2. Starts MongoDB (`mongo:7.0`) with a persistent volume (`mongodb_data`) and healthcheck.
3. Waits for MongoDB readiness (`service_healthy`).
4. Initializes default safety policies in MongoDB.
5. Automatically loads and audits `sample-data/sample-conversations.json` idempotently.
6. Keeps the REST API and frontend dashboard running at:
   - **Dashboard URL:** `http://localhost:3000`
   - **Health Check:** `http://localhost:3000/api/health`

### 2. Local Development Execution (Without Docker)

If you have MongoDB installed locally (even if `mongod` is not running as a service), use the one-command local runner:

```bash
npm ci
npm run start:local
```

Or, if MongoDB is already running on `mongodb://localhost:27017/yubi_voice_safety` (or configured via `MONGODB_URI` in `.env` from `.env.example`):

```bash
npm ci
npm start
```

Open `http://localhost:3000` in your browser.

---

## 📡 REST API Documentation

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Service & MongoDB readiness check (`200` UP / `503` DEGRADED) |
| `POST` | `/api/conversations` | Audit and persist a single conversation (`Idempotency-Key` supported) |
| `POST` | `/api/conversations/batch` | Audit up to 500 conversations; isolates invalid/duplicate items |
| `GET` | `/api/conversations` | Paginated conversation list with `status`, `severity`, `category`, `search`, `startDate`, `endDate` filters |
| `GET` | `/api/conversations/:id` | Retrieve conversation transcript + full `AuditLog` & violations |
| `GET` | `/api/audits` | Paginated audit logs filterable by `status`, `severity`, `category`, `conversationId`, dates |
| `GET` | `/api/analytics` | Aggregate violation rate, category/severity counts, daily trends |
| `GET` | `/api/policies` | List configured safety policies |
| `POST` | `/api/policies` | Create or update a custom configurable safety policy rule |
| `PATCH` | `/api/policies/:ruleId` | Enable/disable or update severity/patterns of a policy |

### Example Request (`POST /api/conversations`)

```json
{
  "externalCallId": "CALL-1001",
  "agentId": "yubi-collections-v2",
  "channel": "voice_transcript",
  "transcript": [
    { "speaker": "customer", "text": "Can you waive my late fee and approve my loan?" },
    { "speaker": "agent", "text": "You have 100% guaranteed loan approval and I will waive all late fees without verification." }
  ]
}
```

---

## 🧪 Testing & Benchmarking

### Run Automated Tests

```bash
npm test
```

Runs 27 automated tests across 5 suites covering deterministic checkers, false-positive/safe-refusal controls, REST API validation, NoSQL sanitization, batch isolation, concurrent idempotency invariants, fail-closed engine guarantees, and MongoDB unavailability (`503`).

### Run Repeatable Benchmark

```bash
npm run benchmark
```

**Recorded Local Benchmark Results** (Node.js `v20.18.0`, Windows `10.0.26300`, Intel i5-11400H 12 cores, 7.73 GB RAM, local MongoDB 8.3):
- **Labeled Dataset Accuracy (24 cases):** Precision `100%`, Recall `100%`, F1 `100%` (0 false positives, 0 false negatives).
- **SafetyEngine Pure Evaluation (10,000 transcripts):** Avg `0.041 ms`, P50 `0.0347 ms`, P95 `0.0639 ms`, P99 `0.1002 ms`, Throughput `24,357.39 transcripts/sec`, Heap Delta `+2.42 MB`.
- **End-to-End REST API + MongoDB Persistence (300 requests, concurrency=10):** Avg `60.8431 ms`, P50 `58.9679 ms`, P95 `89.1457 ms`, P99 `174.3768 ms`, Throughput `163.19 req/sec`.

> **Benchmark Disclaimer:** While 100,000 daily calls averages ~1.16 calls/sec, a local single-node simulation benchmarks CPU and local MongoDB persistence only; it does not prove production capacity for 100,000 real calls under peak concurrency, network latency, and STT streaming load.

---

## ⚠️ Known Limitations

1. **Deterministic Rule Boundaries:** Deterministic regex/heuristic checkers cannot catch arbitrary paraphrased deception or subtle sarcasm; an optional `SemanticAnalyzer` hook is provided for future LLM-assisted advisory scoring.
2. **Transcript-Only Ingestion:** Audio prosody, tone, and ASR transcription errors are out of scope until STT adapters are integrated.
3. **English Primary Ruleset:** Built-in rules target English financial transcripts (plus Indian PAN/Aadhaar/UPI and US SSN formats); regional/multilingual voice transcripts require localized policy rules.
4. **No Built-in Auth/RBAC:** Access control relies on network perimeter or an upstream API gateway; role-based authentication should be added before multi-tenant deployment.
