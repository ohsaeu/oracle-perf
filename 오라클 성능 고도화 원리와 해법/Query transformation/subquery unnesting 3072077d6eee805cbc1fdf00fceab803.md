# subquery unnesting

**WHERE 절, HAVING 절, SELECT 절** 등에 있는 서브쿼리를 **조인 형태로 변환**하는 최적화

**집합 연산자, 집계, 분석 함수**가 있으면 뷰 머징은 안 되지만, **서브쿼리 unnesting은 상황에 따라 가능**

**ROWNUM, CONNECT BY**는 unnesting도 불가능

unnesting되지 않은 서브쿼리는 항상 필터 방식으로 처리되며, 대게 실행계획 상에서 맨 마지막 단계에 처리됨

- no_unnest ⇒ sub query 별도의 서브 플랜 (서브 쿼리 반복 수행)

```jsx
select * from HR.employees
where DEPARTMENT_ID in (
    select /*+ no_unnest */ DEPARTMENT_ID from HR.departments
);

---------------------------------------------------------------------------------
| Id  | Operation          | Name       | Rows  | Bytes | Cost (%CPU)| Time     |
---------------------------------------------------------------------------------
|   0 | SELECT STATEMENT   |            |    10 |   690 |     3   (0)| 00:00:01 |
|*  1 |  FILTER            |            |       |       |            |          |
|   2 |   TABLE ACCESS FULL| EMPLOYEES  |   107 |  7383 |     3   (0)| 00:00:01 |
|*  3 |   INDEX UNIQUE SCAN| DEPT_ID_PK |     1 |     4 |     0   (0)| 00:00:01 |
---------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
   1 - filter( EXISTS (SELECT /*+ NO_UNNEST */ 0 FROM "HR"."DEPARTMENTS" 
              "DEPARTMENTS" WHERE "DEPARTMENT_ID"=:B1))
   3 - access("DEPARTMENT_ID"=:B1)
```

- unnest ⇒ join

```jsx
SQL> explain plan for 
     select * from HR.employees
     where DEPARTMENT_ID in (
         select /*+ unnest */ DEPARTMENT_ID from HR.departments where rownum <10...
                                                         
-----------------------------------------------------------------------------------   
| Id  | Operation            | Name       | Rows  | Bytes | Cost (%CPU)| Time     |   
-----------------------------------------------------------------------------------   
|   0 | SELECT STATEMENT     |            |    87 |  7134 |     4   (0)| 00:00:01 |   
|*  1 |  HASH JOIN RIGHT SEMI|            |    87 |  7134 |     4   (0)| 00:00:01 |   
|   2 |   VIEW               | VW_NSO_1   |     9 |   117 |     1   (0)| 00:00:01 |   
|*  3 |    COUNT STOPKEY     |            |       |       |            |          |   
|   4 |     INDEX FULL SCAN  | DEPT_ID_PK |     9 |    36 |     1   (0)| 00:00:01 |   
|   5 |   TABLE ACCESS FULL  | EMPLOYEES  |   107 |  7383 |     3   (0)| 00:00:01 |   
-----------------------------------------------------------------------------------   
                                                                                      
Predicate Information (identified by operation id):                                   
---------------------------------------------------                                   
                                                                                      
1 - access("DEPARTMENT_ID"="DEPARTMENT_ID")                                           
3 - filter(ROWNUM<10)             
```

- 서브쿼리를 드라이빙 테이블로….

```jsx
select /*+ leading(departments@qb1) */ * from HR.employees
     where DEPARTMENT_ID in (
         select /*+ unnest qb_name(qb1) */ DEPARTMENT_ID from HR.departments 
         );
```

- 서브 쿼리가 M쪽 집합이거나 Nonunique 인덱스일 때

⇒ 유니크 작업해서 언네스팅 (sort unique operation, emp에 deptno unique index 없음)

⇒  메인 쿼리 쪽 테이블이 드라이빙 테이블이 되어 semi join 방식으로 조인

```jsx
select * from SCOTT.dept where deptno in (select deptno from SCOTT.emp);

----------------------------------------------------------------------------------------   
| Id  | Operation                    | Name    | Rows  | Bytes | Cost (%CPU)| Time     |   
----------------------------------------------------------------------------------------   
|   0 | SELECT STATEMENT             |         |     3 |    69 |     6  (17)| 00:00:01 |   
|   1 |  ***MERGE JOIN SEMI***             |         |     3 |    69 |     6  (17)| 00:00:01 |   
|   2 |   TABLE ACCESS BY INDEX ROWID| DEPT    |     4 |    80 |     2   (0)| 00:00:01 |   
|   3 |    INDEX FULL SCAN           | PK_DEPT |     4 |       |     1   (0)| 00:00:01 |   
|*  4 |   ***SORT UNIQUE***                |         |    14 |    42 |     4  (25)| 00:00:01 |   
|   5 |    TABLE ACCESS FULL         | EMP     |    14 |    42 |     3   (0)| 00:00:01 |   
----------------------------------------------------------------------------------------   
                                                                                           
Predicate Information (identified by operation id):                                        
---------------------------------------------------                                        
                                                                                           
4 - access("DEPTNO"="DEPTNO")                                                              
filter("DEPTNO"="DEPTNO")  

--중간 쿼리
SELECT d.*
FROM dept d
WHERE EXISTS (
    SELECT 1
    FROM emp e
    WHERE d.deptno = e.deptno
);
 
```

