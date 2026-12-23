# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->716<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->169.2<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->62358.3<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->5<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->TODO<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
`terraform apply` created 23 resources covering the serving stack: 7 enabled APIs (`disable_on_destroy = false`), `chat-tf-runner` service account, custom BigQuery reader role and 3 project IAM bindings, datasets `eurecomgpt_tf` and `eurecomgpt_logs`, the `load_tfidf` job, Cloud Run service `chat-tf` with public invoker IAM, alert policy, email notification channel, error log metric, and the BigQuery log sink with writer IAM. It deliberately did not manage the pre-existing GCS bucket (`myproject1-511508-eurecomgpt`), Firestore data, or container images, so `terraform destroy` tears down compute and observability while preserving durable data.
<!--/answer-->


**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
During load testing against Cloud Run, `20`-client runs hit heavy `429` throttling because cold starts on 1 vCPU stalled requests while instances scaled up. I checked Cloud Run latency and `phase6_loadtest.json` and enabled `startup_cpu_boost = true` on `google_cloud_run_v2_service.chat` via `terraform apply` (0 added, 1 changed, 0 destroyed). After that, `6 clients × 420s` completed 716 requests with 0 errors and a peak of 5 instances.
<!--/answer-->


---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
In `main.tf`, `max_instance_request_concurrency = 5` forced Cloud Run to scale out once concurrent requests exceeded 5 per container, reaching a peak of 5 instances during the `6 × 420s` load test (716 requests, 0 errors). With Cloud Run's default concurrency of 80, a single container would have tried to absorb all 6 concurrent CPU-bound `/chat` requests simultaneously instead of scaling out, causing severe queuing and timeouts. The 62,358.3 ms p99 latency comes from `/chat` (33 requests, p50 44,579.4 ms, max 102,793.6 ms), which saturates 1 vCPU during inference, while `/health` (p50 127.2 ms) and `/history` (p50 198.6 ms) stay fast until queued behind cold starts.
<!--/answer-->


**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
Query:
```sql
SELECT
  REGEXP_EXTRACT(httpRequest.requestUrl, r'^https?://[^/]+(/[^?]*)') AS path,
  COUNT(*) AS n,
  COUNTIF(httpRequest.status >= 400) AS errors,
  ROUND(AVG(httpRequest.latency) * 1000, 1) AS avg_ms,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(50)] * 1000, 1) AS p50_ms,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(95)] * 1000, 1) AS p95_ms,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)] * 1000, 1) AS p99_ms
FROM `myproject1-511508.eurecomgpt_logs.run_googleapis_com_requests`
WHERE httpRequest.latency IS NOT NULL
GROUP BY path
ORDER BY n DESC
```

Result row:
| /chat | 314 | 51 | 67161.2 | 60430.6 | 150553.3 | 292717.3 |
<!--/answer-->


---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
At 1,000× load, the single-CPU Cloud Run `/chat` inference endpoint would fail first: each `/chat` call already takes ~44.6 s median (up to 102.8 s) on 1 vCPU with `max_instance_request_concurrency = 5`, so traffic spikes would immediately hit instance-cap queuing, `429` throttling, and request timeouts before Firestore or BigQuery hit their limits. I would detect it via Cloud Monitoring alerts on `run.googleapis.com/request_count` (4xx/5xx rate), `request_latencies` p95/p99, and `container/instance_count` pinned at max. The first change would be moving inference to GPU/dedicated serving (or quantized/batched model serving) and raising/autoscaling compute capacity horizontally across multiple regions.
<!--/answer-->

