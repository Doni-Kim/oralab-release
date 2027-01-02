# OraLab — Oracle SQL 튜닝 워크벤치 (무료)

![.NET 11](https://img.shields.io/badge/.NET-11.0-512BD4)
![C# 15](https://img.shields.io/badge/C%23-15-239120)
![Blazor Hybrid](https://img.shields.io/badge/Blazor-Hybrid-5C2D91)
![Oracle 12.2+](https://img.shields.io/badge/Oracle-12.2%2B-C74634)
![Windows x64](https://img.shields.io/badge/Windows-x64-0078D6)

**[최신 릴리스 받기](https://github.com/Doni-Kim/oralab-release/releases/latest)** ·
[English](README.md) · [사용 설명서 (한국어)](OraLab_manual_kr.html) · [User guide (English)](OraLab_manual_en.html) · [Plan Lock 따라 하기](OraLab_PlanLock_kr.html) · [AWR Summary 설명서](OraLab_AwrSummary_kr.html)

OraLab은 단일 SQL 튜닝에 집중하기 위해 설계된 경량 데스크톱 워크벤치입니다. SQL을 입력하고 F8 키만 누르면 세션 통계, 대기 이벤트, V$SQL 메트릭, 실제 실행 계획을 한 번에 확보할 수 있습니다. 튜닝한 쿼리를 새 탭에서 실행해 이전 실행 결과와 나란히 비교하며 개선 효과를 즉시 검증하세요. 단일 실행 파일 하나로 동작하며, DB 서버 측 설치나 로컬 Oracle 클라이언트 구성이 전혀 필요하지 않습니다.

## 화면

| SQL 과 바인드 변수가 든 탭 | 실행 요약 |
|---|---|
| ![본 화면](screenshots/main.png) | ![Summary](screenshots/summary.png) |

| Live Stats — 도는 SQL이 어디서 시간을 쓰는지 | Explain Plan — SQL을 실행하지 않고 본 예상 계획 |
|---|---|
| ![Live Stats](screenshots/live-stats.png) | ![Explain Plan](screenshots/explain-plan.png) |

| 세션 통계 (V$MYSTAT 델타) | 실제로 실행된 계획 |
|---|---|
| ![Statistics](screenshots/statistics.png) | ![계획](screenshots/plan.png) |

| Bind Variables — SQL_ID 의 바인드 값 묶음 | 병렬 실행의 SQL Monitor 리포트 |
|---|---|
| ![Bind Variables](screenshots/bind-variables.png) | ![SQL Monitor](screenshots/sql-monitor.png) |

| Objects — View · 테이블 · Cluster · Attribute Clustering · Zone Map · 인덱스 · 인덱스 효율 · 조건 컬럼 · 시퀀스 | Plan Controls — SQL_ID에 걸린 SQL Profile · Baseline · Patch, 행을 눌러 펼친 SQL과 계획 |
|---|---|
| ![Objects](screenshots/objects.png) | ![Plan Controls](screenshots/plan-controls.png) |

| Tuning Advisor — 고칠 수 있는 스크립트와 리포트 | 비교 — 실행 1회당 수치 |
|---|---|
| ![Tuning Advisor](screenshots/tuning-advisor.png) | ![비교 Metrics](screenshots/compare-metrics.png) |

| 비교 — 테이블 · 인덱스마다 두 계획을 나란히 | SQLID Compare — 커서 캐시 · AWR 의 SQL_ID 둘 |
|---|---|
| ![비교 Plan](screenshots/compare-plan.png) | ![SQLID Compare](screenshots/sqlid-compare.png) |

| SQLID → Tab, 캡처된 바인드 값과 함께 | Tasks — 모든 탭에서 SQL 찾기 |
|---|---|
| ![SQLID → Tab](screenshots/sqlid-tab.png) | ![Tasks](screenshots/tasks.png) |

| SQLID History — AWR 에 남은 SQL_ID 의 계획들 | SQLID History — 추이, 선 색 = 계획 |
|---|---|
| ![SQLID History](screenshots/sqlid-history.png) | ![SQLID History 추이](screenshots/sqlid-history-trend.png) |

| AWR Summary — AWR 구간 하나로 보는 인스턴스 전체의 상태 | AWR Summary — DML by Table, 테이블별 DML |
|---|---|
| ![AWR Summary](screenshots/awr-summary.png) | ![DML by Table](screenshots/awr-dml.png) |

그림은 로컬 시험 DB 의 시험용 테이블입니다.

## 설치

- 압축을 풀고 폴더째 두고 `OraLab.exe` 를 실행합니다(단일 파일).
- .NET 설치도 Oracle 클라이언트도 필요 없습니다 — 실행 파일 안에 들어 있습니다.
- 설정 파일이 없습니다. 접속은 시작 창에서 넣고, 나머지 전부와 함께 실행 파일 옆의 `OraLab.db` 에 저장됩니다(비밀번호는 암호화).

## 하는 일

- **SQL을 끝까지 돌리고, 서버에서 잰다** — SQL을 Trace 스크립트에 끼워 모든 행을 인출(Fetch)하며 실행하고, 세션 통계 델타(V$MYSTAT, PX 슬레이브 포함), 대기 이벤트, V$SQL 수치, 실제 행 수·시간·버퍼가 담긴 `DBMS_XPLAN.DISPLAY_CURSOR`를 수집합니다. 결과는 구간마다 정렬 가능한 테이블로 보이며, 실행은 항상 ROLLBACK으로 끝납니다. 실행이 끝나면 소리로 알릴 수도 있습니다(1.4.5+). 병렬로 실행되면 실제 걸린 시간과 QC · 모든 RAC 노드 PX 서버의 DB time을 나눠 보여 주고, 이번 실행의 PX 효율(DB time ÷ (걸린 시간 × PX 서버 수))도 보여 줍니다(1.2.12+). Summary는 시간 · I/O · 행 수 · 대기 · ASH가 가장 많이 잡힌 계획 줄 · PX 효율과 그 공식 · 계획의 연산을 한 줄씩 요약합니다(1.2.13+).
- **바인드 변수** — 탭 맨 앞의 `<Variables>` 블록에 변수를 선언하면 SQL이 이를 실제 바인드로 사용합니다. 바인드 피킹과 커서 공유가 운영 환경과 동일하게 동작합니다.
- **세션 명령** — `<Commands>` 블록(`ALTER SESSION …`, 익명 PL/SQL 블록)을 SQL 앞에 두면 테스트 SQL 실행 전에, 뒤에 두면 측정이 끝난 직후에 같은 세션에서 실행되며 결과에도 함께 기록됩니다.
- **실행하지 않고 계획 보기** (1.2.3+) — Script 서브탭의 Plan 버튼(F5)으로 `EXPLAIN PLAN`의 예상 계획을 읽어(`<Commands>`의 `ALTER SESSION` 반영, 변수는 형을 유지한 바인드) Explain Plan 서브탭에 보여 줍니다. INSERT · UPDATE · DELETE · MERGE의 계획도 읽습니다(1.4.0+). 실행한 뒤의 실제 계획과 나란히 비교할 수 있습니다.
- **Live Stats** (1.1.0+) — 수십 초에서 수 분 걸리는 SQL이 도는 동안 Refresh(Ctrl+R)를 누를 때마다 실행 세션과 PX 서버(RAC의 다른 인스턴스 포함)의 상태, 읽기 통계의 누적 · 증분 · 초당 값, 긴 연산의 진행률을 보여 주고, Diagnostics Pack이면 세션마다 지금 있는 계획 줄과 계획의 모든 줄에서 쓴 시간도 보여 줍니다(1.2.3+: 계획 전체를 계획 순서로). 세션은 인스턴스마다 묶어 보여 주고, 맨 위에 조회마다 걸린 시간을 표시합니다. 경과 시간 옆에 실행 세션과 PX 서버들의 DB time도 보여 줍니다(1.2.1+). 계획에 `JOIN FILTER CREATE`가 있으면 병렬 bloom filter(`GV$SQL_JOIN_FILTER`)의 노드 · Filter id · Probed · Filtered도 보여 줍니다(1.3.8+).
- **단계를 탭으로** — SQL을 고칠 때마다 탭을 하나씩 늘려가고, 탭마다 메모와 노트를 남깁니다. 연관된 탭들은 하나의 Task로 묶이며, 스크립트·노트·실행 결과는 모두 자동 저장됩니다. Tasks 창에서는 모든 탭을 이름 · 메모 · SQL_ID · SQL 본문으로 찾아, 전에 본 SQL인지 바로 확인합니다. SQL을 통째로 붙여 넣으면 공백 · 힌트 · 상수가 달라도 찾습니다(1.4.3+).
- **비교** — 두 개의 탭, 또는 커서 캐시·AWR에 있는 두 SQL_ID를 맞대어 비교합니다. 실행 1회당 수치를 나란히 놓고, 두 실행 계획을 테이블 · 인덱스마다 나란히 놓아(1.2.6+, 줄 단위로 합친 보기도 있습니다) 늘어나고 줄어든 부분, 대기 이벤트, 통계를 한눈에 표시합니다. 두 탭 비교에는 바뀐 것(힌트 · 시간 · I/O · Object Alias별 계획)을 사실만 적은 Summary가 먼저 나오고, 직접 고친 글은 다음에도 그대로 남습니다(1.2.9+). SQL은 단어 단위로 비교해 줄바꿈 · 빈칸만 바꾼 줄은 바뀐 줄로 표시하지 않습니다(1.2.12+). 결과는 Excel(차트 포함)·PDF·HTML로 저장할 수 있습니다.
- **SQLID → Tab** — 커서 캐시나 AWR의 SQL을 바인드 값과 함께 탭으로 즉시 가져옵니다. 바인드 값은 가장 오래 걸린 SQL Monitor 실행 → 커서 캐시 캡처(고른 child의 값이 비면 값이 있는 다른 child) → AWR 순으로 자동 탐색합니다. 가져온 탭은 실행하기 전에도 Summary에 그 SQL_ID의 계획마다 운영에서 실행된 숫자(QC가 끝난 시간 · QC와 모든 PX 서버의 DB time · 모든 노드 합의 자원량)를 보여 줍니다(1.2.4+). 실행마다 목록과, 커서 캐시에 없는 SQL은 AWR에서 읽은 같은 숫자도 보여 줍니다(1.2.5+). 원래 커서의 옵티마이저 환경(기본값이 아닌 것)은 Optimizer Env에 나옵니다(1.4.2+).
- **Bind Variables** — 특정 SQL_ID에 기록된 바인드 값 묶음(SQL Monitor 실행·커서 캐시·AWR)을 콤보 박스로 골라 확인하고, 변수 선언 형태나 리터럴 치환 형태로 새 탭에 엽니다.
- **SQLID History** — SQL_ID 하나가 AWR에 남긴 전체 이력을 별도 창에서 추적합니다. 실행 계획별 1회당 성적(최고·최저 성능 표시)과 처리한 행당 CPU·버퍼(1.4.7+), 스냅샷별 바인드 값, 계획이 바뀐 지점이 드러나는 추이 차트, ASH, 과거 SQL Monitor 리포트, 옵티마이저 환경, AWR SQL 리포트를 한곳에서 보며 전체를 Excel·PDF·HTML로 내보낼 수 있습니다. Plan Fix 기능은 AWR의 특정 계획을 Baseline으로 적재하는 스크립트를 생성해 줍니다.
- **AWR Summary** (1.4.0+) — AWR 구간 하나로 인스턴스 전체의 상태를 봅니다. CPU · 메모리 · 대기 · 병렬 실행 · 핵심 비율을 카드 5개로 판정(OK · Warning · Critical)하고 차트와 Top SQL을 함께 보여 줍니다. Top SQL의 SQL_ID를 누르면 메인 창의 새 탭으로 열려 바로 튜닝을 이어 갈 수 있고(탭으로 연 적이 있는 SQL에는 ✓ 표시, 1.4.3+), 화면 전체를 차트가 살아 있는 HTML 파일 하나로 저장합니다. DB Time 차트(1.4.4+)나 다른 시간축 차트(1.4.5+)에서 구간을 드래그하면 그 구간의 Top SQL만 보여 줍니다. Top SQL의 시간과 읽은 양 옆에는 구간 전체에서 차지하는 비율도 나옵니다(1.4.6+). 맨 아래의 종합 결론은 DB time이 평소(앞 7일의 같은 시간대)의 몇 배인지와 그 원인을 시간대 · SQL_ID와 함께 보여 줍니다(1.4.10+). Top SQL 아래의 DML by Table은 어느 테이블에 DML이 얼마나, 언제 얼마 동안 실행됐는지 보여 줍니다(1.4.11+). 지표마다의 계산식과 판정 기준은 [AWR Summary 설명서](OraLab_AwrSummary_kr.html)에 있습니다.
- **Objects** — 실행된 계획에 등장하는 테이블과 그에 속한 모든 인덱스(계획이 실제 사용한 인덱스 표시), 그리고 조건절 컬럼의 통계(NDV, 히스토그램, Low/High, 압축, In-Memory, 파티션)를 한눈에 보여 줍니다. SQL이 읽은 View는 맨 위에 중첩 관계 · 병합 여부 · 정의와 함께 나옵니다(1.2.10+). Index Cluster · Hash Cluster에 든 테이블은 그 Cluster · Cluster Index와 함께, Attribute Clustering · Zone Map과 SQL이 쓰는 시퀀스(캐시 크기)도 나옵니다(1.2.11+). 아직 실행하지 않은 SQL은 `EXPLAIN PLAN`의 예상 계획으로 보여 줍니다(1.4.4+). 계획이 쓴 인덱스마다 키 컬럼의 쓰임과 스캔 · 테이블 접근 효율을 보여 주고, 쓰지 않은 인덱스는 분명한 이유가 있으면 함께 보여 줍니다(1.4.9+).
- **Expanded SQL** — SQL이 읽은 View를 `DBMS_UTILITY.EXPAND_SQL_TEXT`로 풀어 View 안에 숨은 조인 · 조건을 SQL 한 장으로 보여 줍니다(1.2.10+).
- **Plan Controls** (1.3.9+) — 현재 탭의 SQL_ID에 걸린 SQL Profile · SQL Plan Baseline · SQL Patch와 커서마다 실제로 쓴 것, 커서가 나뉜 이유(1.4.1+)를 보여 줍니다. 표마다 그 아래에 힌트를 보여 줍니다. 행을 누르면 그 아래에 SQL과 계획을 보여 주고, SQL_ID 칸에 다른 SQL_ID를 입력해 읽을 수도 있습니다(1.3.10+).
- **Plan Lock** (1.3.0+) — 튜닝한 탭의 계획을 애플리케이션이 실행하는 원본 SQL에 SQL Profile(기본 FORCE_MATCH) 또는 SQL Plan Baseline으로 고정합니다. 튜닝한 탭을 원본과 비교해 검사하고(사용자가 붙인 QB_NAME은 시스템 블록 이름으로 바꿉니다), 등록한 뒤 원본 커서를 노드마다 퍼지하고, 다음 실행이 튜닝한 계획을 쓰는지 보여 줍니다. 무엇을 어떻게 적용했는지는 Excel · PDF · HTML 기록으로 저장합니다. 서버를 바꾸는 작업은 모두 확인 창을 거칩니다. 작업은 단계마다 OraLab.db에 저장되어(1.3.3+) 창을 다시 열면 이어서 하고, Ticket list에서 Ticket · Task · SQL_ID로 찾아 이름 바꾸기 · 지우기 · 리포트 다시 만들기를 합니다.
- **Tuning Advisor** — 탭이 실행한 커서를 대상으로 SQL Tuning Advisor를 돌리고 리포트를 탭에 남깁니다(Tuning Pack 라이선스 필요).
- **Connection** — 프로그램을 재시작하지 않고 다른 DB 서버로 즉시 전환합니다. 기존 Task와 탭은 그대로 유지되며, 서버에 연결할 수 없으면 주소 앞의 상태 표시등이 빨간색으로 바뀝니다.
- **Exadata 지원** — Exadata 환경에서는 세션 통계에 Smart Scan, Storage Index, HCC, Flash Cache 항목과 함께 짧은 요약 판정이 자동으로 더해집니다. HCC 테이블을 읽은 실행이면 Summary에 압축으로 얻은 이득과 압축 해제에 든 비용이 나옵니다(1.4.7+).
- **시퀀스 캐시 채우기 시간** (1.0.8+) — 통계의 34번 줄에 SQL이 시퀀스 캐시를 채우는 데 소비한 시간이 표시됩니다. 1ms 이상일 때만 나타나며, 이 항목이 보인다면 시퀀스의 CACHE 크기가 너무 작거나 `NOCACHE`로 설정되어 있다는 신호입니다.
- **그 밖에** — 실행 계획 줄별 ASH 분포(줄마다 대기 이벤트), SQL Monitor 리포트, Query Block Registry, 옵티마이저 환경 변수, 실행 계획 줄 색상 강조, SQL Beautify(공백·줄바꿈만 정리 — 컬럼마다 한 줄, 또는 절 이름을 왼쪽 칸에 두고 컬럼을 한 줄 폭까지 이어 붙이는 Aligned, 1.2.7+), 단일 탭 Excel·PDF·HTML 내보내기(넣을 구간 고르기, 1.2.8+), UI 테마 12종을 지원합니다.

자세한 것은 같이 들어 있는 사용 설명서(그림 포함, 한국어 · 영어)에 있습니다.

## Diagnostics · Tuning Pack

오라클 옵션 팩 라이선스가 필요한 모든 기능은 보수적인 라이선스 관리를 위해 기본값이 비활성화되어 있습니다. 연결 프로필마다 두 개의 팩 허용 체크 상자가 제공되며, 선택하지 않은 팩과 연관된 딕셔너리 뷰는 OraLab이 일절 조회하지 않습니다. (단순 조회만으로도 `DBA_FEATURE_USAGE_STATISTICS`에 기능 사용 이력이 기록되기 때문입니다.)

- **Diagnostics Pack licensed**
  - 탭 실행: 실행 계획 줄별 ASH 분포
  - SQLID Compare: AWR 및 ASH 대기 이벤트 비교
  - SQLID → Tab: AWR 기반 바인드 값 추출
  - Live Stats: 세션이 있는 계획 줄 · 계획 줄별 시간
  - SQLID History: 전체 이력 조회
  - AWR Summary: 전체
- **Tuning Pack licensed**
  - 탭 실행: SQL Monitor 리포트
  - SQLID → Tab: SQL Monitor 기반 바인드 값 추출
  - Tuning Advisor: 서브탭 실행 및 리포트 조회
  - SQLID History: SQL Monitor 탭 조회

체크 상자를 활성화했더라도 대상 DB 서버의 `CONTROL_MANAGEMENT_PACK_ACCESS` 파라미터가 해당 팩을 제한하고 있다면 자동으로 조회를 건너뜁니다. 예외적으로 Trace 스크립트를 통째로 붙여 넣어 실행하는 탭은 사용자가 입력한 스크립트가 원본 그대로 실행되므로, 라이선스 미보유 환경에서는 스크립트 내의 관련 두 구간을 직접 주석 처리하거나 비활성화해 주십시오(자세한 방법은 사용 설명서 13장 참조).

## 시스템 요구 사항 및 제약 사항

- **지원 OS**: Windows 전용 (x64). UI 프레임워크(Blazor Hybrid) 특성상 Linux 및 macOS는 지원하지 않습니다.
- **지원 DB 버전**: Oracle Database 12.2 이상 (12.2, 19c, 26ai 검증 완료).
- **SELECT SQL 하나만**: 탭에는 튜닝할 SELECT SQL 하나를 둡니다. SELECT SQL 여러 개, DML, DDL, PL/SQL, SQL*Plus 명령은 실행하지 않습니다(DML은 Plan 버튼으로 예상 계획만 읽습니다).

## 필수 DB 권한 설정

아래 권한만으로 OraLab의 모든 기능을 사용할 수 있습니다. Oracle 12.2, 19c, 26ai에서 해당 최소 권한 계정만으로 전체 기능 검증을 완료했으며, *Export Base Script*로 내보낸 스크립트 상단 주석에도 동일한 권한 부여문이 포함되어 있습니다.

```sql
CREATE USER oralab IDENTIFIED BY "...";
GRANT CREATE SESSION TO oralab;
GRANT SELECT_CATALOG_ROLE TO oralab;
GRANT SELECT ANY DICTIONARY TO oralab;
GRANT SELECT ANY TABLE TO oralab;                          -- 튜닝 대상 SQL이 조회하는 테이블 및 뷰
GRANT ADVISOR TO oralab;                                   -- Tuning Advisor 서브탭 (Tuning Pack)
GRANT EXECUTE ON SYS.DBMS_WORKLOAD_REPOSITORY TO oralab;   -- SQLID History의 AWR Report (Diagnostics Pack)

-- Plan Lock (1.3.0+):
GRANT ADMINISTER SQL MANAGEMENT OBJECT TO oralab;          -- SQL Profile · baseline 등록 · 속성 변경 · 삭제
GRANT EXECUTE ON SYS.DBMS_SHARED_POOL TO oralab;           -- 커서 퍼지
GRANT CREATE JOB TO oralab;                                -- RAC만: 다른 노드 퍼지
GRANT CREATE TABLE TO oralab;                              -- Profiles & Baselines의 Backup
ALTER USER oralab QUOTA 100M ON users;                     -- 같은 Backup (oralab의 기본 테이블스페이스)

-- 튜닝 대상 SQL이 타 스키마의 객체를 참조하는 경우에만 선택 부여:
GRANT SELECT ANY SEQUENCE TO oralab;                       -- 시퀀스 조회
GRANT EXECUTE ANY PROCEDURE TO oralab;                     -- 함수 실행
```

**참고**: `DBMS_XPLAN`, `DBMS_SQLTUNE` 등 주요 패키지는 기본값으로 PUBLIC에 실행 권한이 부여되어 있으나 `DBMS_WORKLOAD_REPOSITORY`는 제외되어 있습니다. 또한 Trace 스크립트는 단일 PL/SQL 블록으로 실행되므로 참조하는 뷰 중 하나라도 권한이 부족하면 블록 전체가 컴파일 오류로 실패합니다.

**Plan Lock**(1.3.0+)은 서버를 바꾸므로, 등록 · 속성 변경 · 삭제에는 ADMINISTER SQL MANAGEMENT OBJECT, 퍼지에는 EXECUTE ON SYS.DBMS_SHARED_POOL, RAC의 다른 노드 퍼지에는 CREATE JOB, Profiles & Baselines의 Backup에는 CREATE TABLE과 기본 테이블스페이스의 quota가 더 필요합니다. 1 Check 단계에서 이 계정이 가진 권한을 보여 주고, 없는 권한은 없는 것만 담은 GRANT 스크립트로 보여 줍니다(1.3.7+).

## WebView2 런타임 요구 사항

OraLab은 UI 렌더링에 Microsoft Edge WebView2 런타임(111 이상)을 사용하며, 미설치 환경에서는 실행 시 안내 메시지를 표시하고 종료됩니다. 111보다 낮으면 최신판 설치 안내를 띄운 뒤 그대로 시작합니다(1.3.7+ — 화면 일부가 어긋나 보일 수 있습니다). Windows 11에는 기본 탑재되어 있고 Windows 10에도 대부분 설치되어 있으나, Windows Server 환경에서는 수동 설치가 필요한 경우가 많습니다.

[Microsoft Edge WebView2 공식 다운로드 페이지](https://developer.microsoft.com/microsoft-edge/webview2/)에서 Evergreen Standalone Installer(`MicrosoftEdgeWebView2RuntimeInstallerX64.exe`)를 내려받아 설치해 주십시오.

WebView2의 캐시는 `OraLab.exe` 옆 `WebView2` 폴더에 저장합니다(1.0.10부터 — 이전의 `%LOCALAPPDATA%\OraLab.WebView2`는 삭제해도 됩니다). exe 폴더에 쓸 수 없으면 기본 위치를 사용합니다.

## 문제 해결 및 이슈 제보

실행 중 오류가 발생하면 실행 파일과 같은 경로에 `OraLab.log` 파일이 생성됩니다(정상 동작 시에는 생성되지 않습니다).

- **버그 리포트 및 문의**: [GitHub Issues](https://github.com/Doni-Kim/oralab-release/issues)를 통해 남겨 주십시오.
- **보안 주의**: 이슈 등록 시 `OraLab.log`나 `OraLab.db` 파일을 첨부하지 마십시오. 계정 비밀번호는 기록되지 않으나, 접속 서버 주소와 튜닝한 SQL 문장이 포함될 수 있습니다.
