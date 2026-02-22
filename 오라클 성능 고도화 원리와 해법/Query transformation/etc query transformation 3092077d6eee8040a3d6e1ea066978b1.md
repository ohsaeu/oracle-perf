# etc query transformation

- is null 조건을 따로 기술하지 않아도 읽은 값이 null일 때는 조인 엑세스를 하지 않는다

*id=7 cnt=0 pid=2 pos=2 obj=73295 op='TABLE ACCESS BY INDEX ROWID DEPT (cr=0 pr=0 pw=0 str=0 time=0 dr=0 dw=0 us cost=0 size=13 card=1)'*

```sql
create table t_emp
as select * from EMP , (select rownum no from dual connect by LEVEL < 1000);

alter table t_emp modify deptno null;

update t_emp set DEPTNO = null;

commit;

create index t_emp_idx on t_emp(sal);

set autotrace on;

select /*+ ordered use_nl(d) index(e t_emp_idx) index(d pk_dept) */ count(e.empno), count(d.DNAME)
from t_emp e, dept d
where d.DEPTNO = e.DEPTNO
and e.SAL <= 2900;

COUNT(E.EMPNO) COUNT(D.DNAME)
-------------- --------------
             0              0

Execution Plan
----------------------------------------------------------
Plan hash value: 2338426169

--------------------------------------------------------------------------------
| Id  | Operation                              | Name      | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------------
|   0 | SELECT STATEMENT                       |           |     1 |    52 |   796   (0)| 00:00:01 |
|   1 |  SORT AGGREGATE                        |           |     1 |    52 |        |          |
|   2 |   NESTED LOOPS                         |           |     1 |    52 |   796   (0)| 00:00:01 |
|   3 |    NESTED LOOPS                        |           |  9849 |    52 |   796   (0)| 00:00:01 |
|   4 |     TABLE ACCESS BY INDEX ROWID BATCHED| T_EMP     |  9849 |   375K|   796   (0)| 00:00:01 |
|*  5 |      INDEX RANGE SCAN                  | T_EMP_IDX |  9849 |       |23   (0)| 00:00:01 |
|*  6 |     ***INDEX UNIQUE SCAN                  | PK_DEPT   |     1 |       | 0   (0)| 00***:00:01 |
|   7 |    ***TABLE ACCESS BY INDEX ROWID         | DEPT      |     1 |    13 | 0   (0)| 00:00:01 |***
--------------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   5 - access("E"."SAL"<=2900)
   6 - access("D"."DEPTNO"="E"."DEPTNO")

Note
-----
   - dynamic statistics used: dynamic sampling (level=2)

Statistics
----------------------------------------------------------
          7  recursive calls
          0  db block gets
        907  consistent gets
          0  physical reads
          0  redo size
        695  bytes sent via SQL*Net to client
        108  bytes received via SQL*Net from client
          2  SQL*Net roundtrips to/from client
          1  sorts (memory)
          0  sorts (disk)
          1  rows processed
          
          
SQL> alter session set tracefile_identifier='trace_file';
SQL> alter session set sql_trace=true;

Session altered.

SQL> select /*+ ordered use_nl(d) index(e t_emp_idx) index(d pk_dept) */ count(e.empno), count(d.DNAME)
from t_emp e, dept d
where d.DEPTNO = e.DEPTNO
and e.SAL <= 2900;  2    3    4

COUNT(E.EMPNO) COUNT(D.DNAME)
-------------- --------------
             0              0

SQL> alter session set sql_trace=false;

bash-5.1$ find . -name "*trace_file.trc"
./opt/oracle/diag/rdbms/free/FREE/trace/FREE_ora_68699_trace_file.trc

bash-5.1$ cat /opt/oracle/diag/rdbms/free/FREE/trace/FREE_ora_68699_trace_file.trc

Trace file /opt/oracle/diag/rdbms/free/FREE/trace/FREE_ora_68699_trace_file.trc
Oracle AI Database 26ai Free Release 23.26.0.0.0 - Develop, Learn, and Run for Free
Version 23.26.0.0.0
Build label:    RDBMS_23.26.0.0.0DBRU_LINUX.X64_250926.FREE2
ORACLE_HOME:    /opt/oracle/product/26ai/dbhomeFree
System name:    Linux
Node name:      a0c686782929
Release:        6.14.0-37-generic
Version:        #37~24.04.1-Ubuntu SMP PREEMPT_DYNAMIC Thu Nov 20 10:25:38 UTC 2
Machine:        x86_64
CLID:   P
Instance name: FREE
Instance number: 1
Database name: FREE
Database unique name: FREE
Database id: 1497296763
Database role: PRIMARY
Redo thread mounted by this instance: 1
Oracle binary inode:    3304494
Oracle process number: 32
Unix process pid:       68699
             NID:       4026532425
             created:   2026-02-16T08:15:46.-2048-27420+00:00
             image:     oracle@a0c686782929

*** 2026-02-16T08:17:20.804424+00:00 (CDB$ROOT(1))
*** SESSION ID:(45.60845) 2026-02-16T08:17:20.804460+00:00
*** CLIENT ID:() 2026-02-16T08:17:20.804491+00:00
*** SERVICE NAME:(free) 2026-02-16T08:17:20.804519+00:00
*** MODULE NAME:(sqlplus@a0c686782929 (TNS V1-V3)) 2026-02-16T08:17:20.804548+00:00
*** ACTION NAME:() 2026-02-16T08:17:20.804577+00:00
*** CLIENT DRIVER:(SQL*PLUS) 2026-02-16T08:17:20.804604+00:00
*** CONTAINER ID:(1) 2026-02-16T08:17:20.804632+00:00
*** CLIENT IP:(127.0.0.1) 2026-02-16T08:17:20.804661+00:00
*** CONNECTION ID:(Su2P6Dp/DFTgYwIAEqxPLQ==) 2026-02-16T08:17:20.804691+00:00

CLOSE #136466393816600:c=13,e=13,dep=0,type=1,tim=4388485511720
=====================
PARSING IN CURSOR #136466393810792 len=546 dep=1 uid=0 oct=3 lid=0 tim=4388485520296 hv=3442967301 ad='893e5dc0' sqlid='aj9sjgv6mg0s5'
SELECT /* OPT_DYN_SAMP */ /*+ ALL_ROWS IGNORE_WHERE_CLAUSE RESULT_CACHE(SNAPSHOT=3600) opt_param('parallel_execution_enabled', 'false') NO_PARALLEL(SAMPLESUB) NO_PARALLEL_INDEX(SAMPLESUB) NO_SQL_TUNE */ NVL(SUM(C1),0), NVL(SUM(C2),0), COUNT(DISTINCT C3), NVL(SUM(CASE WHEN C3 IS NULL THEN 1 ELSE 0 END),0) FROM (SELECT /*+ IGNORE_WHERE_CLAUSE NO_PARALLEL("E") FULL("E") NO_PARALLEL_INDEX("E") */ 1 AS C1, CASE WHEN "E"."SAL"<=2900 THEN 1 ELSE 0 END AS C2, "E"."DEPTNO" AS C3 FROM "SYS"."T_EMP" SAMPLE BLOCK (70.000000 , 1) SEED (1) "E") SAMPLESUB
END OF STMT
PARSE #136466393810792:c=2343,e=2395,p=0,cr=0,cu=0,mis=1,r=0,dep=1,og=1,plh=516971167,tim=4388485520295
EXEC #136466393810792:c=174,e=174,p=0,cr=0,cu=0,mis=0,r=0,dep=1,og=1,plh=516971167,tim=4388485520564
FETCH #136466393810792:c=2643,e=3351,p=0,cr=66,cu=0,mis=0,r=1,dep=1,og=1,plh=516971167,tim=4388485523946
STAT #136466393810792 id=1 cnt=1 pid=0 pos=1 obj=0 op='SORT GROUP BY (cr=66 pr=0 pw=0 str=1 time=3371 dr=0 dw=0 us)'
STAT #136466393810792 id=2 cnt=9642 pid=1 pos=1 obj=73897 op='TABLE ACCESS SAMPLE T_EMP (cr=66 pr=0 pw=0 str=1 time=3833 dr=0 dw=0 us cost=19 size=195548 card=5146)'
CLOSE #136466393810792:c=3,e=4,dep=1,type=0,tim=4388485524149
=====================
PARSING IN CURSOR #136466393826120 len=413 dep=1 uid=0 oct=3 lid=0 tim=4388485525948 hv=96650554 ad='89b57ec0' sqlid='2ud823h2w5j9u'
SELECT /* OPT_DYN_SAMP */ /*+ ALL_ROWS  RESULT_CACHE(SNAPSHOT=3600) opt_param('parallel_execution_enabled', 'false') NO_PARALLEL(SAMPLESUB) NO_PARALLEL_INDEX(SAMPLESUB) NO_SQL_TUNE */ NVL(SUM(C1),0), NVL(SUM(C2),0), NVL(SUM(C3),0) FROM (SELECT /*+ NO_PARALLEL("E") INDEX("E" T_EMP_IDX) NO_PARALLEL_INDEX("E") */ 1 AS C1, 1 AS C2, 1 AS C3  FROM "SYS"."T_EMP" "E" WHERE "E"."SAL"<=2900 AND ROWNUM <= 2500) SAMPLESUB
END OF STMT
PARSE #136466393826120:c=1739,e=1751,p=0,cr=0,cu=0,mis=1,r=0,dep=1,og=1,plh=57966632,tim=4388485525947
EXEC #136466393826120:c=45,e=44,p=0,cr=0,cu=0,mis=0,r=0,dep=1,og=1,plh=57966632,tim=4388485526086
FETCH #136466393826120:c=855,e=854,p=0,cr=7,cu=0,mis=0,r=1,dep=1,og=1,plh=57966632,tim=4388485526965
STAT #136466393826120 id=1 cnt=1 pid=0 pos=1 obj=0 op='SORT AGGREGATE (cr=7 pr=0 pw=0 str=1 time=872 dr=0 dw=0 us)'
STAT #136466393826120 id=2 cnt=2500 pid=1 pos=1 obj=0 op='VIEW  (cr=7 pr=0 pw=0 str=1 time=5432 dr=0 dw=0 us cost=2 size=3312 card=368)'
STAT #136466393826120 id=3 cnt=2500 pid=2 pos=1 obj=0 op='COUNT STOPKEY (cr=7 pr=0 pw=0 str=1 time=5056 dr=0 dw=0 us)'
STAT #136466393826120 id=4 cnt=2500 pid=3 pos=1 obj=73898 op='INDEX RANGE SCAN T_EMP_IDX (cr=7 pr=0 pw=0 str=1 time=4674 dr=0 dw=0 us cost=2 size=4784 card=368)'
CLOSE #136466393826120:c=3,e=2,dep=1,type=0,tim=4388485527213
=====================
PARSING IN CURSOR #136466393813696 len=163 dep=0 uid=0 oct=3 lid=0 tim=4388485528115 hv=47469987 ad='78ab0ac0' sqlid='cntajp01d8pd3'
select /*+ ordered use_nl(d) index(e t_emp_idx) index(d pk_dept) */ count(e.empno), count(d.DNAME)
from t_emp e, dept d
where d.DEPTNO = e.DEPTNO
and e.SAL <= 2900
END OF STMT
PARSE #136466393813696:c=13877,e=13956,p=0,cr=75,cu=0,mis=1,r=0,dep=0,og=1,plh=2338426169,tim=4388485528114
EXEC #136466393813696:c=24,e=24,p=0,cr=0,cu=0,mis=0,r=0,dep=0,og=1,plh=2338426169,tim=4388485528222
FETCH #136466393813696:c=8916,e=9293,p=0,cr=832,cu=0,mis=0,r=1,dep=0,og=1,plh=2338426169,tim=4388485537573
STAT #136466393813696 id=1 cnt=1 pid=0 pos=1 obj=0 op='SORT AGGREGATE (cr=832 pr=0 pw=0 str=1 time=9295 dr=0 dw=0 us)'
STAT #136466393813696 id=2 cnt=0 pid=1 pos=1 obj=0 op='NESTED LOOPS  (cr=832 pr=0 pw=0 str=1 time=9291 dr=0 dw=0 us cost=796 size=52 card=1)'
STAT #136466393813696 id=3 cnt=0 pid=2 pos=1 obj=0 op='NESTED LOOPS  (cr=832 pr=0 pw=0 str=1 time=9288 dr=0 dw=0 us cost=796 size=52 card=9849)'
STAT #136466393813696 id=4 cnt=9990 pid=3 pos=1 obj=73897 op='TABLE ACCESS BY INDEX ROWID BATCHED T_EMP (cr=832 pr=0 pw=0 str=1 time=9762 dr=0 dw=0 us cost=796 size=384111 card=9849)'
STAT #136466393813696 id=5 cnt=9990 pid=4 pos=1 obj=73898 op='INDEX RANGE SCAN T_EMP_IDX (cr=22 pr=0 pw=0 str=1 time=2412 dr=0 dw=0 us cost=23 size=0 card=9849)'
STAT #136466393813696 id=6 cnt=0 pid=3 pos=2 obj=73296 op='INDEX UNIQUE SCAN PK_DEPT (cr=0 pr=0 pw=0 str=9990 time=1995 dr=0 dw=0 us cost=0 size=0 card=1)'
***STAT #136466393813696 id=7 cnt=0 pid=2 pos=2 obj=73295 op='TABLE ACCESS BY INDEX ROWID DEPT (cr=0 pr=0 pw=0 str=0 time=0 dr=0 dw=0 us cost=0 size=13 card=1)'***
FETCH #136466393813696:c=0,e=0,p=0,cr=0,cu=0,mis=0,r=0,dep=0,og=0,plh=2338426169,tim=4388485538234

*** 2026-02-16T08:17:37.245880+00:00 (CDB$ROOT(1))
CLOSE #136466393813696:c=15,e=15,dep=0,type=0,tim=4388501954878
=====================
PARSING IN CURSOR #136466393826120 len=33 dep=0 uid=0 oct=42 lid=0 tim=4388501955493 hv=525901419 ad='0' sqlid='aam2chsgpj7mb'
alter session set sql_trace=false
END OF STMT
PARSE #136466393826120:c=331,e=332,p=0,cr=0,cu=0,mis=0,r=0,dep=0,og=0,plh=0,tim=4388501955492
EXEC #136466393826120:c=432,e=701,p=0,cr=0,cu=0,mis=0,r=0,dep=0,og=0,plh=0,tim=4388501956376
```

