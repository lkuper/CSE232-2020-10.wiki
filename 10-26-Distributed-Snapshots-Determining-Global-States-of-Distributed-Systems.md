# Discussion for: K. Mani Chandy and Leslie Lamport, "Distributed Snapshots: Determining Global States of Distributed Systems" (TOCS, 1985)

## Discussion questions

### Q1

In a complete run of the Chandy-Lamport algorithm in a system of three processes, how many marker messages will be sent?  In general, in a system of _N_ processes, how many marker mesages will be sent in a complete run?

#### Discussion summary for Q1

In the Chandy-Lamport algorithm, every process needs to send a marker message to every other process in the system. In a system of three processes, there will be two marker messages sent by every process, which in total is six marker messages. In general for N processes, there will be N - 1 marker messages sent by each process, so in total N * (N - 1) marker messages will be sent in a complete run of the Chandy-Lamport algorithm. 

### Q2

In section 3.3 of the paper, Chandy and Lamport say, "The algorithm can be initiated by **one or more** processes, each of which records its state spontaneously, without receiving markers from other processes." (Emphasis mine.)  Consider the example run of the algorithm that we walked through in class last time.  In our example, P1 initiated the algorithm.  Walk through the example and convince yourself that we would still have a consistent snapshot if P2 also independently decided to initiate the algorithm at around the same time.  Why is it important and useful that more than one process can initiate the algorithm at once?

#### Discussion summary for Q2

It is important and useful for more than one process to initiate the algorithm at once because the algorithm would not require consensus among processes which would allow the algorithm to terminate faster, and although the snapshot may differ in terms of what events are captured with multiple initiators, it is still causally consistent. 

### Q3

The Chandy-Lamport algorithm assumes that channels are FIFO: messages are received in the order they are sent.  Both the marker messages of the snapshot algorithm _and_ the application messages of the application being snapshot must travel along these FIFO channels.  How could a snapshot "go wrong" if channels were not FIFO, say, if an application message violated the FIFO rule and "crossed over" a marker message in a channel?  (It might be useful to draw a picture.)

#### Discussion summary for Q3

If the snapshot was not FIFO and an application message “crossed over” a marker message, then it would record its own state and would immediately send out a marker message. This would take into account messages on the channel that are being received before they are actually sent. This would cause the snapshot to be causally inconsistent. If a marker message is the first message to be delivered but it comes after at least one application message, then we would have not recorded the send event of the application message that we are recording the channel. If a marker message is supposed to come last but it comes before the application messages, then we might lose some application messages that came after the marker message because the process would stop recording the state of the channel before other application messages arrive through it.

<p align="center">
  <img src="https://lh3.googleusercontent.com/pw/ACtC-3evg9Q-pRyEf0CuO7M_LX0fg1pKg3zKX7s-97Uy_M7gR3y6EcAoX81dVQj6PjqObjLlyNACIGitpDoIzCkGwZ0pxE00AMWsL6FeH_duPeyDis1xNQn-jNVA0EGjqNHn7EPWS9QXodDDjFUjya_dJ4_p=w244-h319-no?authuser=0"/>
</p>

In this example, P2 is the initiator and sends the marker message to P1 to start recording on its channel. P1 takes a snapshot which consists of the received application message by event F; however, the marker message is received after this; therefore, this marker message “crosses over” the application message. The final snapshot will have the event D, which is the effect but not the cause i.e event F. This causes the snapshot to be causally inconsistent. 



## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
