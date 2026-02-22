# 11. Shared Pool

- **Library Cache**
    - **Shared SQL Areas and Private SQL Areas**
        - Oracle Database recognizes when two users are executing the same SQL statement and reuses the shared SQL area for those users. However, each user must have a separate copy of the statement's private SQL area.
        - A shared SQL area contains the parse tree and execution plan for a given SQL statement.
        - Oracle Database allocates memory from the shared pool when a new SQL statement is parsed, to store in the shared SQL area. The size of this memory depends on the complexity of the statement. If the entire shared pool has already been allocated, Oracle Database can deallocate items from the pool using a modified LRU (least recently used) algorithm until there is enough free space for the new statement's shared SQL area.
    - 
- **Dictionary Cache**
    
    The data dictionary is a collection of database tables and views containing reference information about the database, its structures, and its users. Oracle Database accesses the data dictionary frequently during SQL statement parsing. This access is essential to the continuing operation of Oracle Database.
    
    [https://docs.oracle.com/cd/B28359_01/server.111/b28318/datadict.htm#g6891](https://docs.oracle.com/cd/B28359_01/server.111/b28318/datadict.htm#g6891)
    
- **Result Cache**
    
    The result cache is composed of the SQL query result cache and PL/SQL function result cache, which share the same infrastructure.
    

ref : [https://docs.oracle.com/cd/B28359_01/server.111/b28318/memory.htm#i10223](https://docs.oracle.com/cd/B28359_01/server.111/b28318/memory.htm#i10223)