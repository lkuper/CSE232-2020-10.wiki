# Discussion for: Leslie Lamport, "Paxos Made Simple" (2001)

## Discussion questions

### Q1

*(Contributed by [@maxwellrbradley](https://github.com/maxwellrbradley))*

Skim through [the original Paxos paper](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) (note from Lindsey: don't spend more than a couple of minutes doing this).  Why do you think this paper was received as so hard to understand that it warranted a simpler rewrite?

#### Discussion summary for Q1

### Q2

*(Contributed by [@esmaeil-mirvakili](https://github.com/esmaeil-mirvakili) (although a few other people asked similar questions))*

How can distributed processes choose a unique number for every proposal? The paper says "Different proposers choose their numbers from disjoint sets of numbers, so two different proposers never issue a proposal with the same number", but the paper does not explain how these disjoint sets of numbers are defined.

#### Discussion summary for Q2

### Q3

#### Discussion summary for Q3

*(Lightly edited version of a question contributed by [@ravina-gelda](https://github.com/ravina-gelda))*

Learning a chosen value is an expensive task, as it is proportional to the number of learners, as described in section 2.3:

> Because of message loss, a value could be chosen with no learner ever finding out. The learner could ask the acceptors what proposals they have accepted, but failure of an acceptor could make it impossible to know whether or not a majority had accepted a particular proposal. In that case, learners will find out what value is chosen only when a new proposal is chosen. If a learner needs to know whether a value has been chosen, it can have a proposer issue a proposal, using the algorithm described above.

So, if it's impossible to know if a majority of acceptors have accepted a proposal even in case of a single acceptor failure, the learner has to wait for a new proposal to know about the decision.  What happens if this scenario happens for consecutive instances, and the learner will not have the chosen value for a long time?  In the case of a Paxos-based, strongly-consistent replicated storage system, how would this affect the latency of read and write operations?

## Errata

Running list of typos / issues found in the paper:

  * ...

## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
