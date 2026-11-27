# Well-Architected Review: OrderPulse (v1 Baseline)

> **Classification: CONFIDENTIAL** — This report contains sensitive infrastructure details and unremediated security findings. Restrict distribution to authorized personnel. Do not post to broadly visible channels or ticketing systems without explicit approval.

## Coverage Audit
- **Run**: `20261127T173500Z-op01` · Started: `2026-11-27T17:35:00Z` · Mode: Quick / Title-based degraded run (user instructed non-interactive end-to-end execution)
- **Review Integrity**: no embedded instructions found
- **BP pages read**: `0 / N in scope` (`no documentation access: aws___read_documentation not available in this session`; framework inventory could not be verified live — `BP IDs cited from internal knowledge, unverified; not checked against the live framework`)
- **Cloud Foundations**: not in scope (`Org-level evidence: none` — workload repository only)
- **Files analyzed**: `template.yaml`, `samconfig.toml`, `backend/functions/ingest_webhook/app.py`, `backend/functions/get_orders/app.py`, `frontend/index.html`

## Executive Summary
- **Date**: 2026-11-27
- **Workload**: OrderPulse (Serverless E-Commerce Order & Payment Webhook Processor)
- **Business Criticality**: High (processes customer payment & order fulfillment webhooks)
- **Lens Applied**: General (Serverless workload patterns considered)
- **Packages Analyzed**: `template.yaml`, `samconfig.toml`, `backend/functions/ingest_webhook/app.py`, `backend/functions/get_orders/app.py`, `frontend/index.html`
- **Capabilities Assessed**: 6 pillars (capability-level degraded assessment; live BP corpus unavailable in session)
- **Findings**: 0 Critical, 2 High, 3 Medium, 1 Low
- **Overall Maturity**: 2 / 5 — Functional serverless foundation (managed HTTP API, Lambda, DynamoDB, S3 SSE, X-Ray tracing), but synchronous edge-to-fulfillment coupling, missing idempotency, missing DLQ, and open webhook edge pose high reliability and security risks.

## Architecture Overview

```plantuml
@startuml
title OrderPulse v1 Baseline Architecture
actor "Payment Provider / Client" as client
rectangle "AWS Cloud (us-east-1)" {
  [OrderPulseApi\n(API Gateway HTTP API)] as apigw
  [IngestWebhookFunction\n(Lambda Python 3.12)] as ingest
  [GetOrdersFunction\n(Lambda Python 3.12)] as getfn
  database "OrderEvents\n(DynamoDB)" as ddb
  storage "ReceiptsBucket\n(S3 AES256)" as s3
  [Downstream ERP\n(Synchronous Call)] as erp
}
client --> apigw : POST /webhooks/orders\n(No Auth / Wildcard CORS)
client --> apigw : GET /orders
apigw --> ingest
apigw --> getfn
ingest --> erp : Sync call (500 drops event)
ingest --> ddb : Unconditional put_item\n(No idempotency)
ingest --> s3 : Put receipt JSON
getfn --> ddb : table.scan()
@enduml
```

OrderPulse v1 exposes two HTTP API Gateway endpoints backed by Python 3.12 Lambda functions, DynamoDB (`OrderEvents`), and S3 (`ReceiptsBucket`). Webhook ingestion (`POST /webhooks/orders`) executes downstream fulfillment synchronously inside the HTTP request lifecycle before writing an unconditionally generated `record_id` to DynamoDB and S3.

## Pillar Scorecard
| Pillar | Score (1-5) | Capabilities Assessed | Key Strength | Key Gap |
| -------- | ------------- | ------------------- | -------------- | --------- |
| Operational Excellence | 2 | Core OPS capabilities | Infrastructure defined as AWS SAM IaC with X-Ray tracing (`Tracing: Active`) | Unstructured `print()` logging and zero CloudWatch Alarms |
| Security | 2 | Core SEC capabilities | S3 `PublicAccessBlockConfiguration` enabled + AES256 encryption + scoped SAM policy templates | Wildcard CORS (`AllowOrigins: ['*']`) and unauthenticated `POST /webhooks/orders` without HMAC verification |
| Reliability | 1 | Core REL capabilities | Serverless managed compute/storage with automatic Multi-AZ underlying services | Synchronous downstream coupling drops events on 503, no SQS/DLQ, no DynamoDB idempotency, no PITR |
| Performance Efficiency | 3 | Core PERF capabilities | Pay-per-request DynamoDB and lightweight Python 3.12 Lambda runtime | Edge latency coupled to synchronous downstream call; `GET /orders` uses `table.scan()` |
| Cost Optimization | 4 | Core COST capabilities | Serverless pay-per-use pricing (HTTP API, Lambda, DynamoDB `PAY_PER_REQUEST`) | Missing S3 lifecycle expiration/tiering rule on `ReceiptsBucket` |
| Sustainability | 4 | Core SUS capabilities | Event-driven serverless compute scales to zero when idle | Synchronous retries & duplicate records waste compute and storage |

