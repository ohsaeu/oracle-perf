# sort merge join

- first 테이블에 소트 연산을 대체할 ***인덱스가*** 있을 때 ⇒ 소트 머지 조인 유용

fisrt table 정렬되어 있다면 소트 연산 생략 (only first table)

second table 정렬여부와 상관없이 항상 sort operation

```sql
create index EMP_IDX on EMP (JOB, DEPTNO);
create index DEP_IDX on DEPT (LOC, DEPTNO);

select /*+ ordered use_merge(e) */ *
from DEPT d, emp e
where d.DEPTNO = e.DEPTNO
and d.LOC = 'CHICAGO'
and e.JOB = 'SALESMAN'
*order by e.DEPTNO; --=> 결과 집합이 이미 deptno 순으로 정렬되어 있기 때문에 
--추가 sort오퍼레이션 X* 

----------------------------------------------------------------------------------------
| Id  | Operation                    | Name    | Rows  | Bytes | Cost (%CPU)| Time     |
----------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT             |         |     1 |    58 |     5  (20)| 00:00:01 |
|   1 |  MERGE JOIN                  |         |     1 |    58 |     5  (20)| 00:00:01 |
|   2 |   TABLE ACCESS BY INDEX ROWID| DEPT    |     1 |    20 |     2   (0)| 00:00:01 |
|*  3 |    INDEX RANGE SCAN          | DEP_IDX |     1 |       |     1   (0)| 00:00:01 |
|*  4 |   ***SORT JOIN***                  |         |     4 |   152 |     3  (34)| 00:00:01 |
|*  5 |    TABLE ACCESS FULL         | EMP     |     4 |   152 |     2   (0)| 00:00:01 |
----------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   3 - access(""D"".""LOC""='CHICAGO')"
"   4 - access(""D"".""DEPTNO""=""E"".""DEPTNO"")"
"       filter(""D"".""DEPTNO""=""E"".""DEPTNO"")"
"   5 - filter(""E"".""JOB""='SALESMAN')"
```

- first table의 경우 부분범위 처리 활용 가능