- 필터 오퍼레이션

dept 테이블 1400번 필터링 ⇒ 읽은 bytes 21 ⇒ 서브쿼리 수행 결과 내부 캐싱

no_unnest ⇒ exists filter ⇒ 조인에 성공하는 서브 레코드를 만나는 순간 결과집합에 담고 다른 메인 레코드로 이동

```sql
create table t_emp as select * from EMP, (select rownum no from dual connect by LEVEL <= 100);
select count(*) from t_emp
-- 1400

select count(*) from t_emp t
where exists(
    select /*+ no_unnest */ 'x' from DEPT
                                where DEPT.DEPTNO = t.DEPTNO
                                  and LOC is not null
);

 
-----------------------------------------------------------------------------------------
| Id  | Operation                     | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
-----------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT              |         |     1 |    13 |    71   (0)| 00:00:01 |
|   1 |  SORT AGGREGATE               |         |     1 |    13 |            |          |
|*  2 |   ***FILTER***                      |         |       |       |            |          |
|   3 |    TABLE ACCESS FULL          | T_EMP   |  1400 | 18200 |     4   (0)| 00:00:01 |
|*  4 |    TABLE ACCESS BY INDEX ROWID| DEPT    |     1 |    21 |     1   (0)| 00:00:01 |
|*  5 |     INDEX UNIQUE SCAN         | PK_DEPT |     1 |       |     1   (0)| 00:00:01 |
-----------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   2 - filter( EXISTS (SELECT /*+ NO_UNNEST */ 0 FROM ""DEPT"" ""DEPT"" WHERE "
"              ""DEPT"".""DEPTNO""=:B1 AND ""LOC"" IS NOT NULL))"
"   4 - filter(""LOC"" IS NOT NULL)"
"   5 - access(""DEPT"".""DEPTNO""=:B1)"
```

- anti join

exists filter  ⇒ unnest ⇒ anti join

```sql
select * from t_emp t
where not exists(
    select /*+ unnest nj_aj */ 'x' from DEPT
                                where DEPT.DEPTNO = t.DEPTNO
);

------------------------------------------------------------------------------
| Id  | Operation          | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
------------------------------------------------------------------------------
|   0 | SELECT STATEMENT   |         |  1400 |   154K|     4   (0)| 00:00:01 |
|   1 |  ***NESTED LOOPS ANTI*** |         |  1400 |   154K|     4   (0)| 00:00:01 |
|   2 |   TABLE ACCESS FULL| T_EMP   |  1400 |   136K|     4   (0)| 00:00:01 |
|*  3 |   INDEX UNIQUE SCAN| PK_DEPT |     1 |    13 |     0   (0)| 00:00:01 |
------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   3 - access(""DEPT"".""DEPTNO""=""T"".""DEPTNO"")"
 
Hint Report (identified by operation id / Query Block Name / Object Alias):
Total hints for statement: 1 (E - Syntax error (1))
---------------------------------------------------------------------------
 
   0 -  SEL$2
         E -  nj_aj
```

- 집계 서브쿼리 제거

집계 서브쿼리는 윈도우 함수로 대체

```sql
select d.DEPTNO, d.DNAME, e.EMPNO, e.ENAME, e.SAL
from emp e, dept d
where d.DEPTNO = e.DEPTNO
and e.SAL >= (select avg(SAL) from emp where DEPTNO = d.DEPTNO);

---------------------------------------------------------------------------------
| Id  | Operation            | Name     | Rows  | Bytes | Cost (%CPU)| Time     |
---------------------------------------------------------------------------------
|   0 | SELECT STATEMENT     |          |    14 |   938 |     5  (20)| 00:00:01 |
|*  1 |  VIEW                | ***VW_WIF_1*** |    14 |   938 |     5  (20)| 00:00:01 |
|   2 |   ***WINDOW SORT***        |          |    14 |  1120 |     5  (20)| 00:00:01 |
|*  3 |    HASH JOIN         |          |    14 |  1120 |     4   (0)| 00:00:01 |
|   4 |     TABLE ACCESS FULL| DEPT     |     4 |    88 |     2   (0)| 00:00:01 |
|   5 |     TABLE ACCESS FULL| EMP      |    14 |   812 |     2   (0)| 00:00:01 |
---------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   1 - filter(""VW_COL_6"" IS NOT NULL)"
"   3 - access(""D"".""DEPTNO""=""E"".""DEPTNO"")"
 
Note
-----
   - dynamic statistics used: dynamic sampling (level=2)
  
-- final sql like
select DEPTNO, DNAME, EMPNO, ENAME, SAL
from (
    select d.DEPTNO, d.DNAME, e.EMPNO, e.ENAME, e.SAL,
           (case when e.sal >= avg(sal) over (partition by d.deptno)
               then e.rowid end) max_sal_rowid
    from emp e, dept d 
    where d.DEPTNO = e.DEPTNO
     )
where max_sal_rowid is not null 
```

