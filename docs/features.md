# Features

Everything in the sections below is **implemented**. Capabilities still in development are listed under [Planned](#planned-not-yet-available).

## Project-aware assistant
- Conversations belong to a project. Mira searches the project's documents and the company's SOPs and templates the user may read, opens the originals and cites each material statement with a reference to the exact version and location.
- It distinguishes the user's statements, verified evidence, its own inferences and decisions made by an authorized person.
- It asks one focused question when the objective is unclear, and otherwise proceeds.
- Scope: clinical research, CRA and project-management work, clinical and regulatory documents and related professional tasks. Clearly unrelated requests are politely declined.

## Operational records
- **Contact logs, issues, actions, decisions, Q&A.** Mira proposes them from a note, a conversation or a transcript; the CRA approves, edits or rejects each one.
- **Timeline and visits.** Approved records and milestones on one project timeline, a visit tracker and report deadlines computed from the project's monitoring rules and working-day calendar.

## Clinical documents from records
Started from the issue or decision they concern, with the record's facts, site and readable sources carried over:
- **Protocol Deviation Report:** looks up the institution's form and IRB reporting requirements, cites the protocol basis and leaves unconfirmed fields (seriousness, signatures) open.
- **CAPA plan:** root causes stay hypotheses until someone analyses them; owners and dates are not invented.
- **Note to File:** records the documented facts, writes "no recorded reason" when there is none, names the reports and actions still open and never presents itself as a substitute for them.
- **Related documents:** a new document from the same record knows which documents were already started from it (status only, never used as evidence).

Each document follows the same flow: Mira proposes a brief (files, instructions, required content) → the CRA reviews and approves it → the Writer produces a Word document → an independent Judge reviews it against the evidence and lists findings → the CRA reviews the draft.

## Institution knowledge (implemented; not enabled in the public demo)
- A site's institution is mapped to its record in an institution-IRB information service.
- Mira can search the institution's public boards (rules, notices, forms), inspect a document's versions and pin the exact version it uses. Posting a document on an institution's board is not treated as the institution issuing it or as making it applicable.

## Exports
- A project workbook (XLSX) and CSV per list: contact logs, issues, a protocol deviation log, actions, decisions, visits and deadlines, milestones and Q&A.
- Deterministic: every cell comes from an approved record; no AI is involved.

## Planned (not yet available)
- **Organization-shared institution knowledge:** institution rules and forms that an organization has explicitly authorized for internal sharing, available to all its CRAs, alongside the public boards.
- **IRB meeting schedules, submission deadlines and institution contacts** from the institution-IRB information service's structured data, shown in the project timeline and actions.
- **Institution-specific Word templates** delivered from the institution's own forms.
- **Template-based reporting** into company and sponsor templates (for example a project status report).
- **Further document types:** meeting minutes, Q&A log and IRB submission documents.
