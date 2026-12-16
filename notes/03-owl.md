# 03 · OWL (light depth)

Example file: [`examples/03-owl/trials.ttl`](../examples/03-owl/trials.ttl)

## 0. What OWL adds

RDFS = what exists + how it nests. OWL = **stricter statements** about classes and properties. Still plain triples in the same `.ttl`.

Depth needed: 4 topics below. Skip restrictions, cardinality, deep reasoning.

```mermaid
flowchart LR
    RDF --> RDFS --> OWL
    OWL --> P[1 · property types]
    OWL --> A[2 · alignment]
    OWL --> R[3 · disjoint / inverse]
    OWL --> O[4 · ontology / imports]
```

## 1. Property types

| Type | Points to | Example | Database |
|---|---|---|---|
| `owl:ObjectProperty` | another **thing** (IRI) | `crop_001 plantedIn field_12` | **join** |
| `owl:DatatypeProperty` | a **value** (literal) | `crop_001 yield "4.2"` | **column** |
| `owl:AnnotationProperty` | human note, ignored by reasoning | `rdfs:label`, `skos:altLabel` | description / synonym |

```turtle
farm:plantedIn a owl:ObjectProperty ;  rdfs:domain farm:Crop ; rdfs:range farm:Field .
farm:yieldTonnesPerHa a owl:DatatypeProperty ; rdfs:range xsd:decimal .
```

**Mapping:** table → class · column → DatatypeProperty · join → ObjectProperty.

**Test:** points to a row in another table → Object. Value in same row → Datatype.
`trial → location` = Object (location table); `location_name = "Pune"` = Datatype.

## 2. Alignment to other vocabularies (AgrO)

| Statement | Meaning | Use |
|---|---|---|
| `rdfs:subClassOf` | mine is **narrower** | default, most common |
| `owl:equivalentClass` | **exactly same** class | rare, strong claim |
| `owl:equivalentProperty` | same, for properties | |
| `owl:sameAs` | same **individual** | two IRIs, one thing |

```turtle
farm:Variety rdfs:subClassOf     obo:AGRO_…cultivar .
farm:Plot    owl:equivalentClass obo:AGRO_…plot .
```

```mermaid
flowchart BT
    V[farm:Variety] -- subClassOf --> C[AgrO: cultivar]
    P[farm:Plot] <-- equivalentClass --> Q[AgrO: plot]
```

> Default to `subClassOf`. `equivalentClass` makes everything said about one true of the other.

ARC: alignments screen proposes these; you approve/reject.

## 3. Disjoint & inverse

### `owl:disjointWith`: never overlap

**Test:** can one single thing be both X and Y? No → disjoint.

| Pair | Result |
|---|---|
| Crop / Field | disjoint |
| Trial / Plot | disjoint (**linked ≠ overlapping**: trial *has* plots) |
| Crop / Plant | subclass, never disjoint |

```mermaid
flowchart LR
    subgraph Trial
        t((T2026_07))
    end
    subgraph Plot
        p1((plot_01))
        p2((plot_02))
    end
    t -- hasPlot --> p1
    t -- hasPlot --> p2
```

Fixes the RDFS pitfall:

| Mistake: `field_12 plantedIn crop_001` | Outcome |
|---|---|
| RDFS | silently infers `field_12 a Crop` |
| OWL + disjoint | Crop ∩ Field impossible → **inconsistency** |

### `owl:inverseOf`: same link, backwards

```turtle
farm:hasCrop owl:inverseOf farm:plantedIn .
```

```mermaid
flowchart LR
    C((crop_001)) -- plantedIn --> F((field_12))
    F -. hasCrop · inferred .-> C
```

One join, two phrasings ("which field?" / "which crops?") → both resolve to the same FK.

## 4. `owl:Ontology` & `owl:imports`

```turtle
<https://myfarmdata.org/ontology> a owl:Ontology ;
    owl:versionInfo "0.1" ;
    owl:imports <http://purl.obolibrary.org/obo/agro.owl> .
```

| Line | Meaning |
|---|---|
| `a owl:Ontology` | this file is an ontology, with its own IRI |
| `owl:versionInfo` | version label |
| `owl:imports` | load another ontology; its terms usable here |

```mermaid
flowchart LR
    Mine[farm ontology] -- imports --> Full["full AgrO<br/>(thousands of terms)"]
    Mine -. better .-> Slim["ROBOT extract<br/>(only used terms)"]
```

ARC: no documented AgrO import, so likely alignment triples only (ask platform team).

## 5. Summary: what to recognise when reviewing ARC's `domain.ttl`

| See | Means |
|---|---|
| `owl:Class` | a table/entity |
| `owl:ObjectProperty` | a join |
| `owl:DatatypeProperty` | a column |
| `skos:altLabel` | synonym (drives question matching) |
| `subClassOf` / `equivalentClass` to `obo:` | AgrO alignment; check narrower vs exact |
| `disjointWith` | guards against mixing entity types |