- 조인 컬럼에 is not null 추가

통계 정보 업데이트 이후 is not null 조건 생성됨 (null 값 비중이 5% 넘을 때 실행)

⇒ is not null 조건 명시 권고

```sql
-- before
select /*+ ordered use_nl(d) index(e t_emp_idx) full(d) */ count(e.empno), count(d.DNAME)
from t_emp e, dept d
where d.DEPTNO = e.DEPTNO
and e.SAL <= 2900;

---------------------------------------------------------------------------------------------------
| Id  | Operation                             | Name      | Rows  | Bytes | Cost (%CPU)| Time     |
---------------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT                      |           |     1 |    52 |  3467   (1)| 00:00:01 |
|   1 |  SORT AGGREGATE                       |           |     1 |    52 |            |          |
|   2 |   NESTED LOOPS                        |           |     1 |    52 |  3467   (1)| 00:00:01 |
|   3 |    ***TABLE ACCESS BY INDEX ROWID BATCHED| T_EMP     |  9849*** |   375K|   796   (0)| 00:00:01 |
|*  4 |     INDEX RANGE SCAN                  | T_EMP_IDX |  9849 |       |    23   (0)| 00:00:01 |
|*  5 |    TABLE ACCESS FULL                  | DEPT      |     1 |    13 |     0   (0)| 00:00:01 |
---------------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
"   4 - access(""E"".""SAL""<=2900)"
"   5 - filter(""D"".""DEPTNO""=""E"".""DEPTNO"")"

--after stats updated
begin
DBMS_STATS.GATHER_TABLE_STATS('SYS', 't_emp', method_opt=>'for all columns', no_invalidate=>false);
end;

select /*+ ordered use_nl(d) index(e t_emp_idx) full(d) */ count(e.empno), count(d.DNAME)
from t_emp e, dept d
where d.DEPTNO = e.DEPTNO
and e.SAL <= 2900;

---------------------------------------------------------------------------------------------------
| Id  | Operation                             | Name      | Rows  | Bytes | Cost (%CPU)| Time     |
---------------------------------------------------------------------------------------------------
|   0 | SELECT STATEMENT                      |           |     1 |    34 |   796   (0)| 00:00:01 |
|   1 |  SORT AGGREGATE                       |           |     1 |    34 |            |          |
|   2 |   NESTED LOOPS                        |           |     1 |    34 |   796   (0)| 00:00:01 |
|*  3 |    ***TABLE ACCESS BY INDEX ROWID BATCHED| T_EMP     |     1*** |    21 |   794   (0)| 00:00:01 |
|*  4 |     INDEX RANGE SCAN                  | T_EMP_IDX |  9991 |       |    22   (0)| 00:00:01 |
|*  5 |    TABLE ACCESS FULL                  | DEPT      |     1 |    13 |     2   (0)| 00:00:01 |
---------------------------------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
***"   3 - filter(""E"".""DEPTNO"" IS NOT NULL)"***
"   4 - access(""E"".""SAL""<=2900)"
"   5 - filter(""D"".""DEPTNO""=""E"".""DEPTNO"")"
```

