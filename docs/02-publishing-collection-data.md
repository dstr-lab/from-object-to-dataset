# Publishing collection data: a staged path from CSV to Linked Art

**David Stecker** · version 0.1 · 30 November 2026

> **Personal proposal.** Written as an outcome of an Erasmus+ staff mobility at Netwerk Digitaal Erfgoed (NDE), the Netherlands, in November 2026. It is not an adopted policy of the National Gallery Prague (NGP). The National Gallery Prague serves as the case in mind, but the path is meant for any museum that wants to start publishing data without large infrastructure. Statements about other institutions reflect their public documentation as of November 2026.
>
> **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and adapt this text with attribution.
>
> **Cite as:** Stecker, D. (2026). *Publishing collection data: a staged path from CSV to Linked Art* (version 0.1).

**Companion documents:**
- [*From file name to PID: identifiers for digitised heritage*](01-identifiers-from-file-name-to-pid.md), which describes the identifiers this path depends on;
- the NGP naming convention, published separately in the [`NGP-NamingConvention`](https://github.com/dstr-lab/NGP-NamingConvention) repository (CC BY-SA 4.0, © National Gallery Prague), whose normalisation of inventory numbers the dataset follows.

Status label: **[choice]** marks a decision each institution makes for itself; the options are laid out with their advantages and risks.

---

## 0. The idea in one paragraph

A museum does not need an API, a triplestore or a SPARQL endpoint to start publishing. It needs a **dataset**: a versioned, openly licensed file that others can download, cite and link to. Everything else (Linked Data, harvesting, search APIs, SPARQL) can be added later as other ways of serving **the same data**, without changing it. The hard part is not the technology. It is deciding on stable identifiers and defining a data model with a documented mapping from the collection management system.

---

## 1. A dataset is not an API

Publishing a dataset and offering an API are two different axes. The dataset decides *which data, and of what quality*, are published. The API decides *how a machine reaches them*. A static CSV on GitHub is a published dataset, not an API.

The quality of the data is measured by Tim Berners-Lee's five-star scale for open data. It says nothing about APIs:

| ★ | Requirement | Example |
|---|---|---|
| 1 | open licence, any format | PDF |
| 2 | structured data | XLSX |
| 3 | open, non-proprietary format | CSV or JSON on GitHub (MoMA, Minneapolis Institute of Art, National Gallery of Art) |
| 4 | every thing has a URI, data in RDF | Linked Art JSON-LD, EDM |
| 5 | links to other data (Getty AAT, ULAN, Wikidata) | Getty, Yale LUX, Rijksmuseum |

An **API** is any defined programmatic interface: SPARQL, GraphQL, OAI-PMH and REST are all APIs, differing in what a query may ask. A static file is not an API, even on a stable URL.

To start, three stars are enough. That is what many large institutions do: CSV or JSON under CC0.

---

## 2. Access technologies

Only SPARQL and Linked Data URIs require an RDF model. Any HTTP URI can be dereferenceable; Linked Data URIs are those that return RDF. All other technologies can carry any model.

| Technology | What it is | Access | Tied to a model | Response format |
|---|---|---|---|---|
| Static file (dump) | a file on a stable URL | download everything | no | CSV, JSON, Parquet, XML, TriG |
| REST API | resource = URL, read via HTTP GET | record by record, filtered search | no (usually own JSON) | JSON, sometimes XML or CSV |
| GraphQL | query language over a typed schema, one endpoint | the client selects fields | no, the institution defines the schema | JSON |
| SPARQL | query language and protocol over an RDF graph | any query across the graph, also federated | yes, data must be RDF | SPARQL results, RDF |
| OAI-PMH | harvesting protocol | everything, or changes since a date | no; Dublin Core is mandatory, plus others (LIDO, EDM, MODS) | XML |
| LDES / ActivityStreams | stream of changes | synchronisation | LDES is RDF; ActivityStreams is JSON-LD | RDF / JSON-LD |
| IIIF | standards for images (Image API) and their presentation (Presentation API) | tiles, regions, manifests | no; descriptions linked via `seeAlso` | JPEG/PNG, JSON-LD manifests |
| Linked Data URIs | every thing has a URI that returns RDF about it (via content negotiation) | following links through the graph | yes, RDF | JSON-LD, Turtle, RDF/XML |

---

## 3. Data models

A model says *what* the data mean; a serialisation says *how* they are written. Of the models below, only Linked Art also defines its own API.

| Model | What it is | Typical serialisation | Typical access |
|---|---|---|---|
| CIDOC CRM | event-based ontology (creation, acquisition, change of ownership) | RDF | SPARQL |
| Linked Art | application profile of CIDOC CRM: a subset of CRM, Getty AAT, fixed patterns and an API | JSON-LD | documents on URIs, Linked Art Search, ActivityStreams; SPARQL optional |
| EDM (Europeana) | aggregation model: object, digital representation, contextual entities | RDF/XML, JSON-LD | OAI-PMH, REST, SPARQL |
| LIDO | XML schema for exchanging museum records, close to CRM but not RDF | XML | OAI-PMH |
| Dublin Core, MODS, MARC | library descriptions | XML | OAI-PMH, SRU |
| Schema.org | general web vocabulary for search engines | JSON-LD in HTML | embedded in web pages |
| Own JSON | the institution's internal schema | JSON, CSV | REST, GraphQL, dumps |

---

## 4. The bridge: static Linked Art

The core of the Linked Art API does not require a server with logic. According to the specification, it consists of providing entity records following the model, serialised as JSON-LD with the Linked Art context ([Linked Art API 1.0](https://linked.art/api/1.0/)). The National Gallery, London, started this way: it offers its entities as Linked Art in static form, without the search part of the API ([announcement, October 2025](https://groups.google.com/g/linked-art/c/tulRUlIXzuE)).

In my view, static Linked Art JSON-LD files on stable URIs are therefore at the same time:

- a published dataset (four to five stars);
- Linked Data, with every entity on its own URI;
- in practice the core of the Linked Art API, without search and SPARQL.

Search, change streams and SPARQL can be added later without changing the URIs or the data.

---

## 5. Levels of publication

Each level builds on the previous one, and only some institutions go further up. The most common pattern in the United States is level 1. Linked Art at level 2 and above is published by Getty, Yale, the Rijksmuseum and the National Gallery, London.

| Level | What is published | Technology | Examples |
|---|---|---|---|
| 1 Dataset | CSV or JSON under CC0, for download | GitHub, Zenodo, object storage | MoMA, Minneapolis, National Gallery of Art, Cleveland, Walters (since 2023), DPLA (Parquet) |
| 2 Linked Data | Linked Art JSON-LD on stable URIs, as static files | HTTP, JSON-LD | National Gallery, London |
| 3 Harvesting and synchronisation | the whole set plus changes | OAI-PMH, ActivityStreams, LDES | Rijksmuseum, Getty, Europeana |
| 4 Query API | search and filtering | REST, Linked Art Search, GraphQL | Rijksmuseum, Yale LUX, The Met, Art Institute of Chicago, Cooper Hewitt |
| 5 Graph query | any query over the graph | SPARQL | Getty, RKD, Europeana |

**Lessons from operation.** The Walters Art Museum ended its API v1 in 2023 and its repository now holds static files. Nasjonalmuseet retired version 1 of its collection API in January 2025 and points users to DigitaltMuseum until a new version is ready. Trove switched off API v2. A dump survives an API outage; an API alone does not.

---

## 6. A staged path

The path below is one of several sensible ones; the decisions behind it, and the options it did not take, are laid out in the next sections. It has five steps. Steps 1 and 2 need no server application, only GitHub and Zenodo. From step 2 on, the identifiers and the data model no longer change. The content keeps growing (new columns, values and datasets), and later steps add new ways of serving it, so no work is thrown away.

| Step | Output | Gate to the next step |
|---|---|---|
| 1 Basic CSV ★★★ | all works with a few basic fields (inventory number, work UUID, title, creator), CC0, on GitHub and Zenodo with a DOI | decide the URI base; define the data model and mapping; clean person authorities |
| 2 Curated thematic datasets ★★★★–★★★★★ | smaller sets described in depth (for example one artist's prints), as CSV, LIDO and Linked Art JSON-LD from the institution's own conversion | a resolver and hosting on the institution's domain, with a responsible owner |
| 3 Publication from the institution's domain | the same data; URIs now resolve; optionally OAI-PMH or ActivityStreams | an operated application with contract, budget and service level |
| 4 Query API | Linked Art Search or REST over the published data | a triplestore as a derived index, and a commitment to maintain an endpoint |
| 5 SPARQL | bulk load from the same recipe (JSON-LD to triples), not a new source of data | — |

### Principles for steps 1 and 2

- **The versioned CSV is the source of truth of the publication layer.** Per-work JSON-LD or XML regenerated at every update is too demanding for an institution with hundreds of thousands of works. A small number of CSV files (one to five) on GitHub, versioned, is manageable. Other formats are generated from it.
- **Split by collection, not into linked tables.** Splitting into linked tables would rebuild a relational database in CSV.
- **Start broad and shallow.** Publish all works with only basic fields, then add columns and values gradually. "All works" means collection objects. Auxiliary records kept in the same system, such as a photo archive of negatives and slides, are not collection objects; they belong in a separate dataset, with the carrier and the work it depicts as two entities.
- **Canonical inventory numbers** follow the naming convention: no spaces and no leading zeros in the stem number, while subnumbers keep theirs (`K23456`, `O12345-001`). The dataset, the file names and the identity map then use one form.
- **Scripts in the open.** The scripts that prepare the publication CSV (cleaning, normalisation, removal of personal data) live on GitHub next to the data.
- **Describe the dataset** with DCAT and schema.org so that data registers and search engines can find it.
- **Recipe in a container (option).** A downloadable container with the conversion scripts would let anyone generate LIDO or Linked Art from the current CSV themselves.
- **Aggregation from clean data.** If data are later supplied to aggregators, they should come from the curated datasets of step 2 or 3, not directly from a raw export of the collection management system, whose quality and scope the publisher does not control.
- **Personal data in provenance (later stage, option).** Previous owners could appear in public data only under an identifier, with full details available inside the institution's network for research.

### Decisions behind the path

Each of these decisions has more than one sound answer. The path above takes the first option in each table; the others fit other institutions or later stages.

**Source of truth for publication.** **[choice]**

| Option | Advantage | Risk |
|---|---|---|
| Versioned CSV files (one to five), released with a tag and a DOI | small, readable by anyone, diffable between releases; every other format is generated from it | multi-value fields need a cell convention; one table per collection cannot express every relation |
| One JSON-LD or XML file per work, stored and published | each record is directly addressable and ready for Linked Data | hundreds of thousands of files to regenerate after every change; organisationally demanding |
| Live export from the collection management system (its own OAI-PMH or API) | no extra layer; always current | quality, scope and format are those of the system, not chosen by the publisher; changes of vendor change the publication |
| A database with an API as the publication layer | rich queries from day one | a service to operate before anything is published; an API alone does not survive an outage |

The description of a work keeps its truth in the collection management system; the CSV is a dated export of it for publication. Corrections go to the source, not to the CSV.

**Shape of the CSV.** **[choice]**

| Option | Advantage | Risk |
|---|---|---|
| One file per collection, one row per work | simple; manageable sizes; no joins needed | multi-value fields (several people with roles) go into one cell with a separator, and parallel lists can drift apart unless a release check counts the values |
| Linked tables (works, people, roles, techniques) | normalised; no repeated values | rebuilds a relational database in CSV; harder to read and to diff |
| One single file for the whole collection | one download | grows beyond what Git handles comfortably (GitHub warns above 50 MiB per file) |

A CSV on the Web (CSVW) metadata file next to the data can declare columns, separators and the mapping, so that tools can convert the CSV to RDF without custom code.

**Scope of the first release.** **[choice]**

| Option | Advantage | Risk |
|---|---|---|
| All collection objects with a few basic fields, columns added later | the whole collection is citable at once; the decision is about columns, not about each object, so non-public fields stay out by design | a thin record per object; an empty cell must have one agreed meaning ("not yet published" versus "unknown") |
| A small curated set described in depth (one artist, one collection) | shows what good data look like; motivates others | the rest of the collection stays invisible; selection takes curatorial time |

Both can run side by side: the broad CSV as the base, curated sets as showcases.

**How other formats are produced.** **[choice]**

| Option | Advantage | Risk |
|---|---|---|
| Own recipe from the published CSV (scripts in the open, optionally in a container) | full control; anyone can rerun it on any release | the mapping has to be written and maintained |
| The collection management system's built-in export (for example LIDO) | no code to write | limited by what the system exports and how much at once; the publisher does not control quality |
| Records generated on demand from an index over the released CSV, once a resolver exists | nothing pre-generated; always matches a release | needs a running service and an index |

**Where to host.** **[choice]** GitHub with Zenodo (free, versioned, DOI per release; but a GitHub URL must never become an identifier), static hosting on the institution's domain (watch the file limits; Cloudflare Pages, for example, allowed 20 000 files per site on the free plan as of November 2026), object storage for large files, or a national data portal or register for discoverability. They combine: data on GitHub and Zenodo, description in a dataset register.

**Licence for metadata.** **[choice]** CC0 (no conditions; the norm among large museums and expected by aggregators) or CC BY (credit required; harder to combine with other data at scale).

**Aggregators.** **[choice]** Supply them from the curated or published datasets, so the publisher controls quality and scope, or let them harvest the collection management system directly, which is quicker but publishes whatever the system holds.

**Personal data in provenance.** **[choice]** Leave previous owners out; publish them only under a pseudonymous identifier with details available inside the institution for research; or publish them in full where the law and ethics allow. The first is safest, the second keeps the structure of the provenance visible, the third is the most useful for research.

### The gate before step 2: the URI base **[choice]**

The URI base must be decided before the first Linked Art JSON-LD is written. Linked Art requires absolute URIs for every main entity, URIs are written into the data, and changing them later breaks every link. A GitHub URL should therefore never be used as an identifier.

| Option | Form of the URI | What must work | Advantage | Risk |
|---|---|---|---|---|
| ARK via the global resolver | `https://n2t.net/ark:{NAAN}/{UUID}` | a registered NAAN; the target address recorded at N2T | valid at once, independent of the institution's web | dependency on N2T |
| Own domain | e.g. `https://id.example.org/…` | conditions 1–6 below | full control, the institution's brand | depends on the domain and server surviving web redesigns and reorganisations |

The two options do not exclude each other. The string `ark:{NAAN}/{UUID}` (with or without a shoulder, see the companion document) is persistent in itself; what has to be chosen is the canonical HTTP form written into published Linked Data. Source data (the CSV and metadata records) store only the UUID, so for them the choice can wait (see the companion document). Published JSON-LD carries absolute URIs, so the choice must be made before step 2 and then kept: a later move from one host to another is done by redirects, never by rewriting the published URIs.

What an own domain needs:

1. A subdomain reserved for identifiers (`id.` or `ark.`), separate from the website and from the collection portal, so that it survives their changes.
2. A commitment to persistence in a PID policy: URIs never change and are never reused; a removed object returns a tombstone (HTTP 410), not a 404.
3. DNS and TLS certificate permanently under the institution's control, with automatic renewal.
4. A resolver that returns JSON-LD (HTML for people) or redirects to the current location, and is maintained through every change of hosting.
5. A responsible owner with availability monitoring.
6. URIs independent of the web content management system: no CMS paths, only the identifier.

---

## 7. The real work of step 2: data model and mapping

LIDO, Linked Art or a detailed CSV can be generated only once there is a defined and published data model and a mapping from the collection management system into it. That is most of the work of step 2, not the conversion itself. Typical findings in museum exports show why: a single "creator" field carries several people with their roles and attributions; one artist exists as several person records; dimensions use local abbreviations.

What must be defined and published, preferably in the same repository as the data:

| Part | What it contains | Typical case |
|---|---|---|
| Data model | entities and relations: work, inventory number, parts, person, role and attribution, technique, material, dimension, creation, state of a print, digital image; their identifiers | one inventory number is not always one work (albums, sheets); the state of a print belongs to the impression |
| Mapping (crosswalk) | CMS field → institutional model → LIDO / Linked Art / CSV; versioned | technique and material kept apart |
| Cleaning rules | what is corrected at the source and what in the conversion | duplicate person records corrected at the source; formats of numbers and dimensions in the conversion |
| Splitting and joining | splitting multi-value fields, joining sources | "engraver X; inventor Y" → two people with two roles |
| Links to authorities | concordance tables recording who decided and when | local person records → one person → ULAN; etching, engraving, drypoint → AAT |
| Attribution | how qualifiers are written | "copy after", "follower of", "workshop of": a role on the work, or a different work with a different creator? |
| Recipe | a versioned script; every output carries the recipe version and the export date | the same principle as metadata records for digitised images |

Decisions about cleaning and linking are themselves paradata about the metadata: who merged two person records or assigned an AAT term, when, and on what basis. Concordance tables should therefore carry these decisions, not only their result.

The exact Linked Art pattern for attribution qualifiers (copy, circle, follower) still has to be reviewed before mapping (open question 3).

---

## 8. Open questions

1. Which URI base should be canonical in the data: N2T or an own domain?
2. Who owns the data model and the mapping inside the institution, and where are they published?
3. Which Linked Art pattern fits attribution qualifiers?
4. Who selects what goes into the first dataset? My preference is all works with only basic fields.

Feedback is welcome.

---

## Sources

- Linked Art API 1.0: https://linked.art/api/1.0/
- The National Gallery, London, Linked Art endpoints (October 2025): https://groups.google.com/g/linked-art/c/tulRUlIXzuE
- Getty, API documentation: https://data.getty.edu/museum/collection/docs/
- Rijksmuseum Data Services: https://data.rijksmuseum.nl/
- Walters Art Museum, API repository: https://github.com/WaltersArtMuseum/api-thewalters-org
- Nasjonalmuseet, collection API: https://beta.nasjonalmuseet.no/2021/18/nasjonalmuseets-api
- GLAM Workbench, Trove API v3: https://glam-workbench.net/trove-api-v3
- Europeana, dataset download and OAI-PMH: https://europeana.atlassian.net/wiki/spaces/EF/pages/2324463617/Dataset+download+and+OAI-PMH+service
- DPLA, bulk download: https://pro.dp.la/developers/bulk-download
- NDE, Persistent HTTP URIs: https://docs.nde.nl/persistent-uris
- W3C, Data Catalog Vocabulary (DCAT) 3: https://www.w3.org/TR/vocab-dcat-3/