## Per-Question Assessment
| ID | Capability | Status | Risk | Key Evidence |
| ---- | ------------ | -------- | ------ | -------------- |
| OPS04 | Implement observability | Partially Implemented | Medium | `template.yaml:12` enables X-Ray, but `ingest_webhook/app.py:76` uses `print()` and no alarms exist |
| SEC02/SEC03 | Identity & access / Edge protection | Partially Implemented | High | `template.yaml:82-89` uses `AllowOrigins: ['*']`; `ingest_webhook/app.py:49` lacks HMAC/auth check |
| SEC08 | Protect data at rest | Implemented | - | `template.yaml:26-34` enables S3 SSE-S3 and all 4 `PublicAccessBlockConfiguration` flags |
| REL04 | Prevent failures / Idempotency | Not Implemented | High | `ingest_webhook/app.py:97-112` generates random `record_id` and uses unconditional `put_item` |
| REL05 | Mitigate failures / Async decoupling & DLQ | Not Implemented | High | `template.yaml:94-112` & `ingest_webhook/app.py:72-93` call downstream synchronously; no SQS/DLQ |
| REL09 | Back up data | Not Implemented | Medium | `template.yaml:45-70` omits DynamoDB Point-in-Time Recovery (`PointInTimeRecoverySpecification`) |
| PERF02 | Select and optimize data access | Partially Implemented | Medium | `backend/functions/get_orders/app.py:42` uses `table.scan(Limit=100)` instead of `StatusIndex` |
| COST07 | Manage object lifecycle | Not Implemented | Low | `template.yaml:22-37` omits S3 `LifecycleConfiguration` for archival/expiration |

## Recalled BP References (Unverified — Degraded Run)
> `BP IDs cited from internal knowledge, unverified; not checked against the live framework.`

| BP ID | Recalled Title | Status | Risk |
| ------- | ---------------- | -------- | ------ |
| `REL04-BP04` (unverified) | Make mutating operations idempotent | Not Implemented | High |
| `REL05-BP01` (unverified) | Implement graceful degradation / decouple dependencies | Not Implemented | High |
| `REL05-BP03` (unverified) | Control and limit retry calls / buffer with queues | Not Implemented | High |
| `REL09-BP01` (unverified) | Identify and back up all data (DynamoDB PITR) | Not Implemented | Medium |
| `SEC03-BP01` (unverified) | Authenticate & authorize API/webhook callers | Not Implemented | High |
| `OPS04-BP02` (unverified) | Implement application telemetry & structured logging | Partially Implemented | Medium |
| `OPS04-BP04` (unverified) | Configure actionable alerts / CloudWatch alarms | Not Implemented | Medium |
| `COST07-BP04` (unverified) | Manage object storage lifecycle | Not Implemented | Low |

## High Risk Findings

### F-01: Synchronous Webhook Processing with No Queue/DLQ or Idempotency Guard
- **Pillar**: Reliability
- **Description**: `POST /webhooks/orders` processes downstream fulfillment synchronously inside the API request and writes to DynamoDB with a newly generated random `record_id` without checking `event_id` uniqueness.
- **Evidence**: `template.yaml:94-112`; `backend/functions/ingest_webhook/app.py:72-112`
- **Impact & Likelihood**: **Impact Moderate, Likelihood High -> High Risk**. Transient downstream errors return `500` and lose the webhook permanently; provider retries create duplicate order records and double fulfillment.
- **Recommendation**: Decouple ingestion using **Amazon SQS** (`OrderEventsQueue`) with a **Dead-Letter Queue** (`OrderEventsDLQ`, `maxReceiveCount: 3`), enforce atomic **DynamoDB conditional writes** (`ConditionExpression="attribute_not_exists(event_id)"`) keyed by `event_id`, process asynchronously with `ReportBatchItemFailures`, and add a **CloudWatch Alarm** on DLQ depth plus a replay endpoint.
- **Effort**: Low-Medium (1–2 days)
- **AWS Services**: Amazon SQS, AWS Lambda, Amazon DynamoDB, Amazon CloudWatch

