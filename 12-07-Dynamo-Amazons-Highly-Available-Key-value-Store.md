# Discussion for: Giuseppe DeCandia et al., "Dynamo: Amazon’s Highly Available Key-value Store" (SOSP 2007)

## Discussion questions

### Q1

*(Contributed by [@andavid0](https://github.com/andavid0))*

Discuss ways in which Dynamo's design principles and implementation differ from Chubby's.

#### Discussion summary for Q1
The primary difference between the two can be succinctly described as: Dynamo determines to be highly available, so it prioritizes quicker response time, but Chubby focuses more on replicas agreeing on each other for higher consistency. We summarize some of the details of how this is achieved in the table below.

| Dynamo                                                     | Chubby                         |
|------------------------------------------------------------|--------------------------------|
| Flat structure (peer-to-peer), key-value store             | Hierarchical (Leader/Follower) |
| Availability achieved by weakening to eventual consistency | Prioritizes consistency        |
| Few 100's nodes in the ring                                | Single-digit nodes in a cell   |
| No nodes in charge, uses sloppy Quorum                     | One node in charge using Paxos |

### Q2

*(Contributed by [@bosdhill](https://github.com/bosdhill))*

In section 2.3, the paper states "Many traditional data stores execute conflict resolution during writes and keep the read complexity simple [7]. In such systems, writes may be rejected if the data store cannot reach all (or a majority of) the replicas at a given time. On the other hand, Dynamo targets the design space of an “always writeable” data store (i.e., a data store that is highly available for writes)... this requirement forces us to push the complexity of conflict resolution to the reads in order to ensure that writes are never rejected." What type of system would benefit from being "always readable", with conflict resolution on writes rather than reads? Name a few examples.

#### Discussion summary for Q2
Always readable will benefit applications that really focus on data lookup, such as Wikipedia, Netflix, Github, News sources, or a similar online repository where the primary focus is disseminating consistent information quickly. For Amazon’s case, always readable would mean that we have something that needs to show the exact search results for everyone for the same keywords. Github repositories might also prefer always readable, for instance.

### Q3

*(Contributed by [@git-ram](https://github.com/git-ram))*

In section 2, what do the authors exactly mean by “at Amazon, SLA’s are expressed and measured at the 99.9th percentile of the distribution”?

#### Discussion summary for Q3
SLA is like a performance guarantee between Amazon and the clients. For example, SLA’s being expressed at the 99.9th percentile means that the service or particular API guarantees that it will perform a certain kind of task, in 99.9% of the cases, within the guaranteed limit (for example within a certain latency bound like 300ms) even at peak client request load. This benchmark is more useful than the approach of looking at mean latencies, which can hide a lot of bad cases (depending on what the distribution looks like). This idea of looking at higher percentiles for latency guarantees is also referred to as studying tail latency, where the name understandably comes from the fact that we look at the tails of the distribution. It tells us how much worse the worst case is than the bulk of the cases. 
Since the time this paper was published, Amazon seems to have revised their SLA’s to give better performance at about 99.99%


## Errata

Running list of typos / issues found in the paper:

  * ...

## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...



