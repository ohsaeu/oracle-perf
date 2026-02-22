# view merging

뷰를 상위 쿼리에 **합쳐서 하나의 쿼리 블록**으로 만드는 최적화.

의미가 바뀔 위험이 있는 경우(집합 연산자, CONNECT BY, ROWNUM, 집계, 분석 함수 등)에는 머징이 불가능.

- complex view merging
    - group by
    - select list에 distinct

⇒ dept.loc = ‘CHICAGO’인 데이터만 선택해서 조인, 조인에 성공한 집합만 group by

(뷰 머징이 없었다면 emp 테이블의 모든 데이터를 group by해서 조인하고 나서야 dept.loc = ‘CHICAGO’ 필터)

⇒ dept.loc = ‘CHICAGO’로 선택된 deptno가  emp에서 많은 비중을 차지한다면 오히려 table full scan을 감수하고서라도 group by로 먼저 집합을 줄이고 나서 조인하는 편이 더 나음

```sql
select d.dname, avg_sal_dept
from dept d
, (select DEPTNO, avg(SAL) avg_sal_dept
   from emp
   group by DEPTNO
   ) e
where d.DEPTNO = e.DEPTNO
and d.LOC = 'CHICAGO';

----------------------------------------------------------------------------
| Id  | Operation           | Name | Rows  | Bytes | Cost (%CPU)| Time     |
----------------------------------------------------------------------------
|   0 | SELECT STATEMENT    |      |     3 |    81 |     5  (20)| 00:00:01 |
|   1 |  HASH GROUP BY      |      |     3 |    81 |     5  (20)| 00:00:01 |
|*  2 |   HASH JOIN         |      |     5 |   135 |     4   (0)| 00:00:01 |
|*  3 |    TABLE ACCESS FULL| DEPT |     1 |    20 |     2   (0)| 00:00:01 |
|   4 |    TABLE ACCESS FULL| EMP  |    14 |    98 |     2   (0)| 00:00:01 |
----------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   2 - access(""D"".""DEPTNO""=""DEPTNO"")"
"   3 - filter(""D"".""LOC""='CHICAGO')"
```

- non-mergeable views
    - 집합(set) 연산자(union, union all, intersect, minus)
    - connect by
    - rownum pseudo column
    - select list에 집계 함수(avg, count, max, min, sum) ⇒ group by 없이 전체 집계
    - 분석함수
    

```sql
1. 집합 연산자 (UNION, UNION ALL, INTERSECT, MINUS)
    집합 연산자는 두 개 이상의 결과 집합을 결합하거나 비교하는 구조를 만듭니다.
    옵티마이저가 이를 상위 쿼리와 합쳐버리면 의미가 달라질 수 있어, 안전하게 머징하지 않고 뷰를 인라인 뷰로 유지합니다.
2. CONNECT BY (계층 쿼리)
    계층적 관계를 따라가며 결과를 생성하는 특수한 연산입니다.
    머징 시 계층 구조가 깨질 수 있어, 옵티마이저는 뷰를 그대로 둡니다.
3. ROWNUM 의사 컬럼
    ROWNUM은 결과 집합의 생성 순서에 의존합니다.
    머징하면 결과 순서가 바뀌거나 의미가 달라질 수 있어, 옵티마이저가 머징을 피합니다.
4. 집계 함수 (AVG, COUNT, MAX, MIN, SUM) – GROUP BY 없이 전체 집계
    전체 집계는 결과 집합을 단일 행으로 축소합니다.
    머징하면 집계 범위가 바뀌어 결과가 달라질 수 있으므로, 옵티마이저는 뷰를 유지합니다.
5. 분석 함수 (윈도우 함수)
    분석 함수는 결과 집합의 행 집합(window)을 기준으로 계산합니다.
    머징 시 윈도우 정의가 깨질 수 있어, 옵티마이저는 뷰를 머징하지 않습니다.

정리
즉, 공통된 이유는 쿼리 의미 보존 문제입니다.
뷰 머징은 성능 최적화를 위해 뷰를 상위 쿼리에 흡수하는 과정인데, 위와 같은 연산들은 순서, 집합 범위, 계층 구조, 윈도우 정의에 강하게 의존합니다. 머징하면 결과가 달라질 위험이 크기 때문에 옵티마이저가 의도적으로 머징을 막습니다.
```

- merging 되지 않은 뷰의 처리

2차적으로 조건절 pushing을 시도

⇒ 이것도 실패하면 뷰 쿼리 블록을 개별적으로 최적화하고, 거기서 생성된 서브 플랜을 전체 실행계획을 생성하는 데 사용

view 처리 단계에서 중간 집합을 생성하지 않음 (EMP1 → 버퍼 캐시에서 바로 읽음)

```sql
select /*+ leading(e) use_nl(d)*/ *
from dept d
, (select /*+ no_merge */ * from emp) e
where e.DEPTNO = d.DEPTNO;

-----------------------------------------------------------------------------
| Id  | Operation           | Name | Rows  | Bytes | Cost (%CPU)| Time     |
----------------------------------------------------------------------------
|   0 | SELECT STATEMENT    |      | 14000 |  1640K|  3822   (1)| 00:00:01 |
|   1 |  NESTED LOOPS       |      | 14000 |  1640K|  3822   (1)| 00:00:01 |
|   2 |   VIEW              |      | 14000 |  1367K|    26   (0)| 00:00:01 |
|   3 |    TABLE ACCESS FULL| EMP1 | 14000 |   574K|    26   (0)| 00:00:01 |
|*  4 |   TABLE ACCESS FULL | DEPT |     1 |    20 |     0   (0)| 00:00:01 |
----------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   4 - filter(""E"".""DEPTNO""=""D"".""DEPTNO"")"
```

소트 수행 후 PGA에 저장된 중간집합을 반복 액세스 (EMP1 → TEMP(메모리 정렬)에서 읽음)

(실행 계획의 `TempSpc`는 “이 연산을 위해 필요한 임시 공간 크기”를 보여주는데, 실제로는 **PGA 메모리 내에서 처리될 수도 있고, 부족하면 TEMP 테이블스페이스(디스크)로 spill될 수도 있습니다)**

```sql
select /*+ leading(e) use_nl(d)*/ *
from dept d
, (select /*+ no_merge */ * from emp1 order by ENAME) e
where e.DEPTNO = d.DEPTNO;

-------------------------------------------------------------------------------------
| Id  | Operation            | Name | Rows  | Bytes |TempSpc| Cost (%CPU)| Time     |
-------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT     |      | 14000 |  1640K|       |  3975   (1)| 00:00:01 |
|   1 |  NESTED LOOPS        |      | 14000 |  1640K|       |  3975   (1)| 00:00:01 |
|   2 |   VIEW               |      | 14000 |  1367K|       |   179   (1)| 00:00:01 |
|   3 |    ***SORT ORDER BY     |      | 14000 |   574K|   896K|***   179   (1)| 00:00:01 |
|   4 |     TABLE ACCESS FULL| EMP1 | 14000 |   574K|       |    26   (0)| 00:00:01 |
|*  5 |   TABLE ACCESS FULL  | DEPT |     1 |    20 |       |     0   (0)| 00:00:01 |
-------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   5 - filter(""E"".""DEPTNO""=""D"".""DEPTNO"")"
```