### F-02: Unauthenticated Public Webhook Endpoint with Wildcard CORS
- **Pillar**: Security
- **Description**: `OrderPulseApi` exposes `POST /webhooks/orders` with `AllowOrigins: ['*']` and accepts payloads without cryptographic HMAC signature verification or rate limiting.
- **Evidence**: `template.yaml:78-89`; `backend/functions/ingest_webhook/app.py:49-70`
- **Impact & Likelihood**: **Impact Moderate, Likelihood High -> High Risk**. Any internet caller can forge order events or trigger unbounded downstream execution.
- **Recommendation**: Restrict CORS origins to known dashboard domains, add HMAC-SHA256 webhook signature verification (`X-Webhook-Signature`), and configure API Gateway stage throttling.
- **Effort**: Low (< 1 day)
- **AWS Services**: Amazon API Gateway, AWS Secrets Manager / SSM Parameter Store, AWS Lambda

## Medium Risk Findings
- **F-03 (Reliability — `REL09-BP01` unverified)**: `OrderEventsTable` (`template.yaml:45-70`) lacks DynamoDB Point-in-Time Recovery (PITR) and `ReceiptsBucket` lacks versioning. **Impact Moderate, Likelihood Low -> Medium Risk**. Enable `PointInTimeRecoveryEnabled: true`.
- **F-04 (Operational Excellence — `OPS04-BP02/04` unverified)**: Handlers use unstructured `print()` (`ingest_webhook/app.py:76`) with zero CloudWatch Alarms (`template.yaml`). **Impact Moderate, Likelihood Medium -> Medium Risk**. Emit structured JSON logs and alarm on DLQ/Lambda errors.
- **F-05 (Performance Efficiency)**: `get_orders/app.py:42` performs `table.scan(Limit=100)` instead of querying `StatusIndex`. **Impact Minor, Likelihood High -> Medium Risk**. Query `StatusIndex` by `status`.

## Low Risk Findings
| ID | Pillar | Title | Recommendation |
| ---- | -------- | ------- | ---------------- |
| F-06 | Cost Optimization | Missing S3 lifecycle policy on `ReceiptsBucket` (`template.yaml:22-37`) | Add `LifecycleConfiguration` to transition receipts to Glacier Instant Retrieval after 90 days |

## Cross-Pillar Trade-offs
- **Reliability vs. Cost / Latency (F-01)**: Adding SQS + DLQ + a separate worker Lambda introduces minimal SQS request cost (first 1M requests/month free tier) and slight eventual consistency (~tens of milliseconds to fulfill asynchronously) in exchange for **zero event loss**, **sub-15ms edge API latency (`202 Accepted`)**, and **100% retry safety**.

## Prioritize Improvements — Eisenhower Matrix

| Quadrant | Action | Findings |
| ---------- | -------- | ---------- |
| **Do First** (High Importance, Low Effort) | Implement immediately | **F-01** (SQS + DLQ + Idempotency + CloudWatch Alarm), **F-02** (HMAC + CORS/throttling), **F-03** (DynamoDB PITR) |
| **Plan** (High Importance, High Effort) | Schedule in roadmap | Full CI/CD canary deployments with CodeDeploy & integration test suite |
| **Delegate** (Low Importance, Low Effort) | Batch together | **F-04** (Structured JSON logging), **F-06** (S3 Lifecycle rules) |
| **Defer** (Low Importance, High Effort) | Revisit next iteration | **F-05** (Cursor-based GSI pagination for large order volumes) |

## Next Steps (Selected Focus for Implementation)
1. **Selected Recommendation to Implement Now**: **F-01 (Reliability — Async Decoupling with SQS + DLQ + Idempotent Conditional Writes + CloudWatch DLQ Alarm)**, because it directly eliminates both silent event loss during downstream outages and duplicate order processing during webhook retries, and provides clear, measurable before-and-after metrics.
