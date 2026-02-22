# Overview of Locking Mechanisms (8i)

OPS(Oracle Parallel Server) uses locks for two primary purposes:
    **Transaction isolation
    Cache coherency**

Transaction locks implement row level locking for transaction consistency. Row level locking is supported in both single instance Oracle and OPS.

Instance locks (also commonly known as distributed locks) guarantee cache coherency. They ensure the consistency of data and other resources distributed among multiple instances belonging to the same database. Instance locks include PCM and non-PCM locks.

- **Local Locks**

![image.png](Overview%20of%20Locking%20Mechanisms%20(8i)/image.png)

[**Figure 7-1](https://docs.oracle.com/cd/F49540_01/DOC/server.815/a67778/ch7_lock.htm#2046) shows latches and enqueues: locking mechanisms that are synchronized within a single instance.** These are used in single instance Oracle and in OPS whether parallel server is enabled or disabled. The mount lock is obtained if the Parallel Server Option has been linked in to your Oracle executable.

- **Latches**

Latches are simple, **low level serialization mechanisms that** **protect in-memory data structures in the SGA. Latches do not protect datafiles.** They are entirely automatic and are held for a very short time in exclusive mode. 

- **Enqueues**

**Enqueues are shared memory structures** that serialize access to database resources. These locks can be local to one instance or global to a database. They are associated with a session or transaction and can be in any mode:

```
- Shared
- Exclusive
- Protected read
- Protected write
- Concurrent read
- Concurrent write
- Null
```

Enqueues are held longer than latches, have more granularity and more modes, and protect more database resources. For example, if you request a table lock, or a DML lock, you receive an "enqueue".

Certain enqueues are local to single instances when OPS is disabled. But with OPS enabled, enqueues must be maintained on a system-wide level. Enqueues are managed by the Integrated Distributed Lock Manager (IDLM).

When OPS is enabled, most local enqueues become global enqueues. This is reflected in [Figure 7-1](https://docs.oracle.com/cd/F49540_01/DOC/server.815/a67778/ch7_lock.htm#2046) and [Figure 7-2](https://docs.oracle.com/cd/F49540_01/DOC/server.815/a67778/ch7_lock.htm#2061). 

**Note: Transaction locks are simply a subset of enqueues.** 

![image.png](Overview%20of%20Locking%20Mechanisms%20(8i)/image%201.png)

- **Instance Locks**

Instance locks (other than the mount lock) only come into existence if you start an Oracle instance with OPS enabled. They synchronize between instances, communicating the current status of a resource among the instances of OPS.

Instance locks are held by background processes of instances rather than by transactions. An instance *owns* an instance lock that *protects* a resource, such as a data block or data dictionary entry, when the resource enters its SGA.

To ensure cache coherency, the IDLM(Integrated Distributed Lock Manager) handles locking only for resources accessed by more than one instance of OPS. There are several views associated with the IDLM as described in [Table 7-1](https://docs.oracle.com/cd/F49540_01/DOC/server.815/a67778/ch7_lock.htm#4133).

### ***Table 7-1 IDLM Views***

| **IDLM View Name** | **Content** |
| --- | --- |
| V$DLM_LOCKS | Lists information on blocking and blocked locks currently known to the IDLM. |
| V$DLM_ALL_LOCKS | Shows all locks and their states. |
| V$DLM_RESS | Shows all resources and their states. |

---

There are two type of Instance locks: Parallel Cache Management (PCM) and Non-PCM locks.

- **PCM(**Parallel Cache Management**) Locks**

PCM locks are instance locks **covering one or more data blocks (table or index blocks) in the buffer cache. PCM locks do not lock rows for transactions** and are implemented in two ways:

| Fine grain locking | This is the default implementation where PCM locks are assigned to blocks on a dynamic basis. |
| --- | --- |
| Hashed locking | This is where PCM locks are statically assigned to blocks in the datafiles. |

---

- **Non-PCM Locks**

there are many different types of non-PCM locks. **These control access to data and control files, control library and dictionary caches, and perform various types of communication between instances. These locks do not protect datafile blocks.** Examples are DML enqueues (table locks), transaction enqueues, and DDL or dictionary locks. The System Change Number (SCN), and the mount lock are global locks, not enqueues.

**Note:
The context of OPS causes most local enqueues to become global; they can still be seen in the fixed tables and views that show enqueues, such as V$LOCK. The V$LOCK table does not, however, show instance locks, such as SCN locks, mount locks, and PCM locks.**  

- **The LMON and LMD0 Processes**

The LMON and LMD0 **processes implement the global lock management subsystem of OPS. 

**LMON performs lock cleanup and lock invalidation after the death of an Oracle shadow process or another Oracle instance. It also reconfigures and redistributes the global locks as OPS instances are started and stopped.**

The LMD0 process handles remote lock requests for global locks, that is, lock requests originating from another instance for a lock owned by the current instance. All global lock messages directed to an OPS instance are handled by the LMD0 process of that instance.

- **Cost of Locks**

To effectively implement locks, carefully evaluate their relative expense. As a rule-of-thumb:

- Latches are inexpensive
- Local enqueues are more expensive
- Instance locks and global enqueues are quite expensive

***In general, instance locks and global enqueues have an equivalent effect on performance. When OPS is disabled, all enqueues are local. When OPS is enabled, most enqueues are global.***

[Table 7-2](https://docs.oracle.com/cd/F49540_01/DOC/server.815/a67778/ch7_lock.htm#2069) dramatizes the *relative expense* of latches, enqueues, and instance locks. The elapsed time required per lock varies by system. Values used in the "Actual Time Required" column of this table are only examples.

### ***Table 7-2 Comparing the Relative Cost of Locks***

| **Class of Lock** | **Actual Time Required** | **Relative Time Required** |
| --- | --- | --- |
| Latches | 1 microsecond | 1 minute |
| Local Enqueues | 1 millisecond | 1000 minutes (16 hours) |
| Instance Locks (or Global Enqueues) | 1/10 second | 100,000 minutes (69 days) |

---