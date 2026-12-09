# From file name to PID: identifiers for digitised heritage

**David Stecker** · version 0.1 · 30 November 2026

> **Personal proposal.** Written as an outcome of an Erasmus+ staff mobility at Netwerk Digitaal Erfgoed (NDE), the Netherlands, in November 2026. It is not an adopted policy of the National Gallery Prague (NGP). Examples use the NGP naming convention and are illustrative; inventory numbers, names and UUIDs in them are invented.
>
> **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and adapt this text with attribution.
>
> **Cite as:** Stecker, D. (2026). *From file name to PID: identifiers for digitised heritage* (version 0.1).

**Companion documents:**
- the NGP naming convention, published separately in the [`NGP-NamingConvention`](https://github.com/dstr-lab/NGP-NamingConvention) repository (CC BY-SA 4.0, © National Gallery Prague);
- [*Publishing collection data: a staged path from CSV to Linked Art*](02-publishing-collection-data.md), the second outcome of the same mobility.

ARK syntax follows the current form without a slash after the colon (`ark:12345/…`). Resolvers such as N2T also accept the older form `ark:/12345/…`.

Status labels: **[settled]** marks a principle this proposal builds on; **[proposal]** marks a recommendation still open for discussion; **[choice]** marks a decision each institution has to make for itself, with the options laid out. `12345` stands in for a NAAN (Name Assigning Authority Number) that has not been registered yet.

---

## 0. Why this document exists

Digitisation works at two scales. A photographer works with a single **file**. A network such as NDE works with whole **datasets**. Between the two sits the **identifier**. A file name is unique only inside one institution's storage, while a dataset needs identifiers that stay valid outside it, for decades.

Many people, including me until recently, assume that a carefully designed unique file name already is a persistent identifier. It is not. This document explains the difference and proposes how a museum can move from one to the other without rebuilding its data later.

---

## 1. Principles

1. **Data first.** Data live in files in a repository, not inside applications. Tools read the data, write their results next to it and record the recipe they used. A database is a projection of the files and can be rebuilt from them. **[settled]**
2. **Identity is not location.** An identifier names a thing. URLs, servers and file paths can change. **[settled]**
3. **A UUID for every stored file.** Every file that production stores permanently gets a UUIDv7 once and keeps it forever, recorded in its metadata record (`metadata.json`). Files generated on demand and discarded get none. **[settled]**
4. **A PID is a promise, not a format.** Only selected entities get a PID. A PID policy says which ones and how the PID is built. **[settled]**
5. **No PID for reproducible things.** Derivatives that a recipe can rebuild (pyramidal TIFF, JPEG sizes) get a URL but no PID. **[settled]**

---

## 2. A unique file name is not a PID

| | File name | PID |
|---|---|---|
| Example | `P1234@_F01-E4A0012_-_MST-E0_20240115_Smith.tif` (a master image) | `ark:12345/01a21438-5b5e-7050-9f0b-8ae347aec992` (the same master image) |
| Purpose | describes the file for people and tools (work, view, edition, size, date, photographer) | names the thing permanently |
| Meaning | carries meaning, so it can become wrong (a corrected inventory number, a new convention version) | opaque: nothing in it can become wrong |
| Scope | unique inside one institution's storage | globally unique (the NAAN identifies the institution) |
| Actionable | no, it is not a web address | yes, through a resolver |
| Promise | none: files are not renamed, but newer conventions produce different names | a published PID policy commits the institution to keep it working |

Both are needed. The file name is how people work with files every day. The PID is how others cite and link to the thing for decades. The UUID in the metadata record connects the two.

---

## 3. From PID to bytes on disk

One master image passes through five layers. Each layer answers a different question and is maintained by someone else.

| # | Layer | Example | Answers | Seen by | Changes? |
|---|---|---|---|---|---|
| 1 | **Identity** (UUID in the metadata record) | `01a21438-5b5e-7050-9f0b-8ae347aec992` | *what* it is | data, database | never |
| 2 | **PID** | `ark:12345/01a21438-…` | what it is *permanently called* | the world, citations | never |
| 3 | **Actionable PID** | `https://id.example.org/ark:12345/01a21438-…` | *who* can translate the name | the world | the host may change; old links must keep working |
| 4 | **URL** | `https://data.example.org/image/01a21438-…` (a page describing the image, linking to its IIIF manifest and image service) | *where on the web* it is described and served today | the world, but not for citing | yes |
| 5 | **Physical path** | `…/01a/214/38…/v1/content/P1234@_F01-E4A0012_-_MST-E0_20240115_Smith.tif` | *where on disk* the bytes are | the institution's servers only | yes, at any time |

### What happens when someone clicks a PID

```
https://id.example.org/ark:12345/01a21438-…
   │  resolver: rule "ark:12345/{uuid} → current URL"
   ▼  redirect (HTTP 302)
https://data.example.org/image/01a21438-…           ← description (HTML or JSON-LD)
   │  links to the IIIF manifest and image service
   ▼
https://iiif.example.org/iiif/3/{uuid of the pyramidal derivative}/…
   │  IIIF server: index "uuid → path" (a cache rebuilt from storage)
   ▼  internal, never exposed
…/P1234@_F01-E4A0012_-_PMD-E0W_….tif   → tiles back to the user
```

Each step knows only the next one. A PID resolves to a description of the thing, not to a raw image file; the image itself is served from the pyramidal derivative, not from the master. Nobody outside the institution sees the physical path, so it may change freely.

### Who fixes what when something changes

| Change | What is updated | PID and UUID |
|---|---|---|
| A disk fills up and an object moves to another volume | the path index only, rebuilt from storage | unchanged |
| Move from local volumes to object storage (S3) | the path index | unchanged |
| New IIIF server or domain | one rule in the resolver | unchanged |
| Resolver moves from N2T to an own domain | the NAAN record at arks.org; old links redirected | unchanged |

Changes are absorbed by two translation tables, the resolver and the path index, never by the names. Both tables can be regenerated from the data at any time, so neither is a source of truth. The source of truth is the files carrying the UUIDs. **[proposal]**

### Three common confusions

1. **A PID names the thing, not a file.** `ark:…/{uuid of the master}` names the image. The resolver may send the user to a page, a manifest or the metadata (`?info`). Which one is decided by the PID policy.
2. **A URL is an address, not a name.** It works as long as the server does. Cite the PID, not the URL.
3. **The file name lives in layer 5, not layer 2.** It is part of the physical path: readable for people, unique in storage, but nobody outside should link to it.

Source data store only the UUID. The `ark:` prefix and the hostname are added by a recipe when data are exported. This keeps the choice of hostname open for the source data. Published Linked Data are different: they carry absolute URIs, so the canonical HTTP form must be fixed before the first such publication (see section 6). **[settled]**

---

## 4. Entities and their identifiers

| Entity | Identity in data | PID | Status |
|---|---|---|---|
| Work (collection object) | a UUID, assigned once and never recalculated; either (a) taken over from the collection management system and frozen as a stored value, or (b) the institution's own UUID kept in the identity map | `ark:12345/{uuid}` | **[choice]** between (a) and (b), see section 5; settled is only that the value is stored, never derived again |
| Photographic carrier in auxiliary records (negative, slide, print: `FoN`, `FoD`, `FoP` in the NGP convention) | UUID of its own record in the collection management system; it is not a collection object, and the work it depicts is a separate entity | `ark:12345/{uuid}`, like a work | **[proposal]**: the carrier and the depicted work must stay two entities |
| Master image | UUIDv7 | `ark:12345/{uuid}` | **[settled]** |
| Presentation edition (`E{n}W` in the NGP convention) | UUIDv7; treated as a **new image**, not as a file of the original capture. Its only irreplaceable file is `FULL-E{n}W.jpg`, which carries the human work (crop, masking); `PMD-E{n}W` and `PRW-E{n}W` are derivatives computed from it | `ark:12345/{uuid}` | **[settled]**; open: a `W` edition of a sculpture is computed from the master without manual cropping, so it may not need to be a new image |
| Edited masters without the `W` flag (`MST-Er`, `MST-E1` and higher in the NGP convention: retouches and corrections made by people) | UUIDv7 | open: a new image with a PID, or a version of the same image without one | **[proposal]**; edition levels are defined in the naming convention |
| Temporary master `MST-Ex` | UUIDv7; when a RAW exists, it is discarded after its derivatives are made; when no RAW exists, it is the preserved original | follows the rule for masters when it is the preserved original | **[proposal]** |
| Source files: RAW (`Z`), source TIFF from a scanner, sidecars (`.xmp`, `.dcp`, `.pts`) | UUIDv7 and hash; preserved permanently | none for now: they are cited through the master they produced | **[proposal]** |
| Metadata record (`metadata.json`) | its own UUIDv7, separate from the UUID of the file it describes, plus a SHA-256 of its content | `ark:12345/{uuid}` only if the entity it describes has a PID; not resolvable yet | **[settled]** |
| Derivatives (pyramidal TIFF, print and preview JPEG) | UUIDv7 if stored permanently; none if generated on demand | none | **[settled]** |
| IIIF image service | UUID of the pyramidal derivative it serves | none, URL only | **[proposal]** |
| IIIF manifest of a work | belongs to the work | `ark:12345/{uuid-of-work}/manifest` (suffix passthrough) | **[proposal]** |
| Capture session, campaign | session UUID, campaign code | none for now (internal only) | **[proposal]** |
| Dataset | dataset name and version | ARK or DOI when published | **[proposal]** |

### Example: one file

```
Files (NGP naming convention):
  P1234@_F01-E4A0012_-_MST-E0_20240115_Smith.tif      ← master image
  P1234@_F01-E4A0012_-_PMD-E0W_20240115_Smith.tif     ← derivative (pyramidal TIFF)

UUID of the work:        7c3f9a2e-1d4b-5e8f-9a6c-2b1d0e4f8a37   (from the CMS)
UUIDv7 of the master:    01a21438-5b5e-7050-9f0b-8ae347aec992
UUIDv7 of its record:    01a2143a-0c11-7d42-b3e1-5f0a9c2d7e18
UUIDv7 of the derivative: 01a21439-77c2-7a10-8d4e-3c9b1f2a6e05   (no PID)

PID of the work:        ark:12345/7c3f9a2e-1d4b-5e8f-9a6c-2b1d0e4f8a37
Manifest of the work:   ark:12345/7c3f9a2e-1d4b-5e8f-9a6c-2b1d0e4f8a37/manifest
PID of the master:      ark:12345/01a21438-5b5e-7050-9f0b-8ae347aec992
                        (with shoulders: ark:12345/m101a21438-5b5e-7050-9f0b-8ae347aec992)
PID of its record:      ark:12345/01a2143a-0c11-7d42-b3e1-5f0a9c2d7e18
                        ark:12345/01a21438-5b5e-7050-9f0b-8ae347aec992?info → could redirect there
```

### The metadata record is the most important PID

The metadata record is what makes a file understandable: where it came from, how it was made and what it depends on. That makes it the record most worth citing, so it gets its own identity. **[settled]**

- **Own UUIDv7.** It is not the UUID of the file it describes, because the record and the image are two different things.
- **Own hash.** A file cannot contain its own hash. The SHA-256 of the record is therefore stored outside it: in the package manifest (for example a BagIt `manifest-sha256.txt` or an OCFL inventory) and in the identity map.
- **Only for entities with a PID.** The record of a master image or of an edition with human work gets a PID. The record of a derivative gets a UUID and a hash, but no PID, in line with principle 5.
- **Assigned now, resolvable later.** The PID can be assigned and listed in the identity map today. It starts to resolve once a resolver exists.

Open: **does a corrected record keep its UUID?** If the UUID names the record and the hash names a version, the record keeps one PID and its list of hashes is its version history. Otherwise every correction creates a new record. I lean towards the first option, because a cited PID should survive a correction. **[proposal]**

### Example: the metadata record of a master image (simplified)

```json
{
  "record_uid": "01a2143a-0c11-7d42-b3e1-5f0a9c2d7e18",
  "uid": "01a21438-5b5e-7050-9f0b-8ae347aec992",
  "role": "master",
  "edition": "E0",
  "derivatives": ["01a21439-77c2-7a10-8d4e-3c9b1f2a6e05"],
  "works": [
    { "uid": "7c3f9a2e-1d4b-5e8f-9a6c-2b1d0e4f8a37", "invno": "P1234", "primary": true }
  ],
  "contract_versions": { "CONVENTION": "2.3.1" },
  "recipe": { "name": "ingest", "version": "…" }
}
```

`works` is a list, because one image can show several works (two objects in one frame, in the NGP convention `O345@O346@_…`). The first work is the primary one.

---

## 5. ARK and the PID policy

Several decisions shape the PID. They are largely independent of each other, and each has sound options. The examples in this document assume ARK with UUIDs, but the first two decisions are worth making consciously.

**A. The PID scheme.** **[choice]**

| Scheme | Advantage | Risk |
|---|---|---|
| ARK | free NAAN, no fees per identifier; global resolver N2T; metadata (`?info`) and suffixes built in | less known outside libraries, archives and museums |
| DOI | widely recognised and cited; strong for datasets and publications | fees and mandatory metadata per identifier; suited to versions of a dataset rather than to hundreds of thousands of objects |
| Handle | mature, used by many repositories | a separate resolver infrastructure; the Rijksmuseum, for example, once used Handles for its objects and later moved to its own HTTP identifiers |
| Plain persistent HTTP URIs on an own domain | simplest; accepted by NDE as persistent URIs | the promise rests only on the domain; no global fallback resolver |

The schemes can be combined: ARKs for objects and images, DOIs for released versions of a dataset.

**B. The form of the identifier.** **[choice]**

| | Short number with a prefix (Rijksmuseum, British Library, BnF) | UUID (Getty, Yale LUX) |
|---|---|---|
| Readability | shorter, easier for people | 36 characters |
| Who assigns it | one central minter | anyone, anywhere, without coordination |
| Several workstations, offline work | needs a minting service or reserved ranges | works without a network |
| Type in the identifier | yes; if the type changes, the number "lies" | no; the type is in the metadata |
| Derived identifiers (work → image) | by a numbering rule | UUIDv5 computed from the parent's UUID |
| Reveals order and counts | yes | UUIDv7 reveals the creation time; v4 and v5 reveal nothing |

UUID versions differ as well: **v4** is random; **v5** is derived deterministically from a name or a parent identifier, so it can be recomputed (useful for derived nodes, risky if the source changes); **v7** is time-ordered, which sorts well in databases and logs but discloses when an identifier was created. Where readability matters, a shorter display form (for example base32, 26 characters) can be shown to people, but the canonical form of the PID must stay one.

**1. Where the work UUID comes from.** **[choice]**

| Option | Advantage | Risk |
|---|---|---|
| (a) UUID from the collection management system, frozen as a stored value | already exists; one identifier across systems | the system may recalculate or reassign it after a record merge or migration, so it must be copied once and never derived again |
| (b) the institution's own UUID, kept in the identity map | fully under the institution's control, independent of any vendor | one more identifier to maintain and map to the CMS record |

**2. Bare UUID or a shoulder per entity type.** **[choice]**

| Option | Form | Advantage | Risk |
|---|---|---|---|
| bare UUID | `ark:12345/{uuid}` | one rule for every entity; nothing in the PID can become wrong | a person cannot tell a work from an image by looking at the PID |
| shoulder per type | `ark:12345/{shoulder}{uuid}`, e.g. `s1` work, `m1` image, `r1` dataset | the type is readable; different entity types can be resolved or delegated separately | the type is written into the PID, so an entity must never change type (a part becoming a work is handled by a new PID and a redirect); the metadata record needs its own shoulder too |

ARK Alliance rules for shoulders: a shoulder starts with a lowercase letter and ends with its first digit, so the boundary to the rest of the name is always unambiguous. For testing, use the test NAAN `99999` rather than a test shoulder under the real NAAN: a test PID published once becomes a real one.

**3. Canonical form of the UUID.** **[choice]** Hyphens in an ARK are identity-inert: `ark:12345/01a21438-5b5e-…` and `ark:12345/01a214385b5e…` are the same identifier, and the N2T resolver strips the hyphens. Either keep them (the PID then matches the UUID in the data letter by letter) or drop them (32 hexadecimal characters, the form N2T passes on). In both cases the resolver must accept both forms, accept the older form with a slash after `ark:`, keep suffixes such as `/manifest`, lowercase the input and redirect to the canonical form. An illustrative Apache sketch for a bare UUID in the hyphenated canonical form (not tested; a shoulder would need one more group; `tolower` must be declared in the server configuration with `RewriteMap tolower int:tolower`):

  ```
  RewriteRule ^ark:/?([0-9]+)/([0-9a-fA-F]{8})([0-9a-fA-F]{4})([0-9a-fA-F]{4})([0-9a-fA-F]{4})([0-9a-fA-F]{12})(/.*)?$ /ark:$1/${tolower:$2-$3-$4-$5-$6}$7 [R=301,L,QSA]
  ```
  (adapted from the NDE blog post "Can I use UUIDs with ARK?")

**4. Which hostname makes the PID actionable.** **[choice]** The global resolver (`https://n2t.net/ark:12345/…`), the institution's own subdomain reserved for identifiers (e.g. `https://id.example.org/ark:12345/…`), or both. Source data are not affected, because they hold only the UUID; published Linked Data are, so the choice must be made before the first public Linked Data and then kept (section 6).

**5. Where the resolver runs.** **[choice]**

| Option | Advantage | Risk |
|---|---|---|
| Global resolver only (N2T) | nothing to host; works from the day the NAAN is registered | N2T only forwards; tombstones, content negotiation and records must live on the target site |
| Own web server (e.g. Apache or nginx) | full control: any status code including `410`, content negotiation (HTML for people, JSON-LD for machines), any number of rules | a server to operate and keep alive through every reorganisation |
| Static hosting with redirect rules | no server to operate; rules versioned in Git | limits apply. On Cloudflare Pages, for example (as of November 2026), redirect rules support 301, 302, 303, 307 and 308 but not `410`, and are capped at 2 000 static and 100 dynamic rules; `410` and content negotiation need code at the edge |

Whichever option is chosen, the redirect rules for exceptions (merged, split and removed records) should be generated from the identity map by a script, never written by hand, and the accounts must belong to the institution, with at least two administrators.

Whatever the choices:

- **Register a NAAN** at arks.org. Registration needs no live server, and the resolver address can be changed later. **[settled]**
- **Removed things** get a `301` to their replacement or a `410 Gone` with a tombstone, never a `404`, following the NDE requirements. **[proposal]**
- **The shoulder, if used, is derived from the type of the record**, not stored as an extra field; the data still hold only the UUID. **[proposal]**

Outline of a PID policy **[proposal]**:
1. What has a PID: work, master image, edition with human work, metadata record.
2. How it is built: `ark:{NAAN}/{UUID}` or `ark:{NAAN}/{shoulder}{UUID}`, with the UUID taken from the data.
3. Canonical form and accepted variants.
4. Inflections and suffixes: `?info`, `/manifest`.
5. Treatment of merged, split and removed records.
6. Rules for publication: which hostnames, from which phase.
7. Commitment statement and responsible role.

---

## 6. Phases

| Phase | What happens |
|---|---|
| 0 (now) | Register a NAAN and write the PID policy. PIDs are **assigned** by rule; nothing `ark:` is written into the data and nothing is public. |
| 1 | Internal IIIF server and resolver inside the network. PIDs become **resolvable internally**. |
| 2 | Publication. Choose the public hostname, update the NAAN record, and PIDs become **resolvable publicly**. |

The public domain and resolver (N2T or an own hostname) are deliberately chosen only in phase 2. Because source data store only the UUID, nothing in them has to be rewritten. Phase 2 must, however, come before the first public Linked Data (step 2 of the companion document), because those carry absolute URIs that cannot change later. **[settled]**

---

## 7. URL paths and aliases **[proposal]**

The PID carries no category, while URLs do:

```
/object/{uuid}                   work
/image/{uuid}                    image (master, edition with human work)
/iiif/manifest/{uuid-of-work}    manifest of the work
/iiif/3/{uuid}                   IIIF Image API
/dataset/{name}                  dataset
```

Hosts are separated by role (identifiers, media/IIIF, web).

**Aliases by inventory number** make internal work convenient:

```
/object/P1234            → 302 → /object/7c3f9a2e-1d4b-5e8f-9a6c-2b1d0e4f8a37
/iiif/manifest/P1234     → 302 → /iiif/manifest/7c3f9a2e-…
```

- An alias only redirects; it is never stored as an identifier.
- **Which redirect code.** **[choice]** A temporary redirect (`302`) fits aliases best, because an inventory number can be corrected and then point elsewhere. `301` tells caches and search engines that the mapping is permanent, which is only true for aliases that can never change. `303 See Other` is the Linked Data convention for redirecting from a real-world thing to a document about it; it fits a PID of a work that resolves to its description, less an alias.
- Inventory numbers are normalised the same way as in file names: no spaces and no leading zeros in the stem number, while subnumbers keep theirs (`O012345-001` becomes `O12345-001`).
- If one number matches several works, the resolver returns a list (`300`), never a random work.
- **Matching inventory numbers to works.** Automatic matching only by the internal record ID of the collection management system; a match by inventory number alone creates a candidate for a person to confirm. An inventory number is not always one work (albums, sheets) and can be reused, so automatic matching on it would silently assign someone else's identity.

---

## 8. IIIF manifests **[proposal]**

| Manifest | Stored as a file | Generated on the fly |
|---|---|---|
| Advantage | can be archived, cited and versioned; served by any static host | always current; one generator instead of hundreds of thousands of files; filters (campaign, image type) are free |
| Risk | must be regenerated after every change; files drift from the data | needs a running service; what a user saw yesterday is not kept unless logged |

| Content | All images | Curated selection |
|---|---|---|
| Advantage | complete, no human work | shows what the institution stands behind; most paintings need one image |
| Risk | exposes working images (test shots, documentation of damage) | needs a curator and a rule for when to update |

The combination proposed here: a **curated public manifest stored as a file** and identified by the work UUID, and an **internal manifest with everything, generated on the fly**. **[proposal]**

- **Today and target.** The current NGP convention names both manifests after the inventory number (`{InvNo}_manifest.json`, `{InvNo}_manifest_public.json`) and also mentions file names in IIIF URLs. This proposal moves both to UUIDs, keeps inventory numbers only as aliases, and generates the internal manifest instead of storing it. The convention would follow in a later version.
- **IIIF `Choice`** for aligned variants of one view (lighting, multispectral bands, original versus edited). Layer labels come from an imaging paradata vocabulary.

```json
{
  "type": "Canvas",
  "items": [{ "type": "AnnotationPage", "items": [{
    "type": "Annotation", "motivation": "painting",
    "body": { "type": "Choice", "items": [
      { "id": "https://{host}/iiif/3/{uuid-a}/full/max/0/default.jpg", "type": "Image",
        "label": { "en": ["Diffuse light"] } },
      { "id": "https://{host}/iiif/3/{uuid-b}/full/max/0/default.jpg", "type": "Image",
        "label": { "en": ["Raking light, left"] } }
    ]}
  }]}]
}
```

---

## 9. Database as a projection **[proposal]**

**[choice]** where the truth lives:

| Option | Advantage | Risk |
|---|---|---|
| Files with metadata records are the source; the database is a projection | rebuildable at any time; no lock-in to one database or vendor; the archive is understandable without the application | the loader must be idempotent; queries need an index; two copies of the data to keep in step |
| The database is the source; files are exported from it | familiar; transactions, constraints and queries in one place | the data depend on the application and its vendor; an export is only as complete as the last export |

This proposal takes the first option:

```
capture → pipeline (files + metadata records, no database writes)
        → package → ingest into storage
        → loader reads all metadata records → database (projection, rebuildable)
        → manifests, datasets and indexes generated from it
```

- The loader is the only process that writes to the database. Loading is idempotent by UUID; rebuilding means reloading all packages.
- **Decisions made after ingest** (curatorial selection, corrections): **[choice]** stored as files next to the package, which keeps the database rebuildable but adds files to version, or only in the database, which is simpler but makes the database a source of truth for them.
- The **identity map** is a versioned file of digitised works (work UUID ↔ current and former inventory numbers ↔ image UUIDs). It can be published, for example on GitHub. **[choice]** Public in full, public without the internal record IDs of the collection management system, or internal only; the decision should be made consciously, because internal IDs reveal the structure of the source system. It does not replace the collection dataset of the companion document, which covers all works from the collection management system; the two are joined by the work UUID, and the identity map is the layer that attaches images to the works.

---

## 10. Open questions

1. When a collection management system merges two records or corrects an inventory number, what happens to its UUID, and how should the PID policy treat such cases?
2. Is a UUID in an ARK acceptable in practice? It is long, but a distributed pipeline needs no central minter.
3. Do shoulders per entity type pay off in practice, or does the stability of a bare UUID matter more?
4. Is a curated public manifest combined with an on-the-fly internal manifest compatible with how aggregators harvest IIIF?
5. Does a PID that is assigned but not yet resolvable cause problems in practice?
6. Should decisions made after ingest (curatorial selection, corrections) be stored as files next to the package or only in the database?

Feedback is welcome.

---

## References

- NDE, Requirements for Collection Management Systems: https://docs.nde.nl/requirements-collection-management-systems/
- NDE, Persistent HTTP URIs: https://docs.nde.nl/persistent-uris
- NDE blog, "Can I use UUIDs with ARK?" (26 January 2026): https://github.com/netwerk-digitaal-erfgoed/netwerk-digitaal-erfgoed.github.io/blob/main/blog/2026-01-26-ark-uuid-hyphen.md
- ARK Alliance, NAANs and systems: https://arks.org/about/ark-naans-and-systems/
- ARK Alliance, shoulders: https://arks.org/about/shoulders
- ARK Alliance, FAQ (hyphens, slash after `ark:`): https://arks.org/about/ark-faq-en
- IIIF Presentation API 3.0: https://iiif.io/api/presentation/3.0/
- OCFL 1.1 specification: https://ocfl.io/1.1/spec/
