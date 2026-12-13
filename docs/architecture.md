# Architecture (public overview)

```
 Browser (React app)
      │  single sign-on
      ▼
 Edge API (serverless)  ──  organization store: projects, sites, members, records, document registry (per-organization database)
      │
      ├── Think: orchestrating assistant (one per conversation)
      │     tools: find/open/read documents, find records, propose records, propose a document, institution lookup
      │
      ├── Reader: extracts text and pages from original PDF, Word, Excel and PowerPoint files (isolated container)
      ├── Writer: produces Word documents from an approved brief, using clinical writing guides (isolated container)
      ├── Judge: independent review of a draft against the evidence (isolated container)
      │
      ├── Object storage: document originals and drafts, addressed by content hash
      ├── Knowledge search: hybrid search over the company's approved knowledge
      └── Institution connector ──► institution-IRB information service (read-only API, service token, allowlisted institutions)
```

## Design choices
- **Agents with narrow roles.** Think plans and converses; it cannot write files. The Writer runs only on an approved brief with exactly the files listed in it. The Judge never sees the Writer's reasoning, only the draft and the evidence.
- **Approval binds to content.** An approval is tied to the hash of the exact brief; any change needs a new approval.
- **Evidence by reference.** Each passage read gets a stable reference bound to a document version and location, used for claim-by-claim citations across turns.
- **Authorization everywhere.** Project and site access apply to searches, reads, records and exports, including those made by the agents.
- **Spending.** Every model run is metered against per-request and per-case limits.
- **Environments.** Production, a test environment and the public demo are fully separate deployments with their own data, storage and credentials.
