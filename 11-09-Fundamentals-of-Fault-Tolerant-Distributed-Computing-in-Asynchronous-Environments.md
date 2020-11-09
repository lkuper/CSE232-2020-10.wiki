# Discussion for: Felix C. Gärtner, "Fundamentals of Fault-Tolerant Distributed Computing in Asynchronous Environments" (ACM _Computing Surveys_, 1999)

## Discussion questions

### Q1

*(Contributed by [@ap9272](https://github.com/ap9272)*

In section 5.3 of the paper, Gärtner writes, "In practical fault-tolerant systems, redundancy in space is very widespread. It is normally achieved by supplying a component more than once."  Is data replication in modern distributed database systems (MongoDB, HBase, etc.) a form of space redundancy?  Do these systems also make use of time redundancy?

### Discussion summary for Q1

The paper defines the ideas of redundancy in space and redundancy in time  in the context of a state machine. A program is redundant in space if there are states that are never reached when no faults occur. Similarly, a program is said to be redundant in time if there are transitions that never happen when there are no faults. 
Another way of looking at redundancy in space is where there exists copies of the same data. Similarly, redundancy in time can be seen as scenarios where copies of messages are needed. With this view in mind, database systems like MongoDB use replication in space since they make copies of the same data. Similarly, they perform retries, which involves making copies of the same message, thus it is safe to say that such systems use redundancy in time. 


### Q2

In section 4 of the paper, Gärtner explains that in _nonmasking_ fault tolerance, safety properties may be violated but at least liveness properties hold.  (Contrast with masking fault tolerance, in which both safety and liveness hold, and fail-safe fault tolerance, in which only safety holds.)  Gärtner calls nonmasking fault tolerance an "ugly duckling" and writes that "application scenarios for this type of fault tolerance are not readily visible".

Suppose that masking fault tolerance is infeasible or impossible, and so nonmasking and fail-safe are the only options.  What are some situations in which you would opt for nonmasking fault tolerance instead of fail-safe?  What are some situations in which you definitely _wouldn't_ opt for nonmasking fault tolerance?

### Discussion summary for Q2

Non-masking fault tolerance guarantees liveness but not safety. Thus, any system that prioritizes liveness over safety will opt for nonmasking over fail-safe fault tolerance.  An example of such a system is one that needs to be always available and send responses and is sometimes okay if the responses might be a bit stale. 

Some examples that were discussed :  
UDP does not ensure reliable data delivery, it only makes sure that each process receives its own messages. In a simple file transfer, it is often better to send whatever is possible than to stop sending completely in order to preserve some safety property. 

Fail-safe tolerance ensures safety but not liveness.  In systems where safety is more important such as missile systems, banking and health applications, it is important to opt for fail-safe fault tolerance.



### Q3

Section 7.2 of the paper discusses how it can be difficult to determine whether a global predicate holds in a distributed system. Gärtner writes, "In fact, settings can easily be constructed in which two nodes observe the same computation but arrive at different decisions on whether a global predicate held or not."  Can you come up with such an example?  (If your group has trouble constructing an example on your own, you could try looking at the two papers Gärtner cites to support this point.)
	
### Discussion summary for Q3

Global predicates are predicates that apply to the global configuration of a distributed system. In distributed systems, uncertainties like communication delays and different speed of computations, can cause two processes to have different results, although they observed the same computation. Although consistent cuts could be made by the different processes, they could be in different moments which could cause this difference in determining the global predicate. 

A list of examples follow from here:
Example 1: When non idempotent messages are sent, such as x +1. If node 1 thinks x = 5, but node 2 thinks x = 6, then after x+1 computation, the two nodes may have different x values. This would result in arriving at different decisions on whether a global predicate was held or not. 
Example 2: In deadlock detection, two processes p1 and p2, are deadlock detectors. P1 and p2 ping other processes to see if there is a deadlock. P1 and p2 can get a different answer from different processes depending on the time they send the ping request. As a result, p1 and p2 might have different results.


	
## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...

