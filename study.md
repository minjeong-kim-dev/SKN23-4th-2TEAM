# 4th 프로젝트 공부 정리 (SKN23-4th-2TEAM)

## 담당 업무 요약

- **Django ORM 모델 설계** (7개 테이블)
- **대시보드 API 4종 구현** (성능 최적화)
- 관련 파일: `backend_hub/api/models.py`, `backend_hub/api/views.py`

---

## 1. 프로젝트 구조 — 왜 Django를 썼나

이 프로젝트는 백엔드가 두 개야.

```
Django  (backend_hub)        ← 관리자 대시보드 API  ← 내 담당
FastAPI (backend_worker_api) ← AI 엔진 (LLM 호출)
React   (frontend_admin)     ← 프론트엔드
```

### Django와 FastAPI를 왜 나눴나

| 프레임워크 | 역할 | 선택 이유 |
|-----------|------|---------|
| FastAPI | AI 처리, LLM 호출 | 비동기 처리가 핵심, 응답 속도 중요 |
| Django | 관리자 대시보드 API | ORM이 강력해서 복잡한 DB 설계·집계에 적합 |

같은 프레임워크로 다 만들 수 있지만, 각자 잘하는 영역이 달라서 나눈 거야.

**면접 답변:**
> "AI 처리는 비동기 처리가 중요해서 FastAPI를 사용했고,
> 관리자 대시보드는 7개 테이블의 복잡한 DB 설계와
> 집계·필터링·페이지네이션이 많아서 ORM이 강력한 Django를 선택했습니다."

---

## 2. Django ORM이란

**ORM (Object-Relational Mapping)** — SQL 대신 Python 코드로 DB를 다루는 것.

```python
# SQL 방식 (DB마다 문법 다름)
SELECT * FROM robot_error_log WHERE error_code = 'C153';

# ORM 방식 (Python 코드로 통일)
RobotErrorLog.objects.filter(error_code='C153')
```

### ORM을 쓰는 이유

| 비교 | SQL 직접 | ORM |
|------|---------|-----|
| 문법 | MySQL, PostgreSQL 등 DB마다 달라짐 | Python 문법으로 통일 |
| 보안 | SQL Injection 직접 방어해야 함 | 자동으로 방어 |
| 생산성 | 쿼리를 문자열로 직접 작성 | 코드로 간결하게 작성 |

---

## 3. 7개 테이블 설계

### 현실 흐름 → 테이블로 변환

```
공장에서 로봇 에러 발생
    ↓ 기록
작업자가 챗봇에 상담 시작
    ↓ 세션 생성
대화 주고받음 + 체크리스트 점검
    ↓ 해결 안 되면
엔지니어 호출
    ↓
관리자가 대시보드에서 전체 현황 확인
```

이 흐름을 그대로 테이블로 모델링했어.

### 전체 관계

```
RobotModel (로봇 종류 마스터)
    ↓ FK
RobotDevice (개별 로봇 장비)
    ↓ FK
RobotErrorLog (에러 발생 기록)
    ↓ FK
RobotErrorSession (상담 세션)
    ├── RobotErrorChatHistory (대화 내역)
    ├── RobotErrorChecklistItem (점검 항목 5개)
    └── EngineerCall (엔지니어 호출)
```

### 각 테이블 역할

| 테이블 | 역할 | 예시 데이터 |
|--------|------|-----------|
| RobotModel | 로봇 종류 목록 | 현대로보틱스 HS200 |
| RobotDevice | 실제 설치된 로봇 1대 | A라인 1번 ROBOT_07 |
| RobotErrorLog | 에러 발생 기록 | ROBOT_07, C153, 14:23 |
| RobotErrorSession | 상담 세션 1건 | 세션#1, 진행중→해결 |
| RobotErrorChatHistory | 대화 내역 한 줄 | user: "C153이 뭔가요?" |
| RobotErrorChecklistItem | AI가 만든 점검 항목 | 1번: 서보 앰프 팬 확인 |
| EngineerCall | 엔지니어 호출 기록 | 상태: 대기중→수락 |

---

### FK 정책 — CASCADE vs SET_NULL

> FK는 항상 자식 테이블에 있어.
> 부모를 삭제할 때 자식을 어떻게 처리할지가 FK 정책이야.

