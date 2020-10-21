# Discussion for: Kenneth Birman, André Schiper, and Pat Stephenson, "Lightweight Causal and Atomic Group Multicast" (TOCS, 1991)

## Discussion questions

### Q1

*(Contributed by [@versey-sherry](https://github.com/versey-sherry))*

ABCAST can extend the ordering of the event to a total ordering and order concurrent events, but it is more costly. In what situation CBCAST is not sufficient, and we need to use ABCAST? In section 4, the paper says, "… many algorithms specified in terms of ABCAST can be modified to use CBCAST without compromising correctness". In that case, when is ABCAST necessary?

#### Discussion summary for Q1

CBCAST can emulate any ordering property that allows message delivery on the first round of communication. ABCAST is another layer on top of CBCAST that ensures that you can have ordered delivery when there may be concurrent delivery. In a situation where we need total ordering and causal ordering, CBCAST is not sufficient so we need to use ABCAST. When we do not need to order concurrent events, then we do not need ABCAST. The ABCAST protocol is more expensive than CBCAST; therefore, when we need to implement a less expensive protocol, (at the cost of no total ordering) we go with CBCAST. This still provides an efficient solution. Normally we don’t want to have something like total order because it is expensive; rather it might be worthwhile to enforce a system where lack of total order would not matter (this is because leader/token holder election is hard). 

An example of when CBCAST is required is depositing money into a bank account. In this case, it doesn’t matter if the events are totally ordered. An example of when ABCAST is required is when we process concurrent events and there’s a chance of unwanted anomalies such as when we want to withdraw money without the balance going below zero dollars or when transferring money between two bank accounts.


### Q2

*(Contributed by [@abhay3010](https://github.com/abhay3010))*

The paper does talk about how ABCAST is resilient to failures of the token holder. Once a new token holder is elected, the algorithm can proceed without any issues. However, can there be scenarios where two processes can be token holders? How is it ensured that this does not happen? 

#### Discussion summary for Q2

There can be scenarios where two processes can be token holders because there can be two concurrent events that act as senders, which can both be token holders in two different processes. We can ensure that this does not happen by using vector clocks to determine when two events are concurrent. We could also make use of a global snapshot. With the local snapshot (in single process scenario), or global snapshot (Multiple processes scenarios ), we need to make sure the “happens before” relation is present and satisfied; thus, ensuring we avoid having two token holders. If these processes are split into groups, there shouldn’t be more than one token holder per group.

Different groups considered different versions of including the token holder in the view, however that makes the process more expensive with frequent views required if membership changes a lot. The consensus was that eventually we need to achieve some mechanism of electing a leader/token holder by the different processes, but this process of election is hard. The paper does talk about the related task of considering failure of the token holder, but skips the part about how the identity is defined. Ideally, if we find a leader election protocol using CBCAST, then it is possible to elect the token holder.


### Q3

The CBCAST algorithm does the "usual vector clock thing" of merging the received vector clock (VC) with the local VC by taking their pointwise maximum whenever a message is delivered, and then updating the local VC to this new, merged value.  This happens in step (3) of the protocol in section 5.1, which says that the local VC is updated "in accordance with the vector time protocol from Section 4.3."  Turning to section 4.3, the pointwise maximum computation happens in step (4) of the protocol described there.

In the causal broadcast algorithm that I described in our lecture last time, though, we did something else: when a process delivers a message, increment the local VC in the sender's position.

In the algorithm I showed in class, if we don't need to merge the received VC with the local VC, why did we bother to include a VC at all and how was it used?  Do the two versions of the algorithm result in the same VC value?  Why or why not?

#### Discussion summary for Q3

We bother to include a vector clock in order to check the causal history of all the processes and determine whether it’s okay to deliver a message. The two versions of the algorithm result in the same VC value, the timing is the only difference. In the protocol discussed in class, while the increment was by at most one value, there was a buffering system in place that ensured that at the time of the update the difference between them was also at most 1; which ensures that these would end up converging to give us the same value.  Moreover, we need a VC to track which messages are missing and the time to ensure order so we do not increment VC values that would cause us to end up with a false outcome. The essential point is the delaying and buffering. Implementation is different but the results should be the same.

Example:

Received VC: [5,2,1]
Local VC: [4,3,1]

When using the pointwise maximum algorithm, the vector clock would be max = [5,3,1]. Using the algorithm discussed in class, Alice would send a message with a vector clock of [5,2,1]. Bob would be able to deliver this and would only increment the sender’s position. Therefore, the vector clock would be [5,3,1]. Therefore, the result would be the same.


## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...

