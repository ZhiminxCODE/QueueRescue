# Offline review of a saved AWS plan

Current status, December 1: the exact approved 64-resource idle deployment completed on November 29. A browser-preflight defect was found; its correction is implemented and tested locally, but has not been applied. A fresh saved corrective plan and separate approval remain required. Current AWS status and billed usage are unverified because the administrator session expired. The checker itself reads existing Terraform plan JSON and never invokes AWS, Terraform, grants or apply.

The following November 27–28 preparation notes describe historical candidates, before the approved apply.

November 28 execution update: the intended non-root administrator's temporary CLI identity is verified. A separate `administrator-idle.tfplan` is now the selected full idle apply candidate, passing the same selected checks with 64 creates and identical planned resource values. Only `aws_profile` changed. Its exact binary/JSON/source/package hashes and human-readable scope are in `administrator-plan-manifest.json` and `administrator-apply-review.md`, located through `.data/aws-plan-review-latest.json`. The previous `reviewed-ttl-fixed.tfplan` and targeted bootstrap plans remain historical alternatives, not the current apply candidate. [Administrator preflight and service-managed side effects](aws-demo-plan.md#current-administrator-execution-candidate) require separate human review; no apply is approved by a PASS.

The renewed session matched the intended non-root identity. A fresh readiness check verified regional Lambda concurrency and unreserved capacity of 1,000 each. Account-plan eligibility remains unknown (`ResourceNotFoundException`); service/bootstrap access and the manual deployment review remain incomplete.

The first real plan exposed unknown TTL settings on business and audit tables. Terraform now explicitly disables TTL on those tables and enables `expires_at` only for the ledger. The [provider documents](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table.html) that a TTL attribute is required only when enabled. The checker accepts a known disabled block and still rejects unknown or enabled TTL for business/audit records. The first failed plan is preserved as superseded; only the revised binary corresponds to the passing report.

Verification passed: 230 Python tests, including 16 plan-checker tests, Terraform formatting/validation and 32 mocked plans. The unchanged frontend last passed 33 tests and an isolated hosting build. Two pinned Lambda packages were byte-identical. Existing `dist/`, `.env`, `.env.local` and ignored Terraform values matched their pre-run hashes. No application process was restarted.

The ignored private locator `.data/aws-plan-review-latest.json` identifies the review directory. It contains `reviewed-ttl-fixed.tfplan`, its exported JSON, `selected-plan-checks.json`, `real-plan-manifest.json` with binary/JSON/package/source hashes, and `review-summary.json`. Historical offline verification remains separate. `next-plan-commands.json` identifies the passing artifacts and records preparation commands without an apply command. The real plan used canonical `infra/aws`; the isolated source copy was used only for offline validation. No grants, application infrastructure, worker activation or deletion occurred during this preparation.

## December 1 follow-up: idle deployment and browser preflight

The user approved the exact administrator idle plan and its November 29 apply completed with 64 resources. Private readback recorded 41 passing configuration checks: workers disabled, storage protections enabled and runtime IAM policies matching state. The two approved application accounts were created with separate Operator/Approver groups, and AWS accepted invitation requests; delivery, password setup and application MFA enrollment remain unverified. These checks do not establish a working browser workflow.

The unauthenticated API correctly returned 401, but allowed-origin browser preflight also returned 401. That is a failure even when an allow-origin header is present. The corrective source change adds only `OPTIONS /api/{proxy+}` without JWT authorization, using the existing integration. The authenticated application route and CORS origin/method/header allowlists remain unchanged. [AWS guidance](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-cors.html) describes an explicit unauthenticated OPTIONS route with an integration when an authorized catch-all captures preflight. Its application to this ANY route still requires live verification.

The checker now expects that additional route, rejects widening the exception to application methods and checks resolved API/integration bindings. First-create unknown IDs still require manual source and live binding review. Verification passed: 231 Python tests, including 17 plan-review tests, Terraform formatting/validation and all 32 mocked safety plans. The regression was observed failing before implementation. Existing dashboard build files and ignored Terraform settings match their saved hashes; no application process was restarted. A new saved plan and separate apply approval are required. After apply, require a 2xx allowed-origin preflight, continued 401 on unauthenticated application requests, no allowed-origin header for untrusted origins, and workers still disabled. Removing only this added route through a separately reviewed plan is the rollback; it restores the browser-blocking behavior without changing stored data.

The original three-hour cleanup target has passed. Current resources, notification delivery and billed usage require renewed live inspection; the accepted $1 tolerance is not a cap. No worker activation, seeding or destructive cleanup is authorized by the idle deployment approval.

## Supported plan

