# Synthetic examples

Everything here is synthetic. The institution "가온의료원(가상)" and the study "SYN-DEMO-001" do not exist.

## Note to File from a deviation issue

**Input: the approved issue record** (from a CRA's monitoring memo):

| Field | Value |
|---|---|
| Title | Visit 3 재동의 시 이전 버전 동의서 사용 (합성) |
| Category | 프로토콜 일탈 |
| Subject | SYN-0107 |
| Occurred / identified | 2026-12-02 / 2026-12-10 |
| Description | CRA 모니터링 메모에 기록된 이전 버전 동의서 재동의 건. 최신 버전 재동의 완료가 보고됐으나 중요 일탈 분류와 IRB 보고 검토가 남아 있어 열린 상태. |
| Source | Monitoring memo, 2026-12-10 (registered version 1) |

**Flow and outputs:**
1. The CRA clicks "Note to File 초안" on the issue. Mira reads the memo, looks for a company NTF form and SOP, and proposes a brief: [brief.md](note-to-file/brief.md).
2. The CRA approves the brief. The Writer produces the Word draft in about a minute: [output-draft.md](note-to-file/output-draft.md).
3. The Judge reviews the draft against the evidence: [judge-findings.md](note-to-file/judge-findings.md).

What to notice: the reason is written as "사유 기록 없음" rather than guessed; impact beyond the investigator's recorded judgment is "평가 필요"; the open reports (deviation report, IRB/sponsor notification, CAPA) are named but not claimed as done; signatures are left blank.

## Protocol deviation log (CSV export)

[pd-log.csv](pd-log.csv): generated from approved issues classified as deviations, with their linked actions. No AI is involved in exports.
