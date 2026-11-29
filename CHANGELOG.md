# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Package scope changed at 0.11.2.** This package was published as
> **`@genvid/construct3-chef`** through `0.11.1`, and as
> **`@genvidtech/construct3-chef`** from `0.11.2` onward, when the repository moved
> to the GenvidTechnologies GitHub organization. The old `@genvid` scope is frozen
> and deprecated at `0.11.1` and receives no further releases — update your
> dependency to `@genvidtech/construct3-chef`. The leaf dependencies made the same
> move one release earlier; see [0.11.0](#0110---2026-06-30).
>
> **The public API is the `src/index.ts` barrel.** It re-exports each module
> wholesale, so every exported symbol is published API. Since `1.0.0`, removing or
> renaming one is a breaking change requiring a major bump; before `1.0.0` such
> removals were absorbed by a minor, and are listed under **Removed** below.

> **This changelog was reconstructed from git history in 2026-08** and backfilled to
> the first release. Entries for `0.1.0`–`1.0.0` were derived from commit subjects and
> the pull requests they reference, so they summarize *what shipped* rather than
> reproducing release notes written at the time — there were none. Referenced issue
> and PR numbers are authoritative; the grouping and emphasis are editorial.

## [Unreleased]

## [3.1.0] - 2026-11-29

### Added

- **A reference page for the MCP server.** `wiki/reference/mcp.md`, served as the `docs:///reference/mcp` resource, documents the MCP tools, the response shape, `txId` optimistic concurrency, project selection, user-defined op tools and the `docs:///` resources. The README now links to it instead of carrying the tool table ([#386](https://github.com/GenvidTechnologies/construct3-chef/issues/386)).

### Changed

- **The package ships and serves only the external docs; the internal wiki pages and `raw/` no longer ship** ([#387](https://github.com/GenvidTechnologies/construct3-chef/issues/387), part of [#339](https://github.com/GenvidTechnologies/construct3-chef/issues/339)). Consumer-visible: these `docs:///` resources are removed: `docs:///decisions/*`, `docs:///process/*`, `docs:///architecture/*`, `docs:///log`, `docs:///wiki-schema` and `docs:///local-verification-practice`. These stay: `docs:///index`, `docs:///reference/*` and `docs:///readme`. The `raw/` folder is no longer in the npm package. Anything that addresses a removed URI must repoint; the internal pages remain in the GitHub repository under `wiki/`.
- **Recipes and user-defined ops that passed before can now be refused** ([#371](https://github.com/GenvidTechnologies/construct3-chef/issues/371)): one that writes an expression, or the string `"true"`/`"false"`, into a boolean slot. Run existing recipes and ops with `--dry-run` (or `validate-recipe`) to find them; the refusal names each slot and the usual replacements.

### Fixed

- **An `id` action or condition given `"params": {}` writes no `parameters` key** ([#364](https://github.com/GenvidTechnologies/construct3-chef/issues/364)), as the C3 editor does for a parameterless action or condition such as `destroy`. Before, the recipe wrote `"parameters": {}`, which the editor dropped on the next save. [#317](https://github.com/GenvidTechnologies/construct3-chef/issues/317) made the same change for an empty `params: []` on `call` and `custom-action`. The recipe reference now also documents `"after": -1` on `insert-actions` and `insert-conditions` and the `behavior` key on actions and conditions. Known limitation: `patch-action-param` with an empty `params` still writes an empty `parameters` key ([#403](https://github.com/GenvidTechnologies/construct3-chef/issues/403)).
- **`validate-recipe` and `apply-recipe` refuse a value that a boolean slot or a `"true"`/`"false"` choice slot cannot hold** ([#371](https://github.com/GenvidTechnologies/construct3-chef/issues/371)). This applies to CLI and MCP, dry-run and apply, and user-defined ops, in the slots a recipe writes: function-call arguments, custom-action arguments and built-in ACE parameters. Before, the recipe was accepted and the editor replaced the value on the next save. Known limitations: addon ACE parameters are not checked ([#394](https://github.com/GenvidTechnologies/construct3-chef/issues/394)), and call sites that a recipe turns boolean without writing them are not checked ([#396](https://github.com/GenvidTechnologies/construct3-chef/issues/396)).
- **A native boolean written into a `"true"`/`"false"` choice is stored as the string** (for example the `value` of `set-boolean-eventvar`; [#371](https://github.com/GenvidTechnologies/construct3-chef/issues/371)). Since [#285](https://github.com/GenvidTechnologies/construct3-chef/issues/285) it was stored as a native boolean, which the C3 editor does not accept as an item there. Values already on disk are not repaired ([#395](https://github.com/GenvidTechnologies/construct3-chef/issues/395)).
- **`sync-project` and `validate-project` no longer report a `project.c3proj`
  that is valid JSON but fails shape validation as `Could not parse … as JSON`**
  ([#345](https://github.com/GenvidTechnologies/construct3-chef/issues/345)).
  The error now carries c3source's own explanation followed by the manifest
  path, for example `invalid project.c3proj: name must be a string
  (<root>/project.c3proj)`, on the CLI and the MCP server alike. A JSON syntax
  error still reads `Could not parse … as JSON`. This includes a manifest the C3
  flowcharts editor saved with a nameless flowchart (an item named `""`), which
  c3source rejects.

## [3.0.0] - 2026-11-05

### Added

- **`sync-project` and `validate-project` sync the `video` file section**
  (`videos/`, `--section video`); every full report gains a `[video]` line
  ([#358](https://github.com/GenvidTechnologies/construct3-chef/issues/358)).
  The folder name, the `file-info` key and the `video/webm` type are attested
  by an r506.3 editor save, recorded in c3source 4.0.0
  ([c3source#113](https://github.com/GenvidTechnologies/c3source/issues/113)).
- **MCP `validate-project` accepts `section`**, the same values as the CLI's
  `--section`. It scopes the sync report and `clean` to that section; strays
  and image drift are still reported project-wide
  ([#349](https://github.com/GenvidTechnologies/construct3-chef/issues/349)).
- **`validate-project` and `sync-project` print two advisory sections after
  `[strays]`: `[duplicates]` and `[links]`**, on the CLI and the MCP server
  ([#344](https://github.com/GenvidTechnologies/construct3-chef/issues/344)).
  Each prints at least one line: `(no duplicates)` or `(no links)` when there
  is nothing to report. `[duplicates]` lists names that the C3 editor's own
  name lookups treat as one, read from c3source 4.0.0's `detectManifestDrift`
  ([c3source#125](https://github.com/GenvidTechnologies/c3source/issues/125)):
  layouts and event sheets compared ignoring letter case, object types and
  families as one `objectClasses` scope (an object type and a family with the
  same name), and images. Each line shows the scope, the folded key and every
  manifest and disk occurrence, for example
  `! layouts 'level1': manifest (none); disk layouts/Level1, layouts/sub/level1`.
  File sections are not checked. `[links]` lists symbolic links and junctions
  below a name-section root that c3source 4.0.0's walks skip and do not
  follow, for example `! layouts/sub/loop (not followed)`
  ([c3source#114](https://github.com/GenvidTechnologies/c3source/issues/114)).
  Chef's finders no longer see such linked items, and this report is where
  they show. Both sections are project-wide: `--section` does not narrow
  them. Known limitation: a link under a file-section folder is skipped by
  chef's own file walk and is not listed
  ([#375](https://github.com/GenvidTechnologies/construct3-chef/issues/375)).
  Both sections are advisory: they change no CLI exit code,
  `--fail-on-strays` result or MCP `structuredContent.clean`. On MCP the lines
  are in the report text and in `structuredContent.report`. `validate-project`
  prints them only when `project.c3proj` could be read. Scaffold commands do
  not print them. A list of more than 20 entries ends with a count line, as
  `[strays]` does.

### Changed

- **`sync-project` adds unlisted disk files by the C3 editor's own rescan rule,
  not one extension per section.** `sounds/` and `music/` add any audio file
  (for example `.ogg`, `.wav`, `.mp3`, `.m4a`, `.flac`, `.webm`). `videos/`
  adds any video file (`.webm`, `.ogv`, `.mp4`, `.mov`). `fonts/` adds `.woff`,
  `.woff2`, `.ttf`, `.otf` and `.eot`. `icons/` adds any image file.
  `scripts/` adds `.js` and `.ts`: the editor adds only `.js` there, and chef
  also adds `.ts` so new TypeScript scripts keep being registered. A `.js`
  whose `.ts` twin counts is not added. In `scripts/` a twin counts when it is
  listed and present, or when the same sync adds it. In `files/` only a listed
  and present twin counts, so an unlisted `x.ts` and `x.js` pair adds both.
  Letter case is ignored after Unicode NFC, and a listed `.ts` that is missing
  on disk does not count. `validate-project` follows the same rule, so its
  `clean` can turn true when a listed `Case.ts` sits beside an unlisted
  `case.js`. `files/` no longer adds a name the editor's name check refuses
  (for example a dotfile such as `.gitkeep`, or a name with a forbidden
  character), one of the 17
  names the editor reserves directly under `files/` (for example `index.html`,
  `data.json`, `sw.js`; the same names in a subfolder are still added), or a
  `.js` with a `.ts` twin. A file that sync does not add stays outside the
  project, as before. A new file's `type` now comes from c3source's
  section-aware `fileTypeForSection`, so a new `.webm` in `videos/` is typed
  `video/webm`. `FileSectionConfig.extensions` is deprecated: sync's own
  sections no longer set it, and a direct `syncFileFolder` caller may still
  pass one to narrow which unlisted files are added. Known limitation: the
  rule is c3source's `rescanAdmissionIssue`
  ([c3source#130](https://github.com/GenvidTechnologies/c3source/issues/130)).
  The twin lookup searches only its own section, while the editor searches
  the whole project. The missing-`.ts` exclusion is inferred from the editor
  bundle. The rule was read from the r495 editor bundle and is observed in a
  real editor save only for `videos/`.
- **c3source `^4.1.0` and mcp-utils `^0.14.0`**
  ([#378](https://github.com/GenvidTechnologies/construct3-chef/issues/378)).
  Sync's rescan rule now comes from c3source's `rescanAdmissionIssue`
  ([c3source#130](https://github.com/GenvidTechnologies/c3source/issues/130)).
  The MCP findings result is built with mcp-utils' `mcpStructuredContent`, and
  its output is unchanged.
- **Breaking: `sync-project` withholds removals unless `--prune` is passed.**
  It used to drop a manifest entry as soon as its file was missing from disk,
  so a file that was only temporarily absent lost its entry and SID. It now
  applies additions only. Every removal is still reported, with ` [withheld]`
  appended to its line, and the entry stays in `project.c3proj`; pass `--prune`
  (MCP: `prune: true`) to apply removals. This covers every kind of removal: a
  file entry whose file is gone, a missing subfolder (each entry inside it now
  listed on its own line), a missing section directory, a name-section entry
  that is missing or moved, a missing folder, and a stale duplicate. The
  summary reads `N change(s) found: A addition(s), R removal(s).`, and when any
  removal was withheld a last line gives the count and how to apply it. A file
  moved between subfolders of the same section now keeps its SID and `*-info`,
  reported as `- a.gif (moved to sub/a.gif)` and `+ sub/a.gif (kept sid=…)
  (moved from a.gif)`; without `--prune` both halves are withheld.
  `validate-project` runs the same default sync, so on the CLI it exits 1 while
  any withheld entry remains. The implicit syncs after `scaffold-layout` and
  `scaffold-sprite` (CLI and MCP) never prune and print the same lines. The
  barrel-exported `runSync` gains `opts.prune` (default `false`), so a library
  caller that relied on removal must now pass `prune: true`. Also added to the
  barrel: `formatSyncReport`, the renderer both surfaces use for sync output;
  an optional `withhold` on `syncFileFolder` and `applyNameDrift` (default
  `false`); and optional `withheld`, `movedTo` and `movedFrom` fields on
  `Change`. A direct `syncFileFolder` caller still gets removals applied by
  default, but now also gets SID-keeping moves and one line per entry of a
  removed subfolder
  ([#346](https://github.com/GenvidTechnologies/construct3-chef/issues/346)).
- **`@genvidtech/c3source` is updated to `^3.1.0`**
  ([#358](https://github.com/GenvidTechnologies/construct3-chef/issues/358)).
  Its drift walk now descends into undeclared file subfolders and follows
  links, so a link loop or a dangling link under `files/`, `scripts/` and the
  other file folders would make it throw `ELOOP` or `ENOENT`. Sync keeps its own
  file-section walk and does not run c3source's, so links there are still
  skipped, as before (ADR 0066).
- **`@genvidtech/c3source` is updated to `^4.0.0` and `@genvidtech/mcp-utils`
  to `^0.13.0`**
  ([#374](https://github.com/GenvidTechnologies/construct3-chef/issues/374),
  [#299](https://github.com/GenvidTechnologies/construct3-chef/issues/299)).
  Two behaviour changes come from c3source 4.0.0:
  - `sync-project` writes a specific file `type` for the extensions that
    c3source's `EXTENSION_FILE_TYPES` now maps, such as `.ogg`, `.wav`,
    `.woff`, `.zip`, `.ogv`, `.mov` and `.glb`. It wrote
    `application/octet-stream` for them before. Existing mappings are
    unchanged. `MIME_MAP` (a deprecated alias of the same object) and
    `inferMimeType` return the new values
    ([c3source#115](https://github.com/GenvidTechnologies/c3source/issues/115)).
  - The c3source disk walks no longer follow symbolic links or junctions below
    a walk root. A linked layout, event sheet or objectType below a section
    root is no longer seen by the c3source finders that the generators, recipe
    apply, scaffold and read tools use, nor by sync's name-section drift. A
    symlinked image file is no longer counted present by the `[images]` report.
    A walk root that is itself a link is still followed
    ([c3source#114](https://github.com/GenvidTechnologies/c3source/issues/114)).

  Known divergence: the `walkFiles` function of `@genvidtech/mcp-utils` still
  follows links. `findJsonFiles`, `scaffold-sprite`, the MCP `search` tool,
  generator outputs and CLI paths use it. The c3source finders skip links, so
  one linked file can be seen by some operations and not by others
  ([#375](https://github.com/GenvidTechnologies/construct3-chef/issues/375)).

### Fixed

- **`sync-project` and `validate-project` no longer report a listed file as
  missing because of its extension.** A listed `scripts/helper.js` is present:
  the default sync leaves it alone, `--prune` keeps it, and `validate-project`
  passes. The C3 editor loads every listed file whatever its extension
  ([#354](https://github.com/GenvidTechnologies/construct3-chef/issues/354)).
- **Creating an editor-local file in a watched folder no longer bumps `txId`
  or marks `extracted/` stale.** On the MCP server, a new `*.uistate.json`,
  a file under `uistate/`, a `tsconfig.json` or a file under `ts-defs/` in a
  watched source subfolder raised the subfolder's directory event. The
  watcher then re-checked the subtree and reported the never-seen
  editor-local path as changed. The watcher now uses the `ignore` predicate
  of `@genvidtech/mcp-utils` 0.13.0's `ObservedState`
  ([mcp-utils#35](https://github.com/GenvidTechnologies/mcp-utils/issues/35)),
  fed with chef's editor-local classifier, so editor-local paths never enter
  its ledger. Deleting or rewriting an existing editor-local file was
  already ignored. A source file created in the same subfolder still bumps
  `txId`
  ([#299](https://github.com/GenvidTechnologies/construct3-chef/issues/299)).

- **A link loop or dangling link under a name-section folder no longer fails
  `validate-project` or `sync-project`.** A junction loop under
  `eventSheets/sub`, for example, made the run fail with `ELOOP` or `ENOENT`.
  The c3source 4.0.0 walks skip such links
  ([c3source#114](https://github.com/GenvidTechnologies/c3source/issues/114),
  [#374](https://github.com/GenvidTechnologies/construct3-chef/issues/374)).

- **MCP findings tools report pass or fail in `structuredContent`.**
  `validate-project`, `validate-addons`, `scan-addon-usage`,
  `preview-addon-metadata-sync` and `sync-addon-metadata` returned a success
  result on findings the CLI exits 1 on, so an agent had to parse text to tell
  pass from fail. Each now returns `structuredContent: { clean, report }`:
  `clean` is false exactly where the CLI exits 1 for the same inputs, and
  `report` is the text block, `txId` footer included. Per tool, `clean` is
  false for `validate-project` on manifest drift, withheld removals included
  (strays and image drift never affect it); for `validate-addons` on any
  finding in any family, as the CLI without `--skip-gate`; for
  `scan-addon-usage` when `from` is given and any site is affected (always
  true without `from`); and for the two sync tools when outstanding work
  remains (`sync-addon-metadata` is judged after the apply). `isError` stays
  reserved for tool failure and carries no `structuredContent`. MCP
  `scan-addon-usage` now returns `isError` for an unresolvable `addon` or
  `from`, with the same text as before. Each of these tools now lists an
  `outputSchema` in `tools/list`, which changes the MCP tool surface (#349,
  ADR 0068;
  [issue](https://github.com/GenvidTechnologies/construct3-chef/issues/349)).

- **Scaffolded layout names and new objectType names follow C3's name rules.**
  C3 takes a layout's identity from its JSON name and keeps object types and
  families in one name namespace. A duplicate name makes the editor's project
  loader throw (read from the editor code, not run), and a name the editor rewrites, or a layout whose name
  differs from its file name, ends up with two identities. These inputs are now
  refused, and some were accepted before:
  - `scaffold-layout` (CLI `--name`, MCP `name`) refuses a name that differs
    from the output file name without `.json`, letter case included. A call
    such as `--out Level2.json --name "Level 2"` is now refused: pass
    `--name Level2`, or name the file to match. The message reads `Invalid name
    '<name>' — must equal the output file name '<stem>' (<path>)`, followed by
    the reason.
  - `scaffold-layout` refuses a name that matches another layout's JSON `name`,
    letter case ignored (`a layout with this JSON name already exists`).
  - `scaffold-layout` refuses a layout name that breaks C3's layout-name rule:
    one of `\ / : * ? " < > | ~`, a leading or trailing `.` or space, 200 or
    more characters, or a Windows reserved device name. A name with a
    character C3 strips reads `must be a name C3 keeps as written: C3 would
    load it as 'ab'` (input `a~b`). The name check uses C3's own device-name
    set, which holds exact names such as `NUL`. Names such as `NUL.txt`, `COM¹`
    and `CONIN$` are refused by the `--out` path-segment check, with that
    check's wording.
  - `scaffold-sprite` and recipe `objectTypes` CREATE (dry-run, `--preview`,
    `validate-recipe` and apply) refuse a name that matches an existing family
    in any `families/` folder (`a family with this name already exists`).
  - New objectType names, on both surfaces, refuse the C3 reserved words
    `self`, `true`, `false` and `system`, letter case ignored. They also refuse
    a name the C3 editor rewrites on load, such as `My Sprite`
    (`must be a name C3 keeps as written: C3 would load it as 'MySprite'`).
    Names accepted before and now refused include `a..b`, `Foo..Bar` and
    `My.Widget v2`. The rules apply to the new name only, never to `--source`.
    A name C3 would rewrite into a reserved word names the stored form, for
    example `must not be 's-elf': C3 would load it as 'self', which C3 reserves
    (self, true, false and system, letter case ignored)`.
  - New objectType names, on both surfaces, also refuse a name that C3 reserves
    as a System expression name, such as `Time`, `random` or `LayoutName`,
    letter case ignored (`must not be 'Time': C3 reserves it as a System
    expression name (letter case ignored)`). `Timer` and `Times` are accepted.
    A recipe that re-declares an existing objectType with such a name is
    refused too, because `validate-recipe` checks every `objectTypes` entry.
    The `scaffold-sprite --name` help text says so
    ([#365](https://github.com/GenvidTechnologies/construct3-chef/issues/365)).

  Known limitations: event-sheet names created by recipe `files` entries are not
  checked
  ([#366](https://github.com/GenvidTechnologies/construct3-chef/issues/366));
  `--out` folder segments are not checked against C3's folder rule
  ([#367](https://github.com/GenvidTechnologies/construct3-chef/issues/367));
  existing projects with such names are not reported
  ([#368](https://github.com/GenvidTechnologies/construct3-chef/issues/368));
  the rules were traced in the r495 editor bundle only, and older editors
  (r379, r402) are not checked
  ([#369](https://github.com/GenvidTechnologies/construct3-chef/issues/369))
  (#260, GenvidTechnologies/c3source#123).

- **MCP `scaffold-layout` detects a stale `sid-registry.txt`.** The tool now
  compares the registry's mtime with the source JSON before its `txId` check,
  as `apply-recipe` does. When a source file is newer, it marks `extracted/`
  stale and bumps `txId`, so a call that passes its previous `txId` is
  rejected. A call without a `txId` still scaffolds against the registry as
  it is. The CLI `scaffold-layout` has no freshness check
  ([#337](https://github.com/GenvidTechnologies/construct3-chef/issues/337)).
  Known limitation: `scaffold-sprite` (CLI and MCP) does not read
  `sid-registry.txt` at all, so its new SIDs are checked only against other
  objectTypes
  ([#336](https://github.com/GenvidTechnologies/construct3-chef/issues/336)).

- **File-section sync skips editor-local files at every depth.** `uistate/`
  and `ts-defs/` directories, `*.uistate.json` files and `tsconfig.json` were
  added as members of every file section except at the `scripts/` root. They
  are now skipped at every depth in every file section. A manifest entry
  already declared with such a name is left alone while its folder stays; when
  an ordinary subfolder is missing on disk, every entry inside it, editor-local
  ones included, is reported as a withheld removal, and `--prune` removes them
  with the folder. A manifest item whose only disk copy is under an
  editor-local folder is now a withheld removal, not a withheld move
  ([#358](https://github.com/GenvidTechnologies/construct3-chef/issues/358),
  ADR 0066).

- **Windows reserved device names are refused in every write target.** A path
  segment that is a reserved device name (`NUL`, `con.txt`, `COM1`, `CONIN$`) is
  now refused on every host, on both the CLI and the MCP server, in recipe
  `files` and `layouts` keys and cross-layout fields, objectType CREATE names
  and folders, `scaffold-sprite --name` and `--source`, and `scaffold-layout`
  `--out` and `path`. `scaffold-layout` `--out` and `path` also newly refuse a
  `:` segment and a segment made only of dots and spaces. An `extractedDir` with
  a reserved segment falls back to `extracted` with a `[chefConfig]` warning
  instead of failing. Known consequence: a `layouts` or `files` key naming an
  existing reserved-named file (possible on Linux) can no longer be edited by
  recipe. `scaffold-layout --source` is not checked, because it is only read.
  `COM0` and `LPT0` are accepted, as ADR 0064 decides; #351 proposes refusing
  them
  (#330, ADR 0064;
  [issue](https://github.com/GenvidTechnologies/construct3-chef/issues/330)).

## [2.2.0] - 2026-10-29

### Changed

- **`@genvidtech/c3source` is bumped to `^3.0.0`.** This is a major of the
  dependency, with no change to this package's own public API.
  `validate-project` and `sync-project` keep treating the timelines
  transitions container as always present, now by upstream's rule instead of a
  local bridge (#343). One case changes: a manifest with two nameless timelines
  containers is no longer collapsed to one, and now validates clean (#333).

- **Generator output cleanup now lists `extracted/` through mcp-utils'
  `walkFiles`.** A symlink to a regular file named with a generator-owned
  suffix (`.ts`, `.dsl.txt`, `.dsl.idx.txt` or `.layout.txt`) that is not one of
  that generator's outputs used to be left in place; it is now removed as an
  orphan. Only the link is removed, never its target. Junctions and directory
  symlinks are still neither followed nor deleted (#324).
- **`scaffold-layout` (CLI and MCP) now refuses when
  `<extractedDir>/sid-registry.txt` is missing.** It used to seed the cloned
  layout's new SIDs from an empty set, so a mis-derived directory went
  unnoticed and SID uniqueness rested on chance. It now fails with `SID
  registry not found: <extractedDir>/sid-registry.txt — run 'construct3-chef
  generate --only sid-registry' (MCP: the 'regenerate' tool) first`, naming the
  resolved project-relative path; the CLI exits 1, MCP returns `isError`, and
  nothing is written (MCP does not bump `txId`). `apply-recipe`,
  `validate-recipe`, the op and workflow tools and `generate-sids` already
  refused a missing registry, each with its own message. A CLI
  `scaffold-layout` on a project where `generate` has never run now needs
  `generate` first, and a non-default MCP project needs the `regenerate` tool
  first (only the default MCP project auto-generates `extracted/`, and only
  when that directory is missing). Known limitations: `scaffold-sprite` still
  mints SIDs without consulting the registry
  ([#336](https://github.com/GenvidTechnologies/construct3-chef/issues/336)),
  and MCP `scaffold-layout` does not check the registry's freshness, so a
  stale registry is still undetected
  ([#337](https://github.com/GenvidTechnologies/construct3-chef/issues/337))
  ([#316](https://github.com/GenvidTechnologies/construct3-chef/issues/316)).

- **`scaffold-sprite` now accepts a name containing `..` that is not `..`
  itself (for example `a..b`).** It shares the objectType name rule of a
  recipe `objectTypes` CREATE, which never refused such a name; only `..`,
  `.`, and names made only of dots and spaces are refused
  ([#267](https://github.com/GenvidTechnologies/construct3-chef/issues/267),
  ADR [`0060`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0060-scaffold-sprite-shares-the-objecttype-name-rule.md)).

- **MCP `sync-project` bumps the project's `txId` only when it wrote
  `project.c3proj`.** It used to bump on every successful call. A no-op sync
  now leaves the token unchanged, as `sync-addon-metadata` already did
  ([#310](https://github.com/GenvidTechnologies/construct3-chef/issues/310),
  ADR [`0061`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0061-sync-treats-the-timelines-transitions-container-as-always-present.md)).

- **`applyNameDrift` now throws on a drift entry it cannot resolve**
  (`sync: cannot apply <kind> drift for <section> "<name>"`). It used to record
  a phantom change or drop the entry silently
  ([#310](https://github.com/GenvidTechnologies/construct3-chef/issues/310)).

- **`findObjectTypeFile` returns `null` on a project without an
  `objectTypes/` directory.** It used to throw `ENOENT`
  ([#328](https://github.com/GenvidTechnologies/construct3-chef/issues/328)).

- **Recipe dry-run (`validate-recipe`, `apply-recipe --dry-run` and
  `--preview`) now runs the same computation as apply**, so the two give the
  same first error (#280, ADR 0063). A sheet that fails editor-load and
  custom-action validation is reported as `Editor-validation failed for
  eventSheets/<path>.json:`, project-relative with `/`, in both modes. This
  changes `apply-recipe`'s own first error too: it used to report the
  custom-action failure first, with an absolute path. Known limitation:
  `rename-symbol` still labels its sheets with OS path separators
  ([#341](https://github.com/GenvidTechnologies/construct3-chef/issues/341)).

- **A recipe dry-run prints apply's lines for `addInstVars`, in dry-run
  tense.** On a type the same recipe creates, and on an existing type the
  recipe re-declares under `objectTypes`, it now prints `UPDATE
  objectTypes/X.json (+v)` and the layout and ts-def lines instead of `UPDATE
  pending objectType`, and a repeated entry for one type SKIPs instead of
  printing the same lines twice (#280). An `addInstVars` entry on a type the
  same recipe creates, in a project with no `layouts/` folder, now fails the
  dry-run with the `ENOENT` apply already gave. A direct call to
  `processAddInstVars` with `dryRun` and a pending type of an unknown plugin
  now throws `createObjectType: unknown plugin`; `validateRecipe` already
  refuses that plugin on every recipe path.

### Added

- **`SyncResult.wrote: boolean`** is true iff the sync call wrote
  `project.c3proj` ([#310](https://github.com/GenvidTechnologies/construct3-chef/issues/310)).

### Deprecated

- **`processAddInstVars`'s `pendingObjectTypes` parameter** is deprecated but
  still honoured. Dry-run now computes against an in-memory overlay, so it no
  longer needs the caller to describe the types a recipe creates (#280).

### Fixed

- **`validate-project` now reports, and `sync-project` removes, a ghost
  `project.c3proj` entry whose name also exists in another folder of the same
  section.** On c3source 2.x the name-only drift key hid it (CLI and MCP).
  Known limitations: a name listed twice in one manifest folder whose file
  exists is not reported (#344), and a manifest that is valid JSON but breaks
  c3source's shape rules, newly including an item named `""` (which the C3
  editor saves for a nameless flowchart, per c3source ADR 0034), is still
  reported as `Could not parse ... as JSON` (#345) (#343).
- **`apply-recipe` no longer refuses a recipe that `validate-recipe` passed
  because of a stale source-layout cache.** A layout copied from (`from:`)
  before an earlier layout in the same recipe had changed it was served
  without the change, so a later `copy-instance` failed with `instance of type
  "X" not found in source layout`. Apply now refreshes the cache after each
  layout, so recipes that were refused now apply (#280).

- **`validate-addons` (CLI and MCP) no longer reports "all consistent" after
  checking nothing.** A run that found no bundled package to check now prints
  `Checked 0 bundled addon(s): nothing to validate (N unbundled usedAddons
  entries skipped).` The CLI still exits 0
  ([#311](https://github.com/GenvidTechnologies/construct3-chef/issues/311)).

- **An `addInstVars` recipe dry-run (`validate-recipe`, `apply-recipe
  --dry-run`) on a project without `objectTypes/` reports `addInstVars:
  objectType "X" not found under objectTypes/`, as apply does.** It used to
  fail with a raw `ENOENT`. The public `processAddInstVars`, which lists from
  disk the same way, now throws the same message there too
  ([#328](https://github.com/GenvidTechnologies/construct3-chef/issues/328)).

- **`validate-project` and `sync-project` converge on C3's nameless timelines
  container.** C3 saves that `transitions` container on every save, even with
  no transitions and no `timelines/transitions/` directory, so an
  editor-saved project no longer reports permanent `- transitions/` drift.
  Sync also no longer writes a second `{"name":"transitions"}` subfolder, no
  longer drops a missing ease inside the container, and handles moves into and
  out of the container, nested folders under it, and nameless subfolders in
  other sections. Sync no longer rewrites unchanged bytes or logs `Updated`
  for a no-op
  ([#310](https://github.com/GenvidTechnologies/construct3-chef/issues/310),
  ADR [`0061`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0061-sync-treats-the-timelines-transitions-container-as-always-present.md)).
  Known limitation: a manifest an earlier sync already corrupted with a named
  `transitions` subfolder still validates clean and is not repaired
  ([#333](https://github.com/GenvidTechnologies/construct3-chef/issues/333)).

- **`scaffold-sprite` and `scaffold-layout` (CLI and MCP) refuse these inputs
  before writing anything.** `scaffold-sprite` refuses an empty name (which
  wrote `objectTypes/.json`) and a name containing `:` (which wrote into an
  NTFS alternate data stream), with `Invalid name '<raw>' — <reason>`.
  `scaffold-layout` refuses an empty name or event sheet, an output path that
  is not a `.json` file with a name (`layouts/Foo/` and `layouts/Foo` used to
  write an extensionless file, `layouts/.json` an empty-named one; the check
  is case-sensitive, so `Foo.JSON` is refused),
  and a `--source` that is a directory (a raw `EISDIR` before)
  ([#267](https://github.com/GenvidTechnologies/construct3-chef/issues/267),
  ADR [`0060`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0060-scaffold-sprite-shares-the-objecttype-name-rule.md)).

- **A recipe `objectTypes` CREATE and an `addInstVars` `type` now use one
  objectType identity (basename, any subfolder, letter case ignored).**
  A `name` matching an existing objectType in another subfolder or only by
  letter case is refused with the on-disk paths before anything is written,
  in dry-run, `--preview` and `validate-recipe` as well as apply; only an
  exact re-declaration (same folder, same case) is still a `SKIP`. Before,
  a case variant `SKIP`ped or created a duplicate depending on the host's
  filesystem, and the same name in another folder created a duplicate on
  every host. **Previously accepted inputs are now refused:** case-variant
  or other-folder re-declarations; a `name` that is not one path segment or
  a `folder` that escapes `objectTypes/` (apply used to write above the
  project root); an empty or `null` `folder`, which used to mean the root;
  two entries with the same name, letter case ignored, in
  any folder; and an
  `addInstVars` `type` that matches only by case or names more than one
  file. The dry-run log no longer prints ts-def `UPDATE` lines for a
  skipped type, which apply never wrote (#274).
- **MCP "not found" and startup hints no longer name a script that does
  not exist.** `read-template-scope` and `read-sid-registry` told you to
  run `npm run generate-c3`, which `package.json` has never defined; they
  now say `Run 'regenerate' to generate it.`, and the startup
  auto-generation failure names the `regenerate` MCP tool and
  `construct3-chef generate --project-dir <root>`. A new test fails when
  any `npm run <name>` in `src/` is not a `package.json` script (#286).
- **Recipe builders now write function params and calls the way the C3
  editor saves them.** Function parameters built by `function-block`,
  `custom-ace-block` and `patch-function-block`'s `addParam` carry
  `comment: ""`; a `call` or `custom-action` with `params: []` writes no
  `parameters` key (#317); and the `call` shorthand keeps a boolean param
  a native boolean instead of writing `"true"` / `"false"` (#322). Sheets
  already written are not rewritten; only a newly applied recipe changes.
- **`generate` / `regenerate`: the scripts, DSL and layout-summary generators
  no longer delete their existing `extracted/` outputs when a run fails
  partway** (a malformed sheet, layout or manifest). They now compute every
  output before writing, then write them and delete only the orphans
  (#309).
- **A project without `scripts/importsForEvents.ts` (or with no `scripts/`
  folder at all) now generates.** MCP `regenerate`, CLI `generate`, and the
  apply / scaffold / rename paths that regenerate afterwards no longer fail
  with ENOENT; the missing file means zero imports (#309).
- **`apply-recipe` `objectTypes` / `addInstVars` now work on a project without
  `scripts/ts-defs/instanceTypes.d.ts` or `objects.d.ts`.** Each missing file
  is skipped with a `SKIP` line instead of failing with ENOENT; chef never
  creates ts-defs (the C3 editor writes them). The library functions
  `updateInstanceTypes`, `updateObjects` and `processAddInstVars` likewise
  skip and log instead of throwing (#309).
- **`scaffold-sprite` (CLI and MCP) now finds its `--source` objectType in
  any `objectTypes/` subfolder.** It looked only at the flat
  `objectTypes/<source>.json`, so a source C3 had filed under a subfolder
  (`images/Sprite2`, `tiles/JPEGTileBackground`) failed as "not found". The
  clone is still written flat. The lookup also refuses three inputs that
  used to be accepted: a name that matches only when letter case is ignored
  (accepted on Windows only; the error names the on-disk spelling, so the
  result no longer depends on the host filesystem), a name present in
  more than one `objectTypes/` location (the error names every file), and
  editor-local names such as
  `Ghost.uistate` or `tsconfig`, which now report "not found"
  ([#294](https://github.com/GenvidTechnologies/construct3-chef/issues/294)).

- **MCP recipe tools now seed new SIDs from the configured `extractedDir`.**
  On a project whose `construct3-chef.config.json` sets `extractedDir`,
  `validate-recipe`, `apply-recipe`, the op tools and the workflow tools read
  `sid-registry.txt` from the default `extracted/` instead, so they failed with
  "SID registry not found", or seeded from a stale leftover registry. The CLI
  was already correct
  ([#289](https://github.com/GenvidTechnologies/construct3-chef/issues/289)).

- **CLI subcommands now report a handler failure as one `Error: <message>`
  line on stderr (exit 1)** instead of a raw stack trace or a yargs help dump.
  Argument errors (unknown flag, missing option, bad `choices` value) still
  show yargs' usage. `server` startup failures now carry the `Error:` prefix
  too ([#266](https://github.com/GenvidTechnologies/construct3-chef/issues/266)).

- **`renameSymbols`' empty-`from` error message no longer starts with
  `Error: `** (library callers of the barrel-exported function see the changed
  text; the CLI adds the prefix itself)
  ([#266](https://github.com/GenvidTechnologies/construct3-chef/issues/266)).

- **`rename-symbol` now validates every modified sheet before writing any**,
  so a refused rename leaves every sheet unchanged (earlier sheets were
  previously already written when a later one failed editor validation).
  `--dry-run` now reports the same editor-validation failure the real run
  would, where it used to print "Dry run complete"; `--preview` refuses before
  printing any diff; and the error names the sheet by its project-relative
  path in every mode (apply used to print the absolute path)
  ([#283](https://github.com/GenvidTechnologies/construct3-chef/issues/283)).

- **The MCP read tools `read-dsl`, `read-dsl-index`, `read-event-sids`,
  `read-scripts`, `resolve-anchor` and `read-layout` now refuse a `sheet` or
  `layout` argument that escapes `eventSheets/` or `layouts/`**, with
  `Invalid sheet path '<x>' — must stay within eventSheets/` (or the `layout`
  equivalent), before reading or checking any file. A value such as `../secret`
  could previously read a JSON file outside the project, probe whether one
  existed, or mark the read surface stale and move the project's `txId`
  ([#275](https://github.com/GenvidTechnologies/construct3-chef/issues/275)).

## [2.1.0] - 2026-10-19

### Added

- **`planSpriteImageCopies(imagesDir, sourceObjectType, targetName)` and the
  `ImageCopyPlan` type** are exported from the barrel. They plan the copy of
  exactly the images the source objectType owns, as c3source's
  `deriveExpectedImages` derives them
  ([#262](https://github.com/GenvidTechnologies/construct3-chef/issues/262)).

### Deprecated

- **`discoverAndPlanImageCopies` is deprecated** in favour of
  `planSpriteImageCopies(imagesDir, sourceObjectType, targetName)`. It is still
  exported, with unchanged behaviour
  ([#262](https://github.com/GenvidTechnologies/construct3-chef/issues/262)).

### Fixed

- **The MCP server's project `txId` no longer moves on a directory event alone
  ([#284](https://github.com/GenvidTechnologies/construct3-chef/issues/284)), or
  on the first read of a long-unread file on Windows
  ([#290](https://github.com/GenvidTechnologies/construct3-chef/issues/290)).**
  Bumps `@genvidtech/mcp-utils` to `^0.12.0` and sizes the watcher's baseline to
  the project, with editor-local content ignored in it. The watcher now logs its
  baseline summary, and a warning if the baseline is incomplete, to stderr at
  startup
  ([#296](https://github.com/GenvidTechnologies/construct3-chef/issues/296)).
- **The `insert-actions` `id` shorthand now writes a native boolean param as a
  native JSON boolean** (`true`/`false`) instead of the string `"true"`/`"false"`,
  matching what C3 stores. Numbers and expressions are still written as strings
  ([#285](https://github.com/GenvidTechnologies/construct3-chef/issues/285)).
- **`scaffold-sprite` (CLI and MCP) now copies, and refuses over, exactly the
  source objectType's own images.** Previously the `<source>-*.png` name-prefix
  glob also copied sibling images under a longer name, and missed the
  single-image form (tiled background, 9-patch, tilemap) and non-PNG images.
  Each image keeps its own extension, and the existing-target guard uses the
  same set
  ([#262](https://github.com/GenvidTechnologies/construct3-chef/issues/262)).
  Two refusals are new. When `images/` exists, a source frame whose `fileType`
  c3source does not map (anything but PNG, JPEG, SVG or WebP) now fails the
  scaffold with an error instead of silently copying nothing for it. A source
  JSON that does not parse now errors before the existing-target check, so it
  is reported even when the target also exists.

- **MCP mutation tools no longer move their own returned `txId` or mark
  `extracted/` stale through the change events of the files they write.**
  (The parent-directory event of a write inside a subfolder and the first read
  of a long-unread file are handled by the mcp-utils 0.12 entry above.) Every watched path a mutation
  call writes (`apply-recipe` and the op tools, the workflow and layer tools,
  `sync-project`, `sync-addon-metadata`, `scaffold-layout`, `scaffold-sprite`)
  is now registered with the file watcher immediately before its write, and
  re-registered at the end of the call, because `suppress()` alone does not
  catch the late events of synchronous writes. A client that sent one call's
  `txId` to the next was being rejected for the server's own writes
  ([#277](https://github.com/GenvidTechnologies/construct3-chef/issues/277)).
  `sync-addon-metadata` now registers `project.c3proj`.
  Additive public API: `runSync` takes an optional fifth parameter
  `{ beforeWrite?(absPath) }`, and `syncAddonMetadata`'s options gain
  `beforeWrite?`; each fires immediately before the write and only when it
  writes.

- **A CLI or library apply now regenerates all six `extracted/` outputs.**
  `apply-recipe`, `apply-op`, `remove-layer` and `rename-symbol` on the CLI, and
  `applyParsed` and `regenerateExtracted` in the library, used to run only the
  scripts and DSL generators (plus layout summaries when a layout was touched), so
  `extracted/` could differ from a full regeneration. They now run every
  generator, as the MCP path already did: `sid-registry.txt`,
  `template-scope.txt` and `global-layers.txt` are kept current, and the layout
  summaries are refreshed after an addInstVars-only apply
  ([#256](https://github.com/GenvidTechnologies/construct3-chef/issues/256)).
  **Behaviour change:** each CLI apply now scans the project six times instead of
  two or three, and rewrites those three files on every run.
  `regenerateExtracted`'s `withLayouts` parameter is deprecated and ignored.

- **A regeneration failure after an apply or rename now says the source was
  written.** When `apply-recipe`, `apply-op`, `remove-layer` or `rename-symbol`
  wrote its source files and then failed to regenerate `extracted/`, it printed
  a raw error with no sign that the source had changed. The error now reads
  `Regenerating <extractedDir>/ failed after writing <N> source file(s): …` and
  names `construct3-chef generate` as the recovery step; the original error is
  kept as its `cause`
  ([#256](https://github.com/GenvidTechnologies/construct3-chef/issues/256)).

- **`scaffold-sprite` now regenerates `extracted/` by default, on both the CLI
  and the MCP tool.** It used to leave `extracted/` untouched, so
  `sid-registry.txt` omitted the new objectType's SIDs. `--no-regenerate`
  (CLI) and `regenerate: false` (MCP) skip the regeneration; the CLI used to
  reject `--no-regenerate` as an unknown argument. With `regenerate: false` the MCP
  tool now marks `extracted/` stale, so read tools warn until the next
  regenerate
  ([#256](https://github.com/GenvidTechnologies/construct3-chef/issues/256)).

- **`read-sid-registry`, `read-template-scope` and `list-global-layers` now warn
  when their `extracted/` output is older than the project source.** This
  happens, for example, after a CLI apply made before the server started; they
  used to return the stale content silently
  ([#256](https://github.com/GenvidTechnologies/construct3-chef/issues/256)).

- **An MCP mutation called with `regenerate: false` now marks `extracted/`
  stale.** `apply-recipe`, the workflow and layer tools, and `scaffold-layout`
  wrote source without regenerating and still left `extractedDirty` false, so
  read tools served the old `extracted/` with no warning until something else
  noticed. A successful call with `regenerate: false` now sets the flag; a
  refused call still leaves it untouched
  ([#256](https://github.com/GenvidTechnologies/construct3-chef/issues/256)).

- **A refused `apply-recipe` now writes nothing.** Apply used to write each step
  as it went, so a refusal at a later step (a bad layout op, an editor-validation
  or custom-action failure on a sheet) left the earlier objectTypes, layouts and
  sheets on disk. Apply now computes every step in memory and writes only once all
  of them have succeeded
  ([#278](https://github.com/GenvidTechnologies/construct3-chef/issues/278),
  [#279](https://github.com/GenvidTechnologies/construct3-chef/issues/279)).
  Only a file-system error during those writes (for example a read-only file)
  can still leave the earlier files of the same apply written.
  **Behaviour change:** a refused `apply-recipe` (CLI or MCP) writes no file;
  new folders are created only when the apply succeeds; and a refused apply's
  log no longer prints the step lines that came before the error.
  `validate-recipe` and dry-run output are unchanged.

- **A failed MCP mutation now reports what it may have written.** When an MCP
  mutation (`apply-recipe`, the op tools, the workflow/layer tools,
  `scaffold-layout`, `scaffold-sprite`) fails after it may have written source
  files, it now moves the txId (the error response carries the new token) and
  marks `extracted/` stale. A failure that wrote only `project.c3proj` moves the
  txId only; a failure before any write changes neither. A `regenerate` failure
  marks `extracted/` stale without moving the txId
  ([#255](https://github.com/GenvidTechnologies/construct3-chef/issues/255)).
  **Behaviour change:** before, only a cancelled call moved the txId or marked
  `extracted/` stale, so an error response could now carry a newer txId than the
  one the client sent, and a failed `regenerate` now marks `extracted/` stale.
  Also adds the optional `ApplyOptions.beforeSourceWrite(absPath)` hook, called
  with the absolute path immediately before each source write (additive public
  API).

- **Recipe `files`/`layouts` keys now have one canonical, case-insensitive identity.**
  **Behaviour change:** these recipes are now rejected. (1) Two spellings of one
  key (`"a"` and `"eventSheets/a.json"`, or a `\` and a `/` form) used to
  collapse silently; `validateRecipe` now reports one error per group naming
  every spelling ([#252](https://github.com/GenvidTechnologies/construct3-chef/issues/252)).
  (2) Keys, and cross-layout field values (`from`, `sourceLayout`,
  `templatesLayout`, `targets[].layout`), containing `..`, an absolute or
  drive-letter path, or an empty name are rejected, as are a key ending in `/`,
  a `:` in any segment (an NTFS alternate data stream on Windows, a literal
  name elsewhere), and a segment made only of dots and spaces (`.. `, `...`),
  which Windows strips to `.`/`..` ([#273](https://github.com/GenvidTechnologies/construct3-chef/issues/273)).
  (3) A key that matches an existing sheet or layout only when letter case is
  ignored is refused against the disk, on every host and in dry-run too, and a
  CREATE target matching an existing file that way is refused with
  `(on disk: …)` ([#253](https://github.com/GenvidTechnologies/construct3-chef/issues/253)).
  (4) A `files` array, or any non-object `files`/`layouts` section, now reaches
  its validation error. (5) Op-template keys that render to one key throw at
  substitution. Layout SIDs now seed from normalized keys. The exported
  `normalizeRecipePaths` keeps its signature but now **throws** on a collision.
  The public `normalizeFileKey`/`normalizeLayoutKey` now return the canonical
  form for backslash, `./`, `//` and `.JSON` inputs.
  See ADR [0046](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0046-recipe-and-scaffold-paths-have-one-canonical-case-insensitive-identity.md).
- **`scaffold-layout` and `scaffold-sprite` compare names with letter case
  ignored.** **Behaviour change:** a case-only name conflict is now refused and
  names the on-disk spelling; `output-exists` uses the exact name on disk. Part
  of [#260](https://github.com/GenvidTechnologies/construct3-chef/issues/260) (item 3), which stays open.

- **The `.dsl.idx.txt` header now names commands that exist.** It told readers to
  regenerate with `npm run generate-dsl`, a script that has never existed. It now
  names the CLI `construct3-chef generate --only dsl` and the `regenerate` MCP
  tool. Regenerating `extracted/` changes line 2 of every index file
  ([#246](https://github.com/GenvidTechnologies/construct3-chef/issues/246)).
- **`scaffold-layout --no-regenerate` now works.** It was rejected as an unknown
  argument; `--regenerate=false` is also accepted
  ([#261](https://github.com/GenvidTechnologies/construct3-chef/issues/261)).
- **CLI `scaffold-layout` now resolves `--source` and `--out` against the project
  root and keeps them within `layouts/`.** **Behaviour change:** they were
  resolved against the current directory. An out-of-tree `--out` or an
  event-sheet `--source` used to write outside the project or corrupt it; both
  are now rejected, and missing output folders are created
  ([#259](https://github.com/GenvidTechnologies/construct3-chef/issues/259)).
- **CLI `scaffold-sprite` rejects names and sources containing path separators
  or `..`** (including a subfolder `--source` such as `images/Sprite`), works
  without an `images/` folder, and prints `Source objectType not found: …`
  instead of a stack trace. On both scaffold commands a rejection is one
  message line, and any other error prints one `Error: <message>` line instead
  of a stack or help dump; success lines use `/` separators on Windows,
  and the MCP scaffold tools render not-found and success paths normalized and
  relative to the project root
  ([#259](https://github.com/GenvidTechnologies/construct3-chef/issues/259)).
- **The post-apply reminder now names a command that exists.** After
  `apply-recipe`, the CLI output and the MCP tool result both told you to run
  `npm run sync-c3proj`, a script this package does not define. The reminder now
  points at `sync-project`, which is available as the `construct3-chef sync-project`
  CLI subcommand and as the `sync-project` MCP tool
  ([#240](https://github.com/GenvidTechnologies/construct3-chef/issues/240)).
- **The post-apply `sync-project` reminder now appears only when it applies.**
  `apply-recipe` printed it after every apply, including recipes that only
  modified existing files, and the four workflow tools (`extract-template`,
  `templatize-in-place`, `clone-replica-to-layouts`,
  `replace-instance-with-replica`) returned it every time. It now appears
  only when the apply created a file that `project.c3proj` must register: a
  new objectType or a new event sheet
  ([#245](https://github.com/GenvidTechnologies/construct3-chef/issues/245)).
- **A recipe `files` entry with `"create": true` whose event sheet already
  exists is now refused instead of silently overwriting it.** The refusal
  applies to apply, `--dry-run`, `--preview` and the MCP `validate-recipe`,
  `apply-recipe` and op tools alike. It raises one error listing every such
  path, and nothing is written, including any objectType or layout change in
  the same recipe. To edit an existing sheet, give its `files` entry an ops
  array. A recipe that previously succeeded by overwriting a sheet now fails
  ([#249](https://github.com/GenvidTechnologies/construct3-chef/issues/249)).
- **`scaffold-layout` and `scaffold-sprite` now refuse to overwrite existing
  project files.** On both the CLI and the MCP tools, the scaffold is refused
  (CLI exit 1, MCP error result) and nothing is written when the output path
  already exists, when a layout with the same file name or an objectType with
  the same name already exists in another folder, or when an image the sprite
  scaffold would copy already
  exists. The error lists every conflicting path. Previously they silently
  overwrote the existing file
  ([#254](https://github.com/GenvidTechnologies/construct3-chef/issues/254)).
- **`sync-project` now records the `type` the C3 editor writes for more file
  extensions.** A new entry under `files/` used to get `application/octet-stream`
  for anything outside a 10-entry local table. Its `type` now comes from
  `@genvidtech/c3source`'s `fileTypeForName`, so `.jpg`/`.jpeg` get `image/jpeg`,
  `.webp` `image/webp`, `.gif` `image/gif`, `.svg` `image/svg+xml`, `.mp4`
  `video/mp4`, `.mp3` `audio/mpeg`, `.m4a` `audio/mp4`, and `.js`
  `application/javascript`. **Behaviour change:** `.plist` now gets
  `application/octet-stream`, which is what the editor records, instead of
  `text/xml`. Only newly added entries are affected; existing entries keep their
  recorded `type`. A file whose whole name is an extension (such as a file
  named `.jpg`) is now typed by that extension rather than falling back to
  `application/octet-stream`. `MIME_MAP` is deprecated in favour of c3source's
  `EXTENSION_FILE_TYPES` and is now that same object, so writing to it changes
  c3source's table for every importer in the process. The `@genvidtech/c3source`
  floor is raised to `^2.1.0`
  ([#236](https://github.com/GenvidTechnologies/construct3-chef/issues/236)).

## [2.0.0] - 2026-09-18

### Added

- **`validate-addons` gains `--skip-gate <families>`**, a comma-delimited
  deny-list over its four structural finding families (`metadata`,
  `integrity`, `package-consistency`, `lang`) that exempts a named family
  from the CLI exit code without dropping its findings from the report — all
  four families still gate by default, so no existing invocation changes
  behavior. Reports also gain a per-family breakdown line after the header on
  both surfaces. A deny-list was chosen over an allow-list because the
  latter silently stops gating any family added after the invocation was
  written; a deny-list gates a new family automatically. The MCP tool gets
  the same breakdown line but no gate parameter, since it has no exit code to
  control.
  ([#220](https://github.com/GenvidTechnologies/construct3-chef/issues/220),
  ADR [`0038`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0038-validate-addons-deny-list-family-gating.md))
- **A `Changelog Notice` CI check now runs on every PR.** It flags a PR that
  carries a user-visible change but adds no `## [Unreleased]` entry.
  "User-visible" is a deny-list: exempt only when the Conventional-Commit
  type is one of `docs`/`style`/`test`/`chore` **and** the PR touches no
  `src/` file — a `!` breaking marker always gates. A deny-list was chosen
  over an allow-list for the same reason as `--skip-gate` above: an
  allow-list silently stops gating any commit type introduced after it was
  written, while a deny-list keeps gating it automatically. Opt out with a
  PR-body line `Changelog: none — <reason>`; the reason is mandatory. The
  check is advisory — it does not block a merge.
  ([#218](https://github.com/GenvidTechnologies/construct3-chef/issues/218),
  ADR [`0039`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0039-changelog-notice-workflow-deny-list.md))

- **The MCP server gains `--discover-projects`**, opt-in multi-root
  auto-discovery. With the flag, a launch given no explicit `--project-dir`
  registers *every* directory discovery finds carrying a `project.c3proj`,
  rather than treating two or more as an ambiguity error. It is opt-in
  because that error currently falls back to cwd, and adopting the plural by
  default would silently turn an existing single-root launch into N
  registered projects. An explicit `--project-dir` or `C3_PROJECT_DIRS`
  still wins with unchanged precedence, and every case other than "two or
  more discovered" routes through the same code as before. A discovery
  launch that finds two or more roots **requires** `--default-project` and
  fails naming the candidates, because the first registered context would
  otherwise silently become the default and discovery order is not a
  meaningful ranking.
  ([#216](https://github.com/GenvidTechnologies/construct3-chef/issues/216),
  ADR [`0040`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0040-opt-in-multi-root-discovery.md))

- **One MCP server process now hosts N Construct 3 project roots.** Every tool
  call still targets exactly one project — there is no fan-out and no
  cross-project operation, by explicit design constraint. Roots are fixed at
  launch, resolved by precedence: repeated `--project-dir [<id>=]<path>` (the
  `server` subcommand only — the global `--project-dir` stays a plain string
  everywhere else) > `C3_PROJECT_DIRS` (`path.delimiter`-separated) >
  `C3_PROJECT_DIR` (unchanged) > `resolveRootFolder` marker discovery
  (unchanged) > cwd, plus an optional `--default-project <id>`. An explicit
  `<id>=` prefix always wins over derivation; a derived id is the sanitized
  basename of the root, deduped with a `-2`/`-3` suffix plus a stderr warning
  on collision. Project ids must satisfy `isValidProjectId` — non-empty, no `:`
  (reserved as the txId separator), no whitespace; see the id-validation entry
  under **Changed**, which widened this rule before either shipped. **An operator who supplies zero or one spec sees no behaviour
  change** — that path routes through the exact pre-#212 `resolveRootFolder`
  call, byte-for-byte, including its cwd-fallback stderr warning.
  ([#212](https://github.com/GenvidTechnologies/construct3-chef/pull/212),
  closes [#95](https://github.com/GenvidTechnologies/construct3-chef/issues/95),
  ADR [`0034`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0034-mcp-server-multi-project-support.md))
- **`list-projects`** — enumerates the registered projects (id, root,
  `extractedDir`, which one is default). It is the sole tool kept on the plain
  registration path rather than the per-project one every other tool now
  carries, since it reports on the registry itself rather than belonging to
  one project.
  ([#212](https://github.com/GenvidTechnologies/construct3-chef/pull/212))

### Changed

- **Three breaking changes to the MCP tool surface**, all from the
  multi-project support above:
  1. Every project-scoped tool schema gains an optional `project` parameter
     (described as `Project id (see list-projects). Omit for the default project.`).
     Selection is always by **id**, never by path — a selector naming an
     unregistered id, including anything that merely looks like a path
     (`"../other"`, `"C:/tmp"`), returns an error enumerating the known ids
     rather than being opened as a root. `--project-dir` is operator-set at
     launch; a tool parameter is model-set, so the two are deliberately not
     symmetric.
  2. **The `txId` wire format changed from a bare integer to a composite
     `<projectId>:<counter>` string — a txId obtained from `1.2.0` is not
     valid against this server.** This is not cosmetic: under multi-project,
     two projects sitting at the same counter value is the common case, not
     an edge case, since both start at 0 — a bare integer minted for project
     alpha would be silently accepted against project beta. Rejections now
     carry the current token as a `txId: <current>` footer.
  3. **Every op tool is renamed `op-<opName>` → `op-<projectId>_<opName>` — for
     the default project too**, not only for newly-registered ones. `_` is
     the separator because op names match `/^[a-z0-9][a-z0-9-]*$/i` and
     project ids allow `-`, so `op-<id>-<name>` would be genuinely ambiguous.
     `list-ops` moved out of `OpsRegistry` into a normal project-scoped tool.
  **Zero npm barrel exposure**, worth stating plainly because `feat!` suggests
  otherwise: `ProjectContext`, `ProjectRegistry`, `txToken.ts`, and
  `launchConfig.ts` are all off `src/index.ts`, so this is a **minor** bump for
  the published *library* — consumers importing `@genvidtech/construct3-chef`
  are unaffected. Only MCP clients break.

  A v1 limit worth stating rather than discovering: startup validation and
  auto-generation still run for the **default project only**, so a
  non-default project's `extracted/` may be stale at launch until
  `regenerate` is run against it. The tools work regardless — they report
  staleness rather than silently serving stale output.
  ([#212](https://github.com/GenvidTechnologies/construct3-chef/pull/212),
  closes [#95](https://github.com/GenvidTechnologies/construct3-chef/issues/95),
  ADR [`0034`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0034-mcp-server-multi-project-support.md))
- Bumped `@genvidtech/mcp-utils` to `^0.9.0`. Verified inert for chef today —
  the full `dist/` diff is a `walkFiles` docstring path fix, a
  `resolveRootFolder` reimplementation over a new plural
  `resolveRootFolders` with a byte-identical ambiguous-discovery error
  message, and two purely additive exports (`resolveRootFolders`,
  `txToken`). See `wiki/process/leaf-dependency-ledger.md`'s `0.9.0` entry
  for why the new `txToken` module is not adopted in this bump
  ([#217](https://github.com/GenvidTechnologies/construct3-chef/issues/217)), and
  what `resolveRootFolders` unblocks
  ([#216](https://github.com/GenvidTechnologies/construct3-chef/issues/216)).

- **Breaking: project ids are now validated against the shared wire-format
  rule, not a local `:`-only check.** `ProjectRegistry.add` routes through
  `@genvidtech/mcp-utils`' `isValidProjectId`, so an id must be non-empty and
  contain no `:` **and no whitespace**. Previously chef accepted ids like
  `al pha` (and the empty string) and minted composite txId tokens —
  `al pha:0` — that upstream's `parseTxToken` rejects, leaving a chef-minted
  token unparseable by the other named consumer of that wire format,
  `c3-domain-manager`. Launching `--project-dir "my id=/path"` now fails at
  startup with a message naming the constraint, instead of succeeding and
  producing cross-repo-unparseable tokens.

  > **Only the explicit `<id>=<path>` form is affected.** A bare path is
  > sanitized to `[a-z0-9-]`, so `--project-dir "/games/My Game"` is unchanged
  > and still yields `my-game`.

  Adopting upstream's txToken **codec** (as opposed to its id rule) was
  deferred at the time this rule shipped, gated on
  [mcp-utils#25](https://github.com/GenvidTechnologies/mcp-utils/issues/25);
  see the codec-adoption entry below for how that gate resolved.
  ([#217](https://github.com/GenvidTechnologies/construct3-chef/issues/217),
  ADR [`0036`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0036-project-id-guard-uses-the-upstream-wire-format-rule.md))

- **Breaking: the txId parser now rejects four input shapes it previously
  accepted or silently mangled, and one of those was a genuine bug fix.**
  `src/mcp/txToken.ts` no longer parses the composite `<projectId>:<counter>`
  token itself — it now imports `@genvidtech/mcp-utils`' `parseTxToken`,
  bumped to `^0.10.0`, which surfaces *why* a token failed to parse instead
  of returning a bare `null` (the gate the prior entry named). Rejections are
  rendered through a new `renderParseFailure(token, reason)`, parameterized
  on the whole token rather than its split halves, so chef never re-derives
  upstream's split point locally. Of the four newly-rejected shapes, only one
  is a disposition change — a token accepted before is rejected now:
  - **`"alpha:05"` is now rejected** (leading zeros aren't a canonical
    integer representation) — previously accepted as counter `5`.
  - `"alpha:5:6"` is now rejected with the correct diagnostic — upstream
    splits at the **first** `:`, chef's retired parser at the **last**; both
    already rejected this shape, but for different reasons.
  - `"al pha:5"` is now rejected with a message naming the actual defect
    (whitespace in the project id) instead of a stale one that named a
    project id — `al pha` — that no registry can hold, since
    `ProjectRegistry.add` has required a valid id since the entry above.
  - **Fixes [#221](https://github.com/GenvidTechnologies/construct3-chef/issues/221):**
    `"alpha:9007199254740993"` (above `Number.MAX_SAFE_INTEGER`) is now
    rejected instead of silently truncated to `9007199254740992`. The
    truncation could never produce a false *accept* — a truncated value
    can't coincide with a live counter, since real counters stay small — but
    it accepted input it should have rejected.
  ([#217](https://github.com/GenvidTechnologies/construct3-chef/issues/217),
  ADR [`0037`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0037-adopt-upstream-txtoken-codec-and-make-the-no-wrapper-decline-permanent.md))

### Fixed

- **MCP chef config is now launch-fixed per project context.** The
  `navigation-graph` tool resolved its nav convention from a fresh
  `loadChefConfig(ctx.root)` on **every call**, while every other consumer read
  `ctx.config` — loaded once per context by `createProjectContext`. The handler
  now reads `ctx.config` like the rest. Two consequences worth stating rather
  than discovering: editing a project's `construct3-chef.config.json` **while the
  MCP server is running** no longer changes the `navigation-graph` result
  mid-session (it never changed `extractedDir` or `ops.dir`, which are wired into
  the file watcher and `OpsRegistry` at launch — that asymmetry was the defect);
  and the per-call reload passed no `overrides` argument, which
  `createProjectContext` merges, so the two paths were not guaranteed to agree
  even in principle. Restart the server to pick up a config edit.
  ([#211](https://github.com/GenvidTechnologies/construct3-chef/issues/211),
  ADR [`0035`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0035-mcp-chef-config-is-launch-fixed-per-context.md))

  > `DEFAULT_CHEF_CONFIG` is deliberately **not** unified along with it. Its use
  > by the `__setProjectRoot`/`__resetTestState` test seams is defended by the
  > comment above `__setProjectRoot`, so changing it would alter test-harness
  > behaviour rather than production behaviour.

## [1.2.0] - 2026-08-25

### Changed

- **Consumer-visible rename on the MCP `docs:///` resource.** `exposeDocs` is now
  pointed straight at the `wiki/` tier and walks it recursively, so every document
  surfaces under its **real path relative to `wiki/`** rather than a bare stem —
  `docs:///cli` becomes `docs:///reference/cli`, and `1.1.0`'s `docs:///TOC`
  becomes `docs:///index` (which now returns `wiki/index.md`, the wiki's own table
  of contents). The served set is a **rule, not a number**: every tracked `*.md`
  under `wiki/`, at its real relative path. Two consequences beyond the rename —
  the set is now enumerable through `resources/list` (upstream registers a real
  `list` callback backing a `docs:///{+path}` RFC 6570 reserved-expansion
  template), and pages the retired local generator filtered out as `RESERVED`
  (`index.md`/`log.md` at any level) are now readable. **Anything addressing a
  `docs:///` name from `1.1.0` must be repointed.**
  ([#207](https://github.com/GenvidTechnologies/construct3-chef/issues/207),
  closes [#200](https://github.com/GenvidTechnologies/construct3-chef/issues/200),
  ADR [`0033`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0033-mcp-docs-resource-serves-wiki-directly.md))

  > The resolvable form is `@construct3-chef:docs://<path>`
  > (`@server:protocol://resource`). A bare `construct3-chef://docs` transposes
  > server and protocol and has never resolved, independently of this change.

- Bumped `@genvidtech/mcp-utils` to `^0.8.0`, adopting the `docsDir`, `recursive`,
  and enumerable-`list` capabilities behind the change above
  ([mcp-utils#15](https://github.com/GenvidTechnologies/mcp-utils/issues/15)).
  This was the explicit retirement condition ADR
  [`0029`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0029-flat-docs-alias-generated-into-the-tarball.md)
  named for itself; that ADR is now **superseded**, and the machinery it
  introduced — `scripts/gen-docs-alias.mjs`, its test, the `docs:alias` npm
  script, and the `prepack`/`postpack` steps — is deleted. The docs resource is
  no longer pack-time-only: it serves identically from a source checkout and an
  installed package. ([#208](https://github.com/GenvidTechnologies/construct3-chef/pull/208))

- **Packaging:** `package.json`'s `files` now ships `wiki` and `raw` in place of
  `docs`. The `docs/` documentation tier was consolidated into `wiki/` and
  retired; `wiki/` is this repo's only documentation tier.
  ([#194](https://github.com/GenvidTechnologies/construct3-chef/pull/194),
  [#197](https://github.com/GenvidTechnologies/construct3-chef/pull/197), ADR
  [`0028`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0028-documentation-consolidated-into-the-wiki-tier.md))

### Fixed

- **C3 source JSON is written with no trailing newline**, matching what the C3
  editor itself writes — every file in the pinned canonical fixture ends at its
  closing `}`/`]`. Applies to all `eventSheets/`, `layouts/`, and `objectTypes/`
  writes on **both** surfaces, which now route through a single shared
  `writeSourceJson` helper instead of re-deriving the form at each call site.
  `project.c3proj` is unaffected — it already emitted no trailing newline through
  c3source's `writeProjectManifest`. This **reverses** the previously documented
  two-form rule under which event-sheet and layout writes appended a newline, so a
  project re-synced with this version will show a one-byte diff on each rewritten
  source file. `extracted/` is unchanged and keeps its trailing newline — it is
  chef's own read surface, not C3 source.
  ([#195](https://github.com/GenvidTechnologies/construct3-chef/issues/195), ADR
  [`0030`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0030-c3-source-json-written-without-a-trailing-newline.md))

- The MCP `docs:///` resource served **zero** documents and threw `ENOENT` on
  every read between the `docs/` → `wiki/` consolidation and the adoption above.
  `exposeDocs` resolved a hardcoded, flat, non-recursive `<packageDir>/docs`, so
  retiring that directory silently emptied the resource. **The regression never
  reached a release** — `1.1.0` predates the consolidation — and was closed
  first by a pack-time alias generator and then, definitively, by the upstream
  adoption above; a consumer upgrading from `1.1.0` sees only the rename recorded
  under **Changed**, never the gap.
  ([#198](https://github.com/GenvidTechnologies/construct3-chef/issues/198))

### Documentation

- Repointed every intra-repo link that resolved through the retired
  `genvid-holdings` GitHub organization to its canonical `GenvidTechnologies`
  target, and added `test/retiredOrgLinks.test.ts` to guard the class against
  recurrence. Matching is on the **URL form** rather than the bare token, so
  "formerly …" provenance prose stays intact and needs no exclusion — a pointer
  exists to resolve, whereas rewriting the prose would make the sentence false.
  ([#203](https://github.com/GenvidTechnologies/construct3-chef/issues/203), ADR
  [`0032`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0032-retired-org-link-targets-are-repointed-prose-is-not.md))

- Documented the `list-global-layers` MCP tool and the `global-layers.txt` report
  format in `wiki/reference/generators.md`, and extended the README inventory
  guard (`test/readmeCommandInventory.test.ts`) to cover the MCP tool tables. The
  generator count in the README's `regenerate` row is now **derived** from
  `GENERATORS.length` rather than restated by hand — it had silently drifted to
  five against six.
  ([#196](https://github.com/GenvidTechnologies/construct3-chef/issues/196),
  [#199](https://github.com/GenvidTechnologies/construct3-chef/issues/199), ADR
  [`0031`](https://github.com/GenvidTechnologies/construct3-chef/blob/main/wiki/decisions/0031-mcp-tool-inventory-guard-spans-two-modules.md))
## [1.1.0] - 2026-08-16

### Added

- `[strays]` — a detection-only stray-file report on `validate-project` and
  `sync-project`, both CLI and MCP. A stray is a file under one of the seven
  name-section roots that is neither a `.json` section item nor editor-local
  (e.g. `layouts/notes.txt`, a leftover `Level1.json.bak`). It is
  **informational by default** — the exit code is untouched unless the CLI's
  `validate-project` opts into `--fail-on-strays` (see below) — and sync never
  acts on it either way — a stray has no position in `project.c3proj` and can
  never acquire one. The report is project-wide and is **not** narrowed by
  `--section`, matching `[images]`. This offsets the quieting introduced by the
  c3source 2.0.0 item policy below, which made the section finders skip a stray
  where they used to crash on it. Adds one barrel-exported symbol,
  `reportStrayFiles`.
  ([#177](https://github.com/GenvidTechnologies/construct3-chef/issues/177), ADR 0023)
- `--fail-on-strays` — opt-in flag on the CLI's `validate-project` command that
  turns a non-empty `[strays]` set into a failing exit code. Off by default, so
  the report above stays informational until a project opts in. Composes with
  drift failure as two independent `process.exitCode = 1` statements rather
  than distinct exit codes. MCP `validate-project` gets no gating counterpart —
  exit-code gating is a CLI-only concern; `isError` is reserved for genuine
  tool failure, the same asymmetry `validate-addons` already had undocumented.
  `sync-project` is never gated on either surface, since a stray has no
  manifest position to clear.
  ([#183](https://github.com/GenvidTechnologies/construct3-chef/issues/183), ADR 0025)
- `sync-addon-metadata` — align `project.c3proj`'s `usedAddons` `version`/`author`
  with the bundled `.c3addon` packages. Ships as a CLI subcommand plus a dual MCP
  tool pair (`preview-addon-metadata-sync`, read-only; `sync-addon-metadata`,
  mutating) and is the addon cluster's first mutation — every prior addon tool is
  read-only. A mandatory `--direction` (`manifest-from-package` |
  `package-from-manifest`) names the source of truth; only `manifest-from-package`
  writes, since chef has no `.c3addon` writer. ([#153](https://github.com/GenvidTechnologies/construct3-chef/issues/153), ADR 0017)
- `GENERATORS`, `GeneratorEntry`, `GENERATOR_NAMES`, and `GeneratorName` are now
  exported from `src/c3/generators.ts` — a single source of truth for the six
  generators, replacing a module-private list in `cli.ts` and a hand-written one in
  `server.ts`. Additive, so not breaking, but note these are barrel-exported and
  therefore permanently supported. Consumers can now iterate the generator set
  rather than hard-coding it. ([#178](https://github.com/GenvidTechnologies/construct3-chef/issues/178), ADR 0022)

### Changed

- Bumped `@genvidtech/c3source` to `^2.0.0`, adopting its `.json` item policy — the
  layout and objectType finders now return only `.json` section items. This fixes
  **ten** unguarded `JSON.parse` sites with no code change: each would have thrown
  `SyntaxError` the first time a stray non-`.json` file appeared under `layouts/` or
  `objectTypes/`. The release's other breaking change (dotted extensions) was audited
  and is a verified non-event here — no `src/` module imports any affected symbol.
  ([#175](https://github.com/GenvidTechnologies/construct3-chef/issues/175), ADR 0021)
- **Behavior change on the `list-layouts` MCP tool:** a stray non-`.json` file under
  `layouts/` no longer appears in the tool's response. `list-layouts` renders finder
  output without parsing it, so it is the one consumer where the otherwise
  crash-fixing item policy is visible as an output change rather than a fix. Almost
  certainly the intended behavior — the tool's own description says "List all C3
  layout JSON files" — but it is user-visible. No CLI counterpart exists.
  ([#175](https://github.com/GenvidTechnologies/construct3-chef/issues/175))
- Bumped `@genvidtech/mcp-utils` to `^0.6.0`, adopting its `walkFiles` fix — which
  now guarantees every returned path is a regular file. ([#168](https://github.com/GenvidTechnologies/construct3-chef/issues/168), ADR 0020)
- Bumped `@genvidtech/mcp-utils` to `^0.7.0`, adopting **Layer 3** of
  `OptimisticWatcher` — a per-path content-fingerprint ledger (`ObservedState`)
  that collapses duplicate filesystem events for unchanged content. This fixes a
  **Windows/NTFS** defect where a single `writeFileSync` delivers two `fs.watch`
  events, so `txId` counted watcher events rather than logical changes; MCP
  clients using `txId` for optimistic concurrency saw it advance twice per write.
  Deletions still bump, and genuinely distinct writes still bump once each — only
  duplicates collapse. Adopted with **no `src/` change**: Layer 3 is on by default
  when `observed` is omitted, and `createSourceWatcher` omits it. Does not
  reproduce on Linux (one event per write), so the `ubuntu-latest` gate can
  neither observe the defect nor confirm the fix — coverage is instead a
  deterministic stub-factory test, per ADR 0027.
  ([#191](https://github.com/GenvidTechnologies/construct3-chef/issues/191), ADR 0027)
- Bumped the canonical `construct3-sample` fixture pin to `v0.7.0`. ([#147](https://github.com/GenvidTechnologies/construct3-chef/issues/147))
- **Behavior change on barrel-exported API:** file walks no longer return non-file
  entries (directories, and directory junctions on Windows), which were previously
  emitted and then crashed on use. Not semver-breaking — the old path threw
  `EISDIR`, so nothing could depend on it.
- `reportStrayFiles`' return type widened from `void` to `StrayFile[]`, carrying
  the full detected set alongside the rendering it already logged (which stays
  capped at 20 rows). Additive for the two realistic consumer shapes in this
  repo — call-and-discard, and assignment to a `(root: string) => void`-typed
  slot. ([#183](https://github.com/GenvidTechnologies/construct3-chef/issues/183), ADR 0025)

### Fixed

- `validate-project`, on both CLI and MCP, no longer surfaces a raw uncaught
  stack trace when `project.c3proj` cannot be read or parsed — that failure
  previously escaped uncaught, with no `[images]`/`[strays]` output at all. The
  CLI now prints the underlying error message to stderr and still reports
  `[images]`/`[strays]` (both manifest-independent) to stdout before exiting 1;
  the MCP tool folds the same reports into its `isError: true` response.
  ([#184](https://github.com/GenvidTechnologies/construct3-chef/issues/184), ADR 0025)
- `generate --only templates` no longer throws `ENOENT` on a project whose
  `extracted/` directory does not already exist. `generateTemplateScope` was the one
  generator of six that wrote its output file without first creating the output
  directory, so it worked only because `extractScripts` happened to run before it and
  created the directory as a side effect. The same applied to calling the
  barrel-exported `generateTemplateScope` directly. Every generator is now
  self-sufficient, so run order is presentational rather than a correctness
  constraint. ([#178](https://github.com/GenvidTechnologies/construct3-chef/issues/178), ADR 0022)
- Editor-local writes are no longer treated as source changes. An external edit to
  a `uistate/`/`ts-defs/` directory, a `*.uistate.json` sibling, or `tsconfig.json`
  no longer bumps `txId` or marks `extracted/` dirty. Filtered at the watcher
  factory, since `OptimisticWatcher.handleEvent` bumps `txId` before invoking the
  callback. ([#157](https://github.com/GenvidTechnologies/construct3-chef/issues/157), ADR 0018)
- Closed the remaining editor-local walk residue in `customAceIndex`'s families
  walk and `spriteScaffold`'s objectTypes walk. ([#161](https://github.com/GenvidTechnologies/construct3-chef/issues/161), ADR 0019)
- `discoverAndPlanImageCopies` skips non-file candidates instead of crashing on a
  directory named like an image. ([#163](https://github.com/GenvidTechnologies/construct3-chef/issues/163))
- `search`'s walks exclude editor-local files and non-regular entries, anchoring
  the predicate at the walk's *base* rather than the walked directory — a
  caller-supplied path can itself be the editor-local directory. ([#166](https://github.com/GenvidTechnologies/construct3-chef/issues/166), ADR 0020)

### Documentation

- Documented the three previously-undocumented addon commands and added a guard on
  the README's command inventory. ([#156](https://github.com/GenvidTechnologies/construct3-chef/issues/156))
- Cross-document citations are now name-based, and `docs/issue-triage.md` states
  what the `triaged` label does and does not assert. ([#162](https://github.com/GenvidTechnologies/construct3-chef/issues/162))
- Resolved two unresolvable cross-document section citations and recorded that a
  *bare* `§N` reference is the defect, not `§N` itself. ([#169](https://github.com/GenvidTechnologies/construct3-chef/issues/169))
- Recorded two further premise-failure shapes and the self-example grep trap. ([#174](https://github.com/GenvidTechnologies/construct3-chef/pull/174))
- Corrected the `keep()` predicate's site count, recorded that `CLAUDE.md`'s
  long-form sections are single physical lines, recorded c3source 1.9.0 in the
  leaf-dependency ledger, and stopped pinning a model version in the commit
  trailer. ([#167](https://github.com/GenvidTechnologies/construct3-chef/issues/167), [#171](https://github.com/GenvidTechnologies/construct3-chef/issues/171), [#170](https://github.com/GenvidTechnologies/construct3-chef/issues/170), [#158](https://github.com/GenvidTechnologies/construct3-chef/issues/158))
- Split `CLAUDE.md`'s version-by-version upstream-adoption narrative into `docs/leaf-dependency-ledger.md`, leaving the adoption posture in `CLAUDE.md` § "Leaf dependencies"; added the missing `@genvidtech/mcp-utils` 0.6.0 entry and retired a stale "current pin" claim. ([#172](https://github.com/GenvidTechnologies/construct3-chef/issues/172), ADR 0026)
- Recorded the `@genvidtech/mcp-utils` 0.7.0 entry in the leaf-dependency ledger —
  including a revert-confirm that found **no** overlapping local guard (proven by
  mutation rather than reasoned to) and the accepted gap that stub coverage proves
  the collapsing behaviour but not the native duplicate-delivery trigger. Added
  ADR 0027 on covering a Windows-only defect with cross-platform stub coverage,
  and an eighth grep trap in `CLAUDE.md`: a comment naming a symbol's *absence* is
  an exact match for it, so `grep -c` over source overcounts call sites.
  ([#191](https://github.com/GenvidTechnologies/construct3-chef/issues/191), ADR 0027)

## [1.0.0] - 2026-07-28

First stable release. From here, the `src/index.ts` barrel is semver-locked: removing
or renaming an exported symbol requires a major bump.

The headline of this cycle is the **`.c3addon` tooling cluster** ([#100](https://github.com/GenvidTechnologies/construct3-chef/issues/100)) — seven
read-only capabilities over bundled addon packages, all sharing one hybrid
extracted-dir→zip reader and rendering through shared formatters so the CLI and MCP
outputs stay byte-identical.

### Added

- `read-addon` — addon metadata and ACE listing, over a shared `.c3addon` reader
  exposing the `readAddonEntry` primitive that every sibling tool reuses rather than
  re-unzipping. ([#117](https://github.com/GenvidTechnologies/construct3-chef/issues/117), ADR 0008)
- `validate-addons` — bundled `.c3addon` ↔ `project.c3proj` `usedAddons` metadata
  mismatches and package-integrity failures ([#118](https://github.com/GenvidTechnologies/construct3-chef/issues/118)), extended with
  orphan/missing/duplicate package-consistency detection ([#119](https://github.com/GenvidTechnologies/construct3-chef/issues/119)) and a
  per-locale `aces.json`/`properties` ↔ `lang/*.json` consistency check ([#120](https://github.com/GenvidTechnologies/construct3-chef/issues/120), ADR 0009).
  A `--addon <id|path>` option scopes a run to one addon, so it also works against
  addon-development repos rather than only C3 projects.
- `list-addons` — one row per addon id reconciling bundled packages, `usedAddons`,
  and editor-only addons, classified bundled/editor-only/missing/orphan. Presents
  the same reconciliation `validate-addons` reports as findings, but as a
  never-failing inventory. ([#121](https://github.com/GenvidTechnologies/construct3-chef/issues/121))
- `diff-addon-aces` — diff the ACE contract between two addon versions by
  `(kind, id)` identity, reporting added/removed ACEs and changed parameter
  signatures. Deliberately *not* containment-guarded to `--project-dir`, since the
  point is diffing packages that live outside the project. Local-only in v1. ([#122](https://github.com/GenvidTechnologies/construct3-chef/issues/122))
- `scan-addon-usage` — an addon's presence and call sites across the project, with
  an optional `--from` blast-radius mode that flags call sites hitting a
  changed or removed ACE. Shipped for plugins ([#126](https://github.com/GenvidTechnologies/construct3-chef/issues/126), ADR 0010), then extended to
  behaviors ([#128](https://github.com/GenvidTechnologies/construct3-chef/issues/128), ADR 0011), effects ([#125](https://github.com/GenvidTechnologies/construct3-chef/issues/125), ADR 0012), and expression
  references inside parameter strings ([#138](https://github.com/GenvidTechnologies/construct3-chef/issues/138), ADR 0015) — closing [#100](https://github.com/GenvidTechnologies/construct3-chef/issues/100).

### Changed

- Adopted c3source 1.8.0's `.c3addon` domain layer — deliberately partially. Only
  `stripBom`, `aceIdentity`, `C3ADDON_EXTENSION`, and a new `readAddonAcesModel`
  seam were taken; the hybrid reader, ACE mapping, and tolerant parsers stay local
  on per-module shape-fit grounds. ([#135](https://github.com/GenvidTechnologies/construct3-chef/issues/135), [#137](https://github.com/GenvidTechnologies/construct3-chef/issues/137), ADR 0014)
- The test fixture is now materialized from the canonical `construct3-sample`
  submodule rather than tracked in-tree, and the bundled addons' archive sources
  moved upstream into that repository, ending the copy-drift risk. ([#140](https://github.com/GenvidTechnologies/construct3-chef/issues/140), [#141](https://github.com/GenvidTechnologies/construct3-chef/issues/141), [#142](https://github.com/GenvidTechnologies/construct3-chef/issues/142), ADR 0013)
- Renamed `.genvid-agent.json` to `.gvt-agent.json`. ([#127](https://github.com/GenvidTechnologies/construct3-chef/issues/127))

### Fixed

- Two `validate-addons` false positives: effect addons are exempt from the
  `aces.json` required-entry check (effects ship no ACEs), and the metadata check
  no longer compares the `name` field, whose divergence is legitimate — a package's
  display name differs from the user-assigned instance name. ([#134](https://github.com/GenvidTechnologies/construct3-chef/issues/134))
- The shared reader strips a UTF-8 BOM. Real C3-exported `.c3addon` files ship one
  on `aces.json`/`addon.json`, which `JSON.parse` rejects — silently emptying the
  ACE set for *every* addon tool. Latent until the first real (non-synthetic)
  behavior fixture. ([#128](https://github.com/GenvidTechnologies/construct3-chef/issues/128))

## [0.11.2] - 2026-06-30

### Changed

- **Renamed the npm scope to `@genvidtech`.** The package is now published as
  `@genvidtech/construct3-chef`; `@genvid/construct3-chef` is frozen and deprecated
  at `0.11.1`. Consumers must update their dependency — there is no automatic
  redirect. ([#115](https://github.com/GenvidTechnologies/construct3-chef/issues/115))

## [0.11.1] - 2026-06-30

Final release under the `@genvid` scope.

### Fixed

- Pointed the package URLs at the GenvidTechnologies organization. A stale
  `repository.url` after the org move fails the OIDC `--provenance` publish with a
  422 and burns the version, so the URLs must be corrected before tagging. ([#114](https://github.com/GenvidTechnologies/construct3-chef/issues/114))

## [0.11.0] - 2026-06-30

### Changed

- Migrated both leaf dependencies to the GenvidTechnologies org scope:
  `@genvid/c3source` → `@genvidtech/c3source` ([#102](https://github.com/GenvidTechnologies/construct3-chef/issues/102)) and `@genvid/mcp-utils` →
  `@genvidtech/mcp-utils` ([#112](https://github.com/GenvidTechnologies/construct3-chef/issues/112)). The old scopes are frozen at c3source 1.5.0 and
  mcp-utils 0.5.0.
- Adopted `@genvidtech/c3source` 1.7.0 — the completed `C3Project` handle (all
  section and asset directories, with matching `has*()`/`findAll*()`) plus
  comparison-operator annotation in the DSL renderer, inherited transparently. ([#105](https://github.com/GenvidTechnologies/construct3-chef/issues/105))
- Pointed the CI recipe at `GenvidTechnologies/public-github-actions`. ([#103](https://github.com/GenvidTechnologies/construct3-chef/issues/103))

## [0.10.2] - 2026-06-18

### Fixed

- The MCP server resolves its project root by precedence — `--project-dir` >
  `C3_PROJECT_DIR` > single-child `project.c3proj` discovery > cwd — fixing
  nested-project targeting. `C3_PROJECT_DIR` is shared with the sibling
  c3-domain-manager server, so one variable targets both. ([#96](https://github.com/GenvidTechnologies/construct3-chef/issues/96), ADR 0007)

## [0.10.1] - 2026-06-12

### Fixed

- Hardened the `search-docs` cache merge against a `source: "addon"` double-count. ([#91](https://github.com/GenvidTechnologies/construct3-chef/issues/91), [#92](https://github.com/GenvidTechnologies/construct3-chef/issues/92))

## [0.10.0] - 2026-06-12

### Added

- **User-defined ops** — parameterized recipe templates. Each `.json` file in the
  configurable `ops/` directory becomes a typed MCP tool `op-<name>` and a CLI
  `apply-op <name>` command, with `list-ops` on both surfaces and hot reload when
  the ops directory changes. ([#89](https://github.com/GenvidTechnologies/construct3-chef/issues/89))

### Fixed

- Emit and validate `customActionObjectClass` for family-provided custom actions.
  Without it a recipe-inserted call fails to resolve at C3 runtime — while passing
  editor validation and rendering byte-identical DSL, so nothing else surfaces it. ([#90](https://github.com/GenvidTechnologies/construct3-chef/issues/90))

## [0.9.0] - 2026-06-11

### Added

- `search-docs` — C3 documentation lookup on both the CLI and MCP, rendered once
  through a shared formatter so both surfaces stay identical. ([#87](https://github.com/GenvidTechnologies/construct3-chef/issues/87))

## [0.8.0] - 2026-06-11

### Added

- Pagination for `list-event-sheets` and `list-layouts`. ([#82](https://github.com/GenvidTechnologies/construct3-chef/issues/82))
- `navigation-graph` exposed as an MCP tool. ([#85](https://github.com/GenvidTechnologies/construct3-chef/issues/85))
- Image-drift reporting in `sync-project`. ([#78](https://github.com/GenvidTechnologies/construct3-chef/issues/78))
- Editor-strictness validation at the event-sheet write chokepoint, via c3source
  1.4.0's `validateForEditor` — hard-failing before any write if a node would make
  the C3 editor reject the project on import. ([#86](https://github.com/GenvidTechnologies/construct3-chef/issues/86))

### Changed

- **MCP responses are now a single content block.** Adopted mcp-utils'
  `paginatedContent` ([#77](https://github.com/GenvidTechnologies/construct3-chef/issues/77)) and its error/`txId` helpers ([#80](https://github.com/GenvidTechnologies/construct3-chef/issues/80)), retiring the local
  two-block shape: success folds `txId: <n>` into the block, and every handler is
  wrapped for uniform error responses. **Breaking for any client parsing the
  two-block format.**
- Routed `list-event-sheets`/`list-layouts` through c3source finders. ([#83](https://github.com/GenvidTechnologies/construct3-chef/issues/83))

## [0.7.0] - 2026-06-05

### Added

- Configurable `navigation-graph` convention. The graph is no longer hardwired to a
  project-specific wrapper — it detects C3's built-in go-to-layout actions by
  default and is overridable via `navigation.targetPatterns` /
  `navigation.definitionMarkers`. ([#43](https://github.com/GenvidTechnologies/construct3-chef/issues/43), [#68](https://github.com/GenvidTechnologies/construct3-chef/issues/68))

## [0.6.0] - 2026-06-04

### Added

- Configurable `extracted/` directory name via an optional
  `construct3-chef.config.json` at the project root, path-contained to the project. ([#23](https://github.com/GenvidTechnologies/construct3-chef/issues/23), [#65](https://github.com/GenvidTechnologies/construct3-chef/issues/65))
- Global-variable scope markers, cascading `remove-layer`, and a standalone tool. ([#58](https://github.com/GenvidTechnologies/construct3-chef/issues/58), [#60](https://github.com/GenvidTechnologies/construct3-chef/issues/60))

### Changed

- Prettier is now enforced by `npm run lint`, and the 21 non-conforming source
  files were conformed in one isolated commit. ([#54](https://github.com/GenvidTechnologies/construct3-chef/issues/54), [#59](https://github.com/GenvidTechnologies/construct3-chef/issues/59))

### Fixed

- Adopted c3source 1.3.0, inheriting two drift fixes: a timeline's on-disk
  `transitions/` directory serializes as an unnamed subfolder, and image members
  resolve their extension from the declared `fileType` MIME rather than an assumed
  `.png`. ([#66](https://github.com/GenvidTechnologies/construct3-chef/issues/66))

## [0.5.0] - 2026-06-02

### Added

- `--version` on the CLI. ([#51](https://github.com/GenvidTechnologies/construct3-chef/issues/51))
- Include discovery and function signatures from c3source 1.1.0, closing a latent
  nested-include gap in the include tree. ([#55](https://github.com/GenvidTechnologies/construct3-chef/issues/55))
- An `[images]` drift report in `validate-project` — detection-only, never a sync
  write-back target. ([#53](https://github.com/GenvidTechnologies/construct3-chef/issues/53))
- A `test:file` script for single-file test runs. ([#56](https://github.com/GenvidTechnologies/construct3-chef/issues/56))

### Changed

- Routed name-section project sync through c3source 1.0.0's structured
  path-bearing drift API, replacing ~250 lines of local logic. ([#47](https://github.com/GenvidTechnologies/construct3-chef/issues/47), [#53](https://github.com/GenvidTechnologies/construct3-chef/issues/53))
- Routed the sid-registry walk through c3source's `walkSids`. ([#39](https://github.com/GenvidTechnologies/construct3-chef/issues/39), [#50](https://github.com/GenvidTechnologies/construct3-chef/issues/50))

### Removed

- `readDiskDirNames` and `syncNameFolder`, both barrel-exported. Barrel-breaking,
  absorbed by a minor at this pre-1.0 stage. ([#47](https://github.com/GenvidTechnologies/construct3-chef/issues/47))

## [0.4.0] - 2026-06-02

### Changed

- The DSL formatter drives its traversal through c3source's `visitEvents` while
  keeping rendering local — the split that settled this project's upstream-adoption
  posture. ([#27](https://github.com/GenvidTechnologies/construct3-chef/issues/27), [#37](https://github.com/GenvidTechnologies/construct3-chef/issues/37), ADR 0006)
- Sourced editor-local classification and manifest parsing from c3source in
  `projectSync`. ([#46](https://github.com/GenvidTechnologies/construct3-chef/issues/46))
- Adopted the c3source 0.5.0 file finder in the navigation graph, and bumped
  c3source to `^0.6.0`. ([#40](https://github.com/GenvidTechnologies/construct3-chef/issues/40), [#44](https://github.com/GenvidTechnologies/construct3-chef/issues/44))

### Removed

- `formatEvent` and `EventCounter`, both barrel-exported. Barrel-breaking, absorbed
  by a minor at this pre-1.0 stage. ([#27](https://github.com/GenvidTechnologies/construct3-chef/issues/27))

### Fixed

- `insert-event` with `after: "sid:X"` resolves the live position instead of a
  stale index snapshot, which misplaced or appended the node. ([#45](https://github.com/GenvidTechnologies/construct3-chef/issues/45))
- Project sync skips the `layouts/uistate` directory. ([#41](https://github.com/GenvidTechnologies/construct3-chef/issues/41))

## [0.3.0] - 2026-05-31

### Added

- DSL-index content parity, including `searchText` and matched-content display. ([#18](https://github.com/GenvidTechnologies/construct3-chef/issues/18), [#33](https://github.com/GenvidTechnologies/construct3-chef/issues/33))
- A matched line in `read-event-sids` output. ([#19](https://github.com/GenvidTechnologies/construct3-chef/issues/19))
- A global-layers generator and matching tool. ([#20](https://github.com/GenvidTechnologies/construct3-chef/issues/20))

### Changed

- Adopted c3source's layer-finder API, dropping the hand-rolled layout walks. ([#29](https://github.com/GenvidTechnologies/construct3-chef/issues/29), [#34](https://github.com/GenvidTechnologies/construct3-chef/issues/34))
- Migrated the backlog from `initiatives/` docs to GitHub issues. ([#30](https://github.com/GenvidTechnologies/construct3-chef/issues/30))

> **No 0.2.0 release exists.** Version `0.2.0` was merged to `main` but never
> tagged, and since the tag push — not the merge — is what publishes, it was never
> released. The gap in this changelog is intentional.

## [0.1.0] - 2026-05-31

Initial public release, extracted from the retired c3-mcp-server initiative.

### Added

- The core library (`src/c3/`) surfaced two ways: a yargs **CLI** and an **MCP
  server**, both thin wrappers over the same pure library.
- The two-surface data model — source JSON as the write surface, a generated
  `extracted/` read surface (DSL text, index, TypeScript, layout summaries, SID
  registry) regenerated from source and committed alongside it.
- The SID-addressed recipe pipeline: interpreter, applier, event-sheet mutator, and
  composite template workflow ops (`extract-template`, `templatize-in-place`,
  `clone-replica-to-layouts`, `replace-instance-with-replica`) with matching MCP
  tools. ([#3](https://github.com/GenvidTechnologies/construct3-chef/issues/3), [#4](https://github.com/GenvidTechnologies/construct3-chef/issues/4), [#9](https://github.com/GenvidTechnologies/construct3-chef/issues/9))
- A `generate-sids` MCP tool, and removal of the SID singleton in favour of an
  explicit module-level SID context. ([#6](https://github.com/GenvidTechnologies/construct3-chef/issues/6))
- Publication to npm as `@genvid/construct3-chef` through the shared CI recipe. ([#13](https://github.com/GenvidTechnologies/construct3-chef/issues/13))

### Fixed

- Recipe action/condition shorthand validation gaps. ([#3](https://github.com/GenvidTechnologies/construct3-chef/issues/3))
- `validate-recipe` exercises the apply paths during a dry run, so a recipe that
  would fail on apply fails in validation too. ([#7](https://github.com/GenvidTechnologies/construct3-chef/issues/7))
- `read-event-sids` matches condition and action content. ([#8](https://github.com/GenvidTechnologies/construct3-chef/issues/8))
- The DSL extractor marks disabled conditions with `[DISABLED]`. ([#5](https://github.com/GenvidTechnologies/construct3-chef/issues/5))

[Unreleased]: https://github.com/GenvidTechnologies/construct3-chef/compare/v3.1.0...HEAD
[3.1.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v2.2.0...v3.0.0
[2.2.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v1.2.0...v2.0.0
[1.2.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.11.2...v1.0.0
[0.11.2]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.10.2...v0.11.0
[0.10.2]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/GenvidTechnologies/construct3-chef/compare/v0.1.0...v0.3.0
[0.1.0]: https://github.com/GenvidTechnologies/construct3-chef/releases/tag/v0.1.0
