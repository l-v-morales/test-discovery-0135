# Architectural Decision Record (ADR)
**ADR Number:** ADR-001
**Title:** Adoption of Akka Cluster for Distributed Blockchain Mining
**Date:** 2023-10-27
**Status:** Accepted
**Architect:** AI Architect

## Context
The `test-discovery-0135` project aims to build a prototype for blockchain algorithms with multithreading capabilities, specifically focusing on the mining process. Currently, the implementation, as indicated by the `README.md` and the presence of `WorkerBehavior.java` and `ManagerBehavior.java`, appears to be leveraging Akka for concurrency within a single JVM. However, to truly simulate a distributed blockchain network and explore the scalability and resilience aspects of such systems, a single-node Akka setup is insufficient. The core issue is the lack of a distributed architecture that can handle a growing number of mining nodes, manage inter-node communication for consensus and block propagation, and provide fault tolerance. Without a distributed approach, the prototype cannot effectively demonstrate the challenges and solutions associated with real-world blockchain networks, such as network latency, node failures, and the need for robust consensus mechanisms across multiple participants. The current single-node approach limits the scope of learning and experimentation to intra-process concurrency, which is a foundational but incomplete aspect of blockchain technology. The project's goal of institutional learning about blockchain algorithms necessitates an architecture that mirrors the distributed nature of these systems.

## Decision
We will adopt Akka Cluster to enable a distributed architecture for the `test-discovery-0135` blockchain mining prototype. This decision involves migrating the existing Akka actors to an Akka Cluster environment, allowing multiple JVM instances (nodes) to form a cluster. Each node in the cluster will be capable of running mining workers and managers, communicating with each other to share newly mined blocks, and participating in a distributed consensus mechanism. Specifically, we will utilize Akka Cluster's membership services for node discovery and failure detection, and Akka Distributed Data for sharing critical blockchain state information, such as the current chain and pending transactions, across the cluster. The `ManagerBehavior.java` will be adapted to coordinate mining efforts across multiple workers, potentially distributed across different nodes. The `WorkerBehavior.java` will continue its role in performing the cryptographic hashing for mining, but will now operate within a distributed context, receiving tasks and reporting results to managers that may reside on different cluster nodes. The `BlockChainMiner.java` will be responsible for bootstrapping and managing the Akka Cluster, initiating new mining tasks, and potentially orchestrating the creation of new blocks based on aggregated results from the cluster. This will allow us to simulate scenarios with varying numbers of miners, network partitions, and node failures, providing a richer learning experience.

## Rationale
The adoption of Akka Cluster is driven by several critical factors that directly address the limitations of the current single-node setup and align with the project's objective of institutional learning about distributed blockchain systems. Firstly, **Scalability**: Real-world blockchains are inherently distributed and scale to thousands or even millions of nodes. Akka Cluster provides a robust framework for building such distributed systems, allowing us to easily add or remove nodes from the cluster, thereby simulating different network sizes and observing the impact on mining performance and block propagation times. For instance, we can measure the average block discovery time as we scale from 2 nodes to 10 nodes, aiming for a reduction in discovery time per node, or at least a consistent discovery time across the network. Secondly, **Resilience and Fault Tolerance**: Blockchain networks must be resilient to node failures. Akka Cluster's built-in mechanisms for membership management and failure detection (e.g., using gossip protocols) will allow us to simulate node crashes and network partitions, and observe how the remaining nodes continue to operate and reach consensus. A key metric here will be the Mean Time To Recovery (MTTR) for the cluster after a simulated node failure, aiming for an MTTR of less than 5 minutes. Thirdly, **Distributed Consensus**: While the current prototype focuses on mining, a distributed blockchain requires consensus mechanisms to agree on the validity of new blocks. Akka Cluster provides the foundation for implementing distributed consensus algorithms (e.g., Proof-of-Work with Nakamoto consensus, or more advanced algorithms) by enabling reliable communication and state sharing between nodes. We will be able to test the effectiveness of our chosen consensus algorithm under various network conditions, measuring the rate of successful consensus and the time taken to reach it. For example, we can measure the percentage of blocks that are accepted by the majority of nodes within a defined time window, aiming for >99% acceptance rate for valid blocks. Fourthly, **Inter-node Communication and State Sharing**: Akka Cluster facilitates efficient and reliable communication between nodes, which is essential for broadcasting new transactions, propagating newly mined blocks, and maintaining a consistent view of the blockchain state across the network. Using Akka Distributed Data, we can ensure that critical data like the current blockchain height and the set of unconfirmed transactions are shared and replicated across the cluster, with a target consistency level of eventual consistency for transaction pools and strong consistency for the blockchain's canonical chain. Fifthly, **Learning and Experimentation**: The primary goal of this project is institutional learning. A distributed Akka Cluster environment provides a realistic platform to experiment with various blockchain parameters, mining strategies, and network topologies, and to observe their effects firsthand. This hands-on experience is invaluable for understanding the complexities of distributed ledger technologies. For example, we can conduct experiments to measure the impact of different difficulty levels on block discovery rates across a cluster of 5 nodes, aiming to observe a predictable relationship between difficulty and time-to-discovery. Finally, **Leveraging Existing Akka Expertise**: The project already utilizes Akka, so extending to Akka Cluster is a natural progression that leverages existing developer knowledge and reduces the learning curve associated with adopting an entirely new framework. This allows us to focus on blockchain-specific challenges rather than general distributed systems programming.

