# The sWADAH Metadata Format (SMF): A Librarian's Guide and Crosswalk to Selective MARC 21 and Dublin Core

**White Paper & Metadata Standard Specification — Version 1.0**

### Authors

**Khairul Asyrani bin Sulaiman**<sup>1,\*</sup> & **Gemini (Google DeepMind / Antigravity AI Research Assistant)**<sup>2</sup>

<sup>1</sup> Perpustakaan Tuanku Bainun, Universiti Pendidikan Sultan Idris (UPSI), Tanjong Malim, Perak, Malaysia  
<sup>\*</sup> Corresponding Author — Email: [asyrani@upsi.edu.my](mailto:asyrani@upsi.edu.my)  
<sup>2</sup> Google DeepMind — Antigravity Agentic AI Research Assistant (AI Co-Author)

> **Contributor Roles & Attribution:** *Khairul Asyrani bin Sulaiman* — Conceptualization, sWADAH Stream Platform & Metadata Schema Design, Institutional Governance, Lead Authorship, and Normative Review. *Gemini (Google DeepMind / Antigravity)* — Schema Formalization, MARC 21 and Dublin Core Crosswalk Analysis, FAIR/MOSP Alignment, and Technical Documentation Co-Authorship.

| Attribute | Details |
|---|---|
| **Specification Title** | sWADAH Metadata Format (SMF) v1.0 |
| **Lead Author** | Khairul Asyrani bin Sulaiman ([asyrani@upsi.edu.my](mailto:asyrani@upsi.edu.my)) |
| **Co-Author** | Gemini (Google DeepMind / Antigravity AI Research Assistant) |
| **Affiliation** | Perpustakaan Tuanku Bainun, Universiti Pendidikan Sultan Idris (UPSI) |
| **Reference Platform** | sWADAH Stream Institutional Digital Repository (Item Cataloguing Interface) |
| **Proposed Namespace URI** | `https://swadah.org/ns/smf/1.0/` *(prefix: `smf:`)* |
| **Interoperability Standards** | Selective MARC 21 (32 Bibliographic & Holdings Tags), Dublin Core (`oai_dc` & `uketd_dc`), FAIR Data Principles, Malaysia Open Science Platform (MOSP) |
| **Date** | December 2026 |
| **Language** | English |

**Suggested Citation:**  
Khairul Asyrani bin Sulaiman, & Gemini (Google DeepMind / Antigravity). (2026). *The sWADAH Metadata Format (SMF): A Librarian's Guide and Crosswalk to Selective MARC 21 and Dublin Core* (Version 1.0). Perpustakaan Tuanku Bainun, Universiti Pendidikan Sultan Idris.

---

## Abstract

Librarians managing institutional digital repositories work daily at the intersection of two essential metadata worlds: **MARC 21**, which provides the detailed bibliographic discipline familiar to cataloguers, and **Dublin Core (DC)**, which enables repository records to be harvested and discovered worldwide through the Open Archives Initiative Protocol for Metadata Harvesting (OAI-PMH). This white paper formally declares the complete set of metadata fields displayed on the **Item Cataloguing interface** of **sWADAH Stream** as the **sWADAH Metadata Format (SMF v1.0)**.

Written specifically for librarians, cataloguers, repository managers, and library administrators, this document focuses strictly on what appears on screen during item cataloguing—without technical database or programming jargon. It defines all **68 logical SMF metadata elements** (covering **88 individual input fields** across six on-screen sections), documents their direct crosswalk to **32 selective MARC 21 tags** explicitly displayed in sWADAH, and provides a transparent, accurate reference to the **Dublin Core mappings currently implemented** in this version of sWADAH (both on-screen cataloguing badges and live OAI-PMH `oai_dc` and `uketd_dc` harvesting). Finally, it shows how sWADAH's built-in Research Data Management (RDM) fields align with international **FAIR Data Principles** and the **Malaysia Open Science Platform (MOSP)**.

**Keywords:** sWADAH Metadata Format (SMF), MARC 21, Dublin Core, OAI-PMH, Metadata Crosswalk, Institutional Repository, Academic Libraries, FAIR Data, MOSP, Research Data Management.

---

## Executive Summary

**sWADAH Stream**, developed by Perpustakaan Tuanku Bainun, Universiti Pendidikan Sultan Idris (UPSI), equips libraries to catalogue and preserve diverse institutional collections—including electronic theses and dissertations (ETDs), journal articles, books, conference papers, research datasets, and photographic archives—through a single, MARC-guided web cataloguing screen.

This white paper formally establishes that cataloguing screen as the **sWADAH Metadata Format (SMF v1.0)** so institutions can adopt, teach, cite, and publish it as a clear metadata standard:

- **68 Logical SMF Metadata Elements (88 Input Fields on Screen):** Organized into the exact six metadata sections librarians complete on the Item Cataloguing screen:
  1. *Item Classification & Access Control* (6 fields)
  2. *Bibliographic Metadata* (29 fields)
  3. *Notes & Additional Descriptions* (12 fields)
  4. *Subject Entries & Additional Contributors* (13 logical elements across 33 repeatable input slots)
  5. *Holdings Location & Online Resource Links* (5 fields)
  6. *Text Composers* (3 fields: Abstract/Full Text, Abstract Indicator, and References)
- **Selective MARC 21 Crosswalk (32 Tags Displayed on Screen):** **59 logical SMF elements** carry explicit MARC 21 tags (`020` through `856`) directly on screen, allowing MARC-trained cataloguers to enter bibliographic, dissertation, RDM, and holdings information with familiar subfield structure. The remaining **9 elements** (access controls, local folders, controlled subject classification, accession numbers, and text composers) are clearly identified as **Repository-Specific / Non-MARC**.
- **Currently Implemented Dublin Core Crosswalk:** This paper documents strictly what is **active in the current version of sWADAH**:
  - **On-Screen Dublin Core Badges:** All **15 Simple Dublin Core elements** (`dc.title` through `dc.rights`, plus `dc.identifier.uri`) appear visibly as orange reference labels beside their corresponding fields on the cataloguing screen.
  - **Live OAI-PMH 2.0 Harvesting (`oai_dc` & `uketd_dc`):** Clearly documents the exact subset of catalogued screen fields currently transmitted to external harvesters in Standard Dublin Core (`oai_dc`) and UK Electronic Theses & Dissertations Dublin Core (`uketd_dc`).
- **FAIR & MOSP Open Science Readiness:** Demonstrates how sWADAH's on-screen RDM fields—such as *File Format*, *Funding Info*, *Terms of Governing Use*, *Data Collection*, *Ethical Approval*, *Genre/Form*, *Software Used*, and *Data Source*—align institutional repositories with FAIR principles and MOSP standards.

---

## Table of Contents

