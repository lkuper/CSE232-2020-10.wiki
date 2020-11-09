# Discussion for: Felix C. Gärtner, "Fundamentals of Fault-Tolerant Distributed Computing in Asynchronous Environments" (ACM _Computing Surveys_, 1999)

## Discussion questions

### Q1

*(Contributed by [@ap9272](https://github.com/ap9272)*

In section 5.3 of the paper, Gärtner writes, "In practical fault-tolerant systems, redundancy in space is very widespread. It is normally achieved by supplying a component more than once."  Is data replication in modern distributed database systems (MongoDB, HBase, etc.) a form of space redundancy?  Do these systems also make use of time redundancy?

### Discussion summary for Q1

### Q2

In section 4 of the paper, Gärtner explains that in _nonmasking_ fault tolerance, safety properties may be violated but at least liveness properties hold.  (Contrast with masking fault tolerance, in which both safety and liveness hold, and fail-safe fault tolerance, in which only safety holds.)  Gärtner calls nonmasking fault tolerance an "ugly duckling" and writes that "application scenarios for this type of fault tolerance are not readily visible".

Suppose that masking fault tolerance is infeasible or impossible, and so nonmasking and fail-safe are the only options.  What are some situations in which you would opt for nonmasking fault tolerance instead of fail-safe?  What are some situations in which you definitely _wouldn't_ opt for nonmasking fault tolerance?

### Discussion summary for Q2

### Q3

Section 7.2 of the paper discusses how it can be difficult to determine whether a global predicate holds in a distributed system. Gärtner writes, "In fact, settings can easily be constructed in which two nodes observe the same computation but arrive at different decisions on whether a global predicate held or not."  Can you come up with such an example?  (If your group has trouble constructing an example on your own, you could try looking at the two papers Gärtner cites to support this point.)
	
### Discussion summary for Q3
	
## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...