- 필터 조건 추가

필터 조건 추가 후, 실제로는 테이블 스캔 아예 하지 않음

```sql
select *
from EMP
where sal between :mn and :mx;

---------------------------------------------------------------------------
| Id  | Operation          | Name | Rows  | Bytes | Cost (%CPU)| Time     |
---------------------------------------------------------------------------
|   0 | SELECT STATEMENT   |      |     2 |    76 |     2   (0)| 00:00:01 |
|*  1 |  FILTER            |      |       |       |            |          |
|*  2 |   TABLE ACCESS FULL| EMP  |     2 |    76 |     2   (0)| 00:00:01 |
---------------------------------------------------------------------------
 
Predicate Information (identified by operation id):
---------------------------------------------------
 
   1 - filter(TO_NUMBER(:MX)>=TO_NUMBER(:MN))
"   2 - filter(""SAL"">=TO_NUMBER(:MN) AND ""SAL""<=TO_NUMBER(:MX))"

SQL> set autotrace on;
SQL> select *
from EMP
where sal between 5000 and 100;  2    3

no rows selected

Execution Plan
----------------------------------------------------------
Plan hash value: 3896240783

---------------------------------------------------------------------------
| Id  | Operation          | Name | Rows  | Bytes | Cost (%CPU)| Time     |
---------------------------------------------------------------------------
|   0 | SELECT STATEMENT   |      |     1 |    38 |     0   (0)|          |
|*  1 |  FILTER            |      |       |       |            |          |
|*  2 |   TABLE ACCESS FULL| EMP  |     1 |    38 |     2   (0)| 00:00:01 |
---------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   1 - filter(NULL IS NOT NULL)
   2 - filter("SAL"<=100 AND "SAL">=5000)

Statistics
----------------------------------------------------------
          1  recursive calls
          0  db block gets
          ***0  consistent gets***
          0  physical reads
          0  redo size
       1024  bytes sent via SQL*Net to client
         83  bytes received via SQL*Net from client
          1  SQL*Net roundtrips to/from client
          0  sorts (memory)
          0  sorts (disk)
          0  rows processed
```

