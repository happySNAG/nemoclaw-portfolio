# Engineering Principles

> **What this document is.** The principles that govern every project in the NemoClaw portfolio, what each one means in practice, and what each one costs. A principle with no cost is a slogan.

These are not aspirations written after the fact. They are the constraints the projects were built under, which is why several of them make the software slower, quieter, or less impressive than it could otherwise be.

---

## 1. Honesty over appearance

A system that looks confident and is wrong is worse than one that admits it does not know.

**In practice:** no invented citations, no smoothed-over gaps, no interface that implies certainty the underlying evidence does not support. Empty states say "no evidence found" rather than filling space.

**What it costs:** demos are less impressive. A visible "I don't know" is a worse screenshot than a fluent paragraph.

## 2. Evidence before inference

Conclusions are built from something checkable. Inference is allowed, but it is labeled as inference and kept separable from what was actually observed.

**In practice:** claims trace back to a source record. Derived judgments are marked as derived. A user can always ask what this is based on and get a real answer.

**What it costs:** more storage, more schema, and a harder time producing a confident single-sentence answer.

## 3. Provenance everywhere

Every meaningful piece of information carries where it came from, when it arrived, and what supports it.

**In practice:** provenance is a first-class field, not a logging afterthought. It survives transformation, summarization, and correction.

**What it costs:** provenance must be maintained through every pipeline stage, which constrains how aggressively data can be reshaped.

## 4. Explicit uncertainty

Confidence is stated rather than implied by tone. Gaps stay visible instead of being papered over.

**In practice:** freshness, coverage, and confidence are surfaced in the interface. Stale information is shown as stale rather than silently served.

**What it costs:** more interface complexity, and users occasionally see that the system knows less than they hoped.

## 5. Human authority

The person decides. Software prepares, explains, and waits.

**In practice:** consequential actions are proposed, not performed. The system's job is to make the decision well-informed, not to make it.

**What it costs:** less automation, more friction, and a product that cannot claim to run unattended.

## 6. Consent before memory or action

Nothing is remembered or acted upon merely because it was technically possible to remember or act.

**In practice:** memory is opt-in, scoped, inspectable, and revocable. Access to a data source is a decision the person makes explicitly and can withdraw.

**What it costs:** the system knows less, and onboarding requires asking rather than assuming.

## 7. Deterministic and inspectable where practical

Where behavior can be deterministic, it is. Where it cannot be, it is at least inspectable.

**In practice:** rules, thresholds, and scoring are written down and reviewable. Model output is bounded by explicit checks rather than trusted on its own.

**What it costs:** more engineering effort than handing the whole problem to a model and hoping.

## 8. Local-first where appropriate

Personal and irreplaceable data stays on the owner's hardware when that is the right answer — which, for personal context and irreplaceable files, it usually is.

**In practice:** on-device and on-machine processing by default, with any external call being an explicit, visible choice rather than a hidden default.

**What it costs:** harder engineering, tighter resource limits, and no free scaling story.

## 9. Fail closed

When the system is unsure, degraded, or missing evidence, it stops rather than guesses.

**In practice:** missing provenance blocks a claim. A failed readiness check blocks an action. Degraded input produces a refusal, not a lower-quality answer presented at full confidence.

**What it costs:** the system is unavailable at exactly the moments a less careful one would have produced something.

## 10. Safe boundaries around irreversible actions

Anything that cannot be taken back is gated, reviewed, and recoverable.

**In practice:** destructive operations are staged, previewed, and reversible where possible. Evidence thresholds are higher for irreversible steps than reversible ones. Nothing that deletes acts on inference alone.

**What it costs:** slower workflows, and more code devoted to undo paths than to the operation itself.

## 11. No hidden automation

If the system did something, it is visible and attributable.

**In practice:** actions are logged in a form a human can actually read. Background behavior is disclosed. There are no silent writes.

**What it costs:** less "magic," and more surface area to explain.

## 12. No unsupported confidence

Refusal is a valid answer. Fabrication never is.

**In practice:** the system declines rather than inventing a plausible response, and says which piece of evidence it would need in order to answer.

**What it costs:** answer rates go down. This is the correct trade.

---

## How these show up per project

| Principle | Sharpest expression |
| --- | --- |
| Consent before memory | **Skippy** — personal context is opt-in, scoped, and revocable |
| Provenance and governance | **Polis** — every civic answer carries sources, freshness, and uncertainty |
| Evidence and temporal correctness | **World** — conclusions stay attached to evidence and to time |
| Safe irreversible actions | **Crate** — deletion and consolidation are evidence-gated and staged |
| Human authority at execution | **Nemoclaw Platform** — high-impact actions wait in an approval queue |

## The test

The principles are only real if they hold where they are inconvenient. Each project was chosen partly because it puts one of them under genuine pressure:

- Skippy could know more if it asked for less consent.
- Polis could answer faster if it dropped provenance.
- World could sound smarter if it hid its uncertainty.
- Crate could finish sooner if it trusted its own inference about duplicates.
- The platform could automate more if it stopped waiting for an operator.

None of them do. That is the portfolio.
