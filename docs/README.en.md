# Civic infrastructure inspection (luki-sao)

[Русская документация](../README.md) · [License (MIT)](../LICENSE) · [Local illustrative demo](demo/index.html)

A mobile-first progressive web application for documenting damaged manhole covers and tracking their repair through evidence-based review. The current deployment model is designed around 16 administrative districts; the project is not a general-purpose turnkey municipal service yet.

## Workflow

1. An inspector records a defect, selects a territory, and attaches before-repair photos.
2. District staff attach after-repair evidence to the same record.
3. A central reviewer accepts the repair or returns it with a comment.
4. The record retains the history of repair attempts and review decisions. Reports count only accepted repairs as resolved, and repeat attempts do not create new defects.

The application supports district-scoped access, aggregate and district-level reports, date and territory-type filters, and Excel export.

## Architecture

| Layer | Technology |
| --- | --- |
| Client | React, TypeScript, Vite, Tailwind CSS, TanStack Query, PWA |
| Server | FastAPI, async SQLAlchemy, PostgreSQL, Alembic |
| Photo processing | Pillow, pillow-heif |
| Reporting | openpyxl |
| Deployment | Docker Compose |

The current production configuration integrates with a separate patrol-journal identity service. It is not appropriate to connect an independent installation or demonstration to that live service. The included illustrative demo is independent and uses only invented records. It is not a replacement for the production application or its access-control implementation.

## Explore locally

Open [demo/index.html](demo/index.html) in a browser after downloading or cloning the repository. No server, account, network access, actual photos, or credentials are required. The demo illustrates a simplified defect and review lifecycle; it does not implement server-side authorization or persistence.

For development of the actual application, see the [Russian setup instructions](../README.md#локальный-запуск). Configure an authorized test identity service and a disposable database before running it. Do not use production credentials or operational records in tests.

## Quality and contributions

The [CI workflow](../.github/workflows/ci.yml) includes backend tests, formatting and type checking, frontend tests and build, dependency audits, secret scanning and configuration checks. Contributors should read [project guidance](../AGENTS.md) and [coding standards](../CODING_STANDARDS.md).

Useful contributions include reproducible regression tests, accessibility improvements, independent test fixtures, clearer deployment guidance and portability improvements. Please describe expected behavior and reproduction steps in an issue before proposing substantial changes.

## Reuse and data boundaries

The repository contains an MIT license. Code licensing does not establish permission to redistribute every third-party dataset, photograph, operational record or external service. Independent deployments should supply their own lawfully usable territory data and authorized identity integration. Do not include production credentials, personal information, internal records or real employee photos in public issues, pull requests, fixtures or demos.

## Proposed development priorities

- Provide a documented standalone development environment with an isolated identity-service fixture.
- Expand regression coverage of district boundaries, reauthentication and repeated repair attempts.
- Improve accessibility and the documentation for contributors outside the original deployment.
- Document data-source licensing and configuration requirements for independent installations.

These are proposed maintenance priorities, not claims that the features are already implemented.
