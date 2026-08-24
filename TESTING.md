# AssumptionBreaker — StudioNet Testing

Contract:

```text
0xcE4a4Ff2E75A012809AC4C95af52c4B1457ecD03
```

Explorer:

https://explorer-studio.genlayer.com/address/0xcE4a4Ff2E75A012809AC4C95af52c4B1457ecD03

## Runtime Status

Main V1 flow: **PASS on StudioNet**

Authority:

```text
0x3065E31B1D993d7C0D59E6786844cBa56780B2d3
```

Allowlisted observer:

```text
0xdaE8968571C6E84f44F86d06F1071bbc8F807500
```

## TX1 — Create workspace + plan version 1

Plan text:

```text
Deploy Project Atlas in Region A using feature X for all new workloads.
```

Assumption:

```text
Region A will continue supporting feature X for new deployments.
```

Observed workspace state:

```json
{
  "authority": "0x3065E31B1D993d7C0D59E6786844cBa56780B2d3",
  "broken_count": 0,
  "current_version": 1,
  "observer_count": 1,
  "submission_count": 0,
  "version_count": 1,
  "workspace_id": 1
}
```

## TX2 — Same-subject, non-contradictory context

Submitted by allowlisted observer:

```text
Region A announced new storage pricing for next quarter.
```

Observed:

```json
{
  "context_text": "Region A announced new storage pricing for next quarter.",
  "submission_id": 1,
  "submitter": "0xdaE8968571C6E84f44F86d06F1071bbc8F807500",
  "used_cache": false,
  "verdict": "ASSUMPTION_HOLDS",
  "version_id": 1,
  "workspace_id": 1
}
```

This proves that mentioning the same subject does not automatically count as contradiction.

## TX3 — Direct contradiction

Submitted:

```text
Region A will discontinue feature X for all new deployments.
```

Observed submission:

```json
{
  "context_text": "Region A will discontinue feature X for all new deployments.",
  "submission_id": 2,
  "submitter": "0xdaE8968571C6E84f44F86d06F1071bbc8F807500",
  "used_cache": false,
  "verdict": "ASSUMPTION_BROKEN",
  "version_id": 1,
  "workspace_id": 1
}
```

Observed version 1 state:

```json
{
  "assumption_text": "Region A will continue supporting feature X for new deployments.",
  "broken_by": 2,
  "is_current": true,
  "plan_text": "Deploy Project Atlas in Region A using feature X for all new workloads.",
  "status": "REVALIDATION_REQUIRED",
  "submission_count": 2,
  "version_id": 1,
  "workspace_id": 1
}
```

## TX4 — Submit again after latch

Further submission to version 1 returned:

```text
[rollback] Plan version already requires revalidation
```

This proves the one-way latch is enforced deterministically before another semantic evaluation.

## TX5 — Create plan version 2

Authority created a new version with:

```text
Plan:
Deploy Project Atlas in Region A without depending on feature X for new workloads.

Assumption:
Region A support for feature X is not required for new deployments.
```

Observed workspace state:

```json
{
  "authority": "0x3065E31B1D993d7C0D59E6786844cBa56780B2d3",
  "broken_count": 1,
  "current_version": 2,
  "observer_count": 1,
  "submission_count": 2,
  "version_count": 2,
  "workspace_id": 1
}
```

Observed version 2:

```json
{
  "assumption_text": "Region A support for feature X is not required for new deployments.",
  "broken_by": 0,
  "is_current": true,
  "plan_text": "Deploy Project Atlas in Region A without depending on feature X for new workloads.",
  "status": "ACTIVE",
  "submission_count": 0,
  "version_id": 2,
  "workspace_id": 1
}
```

## Verified Properties

```text
PASS  Workspace-specific immutable observer allowlist
PASS  Non-contradictory same-subject context -> ASSUMPTION_HOLDS
PASS  Direct material contradiction -> ASSUMPTION_BROKEN
PASS  Broken version -> REVALIDATION_REQUIRED
PASS  broken_by bound to triggering submission
PASS  Later submission to broken version -> deterministic rollback
PASS  Authority-only recovery through new plan version
PASS  New version starts ACTIVE
PASS  Final counters: broken_count=1, version_count=2, submission_count=2
```

Only the runtime behavior above is claimed as tested.