- 조건절 비교 순서

옵티마이저 모드  CBD (CPU costing mode) 비교 연산해야 할 일량을 고려하여 옵티마이저가 경로 선택도가 낮은 조건식부터 평가

⇒ 항상 선택도가 낮은 b 컬럼 먼저 시도

⇒ ordered_predicates 힌트 주면 순서대로

```sql
SQL> set autotrace traceonly exp
SQL> select * from t where a = 1 and b = 1000;

Execution Plan
----------------------------------------------------------
Plan hash value: 1601196873

--------------------------------------------------------------------------
| Id  | Operation         | Name | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------
|   0 | SELECT STATEMENT  |      |     1 |     8 |   493   (2)| 00:00:01 |
|*  1 |  TABLE ACCESS FULL| T    |     1 |     8 |   493   (2)| 00:00:01 |
--------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   1 - filter("B"=1000 AND "A"=1)

SQL> select * from t where b = 1000 and a = 1;

Execution Plan
----------------------------------------------------------
Plan hash value: 1601196873

--------------------------------------------------------------------------
| Id  | Operation         | Name | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------
|   0 | SELECT STATEMENT  |      |     1 |     8 |   493   (2)| 00:00:01 |
|*  1 |  TABLE ACCESS FULL| T    |     1 |     8 |   493   (2)| 00:00:01 |
--------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   1 - filter("B"=1000 AND "A"=1)

SQL> select /*+ ordered_predicates */ * from t where a = 1 and b = 1000;

Execution Plan
----------------------------------------------------------
Plan hash value: 1601196873

--------------------------------------------------------------------------
| Id  | Operation         | Name | Rows  | Bytes | Cost (%CPU)| Time     |
--------------------------------------------------------------------------
|   0 | SELECT STATEMENT  |      |     1 |     8 |   493   (2)| 00:00:01 |
|*  1 |  TABLE ACCESS FULL| T    |     1 |     8 |   493   (2)| 00:00:01 |
--------------------------------------------------------------------------

Predicate Information (identified by operation id):
---------------------------------------------------

   1 - filter("A"=1 AND "B"=1000)
```