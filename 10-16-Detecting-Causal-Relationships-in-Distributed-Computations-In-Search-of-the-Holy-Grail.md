# Discussion for: Reinhard Schwarz and Friedemann Mattern, "Detecting Causal Relationships in Distributed Computations: In Search of the Holy Grail" (_Distributed Computing_, 1994)

## Discussion questions

### Q1

In Figure 1 of the paper, what is the causal history of event `e_33`?  What events are concurrent with `e_33`? What events does `e_33` causally precede?

#### Discussion summary for Q1
The causal history of 'e_33' would be 'e_31' (0,0,1), 'e_32' (0,0,2). All other events were concurrent with 'e_33'; therefore, the other events do not causally precede 'e_33'. 

### Q2

Section 1.2 of the paper says: 

> the notion of consistency in distributed systems is basically an issue of correctly reflecting causality.

Here, Schwarz and Mattern are using the word "consistency" to refer to the notion of _consistent global snapshots_, which we will study in weeks 3/4.  Unfortunately, "consistency" is a very overloaded term in distributed systems.  I can think of at least three or four ways in which the word "consistency" is used, and not all of them have to do with causality.

With your group, brainstorm ways in which you've heard the term "consistency" used in discussions of distributed systems, and what it means in those contexts (or, if you're not sure, what you *think* it  might mean).  Afterward, as a group, we'll try to sort out and nail down all of these distinct meanings.

#### Discussion summary for Q2
Types of Consistency our groups found:
1.Strong Consistency and Weak Consistency
2.Causal Consistency and FIFO Consistency(Safety Properties)
3.Eventual Consistency(Liveness Property)
4.Consistent Global Snapshots
5.ACID (C in ACID)
6.Consistent Hashing:Rebalancing consistent replica sets


### Q3

*(Contributed by [@abhay3010](https://github.com/abhay3010))*

The paper mentions, "In distributed protocols, the relaxation of unnecessary synchronization constraints may permit a higher degree of concurrency; a minimum requirement for synchronization is that the causal order of events is respected." The paper goes on to elaborate that communication protocols that enforce causal order use this idea. Under what conditions does enforcing this minimum requirement (of respecting causal order) allow us to exploit a higher degree of concurrency? Also, under what circumstances is the enforcement of this minimum requirement not sufficient, and further synchronization constraints are required?

#### Discussion summary for Q3
We believe that you only enforce strict causal ordering if a certain execution order for the events under consideration is required for correct result of the program. In terms of exploiting concurrency, instead of having a single node work on a task and then go onto another task, if the two tasks are unrelated (concurrent), then it’s more efficient at the system level to distribute that work over the two nodes. An example of where causal order for execution is not sufficient is where a resource with only a single possible user is required by two processes that otherwise could execute concurrently (i.e. bank account withdrawals by two different processes).
## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...


