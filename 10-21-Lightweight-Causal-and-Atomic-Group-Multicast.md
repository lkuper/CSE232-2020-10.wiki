# Discussion for: Kenneth Birman, André Schiper, and Pat Stephenson, "Lightweight Causal and Atomic Group Multicast" (TOCS, 1991)

## Discussion questions

### Q1

*(Contributed by [@versey-sherry](https://github.com/versey-sherry))*

ABCAST can extend the ordering of the event to a total ordering and order concurrent events, but it is more costly. In what situation CBCAST is not sufficient, and we need to use ABCAST? In section 4, the paper says, "… many algorithms specified in terms of ABCAST can be modified to use CBCAST without compromising correctness". In that case, when is ABCAST necessary?

#### Discussion summary for Q1

### Q2

*(Contributed by [@abhay3010](https://github.com/abhay3010))*

The paper does talk about how ABCAST is resilient to failures of the token holder. Once a new token holder is elected, the algorithm can proceed without any issues. However, can there be scenarios where two processes can be token holders? How is it ensured that this does not happen? 

#### Discussion summary for Q2

### Q3

The CBCAST algorithm does the "usual vector clock thing" of merging the received vector clock (VC) with the local VC by taking their pointwise maximum whenever a message is delivered, and then updating the local VC to this new, merged value.  This happens in step (3) of the protocol in section 5.1, which says that the local VC is updated "in accordance with the vector time protocol from Section 4.3."  Turning to section 4.3, the pointwise maximum computation happens in step (4) of the protocol described there.

In the causal broadcast algorithm that I described in our lecture last time, though, we did something else: when a process delivers a message, increment the local VC in the sender's position.

In the algorithm I showed in class, if we don't need to merge the received VC with the local VC, why did we bother to include a VC at all and how was it used?  Do the two versions of the algorithm result in the same VC value?  Why or why not?

#### Discussion summary for Q3

## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...

