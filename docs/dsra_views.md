# DSRA views

## Domain view
The domain view of a data space divides its architecture into three main areas: the role hierarchy, the technical core, and the trust and governance plane. At the top of the governance plane, the GovernanceAuthority establishes ecosystem rules via defineRules, validates software integrity via certifyConnectors, and certifies participant SelfDescription records that document security profiles and compliance status. It also mandates a TrustAnchor, which handles core identity validation through issueParticipantCredential and verifyIdentity.

<img width="701" height="758" alt="unnamed" src="https://github.com/user-attachments/assets/658c0645-27c8-4af0-b6d7-f99f6b317ba1" />

The role hierarchy is anchored by the abstract Participant class, which includes the participantId and selfDescription attributes alongside the joinDataSpace method. Every participant holds a single IdentityWallet to manage credentials using storeCredential and presentCredential. Three concrete roles inherit from Participant. An Intermediary facilitates network exchanges with brokerExchange, a Provider publishes offerings and sets rules via publishAsset and defineUsagePolicy, and a Consumer interacts with the ecosystem through searchCatalog, requestContract, and consumeData.

Both providers and consumers operate a Connector to execute technical interactions and enforce data sovereignty. The Connector provides core operational capabilities through exposeAsset, negotiateContract, enforcePolicy, and transferData. To maintain semantic interoperability across different participant implementations, the Connector relies on a Vocabulary component that contains a semanticModel attribute and aligns data definitions using mapSemantics.

Exchangeable resources are modeled by the base Asset class, which carries generic metadata and specializes into either a DataAsset containing a dataOffering or a ServiceAsset containing a serviceOffering. Each Connector exposes one or more assets, and every asset is governed by a single UsagePolicy. This policy defines postObligation and usageConstraints attributes that encode into a Contract containing metadata, which participant connectors formally negotiate before any data exchange occurs.

Resource discovery and auditability rely on cataloging and logging components. Connectors register asset descriptions with a local Catalog that supports registerAsset and query operations. These local catalogs feed into a FederatedCatalog, which consolidates network listings via aggregateCatalogs so consumers can query it directly to discover available assets. During and after data transfers, connectors report usage events to a ClearingHouse, which maintains operational compliance across the data space through logTransaction and certifyConformity.



## Behavioral view
The behavioral view illustrates how a federated data space orchestrates a secure data exchange. The process begins when a Consumer sends a query request to its local Consumer Connector, which then dispatches a search offerings message to the Federated Catalog. After receiving a list of matching Assets, the Consumer Connector submits a contract offer to the Provider Connector.

Before finalizing the agreement, the Provider Connector extracts the Consumer's identity and sends a verify credentials request to the Trust Anchor. The Trust Anchor responds with a validated identity and the Consumer's security profile. The Provider Connector then internally executes a process to validate the usage policy, returns a signed Contract to the Consumer Connector, and records the agreement by transmitting a contract log event to the Clearing House.

Once the contract is formalized, the Consumer Connector sends a data request to the Provider Connector. The Provider Connector applies internal usage control mechanisms to enforce the agreed policy and executes the data transfer. Finally, the Consumer Connector reports a usage log event to the Clearing House, which supplies conformity evidence to the Trust Anchor to maintain ongoing compliance and system integrity.

<img width="1009" height="821" alt="dsra_behavioral_view" src="https://github.com/user-attachments/assets/b5b5fb3b-0cba-46e6-bf9b-4e74802d72e2" />


## Component view
Combining the domain and behavioral views produces the component view, which partitions the structural architecture of a data space ecosystem into four interconnected system domains. Inside the Governance and Trust System, a GovernanceAuthority component mandates a TrustAnchor through a dedicated Governance API.

Core transactional capabilities reside within the Participant System, where a Provider or Consumer Application interacts with a central Connector by publishing to a Connector Data and Contract API. To maintain secure authentication, the Connector integrates with an internal IdentityWallet through an Identity Wallet API. This IdentityWallet then subscribes to the Trust and Identity API exposed by the TrustAnchor to validate cryptographic credentials.

