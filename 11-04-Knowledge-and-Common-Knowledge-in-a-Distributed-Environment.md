# Discussion for: Joseph Y. Halpern and Yoram Moses, "Knowledge and Common Knowledge in a Distributed Environment" (JACM, 1990)

## Discussion questions

### Q1

In the "muddy children" problem in this paper, when the father arrives and says, "At least one of you has mud on your head", this provides new useful information to the children, even though they all already knew that at least one of them has mud on their head!  How can this be?  What is another situation (in distributed systems or in real life) where a participant in the system can gain new knowledge by being told a fact they already know?

### Discussion Summary for Q1

The role of the father is letting everyone know that everyone knows that everyone knows that...(keeps repeating), which elevates the state of knowledge to common knowledge, where everyone in the system knows that everyone else in the system knows that everyone knows...(keeps repeating) the relevant information.

In terms of the paper, this goes from a state of “several someones” in the system set (children) knowing to a state of common knowledge, where everyone in the system set knows that everyone else in the system set knows.

A simple distributed systems example is the following: If process 1 knows that X is 5, and process two tells the first process that X = 5, then process 1 knows that process 2 also knows that X = 5.

A real-life example is in party planning. The host plans a party among a group of people. First, each person gets informed of the party individually without knowing who else is invited/knows about the party. But when the host finally announces the party in a group page like on Facebook, everyone in the group now gains new information about who else knows about the party, so now they know that everyone else knows about the party.

### Q2

In section 3 of the paper, the authors discuss a hierarchy of notions of group knowledge.

Suppose you have a distributed system where process P1 is stuck waiting for a message from process P2, P2 is stuck waiting for a message from process P3, and P3 is stuck waiting for a message from P1.  In what sense (from the hierarchy in section 3) does the group have knowledge of the fact "processes P1, P2, and P3 are deadlocked"?  What if you had a deadlock-detection mechanism by which another process in the system P4 learned of the deadlock?  What if you had a broadcast mechanism by which P4 could announce the deadlock to P1, P2, and P3?  At that point, would "processes P1, P2, and P3 are deadlocked" be common knowledge?

### Discussion Summary for Q2

1) Distributed knowledge is when all the processes know their own information but not about the others. This is the state where the processes know they are waiting on another processor for a message, or state DG φ in the paper. 
2) The second situation is a state where someone in the subset knows the overall system state, called state SG φ in the paper. In this example, this would be the case where P4 has learned of the deadlock, and is the only process that knows.
3) P4 has told all the processes that there is a deadlock through a broadcast message. In this state, we get to the state of EG φ formalized in the paper where everyone knows the overall information through the broadcast message from processor 4 (assuming it has been delivered), but does not know about the state of knowledge of all the other processes. 
4) If there is a guarantee that P4 can successfully inform every process that every process knows that every process knows that....(keeps repeating infinitely).. that every process can know that other processes have been informed of the deadlock, then we would have a common knowledge of the deadlock among the processes. However, in practice this common knowledge is not attainable.


### Q3

Halpern and Moses write, "Knowledge is just the dual of possibility".  What does this mean?  Discuss with your group.

### Discussion Summary for Q3

If we define knowledge as something being always true and possibility as something being sometimes true, then we can use one definition to define the other mathematically as follows:  
  
Every x makes P(x) true = there is no x that makes P(x) false  
There is x which makes P(x) true = not every x makes P(x) false   
  
In other words:  
  
(! means negation)  
Knowledge = always(x) = ! sometimes(!x)  
Possibility = sometimes(x) = ! always(!x)  
  
Therefore, stating that P(x) always holds (i.e. knowledge) is equivalent to stating that there is no possible x for which P(x) does not hold (i.e. possibility). Also, stating that there is a possible x for which P(x) holds(possibility) is equivalent to stating that not always is P(x) false(i.e. knowledge). This is what Halpern and Moses mean by "Knowledge is just the dual of possibility".

