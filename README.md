# System Design Learning

A structured, explanation-first journey through system design, software architecture, distributed systems, infrastructure, reliability engineering, and large-scale production systems.

This repository is my independent technical knowledge base. Its purpose is to understand **why systems are designed the way they are, how their components work internally, what trade-offs they make, and how their behavior can be verified**. It is not limited to interview preparation or implementation tutorials.

Real-world engineering articles, research papers, specifications, original architecture diagrams, design exercises and optional Linux-based experiments will support the learning process.

## Objectives

- Develop the ability to translate requirements into measurable architectural decisions.
- Understand application, network, database, operating-system and infrastructure interactions.
- Follow requests, events and data through systems, including their behavior when components fail.
- Evaluate performance, scalability, consistency, availability, security, cost and operational complexity.
- Study publicly documented architectures from established engineering teams.
- Produce clear high-level designs (HLDs), low-level designs (LLDs), architecture decision records (ADRs) and technical case studies.
- Apply the concepts to telecom, subscriber data management, distributed testing platforms and AI infrastructure.

## Learning approach

For each concept:

1. Understand the problem before introducing a solution.
2. Learn terminology, underlying mechanisms and component responsibilities.
3. Draw the architecture and trace normal and exceptional request flows.
4. Compare alternative solutions and identify their assumptions and trade-offs.
5. Calculate or measure relevant performance and capacity characteristics.
6. Investigate failure modes and recovery, observability and verification strategies.
7. Read primary engineering articles, standards or papers; record the lessons in my own words.
8. Apply the concept to an original example or design problem.
9. Optionally reproduce a small-scale experiment on Linux Mint.
10. Record conclusions, unanswered questions and references; update the learning checklist after review.

Implementation is optional. A well-explained concept with a diagram, a worked example, trade-offs and references is a valid learning milestone.

## Learning environment

| Area | Environment / tools |
|---|---|
| Operating system | Linux Mint |
| Documentation | Markdown, Git, GitHub |
| Editors | Vim, Emacs or Visual Studio Code |
| Diagrams | Mermaid (GitHub Markdown), PlantUML or draw.io |
| Linux inspection | ps, top, ss, ip, free, vmstat, iostat, strace |
| Networking experiments | curl, dig, tcpdump, Wireshark, iperf3 |
| Optional application experiments | Python, C, C++, Java, Go |
| Optional infrastructure labs | Docker or Podman, Kubernetes |
| Optional data experiments | PostgreSQL, Redis, OpenLDAP, Kafka |
| Optional measurement | Prometheus, Grafana, OpenTelemetry, load generators |

No requirement to install everything at the beginning. Each experiment will document its own prerequisites, commands, versions and expected results.

