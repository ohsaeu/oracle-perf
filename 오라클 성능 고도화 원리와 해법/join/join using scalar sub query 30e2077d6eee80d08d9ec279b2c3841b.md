# join using scalar sub query

- more than one result output

```sql
select
    DEPTNO
     , DNAME
     , to_number(substr(sal, 1, 7)) avg_sal
     , to_number(substr(sal, 8, 7)) min_sal
     , to_number(substr(sal, 15)) amx_sal
from (
    select DEPTNO, DNAME,
           (select lpad(avg(SAL), 7) || lpad(min(SAL), 7) || max(SAL)
            from emp where DEPTNO = d.DEPTNO) sal
        from DEPT d
        where d.LOC = 'CHICAGO'
     );
```