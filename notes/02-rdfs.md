# 02 · RDFS (RDF Schema)

Example file: [`examples/02-rdfs/crops.ttl`](../examples/02-rdfs/crops.ttl)

## 1. RDF vs RDFS

| | Says | Example |
|---|---|---|
| **RDF** | facts about specific things | `crop_001 rdfs:label "HD 2967"` |
| **RDFS** | what *kinds* of things exist and how they relate | `Crop rdfs:subClassOf Plant` |

RDFS = small built-in vocabulary, written as **ordinary RDF triples** in the same `.ttl` file.

## 2. Vocabulary (the whole of it, nearly)

| Term | Purpose |
|---|---|
| `rdfs:Class` | declare a category |
| `rdfs:subClassOf` | nest one category in another |
| `rdf:Property` | declare a relationship |
| `rdfs:subPropertyOf` | more specific kind of a relationship |
| `rdfs:domain` | what kind of thing the property starts **from** (subject) |
| `rdfs:range` | what kind of thing it points **to** (object) |
| `rdfs:label` / `rdfs:comment` | readable name / description |

Richer rules (disjoint classes, cardinality…) → OWL.

## 3. Classes & instances — Venn view

- **Class** = circle. **Subclass** = circle inside a circle (still a class).
- **Instance** = dot. `a` = `rdf:type`.

```turtle
farm:Plant a rdfs:Class .
farm:Crop  a rdfs:Class ; rdfs:subClassOf farm:Plant .
farm:CropVariety a rdfs:Class ; rdfs:subClassOf farm:Crop .
farm:Field a rdfs:Class .
crop:crop_001 a farm:CropVariety .
```

```mermaid
flowchart LR
    subgraph Plant
        subgraph Crop
            subgraph CropVariety
                c1((crop_001))
            end
        end
    end
    subgraph Field
        f12((field_12))
    end
    c1 -- plantedIn --> f12
```

Field sits **outside** Plant (land, not a plant).

## 4. Properties: domain & range = arrows

```turtle
farm:plantedIn a rdf:Property ;
    rdfs:domain farm:Crop ;     # from a Crop
    rdfs:range  farm:Field .    # to a Field
```

```mermaid
flowchart LR
    Crop[[Crop]] -- plantedIn --> Field[[Field]]
```

**Subproperty** = subclass, but for arrows:

```turtle
farm:hasPlantingDate rdfs:subPropertyOf farm:hasDate .
```

## 5. Schema vs data

| Schema | Data |
|---|---|
| what **can** exist | what **did** happen |
| `plantedIn: Crop → Field` | `crop_001 plantedIn field_12` |
| circles + arrow types | dots + actual arrows |

Defining `plantedIn` plants nothing. A data triple does.
Real projects: schema and data in **separate files**.

## 6. Inference

Reasoner (GraphDB, RDFS ruleset) adds triples nobody wrote:

```mermaid
flowchart LR
    A["stated:<br/>crop_001 a CropVariety"] --> B["inferred:<br/>crop_001 a Crop"] --> C["inferred:<br/>crop_001 a Plant"]
    D["stated:<br/>hasPlantingDate 2026-11-05"] --> E["inferred:<br/>hasDate 2026-11-05"]
```

Query "all Plants" → finds `crop_001`.

## 7. ⚠ Pitfall: domain/range don't validate

They **infer**, never **reject**.

```turtle
field:field_12 farm:plantedIn crop:crop_001 .   # mistake
```

No error. Reasoner concludes `field_12 a Crop`. Catching this = **SHACL**.

## 8. Where RDFS fits in our project

```mermaid
flowchart LR
    Q[User question] --> O["Ontology (.ttl)<br/>schema only"]
    O --> M["R2RML mapping<br/>class/property → table/column"]
    M --> S[SQL]
    S --> DB[(Database)]
    DB --> A[Answer]
    O -. method questions .-> A
```

- Data **stays in the DB**; no converting results to triples. Data section in example = learning only.
- Ontology's job: exact map of tables/columns/joins → agent never guesses SQL. Also answers method questions directly.
- Built from table/column/join definitions, aligned to AgrO.
- Rule book splits:

| Rule kind | Goes to |
|---|---|
| term definitions | ontology (labels, comments, classes) |
| data rules ("yield > 0", "column needs unit") | SHACL shapes (Turtle) |
| agent behaviour ("no DELETE", hide tables) | agent / query-builder code |

## 9. Checking an ontology against source text

1. Coverage script: every table/column/join has a term.
2. SPARQL in GraphDB: answers match the text.
3. SHACL: auto-flag gaps (e.g. column without unit). Shapes are Turtle; run via pySHACL or GraphDB.
