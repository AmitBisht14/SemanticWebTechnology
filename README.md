# Semantic Web Technology

Learning notes and practice files for building an ontology-based semantic layer over agronomic field-trial data.

## Learning path

| # | Topic | Notes | Example |
|---|---|---|---|
| 01 | RDF, Turtle, triples, IRIs | [notes/01-rdf-turtle-triples.md](notes/01-rdf-turtle-triples.md) | [moviebase/data.ttl](moviebase/data.ttl) |
| 02 | RDFS | [notes/02-rdfs.md](notes/02-rdfs.md) | [examples/02-rdfs/crops.ttl](examples/02-rdfs/crops.ttl) |
| 03 | OWL (light) | [notes/03-owl.md](notes/03-owl.md) | [examples/03-owl/trials.ttl](examples/03-owl/trials.ttl) |
| 04 | SKOS | next | |
| 05 | SPARQL | | |
| 06 | SHACL (read level) | | |

## GraphDB

Start / stop:

```bash
docker compose up -d --build
docker compose down
```

- Workbench (UI): http://localhost:7200
- SPARQL endpoint: `http://localhost:7200/repositories/<repo-id>`
- Data persists in the `graphdb-data` volume.

First-time setup:

1. License: GraphDB 11+ needs one, even Free. Request it free at https://graphwise.ai/components/graphdb/#form, then upload in **Setup → Licenses**.
2. Create a repo: **Setup → Repositories → Create new repository**, ruleset `RDFS-Plus (Optimized)` or `OWL2-RL (Optimized)`.
3. Load data: **Import → Upload RDF files** → pick any `.ttl` from `examples/` or `moviebase/`.
