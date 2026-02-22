# predicate pushing

- non pushable view
    - 뷰 안에서 rownum 사용
    - 분석함수 사용

- group by 절을 포함한 뷰에 대한 조건절 pushdown

인라인 뷰 자체적으로 사전에 dept=30 조건절을 적용해 데이터량을 줄이고 group by 후 join 됨

```sql
select /*+ no_merge */ b.DEPTNO, b.DNAME, a.avg_sal
from (select DEPTNO, avg(SAL) avg_sal from emp group by DEPTNO) a, dept b
where a.DEPTNO = b.DEPTNO
and b.DEPTNO = 30;

----------------------------------------------------------------------------------------
| Id  | Operation                    | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
----------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT             |         |     6 |   156 |     3   (0)| 00:00:01 |
|   1 |  NESTED LOOPS                |         |     6 |   156 |     3   (0)| 00:00:01 |
|   2 |   TABLE ACCESS BY INDEX ROWID| DEPT    |     1 |    13 |     1   (0)| 00:00:01 |
|*  3 |    INDEX UNIQUE SCAN         | PK_DEPT |     1 |       |     0   (0)| 00:00:01 |
|   4 |   VIEW                       |         |     6 |    78 |     2   (0)| 00:00:01 |
|   5 |    SORT GROUP BY             |         |     6 |    42 |     2   (0)| 00:00:01 |
|*  6 |     ***TABLE ACCESS FULL        | EMP***     |     6 |    42 |     2   (0)| 00:00:01 |
----------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   3 - access(""B"".""DEPTNO""=30)"
***"   6 - filter(""DEPTNO""=30)"***
```

- union 집합 연산자를 포함한 뷰에 대한 조건절 pushdown

- 조건절 pullup

```sql
select * from
(select DEPTNO, avg(SAL) from emp where DEPTNO = 10 group by DEPTNO) e1
, (select DEPTNO, min(SAL), max(SAL) from emp group by DEPTNO) e2
where e1.DEPTNO = e2.DEPTNO;

-----------------------------------------------------------------------------
| Id  | Operation            | Name | Rows  | Bytes | Cost (%CPU)| Time     |
-----------------------------------------------------------------------------
|   0 | SELECT STATEMENT     |      |     1 |    45 |     4   (0)| 00:00:01 |
|*  1 |  HASH JOIN           |      |     1 |    45 |     4   (0)| 00:00:01 |
|   2 |   VIEW               |      |     3 |    48 |     2   (0)| 00:00:01 |
|   3 |    HASH GROUP BY     |      |     3 |    21 |     2   (0)| 00:00:01 |
|*  4 |     **TABLE ACCESS FULL| EMP  |**     3 |    21 |     2   (0)| 00:00:01 |
|   5 |   VIEW               |      |     3 |    87 |     2   (0)| 00:00:01 |
|   6 |    HASH GROUP BY     |      |     3 |    21 |     2   (0)| 00:00:01 |
|*  7 |     T**ABLE ACCESS FULL| EMP**  |     3 |    21 |     2   (0)| 00:00:01 |
-----------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   1 - access(""E1"".""DEPTNO""=""E2"".""DEPTNO"")"
***"   4 - filter(""DEPTNO""=10)"
"   7 - filter(""DEPTNO""=10)"***

-- off predicate pushing 
******select /*+ opt_param('_pred_move_around','false') */ * from
(select DEPTNO, avg(SAL) from emp where DEPTNO = 10 group by DEPTNO) e1
, (select DEPTNO, min(SAL), max(SAL) from emp group by DEPTNO) e2
where e1.DEPTNO = e2.DEPTNO;

-----------------------------------------------------------------------------
| Id  | Operation            | Name | Rows  | Bytes | Cost (%CPU)| Time     |
-----------------------------------------------------------------------------
|   0 | SELECT STATEMENT     |      |     3 |   165 |     5  (20)| 00:00:01 |
|*  1 |  HASH JOIN           |      |     3 |   165 |     5  (20)| 00:00:01 |
|   2 |   VIEW               |      |     3 |    48 |     2   (0)| 00:00:01 |
|   3 |    HASH GROUP BY     |      |     3 |    21 |     2   (0)| 00:00:01 |
|*  4 |     TABLE ACCESS FULL| EMP  |     3 |    21 |     2   (0)| 00:00:01 |
|   5 |   VIEW               |      |     3 |   117 |     3  (34)| 00:00:01 |
|   6 |    HASH GROUP BY     |      |     3 |    21 |     3  (34)| 00:00:01 |
|   7 |     ***TABLE ACCESS FULL| EMP  |***    14 |    98 |     2   (0)| 00:00:01 |
-----------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   1 - access(""E1"".""DEPTNO""=""E2"".""DEPTNO"")"
***"   4 - filter(""DEPTNO""=10)"***
```