- pushing 서브쿼리
    - data setting

```sql
create table emp1 as
    select * from emp, (select rownum no from dual connect by level <= 1000);

create table emp2 as select * from emp1;

alter table emp1 add constraint emp1_pk primary key (no, empno);

alter table emp2 add constraint emp2_pk primary key (no, empno);

select  count(*) from emp1 -- 14,000
```

- no_unnest & no_push_subq ⇒ emp2 조인 시도 횟수 14,000

⇒ 그후 서브 쿼리 조건으로 필터링

```sql
select /*+ leading(e1) use_nl(e2) */ sum(e1.SAL), sum(e2.SAL)
from emp1 e1, emp2 e2
where e1.no = e2.NO
and e1.EMPNO = e2.EMPNO
and exists (
    select /*+ no_unnest no_push_subq */ 'x'
    from DEPT where DEPTNO = e1.DEPTNO and LOC = 'NEW YORK'
);
 
------------------------------------------------------------------------------------------
| Id  | Operation                      | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT               |         |     1 |    27 | 18699   (1)| 00:00:01 |
|   1 |  SORT AGGREGATE                |         |     1 |    27 |            |          |
|*  2 |   FILTER                       |         |       |       |            |          |
|   3 |    ***NESTED LOOPS                |         | 14000*** |   369K| 14029   (1)| 00:00:01 |
|   4 |     NESTED LOOPS               |         | 14000 |   369K| 14029   (1)| 00:00:01 |
|   5 |      TABLE ACCESS FULL         | EMP1    | 14000 |   205K|    26   (0)| 00:00:01 |
|*  6 |      INDEX UNIQUE SCAN         | EMP2_PK |     1 |       |     0   (0)| 00:00:01 |
|   7 |     ***TABLE ACCESS BY INDEX ROWID| EMP2***    |     1 |    12 |     1   (0)| 00:00:01 |
|*  8 |    TABLE ACCESS BY INDEX ROWID | DEPT    |     1 |    11 |     1   (0)| 00:00:01 |
|*  9 |     INDEX UNIQUE SCAN          | PK_DEPT |     1 |       |     0   (0)| 00:00:01 |
------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   2 - filter( EXISTS (SELECT /*+ NO_PUSH_SUBQ NO_UNNEST */ 0 FROM ""DEPT"" ""DEPT"" "
"              WHERE ""DEPTNO""=:B1 AND ""LOC""='NEW YORK'))"
"   6 - access(""E1"".""NO""=""E2"".""NO"" AND ""E1"".""EMPNO""=""E2"".""EMPNO"")"
"   8 - filter(""LOC""='NEW YORK')"
"   9 - access(""DEPTNO""=:B1)"
```

- no_unnest & push_subq

서브 쿼리 조건으로 필터링 후 join ⇒ emp2 조인 시도 횟수 700

```sql
select /*+ leading(e1) use_nl(e2) */ sum(e1.SAL), sum(e2.SAL)
from emp1 e1, emp2 e2
where e1.no = e2.NO
and e1.EMPNO = e2.EMPNO
and exists (
    select /*+ no_unnest push_subq */ 'x'
    from DEPT where DEPTNO = e1.DEPTNO and LOC = 'NEW YORK'
);

-------------------------------------------------------------------------------------------
| Id  | Operation                       | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
-------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT                |         |     1 |    27 |   727   (0)| 00:00:01 |
|   1 |  SORT AGGREGATE                 |         |     1 |    27 |            |          |
|   2 |   ***NESTED LOOPS                  |         |   700*** | 18900 |   726   (0)| 00:00:01 |
|   3 |    NESTED LOOPS                 |         |   700 | 18900 |   726   (0)| 00:00:01 |
|*  4 |     TABLE ACCESS FULL           | EMP1    |   700 | 10500 |    26   (0)| 00:00:01 |
|*  5 |      TABLE ACCESS BY INDEX ROWID| DEPT    |     1 |    11 |     1   (0)| 00:00:01 |
|*  6 |       INDEX UNIQUE SCAN         | PK_DEPT |     1 |       |     0   (0)| 00:00:01 |
|*  7 |     INDEX UNIQUE SCAN           | EMP2_PK |     1 |       |     0   (0)| 00:00:01 |
|   8 |    ***TABLE ACCESS BY INDEX ROWID  | EMP2***    |     1 |    12 |     1   (0)| 00:00:01 |
-------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   4 - filter( EXISTS (SELECT /*+ PUSH_SUBQ NO_UNNEST */ 0 FROM ""DEPT"" ""DEPT"" "
"              WHERE ""DEPTNO""=:B1 AND ""LOC""='NEW YORK'))"
"   5 - filter(""LOC""='NEW YORK')"
"   6 - access(""DEPTNO""=:B1)"
"   7 - access(""E1"".""NO""=""E2"".""NO"" AND ""E1"".""EMPNO""=""E2"".""EMPNO"")"
```