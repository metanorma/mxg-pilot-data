# si-brochure-en — the graph ceradoc builds from the en adoc and its includes

Source: `sources/si-brochure/3.01/si-brochure-en.adoc` (57 lines). Parsed
with ceradoc, the `include::` directives resolved — one document node
(`ceradoc:document@1`).

## The header (24 metadata entries)

```
docnumber:               SI Brochure 9e v3.01 (2019/2024, E)
edition:                 9
copyright-year:          2024
revdate:                 2024-08-28
language:                en
draft:                   v3.01
title-en:                The International System of Units
title-fr:                Le Système international d’unités
title-cover-en:          The International System of Units (SI)
title-cover-fr:          Le Système international d’unités (SI)
doctype:                 brochure
committee-acronym:       BIPM
committee-en:            International Bureau of Weights and Measures
committee-fr:            Bureau International des Poids et Mesures
status:                  in-force
si-aspect:               full
isbn:                    978-92-822-2272-0
imagesdir:               images
toclevels:               3
mn-document-class:       bipm
mn-output-extensions:    xml,html,pdf,rxl
number-presentation-formula: default
local-cache-only:        (empty)
data-uri-image:          (empty)
```

## The includes (13 direct, 62 files with the nested bodies)

```
si-brochure-en.adoc
├─ sections-en/00-abstract.adoc
├─ sections-en/00-preface.adoc
├─ sections-en/01-introduction.adoc
├─ sections-en/02-system-of-units.adoc
├─ sections-en/03-multiples.adoc
├─ sections-en/04-non-si-units.adoc
├─ sections-en/05-unit-symbols.adoc
├─ sections-en/99-bibliography.adoc
├─ sib-a1-en-body.adoc                         [leveloffset=+1]  45 files
│    └─ sections-a1-en/00-foreword.adoc, 00-toc.adoc,
│       01-1st-cgpm.adoc … 43-27th-cgpm-2022.adoc
├─ sections-en/a2-important-units.adoc
├─ sections-en/a3-photochemical.adoc
├─ sib-a4-en-body.adoc                         [leveloffset=+1]   3 files
│    └─ sections-a4-en/01-development-si.adoc,
│       02-development-is.adoc, 03-base-units.adoc
└─ sections-en/a5-sigles.adoc
```

## After include resolution — the node's content

| kind | count |
|---|---:|
| SectionElement | 260 |
| ParagraphBlock | 709 |
| TableCell / TableRow / Table | 833 / 217 / 22 |
| ListBlock / ListItem | 132 / 512 |
| DefinitionList / DefinitionItem | 6 / 56 |
| QuoteBlock / ExampleBlock / OpenBlock / PassBlock | 71 / 17 / 16 / 24 |
| StemElement | 1657 |
| CrossReferenceElement | 252 |
| Bibliography / BibliographyEntry | 1 / 115 |
| FootnoteElement | 36 |
| Image | 1 |
| Metadata / MetadataEntry | 129 / 152 |
| CommentLine | 2 |
| TextContent | 3455 |

## `needs` and `provides` — read out of the content

| | |
|---|---:|
| entries with `provides` (anchors) | 270 |
| entries with `needs` | 159 |
| anchor needs — references / unique targets | 609 / 148 |
| bibliography needs — references / unique ids | 21 / 4 (`CR1948`, `PV22_h`, `PV30_h`, `PV20_h`) |
| anchor needs with no provide in the document | 103 |

The 103 unresolved anchor needs are the citations to CGPM/CIPM decisions —
`CR2018-1`, `CGPM_MET_26`, `PV57_5`, `CR1960-12`, `PV70_2`, `CIPM_RES_1879`,
`CR1979-6`, `CR1948-7`, … They are the needs the Edoxen DecisionCollection
annex content supplies.

## The information graph

`Ceradoc.information_graph` of the resolved document: 9342 nodes, 255 edges
— navigation 246, citation 6, footnote_ref 2, image_ref 1.

## The top-level sections (level 1, in document order)

```
bipm_metre_convention                 The BIPM and the Metre Convention
_preface_to_the_9th_edition_…        Preface to the 9th edition
_introduction                         Introduction
_the_international_system_of_units    The International System of Units
multiples                             Decimal multiples and sub-multiples of SI units
_nonsi_units_that_are_accepted_…      Non-SI units that are accepted for use with the SI
unit_symbols                          Writing unit symbols and names, and expressing the values of quantities
_decisions_of_the_cgpm_and_the_cipm  Decisions of the CGPM and the CIPM
_table_of_contents_of_appendix_1      Table of Contents of Appendix 1
cgpm1st1889 … cgpm27th2022             41 meetings/decisions sections (1st CGPM 1889 … 27th CGPM 2022)
appendix2                             Practical realization of the definitions of some important units
appendix3                             Units for photochemical and photobiological quantities
(historical notes…)                   Historical notes on the development of the International System of Units and its base units
(historical development…)             The historical development … (3 subsections)
_list_of_acronyms_used_…              List of acronyms used in the present volume
```
