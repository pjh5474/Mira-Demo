# Company SOP question (KST-204)

Live run on the public Demo, 2026-12-14. Mira searches the fictional CRO's SOPs, reads the PDF originals and cites pages.

**Input**

> 정기 모니터링 방문 후 보고서 제출 기한이 SOP에 어떻게 정해져 있는지 근거와 함께 알려 줘.

**Tools Mira used (in order)**

activate_skill → knowledgeSearch → findDocuments → activate_skill → read → knowledgeSearch → findDocuments → activate_skill → openDocument → openDocument → extractDocument → readDocument → readDocument → readDocument → readDocument → readDocument → set_context

**Answer** (34 s)

정기 모니터링 방문 보고서(MVR)는 **CRA가 방문일로부터 10업무일 이내에 작성**하고, **PM이 방문일로부터 15업무일 이내에 검토·승인**합니다. **15업무일은 Sponsor 제출 기한이 아닙니다.** 승인된 보고서는 PM이 **“승인 후 PMP에 따름”** 기준으로 Sponsor에 송부합니다. [ev-0003]

근거는 의약품 임상시험에 적용되는 **정기 모니터링 방문 SOP HCR-SOP-003-SMG-03 V2.1**(시행일 2036-01-15, 등록 파일 `HCR_SOP_002_SMG_03_V2.1_20360115.pdf`)의 **5쪽 §4.4 ‘방문 후 활동’**입니다. 업무일을 셀 때는 방문 당일을 포함하지 않고, 주말과 PMP에 기재된 회사 휴무일을 제외합니다. [ev-0001] [ev-0003]

SOP **3쪽 §2**에 따르면 Sponsor와 합의해 승인된 PMP 또는 Monitoring Plan이 SOP와 다르게 정한 경우, 해당 과제 문서를 우선 적용하고 그 근거를 MVR에 기록합니다. [ev-0002] **KST-204 PMP V2.0**(`KST-204_Project_Management_Plan_v2.0.pdf`, 1–2쪽)에는 Sponsor 송부의 구체적인 기한이 명시되어 있지 않습니다. 따라서 이 과제의 실제 송부 마감일이 필요하면 **별도로 승인된 송부 일정이 있는지 PM에게 확인**해야 합니다. [ev-0005] [ev-0004]

**Citations** (each opens the cited lines or page of the exact document version)

- `HCR_SOP_002_SMG_03_V2.1_20360115.pdf`, Page 5
- `HCR_SOP_002_SMG_03_V2.1_20360115.pdf`, Page 1
- `HCR_SOP_002_SMG_03_V2.1_20360115.pdf`, Page 3
- `KST-204_Project_Management_Plan_v2.0.pdf`, Page 1
- `KST-204_Project_Management_Plan_v2.0.pdf`, Page 2
