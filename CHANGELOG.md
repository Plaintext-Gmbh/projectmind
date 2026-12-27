# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.14.3] — 2026-12-27

### Security

- **katex raised to 0.18.10** via a pnpm override (`^0.18.2`), because mermaid still pulls an older line with an open advisory. Formulas in Mermaid diagrams checked in the browser.

### Changed

- Weekly patch run: `cargo update` and `pnpm update` within the declared ranges (#269).

## [0.14.2] — 2026-12-22

### Security

- **Dev-only dependency alerts:** `vitest` / `@vitest/ui` 4.1.11 → 4.1.12 (`@vitest/mocker`, alerts #70/#76). `minimatch` 10.2.6 → 11.0.8 via a pnpm override (alert #93). eslint 10.14 and typescript-eslint 8.72 still declare `minimatch ^10`, so no upstream bump closes it. eslint runs clean on 11.

### Changed

- **CI: `scripts/ci.sh check` now fails on mismatched Tauri versions.** The new `ci.sh tauri-versions` compares the resolved versions in `Cargo.lock` and `app/pnpm-lock.yaml`: `tauri` ↔ `@tauri-apps/api`, `tauri-plugin-X` ↔ `@tauri-apps/plugin-X`. It fails unless major/minor match, which is the rule `tauri build` enforces. The PR CI runs no `tauri build`, so the 0.14.0 mismatch (crate 2.14.1, NPM 2.13.1) only surfaced in the tag run. This check reports it in the PR.

## [0.14.1] — 2026-11-12

### Fixed

- **Release build: `@tauri-apps/plugin-updater` raised to 2.14.1 to match the Rust crate.** `tauri build` refuses mismatched major/minor versions between an NPM plugin package and its crate; 0.14.0 had only raised the crate (for the `zip` security fix), so its desktop bundles failed to build and 0.14.0 was never published. 0.14.1 is the first release carrying the 0.14.0 changes below.

## [0.14.0] — 2026-11-12 (tagged, not published)

### Security

- **rustls 0.23.45 → 0.23.46** (Dependabot alerts #71–#74, one medium) and **`zip` 4.6.1 → 9.5.1** via `tauri-plugin-updater` 2.13.1 → 2.14.1 (alerts #90–#92: critical parser differential, high unbounded symlink targets, medium AES HMAC bypass — `zip` is only used to unpack update archives). `happy-dom` 20 → 21 (dev, security advisory).

### Fixed

- **macOS CI: the protocol tests no longer start an empty placeholder instead of the MCP server.** `ensure_sidecar_placeholder` stages an empty `app/src-tauri/binaries/projectmind-mcp-<triple>` for `tauri-build`, which copies `externalBin` sidecars into `target/<profile>/` — straight over the `target/debug/projectmind-mcp` the tests spawn via `CARGO_BIN_EXE_projectmind-mcp`. Whenever the app's build script ran in the same cargo invocation (e.g. after a dependency bump) the server was a 0-byte file, `execvp` ran it through `/bin/sh`, and all protocol tests reported «Server hat stdout geschlossen … exit status: 0». This was the unexplained intermittent failure from August. `scripts/ci.sh test` now tests the workspace without `projectmind-app` first and the app crate alone afterwards; the test harness refuses an empty server binary with the cause instead of 34 follow-up failures.
- The Dependabot npm lockfile lost the `overrides` block (`uuid ^14.0.0`), which made every frozen install fail with `ERR_PNPM_LOCKFILE_CONFIG_MISMATCH`; restored.

### Added

- **`module_cycles` — dependency cycles between modules, and the cheapest edge that actually breaks each one.** `module_chord` draws how strongly modules are coupled but never says whether that coupling is *circular*, and a cycle is the one coupling defect that cannot be lived with: the modules in it cannot be released, tested or reasoned about on their own. A tool that stops at "you have a cycle" is a tool nobody acts on, so the new `projectmind_core::module_cycles` answers the question a reader actually has — **what do I change?** Per cycle it reports the mutually reachable modules, the **shortest round trip** (`["a", "b", "c", "a"]`, so the loop can be seen instead of inferred from a set), every edge inside it with the number of class references behind it, and the **cuts**: single edges whose removal genuinely breaks the component, cheapest first, each carrying the exact class references that would have to move. That last list is the work order. Cuts are verified rather than guessed — every candidate edge is removed and the component recomputed, so an edge that leaves the ring intact is never offered, and a component built from several independent cycles honestly reports *no* single-edge cut instead of suggesting a change that would not fix anything. Strongly connected components are computed by mutual reachability rather than Tarjan: `n` is the number of modules, which a human maintains in dozens, and in exchange the cut evaluation (which recomputes components on subgraphs repeatedly) stays ten obvious lines. Exposed as the **`module_cycles` MCP tool**, which reads the engine's aggregated relations rather than a single plugin — a cycle that only becomes visible through a second framework plugin is still a cycle. 8 core tests cover acyclic graphs, two- and three-module rings, the shortest round trip, cut verification (a redundant edge that does not break the ring must not be offered), cut ordering with its references, independent rings, and that `Annotated` relations create no cycles.

### Changed

- **Rust 1.99: workspace MSRV moves from 1.85 to 1.95.** Rust 1.99 deprecates `AtomicU64::fetch_update` in favour of `try_update` (same signature, same semantics), and CI builds with `-D warnings`, so the statefile sequence counter in `state.rs` now calls `try_update` — which only exists since 1.95. The 1.85 floor was not being met anyway: the locked dependency graph already needs 1.90 (`tauri` 2.12, `tree-sitter-language`), and `rust-toolchain.toml` tracks stable. The same toolchain's new `clippy::assert_is_empty` lint turned 29 test assertions of the form `assert!(x.is_empty())` into errors; they now use `assert_eq!` / `assert_ne!` against an empty value so a failure prints what was actually there. No behaviour change.

## [0.12.1] — 2026-08-29

### Fixed

- **Walkthrough `diff` steps written to the published schema no longer fail to parse.** `walkthrough_step_schema` advertises the base ref of a `kind: "diff"` step as `ref`, but `WalkthroughTarget::Diff` only accepted `reference` (the Rust name — `ref` is a keyword), so a schema-conform `walkthrough_start` call answered `missing field \`reference\``. The field now carries `#[serde(alias = "ref")]`: both spellings deserialise, serialisation is unchanged (`reference`, which the GUI types read). Regression test in `crates/core/src/walkthrough.rs`. Salvaged from the May branch `feature/tour-diff-line-anchors`.
- **`pm:file:/path#L10-L20` links and `anchor`s now land on the lines in plain-text files.** `WalkthroughView` has documented the `#L10-L20` suffix on `pm:file:` narration links for months, and `FileView` accepted an `anchor` — but for anything that was not markdown the viewer rendered a bare `<pre>` and dropped the anchor on the floor. Plain text / source files are now rendered as numbered, addressable rows (`id="L<n>"`, non-selectable line number in the gutter, same idea as the walkthrough source pane); an anchor of the form `L12`, `12`, `L10-L20`, `10-20`, `line-12` or `lines-10-20` scrolls the first line into view, pulses it and highlights the whole range while dimming the rest. Heading-slug anchors for markdown behave exactly as before. Salvaged from the same May branch.

## [0.12.0] — 2026-08-28

_This section also covers everything shipped in the v0.9.0, v0.10.0 and v0.11.0 tags (May–July 2026), whose entries stayed under Unreleased when those releases were cut._

### Added

- **Code↔Doc bridge, external half — Confluence / Jira / issue references in the class viewer (#65).** Closes the last open concept of #65 (the in-repo half shipped as `docs_for_class` in #219). New `projectmind_core::code_links` runs one regex sweep over the open class's source file and classifies what it points at: **Confluence** pages (`/wiki/`, `/confluence/`, `/display/`, Atlassian hosts), **Jira** tickets (bare keys like `PAY-1234` and `/browse/` URLs), **issue-tracker** items (GitHub / GitLab issues and pull / merge requests) and plain **documentation URLs**. Tracker URLs are unambiguous and count anywhere — string literals included; plain URLs and ticket keys count only on comment lines (`//`, `/* */`, `///`, `#`, `<!-- -->`, and the trailing-comment part of a code line), because URLs in code are endpoints and XML namespaces, not docs. A deny-list drops the licence / schema / localhost hosts that live in every file header, and ticket look-alikes (`UTF-8`, `SHA-256`, `ISO-8859`, `CVE-2024-…`, …). New optional `[docs.external]` section in `.projectmind/config.toml`: `jira_base` turns bare keys into clickable URLs, `jira_projects` pins the accepted prefixes (and then matches them in string literals too); the same discovery order and unknown-key warnings as the persistence config. Results are deduplicated per (kind, label) with a count, ordered by first occurrence, and carry the source line, a capped context line and an `in_class` flag. Exposed three ways like every read: the **`code_links` MCP tool**, a Tauri command and the browser-host route `GET /api/code_links`. The class viewer gains a **References** section under Docs, grouped Confluence / Jira / Issues / Links: a row opens the URL in the system browser (or, for a bare key without `jira_base`, jumps to the line), the `:line` button always jumps to the source. 5 locales. 11 core tests cover classification, comment detection (block comments spanning lines, trailing comments), the deny-lists, the allow-list, `jira_base` URL building, trimming of trailing punctuation, dedupe counting and the file wrapper; 2 persistence tests cover the new config section. The hover live-preview through a Confluence MCP bridge from the original sketch is deliberately not built — it needs an authenticated bridge server nobody has asked for; the sketch records the status.

- **draw.io export + in-app editing — the C4 model becomes a hand-editable diagram (#142, layer 3 "visual review surface").** Closes the last open item of the C4 track. A new `export_c4_drawio` MCP tool (mirrored as a Tauri command, a browser-host `POST /api/export_c4_drawio` route and an **Export draw.io** button in the `c4-model` view) writes `docs/architecture.drawio` from the **editable** model (`docs/architecture.dsl` when present — so hand-added actors, external systems and rewritten descriptions are drawn — else the generated model). Page 1 is the container view (persons, one `SystemScopeBoundary` per software system, containers, cross-container relationships); every container that owns components gets its own component page. The file uses draw.io's built-in **C4 shape library** (`mxgraph.c4.*` with `c4Name` / `c4Type` / `c4Description` placeholders), so it looks and edits exactly like a diagram drawn with the diagrams.net C4 palette. The key design point is **identity metadata**: every generated cell carries `pmId` (the DSL id) and `pmKind` (person / system / container / component / boundary / relationship) in its metadata, which makes re-exporting a **layout-preserving merge** — `merge_c4_drawio` keeps every existing cell byte-for-byte (manual layout, colours, annotations survive), adds only the elements the diagram is missing in a row *below* the existing drawing, appends whole pages for containers that gained components, and never deletes anything (prune by editing the model). Legacy compressed `.drawio` pages (`base64(deflate(urlencode(xml)))`) are decompressed on read; output is always plain XML so it diffs in Git. **Editing:** the `.drawio` viewer gained an **Edit** toggle that swaps the bare canvas for the full embedded diagrams.net editor (`embed=1&proto=json`, Save / Exit buttons); its Save hands the XML back and the host writes it through `core::c4_drawio::save_drawio`, which enforces the repo boundary (canonicalised, symlink-safe), the `.drawio` extension, a 20 MB cap and a draw.io root element, and writes atomically. Exit re-reads the file from disk so the viewer always shows what is saved. The embed protocol helpers live in a pure, unit-tested `app/src/lib/drawioEmbed.ts`; the Rust module ships 14 tests (rendering, escaping, page structure, merge idempotency, layout preservation, legacy decompression, save guards, on-disk create→merge). The privacy characteristics are unchanged: the XML crosses into the embed.diagrams.net iframe in view mode already; editing adds no new data flow. New deps `flate2` + `base64` were already in the tree transitively.
- **C4 tooling evaluation concluded (#142).** `docs/sketches/c4-visual-documentation-tooling.md` now opens with the verdict per candidate: Structurizr-DSL subset (adopted, Rust-native), Mermaid C4 (adopted for generated views), draw.io (adopted for viewing, editing and export), **LikeC4 — evaluated, not adopted** (it would add a Node toolchain and a second model format for capabilities the Rust-native round-trip already covers; revisit only if a multi-repo model or LikeC4's view DSL becomes a requirement), D2 / PlantUML (not adopted), SaaS modellers (deferred).

- **C4 component view — zoom into one container (V6.4, #142).** The C4 model / container views zoom *out* (systems → containers); this new **`c4-component`** diagram zooms *in* to C4 level 3: pick ONE container (module) from a dropdown in the diagram toolbar and see that module's classes as C4 **components** with their relations. The key trick is that it needs **no new backend data** — it reuses the existing `bean_graph_data` payload (nodes carry `module` + `stereotype`, edges carry `kind`), so the whole feature is frontend-heavy with a minimal Rust touch. A pure, unit-tested `app/src/lib/diagrams/c4Component.ts` holds the mapping: `moduleList(data)` builds the picker rows (one per module, sorted densest-first by class count) and `c4ComponentMermaid(data, moduleId)` builds the Mermaid `C4Component` text for one module — each in-module class becomes a `Component(id, "Name", "stereotype")` inside a `Container_Boundary`, intra-module edges become `Rel(a, b, "kind")`, and cross-module edges collapse the target's module to a single `Container_Ext(mod, "mod")` boundary + a deduped `Rel(comp, mod, "uses")`. A dense module is capped to its **top 15 classes by in-module fan-in** (`DEFAULT_COMPONENT_CAP`) for legibility — the classes everyone else depends on survive the cut, and the dropped tail is counted and surfaced as a **"+N more"** toolbar hint rather than silently dropped; the cap is documented and the whole render is deterministic. Ids/labels are escaped exactly like the Rust `c4_dsl` renderer (`escapeId`/`c4Label`). `DiagramView.svelte` fetches `beanGraphData()` **once**, caches it across picker switches (flipping the dropdown re-renders from cache, no re-fetch), defaults to the densest module, and feeds the text through the shared Mermaid renderer just like `c4-container`; the cache drops when the open repo changes. The Rust side is deliberately minimal: `c4-component` is registered in `available_diagrams` and allowed through the `view_diagram` guard (with the schema enum + test extended), but — being **live-only** like `bean-graph-live` / `timeline-river` — it has **no `show_diagram` arm**; the frontend renders it. A "C4 component" tile joins the **Structure** diagram group; i18n (kind label + description + picker label + "+N more" hint + empty state) in all five locales. Sixteenth diagram kind.
- **C4 semantic merge — the editable model round-trips code changes without losing your edits (V6.3, #142).** The editable C4 model (`docs/architecture.dsl`) was written **once** and never re-touched, so when the code grew new modules / classes / relations the architect had to delete the file and regenerate — throwing away every hand edit (rewritten descriptions, external systems, actors, custom relationships, comments). This closes that round-trip gap with an **additive semantic merge**. A new pure `projectmind_core::c4_dsl::merge_c4_dsl(existing, repo, framework) -> MergeResult` parses the existing (possibly hand-edited) DSL, diffs it against the structure the current code implies **by DSL `id`** (stable module-prefixed ids from #223/#224), and folds in **only what is missing**: new `container`s (modules), new `component`s (top classes), new cross-module `relationship`s. It is **strictly non-destructive** — nothing already in the file is deleted or changed. **Preservation approach: text-insertion, not re-emission.** The chosen path keeps `existing_text` as the spine and splices new lines in at the correct brace depth (a new component before its container's closing `}`, a new container before the `softwareSystem`'s `}`, a new relationship after the last one in the `model` block), so every existing byte — user-rewritten descriptions, hand-added external `softwareSystem`s / `person` actors / custom relationships, and **all comments** — survives **byte-for-byte**. Re-emitting the parsed union was rejected because `parse_c4_dsl` is a tolerant subset parser that drops comments, unknown Structurizr constructs and formatting, so it would silently normalise away exactly the hand-authored context #142 is about preserving. The one structural rewrite is reopening a single-line `container "x" "y"` into a `{ … }` block to receive its first component (id/name/description and any trailing comment kept). Elements the code no longer has are **kept** (the architect prunes manually). The merge is **idempotent** (merging twice adds nothing) and a byte-identical no-op when the model already covers the code. A file-level `merge_c4_model` scaffolds fresh when the `.dsl` is absent, else merges in place and only writes when something changed. Exposed as a new **`merge_c4_model`** MCP tool (no args; returns `{ path, created, added_containers, added_components, added_relationships }`), a Tauri command, a browser-host `POST /api/merge_c4_model` route and an `api.ts` `mergeC4Model()` wrapper — all calling the one core function. The `c4-model` view gains an **Update model** toolbar button (shown once the model exists) that merges, re-renders and toasts `{n} Container, {m} Components, {k} Relationen ergänzt` (or "already up to date" when nothing changed); i18n in all five locales. Brings the tool count to **42**.
- **C4 component level — the editable model now reaches C4 level 3 (V6.2, #142 follow-up).** Building on the editable C4 model, `generate_c4_dsl` now emits, inside every `container` block, the module's **top-3 most important classes** as `component` entries — so the scaffolded `docs/architecture.dsl` carries the component level and an architect can see, edit, and extend it. Importance is each class's **fan-in** (how many *distinct* other classes reference it through the framework relations graph — exactly the `deps` signal `risk::compute` weights, but computed directly here because `risk::compute` additionally needs a live git repo and a coverage report and is far too heavy for pure DSL generation). Ties — including the common all-zero case for a repo with no relations — break by **stereotype priority** (`rest-controller` > `controller` > `service` > `repository` > `configuration` > `component` > other), then class name, so the output stays fully deterministic and sorted; component ids are module-prefixed (`<mod>_<Class>`) to stay collision-free across modules. The cap of **3 per container** (`COMPONENTS_PER_CONTAINER`) is deliberate — at ~19 modules a denser view is unreadable, and the model is editable, so more `component` lines can be added by hand and are never overwritten. `c4_model_to_mermaid` renders a container that owns components as a Mermaid-C4 `Container_Boundary(id, "label") { Component(...) … }` nesting (still native `C4Container` syntax the existing frontend renderer draws unchanged); a container with no components stays a plain `Container(...)` line, and cross-module `Rel(...)` edges remain at module level. Pure `projectmind_core::c4_dsl` change only — no new layers, no UI change.
- **Editable C4 model — round-trip architecture, JVM-free (V6, #142, layer 2/3).** The generated `c4-container` diagram is derived fresh from repo data on every render, so an architect can't change it. This closes that loop with an *editable* model that ProjectMind never overwrites. A new pure `projectmind_core::c4_dsl` module generates a **Structurizr-DSL subset** (`generate_c4_dsl`) from the same data as `render_c4_container` (modules → containers, cross-module framework relations → relationships, a `developer` person on the busiest module — deterministic/sorted), parses it back with a tolerant, line-based, never-panicking parser (`parse_c4_dsl`: `person` / `softwareSystem` / `container` / `component` / `a -> b "desc"`, nested `{}` blocks, `#`/`//` comments and unknown lines ignored), and renders the parsed model as Mermaid `C4Container` text byte-for-byte matching the existing `c4-container` output (`c4_model_to_mermaid`), so the frontend's Mermaid renderer draws it unchanged. **`scaffold_c4_model`** writes the DSL to `docs/architecture.dsl` **once** — if the file exists it is left completely untouched (`created:false`), so after the first scaffold the file is the user's, versioned in Git; there is deliberately no semantic merge (a follow-up). Exposed across the standard four surfaces (MCP tool, Tauri command, browser-host `POST /api/scaffold_c4_model`, `api.ts` `scaffoldC4Model()`), all calling one core function. A new **`c4-model`** diagram kind renders the (possibly hand-edited) `.dsl`; when the file is absent the handler returns a `C4_MODEL_ABSENT` sentinel and the frontend shows a "Scaffold C4 model" empty state that writes the file and re-renders. i18n in all five locales. Round-trip without a JVM or the Structurizr CLI. Brings the tool count to **41** and the diagram catalogue to **fifteen** kinds.
- **One-click `▶ Demo` — the app explains the open repo by itself** (V5.3 part 2): a `▶ Demo` button in the top bar (shown whenever a repo is open) and a matching `self_demo` MCP tool now generate a tour *and* start presenting it, no MCP client / client-LLM narration needed. The server ranks the repo like `tour_scaffold`, materialises a template-narrated walkthrough, persists it, and opens it in **present + autoplay** mode — the viewers enter Presenter Mode and the deck advances itself (narration-length timer + OS TTS) with zero further clicks. Any keypress or click hands control back; the demo ends on the last step (no loop), and no view is hijacked outside an explicit demo start. The `TourScaffold → Walkthrough` mapping (`materialize_walkthrough`/`materialize_step`) moved from the MCP layer into pure `projectmind_core::tour_suggest`, and the new `tour_suggest::self_demo` core function is the single path shared by the `self_demo` MCP tool, the Tauri `self_demo` command and the browser-host `POST /api/self_demo` route. `ViewIntent::Walkthrough` grew two backward-compatible serde-default flags, `present` + `autoplay`, that the frontend reads on the next state poll to open the presenter and start the self-running deck. Brings the tool count to **40**.
- **Presenter autoplay — self-running demo** (V5.3 part 1): press **`a`** (or the header **▶ a** button) in presenter mode to start a hands-free demo — steps advance themselves and the TTS narrator reads each one aloud. The cadence is derived from the narration length (no reliable TTS "finished" signal exists across runtimes), clamped to 4–30 s per step; the demo ends on the last step instead of looping. Any user input (arrows, buttons, overlays, scale, exit) hands control straight back. Frontend-only: the pure decisions (toggle, stop, auto-advance, dwell) live in the unit-tested `app/src/lib/presenter.ts` reducer.
- **City time-lapse** (V5 stage 1, #66): a 🎬 player row in the 3D code city — play/pause plus a commit scrubber over the shared ≤ 40-frame commit timeline (1.2 s cadence). Buildings whose file was **first added within the 24-month activity window** rise out of their district (650 ms smoothstep scale-Y tween, instanceMatrix uploads throttled to ~25 fps) at the commit that added them; scrubbing backwards shrinks them away again. Everything older than the window — and untracked files — stands as the **base city** from step 0 (honest current-state semantics: the added/renamed status bit of the cumulative `list_changes_since` diff is the birth signal, so "touched" never masquerades as "created"). Frontend-only: no new endpoint, today's buildings/footprints only — historical sizes are a stage-2 candidate. The pure timeline logic moved from `beanGraphCinematics.ts` into the shared `commitTimeline.ts` (a re-export shim keeps every cinematics call site and its test untouched), and the new pure `cityTimelapse.ts` (born-set, visibility, growth targets, scale stepper) is unit-tested without WebGL.
- **Code↔Doc bridge: `docs_for_class` through all five layers (#65, phase 1 — in-repo docs).** Opening a class now answers "which docs talk about this?": a new pure core scanner (`projectmind_core::doc_mentions`) ranks every repo-internal Markdown file that mentions the class — source-file link (repo-relative path or resolved relative link) > verbatim FQN (`com.foo.BarService`, `doc_graph::DocGraph`) > inline-code name (`` `BarService` ``/`` `BarService.java` ``) > bare name, the latter only for distinctive CamelCase names (≥ 6 chars, ≥ 2 uppercase) so `Engine`/`Main` never produce noise. Exposed as the `docs_for_class` MCP tool (tool #39, `fqn` + `limit` 1..=50), a Tauri command, a browser-host route (`GET /api/docs_for_class`) and a dual-mode `docsForClass()` frontend wrapper. The ClassViewer outline panel grows a quiet "Docs (n)" section (hidden at 0 hits, all five locales) whose entries open the doc in the Markdown renderer. Confluence/Jira sources remain phase 2 of #65.

- **Visualization catalogue V1–V4 (epic #61, PRs #190–#206).** Four waves that grow the diagram set from eight to **fourteen** kinds and make the bean graph a living view.
  - **V1 — Tour-UX quick wins + foundation (#190, #191).** Change-compass overlay on tour steps (#127): changed/unchanged badge relative to the tour's diff plus a dot-trail of visited steps; animated diff focus rail (#126) that walks the highlighted hunks. PR #191 (V1.3/V1.4) is the behaviour-preserving refactor underneath: the SVG diagram renderers extracted into `app/src/lib/diagrams/` and the pan/zoom viewport hoisted into a shared store — the prerequisite for the mini-map and every V2+ feature.
  - **V2 — change maps & stage (#192–#196).** **Mini-map overlay** (#66, PR #192): a Cities-Skylines-style thumbnail of the whole diagram with a draggable viewport rectangle, collapsible to a pill. **`diagram-diff` walkthrough step** (#125, PRs #193 + #195): before/after architecture snapshots inside a tour with a before / after / changed-only toggle; the backend `WalkthroughTarget::DiagramDiff` variant makes the step kind round-trip through MCP. **Folder-map colour-by legends** (#63.1/.2, PR #194): recency swatches (today · this week · >6 months) and author-hue legend with hover. **Timeline river** (#63.4, PR #196): new diagram kind — one band per module over a 24-month time axis, each commit a drop; backed by the new `commit_activity` endpoint through all five layers (core, MCP, Tauri, browser host, frontend).
  - **V3 — interactive bean graph (#197–#199).** **`bean-graph-live`** (V3.1, PR #197): a new, additive diagram kind rendering the bean/injection graph with Cytoscape.js (fcose layout, pan/zoom, stereotype colours) — the Mermaid `bean-graph` stays byte-identical. **Animated since-ref diff overlay** (V3.2, #63.3, PR #198): a "changed since" ref picker pulses changed nodes/edges and fades the untouched rest. **Morph mode** (V3.3, #125, PR #199): a one-shot animated morph of a since-ref change, plus a walkthrough hook so a tour can press play on a bean-graph change.
  - **V4 — living diagrams & 3D (#202–#206).** **Flow mode** (V4.1, PR #202): a simulated request wave BFS-travelling from the controllers towards the repositories along the real relation edges — frontend-only, no new dependency. **Activity-pulse overlay** (V4.2, #66 concept 1c, PR #204): joins the real `commit_activity` data onto the graph so modules with fresh commits visibly beat. **Diff cinematics** (V4.3, #66 concept 2, PR #205): a play/pause + scrubber player that steps the graph diff over the repo's commit timeline — watch the architecture work happen. **`tour_scaffold` MCP tool** (V4.4, #201, PR #203): ranks the modules worth touring (coupling 0.4 + class count 0.3 + 90-day activity 0.3) and returns ready-made step targets + facts bullets; the client LLM writes the narration, or `materialize: true` persists a template-narrated tour for offline/TTS demos. **`code-city`** (V4.6 stage 1, #66, PR #206): the codebase as a 3D city with orbit camera (three.js) — districts are folders via squarified treemap, building height tracks file size/sloc, colour tracks the risk score.
  - **V4.6 stages 2+3 — walking the city (#207, #212).** **First-person walk mode** (PR #207): an Orbit ↔ Walk toggle switches to WASD + pointer-lock navigation at eye level; district plateaus are walkable terraces and buildings are solid obstacles with slide-along-wall, substepped (tunnel-free) collision — pure, tested `cityWalk.ts`. **Tour waypoints** (PR #212): while a walkthrough runs, the city camera auto-flies (1.2 s smoothstep, abortable by user input) to the building of the active step and highlights it; in walk mode a beacon column marks the target instead of hijacking the camera.

- **Hardening & polish wave after the catalogue (PRs #208–#211, #213, #214).** `diagram-diff` advertised in the MCP walkthrough-step schema so clients can author before/after tours (#208). README + changelog synced to the shipped feature set (#209). fr/it/es locales restored to full key parity — 137 keys each — with a new parity guard test (#210). ESLint 9 flat config reinstated with all findings fixed (including a dead `byParent` map and a written-but-never-read `applyingExternal` flag) and `pnpm lint` + `svelte-check` added to CI (#211). Bean-graph-live toolbar regrouped with the cinematics player on its own row, a pulse↔cinematics exclusivity fix and the flow animation throttled to ~25 fps (#213). Code-city shows an explanatory empty state when WebGL is unavailable — checked *before* loading the three.js chunk — and the diagram index is grouped into sections (#214).

- **Cockpit Phase 2.7: `architect_briefing` — daily delta / morning briefing (#163).** The proactive, "what should I worry about?" counterpart to the Risk Atlas: it reports what got **worse** in the repo since you last looked. This is the final phase of the Architect's Cockpit epic (#164) — all seven phases (2.1–2.7) are now implemented.
  - **Session log on every `open_repo`.** Each open appends one line to `.projectmind/state/sessions.jsonl` — a lightweight health snapshot: timestamp, an atlas-snapshot hash, the top-50 scored classes (`fqn`, `file`, `score`, `why`), and the visible pattern-violation count per detector. Written by all three hosts (MCP server, Tauri shell, browser host) through one shared `projectmind_core::session::snapshot_and_log`; **best-effort and never blocks** opening a repo, and **auto-trimmed to the last 90 days** on every write.
  - **`architect_briefing({ since? })` MCP tool.** Diffs the current session against a baseline (`last_session` by default, or `Nd` / an ISO-8601 timestamp / bare Unix seconds) and returns `{ new_hotspots:[{fqn,score_now,score_then,delta,reason}], pattern_drift:[{pattern,file?,count_then,count_now,delta}], risk_delta:{up:[{fqn,delta}],down:[{fqn,delta}]}, session_window:{from,to} }` plus a ready-to-paste **Markdown** summary for chat embedding. Class identity is stable via FQN (falling back to file path). Coverage-driven moves are only surfaced as comparable when tests ran in **both** sessions (`coverage_comparable`), which each snapshot records.
  - **`projectmind briefing` CLI.** A new subcommand of the `projectmind-mcp` binary prints the same briefing as plain text (default), Markdown (`--format markdown`), or JSON (`--format json`) — built for cron jobs and Slack bots. `--repo` picks the target (else the statefile's repo); `--since` sets the baseline; `--no-record` peeks without appending a snapshot. The binary with no subcommand still runs the stdio MCP server unchanged.
  - **Tested with synthetic session histories** (`projectmind_core::session`): a rising score becomes a new hotspot, a brand-new hot class is flagged, a score drop lands in `risk_delta.down` (not hotspots), a new violation is pattern drift, an empty history yields an empty briefing, and the 90-day trim drops stale entries. End-to-end protocol tests confirm `open_repo` writes the log and the briefing diffs it; a CLI test drives the `briefing` subcommand.

- **Cockpit Phase 2.6: Presenter mode + tour recording (#162).** Turns a walk-through into a first-class architecture presentation and a shareable deliverable.
  - **Presenter mode (GUI).** Press **`P`** (or the header *Present* button) while a tour is active to enter a full-screen slide deck: sidebar hidden, larger fonts (scale **1.0 / 1.25 / 1.5**, cycled with `+`/`-`/`0`), and a `3 / 12` step counter. Keyboard: `←`/`→` prev/next, `n` toggles the TTS narrator, `r` overlays the risk-atlas badges for the current class, `p` overlays the pattern-compliance check, `Esc` exits. The `r`/`p` overlays reuse the existing Cockpit 2.4 `risk_atlas` / `pattern_check` data — nothing is re-computed. All keyboard/step/scale decisions live in a pure, unit-tested reducer (`app/src/lib/presenter.ts`); the deck stays in sync with the normal walk-through pointer (and the LLM) both ways.
  - **TTS narrator.** Reads the current step's narration aloud through the OS speech engine — `say` on macOS, `espeak` on Linux (`projectmind_core::tts`, mirrored to a `speak` Tauri command). A missing binary degrades to a silent no-op with a one-line hint rather than an error. In the browser build it uses the Web Speech API on the client device. An MCP client that pre-generates richer narration can hand that text straight to the narrator (documented path — the presenter speaks whatever string it's given).
  - **`projectmind record <tour-id> --output tour.pdf` (CLI).** A new subcommand of the `projectmind-mcp` binary exports the active tour to a self-contained **PDF** (the default deliverable): a cover page plus one structured page per step — title, `file:line`, the highlighted code snippet, narration, and any resolved risk-badge / pattern-violation annotations. Pure Rust (`printpdf`, standard Helvetica so no font is bundled) — **no headless browser, no FFmpeg**. The layout core (`projectmind_core::tour_pdf`) is pure and unit-tested ("N steps → N pages / non-empty PDF"); resolving a tour into printable text (class source, risk scores, pattern checks) happens in the `record` command against the open repo, and degrades to titles + narration without one. The binary with no subcommand still runs the stdio MCP server exactly as before.
  - **MP4 export behind the `record-mp4` cargo feature.** `.mp4` output needs the (heavy, native) FFmpeg dependency, so it is **off by default**: without the feature an `.mp4` output fails with a clear "enable record-mp4 feature" message and the encoder code is `#[cfg]`-ed out entirely, so the default `cargo build` never needs FFmpeg. See the *Presenter mode & tour recording* section of the README.

- **Cockpit Phase 2.5: `walkthrough_query` — semantic tour lookup (#161).** Curated walk-throughs become the AI's *preferred* code-navigation interface, cutting token use ~10-20× versus grepping the repo. A new `walkthrough_query({ question, prefer_tours?, top_k? })` tool embeds the question, cosine-ranks it against every tour step (`title + narration + target fqn`), groups by tour and returns the best tour's steps `{ title, fqn?, file?, lines?, narration, score }` with a `confidence`; below the **0.45** similarity threshold (or with nothing indexed) it answers `fallback: "grep"` so the agent falls back to normal search. Mirrored as a Tauri command and a browser-host route (`GET /api/walkthrough_query`).
  - **Index on `open_repo`.** Tour steps are embedded once and persisted to `.projectmind/cache/tours.idx` (a versioned, `dim`-stamped file that rebuilds transparently on a format/model-dimension mismatch — disposable, like the code-graph cache). `class`-target steps are enriched with their `file`/`lines` from the open repo in the answer.
  - **`Embedder` seam + `embed` feature.** The whole ranking core (`projectmind_core::tour_index`) is pure and written against an `Embedder` trait, so it is deterministically unit-testable with an injected fake embedder — **the default test suite needs no model and no network**. The real local model (`fastembed`, `all-MiniLM-L6-v2`, `rustls` TLS) is compiled in only behind the `embed` cargo feature; without it the MCP server stays slim and every query returns `fallback: "grep"` gracefully. A model that can't load (offline) degrades to the same fallback rather than crashing. See `docs/walkthrough-query.md` (incl. how to author tours that answer well).

- **Cockpit Phase 2.3: Pattern Lens — architecture-drift detection (#159).** A new **Patterns** tab shows a compliance heatmap (rows = patterns, columns = modules, cells = ✓✓ / ⚠ / ✗ with a count); clicking a violation cell drills into a `file:line` list, and clicking an entry jumps to the class in the Code tab.
  - **Five Spring detectors** (`projectmind_core::patterns`): **Repository** (only `@Repository` classes may touch `EntityManager` / `JdbcTemplate` directly — a `@Service` that reaches for persistence primitives is drift), **Layered** (web/controller classes must not reference repositories or entities directly; v1 flags **intra-module only** — cross-module layering needs an inter-module relation pass), **DI-only** (no manual `new XxxService()` inside a `@Component`), **@Tx-boundary** (`@Transactional` belongs on `@Service`, not `@Controller`), and **No-static-state** (Spring components must not own non-final `static` fields). Because the parse model doesn't capture method bodies, the Repository and DI-only detectors additionally scan the class's source text within its line range (constructor calls and direct `EntityManager` invocations only live in the raw source).
  - **`pattern_check` MCP tool** now covers all five detectors (`repository | layered | di_only | tx_on_service | no_static_state`, PascalCase labels also accepted) with an optional `module` scope, returning `{ holds:[{module,count}], violations:[{file,line,message,severity,confidence}], confidence }`. Mirrored as a Tauri command and a browser-host route (`GET /api/pattern_check`) that return the full heatmap (`check_all`) or a single detector.
  - **`.projectmind/patterns.toml`** configures the layer order, per-layer package matchers, and which detectors are disabled (`[patterns] disable = [...]`); a missing file runs every detector with defaults. See `docs/patterns.md`.
  - **Confidence + noise suppression.** Each violation carries a per-hit `confidence` reflecting how clearly it matches the rule (e.g. a typed `EntityManager` field scores higher than a body-scan call; a static `Map<…>` cache higher than a scalar). Violations below `0.6` confidence are hidden from the heatmap. Every detector ships fixture-based tests (clean repo *holds* + drifting repo *violates*), driven through the full Java + Spring parse pipeline.

- **Risk Atlas Phase 2.2: coverage loader + fan-in/out signals (#158).** The Risk Atlas now sees the whole picture — the two remaining Cockpit 2.1 placeholders are live.
  - **Coverage loader.** On `risk_atlas` (and the class detail pane) the core detects and parses the coverage report a test run left behind, in a single working-tree walk (no per-class re-scan): JaCoCo XML (`**/target/site/jacoco/jacoco.xml`, keyed by class FQN), LCOV (`**/lcov.info`, `LH`/`LF` summary with a `DA:` fallback), and Cobertura (`**/cobertura.xml`, `line-rate`) — the last two keyed by source-file path and matched to a class by longest path-suffix. New `projectmind_core::coverage` module.
  - **Fan-in / fan-out.** Derived from the already-parsed framework relations graph (bean-injection + uses edges) via the new `Engine::relations(repo)` — deduplicated per `(from, to)` pair, self-edges ignored — so the signal costs nothing extra on huge repos.
  - **Score formula.** Now blends all four signals: `0.3·z(churn) + 0.3·z(cx) + 0.2·z(1−coverage) + 0.2·z(log(fan_in+1))`, z-normalised per repo. **Graceful degradation:** with no coverage report, `cov` is `null` and the 0.2 coverage weight is redistributed proportionally onto churn/cx/deps rather than silently deadweighting the mix. The `why` hint gained `uncovered` / `central` tags (e.g. `hot+uncovered+central`).
  - **Surface.** `risk_atlas` (MCP + Tauri + browser-host) returns `cov`, `fan_in`, `fan_out` per class plus a top-level coverage-report envelope (format / age / stale). The class detail pane shows the class's line coverage with a `stale (Nd)` badge when the JaCoCo XML mtime is older than 24h.

- **Persistence: SQLite code-graph cache, per-repo `config.toml`, config-driven backend selection (#114, #115, #116).** The `CodeGraphStore` trait finally has implementations: a durable SQLite backend (`rusqlite` with bundled SQLite; WAL + `synchronous = NORMAL`; schema versioned via `PRAGMA user_version` with atomic inline migrations; file at `~/.cache/projectmind/<name>-<hash>.db`) and an in-memory reference backend — both exercised by one shared conformance test suite. A repo opts in via `<repo>/.projectmind/config.toml` (`[persistence.code_graph] backend = "none"|"memory"|"sqlite"`, optional repo-relative `path` override; `[persistence.annotations] backend = "json"`), with `$XDG_CONFIG_HOME/projectmind/defaults.toml` as machine-wide fallback. Both hosts (Tauri shell + browser host) now construct their stores through the new `projectmind_core::persistence::resolve_stores` resolver instead of hard-wiring `JsonAnnotationStore`; `RepoSummary` reports the active `code_graph_backend`. Zero-config behavior is byte-identical to before (JSON annotations, no cache); a malformed config warns and falls back to defaults, an unknown backend name yields an actionable error, and the cache never blocks a repo open. Nothing feeds the cache yet — engine-side write-on-parse/warm-start lands separately. See `docs/persistence.md`.

- **`present_artifact` / `list_artifacts` — AI-generated artifacts render live in the viewer.** A new MCP tool lets an LLM push a self-contained HTML or Markdown document straight into every open viewer (Desktop GUI + browser webapp) without writing it to the user's repo first — think generated dashboards, release notes, tables or diagrams. Content is passed inline (`{ title, format: "html"|"markdown", content, id? }`); an omitted `id` is derived as a stable slug from the title, and re-calling with the same `id` replaces the body in place so the model can iterate/stream. Bodies (capped at ~2 MB, with a clear error above the limit) are persisted to `artifacts/<id>.json` beside the statefile using the same body/pointer split as walk-throughs — only a `{"kind":"artifact","id":…}` pointer rides in the high-traffic `current.json`. `list_artifacts` returns metadata (id, title, format, size, created/updated) without bodies.
  - **Security model.** HTML artifacts render **only** inside an `<iframe sandbox="">` whose injected CSP is `default-src 'none'; img-src data:; style-src 'unsafe-inline' data:; …; form-action 'none'; base-uri 'none'` — AI-authored `<script>` stays inert and never touches the app DOM. The wrapping is factored into a shared `app/src/lib/htmlSandbox.ts` now reused by the existing HTML browser too. Markdown artifacts render through the same `marked` + mermaid pipeline as `.md` files.
  - **Walk-through integration.** A new step target `{ kind: "artifact", id }` lets guided tours embed generated artifacts as steps.
  - **Lifecycle.** Artifacts survive viewer restarts, are cleared when a *different* repo is opened, and are left untouched by `walkthrough_clear`. Served to the browser via `GET /api/current_artifact` / `GET /api/list_artifacts` behind the existing bearer token, and to the Tauri shell via `current_artifact` / `list_artifacts` commands.

### Changed

- **Dependency refresh (August 2026).** Cargo: 253 crate updates across the lockfile via `cargo update`, plus four majors — `git2` 0.20 → **0.21** (`Signature::name/email` and `Commit::summary` now return `Result`; callers treat a non-UTF-8 signature like a missing one), `quick-xml` 0.39 → **0.42** (str-based events; `maven.rs` reads names and text via `as_ref()` / `into_inner()`), `toml` 0.9 → **1.x**, `fastembed` 5 → **6** (behind the optional `embed` feature). The workspace **MSRV moves from 1.80 to 1.85** (toml 1.x needs it; the toolchain file already tracks stable), which also unlocked clippy's `is_none_or` suggestions. Frontend (pnpm): every dependency at its latest — `eslint` 9 → **10**, `eslint-plugin-svelte` 2 → **3** (flat configs are the default; three heuristic rules from its new `recommended` set — `prefer-svelte-reactivity`, `infinite-reactive-loop`, `require-each-key` — are switched off with the rationale in `eslint.config.js`, and the three.js canvas mount carries an inline `no-dom-manipulating` exemption), `prettier-plugin-svelte` 3 → **4**, `vite` 8.2, `svelte` 5.56, `mermaid` 11.17, `@tauri-apps/cli` 2.11, typescript-eslint 8.68, vitest 4.1.11. **TypeScript stays on 5.9** — 7.x is the native-compiler line that the Svelte toolchain does not target yet. `pnpm audit`: 0 findings.

### Security

- **`printpdf` 0.7 → 0.12 — resolves RUSTSEC-2026-0187 (lopdf < 0.42, stack overflow on deeply nested PDF objects, CVSS 7.5).** The tour-PDF exporter (`core::tour_pdf`, `projectmind record`) was ported to printpdf's rewritten op-based API: pages are accumulated as `Vec<Op>` (`StartTextSection` / `SetFont` with the built-in Helvetica / `SetTextCursor` / `ShowText` / `EndTextSection`) and assembled with `PdfDocument::new(title).with_pages(...).save(...)`. Output was verified by extracting the text of a generated tour with pypdf (cover title, summary with a non-ASCII middle dot, step heading, target, location, badge, numbered code lines and narration all present on the expected pages); the existing seven tests, including the page-count check, pass unchanged. `cargo audit` is clean apart from 18 advisory *warnings* for unmaintained transitive crates that all come through the Tauri/GTK Linux stack (`gtk` 0.18 family, `paste`, `proc-macro-error`, `unic-*`, `glib` 0.18) — nothing ProjectMind depends on directly, tracked upstream by Tauri.

## [0.8.1] — 2026-05-17

### Changed

- **CI re-release of 0.8.0.** No code changes — 0.8.0 shipped from a local Mac build with only the macOS bundles attached. 0.8.1 reruns the full release workflow on GitHub Actions so the matching Linux and Windows binaries land alongside the macOS ones in the published release.

## [0.8.0] — 2026-05-17

### Changed

- **Dependency refresh.** `tauri` bumped from 2.10.3 to 2.11.1 (cargo, #147) and `svelte` bumped from 5.55.5 to 5.55.7 (dev-dep, #155). No behaviour changes — both are routine semver-patch updates, picked up so the v0.8.0 build sits on the latest patched runtime. Full workspace + frontend test suite stayed green across the bump.

## [0.7.0] — 2026-05-17

### Added

- **Three new interactive Custom-SVG diagrams.** Available via the diagram sidebar once a repo has at least one parsed module.
  - `architecture-flow` — horizontal Controller / Service / Repository / Entity bands with inter-band flow arrows whose stroke width tracks the underlying relation count. Each band shows a class-chip grid, a stereotype histogram, and a cross-module-edge count. Backed by `crates/core/src/architecture_flow.rs` (classifies every parsed class by stereotype → annotation → name/path hint, fallback to `business`). Replaces the drawio `architecture-layers` as the recommended layered view; the drawio variant stays available for export.
  - `module-chord` — modules as arcs around a circle, cross-module edges as Bezier chords. Arc width tracks class count, chord thickness tracks aggregated relation count; self-edges are folded into the module's metadata rather than drawn. Backed by `crates/core/src/module_chord.rs`.
  - `activity-heatmap` — GitHub-style 7×52 commit-calendar for the last 12 months, with per-day tooltip (top-3 authors), longest streak, max commits / day, and a top-10 author summary. Backed by `crates/core/src/activity_heatmap.rs` using a Hinnant date algorithm so there's no `chrono` / `time` dependency for one date format. Renders a "no git" empty state for non-repo paths. Capped at 20 000 commits visited.
- **Branch & tag compare view** with three sub-tabs (commits / changed files / unified diff). New top-bar action opens a side-by-side picker that streams `git log` / `git diff` output through the existing browser-host and Tauri command surfaces.

### Fixed

- **Doc-graph node click clobbered the diagram view.** Clicking a doc-node used to call `openDoc()` in addition to setting `selectedDocId`, which (a) immediately switched away from the diagram before the just-opened info panel could be read, making the panel's "Open" button look like a no-op, and (b) raced with `applyState()` running off a `state-changed` event that flipped `viewMode` back to `'diagram'` — the impression was that the entire navigation had stopped responding. The eager open is gone; the explicit "Open" button in the info panel is the single user-visible way to navigate into the file from a doc-graph.

## [0.6.0] — 2026-05-15

### Fixed

- **`open_browser_repo` failed inside the macOS `.app` and Linux `.deb` bundles** because `locate_web_dist()` searched `app/dist` next to the running executable — a path that only exists when running from the source tree. The bundles ship `projectmind-mcp` at `/Applications/ProjectMind.app/Contents/MacOS/` (macOS) or `/usr/bin/` (Linux), neither of which has a sibling `app/dist`, so the call bailed out with `set PROJECTMIND_WEB_DIST or run from the ProjectMind repo root` and the browser webapp could not be served. `app/dist` is now compiled into the MCP binary via `include_dir!` and extracted lazily to `<cache_dir>/projectmind/web-dist-<version>/` on first call when no on-disk copy is found. The `PROJECTMIND_WEB_DIST` override and the repo-root auto-detect still take precedence (so `cargo run --bin projectmind-mcp` from the source tree behaves exactly as before — no double-extract). One source of truth for the assets, one binary on disk; the cache copy is reproduced from the embedded payload, not duplicated into the release archives. Pinned by a smoke test that asserts `index.html` is in the embedded directory.
- **`scripts/install.ps1` failed on Windows 10 / Server 2019 installs that hadn't pulled recent updates** because Windows PowerShell 5.1 negotiates TLS 1.0 / 1.1 by default and the GitHub release CDN + REST API both reject those — `Invoke-WebRequest` would die with `Could not create SSL/TLS secure channel` before the first byte was downloaded. The script now forces `[Net.ServicePointManager]::SecurityProtocol` to include TLS 1.2 at the top (no-op on PowerShell 7+, where TLS 1.2+ is already the default). Also: every `Invoke-WebRequest` / `Invoke-RestMethod` now sends an explicit `User-Agent` header (the GitHub REST API rejects anonymous-UA requests with HTTP 403), and a pre-check fails fast with a clear pointer when `tar.exe` is missing (Windows 10 builds before 17063 / April 2018 don't ship it) instead of crashing later on an unhelpful "tar is not recognized".

### Added

- **MCP server publishes routing instructions on `initialize`.** Adds a top-level `instructions` field (MCP 2024-11-05) that explains the two viewers — Desktop GUI and browser webapp via `open_browser_repo` — and how to route user intent: "open in browser" → `open_browser_repo` (with `lan: true` for iPad / phone access); "start a tour" → `walkthrough_start`; "tour in the browser" → `open_browser_repo` first, surface URL, then `walkthrough_start`. All `view_*` / `walkthrough_*` pushes mirror to every running viewer through the shared statefile — there is no per-viewer routing, and the instructions spell that out so the model stops trying to send something "only to the desktop". Tool descriptions for `view_class` / `view_file` / `view_diff` / `view_diagram` / `walkthrough_start` / `open_browser_repo` / `browser_status` / `stop_browser` / `start_gui` were rewritten to use the same trigger vocabulary and to flag the `lan: true` opt-in. Fixes the post-#110 disconnect where `open_browser_repo`'s description still said "binds to 0.0.0.0" while the default had silently flipped to loopback-only — LLMs would skip `lan: true` and surface unreachable `127.0.0.1` URLs to users who wanted to open the link on their iPad. New protocol test pins the `instructions` payload.

- **Build-integrity shield in the header.** New 🛡 button next to the keyboard-help button opens a dialog that reports the running bundle's provenance: version, build type (`release` vs `dev`), git commit, build timestamp, and the SHA-256 prefix of the embedded updater public key. Three states are surfaced visually:
  - **Signed release build** (green) — built by the official CI release pipeline (CI sets `PROJECTMIND_RELEASE_BUILD=1`, `PROJECTMIND_GIT_COMMIT`, `PROJECTMIND_BUILT_AT` at compile time) and the updater pubkey prefix matches the value documented in the source.
  - **Local development build** (amber) — `cargo build` / `pnpm tauri dev` outside the CI matrix. None of the build env vars are set, the auto-updater is effectively a no-op (its endpoint may not match what was checked in).
  - **Forked or custom-key build** (amber) — release flag set but the updater pubkey hash does *not* match the known-official prefix, i.e. someone built the app with a swapped-out updater key.
  Trust note: the dialog reports markers from the bundle itself, so a tampered binary could lie. It's intended for the realistic case of "did I accidentally install a fork" or "am I still on that dev build I built last Tuesday", not as a defence against an attacker who already has the binary. New Tauri command `get_build_integrity` (no args, no repo state, safe to expose), backed by `sha2 = "0.10"` for the pubkey hash.
- **Auto-update via `tauri-plugin-updater`.** The desktop app now checks `releases/latest/download/latest.json` 5 s after launch and every 6 h thereafter, surfaces a non-blocking toast in the lower-right corner ("Update verfügbar: v…"), and on user confirmation downloads + ed25519-verifies + installs the bundle, then relaunches itself. Installer (`scripts/install.sh` / `install.ps1`) keeps working but stops being load-bearing for upgrades. Public key is embedded in `tauri.conf.json`; private key required as the GitHub secret `TAURI_SIGNING_PRIVATE_KEY` (passwordless — set via `gh secret set TAURI_SIGNING_PRIVATE_KEY < ~/.tauri/projectmind-updater.key`). Release workflow signs every updater-eligible bundle (macOS `.app.tar.gz`, Linux `.AppImage`, Windows `.msi`) and assembles `latest.json` in the publish job; if the secret is unset the build still ships, just without auto-update wiring for that release.

- **`start_gui` MCP tool** — explicit "bring the desktop window up" intent for LLMs. The `view_*` tools already auto-launch the GUI on demand (lazy, throttled); `start_gui` exposes the same launcher as a first-class call so an agent can ensure the window is up before a sequence of intents (e.g. before kicking off a walkthrough). Returns whether the GUI was already running or was just launched (with the resolved binary path). Honours `$PROJECTMIND_APP` for an override; on macOS uses `open -a`, on Linux execs the binary directly. Bypasses the `view_*` cooldown since the call is user-initiated.
- **Sidebar-toggle button in the header** — single button left of "Open repo" that hides both the modules and files columns at once for an unobstructed viewer. The two existing per-column rails remain for fine-grained control. `aria-pressed` reflects the collapsed state; visibility persists via the existing `moduleSidebarVisible` / `classSidebarVisible` stores.
- **Interactive LLM-CLI registration in `scripts/install.sh`** — after dropping `projectmind-mcp` on disk the bash installer now detects `claude` and `codex` on `PATH` and offers (one `[Y/n]` prompt per CLI) to wire up the MCP server via the official subcommand (`claude mcp add` / `codex mcp add`). Other MCP-capable CLIs (`gemini`, `cursor`, `windsurf`, `cline`, `opencode`, `aider`, `continue`) are detected and the manual binary path is surfaced. `PM_REGISTER=yes` auto-registers every detected CLI without prompting; `PM_REGISTER=no` skips the prompt and just prints manual hints. The prompt reads from `/dev/tty` so it survives `curl … | sh`.

### Changed

- **Header navigation arrows moved next to the new sidebar toggle.** The `‹ ›` history buttons used to live inside `.brand` on the far left of the toolbar; they now sit immediately left of the sidebar-toggle in the action group, which keeps every toolbar control the user actually clicks (back / forward / collapse / open repo / lang / theme / ?) in one cluster on the right. The brand block on the left is now logo + title + repo crumb only, so it has more room to render long repo paths before clipping.

### Fixed

- **Repo-switcher dropdown silently failed when picking a different recent project.** The switcher reset `repo`, `classes`, `modules` and the selection stores but left `viewMode`, `fileView`, `diffViewRef`, `walkthroughCursor` and `followingMcp` pointing at the previous repo — so the switch loaded the new repo behind an orphaned viewer that still rendered a file/diff/tour from the old one. Reset all five stores back to defaults during `load()` so a switch always lands on the classes tab in a clean state.
- **Viewer pane went blank when the files sidebar was collapsed.** Hitting either the new header sidebar-toggle or the pre-existing per-column `‹` collapse button replaced the entire `<aside class="sidebar"> + resizer + <main class="viewer">` block with just a `pane-rail`, so the actively-shown class / file / PDF / image content disappeared too. Restructured the conditional so the inner `{#if classSidebarVisible}` swaps **only** sidebar+resizer for the rail; the viewer renders unconditionally. Affects every viewMode that uses the layout grid (`classes` / `pdf` / `image` / `file`); `md` and `html` are unaffected since they already render through `files-fullspan`.
- **Welcome screen rendered raw i18n keys** — `welcome.title`, `welcome.tagline`, `welcome.openButton`, `welcome.empty`, `welcome.hint.{browser,tauri}` and the browser-mode token panel keys (`browserMode.banner`, `browserMode.tokenLabel`, `browserMode.tokenSubmit`) were referenced from `App.svelte` but had no entry in any locale file, so the i18n fallback dumped the key string verbatim. Added across `en` / `de` / `fr` / `it` / `es`. Same patch fills several other long-standing gaps surfaced while auditing the welcome view (`diagram.hint`, `drop.overlay`, `files.aria.list`, `files.filter.{all,md.title,html.title}`, `files.package.{label,clear}`, `files.placeholder`, `status.followingMcp{,Title}`, `status.walkthroughTitle`, `layout.both.{show,hide}`).

## [0.3.2] — 2026-05-03

### Added

- **MCP server bundled with the desktop app** — every Tauri release bundle (`.dmg` / `.deb` / `.AppImage` / `.msi`) now ships `projectmind-mcp` next to the GUI binary, so installing or upgrading the desktop app keeps the MCP server in lockstep automatically — no more `cargo install` round-trip, no GUI/MCP version skew. Wired through Tauri 2's `bundle.externalBin`, so the binary is code-signed alongside the app on macOS and lands in the same install dir on every platform; for the macOS universal target we lipo the aarch64 + x86_64 slices into one fat binary because Tauri 2 doesn't auto-combine externalBin entries the way it does the main bundle. After installing, point the LLM client at the in-app path: `/Applications/ProjectMind.app/Contents/MacOS/projectmind-mcp` on macOS, `/usr/bin/projectmind-mcp` on Linux `.deb`, `C:\Program Files\ProjectMind\projectmind-mcp.exe` on Windows. README updated with per-OS guidance and a `claude mcp add` one-liner. (#101)
- **Doc-graph diagram** — new diagram kind alongside bean-graph / package-tree / folder-map / inheritance-tree. Renders the repo's markdown documents as a clickable graph with three layouts (Network / Radial / Orphans), surfaces orphan + dangling-link counts in a side panel, and routes node-clicks to open the source markdown. Only offered when the repo contains at least one markdown file. Backend lives in `crates/core/src/doc_graph.rs` and is exposed via the Tauri command, browser-host route, and MCP tool. (#97)
- **Repo-switcher dropdown in the header** — the repo pill is now a clickable button that opens a menu of every other recent repo. Picking an entry calls `openRepo` and resets filters via the existing welcome-screen path; failed loads drop the entry from the recents list so deleted/moved repos stop showing up. An "Open repo…" action stays at the bottom for the directory picker. (#98)
- **Collapsible modules + files sidebars** — both left columns can now be hidden so the viewer expands. Each panel grows a small `‹` collapse button; when hidden, a 28px rail with `›` takes the column's place to restore. Visibility persists in `localStorage` (`projectmind.layout.{modulesVisible,filesVisible}`). The grid template adapts to either or both sidebars being collapsed; the markdown/HTML "files-fullspan" view shifts left when modules are hidden. (#99)
- **Module filter on the Markdown + HTML indexes** — when a module is selected in the modules sidebar, the markdown and HTML indexes narrow to files (and snippets) whose absolute path lives under that module's root. An active filter renders as a small chip next to the title; clicking it clears the filter. Counts in the title bar and tab badges follow the visible list. (#100)

- **JSON-backed annotation store** — first concrete persistence backend. `crates/core/src/annotations.rs` implements `AnnotationStore` against `.projectmind/annotations.json` inside the repo root: human-readable, diffable, atomic writes (`.tmp` then rename), monotonically growing ids that never recycle. Wired through Tauri commands (`list_annotations` / `add_annotation` / `remove_annotation`) and matching HTTP routes on `browser-host` (`GET /api/list_annotations` plus `POST /api/add_annotation` / `POST /api/remove_annotation`). TypeScript wrappers (`listAnnotations`, `addAnnotation`, `removeAnnotation`) live in `app/src/lib/api.ts`. Eight unit tests cover the round-trip (empty repo / multi-record persistence / file filter / removal / id-monotonicity / atomicity / malformed-input rejection). No UI yet — annotation rendering and creation flows land in follow-up PRs. First step toward closing #59.
- **Walkthrough start surfaces in the background** — when an LLM kicks off a tour via `walkthrough_start` and the user is on a different tab in the app or has the window minimised behind something else, two new signals fire: a dedicated MCP toast (`mcp.toast.walkthrough`) and a `▶ ` prefix on `document.title` so the tab strip / dock badge reflects the change. Title is restored on focus / visibility change. Closes one of the open follow-ups in #67.
- **Walkthrough narration: `[step:N]` anchor sugar** — LLM-authored tours can now write `[step:3]` or `[step:5|the bean graph stop]` inside markdown narration to link to other steps. The shortcut is rewritten to a `pm:step:<N-1>` link before rendering and the existing pm-link click handler routes it through the same `goTo` path manual clicks use. New `pm:step:N` URI scheme is documented alongside `pm:class:`, `pm:file:`, and `pm:diff:`. Shortcut logic lives in `app/src/lib/walkthroughText.ts` with 8 vitest cases. Closes one of the open follow-ups in #67.
- **Inheritance tree diagram** — new diagram kind alongside bean-graph / package-tree / folder-map. Renders every parsed class with declared parents (`extends` / `implements` / Rust trait-impls) as a Mermaid `flowchart TD`: solid arrows for `extends`, dotted arrows for `implements`. Internal classes are grouped per module subgraph; external supertypes (`Object`, `Serializable`, …) land in a synthetic `external supertypes` subgraph so they're visible without polluting module groups. Click any class to drill into its source. Generic argument lists are stripped for readability (`List<String>` → `List`). Same resolution heuristic as the inheritance crumb in #85 (FQN match → same-package match → unique simple-name match). Both `lang-java` and `lang-rust` advertise the new kind via `provided_diagrams()`. Closes #64 concept 4.
- **Author overlay on the folder map** — third colour-by mode (`A`) next to structure (`S`) and recency (`R`). Each leaf is tinted by the author of its most-recent commit; the same author identity always maps to the same hue (djb2 hash of email-or-name → HSL). Folders inherit the author of their most-recent descendant so both git modes stay consistent. The `FileRecency` payload now carries `author_name` + `author_email` and the toggle reuses the cache populated by recency mode — toggling between R and A re-renders without re-fetching.
- **Annotation tooltips show raw arguments** — hovering a method or field row in the class outline (or a cell in the annotated gutter) now shows each annotation with its full call-arg text: `@RequestMapping(value="/users", method=GET)` instead of just `@RequestMapping`. Backed by a wider `AnnotationRef` shape on the `class_outline` response (Tauri / HTTP / MCP all switched from `string[]` to `[{name, raw_args}]`). Chips on the row stay compact (`@Name+N`); the long form lives in the title-attribute tooltip, one annotation per line.
- **Recency heatmap on the folder map** — toolbar gains a colour-by toggle (`S` structure / `R` recency) when the folder-map diagram is active. In recency mode each leaf is tinted by `log10(secs_ago)`: brand-new edits glow hot orange, week-old files stay yellow, year-plus stale code recedes into cool grey-blue. Folders inherit the most-recent timestamp from their subtree. Recency data is fetched on demand and cached per repo. First frontend consumer of the `file_recency` endpoint from #63.
- **`file_recency` data plumbing** — new `git::file_recency(repo_root)` walks commits from HEAD backwards (capped at 10,000 commits / 5,000 distinct files) and returns one entry per touched path with the most recent commit's `sha`, `summary`, and `secs_ago`. Exposed as a new `file_recency` MCP tool, a Tauri command, and a `/api/file_recency` HTTP endpoint, plus a typed `fileRecency()` wrapper in `app/src/lib/api.ts`. Foundation for the four change-map visualisations captured in #63 (recency heatmap, author overlay, diff overlay on bean graph, timeline river).
- **Inheritance crumb above the class header** — a small breadcrumb shows declared parent types (`extends` first, then `implements` / Rust trait-impls). Click any resolved parent to jump to it. Resolution prefers same-package matches over a single global match, and degrades gracefully (unresolved names render as muted text). Backed by a new `Class.super_types: Vec<TypeRef>` on the plugin-API entity, populated by the Java parser (`superclass` / `super_interfaces` / `extends_interfaces` AST nodes) and by the Rust parser's existing `impl Trait for X` handling. The MCP `class_outline` tool, the Tauri command, and the HTTP endpoint all expose `super_types` in their JSON. Third annotated-source step from #64.
- **Method outline pane in the class viewer** — when a class is selected, a collapsible right-hand panel lists its methods and fields with visibility glyphs (`+`/`#`/`-`/`~`), the first annotation, and the source line. Click jumps the source pane to the matching line and flashes it briefly. New `class_outline` Tauri command + `/api/class_outline` HTTP endpoint reuse the same data shape as the existing MCP `class_outline` tool, so what the user sees and what the LLM sees are exactly aligned. Open/closed state persists in `localStorage`. First step toward the "annotated source" / code-level maps captured in #64.
- **Annotated gutter in the class viewer** — a fixed-width column between line numbers and source code surfaces a visibility glyph + the first annotation chip on every method / field declaration line, plus a stereotype chip on the class header. Hover any cell for the full annotation list. Reuses the outline data already loaded — no extra fetches. Toggle (`◧`) in the class header is independent from the outline-panel toggle, both states persist in `localStorage`. Second annotated-source step from #64.

### Changed

- **`scripts/ci.sh` learns `stage-mcp-sidecar [<target>]`** for staging the MCP binary into `app/src-tauri/binaries/<triple>{ext}` ahead of `tauri build`. The existing `app-build` step calls it automatically, so the release CI workflow picks up the new sidecar without any workflow edit. `cmd_check` and `cmd_test` ensure an empty placeholder exists at the host-triple path so tauri-build's externalBin validation doesn't fail clippy/test runs that don't need the real binary.

### Fixed

- **Header nav buttons could disappear on narrow windows** — the `.brand` block on the left had no `min-width: 0`, so a long repo path refused to shrink and pushed the right-side `<nav>` (Files / Diagrams / Open repo / theme) off-screen. Brand block now `flex: 1 1 auto; min-width: 0; overflow: hidden` so it clips its inner crumb instead, and `nav` gets `flex-shrink: 0; flex-wrap: wrap` so it stays visible (and wraps onto a second row at extreme widths) instead of vanishing.
- **Missing `status.*` and `nav.*` i18n keys surfaced as raw key strings** in the header status badge ("status.repoCount") and a few tooltips. Added: `status.repoCount`, `status.files.{one,other}`, `status.modules.{one,other}`, `status.noRepo`, `status.loading`, `nav.followingMcp.title`, `nav.token`, `nav.langToggle`, `nav.themeToggle.{toLight,toDark}` in EN + DE. Other locales fall through to EN via the existing dictionary fallback.
- `maven::tests` flake under parallel execution — the per-test temp directory used a nanosecond-precision suffix that occasionally collided when cargo's parallel test runner landed two calls in the same nanosecond. Switched to a process-wide atomic counter (same pattern the engine tests already use).

## [0.3.1] — 2026-05-02

### Added

- **Tab registry as a plugin contract** — `TabContribution` + `provided_tabs()` on `LanguagePlugin` / `FrameworkPlugin`; `Engine::available_tabs(repo)` aggregates core tabs (`files`, `diagrams`) with plugin contributions; `App.svelte` renders nav buttons dynamically from `RepoSummary.tabs`. Future plugins (e.g. a `framework-junit` "Tests" tab) can drop in a top-level entry without touching frontend code — the prerequisite for Phase 2's dynamic plugin loading.

### Changed

- **Roadmap and backlog moved from `docs/plan/` and `TODO.md` to GitHub Issues / Discussions.** `docs/plan/03-architecture.md` is now `docs/architecture.md` (living reference). Vision, persistence, visualisation catalogue, and walkthrough follow-ups are tracked as Issues; vision discussion lives on GitHub Discussions. README and CONTRIBUTING updated to point at the new locations.

### Fixed

- Release workflow now installs concrete Rust targets for the macOS
  universal desktop build while keeping Tauri's
  `universal-apple-darwin` build target.
- Linux desktop archives package `.deb`, `.rpm`, and `.AppImage`
  outputs reliably.
- Windows desktop builds reference the checked-in `.ico` icon.
- MCP release artifacts no longer include unsupported macOS x86_64
  builds.

## [0.3.0] — 2026-05-02

The first release that bundles the Phase-1 UI work that had been sitting
on an unmerged local branch — folder maps, drag-and-drop, walkthrough
sync, lazy-load perf — plus the Phase-2 draw.io embed and the multi-
language i18n that went in via Codex.

### Added

- **LAN browser host** (`crates/browser-host/`) — optional
  `open_browser_repo` / `browser_status` / `stop_browser` MCP tools spin
  up a token-protected HTTP server that serves the SPA from any LAN-
  reachable client. Self-contained crate; not wired into the desktop
  shell.
- **Folder-map diagram** — third diagram kind alongside bean-graph and
  package-tree, with hierarchy / solar / top-down layouts.
- **PDF + image files in the module sidebar** — module sidebar +
  class-list aggregate non-source files; click jumps straight to a
  PDF viewer with shift+wheel zoom + pan, or an image viewer.
- **Walkthrough sync** — bidirectional MCP↔GUI sync of walkthrough
  cursor, per-view zoom, and code-link interception inside the tour.
- **Plugin-contributed diagram registry** — the Diagrams tab now lists
  whatever the active framework / language plugins contributed.
- **Drag-and-drop** — drop any file in the Tauri shell to open its
  parent directory as a repo, with the file already selected.
- **Files tab** absorbs the Markdown + HTML browsers — no more separate
  "Classes" wording when a repo has no parsed classes.
- **draw.io viewer** (`app/src/components/DrawIoView.svelte`) — `.drawio`
  files open in an embedded `diagrams.net` iframe via the viewer's
  `proto=json` channel. Lazy-loaded next to the PDF / image / Markdown
  viewers; reuses `createShiftWheelZoom` for zoom parity.
- **5-language i18n** — DE / EN / FR / IT / ES via Codex's
  `app/src/lib/i18n.ts`, with a header-level language toggle.
- **Tauri desktop bundles in the release** — Linux x86_64, macOS
  universal, and Windows x86_64 `.dmg / .deb / .AppImage / .msi`
  alongside the MCP server tarballs.
- **Cross-platform install scripts** — `scripts/install.sh` (POSIX) and
  `scripts/install.ps1` (Windows) pick the right pre-built bundle.

### Changed

- **Markdown index** gets index zoom, TOC arrow-navigation, macOS
  shift-wheel axis-swap fix.
- **Shift+wheel zoom** consolidated into one helper
  (`app/src/lib/shiftWheelZoom.ts`) and applied to every viewer
  (FileView / ClassViewer / DiffView / HtmlIndex / MarkdownIndex /
  WalkthroughView / DrawIoView).
- **Mermaid + marked** lazy-loaded as their own chunks via Vite
  `manualChunks` — the welcome screen + Files tab no longer pay the
  Mermaid tax.

### Fixed

- **PDF view** shift+wheel zoom now actually fires (an invisible
  wheel-catcher overlay sits above the rendered PDF so wheel events
  don't reach the canvas first).
- **Tour** code-links no longer leave the tour pane; PDF pan inside
  the tour scroller respects the parent zoom.
- **Module-files store** gets re-fetched when the modules list
  populates after `open_repo`, and aggregates across every module
  when the filter is null.
- **`view_file`** scoped to the currently-open repo
  (`file_access::canonical_file_in_repo`) — matches the security
  fix from #22 even after the cherry-picked code reverted it.

### Roadmap

- Phase 2 progress: draw.io embed shipped; annotation round-trip,
  Confluence MCP bridge, and dynamic plugin loading still open.

## [0.2.0] — 2026-05-01

First release after the rebrand from `plaintext-ide` to **ProjectMind**
and the public-repo switch. The headline is the green CI / release
pipeline; the next minor release will pick up the UI feature work that
was sitting in unpublished branches.

### Added

- **Auto-Release workflow** (`.github/workflows/auto-release.yml`):
  manual `workflow_dispatch` entry-point that bumps the version (minor
  by default, `major` opt-in), opens a `release/vX.Y.Z` PR, waits for
  CI green, squash-merges, tags the merge commit, and dispatches
  `release.yml` so the binaries get built + published in one shot.
- **CodeQL workflow** for Rust + JavaScript/TypeScript + GitHub Actions
  with a weekly re-scan, paths-ignore for `app/dist/**` and `target/**`.
- `SECURITY.md` policy with `info@plaintext.ch` as the contact and a
  pointer to GitHub's private vulnerability reporting.

### Changed

- Repository is now **public** (was a private MPL-2.0 repo).
- `master` is **branch-protected**: PR-only, required `Rust ubuntu-22.04`
  status check, linear history, no force-pushes, no deletions.
- All GitHub Actions references in workflows are pinned to **full-length
  commit SHAs** with a trailing `# vN` comment so Dependabot keeps them
  current.
- Default `GITHUB_TOKEN` permissions on `ci.yml` / `release.yml` /
  `auto-release.yml` are scoped to `contents: read`; jobs that need
  more elevate explicitly (the release-publish job to `contents: write`,
  the auto-release job to `contents: write` + `pull-requests: write`).
- Tauri app source files (`app/src-tauri/Cargo.toml`,
  `app/src/components/ClassViewer.svelte`, etc.) and Cargo workspace
  manifests bumped to **0.2.0**.
- README rewritten around the **MCP** angle — the server speaks MCP,
  so any frontier-LLM client (Claude Code, ChatGPT, Gemini CLI,
  Cursor, Continue, custom agents) can drive it. Earlier wording made
  it sound Claude-Code-specific.
- README "Status" line acknowledges the shipped Phase 1 MVP scope
  (Tauri shell, Markdown + HTML browsers, walkthrough mode,
  bidirectional MCP sync, folder-map diagram).
- `docs/SYNC.md` examples anonymised — replaced personal paths
  (`/Users/mad/codeplain/plaintext-app`) and class names with generic
  `/path/to/repo` / `com.example.UserService` placeholders.

### Fixed

- **CI**: build the SPA before clippy/test so
  `tauri::generate_context!()` finds `app/dist`. The proc macro had
  been panicking on every PR push since the project was renamed.
- **CI**: `mktemp -t projectmind-smoke` template now ends in `.XXXXXX`
  so it works on the Linux release-smoke job (BSD `mktemp` was lenient,
  GNU `mktemp` rejected the un-suffixed template).
- **ClassViewer**: shift+wheel actually scales the source code now —
  `.source` switched from `font-size: 12.5px` to `0.78em` so the
  `.root` em-scaling propagates.
- **Maven POM reader**: ported off `BytesText::unescape()` (removed in
  quick-xml 0.39) to `decode()` + `quick_xml::escape::unescape()`.
- **Tree-sitter parsers**: ported to the `LANGUAGE: LanguageFn` API
  (tree-sitter-rust 0.24 / tree-sitter-java 0.23). The workspace
  `tree-sitter` dep moved 0.22 → 0.26 to pick up `Into<Language>` for
  `LanguageFn`.

### Security

- Enabled **Dependabot security updates**, **secret scanning** with
  push protection, and **CodeQL** code scanning.
- npm `uuid` pinned to ≥ 14 via `pnpm.overrides` to satisfy
  GHSA-w5hq-g745-h8pq (the vulnerable v3/v5/v6 algorithms in mermaid's
  transient `uuid@11`).
- npm `vite` 5 → 8 + `esbuild` security patches via the multi-package
  Dependabot security update.
- `glib` (transient via wry) and `rand` (build-time only via
  `phf_macros` → `tauri-utils`) advisories dismissed as
  `tolerable_risk` after analysis; the `cargo update` since then has
  also patched `rand` to its fixed range.

### Removed

- Stale `app/package-lock.json`. The project uses pnpm; the npm
  lockfile was a residue from the rebrand and was triggering a
  duplicate `uuid` Dependabot alert against the npm manifest.

### Cargo dependency bumps

| Crate              | From    | To       |
| ------------------ | ------- | -------- |
| `notify`           | 6.1.1   | 8.2.0    |
| `thiserror`        | 1.0.69  | 2.0.18   |
| `quick-xml`        | 0.36.2  | 0.39.2   |
| `tree-sitter`      | 0.22.6  | 0.26.8   |
| `tree-sitter-java` | 0.21.0  | 0.23.5   |
| `tree-sitter-rust` | 0.21.2  | 0.24.2   |
| `git2`             | 0.19.0  | 0.20.4   |
| `dirs`             | 5.0.1   | 6.0.0    |
| `tauri`            | 2.10.3  | 2.11.0   |

### npm dependency bumps

| Package                       | From    | To      |
| ----------------------------- | ------- | ------- |
| `vite`                        | 5.4.21  | 8.0.10  |
| `@sveltejs/vite-plugin-svelte`| 5.x     | 7.0.0   |
| `esbuild`                     | (sec.)  | latest  |

## [0.1.0] — 2026-04-29

> **Note:** v0.1.0 was published under the pre-rebrand
> `plaintext-ide-mcp-*` asset name and only included a single macOS arm64
> tarball. It is superseded by 0.2.0; the install script and Auto-Release
> workflow target the 0.2+ asset naming.

### Added

- Initial repository scaffolding
- Vision and brainstorming document under `docs/plan/`
- MPL 2.0 license, Code of Conduct, contribution guidelines
- Issue and pull request templates
- Dependabot configuration

[Unreleased]: https://github.com/Plaintext-Gmbh/projectmind/compare/v0.3.1...HEAD
[0.3.1]: https://github.com/Plaintext-Gmbh/projectmind/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/Plaintext-Gmbh/projectmind/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/Plaintext-Gmbh/projectmind/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/Plaintext-Gmbh/projectmind/releases/tag/v0.1.0
