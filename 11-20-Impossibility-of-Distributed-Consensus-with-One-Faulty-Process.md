# Discussion for Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson, "Impossibility of Distributed Consensus with One Faulty Process" (JACM 1985)

## Discussion questions

### Q1

In class last time, we talked about the _validity_, _agreement_, and _termination_ properties of consensus protocols.  How do those concepts map onto the definitions that Fischer, Lynch, and Paterson use?

#### Discussion summary for Q1
In class, the definition of validity, agreement, and termination that was discussed include validity being that the agreed-upon value must be one of the proposed values, the agreement being that all correct processes agree on the same value, and termination being that each correct process eventually decides on a value. 
The paper defines a consensus protocol to be partially correct if it satisfies the following conditions :
1. No accessible configuration has more than one decision value; 
2. For each v in {0,1}, some accessible configuration has decision value v. 

While the term agreement is not used in the paper, condition 1 of the definition of partial correctness implies that a partially correct consensus algorithm can never reach a configuration where two processes disagree on a decision value. Similarly, from condition 2, we gather that a partially correct consensus algorithm can always agree on different values, based on the events it processes, implying the idea of validity. 

* Partial correctness = agreement + validity

Partial correctness as defined in the paper only requires one non-faulty process deciding on one value, therefore, the requirement is weaker than our agreement definition in class.

The paper captures the idea of termination in the definition of a totally correct consensus protocol, which says that every admissible run of the protocol is a deciding run, thus, a decision is reached in every execution of the protocol. 

* Total correctness = validity + agreement + termination

### Q2

*(Contributed by [@git-ram](https://github.com/git-ram))*

How can we connect together Paxos and the concepts in this paper? We discussed in class that there might be a case with Paxos where two proposers keep dueling infinitely with each other which prevents an agreement. Which case in the paper, if any, represents this scenario?

#### Discussion summary for Q2
We can connect Paxos and the concepts in this paper by saying Paxos is one instance of the consensus protocol, while FLP is an impossibility result that applies to all consensus protocols that assume an asynchronous network model with crash faults.

From Lemma 2 in the paper, we learn that given a starting bivalent configuration of the system,  for any run of the consensus protocol, it is always possible to not reach a univalent decision. This is what, it seems, is happening in the Duelling Proposers problem for Paxos, where, in spite of multiple proposals being initiated in one single run of the algorithm, we keep on reaching states where no agreement is reached.  

### Q3

*(Contributed by [@katelynstone13](https://github.com/katelynstone13))*

In the paper, the authors conclude by mentioning that the issues with consensus do have a possibility of being “solved in practice” by altering the model. They give an example of termination only requiring “probability”. What is another example of “redefin[ing] models of distributed computing that better reflect realistic assumptions”?

#### Discussion summary for Q3
We can make assumptions that better reflect reality, and find a solution to problems, like consensus. One such assumption that can be made is of partial synchrony, where there exists a bound on message latency, but it’s unknown. Under these assumptions, it is possible to solve the consensus problem. Another way in which we can argue about termination for the Paxos algorithm is that instead of requiring termination, the algorithm has a higher probability to terminate as the number of proposals increases and time goes by. We observe that for two proposers to keep on proposing values for a given run of Paxos, the order of delivery of messages needs to align exactly in the right manner. Moreover, the chances of this happening repeatedly can be kept low by using strategies like randomized timeouts. In this manner,  we can safely argue that as the number of times proposers propose values for a given run of Paxos increases, the likelihood of the run terminating also increases.  

In class, we discussed that it is not possible for a distributed system to have exactly-once delivery with the asynchronous network model. However, by making assumptions about the idempotency of messages, it is possible to, in practice, safeguard against messages being delivered more than once. 


## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