`tools/review_aws_plan.py` checks selected invariants in a **full minimal base plan with workers idle**, using Terraform's version-1 [JSON plan representation](https://developer.hashicorp.com/terraform/internals/json-format#plan-representation). It expects the repository's 63 base resources, or 65 when the email subscription and budget are configured. It rejects partial/targeted inventories, extra resources, alternate providers, imports/moves, drift, deferred/incomplete plans, deletions, replacements and unsupported change actions. Creates, non-destructive updates and no-op entries are supported.

The checks require the exact reviewed account/region/environment, minimal mode, consumers/replay/audit/hosting off, data protection on, evidence destruction off and the approved external execution-boundary ARN. Actual resource values must agree: every execution role has that boundary, workers reserve zero concurrency, mappings are disabled without active scaling settings, queues use service-owned encryption, tables retain fixed small capacity and deletion protection, and evidence storage remains private, versioned and AES256 encrypted. The checker also checks expected names/log retention, Cognito MFA/client settings, JWT route authorization, callback/CORS consistency and configured notification endpoint/budget identity.

This is not a general Terraform security scanner or a complete policy/cost review. Some computed fields are unknown before apply. The checker does not validate all IAM/trust/resource policies, lifecycle/retention policy contents, code/artifact integrity, provider/account configuration, resource ownership, actual MFA enforcement, credits, notifications, quotas or billing. Caller identity and plan provenance must be established separately. Callback consistency does not prove domain ownership. It does not inspect a saved binary plan directly or prove that a JSON file came from that binary.

The base profile excludes KMS, optional audit/archive, CloudFront hosting and additional resources. Those selections need separately reviewed cost, policy and plan checks. Administrator bootstrap/targeted/import plans described in the [service access runbook](aws-service-access.md) are outside this checker's supported profile and require their own explicit review. Do not remove protections or omit resources merely to obtain a PASS.

## Use locally after separate plan preparation

First resolve the account, cost, quota and permission prerequisites in the [deployment runbook](aws-deployment.md). Preparing a real plan can read AWS and is a separate step. The November 27 saved plan above is available for review; it does not establish provisioning access or approval.

After a concrete saved plan has been prepared through that reviewed process, export its JSON to ignored private storage:

```sh
umask 077
terraform -chdir=infra/aws show -json reviewed.tfplan > .data/reviewed-plan.json
python3 -m tools.review_aws_plan \
  --plan-json .data/reviewed-plan.json \
  --account-id YOUR_REVIEWED_ACCOUNT_ID \
  --region us-east-1 --environment dev
```

Run from the repository root with `.data/` already present. Use the pinned initialized Terraform provider for exporting; keep saved plans, JSON, account values and reports out of Git and chat. Terraform [warns that JSON output can expose sensitive values in plain text](https://developer.hashicorp.com/terraform/cli/commands/show#json-output).

The tool prints only PASS/FAIL and issue codes, atomically saves `.data/aws-plan-review.json` with private permissions, and exits nonzero on rejected plans. A malformed/unreadable input writes no new report; a previous report may remain and must not be mistaken for current evidence. Repeated successful parses replace the prior report. The `plan_sha256` identifies the exact JSON bytes, including line endings; verify its correspondence with the selected saved binary and current source before any apply. Do not regenerate or replace a reviewed binary plan unnoticed.

`checks_passed=true` means only the selected offline checks passed. `deployment_ready` remains **false** in every report. Actual deployment requires review of the exact saved binary, administrator bootstrap, effective access and ownership, external boundary contents, code hashes, costs/quota, callback ownership, notification delivery and cleanup/retention access. The CLI contains no apply option and a PASS never grants permission to spend or deploy.

## Verification and compatibility

Seventeen Python tests cover target/profile mismatches, strict booleans, missing/changed boundaries, active worker values hidden behind idle variables, destructive changes, drift/imports, missing/duplicate/extra resources, storage protection/encryption, authentication/CORS, unknown/malformed settings, notifications, CLI behavior and exact-byte hashing. The test fixture is authored synthetic data, not a saved account plan or runtime evidence.

The checks were also exercised against the 62 actual resource-change entries emitted by the provider's mocked minimal/idle Terraform test with a configured boundary. Terraform's test renderer omits root variables, so that integration used an explicitly authored matching synthetic variable header. This checks resource-shape compatibility; it is not an actual account plan or a live deployment. All mocked Terraform safety plans and the full Python regressions are run for delivery. No remote CI result is claimed here.

The resource inventory is intentionally tied to this repository. When changing Terraform resources or the first-demo profile, review the checker, its tests, service permission scopes and cost model together. Discarding an ignored report is the only rollback before any apply; the checker changes no AWS state, frontend, local settings, database or running process.
