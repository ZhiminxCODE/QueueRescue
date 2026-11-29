# Proposed paid AWS demonstration

Prepared November 19, updated November 28, 2026. **The user accepted the $1 project tolerance, approved the quota request, and approved/applied the initial bounded IAM role-management grant. Service permission grants, actual deployment and deletion remain unapproved.** The accepted tolerance replaces the previous strict-$0 cost decision for this proposed single demo; it does not authorize applying infrastructure before review. This workload proposal accompanies a separately saved November 27 idle plan; neither is approved for apply.

## Recommendation

Use one minimal-profile sandbox in `us-east-1`, at most 25 synthetic messages and two separate application identities. Target three total resource-hours: one for setup, one for the active demonstration and one for cleanup. Resolve quota, access, notification and cleanup prerequisites before starting that clock. Do not provision resources while waiting for those prerequisites.

The user accepted **$1 of project spending tolerance** for this single demonstration, acknowledging that AWS does not enforce that amount as a cap. The gross model is approximately $0.06 illustrative / $0.20 with stressed runtimes for three hours. The margin is for planning; unexpected traffic, retries, setup failures or delayed cleanup can exceed it. This is not a prepaid deposit or permission to leave the stack running.

## Current read-only findings

The refreshed private report is `.data/aws-readiness-current.json`, refreshed November 27, 2026. Account identifiers and raw results remain ignored.

| Check | Observed result | Consequence |
| --- | --- | --- |
| Identity | Exact configured non-root development user/account matched | Continue preparation with that profile; do not use root credentials. |
| MFA | One or more MFA devices registered | Registration alone does not prove the current session used MFA. |
| Account plan | The API returns `ResourceNotFoundException`; a console-verified IAM user predates July 15, 2025 | The account is inferred to use legacy Free Tier rules. Its introductory 12-month period has ended; deduct no unverified allowances or credits. |
| Free Tier usage | Read succeeded; it does not establish complete cost coverage | Deduct no free allowances or credits from this proposal. |
| Regional DynamoDB | Complete listing, no tables, zero provisioned RCU/WCU | Base stack adds 15 RCU + 15 WCU. Other regions/services and account-wide charges were not inventoried. |
| Regional Lambda | No functions; total and unreserved concurrency both 1,000 | Five active worker reservations fit; recheck before activation. |
| Deployment access | Inspection and the approved exact-role management grant; generated service bundle lacks API, pool and mapping bindings | An authorized administrator must review bootstrap, scoped grants and teardown access. No new effective-policy inventory or IAM simulation was performed by this check. |

This narrow inspection is not a complete resource inventory or billing audit. It does not prove there are no unrelated resources or charges.

The table above records the November 27 read-only refresh. On November 25, a separate live IAM review and explicit approval established the [initial exact-role management grant](aws-role-access.md). The developer is no longer inspection-only, but service provisioning and controlled bootstrap remain incomplete. Runtime roles are still absent and the new ceiling is not attached to the developer as an identity permission policy.

November 28 follow-up: the renewed developer session matched the expected identity, read current capacity and Free Tier usage, and confirmed that all six runtime roles are absent. Reading the developer's policy inventory and boundary metadata was denied. A separate administrator console inspection read the existing policies and billing pages; detailed amounts and account evidence remain private in `.data/deployment-access-review/`. The account settings show **IAM user/role access to Billing information deactivated**, explaining an account-level prerequisite behind the developer's billing errors. This setting was not changed. The console confirms us-east-1 is enabled by default and the account is not part of an AWS Organization. It does not establish the account's Free Tier plan classification or complete service coverage. Continue deducting no unverified allowances or credits.

