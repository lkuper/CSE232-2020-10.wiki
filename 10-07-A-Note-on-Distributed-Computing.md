# Discussion for: Jim Waldo et al., "A Note on Distributed Computing" (1994)

## Discussion questions

(Note from Lindsey: Unless everyone in your group happens to have previously read the Saltzer et al. paper linked below, your group may find it useful to spend 5-7 minutes of your time (managers can set a timer) all individually skimming the paper before discussing Q3.)

### Q1

*(Based on questions and comments from several students)*

Section 4.3 of the paper discusses how unifying local and remote computing would involve either treating all objects as if they are local, or treating all objects as if they are remote.  The paper considers both possibilities, and rejects both.  On the one hand, treating all objects as if they are local is a no-go because it "essentially requires ignoring the extra failure modes of distributed computing", while on the other hand, treating all objects as if they are remote is deemed undesirable because it "makes local computing as complex as distributed computing".

The term "microservices" has emerged as a way to refer to a particular approach to designing software systems in which small, independently deployable services communicate over a network, via well-defined published interfaces.  (Actually, "microservices" can mean [many things](https://martinfowler.com/articles/microservices.html), but this definition will do for now.)  Do you think that the microservices approach suffers from the problem of "making local computing as complex as distributed computing" that the paper warned of in 1994?  If so, are there advantages of the microservices approach that offset this added complexity?

#### Discussion summary for Q1
As long as the interface is good enough, the microservice architecture paradigm allows local computing to remain relatively simple, and allows architecture engineers to abstract the problems of distributed systems away behind an interface.


### Q2

Elsewhere in section 4.3, when discussing the need for distributed applications to handle concurrent invocations of operations, Waldo et al. write, "One might argue that a multi-threaded application needs to deal with these same issues. However, there is a subtle difference. In a multi-threaded application, there is no real source of indeterminacy of invocations of operations.  The application programmer has complete control over invocation order when desired. A distributed system by its nature introduces truly asynchronous operation invocations."

Based on your experience and intuition, how would you characterize the differences between shared-memory multi-threaded programming and distributed programming?  Do you agree with Waldo et al. that "there is no real source of indeterminacy" in single-machine, shared-memory multi-threaded programming, and that it is possible for the programmer to have "complete control over invocation order when desired"?  (Let's assume that "indeterminacy" is a synonym for "nondeterminism", and that the kind of nondeterminism we are talking about is _schedule nondeterminism_, that is, nondeterminism in the order in which operations are executed, as opposed to other kinds of nondeterminism, for instance, the intentional nondeterminism of a random number generator.)

#### Discussion summary for Q2
We disagree with Waldo, and there are some sources of indeterminacy in a single machine, such as thread scheduling within a process, and the kernel. The sources of indeterminacy in a distributed system are more complex and virtually unavoidable, such as latency and partial failure.  

### Q3

*(Contributed by [@andavid0](https://github.com/andavid0))*
	
In the paper titled [“End-To-End Arguments in System Design” by Saltzer et al.](https://web.mit.edu/Saltzer/www/publications/endtoend/endtoend.pdf), the authors articulate a design principle, called the end-to-end argument, that led to the success of today’s Internet. This principle asserts that application-specific functionalities should be implemented in the end nodes of the network (e.g., computers, web servers, smartphones) instead of inside the network, such as in gateways or routers. For example, according to this principle, network features such as reliability, security using encryption, duplicate message suppression, etc., should be handled by the application at the end node, not the network itself. In “A Note on Distributed Computing,” the authors argue that systems-level and application-level programmers should be aware of the differences between local and remote access and must not rely on the implementation of the underlying mechanism to resolve mistakes and implement robustness. Rather, application programmers should change the way they think about programming and understand when they should use local or remote objects. Do the arguments in Jim Waldo’s paper agree with the end-to-end principle? Are there ways in which they differ?

#### Discussion summary for Q3

The assenting argument: The E2E principle says network features should be handled by the application, in the same way Waldo says that the differences between local and remote objects should be made aware to the application programmer. The consideration of local versus remote computing makes the majority of the work be done inherently at the ends of the network, which means that Waldo agrees with the principle.
The dissenting argument: A point of disagreement between the two arguments can be that Waldo leaves it to application programmers to decide when to use remote or local objects rather than mandating everything to be implemented at the node level.


## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
