# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
`google_cloud_run_v2_service.chat`, lines 124–127 (`scaling` block)
<!--/answer-->

<!--answer:fault_a_what-->
`min_instance_count` is set to `1` instead of `0`, violating scale-to-zero in `SPEC.md`. If applied, one 1 vCPU / 1 GiB Cloud Run instance stays warm 24/7 even with zero traffic, generating continuous idle billing instead of scaling down to zero.
<!--/answer-->

<!--answer:fault_a_fix-->
```hcl
scaling {
  min_instance_count = 0
  max_instance_count = 3
}
```
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
`google_project_iam_member.chat_roles`, lines 66–75
<!--/answer-->

<!--answer:fault_b_what-->
`roles/bigquery.dataViewer` is granted at the project level instead of being scoped to the `eurecomgpt_tf` dataset. If applied, the `chat-tf-runner` service account can read every BigQuery dataset in the project—including `eurecomgpt_logs` and any other sensitive datasets—violating least privilege.
<!--/answer-->

<!--answer:fault_b_fix-->
```hcl
resource "google_project_iam_member" "chat_roles" {
  for_each = toset([
    "roles/bigquery.jobUser",
    "roles/datastore.user",
  ])
  project = var.project
  role    = each.key
  member  = "serviceAccount:${google_service_account.chat.email}"
}

resource "google_bigquery_dataset_iam_member" "chat_tfidf_viewer" {
  dataset_id = google_bigquery_dataset.tf.dataset_id
  role       = "roles/bigquery.dataViewer"
  member     = "serviceAccount:${google_service_account.chat.email}"
}
```
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
`google_logging_project_sink.requests_to_bq`, lines 196–203
<!--/answer-->

<!--answer:fault_c_what-->
The sink exports request logs to BigQuery, but no IAM binding grants `roles/bigquery.dataEditor` to the sink's `writer_identity` on the `eurecomgpt_logs` dataset. Both `terraform validate` and `apply` succeed, yet BigQuery silently rejects every log write and `run_googleapis_com_requests` is never created or populated.
<!--/answer-->

<!--answer:fault_c_fix-->
```hcl
resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}
```
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
Yes, I would approve the PR after those three fixes (I would also verify `depends_on` ordering for IAM bindings and consider `startup_cpu_boost = true` to speed up cold starts). Fault C is the hardest to notice after apply because Terraform reports a clean, healthy sink; you would only discover it by querying `eurecomgpt_logs` (finding it empty) or checking Cloud Logging sink delivery error metrics.
<!--/answer-->
