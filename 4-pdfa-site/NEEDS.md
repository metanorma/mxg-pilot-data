# 4-pdfa-site — what the PDFA collection needs

From `~/src/mn/metanorma-pdfa` (2026-12-23). Source of truth for the PDFA
collection/site: `metanorma-pdfa/rendering.yml`,
`metanorma-pdfa/docs/rendering-config.md`, `metanorma-pdfa/data/pdfa/site.yaml`
+ the rest of the taste package (`theme.yaml`, `pdfa.xsl`, `config.yaml`,
`i18n.yaml`, templates), and `metanorma-pdfa/README.adoc` ("Documentation site
configuration", "Building the site").

## What the collection is

The PDF Association's documentation collection and site. **The collection is
flat** (owner, 2026-12-25): there is no "spine" and no "members" — the
documents are peers that link to each other by ordinary cross-document
citations. The navigation decides which document lists first (priority) and
how the nav bar is grouped. The `role: spine` / `role: members` in
`rendering.yml` is a legacy modeling of exactly that navigation concern and
does not carry over; see `DESIGN.md`.

The documents come from two repositories, each owning its manifest:

- from `spec-pdf-core` (private fork `metanorma/pdfa-spec-pdf-core`; manifest
  `metanorma-pdfa.yml`, `submodules: true` for `pdf-core-art` /
  `pdf-core-examples`, `start_paths: [sources/pdf-reference]`, symbolic
  `credentials_ref: pdfa-spec-pdf-core`): the PDF Reference (ISO 32000-2 — the
  citation alias other documents resolve to) and `pdf-standard-iso.adoc`.
- from `mn-samples-pdfa` (manifest `metanorma.yml`): 11 published documents
  (`an-hdr-faq`, `an-pdf20-001/002/003`, `an-ppm`, `bpg-pdfua-conform`,
  `bpg-tagged-pdf-syntax`, `spec-eapdf`, `spec-pdf-declarations`, `spec-wtpdf`,
  `tn-0010`). `sources/bpg-vdp-designer` exists but is **deliberately
  unpublished** (images only; not in the manifest) — it must not be listed
  (cf. `REVIEW.md` item 6).

Published at https://pdfa.org/ as three outputs: an SPA bundle, a pre-rendered
multipage static site, and a single-publication PDF.

## What the output side must express

### Views (declarative graph queries)

- `site-pages` — routable site entries at publication, edition, spine part,
  section, annex and document grains
  (`kind in [publication, edition, part, section, annex, document]`)
- `document-pages` — document-view entries (`kind in [publication, document]`)
- `spine-sections` — structural entries of the spine
  (`kind in [edition, part, section, annex]`)
- (draft grammar) `members`, `spine`, `all`

### Layouts / routes

- `site-routes` — `one-entry-per-route`, `{ancestor_path}/{slug}.html`
- `site-static-files` — `one-entry-per-file`, same path template
- `whole-publication` — `single-publication`, `{root}.pdf`
- no section-splitting anywhere; output boundaries are layout data.

### Outputs

- `site_spa` — kind `site-spa`, view `site-pages`, layout `site-routes`,
  profile `pdfa-site`, destination `_site`,
  options `runtime_contract: site-bundle/v1`, `skip_aggregate_content: true`
- `site_static` — kind `site-static`, view `site-pages`, layout
  `site-static-files`, profile `pdfa-site`, destination `_site-static`,
  options `skip_aggregate_content: true`
- `pdf` — kind `pdf`, view `site-pages`, layout `whole-publication`,
  profile `pdfa-pdf`, destination `build/pdf`

Both site outputs share the same view and path template (same routes from the
same site model — parity), but have separate destinations because both emit
`index.html` at the root.

### Profiles (data-only taste package owned by `metanorma-pdfa`, `data/pdfa/`)

- `pdfa-site` → `data/pdfa/site.yaml` (kind `site`)
- `pdfa-theme` → `data/pdfa/theme.yaml` (kind `theme`)
- `pdfa-pdf` → `data/pdfa/pdfa.xsl` (kind `pdf`)

resolved through the profile resolver's taste-package source
(`metanorma-taste`: `taste: pdfa`, `file: data/pdfa/…`); every referenced file
must exist in the taste at validate time. `site.yaml` (141 lines) exists now:
brand, palette, typography, labels, route defaults, metadata/social, search,
theme modes (light, sepia, dark, oled), accessibility (WCAG 2.2 AA), profile
references. `site.metadata.site_profile` binds `pdfa-site`.

### Site settings

`base_url: https://pdfa.org/`; `routing_policy` (`html_extension_style:
default`, `trailing_slash: false`, `case_sensitive: false`,
`latest_segment: latest`, `prerelease_segment: latest-prerelease`);
metadata (title, description, site_name, language, direction, keywords);
search (enabled, placeholder, shortcut `/`, minimum query length 2,
no-results text); `strict: true`.

### Cross-document resolution

- a bibliography/citation naming the spine by its published designation
  (`ISO 32000-2`) resolves to the spine's route across the collection (source
  `options.aliases`);
- bibliography entries matching another collection document resolve to that
  document, in the reverse direction too.

