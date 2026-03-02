# Knowledge Graph Construction and Ontology Design Framework

## Overview

This project implements a structured ontology and knowledge graph construction framework designed to transform semi-structured documentation and metadata into graph-based entity relationships.

The framework enables semantic modeling of interconnected entities, automated evidence extraction, and configurable rule-based reasoning across datasets. It supports ontology-driven schema definition, RDF-based graph construction, and deployment into graph database systems for structured querying and inference.

---

## Objectives
- Design a domain-aware ontology schema defining entities, attributes, and relationships
- Transform semi-structured JSON metadata into RDF triples
- Construct semantically linked graph structures using rdflib
- Enable rule-based reasoning across related entities
- Support scalable graph storage and querying

---

## Core Capabilities
- Ontology schema design (classes, object properties, data properties)
- RDF graph generation using rdflib
- Construction of nested entity subgraphs
- Incremental updates using entity version tracking
- Export to Turtle (.ttl) format
- Graph database compatibility (GraphDB, AWS Neptune)
- Modular architecture with unit testing

---

## Project Structure
| Folder/File | Description |
| --- | --- |
| `knowledge-graph-ontology-framework/` | Root directory |
| ├── `main.py` | Main execution script |
| ├── `requirements.txt` | Dependencies list |
| ├── `.env.example` | Environment variables template |
| ├── `README.md` | Project overview |
| ├── `mock/` | Sample JSON data files |
| │   ├── `sample_1.json` |
| │   └── `sample_2.json` |
| │   └── `sample_3.json` |
| └── `utils/` | Utility scripts |
|     ├── `api_client.py` |
|     ├── `cache_handler.py` |
|     ├── `rdf_builder.py` |
|     └── `graph_uploader.py` |
| └── `tests/` | Test scripts |
|     ├── `test_rdf_builder.py` |
|     ├── `test_cache.py` |
|     └── `test_integration.py`

---

## Installation 
Clone the repository:
```
git clone <repository_url>
cdd knowledge-graph-ontology-framework 
pip install -r requirements.txt 
cop .env.example .env # Update with your configuration if needed.
```

## Usage 
running the main script:
```
python main.py 
```
override output or endpoint via CLI:
```
python main.py --output graph_output.ttl --endpoint <your_endpoint>
```

## Ontology and RDF Modeling Approach 
the framework defines entity classes, object properties, and data properties to model structured relationships across datasets. each input json entity is converted into rdf triples according to the defined ontology schema. nested relationships are represented as subgraphs to preserve semantic context.
e.g.,
hTTP://kg.local/entity/123 ex:hasAttribute http://kg.local/attribute/456 .
hTTP://kg.local/attribute/456 ex:dataType "STRING" .

## Graph Database Integration 
the generated turtle file can be loaded into rdf-compatible graph stores such as graphdb or aws neptune. once loaded, sparql queries can be used for semantic exploration and inference.
e.g.,
sELECT ?entity ?related WHERE { ?entity ex:relatedEntity ?related . } LIMIT 50

## Applications 
documentation from semi-structured sources,
schema modeling,
evidence extraction,
rules reasoning,
and cross-dataset relationship discovery.

## Technical Stack 
python,
df-rdf,
rdf/turtle,
sparql,
graphdb/aws neptune,
mocular architecture with unit testing.