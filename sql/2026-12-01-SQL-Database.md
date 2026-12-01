# TIL 2026-12-01 · SQL & Database

> 학습 아티팩트: [타이타닉 SQL 항해](https://sejinohj-max.github.io/TIL/artifacts/sql/sql-voyage.html)
> 개념 카드 → 퀴즈 104문제(틀리면 다시) → 보스전 → 세뇌방(순서 쌓기·O/X) → 브라우저에서 바로 돌아가는 SQL 실습실(미션 27개)

## 배운 내용

- **DB · DBMS · SQL**: DB는 정리된 데이터 모음(서가), DBMS는 SQL을 해석해 저장·조회·수정·삭제하는 소프트웨어(사서), SQL은 쿼리를 쓰는 표준 언어. 모델은 계층형·관계형·망형이고, 표(행·열)로 저장하는 관계형(RDBMS)이 표준.
- **PK · FK**: PK는 행을 유일하게 구별(중복 ❌, NULL ❌), FK는 다른 테이블의 PK를 참조(중복 OK, 참조 대상은 존재해야 함). RDB에서 Relation은 테이블 자체, Relationship은 테이블 사이의 연관.
- **설계**: 요구사항 → ERD(개체=테이블, 속성=컬럼, 관계=선) → 스키마(ERD·테이블 정의서·DDL) → SQL 구현. 1:1 / 1:N / N:M, N:M은 중간 테이블로 1:N 두 개. 정규화는 중복과 갱신 이상을 줄이려 테이블을 쪼개는 것.
- **자료형 · 제약조건**: VARCHAR(가변) vs CHAR(고정), DECIMAL(p, s)는 정확한 십진수(DECIMAL(8,2) 최댓값 999999.99). PRIMARY KEY, NOT NULL, FOREIGN KEY, DEFAULT. DDL(CREATE·ALTER·DROP) vs DML(SELECT·INSERT·UPDATE·DELETE).
- **조회**: `WHERE`(=, <>, AND가 OR보다 먼저 → 괄호), `IN`, `BETWEEN`(양 끝 포함), `LIKE`(% 0개 이상, _ 정확히 1개), `IS NULL`, `DISTINCT`(조합 기준), `ORDER BY`(기본 ASC) + `LIMIT`. `AS`와 계산은 결과에서만, 원본은 그대로.
- **집계**: `COUNT(*)`=행 수, `COUNT(열)`=NULL 아닌 행 수, AVG 등은 NULL 제외. `GROUP BY`로 묶고, 묶기 전 행 조건은 `WHERE`, 묶은 뒤 그룹 조건은 `HAVING`. 0/1 열의 `AVG`는 비율 → `ROUND(AVG(survived)*100, 2)` = 생존율.
- **순서**: 작성 SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT / 이해(논리) FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- **JOIN · UNION**: INNER(양쪽 짝 있는 행만, 9행) / LEFT(왼쪽 전부, 10행) / RIGHT(오른쪽 전부). 짝 없는 것만은 `LEFT JOIN … WHERE 오른쪽.PK IS NULL`. JOIN은 옆으로, UNION은 위아래로(UNION 중복 제거 4행, UNION ALL 유지 5행).
- **서브쿼리**: WHERE절은 비교 기준(평균 운임보다 비싼 승객), FROM절은 파생 테이블(저장 안 됨), SELECT절은 값 하나.
- **수정 · 삭제**: `UPDATE`·`DELETE`는 WHERE 빼면 전체 행 대상 → 같은 WHERE로 SELECT 먼저. `START TRANSACTION` → `COMMIT`(확정) / `ROLLBACK`(취소), COMMIT 후엔 못 되돌림. DDL은 암묵적 커밋이라 ROLLBACK 불가.

## 돌아보기

- `WHERE age >= 20`에서 나이가 NULL인 Moran이 빠지는 게 처음엔 이상했다. NULL은 '모름'이라 조건이 참인지 판단할 수 없고, WHERE는 참인 행만 통과시킨다고 생각하니 납득이 됐다. 집계에서 NULL이 빠지는 것도 같은 이유다.
- WHERE와 HAVING을 '반 편성 전에 학생 거르기 vs 반 편성 후에 반 거르기'로 이해했다. 집계 조건을 WHERE에 쓰면 왜 오류가 나는지가 논리 순서와 연결되니까 순서를 외우는 이유도 생겼다.
- 실무에서 제일 무서운 건 WHERE 없는 UPDATE·DELETE일 것 같다. 바꾸기 전에 같은 조건으로 SELECT부터 하고, 트랜잭션 안에서 작업하는 습관을 들여야겠다. 금융범죄·제재 데이터처럼 원본이 중요한 데이터를 다룰 때는 더더욱.
