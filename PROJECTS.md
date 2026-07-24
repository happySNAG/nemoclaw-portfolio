# Projects

> **What this document is.** The catalog of NemoClaw projects, with scope, engineering focus, and honest public status for each.

**Status vocabulary used throughout:**

| Label | Meaning |
| --- | --- |
| **Public portfolio showcase** | A public repository of documentation, architecture, and sanitized visuals describing a real private application. No production source. |
| **Public case study** | A published writeup of a working prototype, including screenshots and media. No production source. |
| **Active private development** | Real implementation work happening in private repositories. Described only in general terms. |
| **Planned future showcase** | Intended for future publication. No public repository exists yet. |

---

## 🟣 Skippy

**Human-centered personal AI**

A personal AI companion for iPhone and Apple Watch that brings approved personal context into one understandable view, while keeping privacy, transparency, consent, and user control at the center of every interaction.

| | |
| --- | --- |
| **Domain** | Personal AI, on-device |
| **Platforms** | iOS, watchOS |
| **Stack** | Swift, SwiftUI |
| **Engineering focus** | Consent before memory; privacy-first design; inspectable and revocable context |
| **Status** | Public portfolio showcase |
| **Repository** | [happySNAG/Skippy-AI-Companion](https://github.com/happySNAG/Skippy-AI-Companion) |

**Why it is in the portfolio.** Personal data is where restraint matters more than capability. Skippy is the test of whether consent can be a real mechanism rather than a dialog box.

---

## 🟢 Polis

**Governed civic intelligence**

Civic intelligence that helps residents understand local government by bringing agendas, minutes, budgets, ordinances, and public notices into one experience — while preserving provenance, freshness, uncertainty, and human review.

| | |
| --- | --- |
| **Domain** | Civic technology, public information |
| **Stack** | Swift, SwiftUI, Python |
| **Development approach** | Synthetic-first |
| **Engineering focus** | Provenance, freshness, governance, nonpartisan framing, human review |
| **Status** | Public portfolio showcase |
| **Repository** | [happySNAG/Polis-Civic-Intelligence](https://github.com/happySNAG/Polis-Civic-Intelligence) |

**Why it is in the portfolio.** Public information is where a confident wrong answer costs civic trust. Polis is the test of whether a system can show its work well enough that residents do not have to take it on faith.

---

## 🔵 World

**Source-grounded knowledge infrastructure**

A knowledge engine that turns documents, events, records, and research into structured knowledge with its evidence still attached — traceable to where it came from, when it was learned, and how confident the system should be.

| | |
| --- | --- |
| **Domain** | Knowledge infrastructure, systems architecture |
| **Engineering focus** | Evidence-first modeling, provenance, temporal reasoning, corrections, explicit uncertainty |
| **Design** | Local-first |
| **Status** | Public portfolio showcase |
| **Repository** | [happySNAG/World-Knowledge-Engine](https://github.com/happySNAG/World-Knowledge-Engine) |

**Why it is in the portfolio.** Knowledge that accumulates also accumulates error. World is the test of whether understanding can grow over time without quietly poisoning itself.

---

## 🟡 Crate

**Local-first digital stewardship**

A local-first macOS companion for understanding, deduplicating, and safely consolidating large personal music libraries, built around evidence-based decisions and long-term preservation.

| | |
| --- | --- |
| **Domain** | Digital preservation, personal file stewardship |
| **Platform** | macOS |
| **Stack** | SwiftUI, Python, SQLite, Chromaprint audio fingerprinting |
| **Engineering focus** | Evidence-based deduplication, safe consolidation, irreversible-action safety, human-in-the-loop review |
| **Status** | Public portfolio showcase |
| **Repository** | [happySNAG/Crate-Music-Stewardship](https://github.com/happySNAG/Crate-Music-Stewardship) |

**Why it is in the portfolio.** Files are where mistakes are permanent. Crate is the test of whether a system can be trusted with operations that cannot be undone.

---

## ⚪ Nemoclaw Platform

**Operator-controlled AI operations**

A working prototype and case study of a local-first operating layer for AI workflows: workers run on the operator's own hardware, high-impact decisions pass through approval gates, and actions land in an auditable trail before touching a real system.

| | |
| --- | --- |
| **Domain** | AI operations, operator tooling |
| **Stack** | Node.js backend, browser UI, local model execution via Ollama with optional cloud providers behind explicit opt-in |
| **Engineering focus** | Approval gates, worker routing, memory governance, health and readiness, auditability |
| **Status** | Public case study, working prototype — not a product release, not hardened for shared or regulated production use |
| **Case study** | [happysnag.github.io/nemoclaw-portfolio](https://happysnag.github.io/nemoclaw-portfolio/) · [writeup](PLATFORM_CASE_STUDY.md) |

**Why it is in the portfolio.** This is the earliest of the published projects and the one where human authority is most literal: a queue where software waits for a person to say yes.

**A note on the name.** "Nemoclaw" here refers to this specific operations platform. "NemoClaw" as used elsewhere in this repository refers to the umbrella portfolio identity. They share a name and a philosophy, not a codebase.

---

## ⚫ Anvil

**Planned future showcase**

Anvil is intended as a future public showcase in this portfolio.

| | |
| --- | --- |
| **Status** | Planned future showcase — no public repository exists yet |
| **Repository** | None published |

No scope, capability, timeline, or completion claim is made here. When a public repository exists, it will be linked from this catalog and from the [README](README.md). Until then, Anvil should be read as intent, not as an available project.

---

## Active private development

Implementation work continues in private repositories. Because that code, data, and infrastructure are private, it is described here only in general terms:

- ongoing product implementation behind the showcased projects
- shared internal infrastructure and tooling
- model evaluation and comparison work
- governed integrations, where an external system may act only under explicit policy

No private repository names, internal architecture details, commit history, pass counts, or completion dates are published in this portfolio.

---

## What none of these projects claim

To be explicit, because portfolios often blur this line:

- no commercial deployments
- no customers, revenue, or external adoption
- no partnerships or endorsements
- no certifications
- no production scale or benchmark claims
- no open-source availability of private production code
- no claim that any project is finished
