# Discussion for Felix C. Gärtner, "Fundamentals of Fault-Tolerant Distributed Computing in Asynchronous Environments" (ACM _Computing Surveys_, 1999)

## Discussion questions

### Q1

*(Contributed by [@ap9272](https://github.com/ap9272)*

In section 5.3 of the paper, Gärtner writes, "In practical fault-tolerant systems, redundancy in space is very widespread. It is normally achieved by supplying a component more than once."  Is data replication in modern distributed database systems (MongoDB, HBase, etc.) a form of space redundancy?  Do these systems also make use of time redundancy?

### Discussion summary for Q1

The paper defines the ideas of redundancy in space and redundancy in time in the context of a state machine. A program is redundant in space if there are states that are never reached when no faults occur. Similarly, a program is said to be redundant in time if there are transitions that never happen when there are no faults. 
Another way of looking at redundancy in space is where there exist copies of the same data. Similarly, redundancy in time can be seen as scenarios where copies of messages are needed. With this view in mind, database systems like MongoDB use replication in space since they make copies of the same data. Similarly, they perform retries, which involves making copies of the same message, thus it is safe to say that such systems use redundancy in time. 


### Q2

In section 4 of the paper, Gärtner explains that in _nonmasking_ fault tolerance, safety properties may be violated but at least liveness properties hold.  (Contrast with masking fault tolerance, in which both safety and liveness hold, and fail-safe fault tolerance, in which only safety holds.)  Gärtner calls nonmasking fault tolerance an "ugly duckling" and writes that "application scenarios for this type of fault tolerance are not readily visible".

Suppose that masking fault tolerance is infeasible or impossible, and so nonmasking and fail-safe are the only options.  What are some situations in which you would opt for nonmasking fault tolerance instead of fail-safe?  What are some situations in which you definitely _wouldn't_ opt for nonmasking fault tolerance?

### Discussion summary for Q2

Non-masking fault tolerance guarantees liveness but not safety. Thus, any system that prioritizes liveness over safety will opt for nonmasking over fail-safe fault tolerance. "Compromise on having the right data but the system has to be up at all times." is one of the key points for non-masking. An example of such a system is one that needs to be always available and send responses and is sometimes okay if the responses might be a bit stale. 

Fail-safe tolerance ensures safety but not liveness.  In systems where safety is more important such as missile systems, banking and health applications, it is important to opt for fail-safe fault tolerance.



### Q3

Section 7.2 of the paper discusses how it can be difficult to determine whether a global predicate holds in a distributed system. Gärtner writes, "In fact, settings can easily be constructed in which two nodes observe the same computation but arrive at different decisions on whether a global predicate held or not."  Can you come up with such an example?  (If your group has trouble constructing an example on your own, you could try looking at the two papers Gärtner cites to support this point.)
	
### Discussion summary for Q3

Global predicates are predicates that apply to the global configuration of a distributed system. Thus, detecting whether a global predicate holds, requires access to the global configuration of the system. However, due to timing and delivery related challenges in distributed systems, it is possible for two different processes to observe the same computation and arrive at different conclusions for the same computation. Let us elaborate on this example with the example of deadlock detection. Consider the scenario as follows:
We have a distributed system with three processes, P1, P2, P3.  The order of requests and responses made by these processes is shown in Figure 1. 

![Figure 1](https://github.com/lkuper/CSE232-2020-10/blob/master/assets/images/fault_toleranat_abhay.jpg)

Figure 1: Example of messages and responses between the processes P1, P2, and P3. 

Let us assume that there are two observers, O1 and O2 trying to independently detect whether P1, P2, and P3 are deadlocked. They do so by asking each process if they are waiting on a process for a response. Let us assume that both O1 and O2 ask P2 for its local state after event e2 and P3 after event e7. Thus, both processes will conclude that P2 is waiting for a response from P1, and P3 is waiting for a response from P2. Let's assume that O1 receives the state of P1 after e4 and O2 receive the state of P1 after e8. Thus, O1 will incorrectly conclude that the system is deadlocked while O2 will not. Thus, two observers observe the same computation but arrive at different conclusions about a global predicate, here whether the processes P1, P2, P3 are deadlocked. 

An observation here is that a snapshot algorithm, (like the Chandy Lamport snapshot algorithm discussed in class), that tracks the state of processes as well as in flight messages, can help us reason about global predicates better. However, this holds only if the predicate evaluates a stable property. In scenarios where the property is not stable, it might no longer hold after the snapshot is taken, and before the predicate evaluation, thus making this approach infeasible.  




	
## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...