For resource discovery and structural alignment, the Connector interfaces with the Catalog and Metadata System, which contains the Vocabulary, Catalog, and FederatedCatalog components. During these interactions, the Connector subscribes to the Vocabulary API while both publishing to and subscribing from the Catalog API. Finally, to guarantee traceability, the Connector publishes transaction records to the Clearing and Audit API exposed by the ClearingHouse inside the Audit and Clearing System.

<img width="1207" height="645" alt="dsra_component_view" src="https://github.com/user-attachments/assets/e38b417d-e703-45b6-96ba-9d4bff58b6a1" />

## Deployment view

### DepV notation
Existing software architecture notations do not adequately capture the requirements of complex digital ecosystems that combine data spaces and digital twins across the edge-cloud continuum. Specifically, these notations cannot derive admissible placements from component and behavioral views, nor do they provide a vocabulary to describe what each function continues to deliver when a communication link fails. The proposed DepV deployment view adopts the core concepts of node, link, and allocation from existing notations while adding explicit coupling to other views and per-function degradation semantics.

This view specializes the deployment style of the Views and Beyond allocation viewtype, which maps software elements onto the hardware elements of a computing platform. DepV extends that framework by introducing attributes and rules that govern placement decisions. It also establishes explicit mappings from allocated elements to both the structural elements of the component view and the functional specifications of the behavioral view.

The deployment view is structured at two distinct levels. At the type level, it remains domain-agnostic and prescribes the element taxonomy, including element kinds, attributes, notation conventions, structural well-formedness rules, node type definitions, and cardinality constraints. At the instance level, those node types are realized as concrete nodes with measured envelopes, links are assigned specific protocols and budgets, and software components are allocated to them.

Given components and connectors $(C, K)$ and behavioral functions $F$, a deployment view DepV is defined as the tuple

*DepV* = {*NT*, *N*, *L*, *P*, α, Δ}

Here, $NT$ is the set of stereotyped node types with multiplicities, $N$ is the set of nodes with resource envelopes *E(n)*, *L* is the set of links, *P* partitions nodes into disjoint participants, α: *C* → *N* allocates each component to a node, and *Δ* maps each link to a partial degradation function Δ(ℓ): *F* ⇀ *V*.
At the type level, nodes are replaced by node types.

An execution node hosts components within a resource envelope *E(n)* that bounds processing, memory, and energy or thermal limits, while a multiplicity of × *N* denotes replication. The allocation *α* is total and functional, meaning every component runs on exactly one node without being split. Each link specifies a protocol, a network class, a quantitative budget covering latency and capacity, and an ownership attribute. Nodes under one party's control form a participant, while nodes outside all participants are external services. Links crossing between participants or to external services are boundary links marked «boundary» and are governed by a data space connector.

Every link carries a per-function degradation annotation defining system behavior during a partition. Unlisted functions remain unaffected, while affected functions map to one of four extensible values. Under fail-stop, the function halts completely, whereas degrade reduces quality while noting what is lost. Under defer, delivery is delayed using a sender-side buffer, and quorum ≥ *k* requires at least *k* replicated instances to report within the observation window.

DepV adapts UML deployment diagrams by drawing nodes as solid boxes containing their allocated components, replicated node types as stacked boxes, participants as dotted regions, and external services as dashed boxes. Links appear as arrows labeled above with protocol, class, and ownership, and below with per-function degradation lines. Boundary links replace ownership with «boundary», and protocols are omitted at the type level or when not yet fixed.

<img width="600" height="680" alt="unnamed" src="https://github.com/user-attachments/assets/c4996d55-e332-45bb-a8c5-39ac527486e7" />

### Type-level DepV for DSRA
The deployment view maps architectural components to the machines executing them, capturing machine properties, link characteristics, and system behavior during link failures. The type-level DepV architectural layout divides administrative responsibilities into five boundary regions: the Governance Authority, the Consumer Organization, the Provider Organization, the Catalog Intermediary, and the Audit Intermediary.

<img width="1098" height="628" alt="unnamed" src="https://github.com/user-attachments/assets/84df67f2-95ac-4160-b257-0ce2685b7ef8" />

