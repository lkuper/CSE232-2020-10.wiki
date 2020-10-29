# Discussion for: Bowen Alpern and Fred B. Schneider, "Defining Liveness" (_Information Processing Letters_, 1985)

## Discussion questions

### Q0 (warm-up)

Rewrite the abstract of the paper to get rid of the passive voice! :)

#### Discussion summary for Q0

### Q1

A couple of weeks ago, we read Lamport's "Time, Clocks, and the Ordering of Events in a Distributed System", which specifies the following three properties that an algorithm solving the distributed mutual exclusion problem should satisfy:

> (I) A process which has been granted the resource must release it before it can be granted to another process. (II) Different requests for the resource must be granted in the order in which they are made. (III) If every process which is granted the resource eventually releases it, then every request is eventually granted.

For each of these properties, is it a safety property, a liveness property, or a combination of the two?  Explain your group's reasoning.

#### Discussion summary for Q1

### Q2

The paper mentions that the definition of liveness is not closed under intersection.  This means that, given two liveness properties, their intersection is not necessarily a liveness property.  Can you think of an example of a property that is the intersection of two liveness properties, but not itself a liveness property?  (Scroll to the bottom of this page for a hint.)

#### Discussion summary for Q2

### Q3

What are some safety and liveness properties that are true of executions of the Chandy-Lamport algorithm?

#### Discussion summary for Q3

## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...


&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

Hint for Q2: Think of properties that have an empty intersection.  (The empty set of executions is a liveness property!)