#### CASCADE — 부모 삭제 시 자식도 같이 삭제

```
[삭제 전]
RobotDevice: ROBOT_07 (장비 폐기)
RobotErrorLog: ROBOT_07 관련 에러 100건

↓ ROBOT_07 삭제 (CASCADE)

[삭제 후]
RobotDevice: (ROBOT_07 사라짐)
RobotErrorLog: (100건 전부 사라짐)
```

장비가 폐기되면 그 장비의 에러 기록도 의미 없으니까 같이 삭제.

#### SET_NULL — 부모 삭제 시 자식 행은 유지, FK 컬럼만 NULL로

```
[삭제 전]
RobotErrorSession 테이블
session_id | error_log_id | status
1          | 5            | resolved

↓ error_log_id=5 (에러로그) 삭제 (SET_NULL)

[삭제 후]
RobotErrorSession 테이블
session_id | error_log_id | status
1          | NULL         | resolved  ← 행은 살아있고 FK만 NULL
```

에러 로그는 관리 목적으로 삭제할 수 있어.
근데 상담 이력(대화 내용·해결 여부)은 **대시보드 통계에 계속 필요**해.
→ 에러 로그가 사라져도 세션은 보존.

**면접 답변:**
> "CASCADE는 장비가 폐기되는 것처럼 부모가 없어지면 자식도 의미 없어지는 경우에 사용했습니다.
> SET_NULL은 에러 로그가 삭제되더라도 상담 이력은 대시보드 통계에 계속 필요하기 때문에,
> 에러 로그와의 연결만 끊고 세션은 보존하도록 적용했습니다."

---

### unique_together — DB 레벨 중복 방지

```python
unique_together = [('line_name', 'line_num')]
```

A라인 1번 자리엔 로봇이 하나만 있어야 해.
이 제약조건이 없으면 "A-1"에 로봇이 두 개 등록되는 상황이 생길 수 있어.
DB 레벨에서 원천 차단.

---

## 4. N+1 문제

### 개념 — 편의점 재고 비유

편의점 사장이 "오늘 팔린 상품 5개의 재고 알려줘" 라는 요청을 했어.

**나쁜 방법 (N+1):**
```
창고 가서 "팔린 상품 목록" 가져옴    ← 1번 이동
다시 창고 가서 "라면 재고 확인"      ← 2번 이동
다시 창고 가서 "과자 재고 확인"      ← 3번 이동
다시 창고 가서 "음료 재고 확인"      ← 4번 이동
다시 창고 가서 "아이스크림 재고 확인" ← 5번 이동
다시 창고 가서 "껌 재고 확인"        ← 6번 이동

총 6번 왔다 갔다
```

**좋은 방법:**
```
창고 한 번만 가서 "팔린 상품 목록 + 각 재고" 한 번에  ← 1번 이동
```

코드로 보면:
```
창고 = DB
이동 = 쿼리 (DB에 데이터 요청)

에러로그 100건 조회     ← 쿼리 1번
각 로그의 세션 조회 ×100 ← 쿼리 100번
= 총 101번 (1 + N)
```

데이터가 많아질수록 더 느려지고 서버 부하가 커져.

---

### 해결 방법

#### select_related — 앞방향 (내가 FK를 들고 있을 때)

```
에러로그 → 장비 방향
에러로그가 device_id FK를 들고 있음
```

```python
RobotErrorLog.objects.select_related('device', 'device__model')
```

SQL JOIN으로 한 번에 가져와. 중복 없음.

```sql
SELECT error_log.*, device.*, model.*
FROM error_log
JOIN device ON error_log.device_id = device.id
JOIN model ON device.model_id = model.id
-- 1번 쿼리로 끝
```

#### prefetch_related — 역방향 (상대방이 FK를 들고 있을 때)

```
에러로그 ← 세션들 방향
세션들이 error_log_id FK를 들고 있음
에러로그는 FK 없음
```

```python
RobotErrorLog.objects.prefetch_related('roboterrorsession_set')
```

**왜 JOIN 안 쓰나?**
```
에러로그 1개에 세션이 3개 있으면 JOIN 결과:

error_log_id | error_code | session_id | status
1            | C153       | 101        | resolved
1            | C153       | 102        | ongoing    ← 에러로그 중복!
1            | C153       | 103        | abandoned  ← 에러로그 중복!
```
에러로그 데이터가 3번 중복돼서 지저분해짐.

