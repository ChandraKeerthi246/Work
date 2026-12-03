# E2E Telemetry: AWS Lambda CloudWatch integration ("Enable new AWS Lambda service" banner)

| | |
|---|---|
| **Area** | WCCS observability, Dynatrace, E2E telemetry |
| **Scope** | CDB lambdas (AWS, ca-central-1) |
| **Status** | Not enabled. Recorded as a known gap. |
| **Last updated** | Dec 3, 2026 |

## 1. Summary

- On lambda pages, Dynatrace shows a banner: **"New AWS Lambda cloud service is not monitored"** with the option **"Enable new AWS Lambda service"**.
- The banner does **not** mean the lambda is unmonitored. Our lambdas are monitored by OneAgent through the lambda layer (traces, response time, failure rate) and by the classic **AWS Lambda (built-in)** CloudWatch integration (API polling).
- The banner offers the newer **AWS Lambda** cloud service, which adds async, dead-letter, and stream/Kafka lag metrics.
- It is **not being enabled**. It relates to the Gen-3 SaaS-to-SaaS CloudWatch integration, which has not been approved at BMO. We record the missing metrics as a known gap and use the workarounds in section 7.

## 2. What the banner means

- Example: `SCCG-ESign-CDK-prod-SilentSign` (ca-central-1, Node.js, CloudWatch integration `Prd02_AWS`).
- This lambda has full OneAgent data (spans, traces, response time, failure rate) and built-in CloudWatch metrics.
- The banner only says that the **new** AWS Lambda cloud service is not configured for this account. It is a prompt to switch integrations, not an alert.

## 3. Current setup

| Source | What it gives | Notes |
|---|---|---|
| **OneAgent lambda layer** | Spans/traces, response time, failure rate, ERROR logs | Spans kept 10 days. Layer setting `DT_LOG_COLLECTION_FILTER_MIN_LEVEL=ERROR` ships only ERROR logs. |
| **AWS Lambda (built-in)**, API polling | Reliability, ConcurrentExecutions, Duration, Errors (failed invocations / rate), Invocations, Throttles | Metric keys `builtin:cloud.aws.lambda.*` |
| **OpenPipeline metrics** (CDB Mod) | `service.cdbmod.request_count_v2`, `service.cdbmod.response_time` | Derived from spans. Kept ~15 months by default. |

## 4. The new "AWS Lambda" cloud service

### 4.1 What it adds
Monitors the `AWS/Lambda` CloudWatch namespace. Dimensions: FunctionName, Resource, Region. Extra metrics compared to built-in:

| Metric | What it shows |
|---|---|
| AsyncEventsReceived, AsyncEventAge, AsyncEventsDropped | Async (e.g. SNS) events queued, how long they waited, and how many were dropped |
| DeadLetterErrors | Failures sending events to the dead-letter queue |
| DestinationDeliveryFailures | Failures delivering to on-success/on-failure destinations |
| IteratorAge | Age of the last record read from a stream |
| OffsetLag | Kafka/MSK consumer lag |
| PostRuntimeExtensionsDuration | Time spent in extensions after the function returns |
| ProvisionedConcurrencyInvocations, ProvisionedConcurrencySpilloverInvocations, ProvisionedConcurrencyUtilization, ProvisionedConcurrentExecutions | Provisioned concurrency usage |
| RecursiveInvocationsDropped | Invocations stopped by recursive-loop detection |
| UnreservedConcurrentExecutions | Concurrency used by functions without reserved concurrency |

Errors, Invocations, Duration, Throttles and ConcurrentExecutions carry over.

### 4.2 What it replaces
- While the new service is configured, **AWS Lambda (built-in) cannot be on**. It is a replacement, not an addition.
- The `builtin:cloud.aws.lambda.*` keys stop. Any dashboards, tiles or SLOs using them must be reworked.
- There is no preset dashboard for the new service.

### 4.3 Prerequisites (per Dynatrace documentation)
- ActiveGate (Environment ActiveGate on EC2 for role-based access).
- Updated IAM monitoring policy, including `lambda:ListFunctions`, plus the base permissions: `cloudwatch:GetMetricData`, `cloudwatch:GetMetricStatistics`, `cloudwatch:ListMetrics`, `sts:GetCallerIdentity`, `tag:GetResources`, `tag:GetTagKeys`, `ec2:DescribeAvailabilityZones`.
- Reachable endpoint `lambda.<region>.amazonaws.com`.

## 5. Why it is not enabled (status)

- Per Eugene Chuang (Dec 3): this relates to the **Gen-3 SaaS-to-SaaS CloudWatch integration**.
- BMO currently uses **API polling** to bring CloudWatch metrics into Dynatrace.
- EMT could not get approval to promote SaaS-to-SaaS. The CE team (Fisseha) does not agree with the approach.
- **Decision: not enabled. Do not raise a CR for it. Record as a known gap.**

## 6. Impact on E2E telemetry (gaps)

| Gap | Affected CDB flow | Effect |
|---|---|---|
| No async event metrics (received / age / dropped) | OTP: SNS-triggered lambdas RenderTemplate, DeliverSMS, MobilePush (no API gateway) | Dropped or undelivered OTP events are not visible |
| No DLQ / destination failure metrics | Async lambdas | Failed async deliveries are not visible |
| No Kafka/MSK lag (OffsetLag) | Party row (runs from Kafka consumers) | Consumer lag / backlog is not visible |
| Logs: ERROR level only | All lambdas with the layer | A 5xx span may have no matching log; full logs only in CloudWatch |
| Span retention 10 days | All lambdas | Trace drill-down older than 10 days is not possible |

## 7. Workarounds in use

- **Built-in CloudWatch metrics:** Errors and Throttles per function (`builtin:cloud.aws.lambda.*`).
- **OneAgent spans / service metrics:** response time and failure rate per lambda.
- **OpenPipeline metrics** (`service.cdbmod.*`): long-term request count, response time and status codes.
- **"Failed traces" link** per lambda on the dashboard, to the service failures page (no broad span query).
- **CloudWatch** directly for full logs and async/DLQ details.

## 8. Open questions

1. Is there an approved path to get async/DLQ/OffsetLag metrics into Dynatrace without the SaaS-to-SaaS integration?
2. Who owns the decision if the SaaS-to-SaaS approval is revisited?
3. If enabled later, which dashboards/SLOs use `builtin:cloud.aws.lambda.*` and need rework?
4. Can the banner be hidden or acknowledged so teams do not read it as "unmonitored"?
