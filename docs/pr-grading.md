# PR grading rules

## Purpose and audience

This document is the rubric for pull request descriptions across the organisation. It is read by
both humans and agents. [`PULL_REQUEST_TEMPLATE.md`](../PULL_REQUEST_TEMPLATE.md) is the *form* —
the sections to fill in; this document is the *rubric* — what belongs in each section and how the
risk class is assigned.

A PR description is the author's half of the review evidence bundle: the reviewer reads it to
understand **why the change exists** and **where its risk sits**, then reviews as deeply as that
risk demands. The diff already shows what changed line by line — the description's job is the why
and the where, not a recap of the what. **The author explains, the system attests:** never write
by hand a claim a machine already proves (pipeline results, the diff itself). The system attaches
the rest of the bundle — verification evidence, automated review findings, and provenance.

Keep it tight. Fill every section, but pad none — a section carries only what the reviewer can't
get from the diff. Leave no placeholder comments in the final description.

## Section-by-section requirements

### Summary — always, in the open

One short, focused sentence from the reader's perspective: what this changes and, in a few words,
why. Include the ticket ID if there is one. It is the headline a reviewer reads without expanding
the bundle — not the full intent. No file, endpoint, or type enumeration; that is the diff's job.

### Intent — always, in the bundle

What the change is trying to achieve and the problem it solves. Record approaches you tried and
abandoned, and why — that reasoning is the most expensive thing to reconstruct later. Link the
ticket if one exists (branch names often point at one — `eidp-412-…` → EIDP-412; read it) and, for
larger work, the approach you wrote before implementation. Don't invent a ticket or a doc that
doesn't exist. Write in your own voice; first person and plain is good.

### Context — always, in the bundle

Why the change is necessary now, and what surrounds it: cross-PR interactions, known conflicts,
deliberate leftovers, and epic or stack position ("stacks on #670", "the last PR for EIDP-261").
Link relevant issues, documentation, or ADRs when they exist — don't manufacture references. Keep
it to what the ticket and Intent don't already cover.

### Rollback — Medium/High risk

Concrete steps to revert the change, and whether that path has been **tested**. A redeploy of the
previous version does **not** roll back a migration or a backfill — if the change mutates
persistent state, say what actually undoes it. Don't claim the path was tested if you didn't see it
tested; write "not yet tested — confirm before merge" instead.

### Risk class — always

State the tier — Low, Medium, or High — and the one criterion that sets it (see
[Risk classification](#risk-classification)). The class is author-assigned and reviewer-checked: a
reviewer may upgrade it but never downgrade it, so when you are between two, choose the higher.

### Risk hunks — Medium/High risk

Mark which parts of the diff carry the risk, so the reviewer reads those closely and fast-tracks
the rest. Number them; each hunk names a file, states the risk, and marks it **accepted** (a
deliberate, justified risk) or **open** (still needs the reviewer's attention). If a risky hunk
sits in a file that would be low-risk on its own — because it changes the input, output, or error
handling of the risky path — mark it anyway; that is exactly what a reviewer would otherwise miss.
Omit this section for Low-risk changes.

### Out of scope

What a reviewer might reasonably expect but this PR deliberately leaves out, to pre-empt a "why
didn't you also…". Omit if there is nothing to say.

### Don't fabricate — applies throughout

Every factual claim must trace to a source you actually read: why the change was needed, what the
code was like *before*, what another PR or ticket did, what a person said, whether a rollback was
tested. Plausibility is not evidence. Distinguish what you **verified** from what you **assumed**,
and say which. If you can't reach a source and don't already know the why, write a stub that admits
it rather than inventing one — a stub beats a confident wrong story, because reviewers anchor on the
description and will validate a plausible fabrication rather than challenge it.

## Risk classification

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

### High (deep review)

Any of:

- Touches authentication, authorization, session handling, or cryptographic code
- Runs a data migration or backfill that mutates persistent state in a way that redeploying the
  previous version cannot undo
- Changes production deployment manifests or infrastructure with cluster-wide scope
- Changes code that handles customer data or billing, or makes a breaking change to an external
  interface
- Changes permissions, roles, tokens, or service access
- Cannot be rolled back by reverting the commit and redeploying

### Medium (standard review)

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

### Low (fast-track review)

None of the above. Typical: documentation, test-only changes, copy and small UI tweaks, internal
experiments and throw-away prototypes, code behind a feature flag that is off in production, dev
tooling, straightforward refactors with no behaviour change.

### Escalation triggers

Regardless of the criteria above, upgrade the class if the PR is hard to understand, unusually
large, or changes behaviour in multiple layers. (Introducing a new dependency is already a Medium
criterion above, so it is not repeated here.)

### What each tier requires of the reviewer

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

## How agents consume this

An agent writing a PR description fetches the template and this rubric at run time rather than
relying on remembered norms. The two canonical fetch commands:

```bash
gh api repos/eidp/.github/contents/PULL_REQUEST_TEMPLATE.md -H "Accept: application/vnd.github.raw"
gh api repos/eidp/.github/contents/docs/pr-grading.md -H "Accept: application/vnd.github.raw"
```

Both work regardless of repository visibility. If either fetch fails, the agent must stop and
report — it must not fall back to writing a description from memory, because stale remembered norms
are exactly what this setup removes.

## AGENTS.md snippet

Paste this into a downstream repo's `AGENTS.md` so any agent writing a PR there follows the org
norms:

```markdown
## PR descriptions

Before writing a PR description, fetch the org template and grading rules and follow them:

    gh api repos/eidp/.github/contents/PULL_REQUEST_TEMPLATE.md -H "Accept: application/vnd.github.raw"
    gh api repos/eidp/.github/contents/docs/pr-grading.md -H "Accept: application/vnd.github.raw"

Fill every section of the template, leave no placeholder comments, and classify the risk per the
grading rules. If either fetch fails, stop and report — do not write the description from memory.
```
