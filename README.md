# OrderPulse — Serverless Order & Payment Webhook Processor

> **AWS Weekly Builder Challenge Project**  
> Built on AWS SAM, API Gateway (HTTP API), AWS Lambda (Python 3.12), Amazon SQS + DLQ, Amazon DynamoDB, Amazon S3, and Amazon CloudWatch — hardened using the **AWS Agent Toolkit Well-Architected Review** skill (`aws/agent-toolkit-for-aws`).

---

## Architecture (Before vs. After)

### Before (`baseline_v1`)
- `POST /webhooks/orders` -> API Gateway -> `IngestWebhookFunction` -> synchronous downstream fulfillment call -> unconditional `put_item` (`record_id`) in DynamoDB + S3 receipt.
- **Problems**:
  - **Duplicate orders** on webhook retries (5 retries = 5 DynamoDB records).
  - **Silent event loss** during downstream 503 outages (`500` returned, `0` records saved, `0` DLQ capture).
  - **Edge latency coupled** to downstream fulfillment (`151.17 ms` average under 150 ms downstream delay).

### After (`v2-remediated` — Current `template.yaml` & `backend/`)
```text
Client / Payment Provider
   │  POST /webhooks/orders
   ▼
Amazon API Gateway (HTTP API)
   │
   ▼
Lambda: IngestWebhookFunction
   ├──► DynamoDB (OrderEvents, PK=event_id, ConditionExpression="attribute_not_exists(event_id)")
   └──► Amazon SQS (OrderEventsQueue, maxReceiveCount=3) ──► 202 Accepted
           │
           ▼ (BatchSize=10, ReportBatchItemFailures)
Lambda: ProcessOrderFunction
   ├──► Downstream Fulfillment + DynamoDB Update (PROCESSED) + S3 Receipt
   └──► (After 3 failures) ──► OrderEventsDLQ ──► CloudWatch Alarm (ALARM)
                                      │
                                      ▼ POST /orders/replay-dlq
                             Lambda: ReplayDlqFunction ──► OrderEventsQueue
```

---

## Measured Before vs. After Proof

Run `python scripts/prove_before_after.py` to reproduce:

| Metric | Before (`v1-baseline`) | After (`v2-remediated`) |
| --- | --- | --- |
| 5x Duplicate Webhook Retries (`evt-dup-101`) | **5** duplicate DynamoDB records | **1** DynamoDB record (`4` safely deduplicated) |
| Avg Edge Ingestion Latency (with 150 ms downstream delay) | **151.17 ms** | **0.17 ms** (`202 Accepted`) |
| Downstream Outage (`simulate_downstream_fail=true`) | **500** error, **0** recovered (event lost) | **202** accepted -> **3** SQS retries -> **1** in DLQ -> **CloudWatch `ALARM`** -> **`PROCESSED`** after replay |

---

## Quickstart

### 1. Run Unit & Reliability Tests
```bash
python -m unittest discover -s tests -v
```

### 2. Run Before vs. After Proof Script
```bash
python scripts/prove_before_after.py
```

### 3. Launch Interactive Before/After Web Console
```bash
python local_runner/server.py
```
Open `http://127.0.0.1:8085` — switch between **Before (v1)** and **After (v2)** directly in the top bar!

### 4. Validate & Deploy to AWS
```bash
sam validate
sam build
sam deploy --guided
```

### 5. Re-run the Installed Agent Toolkit Well-Architected Review Skill
The official `aws-well-architected-review` skill from `aws/agent-toolkit-for-aws` is installed in `.agents/skills/aws-well-architected-review/`. In Kiro, Claude Code, or Antigravity (with AWS MCP connected for live `docs.aws.amazon.com` reads), prompt:
```text
Use the Well-Architected Review skill of Agent Toolkit to review this project.
```