```sql
create table t_emp
as
select *
from emp, (select rownum no from dual connect by level <= 100000);

create index t_emp_idx on t_emp(DEPTNO);

begin
DBMS_STATS.GATHER_TABLE_STATS('SYS', 't_emp', method_opt=>'for all columns', no_invalidate=>false);
end;

--
select /*+ leading(d) use_merge(e) full(d) full(e) */ *
from T_EMP e, dept d
where d.DEPTNO = e.DEPTNO;

-------------------------------------------------------------------------------------
| Id  | Operation           | Name  | Rows  | Bytes |TempSpc| Cost (%CPU)| Time     |
-------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT    |       |  1400K|    84M|       | 17872   (1)| 00:00:01 |
|   1 |  MERGE JOIN         |       |  1400K|    84M|       | 17872   (1)| 00:00:01 |
|   2 |   SORT JOIN         |       |     4 |    80 |       |     3  (34)| 00:00:01 |
|   3 |    TABLE ACCESS FULL| DEPT  |     4 |    80 |       |     2   (0)| 00:00:01 |
|*  4 |   SORT JOIN         |       |  1400K|    57M|   182M| 17865   (1)| 00:00:01 |
|   5 |    TABLE ACCESS FULL| T_EMP |  1400K|    57M|       |  2502   (1)| 00:00:01 |
-------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   4 - access(""D"".""DEPTNO""=""E"".""DEPTNO"")"
"       filter(""D"".""DEPTNO""=""E"".""DEPTNO"")"

Statistics
----------------------------------------------------------
	  1  recursive calls
	  0  db block gets
 9203  consistent gets
	  0  physical reads
	  0  redo size
   72293441  bytes sent via SQL*Net to client
    2335783  bytes received via SQL*Net from client
      93335  SQL*Net roundtrips to/from client
	  2  sorts (memory)
	  0  sorts (disk)
    1400000  rows processed
    
STAT #134213773783272 id=1 cnt=1400000 pid=0 pos=1 obj=0 op='MERGE JOIN  (cr=9203 pr=0 pw=0 str=1 time=1477829 dr=0 dw=0 us cost=17872 size=88200000 card=1400000)'
STAT #134213773783272 id=2 cnt=4 pid=1 pos=1 obj=0 op='SORT JOIN (cr=2 pr=0 pw=0 str=1 time=62 dr=0 dw=0 us cost=3 size=80 card=4)'
STAT #134213773783272 id=3 cnt=4 pid=2 pos=1 obj=73295 op='TABLE ACCESS FULL DEPT (cr=2 pr=0 pw=0 str=1 time=34 dr=0 dw=0 us cost=2 size=80 card=4)'
STAT #134213773783272 id=4 cnt=1400000 pid=1 pos=2 obj=0 op='SORT JOIN #(cr=9201 pr=0 pw=0 str=4 time=1238893 dr=0 dw=0 us cost=17865 size=60200000 card=1400000)'
STAT #134213773783272 id=5 cnt=1400000 pid=4 pos=1 obj=76219 op='TABLE ACCESS FULL T_EMP (cr=9201 pr=0 pw=0 str=1 time=188431 dr=0 dw=0 us cost=2502 size=60200000 card=1400000)'

===============================================

select /*+ ordered use_merge(d) full(d) index(e t_emp_idx) */ *
from T_EMP e, dept d
where d.DEPTNO = e.DEPTNO;

------------------------------------------------------------------------------------------
| Id  | Operation                    | Name      | Rows  | Bytes | Cost (%CPU)| Time     |
------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT             |           |  1400K|    84M| 30340   (1)| 00:00:02 |
|   1 |  MERGE JOIN                  |           |  1400K|    84M| 30340   (1)| 00:00:02 |
|   2 |   ***TABLE ACCESS BY INDEX ROWID|*** T_EMP     |  1400K|    57M| 30334   (1)| 00:00:02 |
|   3 |    INDEX FULL SCAN           | T_EMP_IDX |  1400K|       |  2744   (1)| 00:00:01 |
|*  4 |   SORT JOIN                  |           |     4 |    80 |     3  (34)| 00:00:01 |
|   5 |    TABLE ACCESS FULL         | DEPT      |     4 |    80 |     2   (0)| 00:00:01 |
------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   4 - access(""D"".""DEPTNO""=""E"".""DEPTNO"")"
"       filter(""D"".""DEPTNO""=""E"".""DEPTNO"")"

Statistics
----------------------------------------------------------
	  1  recursive calls
	  0  db block gets
     215332  consistent gets
	  0  physical reads
	  0  redo size
   72235008  bytes sent via SQL*Net to client
    2335783  bytes received via SQL*Net from client
      93335  SQL*Net roundtrips to/from client
	  1  sorts (memory)
	  0  sorts (disk)
    1400000  rows processed
```

- join할 first 집합이 이미 정렬돼 있을 때

group by, order by, distinct 연산을 먼저 수행한 경우 등

