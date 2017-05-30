>  A distributed system is one in which the failure of a computer
>  you didn't even know existed can render your own computer
>  unusable.
>
> &mdash; Leslie Lamport ([[https://research.microsoft.com/en-us/um/people/lamport/pubs/distributed-system.txt]])

# Concepts
## [Byzantine Generals Problem](https://en.wikipedia.org/wiki/Byzantine_fault_tolerance)
TODO: Add description

* [Dr. Dobbs | The Byzantine Generals Problem](http://www.drdobbs.com/cpp/the-byzantine-generals-problem/206904396)


## [Consistent Hashing](https://en.wikipedia.org/wiki/Consistent_hashing)
Partition data over multiple nodes while minimizing the number of keys that need to be remapped when nodes join/leave.

* [Consistent hashing and random trees](https://www.akamai.com/es/es/multimedia/documents/technical-publication/consistent-hashing-and-random-trees-distributed-caching-protocols-for-relieving-hot-spots-on-the-world-wide-web-technical-publication.pdf)
* [Jump Consistent Hash: A Fast, Minimal Memory, Consistent Hash Algorithm](http://arxiv.org/abs/1406.2294)


## [Conflict-free Replicated Data Type (CRDT)](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type)
Data structure that facilitates merging diverged versions. One example is collaborative editing, e.g. if user edits todo list on two temporarily offline devices, how can the changes be reconciled when the devices are synced with the server later?

* [Readings in conflict-free replicated data types](http://christophermeiklejohn.com/crdt/2014/07/22/readings-in-crdts.html)


## Harvest and Yield
**Harvest** refers to the completeness of response while **yield** refers to the probability of completing a request.

The paper proposes ways to sacrifice harvest to increase availability (yield) -- return incomplete/approximate results or decompose system into non-fault tolerant subsystems and handle failure at a higher layer.

* [Harvest, Yield, and Scalable Tolerant Systems](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.24.3690&rep=rep1&type=pdf)


## [Lamport Clocks](https://en.wikipedia.org/wiki/Lamport_timestamps)
Because physical time can vary from system to system, how can we accurately order a series of events in a distributed system?

* [Time, Clocks, and Ordering in a Distributed System](https://research.microsoft.com/en-us/um/people/lamport/pubs/time-clocks.pdf)


## Paxos
TODO: Add information
* [Paxos Made Simple](https://research.microsoft.com/en-us/um/people/lamport/pubs/paxos-simple.pdf)
* [Paxos Made Live](http://www.cs.utexas.edu/users/lorenzo/corsi/cs380d/papers/paper2-1.pdf)


## [Raft](https://en.wikipedia.org/wiki/Raft_(computer_science))
TODO: Add information
* [Raft: In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf)


# Implementations
## [Chord](https://en.wikipedia.org/wiki/Chord_(peer-to-peer))
A peer-to-peer Distributed HashTable (DHT) algorithm/protocol using consistent hashing for distributing load and reducing key shifting upon node join/leave.

* [Chord: A scalable peer-to-peer lookup service for internet applications](http://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf)


## Chubby
TODO: Add information
* [The Chubby lock service for loosely-coupled distributed systems](https://research.google.com/archive/chubby.html)


## Dynamo
TODO: Add information
* [Dynamo: Amazon's Highly Available Key-value Store](http://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)


# Reading Lists
* [Readings in Distributed Systems](http://christophermeiklejohn.com/distributed/systems/2013/07/12/readings-in-distributed-systems.html)
* [A Distributed Systems Reading List](http://dancres.github.io/Pages/)
* [UIUC CS598IG: Adv. Topics in Dist. Sys. Spring](http://www.cs.uiuc.edu/class/sp06/cs598ig/sched.htm)