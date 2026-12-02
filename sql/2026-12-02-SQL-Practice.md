# TIL 2026-12-02 · SQL 실무 & PostgreSQL 실습

> 학습 아티팩트: [타이타닉 SQL 항해](https://sejinohj-max.github.io/TIL/artifacts/sql/sql-voyage.html) (어제 아티팩트에 오늘 내용을 이어서 추가)
> 오늘 추가: 정규화 계단 스테퍼, 반정규화 트레이드오프 실험실, ERD 읽는 법, 실무 카드(접속·권한·ERD 요청·백업), 10번 항구 "구명보트" · 퀴즈 198문제 · 미션 31개

## 배운 내용

- **클라이언트–서버**: 클라이언트(pgAdmin, DBeaver, 파이썬)가 SQL을 보내면 서버(DBMS)가 실행해 결과를 돌려준다. SQLite만 예외로 서버 없이 파일을 직접 연다.
- **GUI vs CLI**: GUI(Graphical User Interface: pgAdmin·DBeaver·HeidiSQL)와 CLI(psql·mariadb)는 같은 서버를 보는 다른 창구. GUI 트리는 자동 새로고침이 안 되고, View/Edit Data는 실제 데이터를 바꾼다.
- **현업 DB 접속**: 호스트·포트(MariaDB 3306, PostgreSQL 5432)·DB명·계정은 DBA에게 따로 받는다. 비밀번호는 `.env` + `.gitignore` 또는 `getpass`로 코드에서 분리. 계정은 보통 읽기 전용 → 필요하면 `CREATE TEMPORARY TABLES` 권한이나 샌드박스 스키마를 이유와 함께 요청(최소 권한 원칙).
- **SQL 명령어 가족**: DDL(구조: CREATE·ALTER·DROP·TRUNCATE) / DML(데이터: SELECT·INSERT·UPDATE·DELETE) / DCL(권한: GRANT·REVOKE) / TCL(확정·취소: COMMIT·ROLLBACK). `SELECT`·`FROM` 같은 단어는 **키워드(예약어)**, `WHERE age >= 30` 같은 덩어리는 **절(clause)**.
- **키 가족**: 슈퍼키(유일성) ⊃ 후보키(유일성+최소성) ⊃ 기본키 + 대체키, 복합키(열 여러 개). 현업에선 일련번호 **대리키**(`GENERATED ALWAYS AS IDENTITY`, `AUTO_INCREMENT`)를 PK로 많이 쓰고, 대체키엔 `UNIQUE`(NULL 허용).
- **정규화 단계**: 함수 종속(A → B: A를 알면 B가 정해짐)을 보고 이상한 화살표를 자른다. 1NF 원자값 → 2NF 부분 종속 제거 → 3NF 이행 종속(징검다리) 제거 → BCNF 결정자는 전부 후보키 ("도·부·이·결").
- **반정규화**: 불필요한 JOIN을 막고 조회를 빠르게 하려고 일부러 합치거나 중복·파생 열·요약 테이블을 둔다. 대가는 갱신 이상과 동기화 부담 → 정규화 먼저, 느린 게 확인된 곳만 반정규화. DB 정규화(표 쪼개기)와 ML 정규화(숫자 스케일 맞추기)는 다른 개념.
- **ERD**: 논리 ERD(업무 관점, 자료형 없음)와 물리 ERD(DBMS에 맞춘 테이블·자료형·PK/FK·인덱스, DDL로 바로 변환). 금색 열쇠 = PK, 은색 열쇠 = FK, 화살표는 FK를 가진 자식 → PK를 가진 부모. 현업에선 유지보수에 필수인 ERD를 꼭 요청하되, 전용 확장자는 열 수 없으니 이미지(PNG)·PDF + 테이블 정의서로 받는다.
- **인덱스**: 책의 찾아보기처럼 조회를 빠르게(풀 테이블 스캔 → 바로 찾기). 대가는 저장 공간 + INSERT·UPDATE·DELETE 느려짐. PK·UNIQUE엔 자동 생성, `EXPLAIN`으로 확인.
- **트랜잭션 심화**: ACID(원자성·일관성·고립성·지속성). pgAdmin·MariaDB는 auto-commit이 기본이라 `BEGIN;` 없이 실행하면 바로 확정, 파이썬(SQLAlchemy·psycopg)은 반대로 `conn.commit()`(또는 `engine.begin()`)을 해야 저장된다. PostgreSQL은 트랜잭션 안 DDL도 ROLLBACK 가능, 트랜잭션 중 오류가 나면 `ROLLBACK;`으로 풀어야 한다.
- **백업**: 전체·증분·차등, 논리(`mariadb-dump` → .sql) vs 물리(`mariabackup`), 3-2-1 규칙, RPO(잃어도 되는 데이터 양)·RTO(복구 시간), binlog로 시점 복구(PITR). 분석가는 작업 전 `CREATE TABLE ..._backup AS SELECT` 습관.

## 오늘 실습: pgAdmin + 파이썬

- pgAdmin에서 어제 만든 `students` 테이블을 찾음 (`testdb` → `public`). `student`로 찾아서 "릴레이션이 없습니다"가 났던 것 = 이름 오타.
- 쿼리 창은 저장하지 않으면 사라진다 → Query History에서 되찾고 `Ctrl+S`로 `.sql` 저장. 실행은 **필요한 부분만 드래그 → F5**.
- PostgreSQL은 `#` 주석이 안 된다 (MariaDB 전용) → 어디서나 되는 `-- ` 로 통일.
- 파이썬에서 `SQLAlchemy` + `psycopg`로 접속해 `pd.read_sql_query`로 `students`를 DataFrame으로 읽고 CSV로 저장:

```python
%pip install -U sqlalchemy "psycopg[binary]"   # 설치 후 커널 재시작
```

```python
import pandas as pd
from sqlalchemy import create_engine, URL
from getpass import getpass

url = URL.create("postgresql+psycopg", username="postgres",
                 password=getpass("PostgreSQL 비밀번호: "),
                 host="localhost", port=5432, database="testdb")
engine = create_engine(url)

with engine.connect() as conn:
    df = pd.read_sql_query("SELECT * FROM students ORDER BY student_id", conn)
engine.dispose()

df.to_csv(r"C:\Users\osj07\OneDrive\Desktop\students.csv", index=False, encoding="utf-8-sig")
```

- SQL은 파이썬에서 그냥 **문자열**: 따옴표 안은 SQL 규칙, 밖은 파이썬 규칙(대소문자 엄격). 값은 f-string 말고 자리표시자(`?`, `%s`)로 넘겨 SQL 인젝션 방지.

## 돌아보기

- 파이썬 코드를 pgAdmin 쿼리 창에 붙여 넣어서 `%` 부근 구문 오류가 났다. 덕분에 pgAdmin(SQL만 받는 클라이언트)과 노트북(파이썬 클라이언트)이 둘 다 같은 PostgreSQL 서버에 붙는 서로 다른 창구라는 클라이언트–서버 구조가 확실히 잡혔다.
- 오류 메시지의 "릴레이션(relation)"이 어제 배운 Relation = 테이블이라는 걸 알아보니 반가웠다. 오류가 나면 마지막 줄을 읽고 이름·DB·스키마부터 의심하는 순서가 생겼다.
- ERD는 받는 것부터가 실무라는 점, 그리고 팔란티어 온톨로지가 "실제로 작동하는 논리 ERD"에 가깝고 N:M 링크에도 조인 테이블이 쓰인다는 점이 인상적이었다. 오늘 배운 PK·FK·중간 테이블이 실무 도구로 바로 이어진다.
