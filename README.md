# Mira: an AI working partner for clinical research associates

> **Status:** AX Challenge showcase. Everything here is synthetic: no real study, participant, sponsor or company data.
> The Mira product source is private; this repository describes it and shows what it produces.

Clinical research associates (CRAs) spend much of their week on document work: preparing monitoring visits, recording what sites said, writing deviation reports, CAPA plans and follow-up letters, and checking each one against the protocol, SOPs and institution requirements. Mira is a project-aware assistant that does this work with them, in a way that can be checked: every claim points to the exact document version and passage it came from, and nothing is approved, signed or sent by the AI.

## What Mira does today

All of the following is implemented and in use. Items marked † are not enabled in the public demo; see [docs/demo-access.md](docs/demo-access.md).

| Area | What the CRA gets |
|---|---|
| **Project-aware assistant** | Ask about a project in plain Korean or English. Mira finds the relevant protocol, SOPs, templates and records itself, reads the originals and answers with claim-by-claim citations to exact document versions. |
| **Operational records** | Contact logs, issues, actions, decisions and Q&A, proposed by Mira from notes or conversations and approved by the CRA. A project timeline, visit tracker and report deadlines computed from monitoring rules and a holiday calendar. |
| **Clinical documents** | Protocol Deviation Report, CAPA plan, Note to File, monitoring visit report and follow-up letter, started from the record they concern. Mira proposes a brief; after the CRA approves it, a Writer agent produces a Word document and an independent Judge agent reviews it against the evidence. |
| **Institution knowledge** † | A connector to an institution-IRB information service brings the current rules, notices and forms posted on a site's institution boards into the conversation, pinned to the exact version that was used. |
| **Exports** | A project workbook (XLSX) and per-list CSV files, including a protocol deviation log, generated deterministically from approved records (no AI in the export). |
| **Collaboration** | Project and site roles, site-restricted visibility, shared review of drafts and Q&A between CRAs and project managers. |

Planned capabilities are listed separately in [docs/features.md](docs/features.md#planned-not-yet-available). See [docs/features.md](docs/features.md) for details and [examples/](examples/) for synthetic inputs and outputs.

## Try it

The public demo runs on synthetic data only: [docs/demo-access.md](docs/demo-access.md).

## How it is built

A multi-agent architecture on a serverless edge platform: an orchestrating assistant (Think), a Reader for original documents, a Writer that produces documents in an isolated container and an independent Judge. See [docs/architecture.md](docs/architecture.md).

## Principles

- **Evidence first.** Facts come only from documents Mira actually read; file names and metadata are not evidence. Unverified facts and decisions that belong to a person stay visibly open.
- **Humans decide.** Mira proposes; a person approves every record, document brief and release. Drafts are marked as drafts and never submitted.
- **Exact versions.** Every document used is pinned by content hash, so a reviewer can see precisely what the AI saw.
- **Least access.** Project and site authorization apply to everything Mira reads, including the AI's own searches.

## Limitations

See [docs/limitations.md](docs/limitations.md).

## Media

Screenshots and the demo video are in [media/](media/).