Related learning repositories: [Python](https://github.com/imramakrishnak/python-programming), [Java](https://github.com/imramakrishnak/java-programming), [Go](https://github.com/imramakrishnak/go-programming), [Containers](https://github.com/imramakrishnak/containers-learning), [Kubernetes](https://github.com/imramakrishnak/kubernetes-learning), and [Artificial Intelligence](https://github.com/imramakrishnak/artificial-intelligence).

## Proposed repository structure

The following is the target structure. Directories and documents will be added progressively as topics are studied; this tree is not a claim that their contents already exist.

```text
system-design-learning/
├── README.md
├── 01-fundamentals/
├── 02-networking-and-communication/
├── 03-databases-and-storage/
├── 04-distributed-systems/
├── 05-application-architecture/
├── 06-performance-and-scaling/
├── 07-infrastructure-and-cloud/
├── 08-reliability-security-observability/
├── 09-telecom-system-design/
├── 10-ai-system-design/
├── 11-system-design-case-studies/
│   ├── reference-designs/
│   └── architecture-decisions/
├── 12-engineering-blog-studies/
│   ├── amazon/
│   ├── google/
│   ├── netflix/
│   ├── uber/
│   ├── airbnb/
│   ├── meta/
│   ├── cloudflare/
│   ├── stripe/
│   └── linkedin/
├── 13-optional-labs/
├── references/
│   ├── engineering-blogs.md
│   ├── papers-and-standards.md
│   └── books.md
└── templates/
    ├── concept-template.md
    ├── article-review-template.md
    ├── system-design-template.md
    └── adr-template.md
```

Each phase gets its own README.md with a topic index. Each topic gets a separate, descriptive Markdown file (for example, `06-performance-and-scaling/056-caching-fundamentals.md`). Keep diagrams near their corresponding topic or in a local `diagrams/` directory if separate files are needed. Use stable numerical IDs, lowercase kebab-case names and relative links once files exist.

## Curriculum and progress

All topics below are planned. Check an item only after completing and reviewing its documentation. Review questions and experiments can be revisited later.

### Phase 01 — System design fundamentals

- [ ] 001 — Introduction to system design: architecture, components, interfaces and data flow
- [ ] 002 — Functional and non-functional requirements; constraints and quality attributes
- [ ] 003 — Client-server architecture, request/response and three-tier systems
- [ ] 004 — Latency, throughput, bandwidth, IOPS, response-time percentiles and units
- [ ] 005 — Vertical and horizontal scalability, elasticity and scale-out limits
- [ ] 006 — Availability, reliability, durability, maintainability and failure domains
- [ ] 007 — Capacity estimation: traffic, storage, CPU, memory, bandwidth and headroom
- [ ] 008 — Bottlenecks, profiling, saturation, queues and Little's Law
- [ ] 009 — Fault tolerance, redundancy and single points of failure
- [ ] 010 — Architecture trade-offs, HLD, LLD, C4 diagrams and ADRs

### Phase 02 — Networking and communication

- [ ] 011 — OSI and TCP/IP models, encapsulation, Ethernet and ARP
- [ ] 012 — IPv4/IPv6, subnetting, routing, VLANs and network segmentation
- [ ] 013 — TCP, UDP, SCTP, sockets, connection lifecycles and congestion control
- [ ] 014 — DNS, TTL, recursive resolution and service discovery
- [ ] 015 — HTTP/1.1, HTTP/2, HTTP/3, QUIC, TLS and connection reuse
- [ ] 016 — REST, RPC, gRPC, WebSocket, LDAP, API contracts and versioning
- [ ] 017 — Forward proxies, reverse proxies and connection termination
- [ ] 018 — Layer 4 and Layer 7 load balancing, algorithms, health checks and affinity
- [ ] 019 — NAT, SNAT, DNAT, port mapping, firewalls and connection tracking
- [ ] 020 — API gateways, routing, authentication and policy enforcement

### Phase 03 — Databases and storage

- [ ] 021 — Filesystems, page cache, SSDs, fsync and storage performance
- [ ] 022 — Block, file and object storage; storage abstraction and durability
- [ ] 023 — Relational databases, normalization, schemas, queries and joins
- [ ] 024 — NoSQL: key-value, document, wide-column, graph, time-series and search systems
- [ ] 025 — LDAP, DIT, DN, schema, operations and directory service design
- [ ] 026 — Database internals: indexes, B-trees, LSM trees, WAL, compaction and query plans
- [ ] 027 — ACID, isolation levels, MVCC, locks, deadlocks and transactions
- [ ] 028 — Synchronous/asynchronous replication, primary-replica and multi-primary architectures
- [ ] 029 — Partitioning, sharding, hot partitions, rebalancing and resharding
- [ ] 030 — Consistent hashing, virtual nodes and rendezvous hashing
- [ ] 031 — Connection pooling, query optimization and read/write workload characteristics
- [ ] 032 — Schema evolution, CDC, bulk migration, reconciliation and rollback

### Phase 04 — Distributed systems

- [ ] 033 — Partial failures, unreliable networks, distributed state and failure models
- [ ] 034 — CAP theorem: consistency, availability and network partitions
- [ ] 035 — PACELC: latency/consistency and partition-time trade-offs
- [ ] 036 — Linearizability, sequential, causal and eventual consistency
- [ ] 037 — Physical/logical clocks, clock skew, Lamport clocks, vector clocks and ordering
- [ ] 038 — Leader election, leases, coordination and failure detectors
- [ ] 039 — Consensus: Raft, Paxos, replicated state machines and log replication
- [ ] 040 — Distributed locking, fencing tokens and lock expiry
- [ ] 041 — Quorums, read/write coordination and repair
- [ ] 042 — Distributed transactions, atomicity and cross-service invariants
- [ ] 043 — Two-phase commit, Saga, compensation and transactional outbox
- [ ] 044 — Split brain, network partitions, recovery and conflict resolution

### Phase 05 — Application architecture

- [ ] 045 — Monoliths and modular monoliths
- [ ] 046 — Layered and n-tier architecture
- [ ] 047 — Service-oriented architecture, service boundaries and contracts
- [ ] 048 — Microservices, decomposition, domain-driven design and bounded contexts
- [ ] 049 — Event-driven architecture, events, commands and orchestration vs choreography
- [ ] 050 — Hexagonal, clean architecture and dependency inversion
- [ ] 051 — Command Query Responsibility Segregation (CQRS)
- [ ] 052 — Event sourcing, immutable logs, snapshots and replay
- [ ] 053 — Serverless architecture, functions, triggers and operational constraints
- [ ] 054 — Stateless/stateful services, session management and sticky sessions
- [ ] 055 — Distributed design patterns, strangler migration, sidecars and anti-corruption layers

### Phase 06 — Performance and scaling

- [ ] 056 — Caching fundamentals, locality, hit ratio, TTL and eviction
- [ ] 057 — Distributed caches, Redis, Memcached and cache topology
- [ ] 058 — Cache invalidation, write-through/write-behind, cache-aside, stampedes and hot keys
- [ ] 059 — Message queues, publish/subscribe, acknowledgments, delivery guarantees and dead letters
- [ ] 060 — Kafka, RabbitMQ, partitions, offsets, consumer groups and streaming
- [ ] 061 — Asynchronous processing, job scheduling, worker pools and batching
- [ ] 062 — Rate limiting: token bucket, leaky bucket, fixed/sliding windows and quotas
- [ ] 063 — Backpressure, admission control, bounded queues and load shedding
- [ ] 064 — Circuit breakers, bulkheads, graceful degradation and isolation
- [ ] 065 — Timeouts, deadlines, retry budgets, backoff, jitter, deduplication and idempotency
- [ ] 066 — Concurrency, parallelism, threads, event loops, synchronization, CPU/NUMA awareness
- [ ] 067 — CDN, edge computing, content caching and origin protection

### Phase 07 — Infrastructure and cloud

- [ ] 068 — Physical servers, hypervisors, VMs, resource allocation and virtualization
- [ ] 069 — Containers, namespaces, cgroups, images and network modes
- [ ] 070 — Kubernetes architecture, control plane, scheduling and workload controllers
- [ ] 071 — Kubernetes services, CNI, ingress/egress, external load balancers and network policies
- [ ] 072 — Kubernetes persistent storage, CSI, volumes and stateful workloads
- [ ] 073 — Service meshes, sidecar/ambient models, mTLS and traffic policies
- [ ] 074 — Infrastructure as code, configuration management and GitOps
- [ ] 075 — CI/CD, artifact promotion, software supply chains and release architecture
- [ ] 076 — Rolling, blue-green, canary deployments and rollback strategies
- [ ] 077 — High-availability infrastructure, zones, fault isolation and active-active/passive topologies
- [ ] 078 — Multi-region architectures, global routing, locality, replication and failover
- [ ] 079 — Backup, restore, RPO, RTO, disaster recovery and recovery testing

### Phase 08 — Reliability, security and observability

- [ ] 080 — Metrics, structured logs, traces and correlation IDs
- [ ] 081 — Prometheus, Grafana, time-series monitoring and alerting
- [ ] 082 — OpenTelemetry, instrumentation, exporters and telemetry pipelines
- [ ] 083 — Distributed tracing, sampling and critical-path analysis
- [ ] 084 — SLIs, SLOs, SLAs, error budgets and burn-rate alerts
- [ ] 085 — Load, stress, spike, soak, capacity and regression testing
- [ ] 086 — Chaos engineering, fault injection, incident response and postmortems
- [ ] 087 — Authentication, authorization, OAuth/OIDC, RBAC and least privilege
- [ ] 088 — Encryption in transit/at rest, certificates, secrets and key rotation
- [ ] 089 — Zero trust, workload identity, tenant isolation and network boundaries
- [ ] 090 — Threat modeling, abuse prevention, privacy, compliance and cost/operability reviews

### Phase 09 — Telecom system design

- [ ] 091 — Telecom network architecture, control plane and user plane
- [ ] 092 — Subscriber data functions: HLR, HSS, UDM, UDR; role differences and public standards
- [ ] 093 — Distributed LDAP-based subscriber data management and schema design
- [ ] 094 — Large-scale subscriber provisioning, validation and idempotent operations
- [ ] 095 — Subscriber audit, reconciliation, divergence detection and repair
- [ ] 096 — Cross-vendor schema translation, transformation and validation
- [ ] 097 — Subscriber and platform migration, synchronization, cutover and rollback
- [ ] 098 — Distributed TTCN-3 test execution, scheduling, adapter interfaces and results
- [ ] 099 — Cloud-native telecom architecture, network attachments, availability and observability
- [ ] 100 — AI-assisted telecom testing, performance regression analysis and operations

### Phase 10 — AI system design

- [ ] 101 — ML lifecycle, data pipelines, feature stores and model registries
- [ ] 102 — Training, inference and batch/online serving architectures
- [ ] 103 — CPU/GPU architecture, accelerator utilization, memory hierarchy and bandwidth
- [ ] 104 — Distributed training, data/model/pipeline parallelism and checkpointing
- [ ] 105 — Inference serving, batching, caching, throughput and latency
- [ ] 106 — Embeddings, vector search, indexes and vector databases
- [ ] 107 — Retrieval-augmented generation: ingestion, retrieval, reranking and evaluation
- [ ] 108 — LLM application architecture, context management, evaluation and guardrails
- [ ] 109 — AI agents, tool interfaces, workflow orchestration, state and observability
- [ ] 110 — Memory-efficient AI, quantization, model compression, KV cache and cost trade-offs

## Phase 11 — System design case studies

These are independent design exercises, not claims about the exact internal architecture of a company.

| Design exercise | Concepts to apply |
|---|---|
| URL shortener | ID generation, collisions, caching, read/write capacity |
| Rate-limiting service | Distributed counters, fairness, concurrency |
| File storage and sharing | Object storage, metadata, synchronization, versioning |
| Search and autocomplete | Indexing, prefix search, ranking, ingestion |
| Real-time messaging | WebSockets, delivery semantics, ordering, presence |
| Notification platform | Queues, workers, retries, deduplication |
| Social feed | Fan-out on read/write, caching, ranking |
| Video streaming service | Encoding pipeline, object storage, CDN, adaptation |
| Ride-matching and map system | Geospatial indexes, streaming locations, matching |
| Order and payment processing | Idempotency, transactions, reconciliation, Sagas |
| Distributed job scheduler | Work queues, leases, recovery, fairness |
| Metrics and logging platform | Telemetry ingestion, streaming, retention, alerting |
| Subscriber database migration | LDAP, mapping, incremental sync, audits, cutover |
| TTCN-3 test execution platform | Distributed workers, artifacts, orchestration, monitoring |
| AI inference and analysis platform | Model serving, batching, retrieval, resource budgets |

### Design workflow

1. Define scope, users, functional requirements and quality objectives.
2. Estimate workload rates, storage growth, concurrency and latency budget; label assumptions.
3. Define APIs, protocols and data model.
4. Draw a baseline architecture and trace the data flow.
5. Analyze bottlenecks, scaling limits, consistency and failure cases.
6. Compare alternatives, document the selected design and rejected options.
7. Describe security, monitoring, deployment, cost and recovery.
8. Define a test strategy and explicit acceptance criteria.
9. Identify unresolved issues and future improvements.

Illustrative baseline architecture (not a production reference architecture):

```mermaid
flowchart TD
    C[Client] --> LB[Load balancer]
    LB --> A1[Application A]
    LB --> A2[Application B]
    A1 --> D[(Primary database)]
    A2 --> D
    A1 --> K[(Cache)]
    A2 --> K
    D --> R[(Replica)]
    A1 --> Q[Message queue]
    A2 --> Q
    Q --> W[Background worker]
```

Study question: Which components can fail independently, what happens to in-flight work, and which require additional redundancy?

## Phase 12 — Engineering blog studies

Use first-party engineering publications as the primary evidence for industry practices. Each study should connect a documented problem to the concepts in this curriculum. Historical articles describe a system at the time of publication, not necessarily its current design.

### Engineering publications

| Publication | Topics to explore |
|---|---|
| [Amazon Builders' Library](https://aws.amazon.com/builders-library/) | Retries, resilience, workload isolation, architecture and operations |
| [Google SRE resources](https://sre.google/books/) | Reliability, monitoring, error budgets, capacity and incident response |
| [Netflix TechBlog](https://netflixtechblog.com/) | Distributed caching, streaming, microservices, resilience and data platforms |
| [Uber Engineering](https://www.uber.com/us/en/blog/engineering/) | Real-time systems, microservices, geospatial systems, messaging and infrastructure |
| [The Airbnb Tech Blog](https://medium.com/airbnb-engineering) | Location systems, data infrastructure, search and service architecture |
| [Engineering at Meta](https://engineering.fb.com/) | Storage, large-scale networking, infrastructure, privacy and AI systems |
| [Cloudflare Blog](https://blog.cloudflare.com/) | DNS, edge networking, proxies, security, performance and incident analysis |
| [Stripe Engineering](https://stripe.dev/blog/topic/engineering) | API design, integrations, financial-system reliability and developer platforms |
| [LinkedIn Engineering](https://www.linkedin.com/blog/engineering) | Data streaming, graphs, search and distributed infrastructure |
| [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/) | Architecture styles, reference designs and cloud trade-offs |

### Initial reading list

| Planned study | Primary source | Concepts to extract |
|---|---|---|
| [ ] EB-001 | [Making retries safe with idempotent APIs — Amazon](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) | Request identity, retry safety, API contracts (065) |
| [ ] EB-002 | [Addressing Cascading Failures — Google SRE](https://sre.google/sre-book/addressing-cascading-failures/) | Overload, backpressure, load shedding (063, 086) |
| [ ] EB-003 | [Announcing EVCache — Netflix](https://netflixtechblog.com/announcing-evcache-distributed-in-memory-datastore-for-cloud-c26a698c27f7) | Distributed caching, TTL, database offload (056–058) |
| [ ] EB-004 | [Evolution of Application Data Caching: From RAM to SSD — Netflix](https://netflixtechblog.com/evolution-of-application-data-caching-from-ram-to-ssd-a33d6fa7a690) | Storage economics, cache hierarchy (021, 057) |
| [ ] EB-005 | [Introducing Domain-Oriented Microservice Architecture — Uber](https://www.uber.com/us/en/blog/microservice-architecture/) | Domain boundaries, dependency management (048) |
| [ ] EB-006 | [Disaster Recovery for Multi-Region Kafka — Uber](https://www.uber.com/us/en/blog/kafka/) | Multi-region messaging, recovery and replication (060, 078–079) |
| [ ] EB-007 | [Mapping the World — Airbnb](https://medium.com/airbnb-engineering/mapping-the-world-a631a96a3b3a) | Location representation and geographic relationships (case study) |
| [ ] EB-008 | [Designing robust and predictable APIs with idempotency — Stripe](https://stripe.com/blog/idempotency) | Safe retries and mutation semantics (016, 065) |
| [ ] EB-009 | [Cloudflare outage on November 18, 2025](https://blog.cloudflare.com/18-november-2025-outage/) | Blast radius, configuration propagation, failure prevention (009, 086) |
| [ ] EB-010 | [Code Orange: Fail Small — Cloudflare](https://blog.cloudflare.com/fail-small-resilience-plan/) | Fault isolation and resilience improvement (064, 077, 086) |

The checklist above records planned readings, not books or articles already reviewed. Add new articles as the related concepts are learned.

## Foundational books, papers and standards

Use these alongside engineering articles for formal definitions and foundational mechanisms.

| Resource | Focus |
|---|---|
| Designing Data-Intensive Applications — Martin Kleppmann | Storage, replication, transactions and distributed data |
| Distributed Systems — Maarten van Steen and Andrew S. Tanenbaum | Distributed computing foundations |
| Computer Networking: A Top-Down Approach — Kurose and Ross | Network communication |
| Operating Systems: Three Easy Pieces — Remzi and Andrea Arpaci-Dusseau | OS, concurrency and persistence |
| Site Reliability Engineering — Google | Reliability and operations |
| Software Architecture in Practice — Bass, Clements and Kazman | Quality attributes and architecture evaluation |
| Dynamo: Amazon's Highly Available Key-value Store | Replication, partitioning and availability |
| In Search of an Understandable Consensus Algorithm (Raft) | Consensus and replicated state machines |
| Time, Clocks, and the Ordering of Events in a Distributed System — Leslie Lamport | Logical time and event ordering |
| Spanner: Google's Globally-Distributed Database | Distributed transactions and clock uncertainty |
| [IETF RFC Editor](https://www.rfc-editor.org/) | Network protocols, HTTP, TLS, LDAP and related standards |
| [3GPP specifications](https://www.3gpp.org/specifications) | Public telecom architecture and protocol specifications |
| [ETSI](https://www.etsi.org/) | Telecom standards, including TTCN-3 |

For individual notes, cite the precise edition, paper, specification number and revision used rather than relying only on this bibliography. Prefer original papers, official specifications and official project documentation.

## Documentation standards

### Concept note template

Each concept note should be self-contained enough to revisit later.

```markdown
# NNN — Concept name

Status: Planned / In progress / Studied / Reviewed
Date:
Prerequisites:

## 1. Definition and terminology
## 2. Problem and motivation
## 3. Architecture and component responsibilities
## 4. Internal working and request/data flow
## 5. Algorithms, formulas and worked example
## 6. Design alternatives and trade-offs
## 7. Scalability, performance and resource usage
## 8. Failure modes, recovery and consistency
## 9. Security, observability and operational concerns
## 10. Real-world engineering examples
## 11. Verification and testing strategy
## 12. Optional Linux experiment
## 13. Key takeaways and review questions
## 14. References

## License and disclaimer

- [CC BY 4.0](LICENSE) — original documentation, explanatory notes and diagrams.
- [MIT License](LICENSE-CODE) — independently developed source code, scripts and examples.
- [Disclaimer and licensing scope](DISCLAIMER.md) — independent personal work; provided as-is; verify before use; third-party rights and existing licenses remain intact.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository is maintained as part of my independent learning and practical exploration of system design and software architecture.
```

If a heading does not apply, explain why or omit it; do not fill notes with generic content. For example, fault tolerance notes require failure scenarios, while capacity estimation requires units, assumptions and worked calculations.

### Engineering article review template

- **Source:** title, company, author, original URL, publication date and review date.
- **Problem:** what requirement or limitation motivated the design?
- **Constraints:** workload, scale, latency, reliability and resources (only numbers supported by the source).
- **Architecture:** components and interfaces, with an original diagram if useful.
- **Mechanisms:** algorithms, request paths, storage models and operational behavior.
- **Decisions:** why the approach was chosen, alternatives actually reported, and their trade-offs.
- **Results:** measured outcomes with units, baseline and context if reported.
- **Limitations:** what the article does not disclose, and what remains uncertain.
- **My analysis:** independently derived conclusions and alternative designs, clearly labeled as such.
- **Application:** lessons for other systems, including telecom and distributed testing.
- **Further reading:** related concept IDs and primary sources.

### Architecture decision record template

For every important decision, record an ID, date, status, requirements and context, options considered, chosen option, rationale, consequences, risks and validation plan. Revisit the decision when requirements change.

### Evidence and diagram rules

- Separate documented facts, assumptions, original analysis, hypothetical designs and laboratory measurements.
- Attribute each claim about a company's implementation or measured performance to its source.
- Do not reproduce articles or proprietary company diagrams. Write original explanations and draw original explanatory diagrams.
- Date articles and technical specifications; do not assume published systems are unchanged.
- Make request direction, data ownership, synchronous versus asynchronous boundaries, replicas and failure domains explicit.
- Record units, workload assumptions, measurement methodology and version information whenever relevant.
- Keep this a public-safe independent repository; use synthetic data and public documentation, never confidential employer materials, internal diagrams, credentials or subscriber/customer data.

## Linux Mint setup and Git workflow

Install the essential tools if not already installed:

```bash
sudo apt update
sudo apt install git curl
```

Clone the repository into the personal workspace:

```bash
mkdir -p ~/workspace/learning
cd ~/workspace/learning
git clone https://github.com/imramakrishnak/system-design-learning.git
cd system-design-learning
```

Configure the requested Git commit identity (global settings affect other local repositories as well):

```bash
git config --global user.email "93928324+imramakrishnak@users.noreply.github.com"
git config --global user.name "Ramakrishna Kommineni"

git config --get user.email
git config --get user.name
```

The repository commands below assume GitHub authentication is configured and the repository has an initial branch. Copy this README.md into the cloned repository root, then:

```bash
git status
git add README.md
git commit -m "docs: establish system design learning roadmap"
git push -u origin HEAD
```

For subsequent concept notes, create the directory and add one focused change at a time:

```bash
mkdir -p 01-fundamentals
# After writing the topic note and updating the curriculum checklist:
git add 01-fundamentals/001-introduction-to-system-design.md README.md
git diff --cached
git commit -m "docs: explain system design fundamentals"
git push
```

Suggested commit messages:

- `docs: explain database replication and consistency`
- `docs: analyze Uber domain-oriented microservices`
- `design: document subscriber migration architecture`
- `lab: record load-balancing experiment results`
- `docs: review failure modes and update references`

All README.md files, including future phase and case study indexes, should end with the Author section shown below.

## Author

**Ramakrishna Kommineni** — [GitHub](https://github.com/imramakrishnak)

This repository is maintained as part of my independent learning and practical exploration of system design and software architecture.
