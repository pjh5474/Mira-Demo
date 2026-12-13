# Screenshots (public Demo, 2026-12-14)

All screens come from a Demo sandbox with synthetic data only. The signed-in email is shown as `visitor@demo.example`.

| File | Post section | Shows |
|---|---|---|
| 01-project-overview.png | 7 · Project Workspace | SYN-101 overview: documents, team and sites, monitoring deadlines, open issues and actions, drafts needing confirmation |
| 02-case1-unresolved-deviation.png | 5 · Case 1 | "현재 프로젝트에서 해결되지 않은 시험계획서 위반 이슈를 알려줘." Mira reads the approved issue and action records and cites the call memo (21 s, $0.026) |
| 03-think-evidence-citations.png | 7 · Project-aware AI Agent | A deviation reporting question answered with citations to the exact document versions and lines |
| 04-out-of-scope.png | 5 · Failure/limit 2 | "제주도 3일 여행 일정을 만들어 줘." Declined in 3 s with no tool calls; offers monitoring-visit planning instead ($0.002) |
| 05-issues-actions.png, 05b-actions.png | 7 · Monitoring & Operational Records | The approved deviation issue with its quoted evidence and the deviation report, CAPA and NTF buttons; open actions with owners and due dates |
| 06-monitoring.png | 7 · Monitoring & Operational Records | Visits with report deadlines computed from the monitoring plan's rules |
| 07-transcript.png | 5 · Case 3 / 7 · Communication Intelligence | Synthetic call recording transcribed: 11 segments with speakers and timestamps (12 s, $0.002) |
| 08-contact-log-proposal.png | 5 · Case 3 | Mira's proposed contact log and follow-ups, each cited to transcript times and lines |
| 09-communications.png | 5 · Case 3 / 7 · Communication Intelligence | The approved contact log: what was said, what is unresolved, and follow-ups, each linked to the recording |
| 10-knowledge.png | (optional) | The fictional CRO's SOP and template library |
| 11-deviation-report-proposal.png | 5 · Case 2 | Started from the approved issue: Think read the protocol, monitoring plan, SOP PDF and the approved-record snapshot (9 citations) and proposed the report; the Writer produced the draft |
| 12-writer-draft.png | 5 · Case 2 / 7 · Clinical Document Workspace | The 3-page protocol deviation report draft (DOCX preview), with the required-content check listing 5 items to confirm |
| 13-judge-review.png | 5 · Case 2 / 7 · Independent Document Review | The independent Judge review: 4 findings, each with a recommendation |

Case 2 run (2026-12-14, after the record-context and date corrections): Think took 73 s and $0.125; the Writer took about 4 min and $0.265; the Judge returned 4 findings. The Judge used the Asia/Seoul date and the approved record, and reported neither the missing record nor the date mismatch seen in the first run.
