# Scoped AWS service policy preparation

Status: service policies are implemented and tested offline; none has been granted. The separate [initial IAM role-delegation grant](aws-role-access.md) was explicitly approved and applied on November 25. Actual service provisioning authorization, administrator bootstrap and grant/apply review remain outstanding. Lambda capacity was verified at 1,000 on November 27; recheck before activation.

## Scope and limits

`tools/aws_service_access.py` prepares S3 bucket configuration, three DynamoDB tables, four SQS queues, five Lambda functions, the recovery state machine, six log groups and the SNS alert topic using exact account/region/environment resource names. It complements the separate [IAM role-access proposal](aws-role-access.md), which supplies the bounded role creation and passing permissions. The service documents contain no IAM administration or PassRole grant.

Cognito user pools, API Gateway APIs and Lambda event mappings have AWS-assigned IDs. Without independently reviewed bindings, their configuration grants are omitted and reported as missing. The generator never substitutes account-wide write access for a missing ID. Once bound, API access covers the exact API and its children; pool access covers the exact regional pool; mapping updates require both an exact UUID and the expected consumer function. API tag permissions use the exact URL-encoded API/stage resource ARNs.

This is deliberately **not a complete first-deployment bootstrap identity**. An authorized administrator must review how to create the initial pool, API and mappings under a controlled first apply, retain their Terraform state/addresses, and verify their ownership before delegation. Do not run ad hoc creation commands or invent IDs to make the report pass. Replacements that create new IDs need a new reviewed binding/grant cycle.

API Gateway access-log delivery can also require account-wide CloudWatch Logs operations, including `logs:PutResourcePolicy` and log-delivery configuration. These cannot all be restricted to one log-group ARN. The tool lists this administrator-controlled setup requirement instead of emitting wildcard write grants. Review the actual provider/service calls and account-wide policy impact before any first apply. Missing permission errors must be investigated; do not fix them by attaching AdministratorAccess. See [HTTP API logging prerequisites](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-logging.html).

The only delegated `Resource: "*"` statements are regional `logs:DescribeLogGroups` and `cognito-idp:DescribeUserPoolDomain` metadata reads, which lack resource-level authorization. Budgets uses an exact account/name ARN and the service's global endpoint model, without a regional condition. Other service grants are regional; S3 bucket maintenance additionally checks the resource owner. Bucket creation is restricted to the dedicated name, but a matching name is not proof of ownership of a pre-existing resource.

Direct S3 evidence-object operations, DynamoDB item operations, queue traffic/purges, function invocation and workflow execution are explicitly denied for the deployment identity on the selected resources. Destruction of the bucket, tables, functions, log groups, pool, API and state machine is not delegated. Configuration and child-resource maintenance still carry real powers: a trusted deployer can change application code, role usage, policies, routes, MFA/client settings, retention/TTL, lifecycle, backups and capacity. These permissions can affect project data, public exposure, availability and costs. Direct-data denials do not prevent a malicious code update from acting through a runtime role. This is scoped trusted-deployer access, not production administrator isolation.

Standard-profile KMS, optional audit/archive and CloudFront hosting are excluded. Application-user/group membership administration, demo seeding and destructive teardown also require separate reviewed access. The generated policies cannot be used as a generic destroy identity; teardown requires an administrator-reviewed retention/data-loss plan and suitable access before the demo begins.

## Generate and review

Without bindings, generate an explicitly incomplete private proposal:

```sh
python3 -m tools.aws_service_access --account-id YOUR_ACCOUNT_ID \
  --region us-east-1 --environment dev
```

For known resources, create an ignored `.data/aws-service-bindings.json` with the following shape. All values below are placeholders:

```json
{
  "account_id": "YOUR_ACCOUNT_ID",
  "region": "us-east-1",
  "environment": "dev",
  "cost_profile": "minimal",
  "audit_logging_enabled": false,
  "dashboard_hosting_enabled": false,
  "api_id": "ACTUAL_API_ID",
  "cognito_user_pool_id": "ACTUAL_REGIONAL_POOL_ID",
  "event_source_mapping_ids": {
    "source": "ACTUAL_SOURCE_MAPPING_UUID",
    "replay": "ACTUAL_REPLAY_MAPPING_UUID"
  },
  "notification_email": "YOUR_REVIEWED_NOTIFICATION_EMAIL"
}
```

The three resource-binding fields can be omitted while preparing a draft; the proposal remains incomplete. If `event_source_mapping_ids` is present, both distinct canonical UUIDs are required. Omit `notification_email` only when Terraform notifications are disabled. Otherwise the email must exactly match ignored Terraform settings. The optional profile fields accept only the supported minimal/base selection. The tool validates syntax and target consistency, not ownership or whether the inputs reflect actual Terraform/account state.

```sh
python3 -m tools.aws_service_access --account-id YOUR_ACCOUNT_ID \
  --region us-east-1 --environment dev \
  --bindings .data/aws-service-bindings.json
```

Both commands make no AWS calls. They atomically save `.data/aws-service-access.json` with private permissions, print only summary counts, and have no apply or credential option. Existing output is replaced; preserve an earlier proposal separately if needed. Account IDs, email addresses, live bindings, saved plans and review evidence remain ignored.

The bundle includes:

- `service_policies`: individual service fragments for review.
- `managed_policies`: the same statements packed into documents within IAM's 6,144-character managed-policy limit. Review attachment limits and existing grants before choosing how to install them; do not attach every service fragment as a separate policy by default.
- `missing_bindings`, `policy_bindings_complete` and `administrator_requirements`: unresolved resource IDs and first-apply requirements.
- `deployment_ready`: always false. Completing bindings is not authorization to grant access, apply Terraform or incur costs.

Select and review the nested policy documents; the entire JSON bundle is not an attachable IAM policy. An administrator must inspect all effective policies, trust/resource policies, the runtime boundary, existing resource ownership, region/global exceptions and current Terraform source before any grant. Never attach both the packed policies and duplicate individual fragments.

Email subscriptions are limited to the exact topic, `email` protocol and reviewed endpoint. No arbitrary endpoint subscription or SNS publish grant is included. The optional exact-budget grant uses `budgets:ModifyBudget`, which is coarse and can also delete that budget; it is an explicit review point. Budget alerts are delayed warnings, not spending caps. Confirm notification delivery separately.

## Concrete first-apply review — November 28

