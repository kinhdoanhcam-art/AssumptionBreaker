# AssumptionBreaker

**Asymmetric contradiction detection for explicit plan assumptions on GenLayer.**

AssumptionBreaker stores an immutable assumption for each plan version and lets only a workspace-specific immutable observer allowlist submit new context.

The contract asks one narrow semantic question:

> If the submitted context is taken as given for this evaluation, does it directly and materially contradict the immutable assumption?

The contract does **not** claim that submitted context is true in the outside world.

## Semantic Verdicts

```text
ASSUMPTION_BROKEN
ASSUMPTION_HOLDS
```

`ASSUMPTION_HOLDS` means only that the submitted context has not clearly contradicted the assumption. It does not prove the assumption true.

## Safety Direction

`ASSUMPTION_BROKEN` causes an irreversible latch:

```text
ACTIVE -> REVALIDATION_REQUIRED
```

Because this consequence is one-way, ambiguous or malformed semantic output falls toward the recoverable branch:

```text
ASSUMPTION_HOLDS
```

Non-convergence reverts and writes no consequential state.

## Deterministic Rules

- Workspace creator becomes authority.
- Observer allowlist is fixed at workspace creation.
- Only allowlisted observers may submit context.
- Assumptions are immutable within each plan version.
- `ASSUMPTION_HOLDS` leaves the plan version active.
- `ASSUMPTION_BROKEN` permanently latches that version to `REVALIDATION_REQUIRED`.
- Once latched, further submissions to that version revert deterministically before another AI call.
- Recovery requires authority to create a new immutable plan version with a new assumption.
- No global deployer admin.
- No token, payment, frontend, or external URL dependency.

## Why GenLayer

The difficult boundary is semantic:

- additional context is not necessarily contradiction;
- mentioning the same subject is not contradiction;
- scope clarification is not contradiction;
- direct material negation is contradiction.

A hard-coded rule cannot reliably distinguish these cases in natural language.

## Deployed Contract

StudioNet:

```text
0xcE4a4Ff2E75A012809AC4C95af52c4B1457ecD03
```

Explorer:

https://explorer-studio.genlayer.com/address/0xcE4a4Ff2E75A012809AC4C95af52c4B1457ecD03

## Runtime-Tested Flow

1. Created workspace with plan v1, explicit assumption, and one observer.
2. Observer submitted same-subject but non-contradictory context -> `ASSUMPTION_HOLDS`.
3. Observer submitted direct contradiction -> `ASSUMPTION_BROKEN`.
4. Version 1 latched to `REVALIDATION_REQUIRED`.
5. Further submission to v1 reverted deterministically.
6. Authority created plan v2 with a new assumption -> `ACTIVE`.

See `TESTING.md`.

## Files

```text
AssumptionBreaker.py
README.md
TESTING.md
SUBMISSION_NOTE.md
```
