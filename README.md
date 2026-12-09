# From object to dataset

**Principles for digitised cultural heritage: data live on their own, tools come and go.**

This repository collects my principles and proposals for how museums, galleries and archives can digitise, identify, preserve and publish their collections so that the data outlive every application built around them.

They grew out of my work as head of imaging at the National Gallery Prague (NGP) and my membership in the Digital Object Authenticity Working Group (DOAWG). They are **my own proposals, not adopted NGP policy**. NGP serves as the case I know best, but every text is written so that any institution can read it as a set of general rules and adapt it.

## The core idea

Data live in a repository, not inside applications. Tools read the data, write their results next to it and record how they made them. A database, a website or a IIIF viewer is a projection of the data that can be rebuilt at any time. An institution that works this way is not locked into any vendor and can add new tools later without migrating its data.

## Documents

### Series 1: From object to dataset

Three perspectives on digitising cultural heritage, from the smallest unit to the largest. Written as an outcome of an Erasmus+ staff mobility at [Netwerk Digitaal Erfgoed](https://netwerkdigitaalerfgoed.nl/) (NDE), the Netherlands, in November 2026.

| # | Perspective | Document | Status |
|---|---|---|---|
| 1 | **The file** | NGP naming convention: one grammar for file names of masters, RAW files, crops and historical negatives. NGP's own document, published separately in [`NGP-NamingConvention`](https://github.com/dstr-lab/NGP-NamingConvention) (CC BY-SA 4.0, © National Gallery Prague). | released 2.3.1 |
| 2 | **The identity** | [From file name to PID: identifiers for digitised heritage](docs/01-identifiers-from-file-name-to-pid.md) | draft 0.1 |
| 3 | **The dataset** | [Publishing collection data: a staged path from CSV to Linked Art](docs/02-publishing-collection-data.md) | draft 0.1 |

### Planned

Further documents may follow as the ideas mature:

- **Data first repository:** a repository as storage with connectors; the database as a rebuildable projection; recipes as source code; no human writes to the archive, tools do.
- **Storage and preservation:** the line between reproducible and non-reproducible, storage tiers prepared before the hardware exists, SIP → AIP → DIP, derivatives on demand, archival storage readable without the software.
- **Entities before standards:** inventory number, real work, logical part, image and view as separate entities, modelled before any conversion to METS, PREMIS or IIIF.
- More technical companions: a PID policy template, a data dictionary for a first CSV dataset, the format of an identity map, example resolver configurations.

## How to read the documents

- **Options, not one truth.** The documents lay out the meaningful options for each decision with their advantages and disadvantages. Which option fits depends on each institution's own context; where the National Gallery Prague prefers one, that is its own decision, not part of these principles.
- **[settled]** marks a principle a proposal builds on; **[proposal]** marks a recommendation still open for discussion; **[choice]** marks a decision each institution makes for itself, with the options laid out side by side.
- Examples are illustrative. Inventory numbers, names and UUIDs in them are invented; `12345` stands in for an unregistered NAAN.
- Statements about other institutions reflect their public documentation at the time of writing.

## Related work

- **Imaging paradata taxonomy:** a SKOS vocabulary for documenting the decisions and conditions of the imaging act (repository to be published).
- **Composite imaging framework:** a decision register, process record and tools for focus-stacked and tiled imaging (in preparation).

## Feedback

Questions, objections and examples from practice are welcome as [issues](../../issues).

## Licence and citation

The documents are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and adapt them with attribution.

Cite as: Stecker, D. (2026). *From object to dataset: principles for digitised cultural heritage* (version 0.1). https://github.com/dstr-lab/from-object-to-dataset

## Acknowledgements

Thanks to the NDE team for their welcome, their time and their openness during the mobility.

---

David Stecker · [LinkedIn](https://www.linkedin.com/in/david-stecker-a4736065/) · [dstr-lab](https://github.com/dstr-lab)
