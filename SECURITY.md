# Security and Privacy

This repository is a public portfolio landing page. It contains documentation, diagrams, visual assets, and a case-study page. It is not a running service, and it does not process user data.

The relevant security question here is therefore not "can it be exploited" but **"does it disclose anything it should not."**

## What this repository must never contain

- credentials, API keys, access tokens, or private keys
- `.env` files or environment configuration
- personal email addresses, phone numbers, or contact details
- local filesystem paths, machine names, or user directories
- databases, database paths, or exported data
- personal media, music libraries, documents, or messages
- personal health information
- logs, caches, build artifacts, or crash dumps
- private repository contents, internal architecture details, or internal prompts
- customer, client, or third-party data of any kind
- unredacted screenshots containing any of the above

Every asset and document here is reviewed against this list before publication, including a scan of image content for inadvertently captured private information.

## What is intentionally public

- ecosystem and project documentation
- engineering principles and design rationale
- diagrams and visual identity assets
- the Nemoclaw platform case study, with sanitized screenshots and a demo video
- links to the public showcase repositories

## What is intentionally private

Production source code, personal data, private infrastructure, and internal tooling for every project in this portfolio remain private. The public repositories describe those systems; they do not distribute them.

## Reporting a concern

If you find anything in this repository that appears to be sensitive, personally identifying, or accidentally disclosed — in a document, a diagram, an image, or the git history — please report it rather than opening a public issue that repeats the detail.

Use GitHub's **[private security advisory](https://github.com/happySNAG/nemoclaw-portfolio/security/advisories/new)** form, or open an issue that describes *where* the problem is without restating the sensitive content.

Reports about accidental disclosure are taken seriously and acted on quickly. There is no bounty program.

## Scope

This policy covers this repository only. Each project in the ecosystem has its own `SECURITY.md` where applicable:

- [Skippy](https://github.com/happySNAG/Skippy-AI-Companion)
- [Polis](https://github.com/happySNAG/Polis-Civic-Intelligence)
- [World](https://github.com/happySNAG/World-Knowledge-Engine)
- [Crate](https://github.com/happySNAG/Crate-Music-Stewardship)
