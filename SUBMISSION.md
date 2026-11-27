# Submission Pack — OrderPulse (AWS Well-Architected Review Challenge)

---

## 1. Short Write-Up (Copy-Ready for Builder Center)

### What I Built
I built **OrderPulse**, a serverless e-commerce order and payment webhook processor on AWS using **AWS SAM**, **Amazon API Gateway (HTTP API)**, **AWS Lambda (Python 3.12)**, **Amazon DynamoDB**, and **Amazon S3**, along with a local AWS runtime emulator, automated unit tests, and an interactive web console for failure simulation.

### What the Agent Toolkit Well-Architected Review Skill Surfaced
I installed the `aws-well-architected-review` skill from `aws/agent-toolkit-for-aws` and ran it against my `v1` baseline (`aws-well-architected-review-report.md`). Among findings across Reliability, Security, and Operational Excellence, the top High-Risk finding (**F-01 — Reliability**) flagged two coupled flaws in `template.yaml` and `backend/functions/ingest_webhook/app.py`:
1. **Synchronous edge-to-fulfillment coupling with no SQS buffer or DLQ**: A transient `503` downstream failure caused `POST /webhooks/orders` to return `500` and permanently drop the webhook event.
2. **Missing idempotency guard**: Every delivery generated a fresh random `record_id` and performed an unconditional DynamoDB `put_item`, creating duplicate order records whenever a payment provider retried a webhook.

### Why I Chose This Recommendation
In payment and order pipelines, **duplicate charges** and **silently dropped orders** are the highest-impact production failures. Fixing **F-01** cleanly with native serverless primitives delivers immediate, measurable reliability gains with minimal operational overhead.

### What I Changed
1. **Decoupled Ingestion with SQS + DLQ (`template.yaml`)**: Added `OrderEventsQueue` (`VisibilityTimeout: 60`, `maxReceiveCount: 3`) redriving failed messages to `OrderEventsDLQ` (`14-day` retention, SQS-managed SSE).
2. **Atomic Idempotency in DynamoDB (`backend/functions/ingest_webhook/app.py`)**: Keyed `OrderEventsTable` by `event_id` and enforced `ConditionExpression="attribute_not_exists(event_id)"` so retries return `200` (`idempotent_replay: true`) without duplicating records or re-queuing work, while new events enqueue to SQS and return `202 Accepted`.
3. **Partial Batch Failure Worker & Replay (`backend/functions/process_order/app.py`, `backend/functions/replay_dlq/app.py`)**: Added an SQS consumer using `ReportBatchItemFailures`, plus `OrderEventsDlqAlarm` (`AWS::CloudWatch::Alarm`) and `POST /orders/replay-dlq` for safe operator recovery.

### Measurable Before & After
Verified with `python scripts/prove_before_after.py` and `python -m unittest discover -s tests -v`:
- **Duplicate retries (5x same `event_id`)**: **5** DynamoDB records (Before) -> **1** DynamoDB record (After)
- **Average edge API latency (150 ms downstream delay)**: **151.17 ms** (Before) -> **0.17 ms** (After)
- **Downstream 503 outage recovery**: **`500` error & event lost** (Before) -> **`202 Accepted` -> 3 SQS retries -> DLQ capture + CloudWatch `ALARM` -> `PROCESSED` after replay (0% event loss)** (After)

---

## 2. Video Script (Under 3 Minutes — Target ~2:30)

- **0:00 – 0:25 | Intro & Baseline Architecture**:
  - Show `README.md` / `baseline_v1/template.yaml` and start `python local_runner/server.py`, opening `http://127.0.0.1:8085` on **Before (v1)**.
  - Explain OrderPulse: a serverless webhook ingestion pipeline built with AWS SAM.
- **0:25 – 1:05 | Prove the "Before" Problems Live**:
  - Click **2. 5x Duplicate Retries**: show DynamoDB jumping to **5 duplicate records** for a single `event_id`.
  - Click **3. Downstream Outage (503)**: show HTTP **500**, **0** records saved, **0** in DLQ — the order event is lost forever.
- **1:05 – 1:40 | The Well-Architected Review & Fix**:
  - Show `.agents/skills/aws-well-architected-review/SKILL.md` and `aws-well-architected-review-report.md` highlighting **F-01 (High Risk — Reliability)**.
  - Briefly show the diff in `template.yaml` (SQS + DLQ + CloudWatch Alarm) and `ingest_webhook/app.py` (DynamoDB `attribute_not_exists(event_id)` + `202 Accepted`) + `process_order/app.py` (`ReportBatchItemFailures`).
- **1:40 – 2:30 | Prove the "After" Result Live**:
  - Switch the UI toggle to **After (v2)** and click **2. 5x Duplicate Retries**: show **1** DynamoDB record and 4 deduplicated `200` responses.
  - Click **3. Downstream Outage (503)**: show **`202 Accepted`**, 3 SQS worker retries in the trace, **1 message in `OrderEventsDLQ`**, and the **CloudWatch Alarm flashing `ALARM`**.
  - Click **4. Replay DLQ Events**: show the order transition to `PROCESSED`, S3 receipt created, DLQ back to `0`, and CloudWatch Alarm back to `OK`.
  - Run `python scripts/prove_before_after.py` in terminal to flash the final metrics table. Wrap up!
