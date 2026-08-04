# Risk classes

The risk class of a change sets its review depth and how much of the evidence bundle the author
fills in. It is the classification rubric referenced by
[`PULL_REQUEST_TEMPLATE.md`](../PULL_REQUEST_TEMPLATE.md) and [`pr-grading.md`](pr-grading.md).

The risk class sets the review depth: **High → deep review, Medium → standard review, Low →
fast-track review.** It is determined by what the change *touches*, not by the author's judgement
or the diff size. Go through the criteria top-down; the **highest class with at least one matching
criterion wins.** If in doubt between two, pick the higher one.

This is an author-assigned, reviewer-checked classification, interim until the pipeline classifies
automatically. A reviewer may upgrade a class, never downgrade it.

An *external interface* means any interface that consumers outside the component rely on — an HTTP
or GraphQL API, a published library API, a webhook or RPC contract, an event or message schema, or
the command-and-flag surface of a CLI library. It is defined by having external consumers, not by
the technology; an interface used only within the component is not one.

## High (deep review)

Any of:

- Touches authentication, authorization, session handling, or cryptographic code
- Runs a data migration or backfill that mutates persistent state in a way that redeploying the
  previous version cannot undo
- Changes production deployment manifests or infrastructure with cluster-wide scope
- Changes code that handles customer data or billing, or makes a breaking change to an external
  interface
- Changes permissions, roles, tokens, or service access
- Cannot be rolled back by reverting the commit and redeploying

## Medium (standard review)

Not high, and any of:

- Changes the database schema
- Changes CI/CD pipeline definitions
- Makes a backward-compatible change to an external interface (e.g. a new endpoint or optional
  field)
- Changes production code on a request-serving path
- Changes configuration that affects runtime behaviour in production
- Changes error handling, logging of potentially sensitive data, or input validation
- Adds a new dependency or upgrades the major version of a dependency in a production code path
- Touches more than ~300 changed lines of production code, regardless of content

## Low (fast-track review)

None of the above. Typical: documentation, test-only changes, copy and small UI tweaks, internal
experiments and throw-away prototypes, code behind a feature flag that is off in production, dev
tooling, straightforward refactors with no behaviour change.

## Escalation triggers

Regardless of the criteria above, upgrade the class if the PR is hard to understand, unusually
large, or changes behaviour in multiple layers. (Introducing a new dependency is already a Medium
criterion above, so it is not repeated here.)

## What each tier requires of the reviewer

All tiers keep the four-eyes principle: every change is approved by at least one other engineer.

- **Low (fast-track):** the reviewer checks that the evidence bundle is consistent — scope
  contained, risk class correct, pipeline green — and approves. No manual code review required.
  Evidence bundle: Intent and Context only.
- **Medium (standard):** the reviewer verifies the bundle, then checks that intent matches the
  diff, the risk hunks are correctly identified, and the verification evidence exercises the changed
  behaviour; inspects the marked risk hunks; and verifies any new or changed dependency's identity,
  version, and source. Line-by-line review of the rest is not required. Evidence bundle adds Risk
  hunks and Rollback.
- **High (deep):** the reviewer verifies the full bundle and reviews line-by-line the hunks that
  triggered the classification, anything that changes their inputs, outputs, or error handling (even
  in otherwise-low-risk files), the rollback plan (confirm it was tested and actually covers the
  risky part — a redeploy does not roll back a migration), and that the verification evidence
  exercises the risky behaviour specifically. Out of scope even here: generated code (verify the
  generator input instead), mechanical renames confirmed by tooling, test code except tests that
  constitute the verification evidence, and formatting-only hunks.

The tier definitions and review depths follow the "Towards smoother reviews" working agreement,
which extends the Definition of Done.
