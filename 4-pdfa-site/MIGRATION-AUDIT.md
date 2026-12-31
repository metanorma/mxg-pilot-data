# PDFA site on next-graph (MXG) — migration audit

Audit of the next-graph collection work as of 2026-12-27 (SPEC §2.11,
`COLLECTION-MODEL.md`, `6-iho-s4/`, `lib/next_graph/actions/metanorma_collection_*.rb`,
`lib/next_graph/processors/metanorma/*`) against the PDFA site
(`metanorma-pdfa/rendering.yml`, `data/pdfa/`, `mn-samples-pdfa` 11 documents,
`pdfa-spec-pdf-core` PDF Reference + `pdf-standard-iso`). Read against the
owner's rules: the collection is flat (no spine/members); nav priority and
groupings are an argument of the engine method; no regex/text manipulation of
content; models only.

## Verdict

**Not migratable as it stands.** The *rendering* half is already shared and
works for PDFA; the *collection-graph* and *compile* halves contradict the PDFA
model structurally and would silently lose content. Nothing here is a PDFA-side
configuration problem: every blocker is in next-graph, ceradoc or metanorma.

| layer | state for PDFA |
|---|---|
| Rendering configuration (`rendering.yml` → `RenderingConfiguration`) | works: loads clean, `collection validate` passes |
| Taste profiles (`pdfa-site` / `pdfa-theme` / `pdfa-pdf` via `metanorma-taste`) | work when `metanorma-pdfa` is in the bundle; **fail in the next-graph bundle** |
| `Pipeline.load(configuration:, graph:)` + `SpaSerializer` / `StaticSerializer` | shared with the production build |
| `collection-graph` (the graph MXG builds) | **wrong shape**: fixed spine, `parts` mandatory, documents become `section` nodes |
| `collection-site` payload scheme | **loses Foreword and Bibliography** of every PDFA document |
| `collection-pdf` (EditionEnvelope) | needs an `options.stylesheet` convention PDFA does not use; hand-rolled XML composition |
| `compile-documents` (ceradoc → AsciiDoc → Metanorma) | **lossy** on 11 of 13 PDFA documents (ceradoc#727) |
| navigation | breadcrumbs only; priority/groupings not expressible |
| cross-document aliases (`ISO 32000-2`) | declared, never reaches the graph |

## How this was checked

Code: `processors.yml` (collection methods), `collection_graph.rb`,
`collection_action.rb`, `metanorma_collection_site.rb`,
`metanorma_collection_pdf.rb`, `metanorma_compile_documents.rb`,
`metanorma_preprocess*.rb`, `edition_envelope.rb`, `graph_expander.rb`,
`graph_validator.rb`, `graph_linker.rb`, `config/argument.rb`,
`processor_method_argument.rb`, `ceradoc_parse_documents.rb`,
`ceradoc_document_action.rb`; metanorma 3.6.17
`document/collection/{pipeline,source_compiler,manifest_adapter,metanorma_manifest,profile_resolver,profile_loader,site_profile,theme_profile}.rb`
and `document/site_model/builder.rb`; the S-4 sample and its emitted
`_site/site-bundle.json`.

Probes (all on this machine, 2026-12-27/28):

1. `mxg 6-iho-s4/input.yml --check` → ok (10 steps, 33 targets);
   `mxg 4-pdfa-site/input.yml --check` → ok (14 targets, no processes yet).
2. `ConfigurationLoader.load_file(metanorma-pdfa/rendering.yml)` +
   `ProfileResolver#resolve_all` in the **next-graph bundle** → all three
   profiles `profile_source_not_found`; in the **pdfa bundle** (metanorma-pdfa
   required) → `pdfa-site` valid (site + theme, assets logo + CSS),
   `pdfa-theme` valid, `pdfa-pdf` valid (`data/pdfa/pdfa.xsl`).
3. `metanorma-document collection validate --config rendering.yml` with local
   source roots → `valid: true`, 0 diagnostics. `collection plan` → crashes
   (`Metanorma::Utils`, metanorma#2062).
4. A flat PDFA `processes.yml` (`collection-graph` with `bibdata` +
   `documents`, no parts) → `validate: step graph: input port "parts" is not
   bound`.
5. `MetanormaProcessor::CollectionGraph.new(bibdata:, parts: [], documents:)`
   in-process over two real PDFA documents (ceradoc-parsed) → the graph in
   finding B1/B4 below.
6. ceradoc round trip (`parse_file` → `resolve_includes` → `serialize(to:
   :asciidoc)`) on `an-hdr-faq`, `an-ppm`, `spec-wtpdf`, `an-pdf20-003`,
   `tn-0010`, plus four minimal repros, on ceradoc 3.0.39 and 3.0.43 (same
   result) → finding C1.
7. Metanorma 3.6.17 + pdfa compile of `an-pdf20-003` from the original and
   from the ceradoc-serialized source (same options) → 5 `<table>` vs 1, all
   section ids changed, 0 compile errors in both.

## A. What fits today

- **A1.** PDFA's `rendering.yml` is the shared contract: MXG's
  `collection-site` takes the same `RenderingConfiguration` as a `file:yaml`
  data source (`CollectionAction#configuration`), and the file validates.
- **A2.** The generic `Collection::SiteProfile` / `ThemeProfile` shapes are
  exactly PDFA's `site.yaml` / `theme.yaml` (they were modelled on them): no
  `unknown_profile_key` (the IHO-only problem in `COLLECTION-MODEL.md` §5).
- **A3.** `collection-site` wraps the same `Pipeline.load(configuration:,
  graph:)` the production build uses; `collection-pdf` supplies the
  `serializer_options[:renderer]` seam with real XSL-FO rendering
  (`Metanorma::Output::XslfoPdf`), which the pipeline's own `PdfSerializer`
  lacks (plain text via pdfrb).
- **A4.** `ceradoc.parse-documents` extracts needs/provides (anchors,
  bibliography entries) from PDFA documents; `GraphLinker` runs over them.
- **A5.** The existing `4-pdfa-site/input.yml` (nested descriptors per
  repository) validates under the current grammar.

## B. Structural gaps

**B1. Fixed spine; a flat collection cannot build a graph.**
`CollectionGraph#build` hardcodes `publication → edition → part → section →
clause` from Relaton records, and `collection-graph` declares `parts` as a
required port (`GraphValidator#check_ports`: "input port \"parts\" is not
bound"). Forced with `parts: []` in-process, each PDFA document becomes a
`section` node `part-section-<slug>-en`, canonical
`urn:collection:pdfa:part:section:<slug>`, `metadata.number = "an-hdr-faq"`
(the leaf id's last path segment, which the site shows as nav `numbering`),
under an `Edition current` node. There is no `document` kind in an MXG graph,
so PDFA's `document-pages` view (`kind in [publication, document]`) selects
nothing.

**B2. A root Relaton record is mandatory.** PDFA has no collection record
(identity lives in the documents' headers and the taste); one would have to be
authored, and per-part records too if repositories are modelled as parts.

**B3. The payload scheme drops document framing.**
`CollectionAction#leaf_payloads` payloads every `section`/`annex` leaf as
`root.sections` — the S-4 loose-leaf rule (no cover, boilerplate, contents).
A PDFA presentation XML is `bibdata, localized-strings, metanorma-extension,
boilerplate, preface, sections, bibliography`; `root.sections` excludes
`<preface>` (the Foreword) and `<bibliography>` (Normative references,
Bibliography). Since every PDFA leaf is a `section` (B1), every document page
loses them — against the PDFA authoring contract (Foreword, Normative
references, Bibliography are required).

**B4. Clause nodes from ceradoc headings, for every document.**
`add_clauses` walks every `SectionElement` of each parsed document, term
definitions included (`HDR`, `ICC.1`, `JPEG 1`… become `clause` nodes), with
`metadata.number` = the first word of the title (`Is`, `Will`, `Can`, `Terms`)
and ids such as
`part-section-an-hdr-faq-clause-faq-en-faq-is-it-valid-for-jpeg-1-jpeg-2000-or-icc1-color-profiles-with-hdr-data-to-be-present-in-pdfa-or-pdfx-files`.
For the PDF Reference (46k lines, ~200 section files) this adds thousands of
mislabelled nodes; breadcrumbs and clause views are built from them.

**B5. Navigation is breadcrumbs only.** `SiteModel::Builder#build_navigation`
builds the tree from entry breadcrumbs in structural order; there is no
priority/grouping input anywhere: `ProcessorMethodArgument` validates scalars
only (`type: object` passes unchecked — no structured args), `ProfileLoader`
forbids nav keys in profiles, `RenderingConfiguration` has none. The owner's
requirement (nav priority + groupings as an argument of the site method —
`4-pdfa-site/DESIGN.md` C1/B) is not expressible.

**B6. Aliases never reach the graph.** `aliases:` on data sources and models is
parsed (`Config::DataSource`, `GraphInput`) and carried, but nothing reads it;
`CollectionGraph` derives identity from Relaton identifiers and clause anchors
only. `aliases: [ISO 32000-2]` on the PDF Reference is dropped, so a citation
of `ISO 32000-2` in another document cannot resolve to it through the graph.
(The production path does carry source `options.aliases` into node identity —
`MetanormaManifestBuilder#document_aliases` — and `ContentIndex` resolves
against it.)

**B7. Flavors are hardcoded per action; the PDFA gems are absent.**
`CollectionAction#require_metanorma!` requires `metanorma-iho`,
`MetanormaCompileDocuments#load_metanorma!` requires `metanorma-iso`,
`MetanormaHtml` requires `metanorma-bipm`; the next-graph `Gemfile` has no
`metanorma-pdfa`, `metanorma-ribose`, `metanorma-plugin-datastruct`. In that
bundle all three PDFA profiles fail `profile_source_not_found`
(`GemDirs.dir` sees only bundled gems; `TasteRegister` has no `pdfa`), and the
`pdfa` taste is unregistered, so `compile-documents` cannot compile a PDFA
source (`:mn-document-class: pdfa`).

**B8. The PDF profile's stylesheet is looked up by an MXG-only convention.**
`MetanormaCollectionPdf#stylesheet_for` reads `profile.options.stylesheet`
(`gem:<gem>/<path>`); PDFA's profile resolves through the pipeline
(`source: metanorma-taste`, `file: data/pdfa/pdfa.xsl`) → "profile pdfa-pdf
declares no stylesheet option". The resolved `PdfProfile#path` is what should
be used.

**B9. `EditionEnvelope` composes the publication PDF by DOM surgery** (Moxml:
drop `<preface>`, rewrite `<bibdata>`, one clause per part/leaf, qualify every
id by leaf) instead of through the Metanorma document model; it carries no
table of contents and, for a flat collection, groups leaves under
`"Part #{ancestors}"`. Also the only PDF shape offered is one PDF for the whole
edition; PDFA declares `single-publication` (`{root}.pdf`) today but may want
per-document PDFs.

## C. Data-loss defects on the compile path (blockers)

**C1. The ceradoc AsciiDoc round trip is lossy on PDFA documents.**
`MetanormaCompileDocuments#compile_source` compiles any source that carries
`include::` from `Ceradoc.serialize(resolved, to: :asciidoc)` — 9 of the 11
`mn-samples-pdfa` documents and both `spec-pdf-core` documents. Measured:

| document | original → serialized |
|---|---|
| `an-pdf20-003` | 5 tables → **1** after the full Metanorma compile (0 errors reported); `[cols="1,1,3"]` dropped on the rest |
| `an-hdr-faq` | `.Foreword` block title dropped — "Foreword" absent from the compiled HTML |
| all | bibliography anchor `* [[[id,1]]],` loses its `,`; `span:uri[U]` → `span:uri[U[U]]`; bare URLs → `U[U]` |
| all | 22–205 injected `[[…]]` anchors per document; every Metanorma section id replaced by a ceradoc slug id (`_scope`, `_notes_on_metadata_locations_document_level_metadata`) — inbound deep links and the graph's clause identities shift |

Minimal repros and the real-document evidence: ceradoc/ceradoc-ruby#727
(ceradoc 3.0.43 and 3.0.39 identical).

**C2. `metanorma-document collection plan` crashes** with `uninitialized
constant Metanorma::Utils` on the fallback-content path (no payloads) —
metanorma/metanorma#2062. Does not affect `build --compile`.

## D. Pipeline and CI state around a migration

- **D1.** `site.yml` on `main` runs `bundle exec metanorma collection build`
  (PR #200). That subcommand exists only in the open metanorma-cli#580;
  released metanorma-cli 1.19.10 routes `collection` to the legacy manifest
  command ("cannot load collection manifest …"). The working command today is
  `bundle exec metanorma-document collection build` (metanorma gem `exe/`).
- **D2.** `mn-samples-pdfa/sources/an-hdr-faq/document.adoc` fails the build
  gate on metanorma 3.6.17 (STANDOC_13: `<<https://…>>` inside term
  definitions ×2). The ceradoc path compiles the same document with **0
  errors** because the rewrite hides the construct — MXG's compile path would
  mask authoring errors the production path reports.
- **D3.** The compile budget is unchanged (MXG adds a ceradoc parse and an
  AsciiDoc serialization of the PDF Reference before the same Metanorma
  compile); metanorma#2058 / #2059 / metanorma-pdfa#201 remain the
  performance lane.

## E. Code-quality notes (owner rules) in the MXG collection code

- `respond_to?` as a type check: `collection_graph.rb:265`,
  `collection_action.rb:117`, `metanorma_collection_pdf.rb:75`,
  `metanorma_compile_documents.rb:89`, `ceradoc_incorporate.rb:63`,
  `graph_expander.rb:174,269`.
- Regex over content: `collection_action.rb:114`
  (`xml[/\bflavor="([^"]+)"/, 1]` to pick the model class),
  `collection_graph.rb:89` (`Part\s+…` on an identifier — pubid's job),
  `metanorma_document_preprocessor.rb:59` (`gsub` on header lines). In the
  metanorma gem: `SourceCompiler::XML_FLAVOR` / `REFERENCE`, and
  `Builder#navigation_numbering` regex over rendered HTML.
- Hand-rolled XML composition instead of the document model (B9).
- Hardcoded flavor requires (B7).
- No specs: next-graph has no `spec/` and no rspec in its Gemfile; the four
  collection actions and `EditionEnvelope` are untested.
- Clean: no `require_relative` in `lib/`, no hand-rolled `to_h`/`from_h`, no
  `send` to privates or `instance_variable_set`.

## What has to change, and where

next-graph:

1. **Flat collections**: `collection-graph` without parts (optional port);
   documents attach as `document` kind nodes under the publication; no
   `part`/`section` id segments or slug-derived numbers; a root record only
   when one exists.
2. **Whole-document payloads** for `document` leaves (`root.sections` only for
   true section/annex leaves), or make the payload grain an arg.
3. **Aliases into identity**: `aliases:` from the declarations (and the
   document header's identifiers) become node identity aliases, so
   `ISO 32000-2` resolves across documents.
4. **Nav as structured args** of the site method (groups with priority,
   document order, `where` on header attributes) and a builder that consumes
   it — `4-pdfa-site/DESIGN.md` C1/B; scalar-only `ProcessorMethodArgument`
   needs `type: object` validation.
5. **Flavor from the configuration**: load the taste named by the profile
   (`metanorma-taste` / `source: flavor`), drop the iho/iso/bipm requires;
   add `metanorma-pdfa`, `metanorma-ribose`, `metanorma-plugin-plantuml`,
   `metanorma-plugin-datastruct` for the PDFA sample; use the resolved
   `PdfProfile#path` for the XSL.
6. **Compile from the original source** whenever the includes stay inside the
   document tree (Asciidoctor resolves them, as `SourceCompiler` does); use
   the ceradoc serialization only for cross-directory includes (the PDF
   Reference's `../pdf-core-art/ebnf/*.plantuml`), only after ceradoc#727, and
   behind a parse → serialize → parse fidelity gate.
7. **Model-level publication composition** for `collection-pdf` (document
   model, TOC), or per-document PDFs for flat collections.
8. **Specs** for `collection-graph`, `compile-documents`, `collection-site`,
   `collection-pdf`.

ceradoc: #727 (blocks 6). metanorma: #2062; nav support in
`SiteModel::Builder` if the nav argument lands in the pipeline rather than in
MXG.

PDFA side (`metanorma-pdfa`, `4-pdfa-site/`, `mn-samples-pdfa`): keep
`rendering.yml` unchanged as the rendering configuration; fix
`4-pdfa-site/input.yml` (drop the `role: spine/members` attributes, drop
`bpg-vdp-designer`, add `source_root`, keep `aliases` only on the PDF
Reference); author a collection Relaton record only if MXG still requires one;
fix the `an-hdr-faq` term-reference error (D2); decide per-document vs
whole-publication PDF.

## Recommendation

Keep the PDFA site on the production path
(`metanorma-document collection build --config rendering.yml --compile`, which
compiles the original sources) and treat MXG as the target once items 1–6
land. Migrate when `4-pdfa-site/{processes,output}.yml` builds `_site/`,
`_site-static/` and `build/pdf` from MXG **and** a parity check against the
production output shows the same routes, the same anchors, and the same
tables/figures/forewords per document. The design decision to settle first is
1 + 4: whether MXG adopts a flat `document` kind with nav-as-args, since both
conflict with the S-4 spine as implemented.

## Filed

The repository is `metanorma/mxg` (public, initial commit 2026-12-28, code
identical to this workspace's `lib/`, `processors.yml`, `README.md`,
`SPEC.md`; the sample directories are not in it — #11). Tracking issue:
**metanorma/mxg#12** (PDFA acceptance case), with

| item | issue |
|---|---|
| 1 flat collections (optional `parts`, `document` kind) | metanorma/mxg#1 |
| clause nodes for term definitions / number = first word (B4) | metanorma/mxg#2 |
| 2 whole-document payloads (B3) | metanorma/mxg#3 |
| 4 nav as structured args (B5) | metanorma/mxg#4 |
| 3 aliases into identity (B6) | metanorma/mxg#5 |
| 5 flavors and profiles from the configuration (B7, B8) | metanorma/mxg#6 |
| 6 compile originals for in-tree includes + fidelity gate (C1) | metanorma/mxg#7 (blocked by ceradoc/ceradoc-ruby#727) |
| 7 edition envelope through the model, per-document PDFs (B9) | metanorma/mxg#8 |
| 8 specs and CI | metanorma/mxg#9 |
| code quality (E) | metanorma/mxg#10 |
| samples not in the repository | metanorma/mxg#11 |

Dependencies outside mxg: ceradoc/ceradoc-ruby#727 (round-trip loss),
metanorma/metanorma#2062 (`collection plan` crash),
metanorma/metanorma-cli#580 (`metanorma collection` routing, needed by the
PDFA `site.yml` on `main`).
