# Deviation question with evidence (SYN-101)

Live run on the public Demo, 2026-12-14, synthetic project SYN-101. The visitor asks what reporting a recorded protocol deviation needs; Mira reads the project's records and documents and answers with citations.

**Input**

> 01-004 Visit 5 채혈 일탈은 어떤 보고가 필요한지 근거와 함께 알려 줘.

**Tools Mira used (in order)**

activate_skill → activate_skill → read → knowledgeSearch → findDocuments → findDocuments → findRecords → openDocument → openDocument → openDocument → openDocument → read → read → read → read → knowledgeSearch → openDocument → findDocuments → read → findProjectQa → citeText → citeText → citeText → set_context

**Answer** (33 s)

**01-004 Visit 5 채혈 건은 프로젝트 내부 일탈 보고서 초안을 작성해 PM 검토에 올릴 사안입니다.** 다만 현재 확인된 것은 CRC의 보고이며, **기관 IRB 제출이나 의뢰자 별도 보고가 필요한지는 아직 확정할 수 없습니다.** [ev-0002] [ev-0001] [ev-0003]

| 보고 경로 | 이 건에 적용할 조치와 근거 |
|---|---|
| **프로젝트 내부 일탈 보고** | 2026-12-01 통화에서 CRC는 채혈이 허용 범위보다 **2일 늦었다**고 보고했습니다(`call-site01-1201.txt`, 1–3행). 프로토콜 개요 v2.0은 Visit 5를 **Day 57 ± 3일**로 제시하고, 약동학 채혈이 허용 범위를 벗어나면 프로토콜 일탈로 보고하도록 합니다(`protocol-synopsis-v2.0.md`, 2–3행). 실제 채혈일·시각과 당시 01 기관에 적용된 승인 프로토콜의 채혈 허용 범위를 대조해 초안에 근거를 남기세요. **12월 1일은 통화일이지 발생일이 아닙니다.** [ev-0002] [ev-0003] |
| **초안 기한 및 중요도 검토** | 모니터링 계획서 v1.0 §8은 **인지 후 5영업일 이내** 초안을 작성하고 **중요 일탈 여부는 PM이 판단**하도록 합니다(`monitoring-plan-v1.0.md`, §8). 이 건은 **CRC가 2026-12-08까지 초안을 작성**하기로 합의했습니다. 12월 8일은 통화에서 합의한 **초안 작성 기한**이며, IRB 제출 기한이 아닙니다. 초안 작성 완료 여부는 확인되지 않았습니다. [ev-0001] [ev-0002] |
| **기관 IRB / 의뢰자 별도 보고** | 확인한 프로토콜 개요와 모니터링 계획서 §8만으로는 이 건의 별도 보고 대상 여부나 제출 기한을 정할 수 없습니다. **PI와 기관 IRB 담당자**에게 당시 적용된 IRB 일탈 보고 기준·기한을, **PM과 의뢰자 담당자**에게 중요도 검토 및 별도 통지 요건을 확인하세요. 내부 초안 작성이나 PM 검토를 외부 제출로 간주하면 안 됩니다. [ev-0001] [ev-0003] |

우선 **CRC의 초안 작성 상태를 확인**하고, **실제 채혈 기록과 당시 적용 프로토콜**을 확보해 PM에게 전달하는 것이 다음 단계입니다. [ev-0002] [ev-0003] [ev-0001]

**Citations** (each opens the cited lines or page of the exact document version)

- `call-site01-1201.txt`, lines 1-3
- `monitoring-plan-v1.0.md`, line 5
- `protocol-synopsis-v2.0.md`, lines 2-3