**WHERE IN으로 해결:**
```sql
-- 쿼리 1: 에러로그 가져옴
SELECT * FROM error_log LIMIT 5;
-- 결과: id = 1, 2, 3, 4, 5

-- 쿼리 2: 해당 로그들의 세션을 한 번에 가져옴
SELECT * FROM session WHERE error_log_id IN (1, 2, 3, 4, 5);
-- Python에서 에러로그와 세션 연결
```
총 2번으로 끝. 중복 없음.

### 한 줄 정리

```
select_related  → 내가 FK 보유 (자식→부모 방향) → JOIN
prefetch_related → 상대가 FK 보유 (부모→자식들 방향) → WHERE IN
```

### 실제 적용 코드 (Logs API)

```python
qs = RobotErrorLog.objects
    .select_related('device__model')           # 로그→장비→모델 (앞방향, JOIN)
    .prefetch_related(
        'roboterrorsession_set',               # 로그←세션들 (역방향, WHERE IN)
        'roboterrorsession_set__roboterrorchathistory_set'
    )
```

---

## 5. 집계 쿼리 (annotate · TruncDate · Count)

### 왜 DB에서 집계하나

관리자 대시보드에서 "지난 7일간 라인별 에러 추이"를 보여줘야 해.

**나쁜 방법 (Python에서 계산):**
```
에러로그 전체 가져옴 (수천 건)
    ↓ 서버 메모리에 전부 올림
Python에서 날짜별 분류
Python에서 라인별 분류
Python에서 건수 계산
    ↓
데이터 많아질수록 서버 느려짐 + 메모리 낭비
```

**좋은 방법 (DB에서 계산):**
```
DB한테 "날짜·라인별 건수 계산해서 줘"
    ↓
결과 몇 줄만 받음
    ↓
데이터 양 관계없이 빠름
```

### annotate란?

**각 행(또는 그룹)에 계산된 값을 새 컬럼으로 추가**하는 것.

```python
.annotate(date=TruncDate('occurred_at'))
# "각 행에 'date'라는 새 컬럼을 추가해. 값은 시간을 날짜만 뽑은 것"
# 2026-06-12 14:23 → 2026-06-12

.annotate(count=Count('error_log_id'))
# "각 그룹에 'count'라는 새 컬럼을 추가해. 값은 건수"
```

SQL의 `SELECT DATE(occurred_at) AS date, COUNT(*) AS count`에서
`AS date`, `AS count` 처럼 새 이름을 붙여서 컬럼을 추가하는 것과 같아.

### 실제 코드

```python
trends = RobotErrorLog.objects
    .filter(occurred_at__gte=last_week)             # 최근 7일만
    .annotate(date=TruncDate('occurred_at'))         # 시간 → 날짜 변환 후 'date' 컬럼 추가
    .values('date', 'device__line_name')             # 날짜·라인 기준으로 그룹 묶기 (GROUP BY)
    .annotate(count=Count('error_log_id'))           # 그룹별 건수를 'count' 컬럼으로 추가
    .order_by('date')
```

SQL로 보면:
```sql
SELECT DATE(occurred_at) AS date,
       device.line_name,
       COUNT(*) AS count
FROM error_log
JOIN device ON error_log.device_id = device.id
WHERE occurred_at >= '7일 전'
GROUP BY DATE(occurred_at), device.line_name
ORDER BY date
```

| Django ORM | SQL 역할 |
|-----------|---------|
| `TruncDate('occurred_at')` | `DATE(occurred_at)` — 날짜만 추출 |
| `.values('date', 'line_name')` | `GROUP BY` — 기준으로 묶기 |
| `Count('error_log_id')` | `COUNT(*)` — 건수 계산 |
| `.annotate(count=...)` | `AS count` — 결과에 이름 붙이기 |

---

## 6. 필터링 + 페이지네이션

### 왜 필요한가

```
전체 에러로그 10,000건이 있다면?

필터링 없이 다 가져오면 → 서버 부하 + 응답 느림
페이지네이션 없으면    → 브라우저에 10,000줄 → 화면 멈춤
```

