# ADRF_Ontology

A mid-level ontology to describe [Rich Context knowledge graph](https://coleridgeinitiative.org/richcontext) use cases within the ADRF framework.

# Catalog

A DCAT-compliant *data catalog* of the [datasets](#Dataset) within the ADRF framework.

Subclassed from [DCAT:Catalog](https://www.w3.org/TR/vocab-dcat/#class-catalog).

# Corpus

A corpus of research publications linked to [datasets](#Dataset) within the ADRF framework.

Subclassed from [SKOS:Collection](https://www.w3.org/TR/2009/REC-skos-reference-20090818/#collections).

# Dataset

A collection of tables and their metadata, managed by a responsible party.
This entity is the central focus for representing metadata about data, including information about data use agreements (DUA), annotations, data transfer requests, responsible parties, etc.

Subclassed from [DCAT:Dataset](https://www.w3.org/TR/vocab-dcat/#class-dataset).

# DataProvider

An organization that publishes and curates research [dataset](#Dataset) available in the ADRF framework.

Subclassed from [FOAF:Organization](http://xmlns.com/foaf/spec/#term_Organization).

# Researcher

An author of a [research publication](#ResearchPublication) that uses [datasets](#Dataset) for research. Similar to [analysts](#Analyst) although from outside an agency, typically from academia.

Subclassed from [FOAF:Person](http://xmlns.com/foaf/spec/#term_Person).

# ResearchPublication

A research publication (aka, scholarly article) that uses [datasets](#Dataset) for research.

Subclassed from [FaBiO:ResearchPaper](https://sparontologies.github.io/fabio/current/fabio.html#d4e5233).

---
(TODO)

# Analyst

Staff from within an agency who make use of a [dataset](#Dataset), starting from a topic of interest, then pulling together related publications, data, tools, and examples of analysis to plan and specify the work they need to perform.

# Dataset_Lifecycle

The major processes in the lifecycle of a [dataset](#Dataset), including _ingestion_, _access request/approval_, _data preparation_, _archival_, and _destruction_.

# Data_Steward 

A user of the ADRF framework, nominated by the [data provider](#Data_Provider), who is responsible for reviewing project requests for a given [dataset](#Dataset) and exports from projects using it; who also provides descriptions of columns in the tables within that [dataset](#Dataset).

# Data_Steward_Organization

The organization of the ADRF framework user who is the designated [data steward](#Data_Steward) for a given [dataset](#Dataset).