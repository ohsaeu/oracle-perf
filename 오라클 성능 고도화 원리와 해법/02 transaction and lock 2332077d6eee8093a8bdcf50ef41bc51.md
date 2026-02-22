# 02 transaction and lock

[05 oracle lock](02%20transaction%20and%20lock/05%20oracle%20lock%202332077d6eee808f99bdc7b23140e37c.md)

```sql
select wait_class, count(*)
from v$event_name
group by wait_class
order by 1;

"WAIT_CLASS"	"COUNT(*)"
"Administrative"	55
"Application"	17
"Cluster"	50
"Commit"	2
"Concurrency"	33
"Configuration"	24
"Idle"	96
"Network"	35
"Other"	958
"Queueing"	9
"Scheduler"	8
"System I/O"	32
"User I/O"	48

=========================================================================

select event#, name, wait_class 
from v$event_name 
where wait_class  = 'Application';

"EVENT#"	"NAME"	"WAIT_CLASS"
87	"enq: PW - flush prewarm buffers"	"Application"
107	"enq: RO - contention"	"Application"
108	"enq: RO - fast object reuse"	"Application"
109	"enq: KO - fast object checkpoint"	"Application"
***235	"enq: TM - contention"	"Application"***          -- lock 경합의 대부분을 차지하는 event, DML table lock 경합시 발생
***241	"enq: TX - row lock contention"	"Application"***  -- lock 경합의 대부분을 차지하는 event, DML row lock 경합시 발생
313	"Wait for Table Lock"	"Application"
333	"enq: RC - Result Cache: Contention"	"Application"
346	"Streams capture: filter callback waiting for ruleset"	"Application"
347	"Streams: apply reader waiting for DDL to apply"	"Application"
364	"SQL*Net break/reset to client"	"Application"  -- 사용자가 수행한 SQL문이, 존재하지 않는 테이블을 참조하거나 사용자 정의 함수/프러시저에서 처리하지 않은 예외상황을 만났을 때 나타난다.
365	"SQL*Net break/reset to dblink"	"Application"
366	"External Procedure initial connection"	"Application"
367	"External Procedure call"	"Application"
369	"enq: UL - contention"	"Application"
385	"OLAP DML Sleep"	"Application"
397	"WCR: replay lock order"	"Application"

```