- 조인 조건 push down

인라인 뷰 내에서 메인 쿼리에 있는 d.deptno 컬럼을 참조할 수 없음에도 옵티마이저가 이를 참조하는 조인 조건을 뷰 안쪽에 생성해 줌 ⇒ *view pushed predicate*

```sql
select /*+ no_merge(e) push_pred(e) */ *
from DEPT d, (select EMPNO, ename, deptno from emp) e
where e.DEPTNO(+) = d.DEPTNO
and d.LOC = 'CHICAGO';

--------------------------------------------------------------------------------
| Id  | Operation               | Name | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------------
|   0 | SELECT STATEMENT        |      |     4 |   212 |     4   (0)| 00:00:01 |
|   1 |  ***NESTED LOOPS OUTER***     |      |     4 |   212 |     4   (0)| 00:00:01 |
|*  2 |   TABLE ACCESS FULL     | DEPT |     1 |    20 |     2   (0)| 00:00:01 |
|   3 |   ***VIEW PUSHED PREDICATE*** |      |     1 |    33 |     2   (0)| 00:00:01 |
|*  ***4 |    TABLE ACCESS FULL    | EMP***  |     5 |    65 |     2   (0)| 00:00:01 |
--------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   2 - filter(""D"".""LOC""='CHICAGO')"
***"   4 - filter(""DEPTNO""=""D"".""DEPTNO"")"***
```

- group by 절을 포함한 뷰에 대한 조인 조건 pushdown

```sql
select /*+ leading(d) use_nl(e) no_merge(e) push_pred(e) */ 
d.DEPTNO, d.DNAME, e.avg_sal
from DEPT d, (select deptno, avg(sal) avg_sal from emp group by deptno) e
where e.DEPTNO(+) = d.DEPTNO;

--------------------------------------------------------------------------------
| Id  | Operation               | Name | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------------
|   0 | SELECT STATEMENT        |      |     4 |   112 |    10   (0)| 00:00:01 |
|   1 |  NESTED LOOPS OUTER     |      |     4 |   112 |    10   (0)| 00:00:01 |
|   2 |   TABLE ACCESS FULL     | DEPT |     4 |    52 |     2   (0)| 00:00:01 |
|   3 |   ***VIEW PUSHED PREDICATE*** |      |     1 |    15 |     2   (0)| 00:00:01 |
|   4 |    SORT GROUP BY        |      |     1 |     7 |     2   (0)| 00:00:01 |
|*  5 |     TABLE ACCESS FULL   | EMP  |     5 |    35 |     2   (0)| 00:00:01 |
--------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   ***5 - filter(""DEPTNO""=""D"".""DEPTNO"")"***
```

- union 집합 연산을 포함한 뷰에 대한 조인 조건 pushdown

