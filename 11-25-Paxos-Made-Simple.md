# Discussion for: Leslie Lamport, "Paxos Made Simple" (2001)

## Discussion questions

### Q1

*(Contributed by [@maxwellrbradley](https://github.com/maxwellrbradley))*

Skim through [the original Paxos paper](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) (note from Lindsey: don't spend more than a couple of minutes doing this).  Why do you think this paper was received as so hard to understand that it warranted a simpler rewrite?

#### Discussion summary for Q1

The original paper starts (and continues through) by referencing Greek examples, which can become very confusing. Many of the names in the story are actually Greek. The abstract doesn’t offer any insight into distributed systems-related terminology. The paper opens with a somewhat confusing background about a Greek island that doesn’t have too much to do with the Paxos algorithm. There are also no diagrams included that could explain the problem further. This writing method is drastically different from most research papers that get directly into the abstract and the paper’s content and conclude with a summary. The idea behind this was probably to relate distributed systems concepts to a real-world example, but it seems that the algorithm got lost in the complexity of the example.


### Q2

*(Contributed by [@esmaeil-mirvakili](https://github.com/esmaeil-mirvakili) (although a few other people asked similar questions))*

How can distributed processes choose a unique number for every proposal? The paper says "Different proposers choose their numbers from disjoint sets of numbers, so two different proposers never issue a proposal with the same number", but the paper does not explain how these disjoint sets of numbers are defined.

#### Discussion summary for Q2

The mechanism used to assign a unique number for every proposal has two requirements:
1. The knowledge of disjoint sets should be known in advance. After the start, it is impossible to communicate the knowledge through faulty systems.
2. Proposal IDs don't have to be numbers, but they must be a “less than” operation (they must have total order).

The mechanism itself can be the following:
1. We can assign each node a unique prime number, and then the proposer can choose multiples of that prime number so that none of the proposed numbers 
are the same.
2. We can use the combination of process id and a local counter.
3. We can use a predefined disjoint range of numbers from the beginning.
4. We can use a number whose first part is the timestamp and the last part is a randomly generated number.


### Q3

*(Lightly edited version of a question contributed by [@ravina-gelda](https://github.com/ravina-gelda))*

Learning a chosen value is an expensive task, as it is proportional to the number of learners, as described in section 2.3:

> Because of message loss, a value could be chosen with no learner ever finding out. The learner could ask the acceptors what proposals they have accepted, but failure of an acceptor could make it impossible to know whether or not a majority had accepted a particular proposal. In that case, learners will find out what value is chosen only when a new proposal is chosen. If a learner needs to know whether a value has been chosen, it can have a proposer issue a proposal, using the algorithm described above.

So, if it's impossible to know if a majority of acceptors have accepted a proposal even in case of a single acceptor failure, the learner has to wait for a new proposal to know about the decision.  What happens if this scenario happens for consecutive instances, and the learner will not have the chosen value for a long time?  In the case of a Paxos-based, strongly-consistent replicated storage system, how would this affect the latency of read and write operations?


#### Discussion summary for Q3

If the learner fails to learn a decision, it can ask the proposer to issue a new proposal, and if the learner keeps failing, it must repeat the same thing. This would increase the latency because the majority has not accepted the value, so the proposer has to propose a new value again if the learner continues to fail. However, the probability of one particular process determining the majority of the processes should not be that high, so reading and writing latency should not be affected that much, hopefully.


According to the paper: “Agents operate at arbitrary speed, may fail by stopping, and may restart. Since all agents may fail after a value is chosen and then restart, a solution is impossible unless some information can be remembered by an agent that has failed and restarted.”

If a machine fails, it is assumed that the acceptor stores the last ID and value that it accepted in stable storage. In the case of 3 acceptors, if one fails, then a proposer’s proposal can’t get accepted by a majority of the acceptors. In this case, the latency of read and write operations would increase. We can go through multiple instances of failures until the proposer has enough acceptors, with each instance of failure increasing latency. As for learners, if there isn’t a distinguished learner, then the learner depends on the majority of acceptors, and so if there isn’t a majority of acceptors up, then the learners will have to wait to learn about the chosen value. 

Until consensus is reached, the algorithm cannot proceed, and for the algorithm to proceed, a majority is needed. It is harder to achieve a majority with failed systems. So either the majority is reached with fewer agents, or the agents have to wait for the failed agents to come back.


## Errata

Running list of typos / issues found in the paper:

  * ...

## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
