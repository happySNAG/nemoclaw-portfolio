<p align="center">
  <img src="assets/hero-banner.svg" alt="NemoClaw — trustworthy AI and software systems for understanding, stewardship, and human decision-making" width="100%">
</p>

<h1 align="center">NemoClaw</h1>

<p align="center">
  <strong>Trustworthy AI and software systems for understanding, stewardship, and human decision-making.</strong>
</p>

<p align="center">
  <img alt="Type: Portfolio ecosystem" src="https://img.shields.io/badge/type-portfolio%20ecosystem-1f3a5f">
  <img alt="Public showcases: 5" src="https://img.shields.io/badge/public%20showcases-5-2e7d5b">
  <img alt="Model: Evidence-first" src="https://img.shields.io/badge/model-evidence--first-6ea8fe">
  <img alt="Design: Local-first" src="https://img.shields.io/badge/design-local--first-3f6ea0">
  <img alt="Authority: Human-in-the-loop" src="https://img.shields.io/badge/authority-human--in--the--loop-7c6cf0">
  <img alt="License: Viewable showcase" src="https://img.shields.io/badge/license-viewable%20showcase-6b7280">
</p>

---

> [!IMPORTANT]
> **This is a portfolio and ecosystem landing page, not a product release.**
> The repositories linked here are public showcases: documentation, architecture writeups, design rationale, and sanitized visuals of real private applications. They do not ship production source code, personal data, or credentials. Nothing here is a commercial deployment, and no project claims external adoption.

NemoClaw is the front door to a group of software projects that share one conviction: a system that touches someone's life, information, or irreplaceable files has to be able to show its work.

Each project is built independently, for a different domain. What connects them is the engineering — evidence before assumptions, provenance attached to conclusions, uncertainty made visible instead of smoothed over, and a human left holding the authority to decide.

The showcases below are the public face of that work. The production implementations remain private by design.

## Contents

