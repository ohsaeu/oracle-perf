# advanced join  technique

- accumulation

```sql
create table monthly_sales
as 
select deptno branch
, row_number() over (partition by DEPTNO order by EMPNO) sales_month
, round(DBMS_RANDOM.VALUE(500, 1000)) sales
from EMP
order by DEPTNO;

select BRANCH, SALES_MONTH, SALES
, sum(SALES) over ( partition by BRANCH order by SALES_MONTH
    range between unbounded preceding and current row ) accumulated_sales
from MONTHLY_SALES;
```

- copy data

```sql
select rownum no from dual connect by level <=2;
1
2

select DEPTNO, decode(no, 1, to_char(EMPNO), 2, 'dept_sum') emp_no,
       sum(SAL) sum_sal, round(avg(sal)) avg_sal
    from emp a, (select rownum no from dual connect by level <=2)
group by DEPTNO, no, decode(no, 1, to_char(EMPNO), 2, 'dept_sum')
order by 1,2;

10,7782,2450,2450
10,7839,5000,5000
10,7934,1300,1300
10,dept_sum,8750,2917
20,7369,800,800
20,7566,2975,2975
20,7788,3000,3000
20,7876,1100,1100
20,7902,3000,3000
20,dept_sum,10875,2175
30,7499,1600,1600
30,7521,1250,1250
30,7654,1250,1250
30,7698,2850,2850
30,7844,1500,1500
30,7900,950,950
30,dept_sum,9400,1567

select deptno
, case when grouping(EMPNO) = 1 and grouping(DEPTNO) = 1 then 'total'
       when grouping(EMPNO) = 1 then 'dept_total'
       else to_char(EMPNO) end emp_no
, sum(SAL) salary_total
, round(avg(SAL)) salary_avg
from EMP
group by rollup (deptno, EMPNO)
order by 1,2;

10,7782,2450,2450
10,7839,5000,5000
10,7934,1300,1300
10,dept_total,8750,2917
20,7369,800,800
20,7566,2975,2975
20,7788,3000,3000
20,7876,1100,1100
20,7902,3000,3000
20,dept_total,10875,2175
30,7499,1600,1600
30,7521,1250,1250
30,7654,1250,1250
30,7698,2850,2850
30,7844,1500,1500
30,7900,950,950
30,dept_total,9400,1567
,total,29025,2073
```

- join in exclusive or

```sql
select /*+ ordered use_nl(b) use_nl(c) use_nl(d) */
a.주문번호, a.결제일자, a.결제금액
     , nvl(b.온라인권번호, c.실권번호) 상품권번호
     , nvl(b.발행일시, c.발행일시) 발행일시
from 상품권결제 a, 온라인권 b, 실권 c, 실권발행 d
where a.결제일자 between :dt1 and :dt2
and b.온라인권번호(+) = decode(a.상품권구분, '1', a.상품권번호)
and c.실권번호(+) = decode(a.상품권구분, '2', a.상품권번호)
and d.발행번호(+) = c.발행번호 ;
```

- join only final output

```sql
select /*+ ordered use_nl(a) use_nl(b) use_nl(c) use_nl(d) ***rowid(a)*** */
a.등록일자, b.번호, a.제목, b.회원명, c.게시판유형명, d.질문유형명, x.cnt
from (
	select rid, rownum no, count(*) over cnt 
	from (
		select ***rowid rid***
		from 게시판
		where 게시판유형 = :TYPE
		order by 등록일자 desc, 질문유형, 번호
		)
		where rownum <= 31
) x, 게시판 a, 회원 b, 게시판유형 c, 질문유형 d
where x.no between 21 and 30
and ***a.rowid = x.rid***
and b.회원번호 = a.작성자번호
and c.게시판유형 = a.게시판유형
and d.질문유형 = a.질문유형;

select /*+ ordered use_nl(b) use_nl(c) use_nl(d) */
a.등록일자, b.번호, a.제목, b.회원명, c.게시판유형명, d.질문유형명, a.cnt
from (
	select a.*, rownum no, count(*) over cnt 
	from (
		select 등록일자, 번호, 제목, 작성자번호, 게시판유형, 질문유형
		from 게시판
		where 게시판유형 = :TYPE
		and 작성자번호 is not null
		and 게시판유형명 is not null
		and 질문유형 is not null
		order by 등록일자 desc, 질문유형, 번호
		) a
		where rownum <= 31
) a, 회원 b, 게시판유형 c, 질문유형 d
where a.no between 21 and 30
and b.회원번호 = a.작성자번호
and c.게시판유형 = a.게시판유형
and d.질문유형 = a.질문유형;
```

- join using bridge table

```sql
select /*+ ordered ***use_hash(r_brdg) rowid(s) rowid(r)*** */ 
c.고객변호, s.서비스번호, s.서비스구분코드, s.서비스상태코드
, s.서비스상태변경코드, r.할인시작일자, r.할인종료일자
from 고객 c, 
***서비스 s_brdg, 서비스요금할인 r_brdg,***
서비스 s, 서비스요금할인 r
where c.주민등록번호 = :ctx_biz_num
and s_brdg.명의고객번호 = c.고객번호
***and r_brdg.서비스번호 = s_brdg.서비스번호***
and r_brdg.서비스상품그룹 = '3001'
and r_brdg.할인기간코드 = '15'
***and s.rowid = s_brdg.rowid
and r.rowid = r_brdg.rowid***
order by r.할인종료일자 desc, s.서비스번호;
```