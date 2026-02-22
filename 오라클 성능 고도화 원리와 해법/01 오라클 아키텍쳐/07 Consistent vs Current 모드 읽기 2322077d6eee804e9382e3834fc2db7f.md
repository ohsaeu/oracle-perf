# 07 Consistent vs Current 모드 읽기

1. Consistent mode 
    
    SCN 확인 과정을 거치며 쿼리가 시작된 시점을 기준으로 일관성 있는 상태로 블록을 액세스하는 것을 말한다. 이 모드로 데이터를 읽을 때는 쿼리가 1시간 걸리든 10시간 걸리든 항상 쿼리가 시작된 시점의 데이터를 가져온다.
    
2. Current mode 
    
    SQL문이 시작된 시점이 아니라 데이터를 찾아간 바로 그 시점의 최종 값을 읽으려고 블록을 액세스하는 것을 말한다. 블록 SCN이 쿼리 SCN 보다 높고 낮음을 따지지 않으며, 그 시점에 이미 커밋된 값이라면 그대로 받아들이고 읽는다.
    
    주로 다음과 같은 상황에서 나타난다.
    
    - DML문을 수행
    - select for update문을 수행
    - 디스크 sort 가 필요할 정도로 대량의 데이터 정렬
    
3. consistent 모드로 갱신 대상을 식별하고, current 모드로 갱신
    1. select 는 consistent 모드로 읽는다.
    2. insert, update, delete, merge는 current 모드로 읽고 쓴다. 다만 갱신할 대상 레코드를 식별하는 작업만큼은 consistent 모드로 이루어진다.
    
    white consistency (restart 메커니즘)
    
    갱신 대상의 레코드의 값이 where 절에 사용된 컬럼 값이 바뀌었을 때,  restart 매커니즘이 작동 함. (그때까지의 갱신를 롤백하고  update를 처음부터 다시 실행)
    
4. 오라클에서 일관성 없게 값을 갱신하는 사례
    
    스칼라 서브쿼리는 특별한 이유가 없는 한 항상 consistent 모드로 읽기를 수행한다.
    
    ```
    update acc2 
    set sum_bal = ***acc2.bal** + **(select bal from acc1 where acc_no = acc2.acc_no)***
    where acc_no = 7788;
    *=> current mode + consistent mode
    => 위 update 문장이 진행되는 도중 계좌1에서 변경이 발생했더라도 update문이 시작되는 시점의 값을 찾아 읽고, delete가 발생하더라도 지워지기 이전 값을 찾아 읽는다.*
    
    update acc2 
    set sum_bal = ***(select acc2.bal + bal from acc1 where acc_no = acc2.acc_no)***
    where acc_no = 7788;
    *=> current mode + current mode
    => current mode로 읽어야 할 acc2.bal을 스칼라 서브쿼리 내에서 참조하기 때문에 스칼라 서브쿼리까지도 current mode로 작동하게 된다. 따라서 위 update 문장이 진행되는 도중에 acc1에서 변경이 발생했다면 그 새로운 값을 읽고, delete가 발생했다면 조인에 실패해 null 값으로 update 될 것이다.*
    ```