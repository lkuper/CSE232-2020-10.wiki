# Discussion for: Tushar Chandra, Robert Griesemer, and Joshua Redstone, “Paxos Made Live: An Engineering Perspective” (invited talk, PODC 2007)

## Discussion questions

### Q1

*(Contributed by [@versey-sherry](https://github.com/versey-sherry))*

In section 4, the authors use slightly different terminology from "Paxos Made Simple" to overview the Paxos algorithm. How can we map these concepts to the terminology in "Paxos Made Simple"?

#### Discussion summary for Q1

The “Paxos Made Live” paper essentially documents converting the algorithm from “Paxos Made Simple” paper into production-ready code. Consequently, the two papers cover a lot of the same material but use slightly different terminology to talk about the same concepts. Here is a mapping of some of the terms from the Paxos Made Simple paper, with their counterparts in the Paxos made Live paper.  :



| Paxos Made Simple | Paxos Made Live    |
| ----------------- | -------------------|
| Proposer          | Coordinator/Leader |
| Proposal Number   | Sequence Number    |
| Prepare Message   | Propose            |
| Accepted Message  | Acknowledge/Commit |


### Q2

*(Contributed by [@git-ram](https://github.com/git-ram))*

The paper mentions at the end of section 5.2 that changing masters in networks with poor connectivity is undesirable and boosting sequence numbers with the “right” frequency should help avoid this. How exactly does a master prevent the cycle of changes of masters, using boosting?

#### Discussion summary for Q2

Once the master gets disconnected, a new master is selected who chooses a sequence number. Boosting essentially means that instead of choosing any number the new master can choose a number higher than the old master's sequence number. This increase in the sequence number prevents the old master from taking charge again. Therefore, the cycle of master changing should happen less frequently. The “right” frequency of boosting matters since the master is essentially increasing their lead by each increment to its sequence number. The fact that we choose sequence numbers to be the smallest valid number possible allows the boosting tactic to work because it’s less likely that the lead by a competing potential master will be much larger.


### Q3

*(Inspired by a question asked by [@cluelessbasu](https://github.com/cluelessbasu))*

Section 6.2 of the paper describes a "database consistency check" and various "inconsistency incidents" that have occurred.  Since Paxos supposedly provides strongly consistent replication, what's going on here?

#### Discussion summary for Q3

Paxos guarantees strong consistency and it means that the data viewed after an update is consistent across all replicas.
In the “Paxos Made Live” paper, the three major reported faults were due to : 
* Operator error 
* Memory issues 
* Hardware failures

These are examples of Byzantine faults, which were simply not accounted for in the original “Paxos Made Simple” paper. 
Although the Paxos algorithm tolerates issues such as process failure, when we implement this algorithm in production-ready systems (similar to Google‘s experience in the “Paxos Made Live” paper), Byzantine faults like disk corruption, etc. also occur which must be tackled or accounted for.


### Q4

*(Inspired by questions asked by [@katelynstone13](https://github.com/katelynstone13) and several others)*

Section 6.1 of the paper describes how, rather than implementing the Paxos algorithm directly in C++, the authors used their own, homegrown state machine specification language that compiles to C++.  What do you think the pros and cons of this approach are?  The authors give anecdotal evidence in support of their approach; do you find their evidence convincing?

#### Discussion summary for Q4

We believe there is a tradeoff between ease of development and change management vs potential failure points by added complexity for the approach taken by the authors. The following table compares some of the pros and cons of the DSL approach.


|Pros|Cons|
|--------------------------------------------|--------------------------------------------|
|Concise and Modular :- The code written in the DSL will be smaller, thus easier to understand.| Introduces more possibilities for errors, as errors in the implementation might be due to the custom code.|
|Easier to debug and make changes :- The algorithm in the DSL can be changed quickly because the nuts and bolts have been abstracted by the compiler.| Coming up with a whole new language and its compiler might be more difficult than dealing with a well established language such as C++.|
|Reusable for other projects, for example using a simple API to simulate Paxos.|Gives more flexibility to developers to include specific use cases. However this also means additional hardware requirements for the developers to build and maintain.|


Their reason, at least for this paper, seems convincing enough as they were able to make changes to their group membership algorithm within an hour and modify test cases within three days as well. But, there might be better optimizations which might have worked as developing a new compiler has its own tradeoffs. 

## Errata

Running list of typos / issues found in the paper:

  * ...

## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...

