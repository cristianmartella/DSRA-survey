# Data Spaces taxonomy

An open problem highlighted by literature is the absence of a unified terminology for data spaces. To overcome this gap, a common vocabulary synthesized from literature is collected in the following table.

| Category | Term | Description |
| :--- | :--- | :--- |
| **Core Role** | Participant | The umbrella term for any legal entity (organization or individual) that joins a DS under its governance rules and trust framework. |
| **Core Role** | Provider | A participant that makes data or services (an "asset") available to others, typically via a software connector, attaching usage policies that enforce data sovereignty. |
| **Core Role** | Consumer | A participant that retrieves and uses assets from providers; "provider/consumer" (IDS, transaction-oriented) and "provider/user" (ecosystem literature) are used interchangeably across sources. |
| **Core Role** | Intermediary | A (usually) third-party actor that organizes assets sharing between one or multiple providers and consumers. |
| **Core Role** | Governance authority | The body defining and enforcing the rulebook (admission, policy schemas, certification criteria, dispute resolution) that the participants delegate authority to; it also evaluates and certifies participants, connectors, and other components against defined security and conformance levels; conceptually distinct from any participant role. |
| **Building Blocks** | Building block | A standardized, reusable capability of a DS (e.g., identity, catalog, usage control) that can be composed into an implementation. |
| **Building Blocks** | Connector | The core software component that participants deploy to enter the DS; exposes assets on the provider side, retrieves them on the consumer side, negotiates contracts, and is the enforcement point for usage policies. |
| **Building Blocks** | Asset | The unit of data or service a provider makes discoverable and contractible through its connector, wrapped with metadata and usage conditions. Also referred to as "offering". |
| **Building Blocks** | Self-description | A machine-readable, standardized description of a participant or component (what it offers, its security profile, its compliance status) that other participants and the federation services can verify. |
| **Building Blocks** | Federated catalog | The component that indexes connectors' self-descriptions and asset metadata so consumers can discover offers across the DS; catalog interoperability is typically built on W3C DCAT (and its application profiles) as the descriptive vocabulary. Also referred to as "metadata broker". |
| **Building Blocks** | Usage policy enforcement | The capability that makes data sovereignty operational: machine-readable usage policies (e.g., ODRL-style terms) attached to an asset and enforced after delivery by the connector and its policy engines. |
| **Building Blocks** | Clearing house | The governance component that records, validates, and settles contract execution and data transactions between participants, providing the audit trail required for accountability and billing in an ecosystem. |
| **Building Blocks** | Federated services | The set of shared services (catalog, identity, compliance, sovereign exchange) that bind individual participant deployments into one governed DS; the Gaia-X "federator" concept, mirrored in IDS as the central infrastructure services around the connectors. |
| **Building Blocks** | Semantic layer | The shared ontologies and vocabularies that make exchanged data interpretable across domains. |
| **Building Blocks** | Data governance architecture | The ensemble of policies, roles, and architectural components ensuring ethical, transparent, and controlled access and use of data within the DS. |
| **Trust Framework** | Trust Layer | The overarching rulebook and the infrastructure that makes participants willing to exchange sovereign data; it combines identity assurance, certified components, verified self-descriptions, and governance authority; defining and central feature of European DS implementations. |
| **Trust Framework** | Trust anchor | The cryptographically rooted entry point of the trust chain where a root authority (root certificate/identity), participant identities and component certificates are derived and verified, so that any participant can validate any other without prior bilateral trust. |
| **Trust Framework** | Identity provider | The service that issues and verifies digital identities of participants (and their connectors) against the trust anchor, enabling single sign-on of trust across the DS rather than per-pair registration. Also referred to as "identity federation". |
| **Trust Framework** | Dynamic Attribute Provisioning Service (DAPS) | The IDS-specific component issuing short-lived, attribute-based (X.509) certificates to connectors, so that a connector's current security posture and attributes, and not just its static identity, are attested at connection time. |
| **Trust Framework** | Certified component | A component that has been certified by the governance authority of the DS; only certified components should be admitted to the ecosystem, making certification the gatekeeper of the trust framework. |
| **Trust Framework** | Identity wallet | Verifiable credentials consist of tamper-evident, participant-presentable credentials (Gaia-X "identity wallet" direction) that carry claims about entity attributes and compliance, and can be verified against the trust anchor. |
| **Trust Framework** | Distributed-ledger trust mechanisms | Blockchain-backed alternatives for anchoring identities, policies, or transaction records immutably on the ledger; treated as an implementation option for the trust layer rather than a mandatory block. |

[Return to index](../README.md)