## Alternatives Considered
### Option 1: Manual Peer-to-Peer (P2P) Networking with Akka Actors
**Pros:**
*   Full control over the networking layer and message serialization.
*   Deep understanding of P2P communication protocols.
*   Potentially lighter weight if only basic P2P is needed.

**Cons:**
*   Significant development effort to implement robust P2P features like node discovery, membership management, failure detection, and message routing.
*   High risk of introducing bugs in critical distributed system components.
*   Reinventing the wheel for common distributed system challenges.
*   Difficult to achieve the same level of resilience and scalability as a dedicated cluster framework.
*   Example: Implementing a gossip protocol for node discovery from scratch would require hundreds of lines of code and extensive testing to ensure reliability.

**Decision:** Rejected. The complexity and time investment required to build a reliable P2P layer from scratch outweigh the benefits, especially given the project's focus on blockchain algorithms rather than low-level networking.

### Option 2: Using a dedicated Blockchain Framework (e.g., Hyperledger Fabric, Ethereum clients)
**Pros:**
*   Provides a complete, production-ready blockchain solution.
*   Handles consensus, P2P networking, and smart contract execution out-of-the-box.
*   Leverages battle-tested implementations.

**Cons:**
*   Steep learning curve for the specific framework.
*   May abstract away too much of the underlying blockchain mechanics, hindering the "institutional learning" goal of understanding core algorithms.
*   Less flexibility to experiment with custom mining algorithms or variations of consensus.
*   Example: Integrating a custom Proof-of-Work algorithm into an existing Ethereum client would be significantly more complex than implementing it within a more flexible Akka-based system.

**Decision:** Rejected. While these frameworks are powerful, they are designed for production deployments and might abstract away the fundamental algorithmic learning that `test-discovery-0135` aims to achieve. The goal is to understand the building blocks, not just use a pre-built solution.

### Option 3: Akka Cluster
**Pros:**
*   Leverages existing Akka expertise within the project.
*   Provides robust, battle-tested solutions for distributed systems challenges (membership, failure detection, distributed data).
*   Enables building a distributed system with a manageable development effort.
*   Allows for fine-grained control over blockchain logic while abstracting away complex distributed infrastructure.
*   Scalable and resilient by design.
*   Example: Akka Cluster's `Cluster Sharding` can be used to distribute mining managers across nodes, ensuring that each manager is responsible for a subset of mining tasks, improving load balancing.

**Cons:**
*   Requires learning Akka Cluster specific APIs and concepts.
*   Initial setup and configuration of the cluster can be complex.
*   Potential for increased resource consumption compared to a single-node setup.

**Selected Option**
✓

## Consequences
### Positive
-   **Enhanced Learning Experience:** Developers will gain practical experience in building and managing distributed systems, a crucial aspect of understanding blockchain technology. This includes understanding concepts like node discovery, consensus in a distributed environment, and handling network partitions. For example, developers can directly observe how adding more nodes to the cluster affects the overall mining throughput and block propagation latency, providing tangible data for learning.
-   **Realistic Simulation:** The Akka Cluster setup allows for a more realistic simulation of a decentralized blockchain network, enabling the testing of mining strategies and consensus algorithms under conditions that mimic real-world scenarios, such as varying network speeds and node availability. We can simulate a network partition and observe how the cluster recovers and maintains consensus, a key learning objective.
-   **Scalability and Performance Insights:** The distributed architecture will provide valuable insights into the scalability limitations and performance characteristics of the implemented blockchain algorithms. We can measure the maximum number of concurrent mining operations the cluster can sustain before performance degrades, aiming for a linear or near-linear increase in mining power with each added node up to a certain threshold.
-   **Foundation for Future Development:** This decision lays a strong foundation for future enhancements, such as implementing more sophisticated consensus mechanisms, distributed transaction pools, and peer-to-peer communication protocols for block propagation. For instance, the cluster's distributed data capabilities can be extended to manage a distributed mempool.

