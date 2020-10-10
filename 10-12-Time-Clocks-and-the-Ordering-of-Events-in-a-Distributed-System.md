# Discussion for: Leslie Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System" (CACM 1978)

## Discussion questions

### Q1

*(Contributed by [@git-ram](https://github.com/git-ram))*

Lamport says if two events do not causally affect each other, they are concurrent. What if we need to know the true order of some concurrent events in time? Is it possible without the existence of physical clocks?

#### Discussion summary for Q1

### Q2

This paper defines the happens-before relation on *events*, which is the same definition of happens-before that we talked about in class.  However, one can also define a happens-before relation on *messages*.  There's a clue about this in the paper ("we identify a message with the event of sending it"), but not a complete definition.  How could one define a happens-before relation on messages?  (Hint: There should be three parts to the definition, just like for events.)

#### Discussion summary for Q2

### Q3

Decades after this paper was published, Lamport wrote:

> So, I wrote this paper, which is about how to implement an arbitrary distributed state machine.  As an illustration, I used the simplest example of a distributed system I could think of--a distributed mutual exclusion algorithm. 
> 
> This is my most often cited paper.  Many computer scientists claim to have read it.  But I have rarely encountered anyone who was aware that the paper said anything about state machines.  People seem to think that it is about either the causality relation on events in a distributed system, or the distributed mutual exclusion problem.  People have insisted that there is nothing about state machines in the paper.  I've even had to go back and reread it to convince myself that I really did remember what I had written.

My experience matches Lamport's: the stuff about state machines is not the part of the paper that most people who have read it seem to remember!  Why do you think it is that what Lamport said was the essential idea in this paper is not actually what most readers remember about it?

(You can [read the rest of Lamport's commentary if you like](http://lamport.azurewebsites.net/pubs/pubs.html#time-clocks), but it's not necessary to answer this question.)

#### Discussion summary for Q3

## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...



