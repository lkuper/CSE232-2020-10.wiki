# Discussion for: Robbert van Renesse and Fred B. Schneider, "Chain Replication for Supporting High Throughput and Availability" (OSDI 2004)

## Discussion questions

### Q1

*(Contributed by [@meghnaburli](https://github.com/meghnaburli))*

Chain replication improves on primary-backup replication by splitting the read and write responsibility amongst two nodes. Would this be sufficient for an unpredictable workload? Under what circumstances would you choose primary-backup replication over CR?

#### Discussion summary for Q1

From the simulation, as shown in the figure (taken from Figure 4 in the paper) below, we can see that chain replication has the highest throughput among the protocols in the area enclosed by the red box, and when update requests make up 15% of the workload, the performance surpasses the others the highest, and in practice, that is very often the mix of workload, so chain replication works quite well in practice. 

![Chain Replication Simulation](https://github.com/lkuper/CSE232-2020-10/blob/master/assets/images/chain_replication.jpg)

There are efforts that go into predicting workload because that helps with making decisions in choosing protocols. There are various ML algorithms that can find a pattern in the workloads and this should help design the system. For systems that mainly write requests, we may opt for primary/backup. This is mainly because, under chain replication, data is replicated serially in the chain. Longer chains would imply higher write latencies. However, under primary/backup, data is replicated parallelly, so the latency will only depend on the maximum latency of any non-faulty backup, resulting in lower write latencies compared to chain replication. In primary/backup, all reads and writes are directed to the same primary node, it would not affect the write latencies in particular since most of the requests are write requests. 


### Q2

*(Contributed by [@bosdhill](https://github.com/bosdhill))*

What failure detection mechanisms can be used by the coordinator to determine whether a server has failed in the chain?

#### Discussion summary for Q2

The paper assumes that failure has been detected and then proceeds with how to handle the detected failure. We reviewed some failure detection mechanisms that could be used by the coordinator to detect failures. 

One mechanism that was discussed was the **Heartbeat Mechanism**. The algorithm is briefly described below:

The process/server periodically sends a message to the coordinator to show that it is alive. When time goes by, and there is no message from a process, the coordinator could determine that that process/server may be dead.
The coordinator could also send out a message asking for periodic acknowledgment from the process/server to determine whether it is still alive. 

However, the mechanism by itself isn’t completely reliable to detect failures. The process/server may be alive, but the “heartbeat” messages could be lost, or arrive much later after a timeout occurs. In this case, the coordinator could assume that the process/server died, although it was just the “heartbeat” messages that got lost. Another case could be that the process/server may not be able to work as expected, such as the process/server being dead, the process/server not being able to apply the desired updates or respond to queries, but the heartbeat mechanism is not aware of such problems. The heart message component would still send messages even the process/server is no longer working as expected. Therefore, perfect failure detection is impossible. It is important in a distributed system that, when we decide a process is dead, it should actually be dead. 


### Q3

The paper says, "Our current prototype is intended primarily for use in relatively homogeneous LAN clusters."  For example, one might use chain replication for replication of data across several servers located in one data center.  How well would it work to use chain replication across the wide-area network (say, one machine in London, one in Tokyo, and one in San Francisco)?  Explain your reasoning.

#### Discussion summary for Q3
Chain replication won’t work well in a wide-area network (WAN). The servers in WAN would be considered as a node in the chain for chain replication. Since the nodes will be located in different locations, the latency will be higher for both read and write. It would also create challenges in detecting failures in the chain, replacing the failed server, and transferring all the unprocessed requests between the new server and the others.

Comparatively, chain replication would do worse than primary/backup in WAN, especially in write requests. Chain replication replicates data serially, so when the servers located in different locations, the latency will be much higher since the latency is the sum of the latency of all the nodes. For primary/backup, in which backup is replicated parallelly, the latency would depend on the maximum latency among all the nodes so the latencies due to server locations won’t add up.

Lastly, the servers are running in different locations and they may have different storage capacity, computation capabilities, access patterns, network proximity, and host reliability, we may want a different protocol (or extend on the existing chain replication protocol ) in order for it to be considered an optimal option. Since the nodes are all replicas, they need to have the same amount of storage and the same power of computing which could be a challenge in non-homogeneous clusters. 


## Errata

Running list of typos/issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
  