### Negative
-   **Increased Complexity:** Managing a distributed system introduces inherent complexity in terms of deployment, monitoring, and debugging. Developers will need to learn new tools and techniques for operating Akka Clusters. For example, debugging an issue that spans multiple nodes will require more sophisticated logging and tracing mechanisms than a single-node application.
-   **Resource Overhead:** Running multiple Akka Cluster nodes will require more computational resources (CPU, memory, network bandwidth) compared to a single-node Akka application. This needs to be factored into development and testing environments. For instance, a cluster of 5 nodes might consume 2-3 times the resources of a single node.
-   **Learning Curve for Akka Cluster:** While the team has Akka experience, mastering Akka Cluster's specific features and best practices will require dedicated learning and experimentation. This might initially slow down development velocity. For example, understanding the nuances of `akka.cluster.sharding` or `akka.distributeddata` might take a few weeks of focused effort.

### Neutral
-   **Technology Stack Alignment:** The decision aligns with the existing technology stack (Akka), minimizing the introduction of entirely new programming languages or frameworks. This means the core Java/Scala and Akka skills remain relevant.
-   **Infrastructure Requirements:** The project will require infrastructure capable of hosting multiple JVM instances, which might involve containerization (e.g., Docker) and orchestration (e.g., Kubernetes) for easier deployment and management of the cluster. This is a standard practice for distributed systems.
-   **Documentation Updates:** Significant updates to project documentation will be required to reflect the new distributed architecture, including deployment guides, operational procedures, and architectural diagrams.

## Implementation Notes
-   **Akka Cluster Setup:** Configure `akka.cluster.sharding` for distributing `ManagerBehavior` instances across the cluster. Each `ManagerBehavior` will be responsible for a subset of mining tasks. The `WorkerBehavior` instances will be spawned by the `ManagerBehavior` on the same node or potentially on remote nodes if task distribution is further optimized.
-   **Node Discovery and Membership:** Utilize Akka Cluster's built-in membership services. Seed nodes will be configured to bootstrap the cluster. Health checks and failure detection will be managed by Akka Cluster's gossip protocol. We will aim for a cluster membership convergence time of under 10 seconds.
-   **State Synchronization:** Employ `akka.distributeddata` (e.g., `LWWRegister` or `ORSet`) to synchronize critical blockchain state, such as the current chain head and the set of unconfirmed transactions, across all nodes. The target for state synchronization latency for new blocks will be less than 1 second across 90% of the nodes.
-   **Message Serialization:** Ensure efficient and compatible message serialization between Akka Cluster nodes. Akka's default Jackson or Protobuf serializers will be evaluated.
-   **Deployment Strategy:** Initially, the cluster will be deployed locally using multiple JVMs. For testing scalability and resilience, deployment will move to a containerized environment (e.g., Docker Compose or Kubernetes).
-   **Migration Considerations:** The existing `ManagerBehavior` and `WorkerBehavior` will need to be refactored to interact with the Akka Cluster environment. This includes adapting message passing to use `ActorRef`s obtained from the cluster and handling potential `ActorNotFound` exceptions. The `BlockChainMiner` will be responsible for initializing the Akka Cluster and spawning the initial `ManagerBehavior` actors.
-   **Timeline and Dependencies:**
    *   Phase 1 (2 weeks): Setup Akka Cluster, implement basic node discovery and membership. Migrate `ManagerBehavior` to use `ClusterSharding`.
    *   Phase 2 (3 weeks): Implement state synchronization for blockchain data using `akka.distributeddata`. Refactor `WorkerBehavior` to receive tasks from distributed managers.
    *   Phase 3 (2 weeks): Implement fault tolerance testing (simulated node failures) and performance benchmarking.
    *   Dependencies: A stable Akka version, understanding of Akka Cluster concepts.

## Related Decisions
-   ADR-002: Selection of Consensus Algorithm for Distributed Mining (To be created)
-   ADR-003: Strategy for Block Propagation and Transaction Broadcasting (To be created)

## References
-   Akka Cluster Documentation: [https://doc.akka.io/docs/akka/current/cluster.html](https://doc.akka.io/docs/akka/current/cluster.html)
-   Akka Distributed Data Documentation: [https://doc.akka.io/docs/akka/current/distributed-data.html](https://doc.akka.io/docs/akka/current/distributed-data.html)
-   Akka Cluster Sharding Documentation: [https://doc.akka.io/docs/akka/current/cluster-sharding.html](https://doc.akka.io/docs/akka/current/cluster-sharding.html)
-   Blockchain Mining Fundamentals: [https://www.bitcoinmining.com/what-is-bitcoin-mining/](https://www.bitcoinmining.com/what-is-bitcoin-mining/)
-   Akka Patterns for Distributed Systems: [https://www.lightbend.com/blog/akka-patterns-for-distributed-systems](https://www.lightbend.com/blog/akka-patterns-for-distributed-systems)