Both the Consumer and Provider domains separate execution into two environments to decouple asset-oriented services from connector logic. Each participant deploys a resource-constrained Edge Node at the network perimeter to host the Connector and IdentityWallet, isolating gateway operations, contract negotiation, and credential management at the security boundary. Application logic is offloaded to a dedicated, replicated Application Server or virtual machine that runs the Consumer Application or Provider Application. This topology prevents application workloads from exhausting edge resources and insulates internal enterprise systems from external traffic.

The remaining three regions deploy server-grade or cloud-scale Remote Nodes to host shared data space services. The Governance Authority operates a server or security enclave hosting the GovernanceAuthority and TrustAnchor components to manage root credentials and policy mandates. The Catalog Intermediary runs a regional or cloud Remote Node hosting the Vocabulary, Catalog, and FederatedCatalog components for semantic mapping and asset discovery. Similarly, the Audit Intermediary hosts the ClearingHouse on a regional or cloud Remote Node to maintain a ledger for transaction and usage control logging.

Communication across the ecosystem relies on owned internal links and inter-participant boundary links. Within a participant domain, an owned site-network link connects the Edge Node to the Application Server. On the consumer side, this internal link enforces fail-stop semantics for query requests and defer semantics for data ingestion, while the provider's internal data fetch link operates under fail-stop rules. All cross-participant exchanges traverse wide-area network paths marked with the «boundary» stereotype to make organizational data crossings explicit.

Each boundary link includes per-function degradation annotations $\Delta$ to specify behavior during network partitions. Links connecting Consumer and Provider Edge Nodes to the Governance Authority enforce verification: fail-stop semantics so unverified transactions halt immediately upon failure. Links to the Catalog Intermediary carry discovery: degrade annotations, allowing participants to query locally cached metadata if wide-area connectivity drops. Finally, links to the Audit Intermediary specify logging: defer semantics, relying on sender-side message buffers within the Connectors to store audit logs and retransmit them once connectivity returns.


## Data management view

### Data management requirements
Data management encompasses the practices, architectural mechanisms, and governance policies required to handle data across its entire lifecycle, from initial ingestion and processing to storage, analytical consumption, and archival. Big Data (BD) architectures typically organize these stages into distinct functional layers.

At the entry point, the **data ingestion** layer connects internal and external data sources to feed the system while managing the protocols for both static data batches and dynamic data streams. The **data processing** layer then computes, transforms, and analyzes raw inputs to extract value through aggregations, harmonization pipelines, ETL jobs, and machine learning algorithms. Ingested and processed data are persisted in the **data storage** layer, which provides scalable environments capable of accommodating diverse formats and levels of structure.

To make this information actionable, the **data consumption** layer delivers processed, high-value data to users and downstream applications via business intelligence interfaces, dashboards, and ad-hoc querying. Operating across all of these stages, the cross-cutting **data governance** layer ensures data quality, manages security and access controls, organizes metadata catalogs, tracks data lineage, and orchestrates automated pipelines. Each of these layers can be further decomposed into specific capabilities, with an analysis of recent literature yielding 31 key requirements organized accordingly and reported in the following table.

