# DSRA views

## Domain view
The domain view of a data space divides its architecture into three main areas: the role hierarchy, the technical core, and the trust and governance plane. At the top of the governance plane, the GovernanceAuthority establishes ecosystem rules via defineRules, validates software integrity via certifyConnectors, and certifies participant SelfDescription records that document security profiles and compliance status. It also mandates a TrustAnchor, which handles core identity validation through issueParticipantCredential and verifyIdentity.

The role hierarchy is anchored by the abstract Participant class, which includes the participantId and selfDescription attributes alongside the joinDataSpace method. Every participant holds a single IdentityWallet to manage credentials using storeCredential and presentCredential. Three concrete roles inherit from Participant. An Intermediary facilitates network exchanges with brokerExchange, a Provider publishes offerings and sets rules via publishAsset and defineUsagePolicy, and a Consumer interacts with the ecosystem through searchCatalog, requestContract, and consumeData.

Both providers and consumers operate a Connector to execute technical interactions and enforce data sovereignty. The Connector provides core operational capabilities through exposeAsset, negotiateContract, enforcePolicy, and transferData. To maintain semantic interoperability across different participant implementations, the Connector relies on a Vocabulary component that contains a semanticModel attribute and aligns data definitions using mapSemantics.

Exchangeable resources are modeled by the base Asset class, which carries generic metadata and specializes into either a DataAsset containing a dataOffering or a ServiceAsset containing a serviceOffering. Each Connector exposes one or more assets, and every asset is governed by a single UsagePolicy. This policy defines postObligation and usageConstraints attributes that encode into a Contract containing metadata, which participant connectors formally negotiate before any data exchange occurs.

Resource discovery and auditability rely on cataloging and logging components. Connectors register asset descriptions with a local Catalog that supports registerAsset and query operations. These local catalogs feed into a FederatedCatalog, which consolidates network listings via aggregateCatalogs so consumers can query it directly to discover available assets. During and after data transfers, connectors report usage events to a ClearingHouse, which maintains operational compliance across the data space through logTransaction and certifyConformity.



## Behavioral view
The behavioral view illustrates how a federated data space orchestrates a secure data exchange. The process begins when a Consumer sends a query request to its local Consumer Connector, which then dispatches a search offerings message to the Federated Catalog. After receiving a list of matching Assets, the Consumer Connector submits a contract offer to the Provider Connector.

Before finalizing the agreement, the Provider Connector extracts the Consumer's identity and sends a verify credentials request to the Trust Anchor. The Trust Anchor responds with a validated identity and the Consumer's security profile. The Provider Connector then internally executes a process to validate the usage policy, returns a signed Contract to the Consumer Connector, and records the agreement by transmitting a contract log event to the Clearing House.

Once the contract is formalized, the Consumer Connector sends a data request to the Provider Connector. The Provider Connector applies internal usage control mechanisms to enforce the agreed policy and executes the data transfer. Finally, the Consumer Connector reports a usage log event to the Clearing House, which supplies conformity evidence to the Trust Anchor to maintain ongoing compliance and system integrity.

## Component view
Combining the domain and behavioral views produces the component view, which partitions the structural architecture of a data space ecosystem into four interconnected system domains. Inside the Governance and Trust System, a GovernanceAuthority component mandates a TrustAnchor through a dedicated Governance API.

Core transactional capabilities reside within the Participant System, where a Provider or Consumer Application interacts with a central Connector by publishing to a Connector Data and Contract API. To maintain secure authentication, the Connector integrates with an internal IdentityWallet through an Identity Wallet API. This IdentityWallet then subscribes to the Trust and Identity API exposed by the TrustAnchor to validate cryptographic credentials.

For resource discovery and structural alignment, the Connector interfaces with the Catalog and Metadata System, which contains the Vocabulary, Catalog, and FederatedCatalog components. During these interactions, the Connector subscribes to the Vocabulary API while both publishing to and subscribing from the Catalog API. Finally, to guarantee traceability, the Connector publishes transaction records to the Clearing and Audit API exposed by the ClearingHouse inside the Audit and Clearing System.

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

### Type-level DepV for DSRA
The deployment view maps architectural components to the machines executing them, capturing machine properties, link characteristics, and system behavior during link failures. The type-level DepV architectural layout divides administrative responsibilities into five boundary regions: the Governance Authority, the Consumer Organization, the Provider Organization, the Catalog Intermediary, and the Audit Intermediary.

Both the Consumer and Provider domains separate execution into two environments to decouple asset-oriented services from connector logic. Each participant deploys a resource-constrained Edge Node at the network perimeter to host the Connector and IdentityWallet, isolating gateway operations, contract negotiation, and credential management at the security boundary. Application logic is offloaded to a dedicated, replicated Application Server or virtual machine that runs the Consumer Application or Provider Application. This topology prevents application workloads from exhausting edge resources and insulates internal enterprise systems from external traffic.

The remaining three regions deploy server-grade or cloud-scale Remote Nodes to host shared data space services. The Governance Authority operates a server or security enclave hosting the GovernanceAuthority and TrustAnchor components to manage root credentials and policy mandates. The Catalog Intermediary runs a regional or cloud Remote Node hosting the Vocabulary, Catalog, and FederatedCatalog components for semantic mapping and asset discovery. Similarly, the Audit Intermediary hosts the ClearingHouse on a regional or cloud Remote Node to maintain a ledger for transaction and usage control logging.

Communication across the ecosystem relies on owned internal links and inter-participant boundary links. Within a participant domain, an owned site-network link connects the Edge Node to the Application Server. On the consumer side, this internal link enforces fail-stop semantics for query requests and defer semantics for data ingestion, while the provider's internal data fetch link operates under fail-stop rules. All cross-participant exchanges traverse wide-area network paths marked with the «boundary» stereotype to make organizational data crossings explicit.

Each boundary link includes per-function degradation annotations $\Delta$ to specify behavior during network partitions. Links connecting Consumer and Provider Edge Nodes to the Governance Authority enforce verification: fail-stop semantics so unverified transactions halt immediately upon failure. Links to the Catalog Intermediary carry discovery: degrade annotations, allowing participants to query locally cached metadata if wide-area connectivity drops. Finally, links to the Audit Intermediary specify logging: defer semantics, relying on sender-side message buffers within the Connectors to store audit logs and retransmit them once connectivity returns.


## Data management view

### Data management requirements

### Mapping