The user chose **administrator console inspection only** instead of the optional developer inspection-policy grant. Do not create or attach `queuerescue-dev-access-review` from its ignored proposal. This choice also does not approve billing-access activation, service grants, bootstrap or deployment. The existing scoped service proposal still lacks the actual API, pool and mapping bindings; complete the [first-apply review](aws-service-access.md#concrete-first-apply-review--november-28) before presenting any apply for approval.

Further inspection found an existing non-root administrator in the intended account. Its creation date proves that the account existed before July 15, 2025 and more than 12 months before this review. Under [AWS's legacy rules](https://aws.amazon.com/blogs/aws/aws-free-tier-update-new-customers-can-get-started-and-explore-aws-with-up-to-200-in-credits/), the introductory 12-month benefits have therefore expired. This classification is inferred from dated IAM evidence, not a successful account-plan API response. Always Free offers may still apply, but complete coverage/shared allowances remain unverified and are not deducted. No active credits were displayed in the administrator credit review. The accepted nonzero cost tolerance and gross-cost scenarios remain the basis for this demo; no account upgrade is proposed.

The existing administrator already inherits the AWS-managed administrator policy through an existing group. No new deployment identity or grant was created. The dedicated temporary CLI login now matches that exact non-root user and account. An initial login selected root instead, was stopped after STS identity verification and was logged out without service calls. Password/MFA steps remain with the user, and actual plan approval is still separate.

## Current administrator execution candidate

The dedicated `queuerescue-admin` temporary profile now matches the exact existing non-root administrator in the intended account. An interrupted local profile-switch prompt was resolved; no new IAM grant or long-lived key was created. A fresh **full minimal/idle plan** using this profile passes selected checks and proposes **64 creates, no updates and no deletions**. Its planned resource values match the prior full plan; only the execution-profile input changed. The targeted 50-resource plan remains an alternative review artifact, not the selected execution candidate.

The private locator `.data/aws-plan-review-latest.json` identifies `administrator-apply-review.md`, `administrator-plan-manifest.json`, `administrator-idle.tfplan` and its JSON/check report. They record the exact binary/JSON/package/source hashes, reviewed account, notification endpoint, callbacks and scope. The current candidate's binary hash begins `326787334b38`; approval must identify this saved binary, and hashes must be rechecked immediately before apply. Do not substitute an older developer-profile or targeted plan.

Administrator preflight found no collisions for the proposed bucket, tables, queues, functions, roles, API, pool/domain, workflow, log groups, topic or budget. Complete API/pool/workflow listings found no matching names. Both live managed policy documents match the prepared runtime ceiling/delegation JSON. Eight selected IAM creation/cleanup simulation groups returned Allow, and both planned callback ports were available on IPv4/IPv6. These checks do not prove write/service acceptance, notification delivery or successful teardown. The private source/template review and cleanup inventory remain part of the approval packet.

First-use service setup requires explicit review alongside the 64 Terraform resources. The API Gateway service-linked role is absent, and [AWS documents automatic service-linked role creation](https://docs.aws.amazon.com/apigateway/latest/developerguide/using-service-linked-roles.html) when creating APIs. The current AWS-managed `APIGatewayServiceRolePolicy` was read at version v9; it supports service operations involving ACM, EC2, Elastic Load Balancing, Firehose, logs, Cloud Map and X-Ray. HTTP API access logging can create/update [account-level log delivery policy/configuration](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html); no log resource policy existed at preflight. This service-managed setup is outside Terraform's inventory and the six-role runtime boundary. It must be inventoried after apply and reviewed separately during cleanup, preserving unrelated service use.

The user accepted the existing administrator authentication configuration and approved two Gmail aliases for separate Operator/Approver accounts, their specific group assignments and AWS invitation emails **after approved deployment**. Exact addresses and the authentication decision remain private. Application Cognito MFA is unchanged. No accounts, invitations, seeding, worker activation or deployment have occurred. Actual apply approval and later data-loss/destroy-plan approval are still outstanding. Record workload/cleanup deadlines immediately before any approved creation; do not provision a waiting stack.

## Approved quota request — applied capacity verified

Keep the existing consumer reservation of four and replay reservation of one. The arithmetic requirement for this fresh base stack is 105: five reserved plus AWS's required 100 unreserved. However, on November 25 the AWS console rejected 105 because its request form requires at least the default quota of **1,000**. The user explicitly approved the revised target of 1,000 before submission. This raises the requested capacity ceiling; it does not reserve that capacity or activate workers.

Request status observed in the intended account's `us-east-1` console on November 25, 2026:

| Field | Observed value |
| --- | --- |
| Service / quota | AWS Lambda / Concurrent executions (`L-B99A9384`) |
| Requested value | 1,000 |
| Request status at submission | Pending on November 25 |
| Applied capacity verified November 27 | 1,000 total; 1,000 unreserved |
| Applied value before submission | 10 |
| Support case | None displayed yet |

The earlier developer CLI attempt returned `AccessDeniedException`; that history remains private in `.data/aws-quota-request-review.json`. The existing desktop console session could read the quota after refresh. Its request history was checked for duplicates, the approved 1,000 request was submitted, and the resulting history row showed **Pending**. No IAM policy was added or changed. The new observation is recorded privately in `.data/aws-quota-console-request.json`.

November 27: the refreshed developer session read the actual Lambda account settings: **1,000 total and 1,000 unreserved concurrency**, with no functions. The five reserved worker slots fit the current capacity. This verifies applied capacity rather than assuming the submitted request succeeded. The private current report is `.data/aws-readiness-current.json`. No duplicate request is needed. Recheck capacity before worker activation and continue reviewing scoped bootstrap/service and cleanup access. No plan upgrade or deployment is approved by this quota change.

[AWS documents the 100-unit unreserved requirement, zero-concurrency stop control and no added charge for reserved concurrency](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html). Reserved concurrency differs from paid provisioned concurrency. [AWS's quota-request procedure](https://repost.aws/knowledge-center/lambda-concurrency-limit-increase) describes submitting and awaiting a decision through Service Quotas.

## Resources and settings to review

The minimal base stack contains five Lambda functions, six execution roles including the workflow role, four standard SQS queues, two initially disabled event mappings, three small provisioned DynamoDB tables, one private/versioned evidence bucket, Cognito pool/client/domain/groups, an HTTP API, one Standard state machine, six log groups and an SNS topic. Related policies/configuration are separate Terraform resources. The existing offline checker expects 62 managed resources without notification/budget resources, or 64 when the reviewed email enables both. The November 27 real saved idle plan contains 64 creates, no updates and no deletions, matching the notification/budget configuration. It passes selected checks; full manual policy/cost review remains outstanding.

| Setting | First apply | During approved demo | After demo |
| --- | --- | --- | --- |
| `cost_profile` | `minimal` | `minimal` | Same until teardown |
| `consumers_enabled`, `replay_enabled` | Both `false` | Both enabled only in the reviewed active plan | Both `false`; verify mappings and reservations |
| Audit archive/capture and dashboard hosting/delivery | All `false` | All `false` | All `false` |
| `protect_data`, `allow_destroy_evidence` | `true`, `false` | `true`, `false` | Change only under separately reviewed destruction plan |
| External execution boundary | Administrator-owned exact reviewed ARN | Unchanged | Retain until roles are removed through reviewed teardown |
| Notification email / budget | Private reviewed endpoint; proposed existing $0.01 warning threshold | Verify delivery | Review removal with remaining stack |
| Dashboard | Separate AWS-mode build/server in ignored storage | Local browser connected to real Cognito/API | Stop only owned demo server |

Keep the current local application, database, settings and `dist/` untouched. The AWS dashboard build must use separate output and an available loopback port; verify matching Cognito callbacks/CORS before first apply. No CloudFront, custom KMS key, CloudTrail profile, NAT, EC2 or provisioned concurrency is included.

## Cost scenarios and stop conditions

Recomputed with [the existing offline calculator](../tools/estimate_aws_demo.py), using its November 15 regional rate snapshot and documented workload. No allowances/credits are subtracted; tax and unrelated account charges are excluded. Selected primary pricing pages were rechecked during proposal preparation, but this does not claim a new complete price-list snapshot or a guaranteed quote. Full assumptions, service line items and sources are in [the cost assessment](aws-cost-assessment.md).

| Complete resource lifetime | Illustrative USD | Stressed-runtime USD |
| --- | ---: | ---: |
| 3 hours, target | 0.06345450 | 0.19955518 |
| 6 hours, cleanup delay | 0.09856608 | 0.23466676 |
| 24 hours, overnight retention | 0.30923556 | 0.44533624 |
| 7 days | 1.99454259 | 2.13064327 |
| 30 days | 8.45484878 | 8.59094946 |

The longer scenarios retain the stack but do not repeat demo traffic. They are not upper bounds. Three tables alone add $0.01170 per hour before allowances under this model; workers off does not stop those capacity charges. [DynamoDB provisioned pricing](https://aws.amazon.com/dynamodb/pricing/) explains this capacity billing.

Record an actual UTC start, active-stop and cleanup deadline in ignored review notes immediately before apply. Stop new workload and reassess if time exceeds the active hour, collection exceeds ten attempts, Lambda invocations exceed 570, API billed units exceed 400, SQS units exceed 10,000 or workflow transitions exceed 100. These are operational review thresholds from the model, not automatic or always immediately observable limits. Do not wait for delayed billing data to stop activity. Repeated failure tests that exceed the original workload need a revised estimate.

Begin cleanup by the end of the active hour and target complete removal within three total hours. If cleanup fails, keep workers off, inventory residual resources, recalculate lifetime and report the ongoing exposure immediately. A budget email or a timer cannot guarantee a $1 bill.

## Access, deployment and validation order

November 27 preparation passed 230 Python tests and 32 mocked plans; the unchanged frontend last passed 33 tests. November 28 administrator preflight and the new exact execution candidate are described above. Inputs use dashboard callback `http://localhost:8767/` and CLI callback `http://localhost:8765/callback`; port availability was checked without changing the current dashboard. Canonical state remains in scope and absent before first apply. Existing administrator access can perform the first apply without attaching the incomplete developer service bundle; live service acceptance, post-creation bindings and exact plan approval remain separate.

1. The paid tolerance and quota submission are approved. Independently verify the account billing plan permits the required services. Any plan upgrade is a separate decision.
2. Applied capacity is verified at 1,000. Recheck before enabling workers; do not create a waiting idle stack.
3. Review the private [runtime boundary/delegation](aws-role-access.md) and [service policy bundle](aws-service-access.md). An administrator must review exact role ownership, policy contents, all effective grants and account-wide API log delivery. Initial API/pool/mapping IDs require a controlled bootstrap and later verified bindings. Do not invent IDs, create resources ad hoc, or attach AdministratorAccess to bypass errors.
4. Establish reviewed application-user creation, bounded seeding and teardown permissions as well as provisioning access. The generated service bundle deliberately omits these. Agree on deletion of only this demo's synthetic resources/data after exporting masked results; actual destroy approval remains separate.
5. Confirm the private notification endpoint and distinct Operator/Approver accounts. Verify delivery when provisioned; keep workers disabled until it works. The first apply can itself incur charges, so its concrete review must include this setup exposure.
6. Rebuild deterministic artifacts offline, record source/package hashes, prepare the real saved **idle** Terraform plan, and run [selected plan checks](aws-plan-review.md). Review its exact resources, trust/IAM/resource policies, account/region, callbacks, retention and cleanup access. User review of the concrete saved plan is required before apply; this document does not replace it.
7. Apply only that approved idle plan. Inspect actual resources and sign-in/role behavior; review the active change before enabling consumers/replay. Seed **once, at most 25 synthetic messages**. Source retry/dead-lettering can take roughly nine minutes plus polling. Collection samples are not guaranteed complete inventory.
8. Through the separate AWS-mode browser, prove masked inspection, explicit selection, dry run, expiry/hash binding, rejection of self-approval, separate approval, bounded replay, and business verification. Record actual decisions/counts rather than assuming all 25 are recoverable. Keep password/MFA steps with the user.
9. Prepare a controlled uncertain-send/worker-failure exercise with exact target, expected durable state, recovery action and workload allowance before executing it. Existing local SIGKILL tests and source timeout-after-effect seeds do not prove a live replay-worker crash. Do not introduce an unreviewed production fault hook or claim a successful interruption test without evidence. Verify no duplicate business effect, pause/cancel and late verification.
10. Stop activity, reconcile in-flight work, verify mappings/replay off and workflows ended, export masked evidence, and prepare the exact destroy plan. Obtain the resource/data-loss review before executing cleanup. Verify residual resources and later billing updates; report observed usage separately from estimates.

## Cleanup review

The intended retention choice is to retain curated masked results locally/GitHub and remove this sandbox's synthetic cloud data and all chargeable demo resources. That is a proposal, not deletion permission. Deletion protection and `force_destroy=false` intentionally prevent unattended complete removal.

The concrete review must cover all S3 versions/delete markers/multipart uploads, three tables, pool/users, queues, API, functions/mappings, workflow, logs, roles/policies and notification/budget resources. Verify names, ownership and Terraform state before deleting anything. Preserve unrelated resources and the existing local demo. Export evidence before disabling protection; never remove a boundary merely to bypass a permissions failure. See [retention and teardown](aws-deployment.md#retention-and-teardown).

## Approval status and remaining reviews

- Accepted: $1 project tolerance for this one demo, understanding it is not an AWS cap.
- Submitted with explicit user approval: regional concurrency target 1,000, after the console rejected 105 as below its minimum. Applied total and unreserved capacity were both verified at 1,000 on November 27.
- Applied with explicit approval: create the administrator-owned runtime ceiling and exact-role delegation managed policies, and attach only the delegation policy directly to the developer. Console verification confirmed the new attachment. No runtime role or service resource was created.
- Review the remaining service/bootstrap/user/seeding/cleanup grants and later the saved deployment and destroy plans. These remain unapproved and unapplied.

Until those steps are resolved, continue offline preparation and leave AWS workers/resources undeployed. Account-specific policy documents, plan binaries/JSON, email addresses, IDs and runtime evidence stay in ignored files.
