This repo+wiki presents a mid-level ontology for [linked data](http://linkeddata.org/) within the ADRF framework use cases, based on [*SKOS*](https://www.w3.org/TR/swbp-skos-core-guide/).
Note that ["Turtle"](https://www.w3.org/TR/turtle/) format is used for what people need to read and understand, 
while [*JSON-LD*](https://json-ld.org/) format is used for the data that machines need to process.

Overall, Rich Context provides the *knowledge graph* work associated with ADRF, which gets used for:

  - data catalog, dataset curation, and data governance in ADRF
  - recommendations for analysts (e.g., *meta-learning*)
  - estimating the impact of datasets for [evidence-based policymaking](https://www.congress.gov/bill/115th-congress/house-bill/4174) and the [US federal data strategy](https://strategy.data.gov/action-plan/#federal-data-strategy-action-plan)
  - reference implementation for the [JupyterLab Metadata Service](https://github.com/jupyterlab/jupyterlab-metadata-service)
  - controlled vocabulary for the public corpus used in the [RCLC leaderboard competition](https://github.com/Coleridge-Initiative/rclc)

The general category for metadata management and other related practices is defined by the [FAIR Data Principles](https://www.go-fair.org/fair-principles/) provide "guidelines to improve the _findability_, _accessibility_, _interoperability_, and _reuse_ of digital assets":

* ["The FAIR Guiding Principles for scientific data management and stewardship"](https://www.nature.com/articles/sdata201618)

Implementing the FAIR principles, the following controlled vocabularies get used (referenced, extended) to describe metadata for datasets and data catalog, along with the research publications and researchers involved:

* [DCAT](https://www.w3.org/TR/vocab-dcat/)
* [VoID](https://www.w3.org/TR/void/#dataset)
* [PAV](https://pav-ontology.github.io/pav/)
* [FaBiO](https://sparontologies.github.io/fabio/current/fabio.html)
* [CITO](https://sparontologies.github.io/cito/current/cito.html)
* [FOAF](http://xmlns.com/foaf/spec/)
* [DCMI](http://www.dublincore.org/specifications/dublin-core/dcmi-type-vocabulary/)
* [MADS/REF](http://id.loc.gov/ontologies/madsrdf/v1.html)

At its core, the [Rich Context knowledge graph](https://coleridgeinitiative.org/richcontext) is a [DCAT-compliant data catalog](https://www.w3.org/TR/vocab-dcat/#conformance), then optionally the individual entities may leverage a set of upper ontologies:

* [NIH Mesh](https://id.nlm.nih.gov/mesh/) vocabulary
* [Global Change Master Directory](https://gcmd.nasa.gov/) keywords
* [SAGE Social Science Thesaurus](https://concepts.sagepub.com/vocabularies/social-science/en/groups) vocabulary
* [Library of Congress](http://id.loc.gov/authorities/subjects.html) subject headings and authorities
* [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)
* [DBpedia](https://wiki.dbpedia.org/) resources

See the [Vocabulary](https://github.com/Coleridge-Initiative/adrf-onto/wiki/Vocabulary) page for detailed listings of our local entities -- and our TODO list.


# Usage

<img
 src="https://github.com/Coleridge-Initiative/adrf-onto/blob/master/docs/graph_query.png"
 alt="Rich Context knowledge graph"
 width="800"
 />


# Learning Materials

* ["Rich Context in the Administrative Data Research Facility"](https://coleridgeinitiative.org/assets/docs/ADRF%20White%20Paper_%20Rich%20Context.pdf)
* ["Knowledge Graphs"](https://arxiv.org/abs/2003.02320)
* [*Semantic Modeling for Data*](https://learning.oreilly.com/library/view/semantic-modeling-for/9781492054269/#)
* ["Dataset Catalogs as a Foundation for FAIR Data"](https://www.slideshare.net/tplasterer/dataset-catalogs-as-a-foundation-for-fair-data)
* ["W3C: Complete Example of a Dataset Description"](https://www.w3.org/TR/hcls-dataset/#appendix_1)
* ["Understanding Linked Data Formats"](https://medium.com/wallscope/understanding-linked-data-formats-rdf-xml-vs-turtle-vs-n-triples-eb931dbe9827)
* ["Making Sense of Linked Data with Python"](https://www.oclc.org/developer/news/2016/making-sense-of-linked-data-with-python.en.html)
* ["Literature of Deep Learning for Graphs"](https://github.com/DeepGraphLearning/LiteratureDL4Graph)
* ["A Standard to build Knowledge Graphs: 12 Facts about SKOS"](https://semantic-web.com/2017/08/21/standard-build-knowledge-graphs-12-facts-skos/)
* ["Inspecting an ontology with RDFLib"](http://www.michelepasin.org/blog/2011/07/18/inspecting-an-ontology-with-rdflib/)

# Helpful Tools

* [richcontext.scholapi](https://pypi.org/project/richcontext-scholapi/)
* [EasyRDF Converter](http://www.easyrdf.org/converter)
* [Google Dataset Search](https://toolbox.google.com/datasetsearch)
* [PoolParty](https://qskos.poolparty.biz/login)