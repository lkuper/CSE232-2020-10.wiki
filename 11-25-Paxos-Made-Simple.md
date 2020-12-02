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
1. The knowledge of the mechanism used to keep the sets disjoint should be known in advance. After the start, it is impossible to communicate the knowledge through faulty systems.
2. Given any two proposal IDs, we need to be able to compare them and see which is "bigger." Therefore, the “less-than” operation must be defined on the proposal IDs. In math terms, the proposal IDs need to be a totally ordered set.

The mechanism itself can be the following:
1. A combination of process id and a local counter.
2. A predefined disjoint range of numbers from the beginning.
3. A number whose first part is the timestamp and the last part is a randomly generated number.



### Q3

*(Lightly edited version of a question contributed by [@ravina-gelda](https://github.com/ravina-gelda))*

Learning a chosen value is an expensive task, as it is proportional to the number of learners, as described in section 2.3:

> Because of message loss, a value could be chosen with no learner ever finding out. The learner could ask the acceptors what proposals they have accepted, but failure of an acceptor could make it impossible to know whether or not a majority had accepted a particular proposal. In that case, learners will find out what value is chosen only when a new proposal is chosen. If a learner needs to know whether a value has been chosen, it can have a proposer issue a proposal, using the algorithm described above.

So, if it's impossible to know if a majority of acceptors have accepted a proposal even in case of a single acceptor failure, the learner has to wait for a new proposal to know about the decision.  What happens if this scenario happens for consecutive instances, and the learner will not have the chosen value for a long time?  In the case of a Paxos-based, strongly-consistent replicated storage system, how would this affect the latency of read and write operations?


#### Discussion summary for Q3

The learner can maintain a timeout that expires periodically and after that, it can either force a decision or query for a previous decision by putting in its own proposal. This would increase the latency of read and write operations because the new proposed value needs to be accepted by the majority of the acceptors again. 

If an acceptor fails, it is assumed that the acceptor stores the last ID and value that it accepted in stable storage. For example, in the case of 3 acceptors, if one fails, then a proposer would require all acceptors to accept the proposal which is harder. Since there could be a delay in accepting the proposal the subsequent operations (of read/write) can get delayed. With a larger system having more acceptors, we can go through multiple instances of failures. The chances of a proposal being accepted can decrease with more failed machines thus increasing latency for subsequent operations. As for learners, if there isn’t a distinguished learner, then the learner depends on the majority of acceptors, and so if there isn’t a majority of acceptors up, then the learners will have to wait to learn about the chosen value.

Until the majority of the acceptors accept the proposal, consensus will never be reached and the algorithm will keep running forever in a “dueling proposers” scenario. Thus, it might not be possible to achieve consensus in a system where the majority of the acceptors have failed. A solution to this could be to either require that consensus be reached with fewer acceptors than the original “majority,” or to have the agents wait for the failed agents to come back. However, with any solution, strong consistency will sometimes be relatively slow for clients.



## Errata

Running list of typos / issues found in the paper:

  * ...

## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