### Transforms (design draft)

- `bibitem-fetch` — Relaton lookups for external citations
  (`options: {cache: .relaton-cache}`)
- `asset-collect` — `from: spec-pdf-core`,
  `glob: sources/pdf-reference/pdf-core-art/**/*.{svg,png}`,
  `to: assets/{path}`

### Site chrome and HTML requirements (owner direction)

- one next-gen HTML site built around the `spec-pdf-core` spine, with links to
  and from every PDFA document;
- layout modeled on metanorma.org: top nav, front page with hero and sponsors,
  left nav bar, right-hand "on this page", restyled entirely with PDFA
  branding;
- HTML output per postMN (`pdf-association/publication-info` `postMN.py`):
  collapsible examples as `<details>/<summary>`, `<figure>/<figcaption>`, lazy
  images, font URL fixes;
- theme modes light / sepia / dark / oled; WCAG 2.2 AA.

## Contracts (do not break)

- static, data-only configuration: no custom build script, no templates,
  scripts or expressions, no navigation or document-order lists, no
  section-splitting fields, no inline credentials, no hardcoded SHAs;
- navigation, routes, search, redirects, metadata and cross-document links are
  derived from the collection graph + the taste site profile;
- files address sources by repository URL + branch ref (`main`), never commit
  SHAs; credentials are symbolic (`credentials_ref: pdfa-spec-pdf-core`);
- local checkouts are supplied at build time as source-root overrides
  (`--source-root pdfa-documents=… --source-root spec-pdf-core=…`), never in
  the committed config;
- build: `metanorma-document collection validate|plan|build --config rendering.yml`
  (`--compile --compile-dir build/compiled --destination-root .`);
- CI: the workflow checks out both sources with the shared metanorma org
  secret `METANORMA_CI_PAT_TOKEN` (four private forks; submodule URLs rewritten
  `pdf-association/…` → `metanorma/pdfa-*`); GitHub Pages deployment is
  disabled (local verification);
- validation: `scripts/validate-config validate` — shape, allowed keys, ref
  integrity, path safety, data-only contract, required PDFA outputs,
  `pdfa-site` profile reference, taste consistency.

## What next-graph still has to design for us

The PDFA collection is currently configured in `metanorma-pdfa/rendering.yml`
in the existing `Metanorma::Document::Collection::RenderingConfiguration`
grammar (`sources` with adapters, `views` with `query.predicates`,
`layouts` with `strategy`, `profiles`, `outputs`, `site`, `collection`,
`edition`, `query`, `parameters`). The next-graph grammar has settled the
input side (`data_sources:` in this directory); the transform / output side
(views, layouts, outputs, profiles, site, transforms, roles/aliases,
cross-document resolution) is what is still open and must express the above
capability — or supersede it.

Also pending on the PDFA side: whether `pdfa` stays a taste (data-only package
in `metanorma-pdfa/data/pdfa/`, base flavour `ribose`) or is promoted to a full
flavor to support this output.

## Status (2026-12-28) — the case configuration

The next-graph grammar (`input.yml`, `processes.yml`, `output.yml`) is in
place, following the S-4/SMOL collection pipeline:

- `input.yml` — the collection's Relaton record `pdfa-bibdata`
  (`pdfa.bibdata.yaml`; the whole-publication PDF envelope requires one and
  it yields the `publication` node), the two nested descriptors (no `role:`
  attributes; the `pdf-reference` descriptor's `aliases: [ISO 32000-2]`
  cascades to its namesake child document only) and the rendering
  configuration `pdfa-views.yaml`. The nested descriptors carry
  `source_root:` for the local checkouts; `bpg-vdp-designer` is not listed.
- `components/document-pipeline.yml` + `processes.yml` — one `document`
  component expanded over `pdfa-documents` and `pdf-reference`: each
  repository's `file:metanorma+adoc` sources are parsed
  (`ceradoc.parse-documents`) and compiled (`metanorma.compile-documents`);
  `metanorma.collection-graph` (flat: no parts) →
  `metanorma.collection-site` × 2 (SPA, static) with the structured `nav`
  argument (the five DESIGN groups) → `metanorma.collection-pdf`.
- `pdfa-views.yaml` — the `views` (`site-pages`, `document-pages`,
  `spine-sections`), `layouts` (`site-routes`, `site-static-files`,
  `whole-publication`), `profiles` (`pdfa-site`, `pdfa-theme`, `pdfa-pdf`
  through `metanorma-taste`), `outputs` (`site_spa` → `_site`,
  `site_static` → `_site-static`, `pdf` → `build/pdf`), `site` settings
  and `strict: true`.
- `output.yml` — the three deliverables via `files.write`.

Deferred: the `bibitem-fetch` and `asset-collect` transforms (design draft;
the rendering configuration's `transforms:` grammar has no operator for
either, and the site serializers emit the referenced assets from the payload
roots). The PDFA taste/flavor gems (`metanorma-pdfa`, `metanorma-ribose`)
and the plugin gems are still absent from the root `Gemfile` (mxg#6): the
configuration resolves once they are in the bundle.
