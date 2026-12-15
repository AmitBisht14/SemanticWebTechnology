# 01 · RDF, Turtle, Triples

## 1. RDF vs Turtle

| | What it is |
|---|---|
| **RDF** | The data **model**: knowledge stored as triples, forming a graph |
| **Turtle (.ttl)** | One **format** (syntax) used to write RDF to a file |

Same triples, different formats: Turtle, N-Triples, RDF/XML, JSON-LD.

```mermaid
flowchart LR
    M["RDF<br/>(model: triples → graph)"] --> T[Turtle .ttl]
    M --> N[N-Triples .nt]
    M --> X[RDF/XML .rdf]
    M --> J[JSON-LD .jsonld]
    T --> G[(GraphDB)]
```

> Rule of thumb: RDF = *what* is stored. Turtle = *how* it is written.

## 2. Triple

Every fact = **subject → predicate → object**.

| Part | Role | Can be |
|---|---|---|
| Subject | thing described | IRI (or blank node) |
| Predicate | relationship | IRI only |
| Object | value or other thing | IRI, literal, blank node |

Example: *Kingdom of Heaven* — *has actor* — *Orlando Bloom*

```mermaid
flowchart LR
    S((data:KingdomOfHeaven)) -- concepts:hasActor --> O((data:OrlandoBloom))
```

## 3. IRI vs Literal

### IRI = Internationalized Resource Identifier

- A **global, unique name** for a thing (person, movie, class, property).
- Looks like a web address, but is a **name, not a link**. It need not open in a browser.
- *Internationalized* = may contain any Unicode character (`ü`, `é`, Hindi, Chinese…).

```mermaid
flowchart LR
    URL["URL<br/>name + location (opens a page)"] --> URI["URI<br/>name, ASCII only"] --> IRI["IRI<br/>name, any Unicode"]
```

*Every URL is a URI; every URI is an IRI.*

Anatomy of an IRI:

```
https://mymovies.com/data#OrlandoBloom
└───────────┬────────────┘└────┬─────┘
       namespace            local name
   (prefix  data:)
```

So `data:OrlandoBloom` = short form of the full IRI.

Why it matters:
- Plain text `"Orlando Bloom"` is ambiguous; an IRI is not.
- Same IRI in two datasets = same thing → data merges automatically.
- Use a domain you own for your own terms, e.g. `https://ourcompany.com/agro#`.

### Naming IRIs in practice

- **IRI = ID, not the name.** Like a passport number. The readable name goes in a literal (`rdfs:label`).
  Two people both called "Orlando Bloom" → `data:person_101`, `data:person_102`, same label.
- **Own IRIs for your things; reuse shared IRIs for universal things** (species, units).
- **One org-wide domain**, managed centrally, with an official prefix list for all teams.
- **Split namespaces by subject, not by team** (teams change; IRIs must not).
- Subjects are **paths side by side**, not subdomains, not nested.

```
https://myfarmdata.org/
├── ontology#        farm:   classes + properties (one shared vocabulary)
└── id/
    ├── crop/        crop:   crop:wheat_001
    ├── soil/        soil:   soil:sample_045
    └── trial/       trial:  trial:T2026_07
```

```turtle
crop:crop_001 a farm:CropVariety ;
    rdfs:label "HD 2967" ;                 # readable name
    farm:species obo:NCBITaxon_4565 .      # shared IRI: bread wheat (NCBI Taxonomy)
```

IRIs need not open in a browser; they must stay **stable forever**.

### Literal and IRI compared

- **IRI**: global unique name, e.g. `https://mymovies.com/data#OrlandoBloom`. Same IRI = same thing, across any dataset.
- **Literal**: plain value, e.g. `"Kingdom of Heaven"`, `2005`. Optional datatype (`"2005"^^xsd:integer`) or language tag (`"Film"@en`).
- Literals are only objects. Never a subject.

## 4. Graph = many triples

Objects of one triple become subjects of another → nodes linked into a graph.

```mermaid
flowchart LR
    KoH((KingdomOfHeaven)) -- rdf:type --> Movie[[concepts:Movie]]
    KoH -- hasActor --> OB((OrlandoBloom))
    KoH -- hasRole --> B((Balain))
    OB -- actsAs --> B
    OB -- isFrom --> UK((UK))
    B -- rdf:type --> BS[[data:Blacksmith]]
```

## 5. Turtle shortcuts

From `moviebase/data.ttl`:

```turtle
@prefix data: <https://mymovies.com/data#> .          # prefix = IRI shortcut
@prefix concepts: <https://mymovies.com/concepts#> .

data:KingdomOfHeaven rdf:type concepts:Movie ;        # ;  same subject, new predicate
                     concepts:hasRole data:Balain ,   # ,  same subject + predicate, new object
                                      data:Godfrey ;
                     concepts:hasActor data:OrlandoBloom .   # .  end of statement
```

| Symbol | Meaning |
|---|---|
| `@prefix p: <…>` | `p:x` expands to `<…x>` |
| `;` | repeat subject |
| `,` | repeat subject + predicate |
| `.` | end statement |
| `a` | shorthand for `rdf:type` |

The block above = **4 triples**:

```
KingdomOfHeaven  rdf:type          Movie
KingdomOfHeaven  hasRole           Balain
KingdomOfHeaven  hasRole           Godfrey
KingdomOfHeaven  hasActor          OrlandoBloom
```

## 6. Where next

RDFS and OWL are **not new formats**. They are vocabularies (predicates like `rdfs:subClassOf`, `owl:Class`) written as ordinary triples in the same `.ttl` files.

```mermaid
flowchart BT
    RDF[RDF: triples] --> RDFS[RDFS: classes, hierarchy, domain/range]
    RDFS --> OWL[OWL: richer rules, reasoning]
    RDF -.query.-> SPARQL
    RDF -.validate.-> SHACL
```