```sql
create index dep_idx on dept(loc);
create index emp_idx on emp(DEPTNO, job);

select /*+ push_pred(e) */ d.DNAME, e.*
from dept d , (
    select DEPTNO, EMPNO, job, sal, sal * 1.1 sal2
    from emp
    where job = 'CLERK'
    union all
    select DEPTNO, EMPNO, job, sal, sal * 1.1 sal2
    from emp
    where job = 'SALESMAN'
)e where d.DEPTNO = e.DEPTNO
and d.LOC = 'CHICAGO';

--------------------------------------------------------------------------------------
| Id  | Operation                     | Name | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT              |      |     2 |   136 |     6   (0)| 00:00:01 |
|   1 |  NESTED LOOPS                 |      |     2 |   136 |     6   (0)| 00:00:01 |
|*  2 |   TABLE ACCESS FULL           | DEPT |     1 |    20 |     2   (0)| 00:00:01 |
|   3 |   VIEW                        |      |     1 |    48 |     4   (0)| 00:00:01 |
|   4 |    ***UNION ALL PUSHED PREDICATE*** |      |     2 |    38 |     4   (0)| 00:00:01 |
|*  5 |     TABLE ACCESS FULL         | EMP  |     1 |    19 |     2   (0)| 00:00:01 |
|*  6 |     TABLE ACCESS FULL         | EMP  |     1 |    19 |     2   (0)| 00:00:01 |
--------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   2 - filter(""D"".""LOC""='CHICAGO')"
"   5 - filter(""JOB""='CLERK' AND ""DEPTNO""=""D"".""DEPTNO"")"
"   6 - filter(""JOB""='SALESMAN' AND ""DEPTNO""=""D"".""DEPTNO"")"
```

- outer 조인 뷰에 대한 조인 조건 pushdown

뷰 내에서 참조하는 테이블이 두 개 이상일 때, 조인 조건식을 뷰 안쪽으로 pushing

(뷰 내에서 참조하는 테이블이 하나일때는 뷰 merging)

```sql
select /*+ push_pred(b) */
a.EMPNO, a.ENAME, a.SAL, a.HIREDATE, b.DEPTNO, b.DNAME, b.LOC, a.JOB
from emp a
, (select e.EMPNO, d.DEPTNO, d.DNAME, d.LOC
   from emp e, dept d
   where d.DEPTNO = e.DEPTNO
   and e.SAL >= 1000
   and d.LOC in ('CHICAGO','NEW YORK')
   ) b
where b.EMPNO(+) = a.EMPNO
and a.HIREDATE >= to_date('19810901','yyyymmdd');

------------------------------------------------------------------------------------------
| Id  | Operation                      | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT               |         |    14 |   868 |    30   (0)| 00:00:01 |
|   1 |  NESTED LOOPS OUTER            |         |    14 |   868 |    30   (0)| 00:00:01 |
|*  2 |   TABLE ACCESS FULL            | EMP     |    14 |   420 |     2   (0)| 00:00:01 |
|   3 |   ***VIEW PUSHED PREDICATE***        |         |     1 |    32 |     2   (0)| 00:00:01 |
|   4 |    NESTED LOOPS                |         |     1 |    31 |     2   (0)| 00:00:01 |
|*  5 |     TABLE ACCESS BY INDEX ROWID| EMP     |     1 |    11 |     1   (0)| 00:00:01 |
|*  6 |      ***INDEX UNIQUE SCAN         | PK_EMP***  |     1 |       |     0   (0)| 00:00:01 |
|*  7 |     TABLE ACCESS BY INDEX ROWID| DEPT    |     1 |    20 |     1   (0)| 00:00:01 |
|*  8 |      INDEX UNIQUE SCAN         | PK_DEPT |     1 |       |     0   (0)| 00:00:01 |
------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   2 - filter(""A"".""HIREDATE"">=TO_DATE(' 1981-09-01 00:00:00', 'syyyy-mm-dd "
              hh24:mi:ss'))
"   5 - filter(""E"".""SAL"">=1000)"
"   ***6 - access(""E"".""EMPNO""=""A"".""EMPNO"")"***
"   7 - filter(""D"".""LOC""='CHICAGO' OR ""D"".""LOC""='NEW YORK')"
"   8 - access(""D"".""DEPTNO""=""E"".""DEPTNO"")"
```