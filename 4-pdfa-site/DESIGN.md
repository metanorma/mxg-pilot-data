# PDFA site on next-graph — a design contribution

Proposal from the PDFA side (`~/src/mn/metanorma-pdfa`), 2026-12-25. Goal: the
next-graph architecture must be able to *configure* the PDFA publication — one
site over a collection of PDF Association documents (the PDF Reference,
ISO 32000-2, and the Association's specifications, application notes, technical
notes and best-practice guides) that **link to each other**, emitted as an SPA
bundle, a pre-rendered static site and a PDF set, styled by the PDFA taste
profiles — with nothing but `input.yml` + `processes.yml` + `output.yml`.

**The collection is flat.** There is no "spine" and no "members": the documents
are peers; the links between them are ordinary cross-document citations
(`needs` × `provides`, aliases). Which document lists first (priority) and how
the nav bar is grouped is **navigation — part of the output artifact
specification**, i.e. an argument of the site engine's method, not a property
of the sources and not a graph model.

**The dividing line** (next-graph's own, SPEC §2.5–§2.6): a process instance is
`processor` + `method` + `input` (ports bound to targets) + `args` (the
method's option schema).

- **Information the process ingests → input ports**: documents, collections,
  and the *files the engine reads* — the taste's `site.yaml`, `theme.yaml`,
  `pdfa.xsl`, templates, stylesheets, logo. This is the precedent
  `2-bipm-si-brochure-includes` already sets: the Liquid template is declared
  in `input.yml` and bound to `liquid.render`'s `template:` port, "not an arg —
  every file is declared in the config".
- **How the artifact is specified → `args`**: the nav (priority, groupings),
  the views, the layouts, the site settings. These parameterize the engine;
  nothing ingests them as models.

This adds **no new grammar keys**. The contribution is four things:

| | what | where |
|---|---|---|
| A | new model kinds (produced models + taste profile files) | `models.yml` + `lib/next_graph/models/*.rb` (Lutaml::Model classes, like `site_manifest.rb`) |
| B | new processor methods, with the site artifact specification as **structured `args`** | `processors.yml` + `lib/next_graph/processors/*`, `lib/next_graph/actions/*` |
| C | engine rules (small, generic): structured args, aliases as provides, queryable document attributes, `$member` binding | `processor_method_argument.rb`, `graph_linker.rb`, `graph_expander.rb` |
| D | the PDFA sample configuration (the acceptance case) | `4-pdfa-site/` |

## 1. Every PDFA need maps to an existing layer

| PDFA need | next-graph element |
|---|---|
| documents coming from two repositories, each owning its manifest | nested descriptors `kind: metanorma:collection@1` with their own `source_root` (exists, SPEC §1.5) — the repositories are only where the documents live |
| documents linking to each other | the native `needs` × `provides` join (exists); `aliases:` on a document so a citation by designation (`ISO 32000-2`) resolves to it (**rule C2**) |
| nav: which document lists first; nav-bar groupings | `args.nav` of `site.compose` (B) — groups with priority, documents in priority order |
| which documents' sections get their own pages | `args.views` of `site.compose` (a routing choice over `kind` and document attributes) |
| routes (`{ancestor_path}/{slug}.html`, `{root}.pdf`) | `args.layouts` of `site.compose` |
| site settings (base_url, routing policy, metadata, search, strict) | `args.site` of `site.compose` |
| profiles `pdfa-site` / `pdfa-theme` / `pdfa-pdf` via `metanorma-taste` | the **taste package as a `root:` data source** `metanorma:taste-package@1` (A, D); its profile files are child nodes bound to the render methods' **ports** |
| documents compiled with the `pdfa` flavor | `ceradoc.parse` → `ceradoc:document@1` → `metanorma.html` (exists); flavor from `:mn-document-class:` |
| outputs `site_spa`, `site_static`, `pdf` | `site.compose` → `site.render-spa` / `site.render-static` / `metanorma.pdf` (B), written by `files.write` to three destinations |
| parity-check, link-check, strict | `site.check` (B) + the existing `GraphLinker` unresolved-needs diagnostics |
| `bibitem-fetch` (Relaton cache) | `relaton.fetch` (B), optional port on `metanorma.html` |
| `asset-collect` (pdf-core-art → `assets/`) | two `root:` data sources `kind: file:svg` / `file:png` + `files.write` — **no new processor** |
| branch refs, symbolic credentials, source-root overrides | `source_root` per descriptor (exists); optional `repository:` reference for CI |

## 2. Contribution A — kinds (`models.yml` + Lutaml::Model classes)

Taste profile models — file models the render methods read through ports
(parsed by a `MetanormaTasteModelProvider`):

| kind | category | file in the taste (`metanorma-pdfa/data/pdfa/`) |
|---|---|---|
| `metanorma:taste-package@1` | package-model | the directory (`config.yaml` names the taste; `site.yaml` `profiles:` lists its files) |
| `metanorma:site-profile@1` | profile-model | `site.yaml` — brand, palette, typography, labels, route_defaults, metadata, search, theme modes, accessibility, page/component profiles |
| `metanorma:theme-profile@1` | profile-model | `theme.yaml` |
| `metanorma:i18n@1` | profile-model | `i18n.yaml` |
| `metanorma:relaton-render@1` | profile-model | `relaton-render-config.yaml` |
| `ladl:label-style@1` (exists) | profile-model | `pdfa_label_style.lml` |
| `file:xsl` *(new file kind)* | file-model | `pdfa.xsl` (`application/xslt+xml`) |
| `file:css`, `file:scss` *(new file kinds)* | file-model | `htmlstylesheet-override.css` / `.scss` |
| `file:liquid+html` (exists) | file-model | `templates/cover.html.liquid`, `templates/intro.html.liquid` |
| `file:adoc`, `file:svg` (exist) | file-model | `copyright.adoc`, `assets/pdfa-logo.svg` |

Produced models (targets):

| kind | produced by | content |
|---|---|---|
| `metanorma:site-model@1` | `site.compose` | the graph projection of SPEC §3.4: routes (once), pages, nav tree, anchors, search corpus, redirects, diagnostics |
| `metanorma:site-spa-bundle@1` | `site.render-spa` | `index.html`, `site-bundle.json`, route chunks, assets, sitemap, robots, 404 |
| `metanorma:site-static-bundle@1` | `site.render-static` | pre-rendered multipage HTML for the same routes + shared assets |
| `file:pdf` *(new)*, `metanorma:pdf-set@1` | `metanorma.pdf` | one PDF / one per document |
| `metanorma:diagnostics@1` | `site.check` | errors, warnings, unresolved needs, parity, broken hrefs |

`metanorma:site-bundle@1` stays what it is (the legacy `collection-render`
output); the catalogue-only `metanorma:site-spa@1` ("process-type", inherited
from the sota demo) is superseded by `metanorma:site-spa-bundle@1` and can go.
`files.write` accepts the new bundle/file kinds. There is **no** view, layout,
nav or site-config kind: those are args.

## 3. Contribution B — processor methods

### `site` processor (new)

```yaml
  - name: site
    methods:
      compose:
        description: >-
          Render the normalized collection graph into the site model —
          routes, pages, the navigation tree, anchor index, search corpus and
          redirects — under the artifact specification in args (nav, views,
          layouts, site) and the taste site profile. Every renderer consumes
          the same site model.
        input:
          documents:    {kind: [ceradoc:document@1], description: the document models (section-level routing, anchors, needs × provides)}
          html:         {kind: [file:metanorma+html], description: the compiled HTML documents}
          site_profile: {kind: metanorma:site-profile@1, description: the taste site profile (brand, labels, search, route defaults)}
        output:
          model:        {kind: metanorma:site-model@1}
        args:
          nav:
            type: object
            description: the nav bar — groups in priority order, documents in priority order
            properties:
              groups:
                type: object
                collection: true
                properties:
                  name:      {type: string}
                  priority:  {type: integer}
                  documents: {type: string, collection: true, description: document target ids in priority order}
                  where:     {type: object, description: header-attribute predicates for the rest (doctype, …)}
                  order:     {type: object, description: "{by: <attribute>}" for the where-selected documents}
          views:
            type: object
            collection: true
            description: routable entries — which graph nodes become pages
            properties:
              name:  {type: string}
              where: {type: object, description: predicates over kind, document attributes, explicit documents; any/all/not}
              order: {type: string, values: [nav, declaration], description: or "{by: <attribute>}"}
          layouts:
            type: object
            collection: true
            properties:
              name:         {type: string}
              strategy:     {type: enum, values: [one-entry-per-route, one-entry-per-file, single-publication]}
              path_template: {type: string}
              views:        {type: string, collection: true}
          site:
            type: object
            description: base_url, routing_policy, metadata, search, strict — the rendering.yml `site:` block
            properties:
              base_url:       {type: string}
              routing_policy: {type: object}
              metadata:       {type: object}
              search:         {type: object}
              strict:         {type: boolean, default: true}
      render-spa:
        input:
          model:        {kind: metanorma:site-model@1}
          theme:        {kind: metanorma:theme-profile@1}
          templates:    {kind: [file:liquid+html]}
          stylesheets:  {kind: [file:css]}
          assets:       {kind: [file:svg, file:png]}
        output:
          bundle:       {kind: metanorma:site-spa-bundle@1}
        args:
          runtime_contract:       {type: enum, values: [site-bundle/v1], default: site-bundle/v1}
          skip_aggregate_content: {type: boolean, default: false}
      render-static:
        input:  (same as render-spa)
        output: {bundle: {kind: metanorma:site-static-bundle@1}}
        args:   {skip_aggregate_content: {type: boolean, default: false}}
      check:
        input:
          model:   {kind: metanorma:site-model@1}
          bundles: {kind: [metanorma:site-spa-bundle@1, metanorma:site-static-bundle@1, metanorma:pdf-set@1]}
        output: {report: {kind: metanorma:diagnostics@1}}
        args:   {strict: {type: boolean, default: true}}
```

- `compose` is the graph render stage of the spec, parameterized by its args:
  it evaluates each `views` entry over the graph (kinds, document attributes,
  explicit documents), assigns one route per view entry through the first
  matching `layouts` entry (collision = error), builds the **navigation tree
  from `nav`** (groups in priority order; within a group the documents in
  priority order; a document's routable sections nested under it), the anchor
  index, the search corpus and redirects under `site`; unresolved needs become
  diagnostics. The documents are peers — nothing in the composition knows a
  "spine".
- `render-spa` and `render-static` consume **the same `site-model` target**, so
  route parity is structural: one route set, rendered twice. The
  implementation to wrap is the existing `SiteModel` + `SpaSerializer` /
  `StaticSerializer` from metanorma-document (now in the `metanorma/metanorma`
  monorepo) — the same way `collection-render` wraps `Metanorma::Collection`.
  The taste files are input ports; the rendering options are args.
- `check` enforces what `rendering.yml`'s validator enforces today: equal
  route sets across bundles sharing a model, every internal href resolves
  against routes/anchors, no unresolved need under `strict`.

### `metanorma` processor — additions

```yaml
      pdf:
        description: >-
          Compile document models to PDF through the Metanorma toolchain with
          the profile's XSL stylesheet (model → Metanorma XML → XSL-FO → PDF;
          never pandoc or soffice).
        input:
          documents:  {kind: [ceradoc:document@1]}
          stylesheet: {kind: file:xsl, description: the PDF stylesheet profile (data/pdfa/pdfa.xsl)}
        output:
          pdf:        {kind: metanorma:pdf-set@1}
        args:
          validate:      {type: boolean, default: true}
          base_dir:      {type: path}
          path_template: {type: string, default: "{slug}.pdf"}
```

`metanorma.html` gains one optional port, `bibitems: {kind:
relaton:bibitem-set@1}`, and a new `relaton` processor method:

```yaml
  - name: relaton
    methods:
      fetch:
        input:  {documents: {kind: [ceradoc:document@1]}}
        output: {bibitems: {kind: relaton:bibitem-set@1}}
        args:
          cache:            {type: path, default: relaton}
          local_cache_only: {type: boolean, default: true}
```

PDFA documents carry `:local-cache-only:` and ship a `relaton/cache` — the
fetch reads that cache first; the RELATON_2 gate issue noted in `README.md`
stays a relaton fix, not a next-graph one.

### `files` processor — `write` accepts the new kinds

`file:pdf`, `file:xsl`, `file:css`, `file:scss`,
`metanorma:site-spa-bundle@1`, `metanorma:site-static-bundle@1`,
`metanorma:pdf-set@1`. Asset collection needs nothing else: `pdf-core-art`
is declared as `root:` data sources (`kind: file:svg`, `kind: file:png`) and
written by `files.write` to `assets/` — the directory model preserves the
`Figure-001/…` structure.

## 4. Contribution C — engine rules (small, generic)

- **C1 — structured args.** Today `ProcessorMethodArgument` validates scalars
  only (`boolean`, `integer`, `string`, `path`, `enum`); an unknown type passes
  unchecked, and `processes.schema.json` types `args` as a bare object. The
  artifact specification needs `type: object` with `properties:` (each a
  declared `Argument`) and `collection: true`, validated recursively — the
  same option-schema contract the scalar args already have ("args immutable and
  validated by the method's option schema"), so a malformed `nav.groups[0]`
  is a typed `validate` error, not a runtime surprise. `Config::Argument`
  gains `properties` (Lutaml::Model attribute, `collection: true`) — no
  hand-rolled serialization.
- **C2 — aliases are provides.** A document's `aliases` become `provides`
  entries of the `MetanormaProcessor::BibEntry` reference class on its node. A
  citation need `<<ISO 32000-2>>` in any other document then joins through
  `GraphLinker` to the PDF Reference — SPEC §2.7 made normative. Today
  `aliases` is parsed (`GraphInput`, `GraphConfigLoader`, `GraphExpander`) and
  read by nothing. This is what makes the collection "linked to each other".
- **C3 — document attributes are queryable.** A document node's `attributes`
  are its header attributes read from the ceradoc model (`doctype`,
  `docnumber`, `language`, `status`, `docidentifier`…); config `attributes`
  on a data source apply to it and cascade to its sections. `where` predicates
  in views and nav groups select on them (`where: {doctype: application-note}`).
- **C4 — `$member` binding in expansions.** An expansion member may name a
  qualified data source (`pdfa-documents/an-hdr-faq`), not only a descriptor;
  `bind: {source: $member}` binds the member target itself to a port. Without
  this, a repository descriptor that lists documents (the PDFA shape) cannot be
  expanded per document — only per-part descriptors (the 3-suma shape) can.
- **C5 (optional, CI) — `repository:` on a descriptor.**
  `{repository: {url, ref, credentials_ref, submodules, start_paths}}` beside
  `source_root`: the resolver materializes it when no `--source-root NAME=DIR`
  override is given. Keeps the committed config free of machine paths, branch
  refs only, credentials symbolic — the contract `rendering.yml` already holds.

## 5. Contribution D — the taste package as a data source

The PDFA taste is a `root:` data source parsed by a model provider (the
mechanism `edoxen:decision-collection@1` over a directory already uses):

```yaml
  - {id: pdfa-taste, root: ~/src/mn/metanorma-pdfa/data/pdfa, kind: metanorma:taste-package@1}
```

`MetanormaTasteModelProvider` reads `config.yaml` (taste `pdfa`, base flavour
`ribose`) and `site.yaml`'s `profiles:` / `page_profiles:` /
`component_profiles:` and exposes each referenced file as a child node with
its kind:

```
pdfa-taste/site-profile      metanorma:site-profile@1   site.yaml
pdfa-taste/theme-profile     metanorma:theme-profile@1  theme.yaml
pdfa-taste/pdf-stylesheet    file:xsl                   pdfa.xsl
pdfa-taste/html-stylesheet   file:css                   htmlstylesheet-override.css
pdfa-taste/cover-template    file:liquid+html           templates/cover.html.liquid
pdfa-taste/intro-template    file:liquid+html           templates/intro.html.liquid
pdfa-taste/label-style       ladl:label-style@1         pdfa_label_style.lml
pdfa-taste/relaton-render    metanorma:relaton-render@1 relaton-render-config.yaml
pdfa-taste/labels            metanorma:i18n@1           i18n.yaml
pdfa-taste/copyright         file:adoc                  copyright.adoc
pdfa-taste/logo              file:svg                   assets/pdfa-logo.svg
```

What the PDFA side guarantees for this: `site.yaml` already lists every profile
file (`profiles`, `page_profiles`, `component_profiles`), so no profile file
needs a `$kind` line and nothing changes for the legacy reader. `pdfa` stays a
taste — the site chrome is data; the processors above are generic.

## 6. The PDFA configuration (acceptance case)

### `4-pdfa-site/input.yml` — only information sources

```yaml
schema_version: "1"
id: pdfa

data_sources:
  - {id: pdfa-documents, file: sources/mn-samples-pdfa/input.yml, kind: metanorma:collection@1}
  - {id: pdf-reference, file: sources/spec-pdf-core/sources/pdf-reference/input.yml, kind: metanorma:collection@1}
  - {id: pdfa-taste, root: ~/src/mn/metanorma-pdfa/data/pdfa, kind: metanorma:taste-package@1}
```

`sources/mn-samples-pdfa/input.yml` (the repository's own descriptor;
`bpg-vdp-designer` is deliberately unpublished and is not listed):

```yaml
schema_version: "1"
id: pdfa-documents
source_root: ~/src/mn/mn-samples-pdfa
data_sources:
  - {id: an-hdr-faq, file: sources/an-hdr-faq/document.adoc, kind: file:metanorma+adoc}
  # … the other 10 published documents (an-pdf20-001/002/003, an-ppm,
  #    bpg-pdfua-conform, bpg-tagged-pdf-syntax, spec-eapdf,
  #    spec-pdf-declarations, spec-wtpdf, tn-0010)
```

`sources/spec-pdf-core/sources/pdf-reference/input.yml` — the alias belongs to
the document that is ISO 32000-2, and its sections are routable:

```yaml
schema_version: "1"
id: pdf-reference
source_root: ~/src/pdf-association/spec-pdf-core/sources/pdf-reference
data_sources:
  - {id: pdf-reference, file: pdf-reference.adoc, kind: file:metanorma+adoc, aliases: [ISO 32000-2], attributes: {routable_sections: true}}
  - {id: pdf-standard-iso, file: pdf-standard-iso.adoc, kind: file:metanorma+adoc}
  - {id: pdf-core-art-svg, root: pdf-core-art, kind: file:svg}     # figures (submodule)
  - {id: pdf-core-art-png, root: pdf-core-art, kind: file:png}
```

### `4-pdfa-site/components/document-pipeline.yml` — one component, 13 instances

```yaml
schema_version: "1"
id: pdfa-components
components:
  - id: document
    inputs:
      source: {kind: file:metanorma+adoc, description: the document source}
    outputs:
      document: parsed
      html: compiled
    models:
      - {id: parsed, kind: ceradoc:document@1}
      - {id: compiled, kind: file:metanorma+html}
    processes:
      - id: parse
        processor: ceradoc
        method: parse
        input: {source: $in.source}
        output: parsed
      - id: compile
        processor: metanorma
        method: html
        input: {document: parsed}
        output: compiled
```

### `4-pdfa-site/processes.yml` — the artifact specification is the step's args

```yaml
include: [components/document-pipeline.yml]
schema_version: "1"
id: pdfa-processes

models:
  - {id: site-model, kind: metanorma:site-model@1}
  - {id: site-spa-bundle, kind: metanorma:site-spa-bundle@1}
  - {id: site-static-bundle, kind: metanorma:site-static-bundle@1}
  - {id: pdf-set, kind: metanorma:pdf-set@1}
  - {id: site-report, kind: metanorma:diagnostics@1}

processes:
  - id: compose-site
    processor: site
    method: compose
    input:
      documents: "$expansion.documents.document"
      html: "$expansion.documents.html"
      site_profile: pdfa-taste/site-profile
    args:
      # which document lists first, how the nav bar is grouped
      nav:
        groups:
          - {name: PDF Reference,        priority: 10, documents: [pdf-reference/pdf-reference, pdf-reference/pdf-standard-iso]}
          - {name: Specifications,       priority: 20, where: {doctype: specification},       order: {by: docnumber}}
          - {name: Application notes,    priority: 30, where: {doctype: application-note},    order: {by: docnumber}}
          - {name: Best-practice guides, priority: 40, where: {doctype: best-practice-guide}, order: {by: docnumber}}
          - {name: Technical notes,      priority: 50, where: {doctype: technical-note},      order: {by: docnumber}}
      # which graph nodes become pages: every document, plus the sections and
      # annexes of the documents marked routable_sections
      views:
        - name: site-pages
          where: {any: [{kind: [collection, document]}, {kind: [section, annex], attributes: {routable_sections: true}}]}
          order: nav
        - {name: documents, where: {kind: document}, order: nav}
      layouts:
        - {name: site-routes,       strategy: one-entry-per-route, path_template: "{ancestor_path}/{slug}.html", views: [site-pages]}
        - {name: site-static-files, strategy: one-entry-per-file,  path_template: "{ancestor_path}/{slug}.html", views: [site-pages]}
        - {name: whole-publication, strategy: single-publication,  path_template: "{root}.pdf",                       views: [documents]}
      # the rendering.yml `site:` block, unchanged
      site:
        base_url: https://pdfa.org/
        routing_policy: {html_extension_style: default, trailing_slash: false, case_sensitive: false, latest_segment: latest, prerelease_segment: latest-prerelease}
        metadata: {title: PDF Association Documents, site_name: PDF Association Documents, language: en, direction: ltr, keywords: [PDF, PDF Association, specification, application note, technical note, best practice guide]}
        search: {enabled: true, placeholder: Search documents, shortcut: /, minimum_query_length: 2, no_results: No results found}
        strict: true
    output: site-model

  - id: render-spa
    processor: site
    method: render-spa
    input:
      model: site-model
      theme: pdfa-taste/theme-profile
      templates: [pdfa-taste/cover-template, pdfa-taste/intro-template]
      stylesheets: [pdfa-taste/html-stylesheet]
      assets: [pdf-reference/pdf-core-art-svg, pdf-reference/pdf-core-art-png]
    args: {runtime_contract: site-bundle/v1, skip_aggregate_content: true}
    output: site-spa-bundle

  - id: render-static
    processor: site
    method: render-static
    input:
      model: site-model
      theme: pdfa-taste/theme-profile
      templates: [pdfa-taste/cover-template, pdfa-taste/intro-template]
      stylesheets: [pdfa-taste/html-stylesheet]
      assets: [pdf-reference/pdf-core-art-svg, pdf-reference/pdf-core-art-png]
    args: {skip_aggregate_content: true}
    output: site-static-bundle

  - id: render-pdf
    processor: metanorma
    method: pdf
    input:
      documents: "$expansion.documents.document"
      stylesheet: pdfa-taste/pdf-stylesheet
    args: {path_template: "{slug}.pdf"}
    output: pdf-set

  - id: check-site
    processor: site
    method: check
    input: {model: site-model, bundles: [site-spa-bundle, site-static-bundle, pdf-set]}
    args: {strict: true}
    output: site-report

expansions:
  - id: documents
    component: document
    members:
      - pdf-reference/pdf-reference
      - pdf-reference/pdf-standard-iso
      - pdfa-documents/an-hdr-faq
      # … the other 10 documents
    bind: {source: $member}
```

Nav rules: groups render in `priority` order; within a group an explicit
`documents:` list is the priority order and `where:` fills the rest in the
group's `order`; a document appears once, in the highest-priority group that
selects it (the PDF Reference is `doctype: specification`, but the explicit
"PDF Reference" group at priority 10 takes it before "Specifications" does).
Sections of a document with `routable_sections` nest under it in the tree.

### `4-pdfa-site/output.yml`

```yaml
schema_version: "1"
id: pdfa-output
outputs:
  - {id: site_spa,    processor: files, method: write, input: {model: site-spa-bundle},    args: {destination: _site}}
  - {id: site_static, processor: files, method: write, input: {model: site-static-bundle}, args: {destination: _site-static}}
  - {id: pdf,         processor: files, method: write, input: {model: pdf-set},             args: {destination: build/pdf}}
  - {id: assets,      processor: files, method: write, input: {model: pdf-reference/pdf-core-art-svg}, args: {destination: assets}}
```

Two site outputs, separate destinations (both emit `index.html`), one route
set — the contract `rendering.yml` states; `site.check` is the parity-check
and link-check gate.

## 7. Acceptance

```sh
bundle exec mxg 4-pdfa-site/input.yml --check     # plan: 13 × parse → html → compose → spa / static / pdf → check
bundle exec mxg 4-pdfa-site/input.yml             # _site/, _site-static/, build/pdf/, assets/
```

Green means: every edge type-checks against `processors.yml` and `models.yml`,
and every arg against the method's option schema (nav groups, views, layouts,
site); `link: N resolved, M unresolved needs` reports the cross-document links
(citations of `ISO 32000-2` resolve to the PDF Reference; document ↔ document
citations resolve or are named); the nav tree has the PDF Reference first and
the four doctype groups after it; `site-report` has no parity or href errors
under `strict`; the destinations are written from one `site-model`.

Root `Gemfile` additions for the `pdfa` flavor: `metanorma-ribose`,
`metanorma-taste`, `metanorma-plugin-plantuml` (both repos use `[plantuml]`),
`metanorma-plugin-datastruct` (PDF Reference `yaml2text`). Images: the
documents' `imagesdir: images`, the PDF Reference `pdf-core-art` (a submodule
— CI resolves it, local builds use the checkout).

## 8. Migration and ownership

- `metanorma-pdfa/rendering.yml` (metanorma-document `RenderingConfiguration`)
  remains the production configuration until `site.*` reaches parity; then it
  is retired in favour of this `input.yml` + `processes.yml` + `output.yml`:
  its `views`, `layouts` and `site` blocks become `compose-site`'s args; its
  `role: spine` / `role: members` and the `spine-sections` / `members` views
  do **not** migrate — they are replaced by `args.nav` (priority + groupings)
  and the `routable_sections` attribute. `data/pdfa/` becomes the taste data
  source; nothing in the taste changes.
- `metanorma-pdfa` owns: the taste data (`data/pdfa/`), `site.yaml`
  completeness, the site profile model shape. `mn-samples-pdfa` and
  `spec-pdf-core` own their descriptors (`input.yml` beside today's
  `metanorma.yml` / `metanorma-pdfa.yml`, which stay for the legacy pipeline).
- next-graph owns: the kinds, the `site` / `relaton` processors, the
  `metanorma.pdf` method, structured args (C1), rules C2–C4, the taste model
  provider, and the acceptance run of this sample.
