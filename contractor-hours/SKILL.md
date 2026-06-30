---
name: contractor-hours
description: 외주 어노테이터 근무시간 정산 자동화 스킬. 구글 캘린더에 오늘 날짜로 "정산확인" 이벤트가 있을 때 자동 실행. 2주 단위 정산 기간 계산, Google Sheets에서 직접입력시간 수집, 대시보드 API에서 interval별 근무시간 조회, Slack DM으로 정산 테이블 전송까지 전 과정을 수행. "정산 돌려줘", "어노테이터 시간 확인해줘", "외주 정산", "근무시간 정산" 같은 요청에도 이 스킬을 사용할 것.
---

# Contractor Hours 정산 스킬

외주 어노테이터의 2주 단위 근무시간을 자동 집계해 Slack으로 전송하는 워크플로우.

---

## 어노테이터 정보

| 이름   | username | Google Sheet ID |
|--------|----------|-----------------|
| 김민화 | mhkim    | 1KfZc9uYdYtAamLDGzy9dZu7SqGAzZC1TMKvuHsqOD6Q |
| 민윤선 | ysmin    | 1U69Ec-KnM4DlCiboJSD2j87bteL666hmKu2v2OqX6fE |
| 정미정 | mjjung   | 1kirQRDTSxpFD9Mf81589g5ydY_TmcxF8SK_0WU33aoY |
| 이세연 | sylee    | 12OmpzFbmJyPO7mN6NOlL5DBJP_Iu6iE4lS_q_nryvk4 |

Slack 수신자 ID: `U093MD8RJA0`
대시보드 URL: `https://echo-annotation-dashboard.evom.ai/progress`

---

## 2주 사이클 기준

기준일: 5/4 시작
사이클: 5/4–5/17 → 5/18–5/31 → 6/1–6/14 → ...

오늘 날짜 기준 가장 최근 완료된 2주 기간을 정산 기간으로 사용.

---

## Step 1 — 구글 캘린더 확인

Google Calendar MCP로 오늘 이벤트를 조회한다.

- "정산확인" 이벤트가 없으면 → 워크플로우 종료
- "정산확인" 이벤트가 있으면 → 연차 충돌 여부 확인 후 Step 2 진행

### 연차 충돌 처리

오늘 캘린더에 "정산확인"과 함께 연차/휴가 이벤트가 동시에 존재하면:
1. 정산 작업을 오늘 실행하지 않음
2. 오늘 이후 첫 번째 근무일(월~금)을 계산
3. 안내 후 종료: "📅 오늘 연차와 정산확인 일정이 겹쳐 정산을 건너뜁니다. 다음 근무일({next_workday})에 다시 확인할게요."

연차/휴가 판단 기준: 이벤트 제목에 "연차", "반차", "휴가", "연휴" 포함 시

---

## Step 2 — 직접입력시간 수집 (Google Drive MCP)

각 어노테이터 Google Sheet 시트2 또는 시트3에서 정산 기간 날짜 행 합산.
시간 변환: hh:mm → 소수점 1자리 (예: 23:12 → 23.2, 5:25 → 5.4)

---

## Step 3 — 대시보드 근무시간 수집

API: GET https://echo-annotation-dashboard.evom.ai/api/progress?start_date={}&end_date={}&username={}&max_interval={}

필수: username 파라미터 반드시 명시 (없으면 누락 발생)
dataset 파라미터 생략 (시간 추적에 영향 없음)
interval 15/20/30 각각 호출 → annotator_summaries[].total_hours 소수점 1자리 사용

---

## Step 4 — Slack DM 전송

수신자: U093MD8RJA0

메시지 형식:
📋 외주인력 근무시간 정산 ({start} – {end})
※ QnA 참여 시간 미포함 / 업무 Dataset은 수동 확인 후 수정 필요

| 구분 | 김민화 | 민윤선 |
|---|---|---|
| 업무 Dataset | - | - |
| 직접입력시간 | xx.x | xx.x |
| Interval 15 | xx.x | xx.x |
| Interval 20 | xx.x | xx.x |
| Interval 30 | xx.x | xx.x |

업무 Dataset 행은 - 로 채워둠 (수신자가 수동 수정 예정)

---

## 주의사항

- 계약 종료된 어노테이터는 컬럼 제외
- 직접입력시간 vs Interval 15 차이 3시간 이상이면 ⚠️ 표시
- 연속 2회 10시간 미만이면 경고 노트 추가
