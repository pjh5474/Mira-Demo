# Call recording to contact log (KST-204)

Live run on the public Demo, 2026-12-14. The recording is synthetic: a written script read by text-to-speech voices (two Korean speakers and one English speaker), not a real call.

1. **Transcription:** 78 s of audio, 11 segments with speaker labels, 12 s, $0.002.
2. **Request:** "이 통화 전사본으로 연락 기록을 제안하고, 후속 조치가 필요한 내용은 조치로 제안해 줘."
3. **Result:** Mira proposed one contact log and three follow-up actions, each item tied to cited transcript lines. Nothing is recorded until the CRA approves; here the contact log was approved.

## Transcript (as produced, before any correction)

```
[00:00:00.2-00:00:09.9] 화자 1: 안녕하세요. KST-204 담당 CRA 박지원입니다. 다음 MB 한 방문 일정 확인차 연락드렸습니다.
[00:00:11.5-00:00:15.8] 화자 2: 네, 한빛대학교 병원 김수진 씨아어씨입니다.
[00:00:17.0-00:00:22.2] 화자 2: MB1은 2027년 1월 19일 화요일로 확정됐습니다.
[00:00:24.0-00:00:27.2] 화자 1: 좋습니다. 지난번 말씀하신 원심
[00:00:27.3-00:00:30.5] 화자 2: 분위기 calibration certificate는 받으셨나요?
[00:00:32.2-00:00:33.7] 화자 2: 아직 못 받았습니다.
[00:00:34.8-00:00:38.5] 화자 2: 업체에서 1월 15일까지 보내준다고 했어요.
[00:00:40.3-00:00:52.2] 화자 1: This is the sponsor medical monitor. For subject 0104, the SAE follow-up report is still pending. Please make sure the site submits it by January 22nd.
[00:00:53.8-00:01:04.1] 화자 1: 네, SAE follow-up 보고서는 1월 22일까지 제출되도록 하겠습니다. ECRF 퀴리 세 건도 이번 주 안에 해결 부탁드립니다.
[00:01:05.8-00:01:11.8] 화자 2: ECRF 퀴리는 두 건 해결했고, 한 건은 파일 확인이 필요합니다.
[00:01:13.0-00:01:16.3] 화자 2: 이번 달에 새로운 이상 반응은 없었습니다.
```

## Mira's reply

한빛대학교병원(기관 01) **연락 기록 1건과 후속 조치 3건**을 CRA 검토용으로 제안했습니다. 모두 승인 전 상태입니다.

연락 기록에는 기관 측이 방문일을 **2027년 1월 19일**로 확정했다고 안내한 내용과, 이번 달 새로운 이상반응은 없었다고 보고한 내용을 담았습니다. 두 내용 모두 통화에서 전달된 진술이며, 별도 기록으로 검증하지 않았습니다. [ev-0001] [ev-0003]

| 후속 조치 | 확인할 내용 |
|---|---|
| **SAE 후속 보고서 — 우선 확인** | 대상자 0104의 보고서는 제출 대기 중이라고 언급됐습니다. 통화에서 **1월 22일까지** 기관 제출을 요청했으나, 공식 보고기한과 실제 제출·접수 여부는 안전성 담당 경로에서 확인해야 합니다. [ev-0002] |
| **교정성적서 수령 확인** | 기관 측은 아직 받지 못했고 업체가 **1월 15일까지 발송**하겠다고 전했습니다. 발송 예정일을 수령 기한으로 보지 않고, 정확한 장비명과 실제 수령 여부를 확인하도록 제안했습니다. [ev-0004] |
| **잔여 eCRF 쿼리 확인** | 통화에서 세 건을 **이번 주 안에** 해결해 달라고 요청했고, 기관 측은 두 건을 해결했으며 한 건은 파일 확인이 필요하다고 답했습니다. 관련 파일과 EDC 처리 상태를 확인하도록 제안했습니다. [ev-0002] [ev-0003] |

**승인 전 확인:** `site01-call-20261211-synthetic.transcript.txt` v1 전체(1–11행)를 검토했습니다. 통화일은 본문에 없어 비워 두었습니다. 자동 전사에서 같은 화자 라벨에 CRA와 sponsor medical monitor의 자기소개가 모두 있어, SAE 발언과 응답을 특정 개인에게 귀속하지 않았습니다. 후속 확인 조치 3건에는 담당자나 확정 기한을 새로 지정하지 않았습니다. [ev-0001] [ev-0004] [ev-0002] [ev-0003]

## Proposed records

### contact_log: 한빛 방문 일정 및 교정성적서·안전성 보고·eCRF 확인

- [reported] 방문(전사 표기 MB1)이 2027-01-19로 확정됐다고 안내함.
- [unresolved] 교정성적서 미수령으로 보고됨. 장비명 전사 불명확.
- [action] 교정성적서 발송 예정(기관 측이 전달한 업체 약속). (owner: 업체, due 1월 15일까지)
- [unresolved] 0104 SAE 후속 보고서 제출 대기라고 언급됨. 제출 여부 미검증.
- [action] 기관의 SAE 후속 보고서 제출 요청 및 제출되도록 하겠다는 응답. 응답자 신원 미확인. (owner: 기관, due 1월 22일까지)
- [unresolved] eCRF 쿼리 세 건 중 두 건 해결, 한 건 파일 확인 필요하다고 기관 측이 보고함.
- [action] 기관 측에 eCRF 쿼리 세 건 해결 요청. 개별 담당자 미확인. (owner: None, due 이번 주 안에)
- [reported] 이번 달 새로운 이상반응 없음이라고 보고함. 안전성 원자료 미검증.

### action: SAE 후속 보고서 제출 확인

- 안전성 담당 경로에서 적용 보고기한과 제출 여부 및 접수 증빙을 확인. 통화상 기관 제출 요청은 1월 22일까지이나 공식 기한으로 검증되지 않음.  
  owner: —, due: —

### action: 교정성적서 수령 확인

- 장비명을 확인하고 해당 교정성적서의 실제 수령 여부를 확인한다. 업체 발송 예정일을 수령 기한으로 간주하지 않는다.  
  owner: —, due: —

### action: 잔여 eCRF 쿼리 확인

- 잔여 한 건의 관련 파일을 확인하고 EDC에서 실제 처리 상태를 확인한다.  
  owner: —, due: —
