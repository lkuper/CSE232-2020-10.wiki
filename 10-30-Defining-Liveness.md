# Discussion for: Bowen Alpern and Fred B. Schneider, "Defining Liveness" (_Information Processing Letters_, 1985)

## Discussion questions

### Q0 (warm-up)

Rewrite the abstract of the paper to get rid of the passive voice! :)

#### Discussion summary for Q0
We propose a formal definition for liveness properties. We argue that this definition captures the intuition that liveness properties stipulate that 'something good' eventually happens during execution. We give a topological characterization of safety and liveness. We show that every property is the intersection of a safety property and a liveness property. 

### Q1

Translate the formal definitions of safety and liveness in the paper into English.  For example, the definition of safety might begin:

"P is a safety property if and only if, for all infinite executions sigma, sigma not satisfying P implies that..."

#### Discussion summary for Q1
For the definition of a safety property, translated to English: “P is a safety property if and only if for every execution sigma, if sigma does not satisfy the property P, then there exists some discrete point i in the partial execution sigma sub i, when followed by any execution beta, that does not satisfy the property P.”

For the definition of a liveness property, translated to English: “P is a liveness property if and only if for every partial execution alpha, there exists an execution beta following alpha that satisfies the property P.” 


### Q2

A footnote in the paper mentions that the definition of liveness is not closed under intersection (and that Plotkin is "unhappy" about this fact!).  This means that, given two liveness properties, their intersection is not necessarily a liveness property.

Can you think of an example of a property that is the intersection of two liveness properties, but not itself a liveness property?  (Scroll to the bottom of this page for a hint about one kind of answer.)

#### Discussion summary for Q2

An example that was proposed by two groups in the discussion considers two intersecting liveness properties:

 1) Every request gets a response from the server. 
 2) The server eventually terminates.

Which would not have an empty intersection, since it would have to include every execution with "no requests", but "no requests" is a safety property. The above can then instead be used as an example of liveness not being closed under intersection. Lindsey presented a simple example for intersecting liveness properties:

 1) Eventually every process sets x to 0.
 2) Eventually every process sets x to 1.

If we take the intersection of 1) and 2), both liveness properties can not be true at the same time. A generalization of intersecting  liveness properties that itself is not a liveness property then arises: 

 1) After condition C, liveness property P.
 2) After condition C, liveness property Q.

Where P and Q themselves are non-intersecting. The intersection of 1) and 2) yields all executions where C does not hold, which is similar to a safety property. 


### Q3

A couple of weeks ago, we read Lamport's "Time, Clocks, and the Ordering of Events in a Distributed System", which specifies the following three properties that should hold for a program that solves the distributed mutual exclusion problem:

> (I) A process which has been granted the resource must release it before it can be granted to another process. (II) Different requests for the resource must be granted in the order in which they are made. (III) If every process which is granted the resource eventually releases it, then every request is eventually granted.

For each of these properties, is it a safety property, a liveness property, or a combination of the two?  Explain your group's reasoning.

#### Discussion summary for Q3

For (1), we concluded that it is the combination of a safety and liveness property, because the process which acquired the resource may choose not to release the resource at all, similar to entering a deadlock situation, or the process can “eventually” release the resource. For (2), we concluded that it is a safety property since it follows FIFO where requests are granted in the order in which they are made, and it prevents “something bad” from happening since requests are granted in the proper order. For (3), we concluded that it is a liveness property because there is an eventual guarantee that something good will happen since it eventually releases the resource, or from the paper, it is a "leads-to" property. The reason we decided that 3) does not seem to be a safety property is that we assume that the precondition that every process releases the resource it holds eventually is true.    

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

Hint for Q2: Think of properties that would have an empty intersection.  (The empty set of executions is a liveness property!)
