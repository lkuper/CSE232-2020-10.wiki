# Discussion for: K. Mani Chandy and Leslie Lamport, "Distributed Snapshots: Determining Global States of Distributed Systems" (TOCS, 1985)

## Discussion questions

### Q1

In a complete run of the Chandy-Lamport algorithm in a system of three processes, how many marker messages will be sent?  In general, in a system of _N_ processes, how many marker messages will be sent in a complete run?

#### Discussion summary for Q1

In the Chandy-Lamport algorithm, every process needs to send a marker message to every other process in the system. In a system of three processes, there will be two marker messages sent by every process, which in total is six marker messages. In general for _N_ processes, there will be _N - 1_ marker messages sent by each process, so in total _N_ * _(N - 1)_ marker messages will be sent in a complete run of the Chandy-Lamport algorithm. 

### Q2

In section 3.3 of the paper, Chandy and Lamport say, "The algorithm can be initiated by **one or more** processes, each of which records its state spontaneously, without receiving markers from other processes." (Emphasis mine.)  Consider the example run of the algorithm that we walked through in class last time.  In our example, P1 initiated the algorithm.  Walk through the example and convince yourself that we would still have a consistent snapshot if P2 also independently decided to initiate the algorithm at around the same time.  Why is it important and useful that more than one process can initiate the algorithm at once?

#### Discussion summary for Q2

An algorithm that has multiple intiators is also known as a decentralized algorithm. The decentralization property of the Chandy-Lamport algorithm is important and useful since it avoids running a consensus protocol to choose a single process to initiate the algorithm. This allows the Chandy-Lamport algorithm to terminate faster since consensus protocols, like leader election with Paxos, need to send _many_ messages between processes and may take a long time to terminate. As far as terminating faster, using multiple intiators may result in a snapshot that differs from a snapshot resulting from using a single intiator, but will still be casually consistent. Please refer to [Lindsey's blog post](https://decomposition.al/blog/2019/04/26/an-example-run-of-the-chandy-lamport-snapshot-algorithm/) on an example run of the Chandy-Lamport algorithm that ends with the discussion of snapshot it produces having a consistent cut. 

### Q3

The Chandy-Lamport algorithm assumes that channels are FIFO: messages are received in the order they are sent.  Both the marker messages of the snapshot algorithm _and_ the application messages of the application being snapshot must travel along these FIFO channels.  How could a snapshot "go wrong" if channels were not FIFO, say, if an application message violated the FIFO rule and "crossed over" a marker message in a channel?  (It might be useful to draw a picture.)

#### Discussion summary for Q3

If the channels were not assumed to be FIFO in the Chandy-Lamport algorithm, then message delivery may result in a FIFO violation which would also be a causal delivery violation. This is important since if a marker message was sent before an application message was sent, and the marker message was delivered after the application message was delivered, then the messages would "cross over". This "cross over" of application and marker messages could exclude the send event from the snapshot, with an example diagram below:

<p align="center">
  <img src="https://lh3.googleusercontent.com/pw/ACtC-3evg9Q-pRyEf0CuO7M_LX0fg1pKg3zKX7s-97Uy_M7gR3y6EcAoX81dVQj6PjqObjLlyNACIGitpDoIzCkGwZ0pxE00AMWsL6FeH_duPeyDis1xNQn-jNVA0EGjqNHn7EPWS9QXodDDjFUjya_dJ4_p=w244-h319-no?authuser=0"/>
</p>

In the example, P2 is the initiator and records its internal state, the received event E, before sending a marker message along its outgoing channel to P1. P2 then starts recording on its incoming channel from P1, and then sends an application message with the send event F. 

P1 receives the application message sent by P2 as event D _before_ P1 receives the marker message from P2. The point at which P1 receives the marker message and records its state is when the cut formed by the snapshot becomes inconsistent. P1 then marks the incoming channel from P2 as empty, and then sends a marker message on its outgoing channel to P2. P2 receives the marker message on its incoming channel from P1 and records the state of channel as empty, and then the algorithm terminates. As visualized in the diagram above, F happens before D, but F is not included in the snapshot. This makes the snapshot causally inconsistent, or by the paper's terms "not meaningful". 



## Errata

Running list of typos / issues found in the paper:

  * Page 66, line 17: "(2) if e is a channel directed towards p, " should be "(2) if c is a channel directed towards p, "
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
