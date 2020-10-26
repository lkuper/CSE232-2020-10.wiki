# Discussion for: K. Mani Chandy and Leslie Lamport, "Distributed Snapshots: Determining Global States of Distributed Systems" (TOCS, 1985)

## Discussion questions

### Q1

In a complete run of the Chandy-Lamport algorithm in a system of three processes, how many marker messages will be sent?  In general, in a system of _N_ processes, how many marker mesages will be sent in a complete run?

#### Discussion summary for Q1

### Q2

In section 3.3 of the paper, Chandy and Lamport say, "The algorithm can be initiated by **one or more** processes, each of which records its state spontaneously, without receiving markers from other processes." (Emphasis mine.)  Consider the example run of the algorithm that we walked through in class last time.  In our example, P1 initiated the algorithm.  Walk through the example and convince yourself that we would still have a consistent snapshot if P2 also independently decided to initiate the algorithm at around the same time.  Why is it important and useful that more than one process can initiate the algorithm at once?

#### Discussion summary for Q2

### Q3

The Chandy-Lamport algorithm assumes that channels are FIFO: messages are received in the order they are sent.  Both the marker messages of the snapshot algorithm _and_ the application messages of the application being snapshot must travel along these FIFO channels.  How could a snapshot "go wrong" if channels were not FIFO, say, if an application message violated the FIFO rule and "crossed over" a marker message in a channel?  (It might be useful to draw a picture.)

#### Discussion summary for Q3

## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
