# The NemoClaw Ecosystem

> **What this document is.** An explanation of what NemoClaw is, how the projects relate to one another, and — just as importantly — what they deliberately do not share.

## What NemoClaw is

NemoClaw is an umbrella identity for a portfolio of software projects built by Seth J. Leopold. It is not a company, not a product, and not a platform that the other projects run on top of.

It exists because the projects kept arriving at the same engineering conclusions from different directions. A personal AI companion, a civic information tool, a knowledge engine, and a music-library steward have almost nothing in common at the surface. Underneath, they all had to answer the same questions:

- Where did this claim come from?
- How sure is the system allowed to be?
- What happens when it does not know?
- Who is permitted to decide?
- What happens when the action cannot be undone?

NemoClaw is the name for the answers.

## What the ecosystem contains

| Project | Domain | Public status |
| --- | --- | --- |
| **[Skippy](https://github.com/happySNAG/Skippy-AI-Companion)** | Personal AI on iPhone and Apple Watch | Public portfolio showcase |
| **[Polis](https://github.com/happySNAG/Polis-Civic-Intelligence)** | Civic intelligence for residents | Public portfolio showcase |
| **[World](https://github.com/happySNAG/World-Knowledge-Engine)** | Source-grounded knowledge infrastructure | Public portfolio showcase |
| **[Crate](https://github.com/happySNAG/Crate-Music-Stewardship)** | Local-first music stewardship | Public portfolio showcase |
| **[Nemoclaw Platform](https://happysnag.github.io/nemoclaw-portfolio/)** | Operator-controlled AI operations | Public case study, working prototype |
| **Anvil** | Not disclosed | Planned future showcase, not yet published |

Full detail on each is in [PROJECTS.md](PROJECTS.md).

## How the projects relate

They are four applications of one philosophy, each chosen because it stresses a different part of it.

### Skippy — trust and consent applied to personal information

Skippy handles the most intimate category of data a person has. The hard problem is not capability; it is restraint. Consent has to be a real mechanism rather than a checkbox, memory has to be inspectable and revocable, and the person has to remain able to see what the system believes about them.

**What it stresses:** consent, privacy, and user control.

### Polis — provenance and governance applied to public information

Polis answers questions about local government, where a confident wrong answer damages civic trust and a partisan framing disqualifies the tool entirely. Answers must carry their sources, their freshness, and their uncertainty, and the system must be governed — accountable for what it publishes and willing to decline.

**What it stresses:** provenance, freshness, governance, and nonpartisanship.

### World — evidence and temporal reasoning applied to knowledge

World builds understanding that accumulates. That makes error compounding the central risk: a wrong fact absorbed today quietly poisons conclusions for years. So conclusions stay attached to their evidence, knowledge is time-aware, corrections propagate, and confidence is explicit.

**What it stresses:** evidence, traceability, temporal correctness, and explainability.

### Crate — safety and stewardship applied to irreplaceable files

Crate operates on real files on real drives, where the worst outcome is permanent. Deduplication and consolidation are irreversible-risk workflows, so decisions are evidence-based, reviewable, and staged rather than executed on inference alone.

**What it stresses:** safe handling of irreversible actions, local-first design, and human review.

### Nemoclaw Platform — human authority applied at execution time

The platform case study addresses the moment when software is about to act on a real system. High-impact actions wait for an operator decision, workers run on the operator's own hardware, and readiness is surfaced so the operator can judge whether it is safe to proceed.

**What it stresses:** approval gates, auditability, and local-first execution.

## What they intentionally do not share

This matters more than the similarities, because portfolio ecosystems are easy to oversell.

- **No shared production runtime.** There is no NemoClaw service the other projects call.
- **No shared database.** Each project owns its own storage, on its own terms.
- **No cross-project dependency.** None of the four public showcases requires another to function.
- **No shared codebase.** They differ by stack — Swift and SwiftUI, Python, SQLite, on-device and desktop targets.
- **No shared deployment or release train.** Each is versioned and published independently.
- **No shared visual identity beyond the parent.** Each project keeps its own colors and voice; NemoClaw's deep-navy identity belongs to the umbrella, not to the children.
- **No shared user data.** Nothing is pooled across projects.

If a future integration is ever built, it will be documented as a real dependency. Until then, the relationship is conceptual and methodological — which is a claim that can actually be checked by reading the repositories.

## What is genuinely shared

- The engineering principles in [ENGINEERING_PRINCIPLES.md](ENGINEERING_PRINCIPLES.md).
- A consistent approach to public disclosure: showcase documentation, private implementation.
- A refusal to let a demo imply a deployment.
- The same person's judgment about what a system owes the human using it.

## Current public portfolio status

All five public repositories are showcases or case studies. They contain documentation, architecture and safety writeups, diagrams, and sanitized visuals. They do not contain:

- production source code
- personal data, libraries, or databases
- credentials, tokens, or private configuration
- customer, revenue, or adoption claims

There are no commercial deployments, no external users, and no partnerships represented anywhere in this ecosystem. Where a project is a prototype, it is labeled a prototype. Where work is private, it is described only in general terms.

## Reading order

1. **[README.md](README.md)** — the one-minute overview.
2. **This document** — how the pieces relate.
3. **[ENGINEERING_PRINCIPLES.md](ENGINEERING_PRINCIPLES.md)** — the reasoning underneath all of it.
4. **[PROJECTS.md](PROJECTS.md)** — the catalog, then the individual repositories.
