# DSRA-survey
This repository provides a reference for the Data Space Reference Architecture (DSRA) survey. DSRA consists of a multi-view formalization of the data space concepts, that have been scouted and organized based on a Systematic Literature Review.

Data spaces enable trusted and interoperable data exchange between federated participants across organizational boundaries. Such a paradigm comes with challenges that have been sparsely addressed mainly by industrial consortia and EU-funded organizations, addressing a challenge at a time and delivering layers of specifications, naming conventions and domain-dependent implementations.
As a result, early adopters had to comply to de-facto standards while retaining their reluctance over the idea of allowing cross-organizational data exchange in a competitive scenario. In parallel, applicability to other technologies such digital twins and federated learning is underexplored, as it requires a technological choice already at early stages of architectural design.
We propose a **Data Space Reference Architecture (DSRA)** consisting of a multi-view formalization of the data space concepts, that have been scouted and organized based on a Systematic Literature Review (SLR). The DSRA is composed of the following views:
* **Domain view**: models the domain entities of the twin and their relationships as a UML class diagram.
* **Behavioral view**: documents runtime interactions as UML sequence diagrams for the reference use cases.
* **Component view**: refines domain entities entities into software component types, together with their ports, provided interfaces and connectors, organised in tier and shared-data styles.
* **Deployment view**: establishes explicit mappings from allocated elements to both the component structures of the component view and the functional specifications of the behavioral view.
* **Data management view**: formalizes the mapping of Big Data management aspects (in terms of data ingestion, processing, storage, consumption and governance) to the architectural components addressing them.


## Research team and objective
### About us
The DataLab Research Team has long been involved in Data Spaces research, covering multi-faceted aspects of this innovative paradigm and its integration with other relevant technologies and application domains.

### Our goal
The aim of this research is to develop a fully technology-agnostic reference architecture for Data Spaces, paving the way to rigorous scientific contributions and supporting practitioners in designing and developing effective Data Spaces systems.

### Contacts
For inquiries refer to the email addresses reported below.
| Name | Role | Email |
| --- | --- | --- |
| Cristian Martella | Author | cristian.martella@unisalento.it |
| Antonella Longo | Supervisor | antonella.longo@unisalento.it |

## Contents
* [Data spaces taxonomy](docs/ds_taxonomy.md)
* [DSRA views](docs/dsra_views.md)
