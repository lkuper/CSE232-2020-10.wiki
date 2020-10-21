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
Consistency can mean different things when placed in a different context. It usually means nodes in a distributed system holding the same data. Consistency can also mean when every process is running the same code.  

One of the many differentiating factors while choosing which consistency model to use also depends on whether the use case demands the system to be safety/liveness  
1.Safety Property: A safety property states that something bad will never happen.  
2.Livesness Property: A liveness property states that something good will eventually happen.  


Some  of the popular contexts where this word is used are given below :  

1.Consistency of replicas/nodes: Algorithms for how replicas must agree/disagree across replicas/nodes  

  a. Strong consistency(safety property): The request is guaranteed to return the most recently written value. For the client there should be a notion of 1 copy irrespective of the number of replicas .    

  b. FIFO consistency(safety property): FIFO delivery is needed for this where writes by a single process must be seen in the order in which they are issued. FIFO delivery is subsumed by FIFO consistency.   

  c. Causal Consistency(liveness property): Causal delivery is needed where causally related events must appear in the same order. Causal delivery is subsumed by Causal consistency.   

  d. Eventual Consistency(liveness property) : This model states that when updates stop arriving, replicas will eventually hold the same data.   
	 
2.Consistent Global Snapshots  
Snapshots allow the user to get a global view of the state of the system at a particular point in time.If an event A is caused by event B  and if event B appears in the snapshot,then the cause (i.e event A) must also be in the snapshot.In the context of the paper, the author means using snapshots when they talk about consistency.  


3.ACID -C in ACID stands for Consistency which is a notion from the database world.It is related to the internal application-specific notion of correctness where the state of the database must be legal at all times.  

4.Consistent Hashing: When we partition data, we must decide which data goes where.This algorithm is an approach to the data partitioning problem where the rebalancing  of data when nodes arrive/leave the system  is very efficient  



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


