# Discussion for: Robbert van Renesse and Fred B. Schneider, "Chain Replication for Supporting High Throughput and Availability" (OSDI 2004)

## Discussion questions

### Q1

*(Contributed by [@meghnaburli](https://github.com/meghnaburli))*

Chain replication improves on primary-backup replication by splitting the read and write responsibility amongst two nodes. Would this be sufficient for an unpredictable workload? Under what circumstances would you choose primary-backup replication over CR?

#### Discussion summary for Q1

### Q2

*(Contributed by [@bosdhill](https://github.com/bosdhill))*

What failure detection mechanisms can be used by the coordinator to determine whether a server has failed in the chain?

#### Discussion summary for Q2

### Q3

The paper says, "Our current prototype is intended primarily for use in relatively homogeneous LAN clusters."  For example, one might use chain replication for replication of data across several servers located in one data center.  How well would it work to use chain replication across the wide-area network (say, one machine in London, one in Tokyo, and one in San Francisco)?  Explain your reasoning.

#### Discussion summary for Q3

## Errata

Running list of typos / issues found in the paper:

  * ...
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * ...
  
