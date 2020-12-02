# Discussion for: Tushar Chandra, Robert Griesemer, and Joshua Redstone, “Paxos Made Live: An Engineering Perspective” (invited talk, PODC 2007)

## Discussion questions

### Q1

*(Contributed by [@versey-sherry](https://github.com/versey-sherry))*

In section 4, the authors use slightly different terminology from "Paxos Made Simple" to overview the Paxos algorithm. How can we map these concepts to the terminology in "Paxos Made Simple"?

#### Discussion summary for Q1

### Q2

*(Contributed by [@git-ram](https://github.com/git-ram))*

The paper mentions at the end of section 5.2 that changing masters in networks with poor connectivity is undesirable and boosting sequence numbers with the “right” frequency should help avoid this. How exactly does a master prevent the cycle of changes of masters, using boosting?

#### Discussion summary for Q2

### Q3

*(Inspired by a question asked by [@cluelessbasu](https://github.com/cluelessbasu))*

Section 6.2 of the paper describes a "database consistency check" and various "inconsistency incidents" that have occurred.  Since Paxos supposedly provides strongly consistent replication, what's going on here?

#### Discussion summary for Q3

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