필터링 + 페이지네이션 = **필요한 것만, 필요한 만큼만** 가져오기

### 필터링 코드

```python
# 라인 필터 (A라인만 보기)
if line and line != 'all':
    qs = qs.filter(device__line_name=line)

# 장비 필터 (ROBOT_07 검색)
if device:
    qs = qs.filter(device__device_id__icontains=device)  # icontains = 대소문자 무시 포함 검색

# 에러코드 필터 (C153 검색)
if code:
    qs = qs.filter(error_code__icontains=code)

# 날짜 범위 필터
if start:
    qs = qs.filter(occurred_at__date__gte=start)  # gte = 크거나 같음 (>=)
if end:
    qs = qs.filter(occurred_at__date__lte=end)    # lte = 작거나 같음 (<=)
```

### 페이지네이션 코드

```python
page = int(request.GET.get('page', 1))   # 몇 번째 페이지? (기본값 1)
size = int(request.GET.get('size', 20))  # 한 페이지에 몇 개? (기본값 20)

start_idx = (page - 1) * size
end_idx   = start_idx + size

data = qs[start_idx:end_idx]   # 해당 범위만 잘라서 가져옴
```

**동작 예시:**
```
전체 100건, 한 페이지 20개

1페이지 (page=1): start=0,  end=20  → qs[0:20]   (1~20번)
2페이지 (page=2): start=20, end=40  → qs[20:40]  (21~40번)
3페이지 (page=3): start=40, end=60  → qs[40:60]  (41~60번)
```

SQL로 보면:
```sql
SELECT * FROM error_log LIMIT 20 OFFSET 0;   -- 1페이지
SELECT * FROM error_log LIMIT 20 OFFSET 20;  -- 2페이지
```

---

## 7. 대시보드 API 4종

| API | 경로 | 기능 | 핵심 기술 |
|-----|------|------|---------|
| Summary | `/api/admin/dashboard/summary/` | 오늘 에러 수 · 해결률 | filter + count |
| LineTrends | `/api/admin/dashboard/line-trends/` | 7일간 라인별 추이 그래프 | TruncDate + annotate + Count |
| RecentLogs | `/api/admin/dashboard/recent-logs/` | 최근 에러 TOP5 | select_related + order_by |
| TopErrors | `/api/admin/dashboard/top-errors/` | 가장 많이 뜬 에러코드 TOP3 | Count + order_by |

---

## 8. 면접 답변 템플릿

### "담당한 부분이 뭔가요?"

> "Django로 관리자 대시보드 API를 담당했습니다.
>
> 먼저 로봇·에러·세션·대화 이력 등 7개 테이블을 직접 설계했습니다.
> FK 정책을 상황에 맞게 나눠서, 장비 폐기 시에는 CASCADE로 관련 기록을 삭제하고,
> 에러 로그 삭제 시에는 SET_NULL로 상담 이력을 보존하도록 했습니다.
>
> 대시보드 API 4종 구현 시 두 가지 성능 최적화를 적용했습니다.
> DB에서 직접 집계(annotate·TruncDate·Count)해서 Python 연산 비용을 줄였고,
> select_related와 prefetch_related로 N+1 문제를 해결했습니다.
> 필터링과 페이지네이션으로 필요한 데이터만 조회하도록 했습니다."

```
START
  ↓
Rewriter

        ┌─ Social ──→ END
        │
        └─ Supervisor
              │
      ┌───────┴───────┐
      │               │
 Specialist        General
      │               │
      │             END
      ▼
domain_mismatch?
      │
 ┌────┴────┐
 No       Yes
 │          │
 ▼          ▼
Verifier   retry<1?
 │          ┌────┴─────┐
 │          Yes       No
 │          ▼         │
 │      Supervisor    │
 │      Reroute       ▼
 │          │       Fallback
 │          ▼         │
 │      Specialist    ▼
 │                   END
 ▼
is_hallucinated?
 │
 ┌────┴────┐
 No       Yes
 │          │
 END    retry<2?
        ┌────┴────┐
      Yes         No
       ▼          ▼
 Feedback      Fallback
 Rewriter         │
       │          │
       ▼          │
  Specialist      │
                  │
                  ▼
                 END
```