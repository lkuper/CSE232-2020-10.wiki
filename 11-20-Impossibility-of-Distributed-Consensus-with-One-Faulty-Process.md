# Discussion for Michael J. Fischer, Nancy A. Lynch, and Michael S. Paterson, "Impossibility of Distributed Consensus with One Faulty Process" (JACM 1985)

## Discussion questions

### Q1

In class last time, we talked about the _validity_, _agreement_, and _termination_ properties of consensus protocols.  How do those concepts map onto the definitions that Fischer, Lynch, and Paterson use?

#### Discussion summary for Q1
In class, the definition of validity, agreement, and termination that was discussed include validity being that the agreed-upon value must be one of the proposed values, the agreement being that all correct processes agree on the same value, and termination being that each correct process eventually decides on a value.

In the paper, the definition of validity, agreement, and termination can be mapped from the consensus protocol properties discussed in class. Validity refers to the bivalent configuration at the beginning. Agreement in the paper refers to the univalent decision being made. The paper’s definition of Agreement is weaker than the one we defined in class because Agreement is defined as one process deciding on one value.

The paper doesn’t talk about validity, agreement, and termination explicitly, but the concepts can be roughly mapped to partial correctness and total correctness in the following ways:

* Partial correctness = validity + agreement
* Total correctness = validity + agreement + termination

### Q2

*(Contributed by [@git-ram](https://github.com/git-ram))*

How can we connect together Paxos and the concepts in this paper? We discussed in class that there might be a case with Paxos where two proposers keep dueling infinitely with each other which prevents an agreement. Which case in the paper, if any, represents this scenario?

#### Discussion summary for Q2
We can connect Paxos and the concepts in this paper by saying Paxos is one instance of the consensus protocol, while FLP is an impossibility result that applies to all consensus protocols that assume an asynchronous network model with crash faults.

From Lemma 2 in the paper, we learn that given a starting bivalent configuration of the system,  for any run of the consensus protocol, it is always possible to not reach a univalent decision. This is what, it seems, is happening in the Duelling Proposers problem for Paxos, where, in spite of initiating runs of the algorithm, we keep on reaching states where no agreement is reached.  


### Q3

*(Contributed by [@katelynstone13](https://github.com/katelynstone13))*

In the paper, the authors conclude by mentioning that the issues with consensus do have a possibility of being “solved in practice” by altering the model. They give an example of termination only requiring “probability”. What is another example of “redefin[ing] models of distributed computing that better reflect realistic assumptions”?

#### Discussion summary for Q3
We can make assumptions that better reflect reality, such as probabilistic consensus. Instead of agreeing whether a value is correct, the processes agree on the probability that a value is correct. Another assumption that can be made is of partial synchrony, where there exists a bound on message latency, but it’s unknown. Under these assumptions, it is possible to solve the consensus problem. 

For the  Duelling Proposers problem in Paxos, a solution that uses probabilistic timeouts can help with overcoming this issue. We observe that the scenario where two proposers keep on proposing values is possible only if their timeouts align precisely the right way. Firstly, due to unbounded message delays and different speeds of processes in a distributed system, the likelihood of this happening repeatedly is extremely low. Moreover, an approach that randomizes timeouts between two consecutive Prepare messages from the same Proposer can allow the system to come out of such scenarios. In short, as the execution gets longer and longer, the probability of messages becoming interleaved in just the wrong way gets smaller and smaller. 

In class, we discussed that it is not possible for a distributed system to have exactly-once delivery with the asynchronous network model. However, by making assumptions about the idempotency of messages, it is possible to, in practice, safeguard against messages being delivered more than once. 


## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