1. [Introduction: What Is the sWADAH Metadata Format (SMF)?](#1-introduction-what-is-the-swadah-metadata-format-smf)
2. [Master Quick-Reference Crosswalk Matrix](#2-master-quick-reference-crosswalk-matrix)
3. [Plain-English Field-by-Field Cataloguing Guide](#3-plain-english-field-by-field-cataloguing-guide)
4. [Understanding the Selective MARC 21 Crosswalk](#4-understanding-the-selective-marc-21-crosswalk)
5. [Understanding the Current Dublin Core Crosswalk in sWADAH](#5-understanding-the-current-dublin-core-crosswalk-in-swadah)
6. [Alignment with FAIR Data Principles and the Malaysia Open Science Platform (MOSP)](#6-alignment-with-fair-data-principles-and-the-malaysia-open-science-platform-mosp)
7. [References and Standards](#7-references-and-standards)

---

## 1. Introduction: What Is the sWADAH Metadata Format (SMF)?

### 1.1 Why Declare SMF?

Every library cataloguer knows the practical gap between integrated library systems (ILS) and digital repositories. Traditional library catalogues use **MARC 21**, which offers rich subfield precision—separating a main title (`245 $a`) from a subtitle (`245 $b`), or a publisher's city (`264 $a`) from the publisher's name (`264 $b`) and publication year (`264 $c`). On the other hand, digital repository harvesters rely on **Dublin Core (DC)**, a compact set of 15 general elements designed for cross-institutional search portals and national aggregators.

**sWADAH Stream** bridges these two worlds right on its **Item Cataloguing interface**. Instead of forcing librarians to choose between an overwhelmingly complex 200-tag MARC editor and an overly simplistic 15-field Dublin Core form, sWADAH presents a curated, familiar set of selective MARC 21 fields alongside repository access controls, text composers, and modern Research Data Management (RDM) fields.

Formally declaring these on-screen fields as the **sWADAH Metadata Format (SMF v1.0)** gives libraries:

- A **standardized cataloguing manual and reference** that librarians can consult directly while entering records.
- A **transparent crosswalk** showing exactly which MARC 21 tags are represented on screen and which Dublin Core elements are currently active in sWADAH.
- A **citable institutional metadata specification** for library policies, repository accreditation, and national open science reporting.

### 1.2 How the Item Cataloguing Screen Is Organized

When a cataloguer opens the Item Cataloguing screen in sWADAH Stream, metadata entry is grouped into **six clear sections** (digital file upload boxes—such as PDFs and images—are handled separately as file attachments and are outside the scope of this metadata field specification):

| On-Screen Section | Logical SMF Elements | Individual Input Fields | MARC-Tagged on Screen | Repository-Specific (Non-MARC) |
|---|---:|---:|---:|---:|
| **1. Item Classification & Access Control** | 6 | 6 | 0 | 6 |
| **2. Bibliographic Metadata** | 29 | 29 | 29 | 0 |
| **3. Notes & Additional Descriptions** | 12 | 12 | 12 | 0 |
| **4. Subject Entries & Additional Contributors** | 13 | 33 | 13 *(33 slots)* | 0 |
| **5. Holdings Location & Online Resource Links** | 5 | 5 | 5 | 0 |
| **6. Text Composers (Abstract & References)** | 3 | 3 | 0 | 3 |
| **Total** | **68** | **88** | **59 (79 slots)** | **9** |

> **Configurable Visibility & Labels:** Through the sWADAH Configurator, library administrators may hide optional fields or customize display labels (for example, renaming *Publisher* or *Subject* to suit local terminology) without changing the underlying SMF element meaning or crosswalk behavior.

---

## 2. Master Quick-Reference Crosswalk Matrix

Use the tables below as an at-a-glance desk reference. Each row pairs the **visible label on the Item Cataloguing screen** with its **SMF Element Code**, its **on-screen MARC 21 tag**, and its **currently implemented Dublin Core mapping** (distinguishing between the orange *On-Screen Badge* shown to cataloguers and live *OAI-PMH* output in `oai_dc` and `uketd_dc`).

### 2.1 Section 1: Item Classification & Access Control

| On-Screen Field Label | SMF Element Code | MARC 21 Tag (On Screen) | Current Dublin Core Mapping in sWADAH |
|---|---|---|---|
| **Type** *(Required)* | `smf:type` | Repository-Specific / Non-MARC | **Badge:** `dc.type` · **OAI-PMH:** `dc:type` (`oai_dc`, `uketd_dc`) & OAI `<setSpec>` |
| **Initial Status** | `smf:accessStatus` | Repository-Specific / Non-MARC | **Badge:** `dc.rights` · **OAI-PMH:** `dc:rights` (`oai_dc`), `dcterms:accessRights` (`uketd_dc`) |
| **End Date for Embargo** | `smf:embargoEndDate` | Repository-Specific / Non-MARC | Not mapped to DC in current version |
| **Folder** | `smf:collectionFolder` | Repository-Specific / Non-MARC | Not mapped to DC in current version |
| **Subject** *(Controlled List)* | `smf:controlledSubject` | Repository-Specific / Non-MARC | **OAI-PMH:** `dc:subject` (`oai_dc`, `uketd_dc`) & OAI `LSH:` `<setSpec>` |
| **Accession Number** | `smf:accessionNumber` | Repository-Specific / Non-MARC | Not mapped to DC in current version |

### 2.2 Section 2: Bibliographic Metadata

| On-Screen Field Label | SMF Element Code | MARC 21 Tag (On Screen) | Current Dublin Core Mapping in sWADAH |
|---|---|---|---|
| **ISBN** | `smf:isbn` | `020 $a` | Not mapped to DC in current version |
| **ISSN** | `smf:issn` | `022 $a` | Not mapped to DC in current version |
| **Identifier** *(DOI / Standard ID)* | `smf:standardIdentifier` | `024 $a` | **Badge:** `dc.identifier` *(not yet exported in OAI-PMH)* |
| **Language Code** | `smf:language` | `041 $a` | **Badge:** `dc.language` · **OAI-PMH:** `dc:language` (`oai_dc`, `uketd_dc`) |
| **Call Number** | `smf:callNumber` | `090 $a` | Not mapped to DC in current version |
| **Local Cutter Number** | `smf:cutterNumber` | `090 $b` | Not mapped to DC in current version |
| **Author ID** | `smf:creatorId` | `100 $0` | Not mapped to DC in current version |
| **Main Author** | `smf:creatorName` | `100 $a` | **Badge:** `dc.creator` · **OAI-PMH:** `dc:creator` (`oai_dc`, `uketd_dc`) |
| **Author Title** | `smf:creatorTitle` | `100 $c` | Not mapped to DC in current version |
| **Dates Associated with Author** | `smf:creatorDates` | `100 $d` | Not mapped to DC in current version |
| **Roles** *(Main Author Role)* | `smf:creatorRole` | `100 $e` | Not mapped to DC in current version |
| **Full Author Name** | `smf:creatorFullerName` | `100 $q` | Not mapped to DC in current version |
| **Title** *(Required)* | `smf:title` | `245 $a` | **Badge:** `dc.title` · **OAI-PMH:** `dc:title` (`oai_dc`, `uketd_dc`) |
| **Remainder of Title** | `smf:titleSubtitle` | `245 $b` | Not mapped to DC in current version |
| **Statement of Responsibility** | `smf:statementOfResponsibility` | `245 $c` | Not mapped to DC in current version |
| **Varying Form of Title** | `smf:variantTitle` | `246 $a` | Not mapped to DC in current version |
| **Remainder of Title** *(Varying)* | `smf:variantTitleSubtitle` | `246 $b` | Not mapped to DC in current version |
| **Misc. Information** *(Varying)* | `smf:variantTitleMisc` | `246 $g` | Not mapped to DC in current version |
| **Edition** | `smf:edition` | `250 $a` | Not mapped to DC in current version |
| **Publication (Place of Production)** | `smf:placeOfPublication` | `264 $a` | **Badge:** `dc.publisher` · **OAI-PMH:** `dc:publisher` (`oai_dc`) |
| **Name of Publisher** | `smf:publisher` | `264 $b` | **OAI-PMH:** `dc:relation` (`oai_dc`, fallback) & `uketdterms:department` (`uketd_dc`, fallback) |
| **Year of Publication** | `smf:publicationYear` | `264 $c` | **Badge:** `dc.date` · **OAI-PMH:** `dc:date` (`oai_dc`, `uketd_dc`) & `dcterms:issued` (`uketd_dc`) |
| **Physical Description** *(Extent)* | `smf:extent` | `300 $a` | **Badge:** `dc.format` *(not exported in OAI-PMH)* |
| **Other Physical Details** | `smf:otherPhysicalDetails` | `300 $b` | Not mapped to DC in current version |
| **Dimensions** | `smf:dimensions` | `300 $c` | Not mapped to DC in current version |
| **Accompanying Material** | `smf:accompanyingMaterial` | `300 $e` | Not mapped to DC in current version |
| **File Format** | `smf:fileFormat` | `347 $a` | Not mapped to DC in current version |
| **Series** | `smf:seriesTitle` | `490 $a` | Not mapped to DC in current version |
| **Volume** *(Series Volume)* | `smf:seriesVolume` | `490 $v` | Not mapped to DC in current version |

### 2.3 Section 3: Notes & Additional Descriptions

| On-Screen Field Label | SMF Element Code | MARC 21 Tag (On Screen) | Current Dublin Core Mapping in sWADAH |
|---|---|---|---|
| **Notes** | `smf:generalNote` | `500 $a` | **Badge:** `dc.description` *(not yet exported in OAI-PMH)* |
| **Dissertation Note** | `smf:dissertationNote` | `502 $a` | Not mapped to DC in current version |
| **Degree Type** | `smf:degreeType` | `502 $b` | **OAI-PMH:** `uketdterms:qualificationlevel` (`uketd_dc` only) |
| **Name of Granting Institution** | `smf:grantingInstitution` | `502 $c` | Not mapped to DC in current version |
| **Year of Degree** | `smf:degreeYear` | `502 $d` | Not mapped to DC in current version |
| **Summary** | `smf:summary` | `520 $a` | Not mapped to DC in current version |
| **Geographic Coverage Note** | `smf:geographicCoverage` | `522 $a` | **Badge:** `dc.coverage` *(not yet exported in OAI-PMH)* |
| **Original Version Note** | `smf:originalVersion` | `534 $t` | **Badge:** `dc.source` · **OAI-PMH:** `dc:source` (`oai_dc`, `uketd_dc`) |
| **Funding Info** | `smf:fundingInfo` | `536 $a` | Not mapped to DC in current version |
| **Terms of Governing Use** | `smf:termsOfUse` | `540 $a` | **Badge:** `dc.rights` *(not yet exported in OAI-PMH)* |
| **Data Collection** *(Methodology)* | `smf:methodology` | `567 $a` | Not mapped to DC in current version |
| **Ethical Approval** | `smf:ethicalApproval` | `590 $a` | Not mapped to DC in current version |

### 2.4 Section 4: Subject Entries & Additional Contributors

| On-Screen Field Label | SMF Element Code | MARC 21 Tag (On Screen) | Current Dublin Core Mapping in sWADAH |
|---|---|---|---|
| **Subject Added Entry - Personal Name** | `smf:subjectPersonalName` | `600 $a` | Not mapped to DC in current version |
| **General Subdivision** *(Personal Subject)* | `smf:subjectPersonalGeneralSubdivision` | `600 $x` | Not mapped to DC in current version |
| **Chronological Subdivision** *(Personal Subject)* | `smf:subjectPersonalChronologicalSubdivision` | `600 $y` | Not mapped to DC in current version |
| **Subject Entry - Topical Term** *(×3 repeatable)* | `smf:subjectTopical` | `650 $a` | **Badge:** `dc.subject` *(not yet exported in OAI-PMH)* |
| **Genre/Form** | `smf:genreForm` | `655 $a` | Not mapped to DC in current version |
| **Additional Authors — Name** *(×10 repeatable)* | `smf:contributorName` | `700 $a` | **Badge:** `dc.contributor` *(not yet exported in OAI-PMH)* |
| **Additional Authors — Role** *(×10 repeatable)* | `smf:contributorRole` | `700 $e` | Not mapped to DC in current version |
| **Corporate Name** | `smf:corporateName` | `710 $a` | **OAI-PMH:** `uketdterms:institution` (`uketd_dc`) & fallback `dc:creator` if Main Author is blank |
| **Subordinate Unit** *(Corporate Name)* | `smf:corporateSubordinateUnit` | `710 $b` | Not mapped to DC in current version |
| **Relator Term** *(Corporate Name)* | `smf:corporateRelator` | `710 $e` | Not mapped to DC in current version |
| **Software Used** | `smf:softwareUsed` | `753 $a` | Not mapped to DC in current version |
| **Data Source** | `smf:dataSource` | `786 $a` | Not mapped to DC in current version |
| **Other Relationship Entry** | `smf:otherRelationship` | `787 $n` | **Badge:** `dc.relation` · **OAI-PMH:** `dc:relation` (`oai_dc`), `uketdterms:department` (`uketd_dc`) |

### 2.5 Section 5: Holdings Location & Online Resource Links

| On-Screen Field Label | SMF Element Code | MARC 21 Tag (On Screen) | Current Dublin Core Mapping in sWADAH |
|---|---|---|---|
| **Location** | `smf:holdingInstitution` | `852 $a` | Not mapped to DC in current version |
| **Sublocation or Collection** | `smf:holdingSublocation` | `852 $b` | Not mapped to DC in current version |
| **Shelving Location** | `smf:shelvingLocation` | `852 $c` | Not mapped to DC in current version |
| **HTTP Link** | `smf:electronicLocation` | `856 $u` | **Badge:** `dc.identifier.uri` *(not yet exported in OAI-PMH)* |
| **Term of Availability** *(Price)* | `smf:termsOfAvailability` | `020 $c` | Not mapped to DC in current version |

### 2.6 Section 6: Text Composers

| On-Screen Field Label | SMF Element Code | MARC 21 Tag (On Screen) | Current Dublin Core Mapping in sWADAH |
|---|---|---|---|
| **Abstract / Full Text Composer** | `smf:abstractOrFulltext` | Repository-Specific / Non-MARC | **Badge:** `dc.description` · **OAI-PMH:** `dcterms:abstract` (`uketd_dc` only) |
| **This is Abstract** *(Checkbox)* | `smf:isAbstractFlag` | Repository-Specific / Non-MARC | Not mapped directly *(labels whether the composer holds an Abstract or Full Text)* |
| **Reference Composer** | `smf:references` | Repository-Specific / Non-MARC | **OAI-PMH:** `dcterms:references` (`uketd_dc` only) |

---

## 3. Plain-English Field-by-Field Cataloguing Guide

This section walks through every metadata field in the exact order librarians encounter it on the **Item Cataloguing screen**. Each entry explains what to enter, its MARC 21 tag (where applicable), its currently implemented Dublin Core mapping in sWADAH, and a practical example.

---

### 3.1 Item Classification & Access Control

#### 1. Type (`smf:type`) — *Required*
- **Purpose & Cataloguing Guidance:** Classifies the general category of the item using a dropdown list managed by the repository administrator (default choices: *Thesis*, *Article*, *Book*, *Book Section*, *Conference Item*, *Monograph*, *Photo*, *CD/DVD Image*). Required before saving any record.
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.type`**. Actively exported in OAI-PMH as **`<dc:type>`** (in both `oai_dc` and `uketd_dc`) and used to organize OAI-PMH harvesting sets (`<setSpec>`).
- **Example:** `Thesis`

#### 2. Initial Status (`smf:accessStatus`)
- **Purpose & Cataloguing Guidance:** Controls who can see the record and open its attached files. Librarians select from five access levels aligned with open-access terminology: *Available (`openAccess`)*, *Limited (`restrictedAccess`)*, *Final Processing (`restrictedAccess`)*, *Embargo (`embargoedAccess`)*, or *Unlisted (`closedAccess`)*. Only *Available* items are harvested through OAI-PMH.
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.rights`**. Actively exported in OAI-PMH as **`<dc:rights>`** in `oai_dc` and **`<dcterms:accessRights>`** in `uketd_dc` (emitting `openAccess` for harvested records).
- **Example:** `Available (openAccess)`

#### 3. End Date for Embargo (`smf:embargoEndDate`)
- **Purpose & Cataloguing Guidance:** A calendar date picker used when *Initial Status* is set to *Embargo*, specifying the date on which access restrictions expire (defaults automatically to the institution's configured embargo period, such as 365 days).
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `2027-12-01`

#### 4. Folder (`smf:collectionFolder`)
- **Purpose & Cataloguing Guidance:** Places the item inside a named local collection or thematic folder selected via the folder lookup button (for example, a special exhibition, departmental collection, or photographic album). Supports browsing via the public Folder Browser.
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Postgraduate Theses & Open Datasets`

#### 5. Subject *(Controlled Institutional Subject Heading)* (`smf:controlledSubject`)
- **Purpose & Cataloguing Guidance:** Assigns one or more standardized broad subject categories chosen via the subject lookup list (by default seeded with the 21 Library of Congress Classification main classes `A`–`Z`, such as *Education*, *Law*, *Science*, or *Library Science*). Powers the public Subject Browser and OAI-PMH subject sets.
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** No on-screen badge, but actively exported in OAI-PMH as **`<dc:subject>`** (in both `oai_dc` and `uketd_dc`) and exposed as OAI-PMH subject harvesting sets (`LSH:`).
- **Example:** `L, Z` *(representing Education; Bibliography, Library Science, Information Resources)*

#### 6. Accession Number (`smf:accessionNumber`)
- **Purpose & Cataloguing Guidance:** A read-only local inventory identifier automatically generated by sWADAH when a new item is created (displayed when accession numbers are enabled by the administrator).
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `1796085716420`

---

### 3.2 Bibliographic Metadata

#### 7. ISBN (`smf:isbn`)
- **Purpose & Cataloguing Guidance:** Records the International Standard Book Number (10-digit or 13-digit) for books, monographs, and book chapters. Can be auto-filled when using the *Fetch DOI* button.
- **MARC 21 Crosswalk:** **MARC `020 $a`** — International Standard Book Number.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `978-967-2159-84-1`

#### 8. ISSN (`smf:issn`)
- **Purpose & Cataloguing Guidance:** Records the 8-character International Standard Serial Number for journals or host serials of deposited articles. Paired with the **Check Policy** button to look up publisher open-access and self-archiving rules via Open Policy Finder (formerly Sherpa RoMEO).
- **MARC 21 Crosswalk:** **MARC `022 $a`** — International Standard Serial Number.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `2289-7216`

#### 9. Identifier (`smf:standardIdentifier`)
- **Purpose & Cataloguing Guidance:** Stores a persistent third-party standard identifier—most commonly a Digital Object Identifier (DOI)—for scholarly articles or research datasets. Paired with the **Fetch DOI** button, which retrieves bibliographic metadata from Crossref and auto-fills Title, Authors, Publisher, Year, ISSN/ISBN, Physical Description, Link, and Abstract.
- **MARC 21 Crosswalk:** **MARC `024 $a`** — Other Standard Identifier.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.identifier`** *(not yet exported in OAI-PMH `oai_dc` / `uketd_dc`)*.
- **Example:** `10.37134/jictie.vol12.1.2026`

#### 10. Language Code (`smf:language`)
- **Purpose & Cataloguing Guidance:** Records the primary language of the item using three-letter language codes from a configurable dropdown menu (default choices: `zsm` Standard Malay, `eng` English, `chi` Chinese, `tam` Tamil, `ara` Arabic; default `zsm`).
- **MARC 21 Crosswalk:** **MARC `041 $a`** — Language Code.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.language`**. Actively exported in OAI-PMH as **`<dc:language>`** (in both `oai_dc` and `uketd_dc`).
- **Example:** `zsm`

#### 11. Call Number (`smf:callNumber`)
- **Purpose & Cataloguing Guidance:** Records the main classification number assigned by the library (such as a Library of Congress Classification or Dewey Decimal stem) for shelf arrangement and catalogue consistency.
- **MARC 21 Crosswalk:** **MARC `090 $a`** — Locally Assigned Call Number (Classification Number).
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Z666.7`

#### 12. Local Cutter Number (`smf:cutterNumber`)
- **Purpose & Cataloguing Guidance:** Records the Cutter number, author mark, and year suffix that completes the local call number begun in `090 $a`.
- **MARC 21 Crosswalk:** **MARC `090 $b`** — Locally Assigned Call Number (Local Cutter / Item Number).
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `.N87 2026`

#### 13. Author ID (`smf:creatorId`)
- **Purpose & Cataloguing Guidance:** Stores a unique identifier for the main author, such as an institutional staff/student ID or an ORCID identifier, to distinguish authors with similar names.
- **MARC 21 Crosswalk:** **MARC `100 $0`** — Authority Record Control Number or Standard Number.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `0000-0002-1825-0097`

#### 14. Main Author (`smf:creatorName`)
- **Purpose & Cataloguing Guidance:** Records the primary personal creator of the work (author, thesis writer, researcher, or photographer) following institutional name-entry conventions (direct order for Malay names, or inverted surname-first order for Western names). Auto-fillable via *Fetch DOI*.
- **MARC 21 Crosswalk:** **MARC `100 $a`** — Main Entry: Personal Name.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.creator`**. Actively exported in OAI-PMH as **`<dc:creator>`** (in both `oai_dc` and `uketd_dc`).
- **Example:** `Nurul Hidayah binti Mansor`

#### 15. Author Title (`smf:creatorTitle`)
- **Purpose & Cataloguing Guidance:** Captures honorifics, academic titles, or words associated with the main author's name (such as *Dr.*, *Prof.*, or *Dato'*).
- **MARC 21 Crosswalk:** **MARC `100 $c`** — Titles and Other Words Associated with a Name.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Dr.`

#### 16. Dates Associated with Author (`smf:creatorDates`)
- **Purpose & Cataloguing Guidance:** Records birth, death, or active years used in library authority work to disambiguate authors sharing identical names.
- **MARC 21 Crosswalk:** **MARC `100 $d`** — Dates Associated with a Name.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `1990-`

#### 17. Roles *(Main Author Role)* (`smf:creatorRole`)
- **Purpose & Cataloguing Guidance:** Specifies the main author's role in creating the item (e.g., *author*, *researcher*, *photographer*, *principal investigator*).
- **MARC 21 Crosswalk:** **MARC `100 $e`** — Relator Term.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `author`

#### 18. Full Author Name (`smf:creatorFullerName`)
- **Purpose & Cataloguing Guidance:** Provides the expanded or complete form of the main author's name when *Main Author* (`100 $a`) uses initials or an abbreviated form.
- **MARC 21 Crosswalk:** **MARC `100 $q`** — Fuller Form of Name.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `(Nurul Hidayah binti Haji Mansor)`

#### 19. Title (`smf:title`) — *Required*
- **Purpose & Cataloguing Guidance:** Records the chief title proper of the resource. Required for every record. Includes a **Check Duplicate** button to verify before saving that the title does not already exist in the repository, and can be auto-filled via *Fetch DOI*.
- **MARC 21 Crosswalk:** **MARC `245 $a`** — Title Statement: Title Proper.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.title`**. Actively exported in OAI-PMH as **`<dc:title>`** (in both `oai_dc` and `uketd_dc`; in `oai_dc`, also combined with the author name to generate `<dc:description>`).
- **Example:** `Institutional Repository Metadata Interoperability in Malaysia`

#### 20. Remainder of Title (`smf:titleSubtitle`)
- **Purpose & Cataloguing Guidance:** Records the subtitle or other title information following the main title proper.
- **MARC 21 Crosswalk:** **MARC `245 $b`** — Remainder of Title.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `A Crosswalk Study of MARC 21, Dublin Core, and FAIR Data Principles`

#### 21. Statement of Responsibility (`smf:statementOfResponsibility`)
- **Purpose & Cataloguing Guidance:** Transcribes the author, editor, or corporate responsibility wording exactly as printed on the title page or document cover.
- **MARC 21 Crosswalk:** **MARC `245 $c`** — Statement of Responsibility.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `by Nurul Hidayah binti Mansor`

#### 22. Varying Form of Title (`smf:variantTitle`)
- **Purpose & Cataloguing Guidance:** Records an alternative, translated, cover, or shortened form of the title (for example, an English translation of a Malay thesis title) to improve user discovery.
- **MARC 21 Crosswalk:** **MARC `246 $a`** — Varying Form of Title: Title Proper / Short Title.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Kesalingoperasian Metadata Repositori Institusi di Malaysia`

#### 23. Remainder of Title *(Varying Title)* (`smf:variantTitleSubtitle`)
- **Purpose & Cataloguing Guidance:** Records the subtitle portion of the varying or translated title entered in `246 $a`.
- **MARC 21 Crosswalk:** **MARC `246 $b`** — Varying Form of Title: Remainder of Title.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Kajian Pemetaan Silang MARC 21 dan Dublin Core`

#### 24. Misc. Information *(Varying Title)* (`smf:variantTitleMisc`)
- **Purpose & Cataloguing Guidance:** Records qualifying notes about the varying title (such as language or source of the variant title).
- **MARC 21 Crosswalk:** **MARC `246 $g`** — Varying Form of Title: Miscellaneous Information.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `(Malay parallel title)`

#### 25. Edition (`smf:edition`)
- **Purpose & Cataloguing Guidance:** Identifies the edition of a publication (e.g., *2nd edition*) or the version number of a report or dataset (e.g., *Version 1.0*).
- **MARC 21 Crosswalk:** **MARC `250 $a`** — Edition Statement.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `2nd revised edition`

#### 26. Publication (Place of Production) (`smf:placeOfPublication`)
- **Purpose & Cataloguing Guidance:** Records the city or place where the item was produced or published (pre-filled with the institution's default location, e.g., *Tanjong Malim*).
- **MARC 21 Crosswalk:** **MARC `264 $a`** — Place of Production, Publication, Distribution, or Manufacture.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.publisher`**. Actively exported in OAI-PMH `oai_dc` as **`<dc:publisher>`** *(not exported in `uketd_dc`)*.
- **Example:** `Tanjong Malim, Perak`

#### 27. Name of Publisher (`smf:publisher`)
- **Purpose & Cataloguing Guidance:** Records the publishing house, university press, or—for institutional theses—the issuing faculty selected via the publisher lookup button. Powers the public Publisher Browser and can be auto-filled via *Fetch DOI*.
- **MARC 21 Crosswalk:** **MARC `264 $b`** — Name of Producer, Publisher, Distributor, or Manufacturer.
- **Current Dublin Core Mapping:** No on-screen badge; in OAI-PMH, used as a fallback value for **`<dc:relation>`** (`oai_dc`) and **`<uketdterms:department>`** (`uketd_dc`) when *Other Relationship Entry* (`787 $n`) is left blank.
- **Example:** `Fakulti Seni, Komputeran dan Industri Kreatif`

#### 28. Year of Publication (`smf:publicationYear`)
- **Purpose & Cataloguing Guidance:** Records the four-digit publication or release year. Powers the public Year Browser and date filtering across the repository, and can be auto-filled via *Fetch DOI*.
- **MARC 21 Crosswalk:** **MARC `264 $c`** — Date of Production, Publication, Distribution, or Manufacture.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.date`**. Actively exported in OAI-PMH as **`<dc:date>`** (in both `oai_dc` and `uketd_dc`) and **`<dcterms:issued>`** (in `uketd_dc`).
- **Example:** `2026`

#### 29. Physical Description *(Extent)* (`smf:extent`)
- **Purpose & Cataloguing Guidance:** Records the pagination, page count, file count, or journal volume/issue/page range (auto-fillable via *Fetch DOI*).
- **MARC 21 Crosswalk:** **MARC `300 $a`** — Physical Description: Extent.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.format`** *(not exported in OAI-PMH; OAI-PMH emits the repository's configured default format value, e.g., `text`)*.
- **Example:** `xviii, 264 pages`

#### 30. Other Physical Details (`smf:otherPhysicalDetails`)
- **Purpose & Cataloguing Guidance:** Notes visual or physical features such as illustrations, color plates, charts, or maps.
- **MARC 21 Crosswalk:** **MARC `300 $b`** — Physical Description: Other Physical Details.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `color illustrations, charts`

#### 31. Dimensions (`smf:dimensions`)
- **Purpose & Cataloguing Guidance:** Records the physical measurements of a print item (e.g., height in centimeters) or resolution dimensions of an image.
- **MARC 21 Crosswalk:** **MARC `300 $c`** — Physical Description: Dimensions.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `30 cm`

#### 32. Accompanying Material (`smf:accompanyingMaterial`)
- **Purpose & Cataloguing Guidance:** Describes any supplementary item issued with the primary work, such as an appendix CD-ROM or accompanying dataset archive.
- **MARC 21 Crosswalk:** **MARC `300 $e`** — Physical Description: Accompanying Material.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `1 supplementary dataset (ZIP)`

#### 33. File Format (`smf:fileFormat`)
- **Purpose & Cataloguing Guidance:** Indicates the digital file category or format of the resource. When Research Data Management (RDM) mode is active, a lookup picker provides standard FAIR categories (*tabular, text, image, audio, video, code, model, others*).
- **MARC 21 Crosswalk:** **MARC `347 $a`** — Digital File Characteristics: File Type.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `text, tabular`

#### 34. Series (`smf:seriesTitle`)
- **Purpose & Cataloguing Guidance:** Records the title of the monographic series, report series, or working paper series to which the item belongs.
- **MARC 21 Crosswalk:** **MARC `490 $a`** — Series Statement.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `UPSI Open Science Monograph Series`

#### 35. Volume *(Series Volume)* (`smf:seriesVolume`)
- **Purpose & Cataloguing Guidance:** Records the volume or sequential number of the item within the series named in `490 $a`.
- **MARC 21 Crosswalk:** **MARC `490 $v`** — Series Statement: Volume / Sequential Designation.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `No. 14`

---

### 3.3 Notes & Additional Descriptions

#### 36. Notes (`smf:generalNote`)
- **Purpose & Cataloguing Guidance:** A multi-line text box for general cataloguing notes not covered by specialized note fields. When librarians run an Open Policy Finder (Sherpa RoMEO) check via the ISSN field, suggested publisher copyright attribution statements can be appended directly into this box.
- **MARC 21 Crosswalk:** **MARC `500 $a`** — General Note.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.description`** *(not yet exported in OAI-PMH)*.
- **Example:** `Author Accepted Manuscript deposited in accordance with publisher open-access policy.`

#### 37. Dissertation Note (`smf:dissertationNote`)
- **Purpose & Cataloguing Guidance:** Records a free-text thesis or dissertation description, such as the full academic programme or qualification title.
- **MARC 21 Crosswalk:** **MARC `502 $a`** — Dissertation Note.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Doctor of Philosophy (Information Science)`

#### 38. Degree Type (`smf:degreeType`)
- **Purpose & Cataloguing Guidance:** Identifies the academic level of a thesis or final-year project from a configurable dropdown (default choices: *Doctoral*, *Masters*, *Degree*, *Diploma*, *Others*).
- **MARC 21 Crosswalk:** **MARC `502 $b`** — Dissertation Note: Degree Type.
- **Current Dublin Core Mapping:** No on-screen badge; actively exported in OAI-PMH `uketd_dc` as **`<uketdterms:qualificationlevel>`** *(not exported in `oai_dc`)*.
- **Example:** `Doctoral`

#### 39. Name of Granting Institution (`smf:grantingInstitution`)
- **Purpose & Cataloguing Guidance:** Records the university or awarding institution that conferred the academic degree.
- **MARC 21 Crosswalk:** **MARC `502 $c`** — Dissertation Note: Name of Granting Institution.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Universiti Pendidikan Sultan Idris`

#### 40. Year of Degree (`smf:degreeYear`)
- **Purpose & Cataloguing Guidance:** Records the calendar year in which the degree was granted.
- **MARC 21 Crosswalk:** **MARC `502 $d`** — Dissertation Note: Year Degree Granted.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `2026`

#### 41. Summary (`smf:summary`)
- **Purpose & Cataloguing Guidance:** A concise descriptive overview or scope note summarizing the item—especially helpful for photographic items or when the rich-text composer at the bottom of the screen holds full text rather than an abstract.
- **MARC 21 Crosswalk:** **MARC `520 $a`** — Summary, etc.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Overview of metadata crosswalking practices across Malaysian university repositories.`

#### 42. Geographic Coverage Note (`smf:geographicCoverage`)
- **Purpose & Cataloguing Guidance:** Identifies the country, state, locality, or geographic study area covered by the research, archive, or dataset.
- **MARC 21 Crosswalk:** **MARC `522 $a`** — Geographic Coverage Note.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.coverage`** *(not yet exported in OAI-PMH)*.
- **Example:** `Perak, Malaysia`

#### 43. Original Version Note (`smf:originalVersion`)
- **Purpose & Cataloguing Guidance:** Records the title or citation of the original publication from which a digitized version or preprint originated (or the dataset release version in RDM workflows).
- **MARC 21 Crosswalk:** **MARC `534 $t`** — Original Version Note: Title Statement of Original.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.source`**. Actively exported in OAI-PMH as **`<dc:source>`** (in both `oai_dc` and `uketd_dc`).
- **Example:** `Journal of Library Metadata, Vol. 25, No. 2 (2025)`

#### 44. Funding Info (`smf:fundingInfo`)
- **Purpose & Cataloguing Guidance:** Records research grants, funding bodies, or sponsor codes supporting the work. In RDM mode, includes a lookup picker for common Malaysian grant schemes (*FRGS, TRGS, PRGS, Industry Grant*).
- **MARC 21 Crosswalk:** **MARC `536 $a`** — Funding Information Note.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `FRGS — Grant No. FRGS/1/2025/ICT04/UPSI/02/1`

#### 45. Terms of Governing Use (`smf:termsOfUse`)
- **Purpose & Cataloguing Guidance:** Specifies the copyright license or reuse conditions governing the item. In RDM mode, provides a picker for standard open licenses (*CC BY, CC BY-SA, CC BY-NC, CC0, Custom License*).
- **MARC 21 Crosswalk:** **MARC `540 $a`** — Terms Governing Use and Reproduction Note.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.rights`** *(not yet exported in OAI-PMH)*.
- **Example:** `CC BY`

#### 46. Data Collection *(Methodology)* (`smf:methodology`)
- **Purpose & Cataloguing Guidance:** Describes the empirical research methodology or how research data was collected. In RDM mode, provides a controlled picker (*survey, interview, experiment, observation, simulation, secondary analysis, combined methods*).
- **MARC 21 Crosswalk:** **MARC `567 $a`** — Methodology Note.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `survey, secondary analysis`

#### 47. Ethical Approval (`smf:ethicalApproval`)
- **Purpose & Cataloguing Guidance:** Records the Institutional Review Board (IRB) or Research Ethics Committee approval reference number when research involves human or animal subjects.
- **MARC 21 Crosswalk:** **MARC `590 $a`** — Local Note *(designated in SMF for Ethical Approval)*.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `UPSI-RMIC-HREC-2025-118`

---

### 3.4 Subject Entries & Additional Contributors

#### 48. Subject Added Entry - Personal Name (`smf:subjectPersonalName`)
- **Purpose & Cataloguing Guidance:** Records the name of a person who is the *subject* of the item (for example, in a biography, literary study, or historical photograph), as distinct from the author.
- **MARC 21 Crosswalk:** **MARC `600 $a`** — Subject Added Entry: Personal Name.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Za'ba`

#### 49. General Subdivision *(Personal Subject)* (`smf:subjectPersonalGeneralSubdivision`)
- **Purpose & Cataloguing Guidance:** Adds a topical subdivision narrowing the personal subject entered in `600 $a`.
- **MARC 21 Crosswalk:** **MARC `600 $x`** — Subject Added Entry (Personal Name): General Subdivision.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Archives`

#### 50. Chronological Subdivision *(Personal Subject)* (`smf:subjectPersonalChronologicalSubdivision`)
- **Purpose & Cataloguing Guidance:** Adds a historical time period refining the personal subject entered in `600 $a`.
- **MARC 21 Crosswalk:** **MARC `600 $y`** — Subject Added Entry (Personal Name): Chronological Subdivision.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `20th century`

#### 51. Subject Entry - Topical Term *(Up to 3 Repeatable Fields)* (`smf:subjectTopical`)
- **Purpose & Cataloguing Guidance:** Provides three separate input boxes for specific topical subject headings or author keywords (such as LCSH terms or domain keywords), complementing the broad controlled *Subject* classification in Section 1.
- **MARC 21 Crosswalk:** **MARC `650 $a`** — Subject Added Entry: Topical Term *(repeatable up to 3 times)*.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.subject`** *(not yet exported in OAI-PMH; OAI-PMH currently exports the Section 1 controlled Subject field)*.
- **Example:** `Metadata interoperability` · `MARC 21 formats` · `Institutional repositories`

#### 52. Genre/Form (`smf:genreForm`)
- **Purpose & Cataloguing Guidance:** Describes the specific genre, literary form, or research dataset typology of the item. In RDM mode, provides a picker (*quantitative, qualitative, mixed methods, experimental survey, observational, simulation*).
- **MARC 21 Crosswalk:** **MARC `655 $a`** — Index Term: Genre/Form.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `quantitative, observational`

#### 53 & 54. Additional Authors — Name & Role *(Up to 10 Repeatable Pairs)* (`smf:contributorName` & `smf:contributorRole`)
- **Purpose & Cataloguing Guidance:** Captures up to **10 additional contributors** (co-authors, thesis supervisors, advisors, editors, or translators) using an expandable `[+] Add More` list. Each contributor row has two boxes: **Name** (`smf:contributorName`) and **Role** (`smf:contributorRole`). Co-authors can be auto-filled via *Fetch DOI*.
- **MARC 21 Crosswalk:** **MARC `700 $a`** (Added Entry: Personal Name) paired with **MARC `700 $e`** (Relator Term / Role), repeatable up to 10 times.
- **Current Dublin Core Mapping:** The *Additional Authors* group displays the on-screen badge **`dc.contributor`** *(not yet exported in OAI-PMH)*; the *Role* box has no separate DC mapping in the current version.
- **Example:** `Khairul Asyrani Sulaiman` — Role: `thesis advisor`; `Ahmad Zaki Mohamad` — Role: `co-advisor`

#### 55. Corporate Name (`smf:corporateName`)
- **Purpose & Cataloguing Guidance:** Identifies an organization, library, university, or corporate body associated with producing or issuing the item (pre-filled with the institution's default corporate name).
- **MARC 21 Crosswalk:** **MARC `710 $a`** — Added Entry: Corporate Name.
- **Current Dublin Core Mapping:** No on-screen badge; actively exported in OAI-PMH `uketd_dc` as **`<uketdterms:institution>`**, and automatically used as a fallback for **`<dc:creator>`** (in both `oai_dc` and `uketd_dc`) if *Main Author* (`100 $a`) is left empty.
- **Example:** `Perpustakaan Tuanku Bainun`

#### 56. Subordinate Unit *(Corporate Name)* (`smf:corporateSubordinateUnit`)
- **Purpose & Cataloguing Guidance:** Records an organizational unit, division, or parent/subordinate institutional body associated with `710 $a` (pre-filled with the configured institutional default).
- **MARC 21 Crosswalk:** **MARC `710 $b`** — Added Entry (Corporate Name): Subordinate Unit.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Universiti Pendidikan Sultan Idris`

#### 57. Relator Term *(Corporate Name)* (`smf:corporateRelator`)
- **Purpose & Cataloguing Guidance:** States the corporate body's functional relationship to the item (default pre-filled as *Issuing body*).
- **MARC 21 Crosswalk:** **MARC `710 $e`** — Added Entry (Corporate Name): Relator Term.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Issuing body`

#### 58. Software Used (`smf:softwareUsed`)
- **Purpose & Cataloguing Guidance:** Lists the analytical, statistical, or viewing software used to create or open a research dataset. In RDM mode, provides a lookup picker (*spss, r, python, nvivo, excel, others*).
- **MARC 21 Crosswalk:** **MARC `753 $a`** — System Details Access to Computer Files *(used in SMF for Software Used)*.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `python, r`

#### 59. Data Source (`smf:dataSource`)
- **Purpose & Cataloguing Guidance:** Identifies an external dataset, registry, or original data source from which the catalogued data or study was derived.
- **MARC 21 Crosswalk:** **MARC `786 $a`** — Data Source Entry.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Malaysian Academic Library OAI-PMH Harvest Corpus 2025`

#### 60. Other Relationship Entry (`smf:otherRelationship`)
- **Purpose & Cataloguing Guidance:** Links the item to a related work, companion dataset, journal publication, or Data Management Plan (DMP).
- **MARC 21 Crosswalk:** **MARC `787 $n`** — Other Relationship Entry.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.relation`**. Actively exported in OAI-PMH as **`<dc:relation>`** in `oai_dc` and **`<uketdterms:department>`** in `uketd_dc`.
- **Example:** `Companion dataset for DOI: 10.37134/jictie.vol12.1.2026`

---

### 3.5 Holdings Location & Online Resource Links

#### 61. Location (`smf:holdingInstitution`)
- **Purpose & Cataloguing Guidance:** Records the name of the library or repository branch holding the physical or archival copy of the item.
- **MARC 21 Crosswalk:** **MARC `852 $a`** — Location: Holding Institution.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Perpustakaan Tuanku Bainun`

#### 62. Sublocation or Collection (`smf:holdingSublocation`)
- **Purpose & Cataloguing Guidance:** Identifies the specific collection, room, or reference section within the holding library.
- **MARC 21 Crosswalk:** **MARC `852 $b`** — Location: Sublocation or Collection.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Thesis & Malaysiana Collection`

#### 63. Shelving Location (`smf:shelvingLocation`)
- **Purpose & Cataloguing Guidance:** Notes the physical shelf, floor, aisle, or archival cabinet where the copy is housed.
- **MARC 21 Crosswalk:** **MARC `852 $c`** — Location: Shelving Location.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `Level 3, Shelf Z666`

#### 64. HTTP Link (`smf:electronicLocation`)
- **Purpose & Cataloguing Guidance:** Records an external web address (URL) for the item—such as a publisher article page, DOI resolver link (auto-filled via *Fetch DOI*), or YouTube video URL (which can automatically display an embedded video player on the public item page).
- **MARC 21 Crosswalk:** **MARC `856 $u`** — Electronic Location and Access: Uniform Resource Identifier (URI).
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.identifier.uri`** *(not yet exported in OAI-PMH; OAI-PMH exports the repository's own public item landing page URL as `<dc:identifier>`)*.
- **Example:** `https://doi.org/10.37134/jictie.vol12.1.2026`

#### 65. Term of Availability *(Commercial Price)* (`smf:termsOfAvailability`)
- **Purpose & Cataloguing Guidance:** Records a purchase price or commercial licensing fee (displayed alongside the institution's configured currency, e.g., *MYR*). Only appears on screen when the repository's commercial feature is enabled (for example, in photographic archive sales).
- **MARC 21 Crosswalk:** **MARC `020 $c`** — Terms of Availability.
- **Current Dublin Core Mapping:** Not mapped to DC in current version.
- **Example:** `50.00` *(displayed as `MYR 50.00`)*

---

### 3.6 Text Composers

#### 66. Abstract / Full Text Composer (`smf:abstractOrFulltext`)
- **Purpose & Cataloguing Guidance:** A rich-text or plain-text editor at the bottom of the screen for entering the item's abstract (or embedded full text, depending on the *This is Abstract* checkbox). Includes a **Normalize Text** helper to clean copied formatting, and can be auto-filled with the abstract during *Fetch DOI*.
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** Shown with on-screen badge **`dc.description`**. Actively exported in OAI-PMH `uketd_dc` as **`<dcterms:abstract>`** *(not exported directly in `oai_dc`)*.
- **Example:** `This study examines metadata interoperability across Malaysian institutional repositories...`

#### 67. This is Abstract *(Checkbox)* (`smf:isAbstractFlag`)
- **Purpose & Cataloguing Guidance:** A checkbox directly beside the composer label indicating whether the text typed into the composer should be treated and labelled publicly as an **Abstract** (checked by default) or as **Full Text** (unchecked). Hidden automatically in RDM mode, where the composer is always an abstract.
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** Not mapped to DC in current version *(acts as an on-screen display and semantic switch for the Abstract / Full Text Composer)*.
- **Example:** Checked (`Abstract`)

#### 68. Reference Composer (`smf:references`)
- **Purpose & Cataloguing Guidance:** A rich-text or plain-text editor for entering the bibliography or list of works cited by the thesis, article, or dataset.
- **MARC 21 Crosswalk:** Repository-Specific / Non-MARC.
- **Current Dublin Core Mapping:** No on-screen badge; actively exported in OAI-PMH `uketd_dc` as **`<dcterms:references>`** *(not exported in `oai_dc`)*.
- **Example:** `Wilkinson, M. D., et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. Scientific Data, 3, 160018.`

---

## 4. Understanding the Selective MARC 21 Crosswalk

Rather than overwhelming cataloguers with all 200+ tags in the full MARC 21 bibliographic standard, **SMF v1.0** selects **32 high-value MARC 21 tags** (`020` through `856`) and displays them explicitly on the Item Cataloguing screen. Because SMF separates each subfield into its own clean input box, cataloguers do not need to memorize raw delimiter syntax (`$a`, `$b`, `$c`)—yet every field aligns directly with standard library MARC 21 records.

### 4.1 The 32 Selective MARC 21 Tags by Functional Block

| MARC Block | Tags Included in SMF | Subfields on Screen | Plain-English Library Purpose |
|---|---|---|---|
| **0XX — Standard Numbers, Language & Call Numbers** | `020`, `022`, `024`, `041`, `090` | `020 $a, $c` · `022 $a` · `024 $a` · `041 $a` · `090 $a, $b` | Captures ISBN (and commercial price), ISSN, DOI/Standard Identifiers, Language Code, and Local Call/Cutter Numbers. |
| **1XX — Main Entry** | `100` | `100 $0, $a, $c, $d, $e, $q` | Captures the primary personal author along with Authority/ORCID ID, honorific title, associated dates, role, and fuller form of name. |
| **2XX — Titles, Edition & Publication** | `245`, `246`, `250`, `264` | `245 $a, $b, $c` · `246 $a, $b, $g` · `250 $a` · `264 $a, $b, $c` | Captures main title, subtitle, statement of responsibility, varying/translated titles, edition, and RDA publication details (place, publisher, year). |
| **3XX — Physical & Digital Description** | `300`, `347` | `300 $a, $b, $c, $e` · `347 $a` | Captures physical extent, illustrations, dimensions, accompanying materials, and digital file format/category. |
| **4XX — Series Statement** | `490` | `490 $a, $v` | Captures series title and volume/issue number. |
| **5XX — Notes, Dissertations & RDM Context** | `500`, `502`, `520`, `522`, `534`, `536`, `540`, `567`, `590` | `500 $a` · `502 $a, $b, $c, $d` · `520 $a` · `522 $a` · `534 $t` · `536 $a` · `540 $a` · `567 $a` · `590 $a` | Captures general notes, structured thesis/dissertation details (degree, institution, year), summary, geographic coverage, original version, funding grants, reuse license/terms, research methodology, and ethical approval. |
| **6XX — Subject Access & Genre** | `600`, `650`, `655` | `600 $a, $x, $y` · `650 $a` *(×3)* · `655 $a` | Captures personal-name subjects with general/chronological subdivisions, up to three topical subject terms, and genre/form or dataset types. |
| **7XX — Contributors, Institutions & Relationships** | `700`, `710`, `753`, `786`, `787` | `700 $a, $e` *(×10 pairs)* · `710 $a, $b, $e` · `753 $a` · `786 $a` · `787 $n` | Captures up to ten additional personal contributors with roles, corporate bodies with subordinate units and relators, analytical software used, originating data sources, and related items. |
| **8XX — Holdings & Electronic Access** | `852`, `856` | `852 $a, $b, $c` · `856 $u` | Captures physical library holdings (institution, sublocation/collection, shelf location) and external HTTP/HTTPS links. |

### 4.2 How Subfields Reassemble into a MARC 21 Record

When an institution exports SMF records to an integrated library system (such as Koha, Alma, or a union catalogue), related boxes from the screen simply combine into their parent MARC field using standard subfield order:

- **Main Author (`100`):** `Author Name ($a)` + `Full Author Name ($q)` + `Author Title ($c)` + `Dates ($d)` + `Roles ($e)` + `Author ID ($0)`
- **Title Statement (`245`):** `Title ($a)` + `Remainder of Title ($b)` + `Statement of Responsibility ($c)`
- **Publication (`264`):** `Place of Production ($a)` + `Name of Publisher ($b)` + `Year of Publication ($c)`
- **Physical Description (`300`):** `Extent ($a)` + `Other Physical Details ($b)` + `Dimensions ($c)` + `Accompanying Material ($e)`
- **Dissertation Note (`502`):** `Dissertation Note ($a)` + `Degree Type ($b)` + `Granting Institution ($c)` + `Year of Degree ($d)`
- **Additional Authors (`700`):** Each filled contributor row produces one repeatable `700` field combining `Name ($a)` + `Role ($e)`
- **Corporate Name (`710`):** `Corporate Name ($a)` + `Subordinate Unit ($b)` + `Relator Term ($e)`
- **Holdings Location (`852`):** `Location ($a)` + `Sublocation ($b)` + `Shelving Location ($c)`

### 4.3 Repository-Specific (Non-MARC) Screen Fields

Nine fields visible on the Item Cataloguing screen do not carry a MARC tag on screen because they serve **digital repository management functions** specific to sWADAH Stream:

- **Item Classification & Access Control (6 fields):** *Type*, *Initial Status*, *End Date for Embargo*, *Folder*, *Subject (Controlled Institutional List)*, and *Accession Number*.
- **Text Composers (3 fields):** *Abstract / Full Text Composer*, *This is Abstract* checkbox, and *Reference Composer*.

---

## 5. Understanding the Current Dublin Core Crosswalk in sWADAH

In the current version of sWADAH Stream, Dublin Core support works at **two distinct layers** that librarians should understand clearly:

1. **On-Screen Dublin Core Reference Badges:** Orange labels (such as `(dc.title)` or `(dc.creator)`) displayed directly beside fields on the Item Cataloguing screen to guide librarians on how SMF corresponds to all 15 Dublin Core elements.
2. **Live OAI-PMH 2.0 Metadata Harvesting (`oai_dc` and `uketd_dc`):** The actual XML metadata elements that sWADAH currently transmits to external harvesters and national aggregators for every publicly **Available** item.

### 5.1 On-Screen Dublin Core Badges (All 15 Core Elements)

Every single one of the **15 Simple Dublin Core elements** is represented on the Item Cataloguing screen through visible orange badges:

| # | Dublin Core Element | On-Screen Badge Shown | Cataloguing Screen Field(s) Carrying This Badge |
|---:|---|---|---|
| 1 | **Title** | `dc.title` | **Title** (`245 $a`) |
| 2 | **Creator** | `dc.creator` | **Main Author** (`100 $a`) |
| 3 | **Subject** | `dc.subject` | **Subject Entry - Topical Term** (`650 $a`) |
| 4 | **Description** | `dc.description` | **Notes** (`500 $a`) and **Abstract / Full Text Composer** |
| 5 | **Publisher** | `dc.publisher` | **Publication (Place of Production)** (`264 $a`) |
| 6 | **Contributor** | `dc.contributor` | **Additional Authors** (`700 $a`) |
| 7 | **Date** | `dc.date` | **Year of Publication** (`264 $c`) |
| 8 | **Type** | `dc.type` | **Type** *(Section 1)* |
| 9 | **Format** | `dc.format` | **Physical Description** (`300 $a`) |
| 10 | **Identifier** | `dc.identifier` / `dc.identifier.uri` | **Identifier** (`024 $a`) and **HTTP Link** (`856 $u`) |
| 11 | **Source** | `dc.source` | **Original Version Note** (`534 $t`) |
| 12 | **Language** | `dc.language` | **Language Code** (`041 $a`) |
| 13 | **Relation** | `dc.relation` | **Other Relationship Entry** (`787 $n`) |
| 14 | **Coverage** | `dc.coverage` | **Geographic Coverage Note** (`522 $a`) |
| 15 | **Rights** | `dc.rights` | **Initial Status** *(Section 1)* and **Terms of Governing Use** (`540 $a`) |

### 5.2 Live OAI-PMH 2.0 Harvesting Crosswalk (`oai_dc` and `uketd_dc`)

When an external harvester (such as a university union portal, BASE, CORE, or national thesis aggregator) queries sWADAH's OAI-PMH 2.0 service, the current version supports two output formats: **Simple Dublin Core (`oai_dc`)** and **UKETD Dublin Core (`uketd_dc`)** designed specifically for theses and dissertations.

The table below lists **every element currently exported in live OAI-PMH responses** and the exact cataloguing screen field that supplies it:

| On-Screen Cataloguing Field (or System Value) | Exported in `oai_dc` (Simple DC) | Exported in `uketd_dc` (Thesis & Dissertation DC) | Notes for Librarians |
|---|---|---|---|
| **Title** (`245 $a`) | `<dc:title>` *(and combined into `<dc:description>`)* | `<dc:title>` | Configured administrative title tags (e.g., `(IR)`, `(SCOPUS)`) are automatically stripped before export. |
| **Main Author** (`100 $a`) | `<dc:creator>` | `<dc:creator>` | If *Main Author* is left blank, sWADAH falls back to **Corporate Name** (`710 $a`). |
| **Subject** *(Section 1 Controlled List)* | `<dc:subject>` | `<dc:subject>` | Also published as OAI-PMH harvesting sets (`LSH:`) so harvesters can collect records by subject. |
| **Publication (Place of Production)** (`264 $a`) | `<dc:publisher>` | *Not exported* | In the current version, `264 $a` populates `<dc:publisher>` in `oai_dc`. |
| **Other Relationship Entry** (`787 $n`) *or* **Name of Publisher** (`264 $b`) | `<dc:relation>` | `<uketdterms:department>` | Uses `787 $n` when filled; otherwise falls back automatically to **Name of Publisher** (`264 $b`, often the issuing faculty). |
| **Year of Publication** (`264 $c`) | `<dc:date>` | `<dc:date>` and `<dcterms:issued>` | Exported as both general date and formal issued date in `uketd_dc`. |
| **Type** *(Section 1)* | `<dc:type>` & `<setSpec>` | `<dc:type>` & `<setSpec>` | Exports the item type name (e.g., `thesis`, `article`) and allows harvesters to filter by item type. |
| **Language Code** (`041 $a`) | `<dc:language>` | `<dc:language>` | Exports the selected three-letter language code (e.g., `zsm`, `eng`). |
| **Original Version Note** (`534 $t`) | `<dc:source>` | `<dc:source>` | Exports the original source citation or version note (defaults to `N/A` if left blank). |
| **Initial Status** *(Section 1)* | `<dc:rights>` | `<dcterms:accessRights>` | Only publicly **Available** items are harvested, exporting `openAccess`. |
| **Degree Type** (`502 $b`) | *Not exported* | `<uketdterms:qualificationlevel>` | Exports degree level (e.g., `Doctoral`, `Masters`, `Degree`) for thesis harvesters. |
| **Corporate Name** (`710 $a`) | *Fallback for `<dc:creator>` only* | `<uketdterms:institution>` *(and creator fallback)* | Identifies the awarding or issuing institution in `uketd_dc`. |
| **Abstract / Full Text Composer** | *Not exported directly* | `<dcterms:abstract>` | In `oai_dc`, `<dc:description>` instead outputs `"<Title> by <Author>"`; in `uketd_dc`, the composer text is exported as `<dcterms:abstract>`. |
| **Reference Composer** | *Not exported* | `<dcterms:references>` | Exports cited references in `uketd_dc` with HTML formatting stripped to clean plain text. |
| *System-Generated Item Detail URL* | `<dc:identifier>` & `<dc:relation>` | `<dc:identifier>` & `<dcterms:isReferencedBy>` | Automatically supplies the permanent web link to the item's public page in the repository. |
| *System Configured Default Format* | `<dc:format>` | `<dc:format>` | Automatically supplies the repository's configured OAI default format (typically `text`). |

> **Important Distinction for Librarians:** Notice that several fields display an orange Dublin Core badge on screen for cataloguing reference—specifically **Identifier** (`024 $a`), **Physical Description** (`300 $a`), **Notes** (`500 $a`), **Geographic Coverage Note** (`522 $a`), **Terms of Governing Use** (`540 $a`), **Subject Entry - Topical Term** (`650 $a`), **Additional Authors** (`700 $a`), and **HTTP Link** (`856 $u`)—even though they are not yet included in the current OAI-PMH `oai_dc`/`uketd_dc` XML stream. All remaining cataloguing fields (such as ISBN, ISSN, Call Number, Subtitles, Variant Titles, Edition, Series, Summary, Funding Info, Data Collection, Ethical Approval, Genre/Form, Software Used, Data Source, and Holdings Location) are stored for local discovery, detailed display, and selective MARC alignment, and are **not mapped to Dublin Core in the current version**.

---

## 6. Alignment with FAIR Data Principles and the Malaysia Open Science Platform (MOSP)

Beyond traditional publications and theses, sWADAH Stream supports **Research Data Management (RDM)** directly within the Item Cataloguing screen. When RDM mode is enabled, controlled multi-select pickers appear beside six specialized MARC-tagged fields so librarians can catalogue datasets cleanly in alignment with the international **FAIR Data Principles** (Findable, Accessible, Interoperable, Reusable) and the **Malaysia Open Science Platform (MOSP)** guidelines:

| FAIR / MOSP Pillar | What It Means for Librarians | Supporting SMF Fields on the Cataloguing Screen |
|---|---|---|
| **Findable** | Datasets have persistent IDs, clear titles, creators, and searchable subject descriptions. | **Identifier / DOI** (`024 $a`), **Author ID / ORCID** (`100 $0`), **Title** (`245 $a`), **Main Author** (`100 $a`), **Additional Authors** (`700 $a`), **Subject** *(Section 1 & `650 $a`)*, **Genre/Form** (`655 $a` — *quantitative, qualitative, mixed methods, experimental survey, observational, simulation*), **Geographic Coverage Note** (`522 $a`), **Summary** (`520 $a`), **Abstract Composer**. |
| **Accessible** | Access levels and any embargo periods are explicitly documented so users know how and when data can be obtained. | **Initial Status** *(Available / Limited / Embargo / Unlisted)*, **End Date for Embargo**, **HTTP Link** (`856 $u`). |
| **Interoperable** | File categories, software dependencies, languages, and links to companion works use transparent, standardized terms. | **Language Code** (`041 $a`), **File Format** (`347 $a` — *tabular, text, image, audio, video, code, model, others*), **Software Used** (`753 $a` — *SPSS, R, Python, NVivo, Excel, others*), **Other Relationship Entry** (`787 $n`), **Reference Composer**. |
| **Reusable & MOSP Provenance** | Reuse rights, funding sources, collection methods, ethical clearance, and data origin are clearly stated for future researchers. | **Terms of Governing Use** (`540 $a` — *CC BY, CC BY-SA, CC BY-NC, CC0, Custom License*), **Funding Info** (`536 $a` — *FRGS, TRGS, PRGS, Industry Grant*), **Data Collection** (`567 $a` — *survey, interview, experiment, observation, simulation, secondary analysis, combined methods*), **Ethical Approval** (`590 $a`), **Original Version Note** (`534 $t`), **Data Source** (`786 $a`), **Corporate Name** (`710 $a`). |

---

## 7. References and Standards

1. **Library of Congress (2024).** *MARC 21 Format for Bibliographic Data*. Network Development and MARC Standards Office, Library of Congress. https://www.loc.gov/marc/bibliographic/
2. **Library of Congress (2022).** *MARC to Dublin Core Crosswalk*. Network Development and MARC Standards Office. https://www.loc.gov/marc/marc2dc.html
3. **Dublin Core Metadata Initiative (2020).** *DCMI Metadata Terms (ISO 15836-1:2017 & ISO 15836-2:2019)*. https://www.dublincore.org/specifications/dublin-core/dcmi-terms/
4. **Lagoze, C., Van de Sompel, H., Nelson, M., & Warner, S. (2002/2015).** *The Open Archives Initiative Protocol for Metadata Harvesting (OAI-PMH) Version 2.0*. https://www.openarchives.org/OAI/openarchivesprotocol.html
5. **British Library / EThOS (2009).** *UKETD-DC Application Profile (uketd_dc 2.0)*. Cranfield University / British Library.
6. **RDA Steering Committee (2020).** *Resource Description and Access (RDA) Toolkit*. American Library Association, Canadian Federation of Library Associations, and CILIP.
7. **COAR (Confederation of Open Access Repositories).** *COAR Controlled Vocabularies for Repositories: Access Rights and Resource Types*. https://vocabularies.coar-repositories.org/
8. **Wilkinson, M. D., et al. (2016).** *The FAIR Guiding Principles for scientific data management and stewardship*. *Scientific Data*, 3, 160018. https://doi.org/10.1038/sdata.2016.18
9. **Academy of Sciences Malaysia / MOSTI.** *Malaysia Open Science Platform (MOSP) Guidelines for Research Data Management*.
10. **ISO 639-2 & ISO 639-3.** *Codes for the representation of names of languages*. International Organization for Standardization / SIL International.
11. **Khairul Asyrani bin Sulaiman (2026).** *sWADAH Stream Institutional Digital Repository Platform*. Perpustakaan Tuanku Bainun, Universiti Pendidikan Sultan Idris.

---
*End of Document — sWADAH Metadata Format (SMF) Version 1.0*
