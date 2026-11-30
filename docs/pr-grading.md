# PR grading rules

## Purpose and audience

This document is the rubric for pull request descriptions across the organisation. It is read by
both humans and agents. [`PULL_REQUEST_TEMPLATE.md`](../PULL_REQUEST_TEMPLATE.md) is the *form* —
the sections to fill in; this document is the *rubric* — what belongs in each section.

A PR description is the author's half of the review evidence bundle: the reviewer reads it to
understand **why the change exists** and **where its risk sits**, then reviews as deeply as that
risk demands. The diff already shows what changed line by line — the description's job is the why
and the where, not a recap of the what. **The author explains, the system attests:** never write
by hand a claim a machine already proves (pipeline results, the diff itself). The system attaches
the rest of the bundle — verification evidence, automated review findings, and provenance.

Keep it tight. Fill every section, but pad none — a section carries only what the reviewer can't
get from the diff. Leave no placeholder comments in the final description.

## Risk classification

The risk tiers and the criteria that assign them live in [`risk-classes.md`](risk-classes.md):
Low → fast-track, Medium → standard, High → deep review, along with the review depth and
evidence-bundle depth each tier calls for. Classify every PR against that document.

After the risk class is determined, the author sets the chosen class as a label on the PR: `risk:low` for Low, 
`risk:medium` for Medium, and `risk:high` for High. The class is author-assigned and reviewer-checked: a reviewer may
upgrade it but never downgrade it, so when you are between two, choose the higher.

## Section-by-section requirements

### Summary — always, in the open

One short, focused sentence from the reader's perspective: what this changes and, in a few words,
why. Include the ticket ID if there is one. It is the headline a reviewer reads without expanding
the bundle — not the full intent. No file, endpoint, or type enumeration; that is the diff's job.

### Intent — always, in the bundle

What the change is trying to achieve and the problem it solves. Link the ticket if one exists. Don't invent a 
ticket or a doc that doesn't exist. Write in your own voice; first person and plain is good.

### Context — always, in the bundle

Why the change is necessary now, and what surrounds it: cross-PR interactions, known conflicts,
deliberate leftovers, and epic or stack position ("stacks on #670", "the last PR for EIDP-261").
Link relevant issues, documentation, or ADRs when they exist — don't manufacture references. Keep
it to what the ticket and Intent don't already cover.

### Rollback — only for Medium/High risk

Concrete steps to revert the change, and whether that path has been **tested**. A redeploy of the
previous version does **not** roll back a migration or a backfill — if the change mutates
persistent state, say what actually undoes it. Don't claim the path was tested if you didn't see it
tested; write "not yet tested — confirm before merge" instead.

### Risk hunks — only for Medium/High risk

Mark which parts of the diff carry the risk, so the reviewer reads those closely and can fast-track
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

## How agents consume this

An agent writing a PR description fetches the template and these rules at run time rather than
relying on remembered norms. The three canonical fetch commands:

```bash
gh api repos/Trustengine-AI/.github/contents/PULL_REQUEST_TEMPLATE.md -H "Accept: application/vnd.github.raw"
gh api repos/Trustengine-AI/.github/contents/docs/pr-grading.md -H "Accept: application/vnd.github.raw"
gh api repos/Trustengine-AI/.github/contents/docs/risk-classes.md -H "Accept: application/vnd.github.raw"
```

All work regardless of repository visibility. If any fetch fails, the agent must stop and
report — it must not fall back to writing a description from memory, because stale remembered norms
are exactly what this setup removes.
