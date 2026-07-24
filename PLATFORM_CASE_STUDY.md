# Nemoclaw, Local AI Operations Platform

A working prototype and case study of a local-first operating layer for AI workflows. Workers run on the operator's own hardware, decisions pass through approval gates, and every action lands in an auditable proof trail before it touches a real system.

## What this folder is

This is the **public portfolio export** for Nemoclaw. It contains the case study page, supporting screenshots, and a short demo video. It is not a build of the platform and not the source repository. The full Core Nemoclaw codebase is private.

To view locally, open `index.html` in any modern browser, or serve the folder with any static file server. No backend is required.

## What the portfolio page demonstrates

The page walks through the problem Nemoclaw was built to solve, the operator-console approach it takes, the surfaces that make up the platform, and the controls that make it defensible to operate. It includes:

- A short demo video showing the live operator interface, command center, routing views, worker health, approvals, and memory governance.
- Annotated screenshots of seven operator surfaces.
- A summary of the worker-routing, approval-gate, memory, and health-monitoring building blocks.
- A list of the proof points and operator controls that the platform exposes.

## Key features shown

- **Operator UI.** A cohesive dark interface for chat, voice, command center, and operator pages.
- **Worker routing.** Workers are scored on health, route quality, and recent outcomes so the right worker gets each request.
- **Approval gates.** High-impact actions are held in an approval queue and wait for an operator decision before they execute.
- **Provider routing.** Local Ollama by default, with optional cloud providers behind circuit-breaker visibility and posture tracking.
- **Memory workbench.** Facts, review queues, and memory health surfaces for operator-curated memory.
- **Health and readiness.** Live readiness, provider health, worker fleet status, and integrity reporting on a single dashboard wall.
- **Proof and recovery.** Proof reports, readiness gates, and a recovery layer so the operator can decide whether the system is safe to act right now.

## Tech and concepts represented

- Node.js backend with a plain-platform browser UI, no heavy framework lock-in.
- Local-first architecture, with Ollama running Gemma as the default provider so the system keeps working without an outbound network.
- Optional cloud providers behind explicit operator opt-in.
- Approval-centered operating model with role-based authorization (viewer, approver, operator, admin).
- Health, readiness, and proof endpoints that answer one question: is this safe to act on right now.
- Audited mutation routes following an `auth → permission → rate-limit → handler → audit` pattern.

## Honest scope

This is a serious working AI-operations prototype and a portfolio case study. It is not a product release, it has not been hardened for shared multi-tenant or regulated production use, and the source is not included in this export.

## Contents

- `index.html` — the case-study page.
- `portfolio.css` — page styles.
- `screenshots/` — seven annotated operator-surface screenshots.
- `media/nemoclaw-demo.mov` — short walkthrough video.

## Author

Built by Seth Leopold.