```sql
select /*+ ordered use_merge(d) */  d.DEPTNO, d.DNAME, e.svg_sal
from (select DEPTNO, avg(SAL) svg_sal from emp group by DEPTNO) e,
     dept d
where e.DEPTNO = d.DEPTNO;
-- first table group by 하고서도 sort join operation => 오라클이 내부적으로 hash group by로 처리해서...

------------------------------------------------------------------------------
| Id  | Operation             | Name | Rows  | Bytes | Cost (%CPU)| Time     |
------------------------------------------------------------------------------
|   0 | SELECT STATEMENT      |      |     3 |   117 |     6  (34)| 00:00:01 |
|   1 |  MERGE JOIN           |      |     3 |   117 |     6  (34)| 00:00:01 |
|   2 |   ***SORT JOIN***           |      |     3 |    78 |     3  (34)| 00:00:01 |
|   3 |    VIEW               |      |     3 |    78 |     3  (34)| 00:00:01 |
|   4 |     ***HASH GROUP BY***     |      |     3 |    21 |     3  (34)| 00:00:01 |
|   5 |      TABLE ACCESS FULL| EMP  |    14 |    98 |     2   (0)| 00:00:01 |
|*  6 |   SORT JOIN           |      |     4 |    52 |     3  (34)| 00:00:01 |
|   7 |    TABLE ACCESS FULL  | DEPT |     4 |    52 |     2   (0)| 00:00:01 |
------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   6 - access(""E"".""DEPTNO""=""D"".""DEPTNO"")"
"       filter(""E"".""DEPTNO""=""D"".""DEPTNO"")"

==============================================================================

select /*+ ordered use_merge(d) */  d.DEPTNO, d.DNAME, e.svg_sal
from (select DEPTNO, avg(SAL) svg_sal from emp group by DEPTNO ***order by DEPTNO***) e, dept d
where e.DEPTNO = d.DEPTNO;
-- order by 추가하여 sort group by로 유도

-----------------------------------------------------------------------------
| Id  | Operation            | Name | Rows  | Bytes | Cost (%CPU)| Time     |
-----------------------------------------------------------------------------
|   0 | SELECT STATEMENT     |      |     3 |   117 |     6  (34)| 00:00:01 |
|   1 |  MERGE JOIN          |      |     3 |   117 |     6  (34)| 00:00:01 |
|   2 |   VIEW               |      |     3 |    78 |     3  (34)| 00:00:01 |
|   3 |    ***SORT GROUP BY***     |      |     3 |    21 |     3  (34)| 00:00:01 |
|   4 |     TABLE ACCESS FULL| EMP  |    14 |    98 |     2   (0)| 00:00:01 |
|*  5 |   SORT JOIN          |      |     4 |    52 |     3  (34)| 00:00:01 |
|   6 |    TABLE ACCESS FULL | DEPT |     4 |    52 |     2   (0)| 00:00:01 |
-----------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   5 - access(""E"".""DEPTNO""=""D"".""DEPTNO"")"
"       filter(""E"".""DEPTNO""=""D"".""DEPTNO"")"

==============================================================================

select /*+ ordered use_merge(e) */  d.DEPTNO, d.DNAME, e.svg_sal
from  dept d,
    (select DEPTNO, avg(SAL) svg_sal from emp group by DEPTNO order by DEPTNO) e
where e.DEPTNO = d.DEPTNO;
-- second table은 이미 정렬이 되어 있어도 조인은 위한 sort 연산 또 한다..

---------------------------------------------------------------------------------
| Id  | Operation                    | Name    | Rows  | Bytes | Cost (%CPU)| Tim
---------------------------------------------------------------------------------
|   0 | SELECT STATEMENT             |         |     3 |   117 |     6  (34)| 00:
|   1 |  MERGE JOIN                  |         |     3 |   117 |     6  (34)| 00:
|   2 |   TABLE ACCESS BY INDEX ROWID| DEPT    |     4 |    52 |     2   (0)| 00:
|   3 |    INDEX FULL SCAN           | PK_DEPT |     4 |       |     1   (0)| 00:
|*  4 |   ***SORT JOIN***                  |         |     3 |    78 |     4  (50)| 00:
|   5 |    VIEW                      |         |     3 |    78 |     3  (34)| 00:
|   6 |     ***SORT GROUP BY***            |         |     3 |    21 |     3  (34)| 00:
|   7 |      TABLE ACCESS FULL       | EMP     |    14 |    98 |     2   (0)| 00:
---------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   4 - access(""E"".""DEPTNO""=""D"".""DEPTNO"")"
"       filter(""E"".""DEPTNO""=""D"".""DEPTNO"")"
```

- not “=” join condition