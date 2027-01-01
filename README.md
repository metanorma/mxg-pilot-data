# Pilot corpora for mxg

The cases the [mxg](https://github.com/metanorma/mxg) runner was developed
against. Each directory is one case: `input.yml` (the data sources), and
where the case needs them `processes.yml` (the workflow), `output.yml` (the
outputs) and the rendering configuration (`*-views.yaml`); the rest is the
case's own source material.

| directory | what it demonstrates |
|---|---|
| `1-site-manifest/` | a flat list of 68 documents from the SI Brochure suite |
| `2-bipm-si-brochure/` | SI Brochure en: source file → document model (ceradoc) → Metanorma XML → Metanorma HTML |
| `2-bipm-si-brochure-includes/` | SI Brochure en, the include layer: the 13 includes declared as sources; edoxen → Liquid → ceradoc → bipm document model → XML → HTML |
| `3-suma-iso-10303/` | nested part descriptors (ISO 10303 Parts 41–43), each with its Relaton record, document and `express:schema-manifest@1` schema source; the collection site and complete-edition PDF through the document-collection pipeline (`smol-views.yaml`) |
| `3-suma-iso-10303-smol-all/` | SMOL all parts (`collection-smol-all.yml`): ten part descriptors (41–47, 49, 50, 51), each with its Relaton record, document and schema manifest; the collection site (SPA + static) and complete-edition PDF through the document-collection pipeline |
| `3-suma-iso-10303-srl/` | SRL (`collection-resources.yml`): 43 part descriptors (41–47, 49–59, 61, 62, 101, 104, 105, 107–113, 501–507, 510, 517, 518, 520, 523, 13584-20); the collection graph, site (SPA + static) and complete-edition PDF through the document-collection pipeline |
| `4-pdfa-site/` | source-repository descriptors (`pdfa-documents`, `pdf-reference`); `NEEDS.md` — views, layouts, profiles, outputs, site, aliases |
| `5-iso-10303-2/` | glossarist concept roots, YAML data sources, generic Liquid templates (STEP Vocabulary); `glossarist.concepts`, `datastruct.data2text`, the ceradoc → metanorma XML → HTML chain |
| `6-iho-s4/` | a two-level collection of loose-leaf documents: IHO S-4 → Parts A/B/C → individually numbered sections; one `part` component expands over the parts; the collection graph drives the SPA site and the single complete-edition PDF (`s4-views.yaml`) |

## Running a case

Clone [mxg](https://github.com/metanorma/mxg) beside this repository, then,
from the mxg checkout:

```
bundle exec mxg ../mxg-pilot-data/6-iho-s4/input.yml
```

The run writes its step directories under `<case>/build/` and the outputs
where `output.yml` names them (`_site/`, `_site-static/`, the edition PDF);
none of these are tracked.

## External checkouts

Most cases read real source repositories outside this one, by the relative
or absolute paths their `input.yml` declares: `~/src/mn/bipm-si-brochure`,
`~/src/wt/iso-10303-mn-main`, `~/src/mn/mn-samples-pdfa`,
`~/src/pdf-association/spec-pdf-core`, the Edoxen decision data under
`~/src/edoxen/bipm-resolutions`, and — for `6-iho-s4/`, whose section
wrappers include the publication's section files — the IHO S-4 sources
(metanorma/iho-s-4) at `~/src/wt/iho-s4-collection-graph`.

The ISO 10303 corpus truth is `metanorma/iso-10303` branch `mn/main`.
The `3-suma-iso-10303*` cases read their `source_root` paths from the
`~/src/wt/iso-10303-mn-main` worktree (branch `feat/mxg-stack-mn-main`,
`origin/mn/main` plus the trailing-newline fix `196376eec1`). `main` is
the Bitbucket mirror and diverges by policy: it is not used and is never
merged. The stale `~/src/mn/iso-10303` checkout is not a build source.