- [The projects](#the-projects)
- [How the ecosystem fits together](#how-the-ecosystem-fits-together)
- [Shared engineering principles](#shared-engineering-principles)
- [Why these projects belong together](#why-these-projects-belong-together)
- [Current status](#current-status)
- [Active private development](#active-private-development)
- [Where this is going](#where-this-is-going)
- [Repository guide](#repository-guide)
- [About the builder](#about-the-builder)
- [Explore the ecosystem](#explore-the-ecosystem)
- [License](#license)

## The projects

### 🟣 Skippy · Human-centered personal AI

A personal AI companion for iPhone and Apple Watch that helps one person understand their life, not just answer their questions.

**Engineering theme.** Consent before memory. Personal context is brought together only where the person approved it, and stays inspectable and revocable.

**Status:** public portfolio showcase · **[Skippy-AI-Companion →](https://github.com/happySNAG/Skippy-AI-Companion)**

### 🟢 Polis · Governed civic intelligence

Civic intelligence that helps residents understand local government through source-grounded, nonpartisan answers.

**Engineering theme.** Provenance and governance. Every answer carries its sources, its freshness, and its uncertainty — residents are shown *why* an answer should be trusted rather than asked to trust the software.

**Status:** public portfolio showcase · **[Polis-Civic-Intelligence →](https://github.com/happySNAG/Polis-Civic-Intelligence)**

### 🔵 World · Source-grounded knowledge infrastructure

A knowledge engine for understanding people, places, events, organizations, and ideas over time.

**Engineering theme.** Evidence and temporal reasoning. Conclusions stay attached to what supports them, when it was learned, and how confident the system is entitled to be — including the freedom to say it does not know.

**Status:** public portfolio showcase · **[World-Knowledge-Engine →](https://github.com/happySNAG/World-Knowledge-Engine)**

### 🟡 Crate · Local-first digital stewardship

Local-first music stewardship for evidence-based deduplication, safe consolidation, and long-term preservation of large personal libraries.

**Engineering theme.** Safety around irreversible actions. Deletion and consolidation are the hardest operations to take back, so they are gated behind evidence, review, and reversible steps.

**Status:** public portfolio showcase · **[Crate-Music-Stewardship →](https://github.com/happySNAG/Crate-Music-Stewardship)**

### ⚪ Nemoclaw Platform · Operator-controlled AI operations

An earlier project, published here as a case study: a local-first operating layer for AI workflows, where workers run on the operator's own hardware and high-impact actions wait in an approval queue.

**Engineering theme.** Human authority at execution time. Routing, health, and readiness are surfaced so an operator can answer one question — is this safe to act on right now.

**Status:** public case study, hosted in this repository · **[Read the case study →](https://happysnag.github.io/nemoclaw-portfolio/)**

## How the ecosystem fits together

<p align="center">
  <img src="assets/ecosystem.svg" alt="Diagram: NemoClaw is the umbrella identity above four independent public showcases — Skippy, Polis, World, and Crate — which share a common engineering foundation of evidence, provenance, consent, governance, explicit uncertainty, human control, and safe execution." width="100%">
</p>

These projects share a philosophy, not a runtime. Each one is designed, built, versioned, and published on its own, with its own stack and its own visual identity. There is no common production database, no shared service, and no cross-project dependency implied by this diagram.

What is genuinely shared is the engineering posture underneath — and that is the point. The same principles were applied to four very different problems to see whether they hold up.

## Shared engineering principles

| Principle | What it means in practice |
| --- | --- |
| **Honesty over appearance** | A system that looks confident and is wrong is worse than one that says it does not know. |
| **Evidence before inference** | Conclusions are built from something checkable, not from fluent-sounding assumption. |
| **Provenance everywhere** | Answers carry where they came from, when, and what supports them. |
| **Explicit uncertainty** | Confidence is stated, not implied. Gaps stay visible. |
| **Human authority** | The person decides. Software prepares, explains, and waits. |
| **Consent before memory or action** | Nothing is remembered or acted on because it was merely technically possible. |
| **Deterministic where practical** | Inspectable, repeatable behavior is preferred to opaque cleverness. |
| **Local-first where appropriate** | Personal and irreplaceable data stays on the owner's hardware when that is the right answer. |
| **Fail closed** | When the system is unsure or degraded, it stops rather than guesses. |
| **Safe boundaries around irreversible actions** | Anything hard to undo is gated, reviewed, and recoverable. |
| **No hidden automation** | If the system did something, it is visible and attributable. |
| **No unsupported confidence** | Refusal is a valid answer. Fabrication never is. |

The long form, with the reasoning and the cost behind each one, is in **[ENGINEERING_PRINCIPLES.md](ENGINEERING_PRINCIPLES.md)**.

## Why these projects belong together

They look unrelated on the surface — a watch app, a civic tool, a knowledge engine, a music library manager. They are the same argument tested in four places.

- **Skippy** applies trust and consent to *personal* information, where the cost of overreach is intimacy violated.
- **Polis** applies provenance and governance to *public* information, where the cost of being wrong is civic trust.
- **World** applies evidence and temporal reasoning to *knowledge*, where the cost of being wrong compounds quietly over time.
- **Crate** applies safety and stewardship to *irreplaceable files*, where the cost of being wrong is permanent.

Four domains, four failure modes, one discipline. A principle that only works in the easy case is not a principle — so each project takes the same ideas somewhere they are genuinely inconvenient.

## Current status

| | Project | State | Where |
| --- | --- | --- | --- |
| 🟣 | **Skippy** | Public portfolio showcase | [Repository](https://github.com/happySNAG/Skippy-AI-Companion) |
| 🟢 | **Polis** | Public portfolio showcase | [Repository](https://github.com/happySNAG/Polis-Civic-Intelligence) |
| 🔵 | **World** | Public portfolio showcase | [Repository](https://github.com/happySNAG/World-Knowledge-Engine) |
| 🟡 | **Crate** | Public portfolio showcase | [Repository](https://github.com/happySNAG/Crate-Music-Stewardship) |
| ⚪ | **Nemoclaw Platform** | Public case study, working prototype | [Case study](https://happysnag.github.io/nemoclaw-portfolio/) |
| ⚫ | **Anvil** | Not yet published | Planned future showcase |

Every showcase documents a real private application. None of them is a released product, a hardened multi-tenant service, or an open-source distribution of production code.

## Active private development

Work continues outside these public repositories. It is described in general terms because the implementations, data, and infrastructure are private:

- ongoing product implementation behind the showcased projects
- shared internal infrastructure and tooling
- model evaluation and comparison work
- governed integrations, where an external system may act only under explicit policy

No completion dates, internal architecture details, or private repository contents are published here.

## Where this is going

The direction is depth rather than breadth: taking the same principles further into the places where they are hardest to hold — long-horizon memory that stays governed, evidence that survives correction and revision, and automation that remains legible to the person accountable for it.

**Anvil** is a planned future public showcase. It has no published repository yet, and nothing here should be read as a commitment to a date. Details are in **[ROADMAP.md](ROADMAP.md)**.

## Repository guide

| Document | Purpose |
| --- | --- |
| **[ECOSYSTEM.md](ECOSYSTEM.md)** | What NemoClaw is, how the projects relate, and what they deliberately do not share |
| **[PROJECTS.md](PROJECTS.md)** | The full catalog of projects, with scope, stack, and public status |
| **[ENGINEERING_PRINCIPLES.md](ENGINEERING_PRINCIPLES.md)** | The principles behind every project, and what each one costs |
| **[ROADMAP.md](ROADMAP.md)** | Published showcases, active private development, and future direction |
| **[RELEASE_NOTES.md](RELEASE_NOTES.md)** | What changed in this landing page |
| **[PLATFORM_CASE_STUDY.md](PLATFORM_CASE_STUDY.md)** | The Nemoclaw operations-platform case study hosted in this repository |
| **[SECURITY.md](SECURITY.md)** | What this repository must never contain, and how to report a concern |
| **[CONTRIBUTING.md](CONTRIBUTING.md)** | How this showcase accepts feedback |
| **[LICENSE](LICENSE)** | Portfolio-evaluation terms |

This repository also serves the Nemoclaw platform case study — `index.html`, `portfolio.css`, `screenshots/`, and a short demo video — at [happysnag.github.io/nemoclaw-portfolio](https://happysnag.github.io/nemoclaw-portfolio/).

## About the builder

NemoClaw is the work of **Seth J. Leopold**.

These projects are how the questions get answered in practice: what consent actually looks like in an interface, what a system owes you when it is uncertain, and what has to be true before software is allowed to do something you cannot take back.

The public repositories are written to be read — architecture, tradeoffs, safety models, and the reasoning behind the decisions, rather than a feature list.

## Explore the ecosystem

- **[Skippy](https://github.com/happySNAG/Skippy-AI-Companion)** — human-centered personal AI for iPhone and Apple Watch
- **[Polis](https://github.com/happySNAG/Polis-Civic-Intelligence)** — governed civic intelligence for residents
- **[World](https://github.com/happySNAG/World-Knowledge-Engine)** — source-grounded knowledge infrastructure
- **[Crate](https://github.com/happySNAG/Crate-Music-Stewardship)** — local-first stewardship for irreplaceable files
- **[Nemoclaw Platform](https://happysnag.github.io/nemoclaw-portfolio/)** — operator-controlled AI operations case study

## License

This repository is provided for portfolio review and evaluation. Production source code, personal data, and private infrastructure are not included and not licensed. See **[LICENSE](LICENSE)**.

<p align="center">
  <sub>© 2026 NemoClaw · Public portfolio landing page · Production source kept private by design.</sub>
</p>
