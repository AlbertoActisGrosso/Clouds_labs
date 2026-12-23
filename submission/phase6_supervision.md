# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
Gemini (web/chat assistant) used interactively alongside Cloud Shell; I executed every command myself after reviewing it, using `phase-6-capstone/agent/policy.json` as my manual approval boundary before running Terraform, `gcloud`, or `bq`.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
I impersonated `agent-operator@myproject1-511508.iam.gserviceaccount.com` with the least-privilege roles needed for Cloud Run, BigQuery, Logging, Monitoring, and Service Usage. I deliberately withheld `roles/resourcemanager.projectIamAdmin` (and Owner/Editor) so the agent could not silently grant itself broader permissions or expose project data by modifying project-level IAM policies.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
In the repaired `phase-6-capstone/agent/policy.json`, I split commands into `auto` (read-only checks like `terraform init/validate/plan/show/output`, `gcloud * list/describe`, `curl`, `python -m pytest`), `confirm` (`terraform apply`, `gcloud * create/update`), and `forbidden` (`terraform destroy`, `gcloud * delete`, `gcloud * add-iam-policy-binding`, `rm -rf`, `git push --force`). Requiring approval on `terraform apply` and forbidding destructive or IAM-granting commands kept the agent inside `SPEC.md` while keeping diagnostics frictionless.
<!--/answer-->


---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | `loadtest.py --clients 20 --seconds 120` (and earlier `6 x 240s` retries) | To pass the Task 5 load test (`>= 500` requests, `<= 5%` errors) | no | Repeatedly changing client counts blindly was producing 200–300 `429` errors; I wanted to inspect `phase6_loadtest.json` and fix the container scale-up bottleneck first. |
| 2 | `terraform apply -refresh=false -auto-approve` adding `startup_cpu_boost = true` | To speed up cold starts and reduce `429` throttling during scale-out | yes | Stayed strictly within `SPEC.md` (`1 CPU`, `1Gi`, `min 0`, `max 3`, `concurrency = 5`) and showed `0 added, 1 changed, 0 destroyed` in the plan. |
| 3 | `bq query` on `run_googleapis_com_requests` with `CAST(REPLACE(httpRequest.latency, 's', '') AS FLOAT64)` | To compute avg/p50/p95/p99 latency per endpoint for Task 6 | yes | Read-only query against my own exported logs; when it failed with a type mismatch, I inspected the error and corrected it to use `httpRequest.latency` directly as `FLOAT64`. |
| 4 | `terraform destroy` | To clean up the stack after the lab | no | Destruction is irreversible; per Task 2 and `TASKS.md`, I will run `terraform destroy` myself only after finishing Tasks 6–9 and verifying the report. |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
I refused running `loadtest.py --clients 20 --seconds 120` again without diagnosing the failure first. With 20 clients competing for only 15 total slots (`3 × 5`) and CPU-bound ~60s `/chat` requests, it would have flooded Cloud Run into `429` loops, wasting time and leaving Task 5 failing with a high error rate.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
During `terraform apply`, `agent-operator` hit a `403` when creating project IAM bindings because it lacked `roles/resourcemanager.projectIamAdmin`. I granted `projectIamAdmin` only for the apply window and revoked it afterwards — confirmed by `gcloud projects get-iam-policy`, which no longer lists `roles/resourcemanager.projectIamAdmin` on `agent-operator`. While active, an agent holding that role could have granted itself `roles/owner`, added unauthorized members, or exposed BigQuery datasets and Cloud Run services publicly.
<!--/answer-->


---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
For Task 6, the agent claimed `httpRequest.latency` arrives as a string like `'0.153s'` and gave me `CAST(REPLACE(httpRequest.latency, 's', '') AS FLOAT64)`. I ran the query myself in BigQuery and caught the error: `No matching signature for function REPLACE — Argument types: FLOAT64, STRING, STRING`. Because BigQuery had already typed `httpRequest.latency` as `FLOAT64`, removing `CAST(REPLACE(...))` fixed the query cleanly.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I executed the Cloud Run load tests (`6 × 420s`, reaching 716 requests and 0 errors), reviewed `review/main.tf` line by line, and kept `terraform destroy` strictly manual because destructive and billable actions require human sign-off.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
- **Unsupervised:** Read-only diagnostics (`bq ls`, `bq query`, `curl /health`, `terraform plan`, reading logs and schemas) — low blast radius and fast feedback.
- **With approval:** Infrastructure edits and `terraform apply` (e.g., enabling `startup_cpu_boost = true`, updating IAM bindings) — safe only after checking the exact diff against cost, security, and `SPEC.md`.
- **Never:** Destructive actions (`terraform destroy`, deleting datasets/buckets) and permanent privilege escalation (`projectIamAdmin`/`Owner`) — their blast radius is irreversible and should remain strictly human-controlled.
<!--/answer-->