| Layer | ID | Requirement | Description |
| :--- | :--- | :--- | :--- |
| Data Ingestion | R1 | Interoperable Source Connectivity | Connect heterogeneous internal and external sources through interoperable interfaces. |
| Data Ingestion | R2 | Low-Latency Stream Ingestion | Ingest continuous, high-velocity streams with low latency, so data is processed as it arrives. |
| Data Ingestion | R3 | Periodic Batch Ingestion | Ingest large periodic loads in batches, supporting both incremental and full refresh. |
| Data Ingestion | R4 | Metadata-Driven Ingestion | Make ingestion metadata-driven, so new sources and schema changes need little manual intervention. |
| Data Ingestion | R5 | Automated Transfer Monitoring | Track and automate data transfers, including monitoring of movement into, within and out of the system. |
| Data Processing | R6 | Hybrid Batch-Stream Processing | Support both batch and stream processing paradigms. |
| Data Processing | R7 | Partitioned Distributed Execution | Distribute workloads across clustered resources with partitioning, to avoid I/O and communication bottlenecks. |
| Data Processing | R8 | Scalable ML and Analytics | Run complex analytical and machine learning algorithms at scale, not only simple aggregations. |
| Data Processing | R9 | Reusable Transformation Models | Define transformation (ETL) processes in a generic, reusable model. |
| Data Processing | R10 | Distributed Fault Tolerance | Provide fault tolerance under distributed execution. |
| Data Processing | R11 | Multi-Model Data Processing | Handle multi-model data (relational, graph, document, key-value) in one processing scope. |
| Data Storage | R12 | Schema Multi-Format Storage | Accept structured, semi-structured and unstructured data without a fixed upfront schema. |
| Data Storage | R13 | Horizontal Storage Scalability | Scale storage horizontally with data volume. |
| Data Storage | R14 | Raw-Curated Storage Separation | Keep raw storage separate from curated analytical access, combining the strengths of warehouses and lakes. |
| Data Storage | R15 | Discoverability and Schema Inference | Make stored datasets discoverable and explorable, including schema inference. |
| Data Storage | R16 | Cross-Store Consistency | Maintain consistency and interoperability across stores, with metadata management. |
| Data Consumption | R17 | Semantic BI and Reporting | Serve BI and reporting from a semantic or ontology-driven dimensional model. |
| Data Consumption | R18 | Cross-Model Ad-Hoc Querying | Support ad-hoc analytical queries across heterogeneous data models. |
| Data Consumption | R19 | Real-Time Analytics Delivery | Deliver real-time analytical results, with analytics applied as data arrives. |
| Data Consumption | R20 | Efficient Metadata Querying | Return query results over large metadata catalogs efficiently, for analytical query processing. |
| Data Consumption | R21 | Use Case-Driven Platform Design | Derive analytics platform requirements systematically from the analytics use cases. |
| Data Governance | R22 | Multi-Dimensional Data Quality | Ensure data quality on the dimensions of accuracy, completeness, consistency, timeliness and accessibility. |
| Data Governance | R23 | Contextual Quality Assessment | Assess quality in context, for the intended use, at BD scale. |
| Data Governance | R24 | Attribute-Based Access Control | Enforce security through dynamic, attribute-based access control. |
| Data Governance | R25 | Lifecycle Confidentiality | Protect confidentiality across the data lifecycle. |
| Data Governance | R26 | Regulatory Compliance and Privacy | Meet compliance and privacy obligations through governance. |
| Data Governance | R27 | Metadata Cataloging | Catalogue metadata describing datasets and their processes. |
| Data Governance | R28 | Data Lineage and Provenance | Track data lineage and provenance. |
| Data Governance | R29 | Governance-Driven Orchestration | Orchestrate automated pipelines through governance rules across domains. |
| Data Governance | R30 | Federated Domain Governance | Apply governance federally, with ownership by domain. |
| Data Governance | R31 | Cross-Layer Governance Enforcement | Apply the cross-cutting requirements to every layer, as in reference architectures for BD systems. |

### Mapping
The data management view formalizes how big data management aspects map to the architectural components that address them, accounting for the specific requirements of data exchange between participants in a data space implementing digital services. This view is structured as a matrix diagram that links data space domain components to the big data requirements they fulfill.

<img width="903" height="1022" alt="unnamed" src="https://github.com/user-attachments/assets/3961d277-5c8b-48fa-909f-a614a2fe542c" />

This mapping demonstrates that data space and big data architectures are fundamentally complementary blueprints. A standalone big data platform provides the horizontally scalable storage, raw-curated separation, fault-tolerant distributed compute, and analytical engines needed to satisfy requirements R7, R10, R13, and R14, while fully realizing partially addressed ingestion, processing, and consumption capabilities. In turn, the data space domain model supplies the decentralized trust anchors, executable usage policies, federated catalogs, and clearing mechanisms required to extend big data governance requirements R24 through R30 seamlessly across independent legal entities.

Consequently, architecting a sovereign, large-scale analytical ecosystem requires coupling participant-level big data platforms directly behind the data space Connector. In this arrangement, internal lakehouses and distributed engines serve as the execution substrate, while the data space plane governs cross-organizational discovery, semantic alignment, and verifiable compliance.

[Return to index](../README.md)