The November 27 real saved idle plan contains 64 creates and passes selected checks. November 28 offline review rechecked its binary/JSON/source hashes and the four prepared permission-document hashes. All match their recorded values; 28 role/service policy tests pass. This verifies local artifacts, not current effective AWS access. The initial live check returned `ExpiredLoginSession`; the session was subsequently renewed and administrator console inspection completed, as recorded in the [current findings](aws-demo-plan.md#current-read-only-findings).

The saved plan exposes six complete trust documents: five roles trust only `lambda.amazonaws.com`, and the workflow role trusts only `states.amazonaws.com`, through `sts:AssumeRole`. Its known workflow inline policy permits invoking only the replay function. These seven documents were checked against the expected contents. The plan also contains 17 unknown policy/definition fields: five function inline policies, the evidence bucket policy, four queue TLS policies, the workflow definition, and six provider-computed policy views on the bucket/topic/queues. Computed views are not six additional configured policy resources. Unknown values are not evidence that a policy is absent or safe; [Terraform documents their plan-time behavior](https://developer.hashicorp.com/terraform/language/expressions/references#values-not-yet-known).

Before approval, review the pinned `compute.tf` and `storage.tf` expressions that produce these documents: per-function data/queue/log access, ledger key restrictions, evidence prefix, TLS/encryption denials and the recovery workflow. After any approved first apply, read back the resolved documents and compare exact principals, actions, resources and conditions before enabling workers. The private `.data/deployment-access-review/saved-plan-policy-review.json` records the known documents and unresolved fields tied to the saved-plan hashes. It remains `deployment_ready=false`.

Proposed sequence for review, with no permission or deployment change authorized yet:

1. Verify billing-plan/service eligibility in the intended account and confirm the complete demo/cleanup exposure against the accepted $1 tolerance. Keep credits/allowances at zero in estimates until verified. Establish cleanup access before creating resources.
2. Prefer having an existing authorized non-root administrator prepare and review a fresh **full idle plan** in canonical Terraform state for the first apply. This avoids granting persistent wildcard create access merely to obtain generated IDs. Verify the administrator's effective access, runtime boundary and any account-wide API logging changes separately. Do not create an administrator identity or attach AdministratorAccess as part of this proposal.
3. Obtain approval of that exact saved plan, cost/cleanup window and privileged actions, then apply only the approved plan with consumers/replay disabled. Preserve state. Any partial failure requires inventory and a new plan before retrying; never rerun a stale binary after state changes.
4. Read the real API ID, regional pool ID and both mapping UUIDs from Terraform state and verify ownership against live resources. Confirm disabled mappings, worker concurrency zero, resolved policies and data protection. Record the exact bindings in ignored storage; regenerate and review both packed service documents before any developer attachment.
5. Review application-user administration, bounded synthetic seeding, worker activation and destructive cleanup as separate actions. Keep workers off until notifications, distinct identities and recovery checks are ready.

The administrator-assisted full apply above is a proposal, not confirmation of administrator execution access. The separately saved targeted candidate below still needs manual dependency/cost review: [Terraform targeting includes dependencies and is intended for exceptional circumstances](https://developer.hashicorp.com/terraform/cli/commands/plan#resource-targeting). In particular, targeting an event mapping can pull in consumer/function dependencies; it is not a promise of creating only four inexpensive ID-bearing objects. After any bootstrap, discard the original full-plan approval candidate and prepare a new full plan against updated state. The minimal/idle checker deliberately rejects partial inventories.

### Saved targeted bootstrap candidate — November 28

A separate real-account candidate now makes the targeted alternative concrete. The original API/pool/mapping targets pulled in **32 creates**, including all five Lambda functions and three provisioned tables, while omitting bucket and queue guardrails. That draft is superseded. Explicit storage, queue and notification targets produced 48 resources; adding the HTTP API stage also brought in its log group so access-log setup stays within the administrator-reviewed phase. The resulting candidate contains **50 creates, zero updates and zero deletions**. No candidate was applied.

The private locator `.data/aws-plan-review-latest.json` identifies `bootstrap-review-manifest.json` and `cleanup-readiness-review.json`. The selected binary is `bootstrap-complete-guardrails.tfplan`, with corresponding JSON, hashes and exact preparation arguments in the same ignored review directory. The two earlier bootstrap binaries are superseded. Every selected resource's planned values and all root variables match the corresponding entries in the 64-resource full plan. Checks confirmed disabled mappings, zero consumer/replay reservations, table/pool deletion protection, bucket protections, queue policies and notification inventory. These comparisons do not resolve unknown policy contents or establish IAM/service acceptance.

This targeted candidate has Terraform's incomplete-plan marker and deliberately fails the full minimal/idle inventory checker. Missing workflow, Cognito client and API authorization resources account for additional expected checker failures. It has **not** received a full-checker PASS and remains `deployment_ready=false`. Manual bootstrap review must consider the original source expressions, all unknown values, generated-ID ownership and account-wide API log-delivery changes.

Fourteen resources remain for a fresh full plan after any approved bootstrap: the JWT authorizer, integration and authenticated route; Cognito resource server, four groups, dashboard client and login domain; workflow role/inline policy/state machine; and API invocation permission. Before delegation, read back the actual API/pool/mapping IDs and policies, regenerate the scoped service documents, and review their exact attachments. An intervening apply changes state: the original 64-create binary must not be reused afterward.

The full 64-resource administrator-assisted idle apply remains the simpler proposed path when a suitable execution identity is available. The targeted alternative is not a cheap preliminary step: its three provisioned tables start the same capacity clock, and extra grant/review rounds can extend resource lifetime. Establish the execution identity, cleanup access and approval availability before starting either path. Existing cost scenarios deduct no unverified credits or allowances and are not a bill cap.

The execution identity was identified in a later console review: an existing non-root user in the intended account inherits `AdministratorAccess` through an existing group and has no user boundary. Its policy preview was read. The dedicated `queuerescue-admin` temporary CLI identity is now verified; live ceiling/delegation documents exactly match their proposals, the named-resource collision inventory is clear, and eight selected creation/cleanup IAM simulation groups returned Allow. The user accepted the existing administrator authentication configuration. No new deployment identity or grant is needed solely to reuse this existing access. The current [full administrator plan](aws-demo-plan.md#current-administrator-execution-candidate) has 64 creates with workers idle and passes selected checks. Simulation is not write acceptance, and actual apply approval remains required. Detailed identity evidence stays in `.data/deployment-access-review/`.

The reviewed developer profile could prepare the read-only plans but lacks service/bootstrap and teardown access. A single STS check found `default` belongs to a different account; no further service calls used it. An initial login for the new profile selected root and was logged out after identity verification, without service calls. Do not use either identity, create root keys or begin a billable bootstrap to work around authentication. The user's console-only inspection choice remains in force; the optional developer inspection-policy proposal is not approved. Reusing existing administrator access does not authorize deployment, seeding, role assignment or deletion.

## Verification and release order

November 25 preparation: the current private review packet is in ignored `.data/deployment-access-review/`. It contains the separately extracted runtime ceiling, IAM delegation document, two packed service documents, review notes and file/source hashes. All four fit the customer-managed document size limit, and 28 role/service policy tests passed. Three generated-ID binding categories remain missing.

The pre-grant live IAM console review confirmed the developer had only `IAMUserChangePassword`, `SignInLocalDevelopmentAccess` and inline `QueueRescueReadiness`, with no groups or user boundary. Their policy previews were read. The complete six-row role inventory contained none of the six proposed project roles; managed-policy search returned no QueueRescue matches. These observations are not an SCP/resource/session-policy simulation. Private `live-iam-review.json` records that baseline. The user subsequently approved the exact boundary creation, role-delegation policy creation and developer attachment; those three actions are complete and verified in the console. `role-grant-change.json` records the result. The two service policy documents remain unapproved and unattached; missing bindings and bootstrap are still blockers.

Tests exercise missing/partial bindings, account/environment/region isolation, exact API/pool/mapping scope, wrong principal/endpoint rejection, profile exclusions, direct-data separation, document packing and CLI behavior. A checked-in fixture contains selected public facts for 146 actions from AWS's [programmatic authorization reference](https://docs.aws.amazon.com/service-authorization/latest/reference/service-reference.html), reviewed November 18, 2026. It checks action names, resource-level support and emitted service-specific condition keys without network access in CI. It is not a complete IAM simulator, live-policy validation or a guarantee that every provider call is covered. Recheck references when changing the Terraform provider or selected resources.

Before live use: review costs and quotas; review the saved Terraform plan and administrator bootstrap; validate actual IAM/service acceptance; preserve state; verify exact bindings and owners; review and install the chosen policies; then verify effective access and first-apply behavior with workers off. Failed provider calls can require a revised reviewed proposal. No remote CI result or deployed authorization behavior is claimed by offline test success.

The generator and tests do not alter frontend source, local settings, `dist/`, runtime databases or running processes. Before any grant, rollback is discarding or regenerating ignored proposals. After grants, revoking policies or undoing infrastructure changes needs separate administrator/retention review; Git reversion does not undo live access or retained resources.
