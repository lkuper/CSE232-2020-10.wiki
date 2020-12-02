# Discussion for: Tushar Chandra, Robert Griesemer, and Joshua Redstone, “Paxos Made Live: An Engineering Perspective” (invited talk, PODC 2007)

## Discussion questions

### Q1

*(Contributed by [@versey-sherry](https://github.com/versey-sherry))*

In section 4, the authors use slightly different terminology from "Paxos Made Simple" to overview the Paxos algorithm. How can we map these concepts to the terminology in "Paxos Made Simple"?

#### Discussion summary for Q1

We noticed the following differences in the terminology in both the papers, and the following table shows a mapping between the counterparts in the two papers:

| Paxos Made Simple | Paxos Made Live    |
| ----------------- | -------------------|
| Proposer          | Coordinator/Leader |
| Proposal Number   | Sequence Number    |
| Prepare Message   | Propose            |
| Accepted Message  | Acknowledge/Commit |
| Proposal Number   | Sequence Number    |


### Q2

*(Contributed by [@git-ram](https://github.com/git-ram))*

The paper mentions at the end of section 5.2 that changing masters in networks with poor connectivity is undesirable and boosting sequence numbers with the “right” frequency should help avoid this. How exactly does a master prevent the cycle of changes of masters, using boosting?

#### Discussion summary for Q2

Once the master gets disconnected then a new master is selected which keeps the sequence number fixed until the old master comes back online, and at that point the old master can increase the sequence number again and become the master again. However, if the new master uses boosting every once in a while, it can increase the sequence number which prevents the old master from taking charge again. Therefore, the cycle of master changing should happen less frequently. The fact that we choose sequence numbers to be the smallest valid number possible allows the boosting tactic to work because it’s less likely that the lead by a competing potential master will be much larger.


### Q3

*(Inspired by a question asked by [@cluelessbasu](https://github.com/cluelessbasu))*

Section 6.2 of the paper describes a "database consistency check" and various "inconsistency incidents" that have occurred.  Since Paxos supposedly provides strongly consistent replication, what's going on here?

#### Discussion summary for Q3

Paxos guarantees strong consistency and it means that the data viewed after an update is consistent across all replicas
Read  should  return  the  most  recent  write.
Consequent  reads should return the same value,  until the next  write
However, we must take care of the fact that Paxos does not handle byzantine faults, which comprise one of the largest classes of faults. The three major reported faults were due to : 
Operator error 
Memory issues and hardware failures 
These faults were simply not accounted for in Paxos fault model. Data consistency issues in their experiment mostly happened due to external causes and not the algorithm itself. The Paxos algorithm tolerates certain kinds of faults such as process failure, however when we implement algorithms like this in production ready systems,byzantine faults like disk corruption, etc also occur which must be tackled or accounted for.

### Q4

*(Inspired by questions asked by [@katelynstone13](https://github.com/katelynstone13) and several others)*

Section 6.1 of the paper describes how, rather than implementing the Paxos algorithm directly in C++, the authors used their own, homegrown state machine specification language that compiles to C++.  What do you think the pros and cons of this approach are?  The authors give anecdotal evidence in support of their approach; do you find their evidence convincing?

#### Discussion summary for Q4

## Errata

Running list of typos / issues found in the paper:

  * ...

## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...

