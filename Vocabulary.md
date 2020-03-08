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

# Provider

An organization that publishes and curates research [dataset](#Dataset) available in the ADRF framework.

Subclassed from [FOAF:Organization](http://xmlns.com/foaf/spec/#term_Organization).

# Author

An author of a [research publication](#ResearchPublication) that uses [datasets](#Dataset) for research. 
May be an analyst from an agency or a researcher from academia.

Subclassed from [FOAF:Person](http://xmlns.com/foaf/spec/#term_Person).

# ResearchPublication

A research publication (aka, scholarly article) that uses [datasets](#Dataset) for research.

Subclassed from [FaBiO:ResearchPaper](https://sparontologies.github.io/fabio/current/fabio.html#d4e5233).

# Topic

A topic used for search and discovery of [research publications](#ResearchPublication).

Subclassed from [madsrdf:Topic](http://id.loc.gov/ontologies/madsrdf/v1.html#Topic)

---
(TODO)

# Data_Steward 

A user of the ADRF framework, nominated by the [data provider](#Provider), who is responsible for reviewing project requests for a given [dataset](#Dataset) and exports from projects using it; who also provides descriptions of columns in the tables within that [dataset](#Dataset).

# Data_Steward_Organization

The organization of the ADRF framework user who is the designated [data steward](#Data_Steward) for a given [dataset](#Dataset).