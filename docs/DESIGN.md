# kproj — Implementation Design (v1)
Phase 3 deliverable. Specifies **how** kproj v1 is built: module structure, inter-module contracts, sequencing, file/path conventions, subprocess invocations, and the testing strategy.

This document is **implementation specs**. It does not redefine vocabulary or restate decisions:
- Vocabulary → `CONTEXT.md` (repo root)
- Architecture decisions → `docs/adr/`
- User-facing requirements → `docs/PRD.md`

When implementation choices evolve, update this document. When a change is *hard to reverse / surprising without context / a real trade-off*, also capture it as an ADR.

## Architecture overview

kproj follows the layered architecture inherited from jBOM ADR 0013 (referenced via ADR 0001):

```text path=null start=null
┌────────────────────────────────────────────────────┐
│ Interface (src/kproj/cli/main.py)                  │
│   argparse · sys.argv · sys.exit · stderr writes   │
├────────────────────────────────────────────────────┤
│ Application (src/kproj/application/)               │
│   PublishWorkflow.run(PublishRequest)              │
├────────────────────────────────────────────────────┤
│ Domain Services (src/kproj/services/, 11 modules)  │
│   KicadProjectReader · MetadataAnalyzer · ...      │
├────────────────────────────────────────────────────┤
│ Domain Model (src/kproj/model/)                    │
│   ProjectInfo · AnalysisInfo · Publication ·       │
│   Finding · Severity                               │
└────────────────────────────────────────────────────┘
```

Dependencies flow downward only. Domain Model has no dependencies beyond stdlib + a few jBOM library imports for parsing. ADR 0006 (library-shape boundary discipline) makes the layer boundaries crisp.

Cross-cutting utilities live in `src/kproj/common/` (currently `kicad_install` per ADR 0009). These are pure-function modules consumed by services via dependency injection at construction time — not a separate layer, not Producer-Pattern services.

## Source layout

```text path=null start=null
src/kproj/
├── __init__.py              # __version__ = "0.1.0"
├── __main__.py              # python -m kproj shim
├── cli/
│   ├── __init__.py          # re-exports CLI helpers
│   └── main.py              # argparse + main() + exit-code mapping
├── config.py                # ~/.kproj.yaml + env vars + CLI precedence
├── model/
│   ├── __init__.py
│   ├── project_info.py      # ProjectInfo, Status enum
│   ├── analysis_info.py     # AnalysisInfo
│   ├── publication.py       # Publication
│   ├── finding.py           # Finding
│   └── severity.py          # Severity enum
├── services/
│   ├── __init__.py
│   ├── kicad_project_reader.py
│   ├── metadata_analyzer.py
│   ├── design_analyzer.py
│   ├── pcb_exporter.py
│   ├── schematic_exporter.py
│   ├── ibom_generator.py
│   ├── fab_packager.py
│   ├── source_packager.py
│   ├── zip_archiver.py
│   ├── site_publisher.py
│   └── change_journal.py
├── common/
│   ├── __init__.py
│   ├── kicad_install.py     # KiCad install discovery (ADR 0009)
│   └── subprocess_runner.py # Shared subprocess runner (timeouts + signals)
├── application/
│   ├── __init__.py
│   └── publish_workflow.py  # PublishWorkflow, PublishRequest, PublishResult
└── formatters/
    ├── __init__.py
    ├── stderr_formatter.py
    ├── markdown_table_formatter.py
    └── front_matter_summary_formatter.py

tests/
├── unit/                    # per-service unit tests (pytest)
│   └── ...
└── features/                # Behave Gherkin scenarios (per-Workflow)
    ├── steps/
    ├── publish.feature
    └── ...
```

## CLI surface mechanics

Argparse setup in `src/kproj/cli/main.py`. Parses argv → builds `PublishRequest` → calls `PublishWorkflow().run(request)` → maps `PublishResult` to exit code.

```text path=null start=null
kproj [<project-or-dir-or-file>] [--site-repo PATH] [--dry-run] [--no-push] [-v|--verbose] [-d|--debug]
```

- **Positional** — optional path; if absent, use CWD. Delegates to `KicadProjectReader.resolve(path or ".")` which wraps `jbom.application.pcb_project_loader.resolve_pcb_input()`.
- **`--site-repo PATH`** — override the site repo location. Highest precedence in the config layer (above `KPROJ_SITE_REPO` env, `~/.kproj.yaml` `site_repo` key, and the hardcoded default). Useful for testing against a scratch site repo without editing the user's primary config (per ADR 0007).
- **`--dry-run`** — boolean flag. Sets `PublishRequest.dry_run = True`.
- **`--no-push`** — boolean flag. Sets `PublishRequest.no_push = True` (or env `KPROJ_NO_PUSH=1`, or `no_push: true` in `~/.kproj.yaml`).
- **`-v` / `--verbose`** — count flag (`action="count"`). Sets `PublishRequest.verbose_level = 1` when `-v`, 2 when `-v -d` (combined).
- **`-d` / `--debug`** — boolean flag. Implementation-private dev output; not a stable interface.

`cli/main.py` is the only module that imports `argparse`; `cli/main.py` and the thin `__main__.py` shim are the only modules that call `sys.exit` (ADR 0006).

## Configuration layer

`src/kproj/config.py`: `KprojConfig` dataclass + `ConfigOverrides` dataclass + `load_config()` function. Per ADR 0006, `argparse` lives only inside `cli/main.py`; `cli/main.py` translates `argparse.Namespace` into a kproj-owned `ConfigOverrides` shape before calling `load_config()`. The config layer never imports `argparse`.

```python path=null start=null
@dataclass(frozen=True)
class ConfigOverrides:
    """CLI-derived overrides constructed in cli/main.py.
    None = field not provided by CLI; precedence falls through to env / yaml / default."""
    site_repo: Path | None = None
    no_push: bool | None = None
    kicad_cli: Path | None = None

@dataclass(frozen=True)
class KprojConfig:
    site_repo: Path
    no_push: bool
    kicad_cli: Path | None  # None → use common.kicad_install.find_kicad_cli() discovery

def load_config(overrides: ConfigOverrides) -> KprojConfig:
    # Precedence (highest first):
    #   1. ConfigOverrides field (set by a CLI flag)
    #   2. Environment variable (KPROJ_SITE_REPO, KPROJ_NO_PUSH, KPROJ_KICAD_CLI)
    #   3. ~/.kproj.yaml key (site_repo, no_push, kicad_cli)
    #   4. Hardcoded fallback (kproj.config.DEFAULT_SITE_REPO, false, None)
    ...
```

`~/.kproj.yaml` schema (all keys optional):

```yaml path=null start=null
site_repo: $SITE_REPO   # single canonical filesystem default lives in src/kproj/config.py::DEFAULT_SITE_REPO
no_push: false
kicad_cli: /Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli   # optional override; locator probes default if absent
```

Missing file is fine; defaults apply.

## SiteProfile abstraction

kproj isolates site-backend-specific decisions (per-version markdown location, per-project overview page location, where per-version **asset files** are physically written, whether an explicit `layout:` front-matter field is emitted) behind a `SiteProfile` dataclass in `src/kproj/config.py`. **Two built-in profiles ship in v1** — an abstract test anchor and one concrete backend — mirroring jBOM ADR 0008's `generic` vs. named-profile pattern.

```python path=null start=null
@dataclass(frozen=True)
class SiteProfile:
    name: str
    versions_dir: str          # per-version markdown dir, relative to site_repo root
    pages_dir: str             # per-project overview dir, relative to site_repo root
    assets_dir: str            # per-version ASSET files dir (Hugo: static/versions), relative to site_repo root
    layout_field: str | None   # None omits ``layout:``; "eagle" emits Jekyll's field

    def asset_disk_path(self, site_repo: Path, public_asset_path: str) -> Path:
        """Map a public asset URL (/versions/<P>/<R>/<file>) to its on-disk path
        by swapping the leading served-mount segment for ``assets_dir``."""


# Abstract test anchor — backend-neutral defaults.
GENERIC_SITE_PROFILE = SiteProfile(
    name="generic",
    versions_dir="versions",
    pages_dir="pages",
    assets_dir="versions",
    layout_field=None,
)


# Concrete Hugo backend — selected by ``load_config`` for production.
HUGO_SITE_PROFILE = SiteProfile(
    name="hugo",
    versions_dir="content/versions",
    pages_dir="content/pages",
    assets_dir="static/versions",   # Hugo serves static/ at /, so files resolve at /versions/
    layout_field=None,   # Hugo picks by section
)
```

**Public asset URL vs physical location.** Asset files are referenced in front-matter by their fixed public URL — always `/versions/<Project>/<Revision>/<file>` — but the *physical* file lands under `assets_dir`. Hugo serves `static/` at the site root, so `static/versions/...` resolves at `/versions/...`. `assets_dir` is a **required** profile field (no default): an implicit fallback to a repo-root `versions/` is exactly what let Hugo assets land outside `static/` and 404 (kproj#10 Phase G finding). `SiteProfile.asset_disk_path()` centralises the URL→disk mapping; `_default_artifact_generator` (writing) and both disk-existence checks (`SitePublisher.detect_outcome`, `_assets_are_stale`) route through the profile so writer and readers agree.

### Two-profile split — rationale

**`GENERIC_SITE_PROFILE`** is deliberately backend-neutral: `versions/`, `pages/`, no `layout:`. It carries **no Hugo knowledge** — nothing about `content/` prefixes, nothing about Hugo's section-based layout dispatch. A deployment against GENERIC would land files at paths that match neither Hugo (`content/...`) nor Jekyll (`_versions`) — which is fine, because **GENERIC is not for deployment**. It exists to give Behave scenarios and unit-test fixtures a stable, abstract anchor: tests assert against `<site>/<GENERIC.versions_dir>/...`, so the test suite validates the abstraction contract ("the version file lands under the profile's `versions_dir`") without pinning to any real backend's layout.

**`HUGO_SITE_PROFILE`** fills in the structural bones a Hugo GitHub Pages deployment expects: `content/versions/`, `content/pages/`, no explicit `layout:` (Hugo picks by section). Real deployments select this profile via `load_config` — that is kproj v1's production path.

### Single source of truth for the default

**The profile has no in-code default value.** It is a required parameter on every consumer, and is resolved exactly once — at `load_config` time (v1) or at argparse time (v1.1+ when a `--profile` CLI flag lands) — then passed down through the entire call chain.

* `KprojConfig.site_profile` is a required field (no dataclass default). Callers must always specify it. `load_config` computes it via a new `_resolve_site_profile()` helper that mirrors the existing `_resolve_site_repo` / `_resolve_no_push` / `_resolve_kicad_cli` precedence chain. v1 hard-codes the return value to `HUGO_SITE_PROFILE`; v1.1+ grows the CLI flag + env var + yaml key precedence with argparse-time default = `generic`.
* `SitePublisher.publish`, `FrontMatterSummaryFormatter.render`, and `_build_version_content` all require `site_profile` explicitly. **No** `= GENERIC_SITE_PROFILE` fallback defaults anywhere in the service or formatter layer.
* Test fixtures that construct :class:`KprojConfig` (or call a service directly) pass `site_profile=GENERIC_SITE_PROFILE` explicitly. This is deliberate: the abstraction is only safe if every caller has to think about the profile.

The motivation: DRY-hardcoded defaults on multiple function signatures create a maintenance hazard — if the "what profile should we use when unspecified?" answer ever changes, every function default has to be updated in lockstep, and a new function author can silently forget the default entirely. jBOM's ADR 0008 avoids this by keeping the argparse layer as the *only* place the default lives; kproj follows the same discipline.

### Consumer contract

* `SitePublisher.publish` derives the version-page (`versions_dir/<P>/<R>.md`) and project section-index (`versions_dir/<P>/_index.md`) paths from the (required) caller-supplied profile via `version_page_path()` / `project_index_path()`.
* `FrontMatterSummaryFormatter.render` emits `layout: <value>` only when `profile.layout_field is not None`.
* Behave scenarios and unit-test fixtures reference `GENERIC_SITE_PROFILE.versions_dir` / `.project_index_path()` — never literal path strings.
* Adding a new backend (Jekyll, Astro, custom) means declaring a new `SITE_PROFILE` constant and (eventually) exposing it via the `--profile` flag. No service code changes required.

The `--site-repo` CLI flag remains reserved for the on-disk site checkout path; the two concerns (repo location, backend shape) are orthogonal.

## Project resolution

`KicadProjectReader.resolve(path: str | Path) -> ResolvedProject` wraps `jbom.application.pcb_project_loader.resolve_pcb_input()`. jBOM's resolver returns a `jbom.common.types.ResolvedPcbProject` dataclass with `pcb_path` + `project_context` + diagnostics; kproj wraps that in a kproj-owned `ResolvedProject` so downstream services accept a stable kproj shape and never see jBOM's internal types directly:

```python path=null start=null
@dataclass(frozen=True)
class ResolvedProject:
    """kproj-owned wrapper around jBOM's ResolvedPcbProject.
    All downstream services accept this shape, never bare Path."""
    project_file: Path                        # canonical .kicad_pro
    project_dir: Path                         # parent dir of project_file
    pcb_file: Path                            # .kicad_pcb
    root_schematic: Path                      # root .kicad_sch
    hierarchical_schematics: tuple[Path, ...] # all .kicad_sch files referenced by the root
    jbom_resolved: ResolvedPcbProject         # underlying jBOM artifact (for advanced needs)
    diagnostics: tuple[Finding, ...]          # resolution-time findings
```

Resolution behavior per jBOM ADR 0011:

- `kproj` (CWD as positional) → `resolve_pcb_input(".")`
- `kproj <dir>/` → `resolve_pcb_input(<dir>)`
- `kproj <basename>` → `resolve_pcb_input(<basename>)` (jBOM walks common locations)
- `kproj <path>/<file>.kicad_{pro,sch,pcb}` → `resolve_pcb_input(<file-path>)`

If resolution fails (zero or multiple candidates), jBOM raises; kproj catches, formats, exits with code 2. On success, downstream services (`KicadProjectReader.read`, `MetadataAnalyzer.analyze`, `DesignAnalyzer.analyze`, `PcbExporter`, `SchematicExporter`, `IbomGenerator`, `FabPackager`, `SourcePackager`) accept the `ResolvedProject` rather than a generic `Path`.

## Pipeline orchestration sequence

`PublishWorkflow.run(PublishRequest) -> PublishResult`:

```text path=null start=null
1. Minimal pre-flight (only what's needed to read metadata)
   - Resolve project: KicadProjectReader.resolve(request.project_arg) → ResolvedProject
   - Discover kicad-cli: kicad_cli = config.kicad_cli or common.kicad_install.find_kicad_cli()
     - Verify with kicad_version(kicad_cli); enforce major version 9.x for v1
     - Report binary path + version to stderr at default verbosity (one line)
   - Any failure → PublishResult(outcome="failed", exit_code=2). No journal opened.
2. Read project metadata
   - KicadProjectReader.read(resolved) → ProjectInfo + metadata findings
3. Analyze (uses kicad_cli for DRC/ERC)
   - MetadataAnalyzer.analyze(project_info, resolved) → metadata findings
   - DesignAnalyzer.analyze(resolved, kicad_cli) → DRC + ERC findings
   - Merge into AnalysisInfo
4. Status detection (early — BEFORE iBOM / site preflight)
   - project_info.status == "private" → outcome="private-skip", return without remaining pre-flight, without journal open, without site writes
   - This ordering is mandatory: a private project must not fail on "iBOM plugin missing" or "site repo dirty", since it neither invokes iBOM nor writes to the site
5. Remaining pre-flight (non-private only)
   - ibom_script = common.kicad_install.find_ibom_script()       # ADR 0008; missing → exit 2
   - kicad_python = common.kicad_install.find_kicad_python()     # ADR 0008 Amendment 1 / kproj#10; KiCad's bundled interpreter (has pcbnew); missing → exit 2
   - If not dry_run: check site_repo cleanliness (git -C <site_repo> status --porcelain); dirty → exit 2
   - Any failure → PublishResult(outcome="failed", exit_code=2). No journal opened.
6. New-release detection (consults site_repo)
   - Compute target path: <site_repo>/<site_profile.versions_dir>/<P>/<board_rev>.md (default `content/versions/` under GENERIC)
   - Compare full rendered publication to on-disk state (see § New-release detection below)
   - All match → outcome="noop", return early
   - Front-matter or body differs, assets unchanged → outcome="refresh"
   - Absent, or any asset missing/stale, or body changed alongside assets → outcome="publish"
7. Open ChangeJournal scoped to the site_repo
   - Journal lives across steps 8–10. Any unhandled exception triggers full rollback (ADR 0005).
   - On dry_run, the journal is opened in dry-run mode: registers intent only, never writes.
8. Generate artifacts (only on outcome=="publish"; skipped on outcome=="refresh"/"noop")
   - Every artifact-producing service receives the open journal + kicad_cli + (for IbomGenerator) ibom_script + kicad_python.
   - Each service writes to <site_repo>/<site_profile.assets_dir>/<P>/<R>/<file> (Hugo: static/versions/...; served at the public /versions/... URL) via journaled tempfile + os.replace, OR writes to a journal-managed staging dir for move-into-place at step 10.
   - PcbExporter.export_render(side=top|bottom)        # see ExportResult below
   - PcbExporter.export_step()
   - SchematicExporter.export_svg(root_only=True)      # see SchematicExporter directory-output mechanics
   - SchematicExporter.export_pdf(all_sheets=True)
   - IbomGenerator.generate()                          # ADR 0008: direct script invocation via ibom_script
   - FabPackager.package(resolved.project_dir / "production")
   - SourcePackager.package(resolved.project_dir)      # writes source.zip (project artifacts only)
   - ThumbnailGenerator.generate(top_png)              # v1: copy of top.png so image_path resolves (scaling is a follow-up)
9. Build Publication (compose ProjectInfo + AnalysisInfo + asset_refs + body_md)
10. SitePublisher.publish(publication, journal, site_repo, no_push, dry_run, site_profile)
    - On outcome ∈ {"publish", "refresh"}: journal-write <site_profile.versions_dir>/<P>/<R>.md + <site_profile.versions_dir>/<P>/_index.md (the project section index; atomic via tempfile + os.replace)
    - If not dry_run: git -C <site_repo> add <touched> ; git commit ; journal.mark_committed() ; (unless no_push) git push ; journal.mark_pushed()
11. Close ChangeJournal cleanly. Return PublishResult.

ADR 0005 rollback scope covers EVERY file produced under journal scope — artifact files written in step 8 are journaled the same as markdown files written in step 10. A mid-step exception during step 8 (e.g. iBOM subprocess returns non-zero, or SchematicExporter's discovered output is missing) leaves the site repo in the same state as before kproj ran.
```

## New-release detection
kproj does not re-derive change detection: it delegates to **git**, combined with **Make-style** artifact regeneration. This replaced an earlier bespoke content comparison (`SitePublisher.detect_outcome`) that computed noop/refresh/publish by comparing the full rendered publication to on-disk state; that machinery was removed during Phase G as premature optimisation (no measured baseline) whose all-or-nothing regen also fought the git no-op.
How it works now:
1. **Make-style regeneration** (`_needs_regeneration` in the workflow): the artifact producers re-run only when the version page is absent, an expected asset is missing, or an existing asset is older than its KiCad source (`_assets_are_stale` / `_source_paths_by_tag`: PCB -> renders/STEP/iBOM/thumbnail; root SCH -> sch.svg/pdf; newest project file -> source.zip; newest `production/` file -> fab.zip). Unchanged sources leave the timestamped binaries (STEP/PDF/iBOM headers carry a generation time) byte-identical, so they do not churn.
2. **Date preservation** (`SitePublisher`): the version page's Hugo-reserved `date` is read back from the on-disk file and re-emitted, so a content-identical re-run produces byte-identical markdown.
3. **git decides the commit**: `SitePublisher.publish` writes the markdown, stages every journalled path, and runs `git diff --cached`. Empty diff -> nothing changed -> `outcome="noop"`, no commit. Non-empty -> commit (and push unless `--no-push`) with `outcome="published"` (or `"refreshed"` when only markdown changed).
The commit-prefix verb is derived from the staged path set: `add:` (new project index), `publish:` (new version page), `republish:` (existing version, assets changed), `refresh:` (existing version, markdown-only).
Known limits (acceptable for the local single-user regime): git does not preserve mtimes across a fresh clone (the classic Make caveat); a project with a perpetually-absent optional asset (e.g. `fab.zip` when `production/` is present but incomplete) regenerates every run rather than settling into a no-op.

## Release asset set — filenames and subprocess commands

Files emitted into `<site_repo>/versions/<Project>/<board_rev>/`. Filename token `<P>-<R>` = `<project-basename>-<board_rev>` (e.g. `cpNode-Xiao-68x90-1.0B`).

| Asset | Producer | Subprocess command (or library call) |
|---|---|---|
| `<P>-<R>.top.png` | `PcbExporter.export_render(side=top)` | `kicad-cli pcb render --side top --preset follow_plot_settings --output <P>-<R>.top.png <pcb>` |
| `<P>-<R>.bottom.png` | `PcbExporter.export_render(side=bottom)` | `kicad-cli pcb render --side bottom --preset follow_plot_settings --output <P>-<R>.bottom.png <pcb>` |
| `<P>-<R>.step` | `PcbExporter.export_step()` | `kicad-cli pcb export step --output <P>-<R>.step <pcb>` |
| `<P>-<R>.sch.svg` | `SchematicExporter.export_svg(root_only=True)` | `kicad-cli sch export svg --output <P>-<R>.sch.svg <root.kicad_sch>` |
| `<P>-<R>.sch.pdf` | `SchematicExporter.export_pdf(all_sheets=True)` | `kicad-cli sch export pdf --output <P>-<R>.sch.pdf <root.kicad_sch>` |
| `<P>-<R>.ibom.html` | `IbomGenerator.generate()` | direct invocation per ADR 0008: `<python> <ibom_script> --no-browser --no-compression --dest-dir <out> --name-format "<P>-<R>.ibom" --extra-data-file <pcb> --dnp-field kicad_dnp --extra-fields MPN,Manufacturer --include-tracks <pcb>`. `<python>` = `common.kicad_install.find_kicad_python()` (KiCad's bundled interpreter — the iBOM script needs `pcbnew`; ADR 0008 Amendment 1 / kproj#10, NOT `sys.executable`); `<ibom_script>` = `common.kicad_install.find_ibom_script()`. |
| `<P>-<R>.fab.zip` | `FabPackager.package()` | reads jBOM-produced gerber pack from `<project_dir>/production/<title>_<rev>.zip` plus `bom.csv` + `pos.csv` → normalizes filenames inside the zip and assembles via `ZipArchiver` |
| `<P>-<R>.source.zip` | `SourcePackager.package()` | walks `<project_dir>` per include/exclude rules → assembles via `ZipArchiver` |
| `<P>-<R>.thumbnail.png` | `ThumbnailGenerator.generate()` | v1 grey-scale recipe: deterministic copy of `<P>-<R>.top.png` (pure-Python; no image lib) so the front-matter `image_path` resolves. Follow-up: real scaled crop via Pillow or `kicad-cli pcb render --width/--height`. |

iBOM script discovery is delegated to `common.kicad_install.find_ibom_script()` (ADR 0009). Pre-flight calls this once and injects the resolved path into `IbomGenerator`. Missing iBOM plugin → exit 2 with message: `kproj: iBOM plugin not installed at <probed-path>. Install via KiCad's Plugin and Content Manager: org_openscopeproject_InteractiveHtmlBom.`

Why direct invocation rather than `kicad-cli jobset run`: see ADR 0008. The plan's Phase 1 closeout was based on the assumption that `kicad-cli jobset run` could run headless; in practice it requires a live KiCad instance, which contradicts ADR 0007's locked non-interactive Makefile/CI use case.

## Domain model types

### ProjectInfo
The dataclass holding what we know about a project at a point in time: name, design_rev, board_rev, designer, tagline, dates, company, tags, status. Pure facts. No I/O. No Jekyll knowledge. Produced by `KicadProjectReader`.

### AnalysisInfo
The dataclass holding findings from analyzing a project: a list of `Finding`s plus counts per severity. Pure data. Produced by `MetadataAnalyzer` and `DesignAnalyzer`; may be merged into a single `AnalysisInfo` by the consuming Workflow.

### Publication
The bundle ready for site emission: a `ProjectInfo`, an `AnalysisInfo`, asset references (paths + metadata for the `images[]` and `artifacts[]` front-matter fields), and the body markdown. Pure data — no I/O, no Jekyll-specific YAML rendering (that happens in `SitePublisher`). When Phase 6+ adds a two-phase architecture (extract → render), `Publication` is the JSON-serializable intermediate that flows between phases.

### Finding
A single quality-lint finding. Frozen dataclass with: `severity`, `project`, `field`, `value`, `reason`, `location_hint`. Carries enough info for stderr / Markdown table / front-matter / JSON formatters to render appropriately. Per jBOM ADR 0006's Diagnostic Collection Principle.

### Severity
Enum with values `error` and `warning`. DRC/ERC findings additionally use `exclusion` to preserve KiCad's GUI-marked exclusions; the metadata audit itself uses only `error` and `warning`.

## Domain services

The eleven services that compose kproj v1's domain layer. Each is a noun naming a *kind of thing*, not a verb naming an action. See *Naming conventions* and *Producer Pattern* below for the shared shape.

### KicadProjectReader
Reads project files on disk → `ProjectInfo`. Wraps jBOM's parsing library (`pcb_reader`, `schematic_reader`, `sexp_parser`); houses the interim `(comment N "...")` walker until jBOM's upstream PR adding COMMENT/text_variables parsing lands.

### MetadataAnalyzer
Analyzes a `ProjectInfo` (and adjacent project files) for metadata-quality findings. In-process heuristics: placeholder values, missing `${COMMENT9}`, SCH/PCB title-block disagreements, date-format violations, designer-format violations, etc. Produces metadata `Finding`s.

### DesignAnalyzer
Analyzes a KiCad project for design-quality findings. Delegates to `kicad-cli pcb drc` and `kicad-cli sch erc`; parses JSON output into `Finding`s. KiCad's GUI-marked exclusions are preserved via `Severity.exclusion`.

### PcbExporter
Exports PCB content to target file formats. v1 targets: PNG (via 3D render, top + bottom sides) and STEP. Future targets (SVG, GLB, etc.) extend per-method without changing the service.

### SchematicExporter
Exports schematic content to target file formats. v1 targets: SVG (root sheet only) and PDF (all sheets, multi-page).

### IbomGenerator
Generates the interactive HTML BOM artifact. The output adds presentation structure (interactivity, embedded JavaScript) beyond pure format conversion — hence `Generator` rather than `Exporter`. Includes a pre-flight check that the iBOM plugin script is installed at the expected KiCad PCM path.

### FabPackager
Packages an existing `<project_dir>/production/` directory's contents (jBOM's outputs) into `<P>-<R>.fab.zip`. Uses `ZipArchiver`.

### SourcePackager
Packages non-derived KiCad files from the project tree into `<P>-<R>.source.zip`. Uses `ZipArchiver`.

### ZipArchiver
Low-level zip primitive. Takes source paths + output path; produces a zip. Domain-agnostic. Used by both `FabPackager` and `SourcePackager`. Matches jBOM ADR 0006's `ZipArchiver`.

### SitePublisher
Writes a `Publication` into the local SPCoast Jekyll site repo: per-version markdown, per-version assets, per-project aggregator. Houses the Jekyll-specific YAML rendering. Coordinates with `ChangeJournal` for transactional writes; commits + pushes the site repo at end.

### ChangeJournal
Transactional write log. Context manager that records every file kproj creates or modifies in the site repo; rollback restores the pre-run state on exception (ADR 0005). Domain-agnostic (any tool writing to a git repo could use it) — candidate for future extraction per ADR 0006.

## Naming conventions

Service classes are named by a `-Suffix` that encodes the *functional concept*, not the implementation. Subprocess-vs-in-process, ray-trace-vs-SVG, etc. do not change the suffix.

| Suffix | Functional meaning |
|---|---|
| `-Reader` | reads existing artifact → domain dataclasses (internalization) |
| `-Analyzer` | inspects existing content → `Finding`s (regardless of in-process heuristics vs delegation to external tools) |
| `-Exporter` | converts content to another file format (externalization with content equivalence) |
| `-Generator` | produces new artifact with structure or presentation beyond pure format conversion |
| `-Packager` | bundles existing artifacts into an archive |
| `-Archiver` | low-level archive primitive |
| `-Publisher` | writes content to a target system (with side effects on that system) |
| `-Journal` / `-Tracker` | records state changes for replay/rollback |

Application-layer orchestrators (Workflows) follow jBOM ADR 0014's convention: `<Verb>Workflow` class with `.run(<Verb>Request) -> <Verb>Result` method. The Verb is the canonical action name (`Publish`, `Audit`, etc.).

## Producer Pattern

Most kproj services follow a common shape — the **Producer Pattern** — regardless of suffix:

- **Constructor** takes configuration options (immutable; behavior fixed at construction time).
- **Single primary method** named for the domain operation (`.read()`, `.analyze()`, `.export_*()`, `.generate()`, `.package()`, `.archive()`, `.publish()`).
- **Typed inputs** — paths or dataclasses, never `**kwargs`.
- **Typed result** that includes `diagnostics: tuple[Finding, ...]` per jBOM's Diagnostic Collection Principle.
- **No side effects** beyond the documented output (file at a known path, or returned dataclass).

`ChangeJournal` is the lone non-Producer service: it is a Tracker (context manager that records writes), not a Producer of a domain artifact.

## Audience framing

The SPCoast site is a **developer-time tool** as well as a customer-facing production catalogue. Releases with audit or DRC/ERC findings are intentionally visible — a developer reading the site sees current state, not a polished-final-only view. Strict quality gating belongs in the (B) release-lifecycle layer (out of v1 scope; see ADR 0002 and ADR 0004).

## Per-service contracts

Each service follows the **Producer Pattern** (above): constructor takes config; single primary method returns typed result with `diagnostics: tuple[Finding, ...]`. Side-effect services (anything that writes to disk or invokes a subprocess) return an `ExportResult` so callers receive the produced artifact path + diagnostics + command + timing + skipped flag uniformly. Pure-analysis services (`KicadProjectReader.read`, `MetadataAnalyzer.analyze`, `DesignAnalyzer.analyze`) return their domain result + diagnostics.

### `ExportResult` (common return type for side-effect services)

```python path=null start=null
@dataclass(frozen=True)
class ExportResult:
    """Uniform return type for any service that writes a file via subprocess or zip."""
    path: Path | None                  # the produced artifact; None when skipped
    diagnostics: tuple[Finding, ...]   # findings emitted during production
    command: tuple[str, ...] | None    # invoked argv (subprocess services); None for pure-Python services
    elapsed_seconds: float             # wall-clock time spent in the primary method
    skipped: bool = False              # True when service intentionally produced no output (e.g. fab.zip omitted because production/ missing)
```

Fields:
- `path` is `None` only when `skipped=True`. Successful producers always set `path` to the journaled artifact location.
- `diagnostics` carries warnings/info Findings (errors are raised, not returned, per ADR 0004's audit-vs-mechanical-error split).
- `command` is the argv given to the subprocess runner; useful for verbose-mode logging + contract-test assertions. `None` for services that don't invoke a subprocess (e.g. `ZipArchiver`).
- `elapsed_seconds` supports the dry-run timing summary + the optional structured-status mode (Phase 6+ deepening).
- `skipped=True` is for FabPackager when `production/` is empty, SourcePackager (never skips in v1 — it always emits source.zip), and any future opt-in artifact.

### `KicadProjectReader`

```python path=null start=null
class KicadProjectReader:
    def __init__(self) -> None: ...
    def resolve(self, path_or_basename: str | Path) -> ResolvedProject:
        """Wrap jbom.application.pcb_project_loader.resolve_pcb_input().
        Returns the kproj-owned ResolvedProject wrapper; raises on resolution failure."""
    def read(self, resolved: ResolvedProject) -> tuple[ProjectInfo, tuple[Finding, ...]]:
        """Read title-block + ${COMMENT9} from resolved.root_schematic + resolved.pcb_file.
        Apply per-field metadata precedence (see Metadata precedence section below).
        Walks (comment N "...") via jbom.common.sexp_parser until the
        jBOM upstream PR lands; then thin-wraps jbom.services.pcb_reader."""
```

#### Metadata precedence (per-field)

The generic "PCB-precedence rule" from the original DESIGN draft was too coarse: PCB title-blocks routinely omit `comment2`/`comment3`/`comment9` even on fabricated boards, so a blanket PCB-wins rule would lose the SPCoast-convention status field. The Phase 4 reviewer (MAJOR M1) flagged this; the locked plan already specifies per-field rules. kproj implements those rules:

| Field | Canonical source | Fallback | Notes |
|---|---|---|---|
| `title`    | PCB title-block | SCH title-block | Layout-complete projects may have empty PCB title; use SCH if blank. |
| `company`  | PCB title-block | SCH title-block | Same fallback semantics. |
| `rev`      | PCB title-block | SCH title-block | Where they differ legitimately (`pcb_rev` extends `sch_rev`), both are kept: PCB becomes `board_rev`, SCH becomes `design_rev`. |
| `date`     | PCB title-block | SCH title-block | Where they differ legitimately (PCB date follows SCH date within 90 days), the PCB date is used in `date`/`fab_date` and the SCH date is audit-only. |
| `comment1` (designer) | either side, must match | n/a | Audit warning if they disagree on a non-empty value; either non-empty value wins. |
| `comment2` (tagline) | SCH title-block | PCB title-block | PCB rarely sets comment fields. |
| `comment3` (overview continuation) | SCH title-block | PCB title-block | Same. |
| `comment9` (status) | SCH title-block | PCB title-block | Same. SPCoast convention. |
| `comment4..8` | unused | n/a | Reserved per locked SPCoast convention; ignored by kproj. |

All raw SCH and PCB values are retained inside `ProjectInfo` for the audit layer (so `sch_pcb_disagree` findings can carry both sides in their `value` field). The canonical/fallback choice only determines what kproj emits into the Jekyll front-matter.

### `MetadataAnalyzer`

```python path=null start=null
class MetadataAnalyzer:
    def __init__(self) -> None: ...
    def analyze(self, project_info: ProjectInfo, project_path: Path) -> AnalysisInfo:
        """Apply the audit heuristic list (below) to project_info + adjacent files.
        Returns AnalysisInfo with metadata Findings."""
```

### `DesignAnalyzer`

```python path=null start=null
class DesignAnalyzer:
    def __init__(self, kicad_cli: Path) -> None:
        """kicad_cli is the discovered executable path from common.kicad_install.find_kicad_cli()."""
    def analyze(self, resolved: ResolvedProject) -> AnalysisInfo:
        """Invoke `<kicad_cli> pcb drc` and `<kicad_cli> sch erc`, parse JSON outputs into Findings.
        Violations flagged as excluded/ignored in KiCad are suppressed by default."""
```

DRC subprocess: `<kicad_cli> pcb drc --format json --severity-all --output <tempfile> <resolved.pcb_file>`.
ERC subprocess: `<kicad_cli> sch erc --format json --severity-all --output <tempfile> <resolved.root_schematic>`.

JSON written to tempfile, read into memory, tempfile deleted. JSON parsed into `Finding` objects with `severity`, `field` (= violation type), `value` (= location string), `reason` (= violation message). No JSON files persist after the call.

### `PcbExporter`

```python path=null start=null
class PcbExporter:
    def __init__(self, kicad_cli: Path) -> None: ...
    def export_render(self, pcb_path: Path, side: Literal["top", "bottom"], output: Path) -> ExportResult: ...
    def export_step(self, pcb_path: Path, output: Path) -> ExportResult: ...
    # Future targets: export_svg, export_glb
```

Each method invokes `<kicad_cli> pcb` with the appropriate subcommand via the shared subprocess runner (see Subprocess runner section). Default ray-tracing for renders; default settings everywhere (no per-project tuning in v1).

### `SchematicExporter`

`kicad-cli sch export svg`'s `--output` argument is an OUTPUT_DIR, not a single file path. KiCad writes one SVG per sheet into the directory, named from the sheet hierarchy. `kicad-cli sch export pdf` may differ (TBD verify in Phase 6 against the kicad-cli 9.x build the user has installed). Both methods therefore work in a temp output directory + post-process discover-and-move pattern:

```python path=null start=null
class SchematicExporter:
    def __init__(self, kicad_cli: Path) -> None: ...
    def export_svg(self, sch_path: Path, output_file: Path, root_only: bool = True) -> ExportResult:
        """Run `<kicad_cli> sch export svg --output <tempdir> --pages 1 <sch_path>` (or omit
        --pages and discover the root-sheet file when root_only=True).
        Move the discovered root-sheet SVG from <tempdir> to output_file via the open
        ChangeJournal. Returns ExportResult(path=output_file, command=<argv>, diagnostics=...)."""
    def export_pdf(self, sch_path: Path, output_file: Path, all_sheets: bool = True) -> ExportResult:
        """Run `<kicad_cli> sch export pdf --output <tempdir-or-file> <sch_path>`. KiCad's
        pdf exporter may produce a single multi-sheet PDF directly to --output, or a directory
        with one PDF per sheet; the implementation discovers and moves into place accordingly.
        Returns ExportResult."""
```

Key mechanics:

1. Both methods create a private temp output directory under the ChangeJournal's staging area (so the temp files are journal-rollback-clean).
2. Both methods invoke kicad-cli with `--output <tempdir>` and pass `--pages <root-sheet-selector>` for SVG when `root_only=True`. The exact root-sheet selector is verified against the local kicad-cli help in Phase 6's contract tests (see Testing strategy).
3. After kicad-cli completes, the method discovers the produced file(s) (`*.svg` or `*.pdf` in the tempdir), validates exactly one matches the expected root sheet, and journal-moves it to `output_file`.
4. If kicad-cli produces zero files or more than one when only one was expected, the method raises a `SchematicExportError`, which the workflow catches and converts into a `Finding(severity=error, ...)` + triggers ChangeJournal rollback.

v1 emits only the root sheet as SVG (single file inline on version page) and the full multi-sheet PDF as a download. Per-sheet SVGs + hierarchical navigation are Phase 6+ deepening.

### `IbomGenerator`

```python path=null start=null
class IbomGenerator:
    def __init__(self, ibom_script: Path, python_exe: Path) -> None:
        """ibom_script is the discovered generate_interactive_bom.py path
        (from common.kicad_install.find_ibom_script(), run once in pre-flight).
        python_exe is KiCad's bundled Python interpreter
        (from common.kicad_install.find_kicad_python(); ADR 0008 Amendment 1 /
        kproj#10). Required, no default: the iBOM script imports pcbnew, which
        only resolves under KiCad's interpreter - never kproj's venv."""
    def generate(self, pcb_path: Path, output_dir: Path, name_format: str) -> ExportResult:
        """Invoke iBOM directly per ADR 0008:
          common.subprocess_runner.run([str(self.python_exe), str(self.ibom_script), ...args..., str(pcb_path)])
        run with env INTERACTIVE_HTML_BOM_NO_DISPLAY=1 so iBOM runs headless.
        Pre-flight already verified the script + interpreter exist; this method assumes they do.
        Returns ExportResult with path = produced HTML file."""
```

### `FabPackager`

```python path=null start=null
class FabPackager:
    def __init__(self, zip_archiver: ZipArchiver) -> None: ...
    def package(self, production_dir: Path, output: Path) -> ExportResult:
        """Discover jBOM's gerber pack and assemble <P>-<R>.fab.zip.

        Gerber-zip discovery (per ADR 0003 / jBOM convention):
          1. <production_dir>/<title>_<rev>.zip when title + rev are known.
          2. Otherwise: the single *.zip in production_dir (warn if zero or >1).
        The discovered zip is added to <P>-<R>.fab.zip under the normalized
        entry name `gerbers.zip` regardless of its source filename.

        Also reads bom.csv + pos.csv from production_dir and adds them under
        their canonical entry names.

        Findings:
          - warn if production_dir missing or empty (fab.zip omitted from output)
          - warn if production_dir outputs older than <pcb>.kicad_pcb mtime (stale)
          - warn if gerber-pack discovery is ambiguous (multiple *.zip candidates)

        Returns ExportResult with skipped=True (and diagnostics) when production_dir is missing/empty."""
```

### `SourcePackager`

The v1 source archive captures the **project artifacts** — the non-derived KiCad files for the project itself. It does NOT vendor external libraries (the SPCoast shared library, KiCad's bundled standard libraries, vendor-specific symbol/footprint sets); those are KiCad-install context, not project context.

This is sufficient for opening + editing the project: KiCad 6.0+ embeds all schematic symbols and PCB footprints used in the design directly inside the `.kicad_sch` and `.kicad_pcb` files, so a consumer who unzips the archive and opens `<Project>.kicad_pro` will see the schematic and the board render correctly without needing to install any external libraries. When a referenced library is genuinely missing on the consumer's machine KiCad's own UI surfaces the gap on open; v1 does not vendor a manifest file describing it.

```python path=null start=null
class SourcePackager:
    def __init__(self, zip_archiver: ZipArchiver) -> None: ...
    def package(self, project_dir: Path, output: Path) -> ExportResult:
        """Walk project_dir per include/exclude rules and assemble project
        files into output via ZipArchiver.
        Returns ExportResult with path=output and command=None."""
```

**Include**: `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb`, `*.kicad_sym`, `*.pretty/**/*.kicad_mod`, `*.kicad_dru`, `*.kicad_wks`, `fp-lib-table`, `sym-lib-table`, `README.md`, `LICENSE` (any extension), `CHANGELOG.md`.

**Exclude**: `*.kicad_prl`, `*-bak`, `*~`, `_autosave-*.kicad_*`, `*.kicad_lock`, `production/`, `gerbers/`, `bom/`, `*.ibom.html`, `*.step`, `*.svg`, `thumbnail.png`, render PNGs, `.git/`, `.github/`, `.vscode/`, `.idea/`, `.DS_Store`, `dist/`, `build/`, `node_modules/`, `venv/`, `__pycache__/`, `*.pyc`, `release.yaml`.

### Library enumeration

The per-project library list moved out of `SourcePackager` (and out of the source.zip) when the `SOURCE_README.md` manifest was dropped, but the *enumeration data* remains a v1 deliverable: the project's version page surfaces "this project uses the following libraries: ..." sourced from a per-project scan. The data layer is wired today; the rendering layer lands with kproj#4.

Each enumerated library is tagged with a `LibrarySource` discriminator so the version page can render the three buckets distinctly:

- `internal` - the library ships inside the source.zip via the include rules (lib-table entry with `${KIPRJMOD}` URI that does not contain a `..` escaping the project root). Informational for the consumer: "this is in your download."
- `external` - the library lives outside the project (absolute paths, `${KISYSMOD}`-prefixed, URLs, or `${KIPRJMOD}/../...` URIs that escape the project root). Actionable for the consumer: "clone or install this before all references resolve."
- `ambiguous` - the library is referenced by a `(lib_id "lib:name")` or `(footprint "lib:name")` somewhere in the design but has no matching `fp-lib-table` / `sym-lib-table` entry, so we cannot authoritatively classify it. Surfaced as a third bucket (not silently collapsed into `external`) because the information is real - the site can render it as a distinct callout to warn the consumer that something the design references isn't declared anywhere.

Classification precedence: a `fp-lib-table` / `sym-lib-table` entry wins over a bare `(lib_id ...)` reference for the same library name. A project that ships a lib-table entry for a lib and also references it from a schematic reports that lib once, with the lib-table's `source`.

- **Utility**: `common.kicad_libraries.enumerate_libraries(project_dir) -> tuple[LibraryRef, ...]`. Scans `fp-lib-table` + `sym-lib-table` + every `.kicad_sch` / `.kicad_pcb` / `.kicad_sym` under `project_dir`. Returns a stable-sorted (by `(name, source)`) tuple. Reproducible for a given `project_dir`.
- **Value object**: `model.library_ref.LibraryRef(name: str, source: LibrarySource)` - frozen, orderable.
- **Field**: `Publication.libraries: tuple[LibraryRef, ...]` (frozen; defaults to `()`).
- **Workflow**: `PublishWorkflow.build_publication(resolved, project_info, analysis_info)` calls the utility and threads the result onto the constructed `Publication`. This is DESIGN step 8.
- **Rendering**: `SitePublisher` consumes `Publication.libraries` when emitting the version-page front-matter / body. Tracked by kproj#4 - not modified in this PR.

### Project-global docs (datasheets + DESCRIPTION)

Alongside the library list, the project-global content model (per the EAGLE reference UX) includes prose docs and curated datasheet deep-links that are constant across board revisions. These render on the project section index (`<versions_dir>/<P>/_index.md`), not the per-version page.

kproj#29 (ADR 0010) retired the original per-project `*.pdf` disk-walk (`common.project_docs.discover_datasheets` / `discover_datasheet_files`, plus the `_copy_datasheets` site-copy step) in favour of deep-linking the shared, curated `plocher/SPCoast-inventory` document library — per jBOM#350's publish-mechanics resolution: no per-project PDF copies, ever.

- **Lookup**: `common.datasheet_library.read_datasheet_rows(project_dir, inventory) -> (rows, findings)` invokes `jbom -q bom <project_dir> --inventory <path> -f "reference,datasheet,datasheet_name" -o -` (PATH executable, `-m` fallback; global `-q` precedes the `bom` subcommand and suppresses jBOM's guidance diagnostics on stderr, kproj#41) live at publish time (ADR 0010 amends ADR 0003's read-not-invoke for this one narrow, read-only case) and parses structured per-reference `DatasheetRow` rows from stdout. When `inventory` is unset, the invocation is skipped entirely - no subprocess, no finding (kproj#36). `distinct_datasheet_names(rows) -> tuple[str, ...]` derives the case-insensitively deduped, sorted curated names from those rows; `read_datasheet_names` is a thin convenience wrapper composing both for callers that only need the distinct-name shape. Every other failure mode (jBOM missing/old/crashed, absent column) degrades to an advisory `datasheet_field_missing` warning `Finding` rather than raising.
- **URL construction**: `common.datasheet_library.build_datasheet_link(name, *, owner_repo=DEFAULT_DATASHEET_REPO) -> DatasheetLink` is a pure function building the two deterministic, `main`-branch URLs (view: GitHub blob; download: raw.githubusercontent.com) per jBOM#350's URL contract — no commit pinning, relying on the library's Never-Rename invariant. `owner_repo` is overridable (kproj#37's `--datasheet-repo`).
- **Advisory guard**: `common.datasheet_library.check_datasheet_links(names, library_repo) -> findings` is a read-only, never-blocking check against the conventional local datasheet-library clone (`config.DEFAULT_DATASHEET_LIBRARY`, overridable via `PublishWorkflow(library_repo=...)` for tests, or `KprojConfig.datasheet_library` / `--datasheet-library` in production), warning on an unresolvable name or an unpushed library clone.
- **DESCRIPTION**: unchanged — `common.project_docs.read_description(project_dir) -> str`; first of `DESCRIPTION.md` / `DESCRIPTION.txt` / `DESCRIPTION` at the project root wins; empty string when none.
- **Fields**: `Publication.datasheets: tuple[DatasheetLink, ...]` (frozen; default `()`) and `Publication.description: str` (unchanged).
- **Workflow**: `PublishWorkflow.run` calls the lookup + guard exactly once per publish (mirroring the GitHub-link single-evaluation pattern), merges their findings into `analysis` (visible for every outcome, private-skip included), and threads the resulting `DatasheetLink` tuple into `PublishWorkflow.build_publication(..., datasheets=...)`.
- **Rendering**: `SitePublisher._build_project_index_content` emits a `datasheets:` front-matter YAML list of `{name, view, download}` entries after the README + DESCRIPTION body; the site layer decides presentation (e.g. a Documentation list).
- **Configuration**: `KprojConfig.inventory: Path | None` (CLI `--inventory`/`KPROJ_INVENTORY` env/`~/.kproj.yaml` `inventory:` key precedence, no hardcoded fallback; `None` skips the `jbom bom` invocation entirely, kproj#36) forwards to `jbom bom --inventory` when set. `KprojConfig.datasheet_library: Path` / `datasheet_repo: str` (kproj#37) follow the same CLI/env/yaml tiers but keep SPCoast-convention hardcoded fallbacks (`DEFAULT_DATASHEET_LIBRARY` / `DEFAULT_DATASHEET_REPO`). `kproj --help`'s epilog documents the full precedence chain, every `KPROJ_*` var, and a `~/.kproj.yaml` example; a one-time INFO hint fires on first run when no yaml file exists and `inventory` is unset.

### `ZipArchiver`

```python path=null start=null
class ZipArchiver:
    def archive(self, source_paths: list[Path], output: Path) -> ExportResult:
        """Create a zip at output containing source_paths.
        Domain-agnostic. Used by FabPackager and SourcePackager.
        Returns ExportResult with path=output, command=None (no subprocess)."""
```

### `SitePublisher`

```python path=null start=null
class SitePublisher:
    def __init__(self, change_journal: ChangeJournal) -> None: ...
    def publish(
        self,
        publication: Publication,
        site_repo: Path,
        no_push: bool,
        dry_run: bool,
        *,
        force_outcome: _Outcome | None = None,
        site_profile: SiteProfile = GENERIC_SITE_PROFILE,
    ) -> PublishResult:
        """Compute new-release detection.
        Write <site_profile.versions_dir>/<P>/<R>.md (atomic; default: content/versions/...).
        Write <site_profile.versions_dir>/<P>/_index.md (the project section index; atomic; one per project, rewritten each publish from the README).
        For new releases: assets are already in place (PcbExporter et al wrote directly).
        git add + git commit + (unless no_push) git push.
        All writes journaled for rollback."""
```

Front-matter rendering happens inside `FrontMatterSummaryFormatter` (called from `SitePublisher`).  The formatter takes a `SiteProfile` and emits an explicit `layout:` field only when the profile declares one; under `GENERIC_SITE_PROFILE` (Hugo default) the field is omitted.  Body markdown comes from `Publication.body_md` (already rendered upstream with the audit/DRC tables).

Commit message format. Four distinct site-publish states, each meaningful in the site repo's publish log. The verb is chosen from file existence (`project_is_new` / `version_is_new`) plus the resolved `outcome` (`publish` = artifacts (re)generated, `refresh` = metadata-only):
- First-ever publish of a project: `add: <Project> <board_rev>`
- Brand-new version of an existing project: `publish: <Project>-<board_rev>`
- Existing version, artifacts regenerated because the SCH/PCB source changed: `republish: <Project>-<board_rev>`
- Existing version, metadata-only change (no artifact regen): `refresh: <Project>-<board_rev> (metadata updated)`
Note: this is the *site publish log*, not a source repo, so these verbs are informational/audit-oriented rather than driving semver/changelog automation.

### `ChangeJournal`

```python path=null start=null
class ChangeJournal:
    def __init__(self, site_repo: Path) -> None: ...
    def __enter__(self) -> "ChangeJournal": ...
    def __exit__(self, exc_type, exc, tb) -> bool:
        """If exc_type is not None, rollback."""
    def will_create(self, path: Path) -> None: ...
    def will_modify(self, path: Path) -> None: ...
    def mark_committed(self) -> None: ...
    def mark_pushed(self) -> None: ...
    def rollback(self) -> None: ...  # ADR 0005 semantics
```

## Audit heuristic list

Implemented by `MetadataAnalyzer`. Each heuristic produces a `Finding(severity, field, value, reason)`:

| Severity | Heuristic | Trigger |
|---|---|---|
| error | `kicad_sch_missing` | adjacent `.kicad_sch` doesn't exist |
| error | `kicad_pcb_missing` | adjacent `.kicad_pcb` doesn't exist |
| error | `placeholder_value` | field value is `${...}` literal, `DATE`, `Fab Date`, `Designer Name`, `Sheet Title Line N`, locale-default date |
| warning | `comment9_missing` | `${COMMENT9}` is empty or absent. v1 emits `status: active` as the default in this case (per locked Phase 1 closeout) and surfaces the warning so the user can populate the field. Promotion to `error` is deferred until after corpus bulk-populate (future ADR). |
| error | `comment9_taxonomy` | `${COMMENT9}` value not in `{experimental, active, retired, broken, replaced-by:<X>, private}` |
| warning | `sch_titleblock_empty` | `.kicad_sch` has empty/missing `(title_block ...)` stanza |
| warning | `pcb_titleblock_empty` | `.kicad_pcb` has empty/missing `(title_block ...)` stanza |
| warning | `sch_pcb_disagree` | non-legitimate string mismatch on a title-block field between SCH and PCB (excluding the legitimate `rev` and `date` patterns documented in CONTEXT history) |
| warning | `date_format` | populated date doesn't match `^\d{4}\.\d{2}$` |
| warning | `designer_format` | populated `comment1` doesn't match `^[A-Z][\w'-]+(\s+[A-Z][\w'-]+)+$` |
| warning | `rev_relation` | `pcb_rev` does not match `^<escaped sch_rev>[A-Z]+$` (board_rev must be design_rev + one or more uppercase-letter suffix). E.g. SCH `3.0` / PCB `3.0B` is OK; SCH `3.0` / PCB `3.0.1` or `3.0-beta` or `3.1` is a finding. |
| warning | `replaced_by_target_missing` | `replaced-by:<X>` references nonexistent project under `~/Dropbox/KiCad/projects/` |
| warning | `production_missing` | `<project_dir>/production/` missing or empty when fab artifacts expected |
| warning | `production_stale` | `production/<gerber>.zip` mtime more than 5 minutes older than `<pcb>.kicad_pcb` mtime. Single policy home: `MetadataAnalyzer._production_rules` (`FabPackager` emits no duplicate). |
| info | `github_link_missing` | environment diagnosis: the project has no GitHub backing; kproj identifies whether it is not a Git repository, lacks `origin`, or has a non-GitHub origin, then gives a tailored remedy. Visibility is preserved without exit-code escalation. |
| info | `github_link_unpushed` | GitHub backing exists but the current commit is not confirmed pushed; kproj advises pushing it. Same emitter as `github_link_missing`; exit-neutral. |

## Front-matter shape

What `SitePublisher` writes into `<site_profile.versions_dir>/<Project>/<board_rev>.md` (YAML front-matter, then body). **This shape is the authoritative kproj contract.** The site at `$SITE_REPO` (see `src/kproj/config.py::DEFAULT_SITE_REPO` for the canonical filesystem default) is now a Hugo site — the previous Jekyll-era site was migrated in a companion PR (`SPCoast/SPCoast.github.io` orphan branch `main`), and the pre-migration Jekyll state is preserved at the `archive/jekyll-final` tag of that repository.

The field set below reflects the `GENERIC_SITE_PROFILE` (Hugo default). The example shown assumes GENERIC — `layout:` is omitted (Hugo picks layout by section). A Jekyll-shaped custom `SiteProfile` with `layout_field="eagle"` would emit `layout: eagle` at the top of the block; the rest of the field set is backend-agnostic.

```yaml path=null start=null
iskicad: true                      # Phase 1 closeout discriminator: true | 'obsolete'
# layout: eagle                    # omitted under GENERIC (Hugo picks by section); Jekyll profile would emit it
sidebar: spcoast_sidebar
project: <project-basename>        # consumed by eagle.html's site.versions | where: "project", page.project
title: <board_rev>                 # e.g. 1.0B — per-version key; consumed by version tabs
date: <RFC3339>                    # Hugo's reserved publish date = kproj execution time (parseable). VOLATILE: ignored in new-release detection so a plain re-run stays a no-op.
issue_date: <YYYY.MM>              # PCB title-block date (SPCoast convention). Custom key; Hugo ignores it. (Was `date:` pre-Hugo; renamed because Hugo requires `date` to be a parseable date.)
design_rev: <sch_rev>              # kproj convention; not consumed by eagle.html
board_rev: <board_rev>             # same as title; convenience for grep/audit
designer: <comment1>               # consumed (informational)
fabricated: <YYYY-MM>              # truthy date string when PCB has been fabbed; gates eagle.html's "First built" line
fab_date: <YYYY-MM>                # optional explicit fab date (defaults to title-block date)
tagline: <comment2>                # consumed (one-line description)
overview: <comment2 + comment3>    # consumed via markdownify
company: <company>                 # used to derive tags
tags: [<company>, kicad]           # kproj-authoritative tag set. If company contains "/", split. The site-setup PR extends _data/tags.yml allowed-tags to include "kicad" and any company values kproj emits; this is part of the locked site-setup PR scope, not an open question. Until that PR lands, non-allowlisted tags emit to front-matter but don't render as buttons — still searchable in the front-matter source.
status: <comment9>                 # emitted verbatim per locked taxonomy: experimental/active/retired/broken/replaced-by:<X>
publish: true                      # REQUIRED gate — eagle.html only renders artifacts/version body inside {% if version.publish == true %}
image_path: /versions/<P>/<R>/<P>-<R>.thumbnail.png   # ABSOLUTE site path (live site convention)
images:
  - {image_path: /versions/<P>/<R>/<P>-<R>.top.png,    title: Top}
  - {image_path: /versions/<P>/<R>/<P>-<R>.bottom.png, title: Bottom}
  - {image_path: /versions/<P>/<R>/<P>-<R>.sch.svg,    title: Schematic}
artifacts:
  - {path: /versions/<P>/<R>/<P>-<R>.sch.pdf,    tag: schematic-pdf,   type: download, post: Full schematic (all sheets)}
  - {path: /versions/<P>/<R>/<P>-<R>.ibom.html,  tag: interactive-bom, type: download, post: Interactive HTML BOM}
  - {path: /versions/<P>/<R>/<P>-<R>.step,       tag: step-model,      type: download, post: 3D STEP model}
  - {path: /versions/<P>/<R>/<P>-<R>.fab.zip,    tag: fab-pack,        type: download, post: Fab-house bundle (BOM + POS + gerbers)}
  - {path: /versions/<P>/<R>/<P>-<R>.source.zip, tag: source-archive,  type: download, post: KiCad source archive}
github_url: https://github.com/<owner>/<repo>   # OPTIONAL (kproj#30); omitted (key absent) unless the
                                                 # project directory is a git repo with a pushed GitHub
                                                 # `origin` remote (see § GitHub project link below)
# kproj-emitted, not yet consumed by eagle.html (reserved for site-setup-PR layout enhancement):
audit: {errors: N, warnings: M}
drc:   {errors: N, warnings: M, exclusions: K}
erc:   {errors: N, warnings: M, exclusions: K}
```

### GitHub project link

kproj#30: when the KiCad **project directory itself** is a git repository
(independent of the SPCoast site repo), kproj optionally surfaces a
"see/fork on GitHub" link on the version page. Detection
(`common.github_link` — see below) uses **local git metadata
only**; it never runs `git fetch` and never makes a network call, so a
stale local view of the remote can only make the feature conservative
(omit the link), never wrong.

Locked decisions for the ticket's open design points:

- Only the `origin` remote is considered when several exist.
- The link targets the repo root (`https://github.com/<owner>/<repo>`),
  not a tree/branch-specific URL, so it stays valid across board
  revisions.
- "Unpushed" (no upstream tracking configured, or local `HEAD` ahead of
  / diverged from the last-known upstream ref) omits the link entirely
  rather than downgrading to a repo-root link.

**Single-evaluation guarantee.** `kproj.common.github_link.detect_github_link(project_dir)
-> GithubLinkDetection` is the *only* function in that module that
touches git; `PublishWorkflow.run` calls it exactly once per publish
(right after DESIGN steps 2-3, read + analyze) and threads the one
resulting `GithubLinkDetection` to both consumers: `detection.url` is
passed as `PublishWorkflow.build_publication`'s `github_url` parameter
(front-matter), and the pure `finding_for_detection(detection, ...)`
(no I/O) derives the audit finding below. The front-matter `github_url`
and the advisory finding can therefore never disagree - there is one
detection per publish, not one per consumer. `derive_github_link` /
`derive_github_link_finding` remain as detect-and-return convenience
wrappers around `detect_github_link` for standalone callers (tests,
one-off scripts); kproj's own pipeline does not call either, precisely
to avoid two independent detection passes.

`FrontMatterSummaryFormatter` emits the `github_url:` key only when
non-empty. Front-matter-only emission is intentional for this PR
(matches the `audit`/`drc`/`erc` precedent above: kproj emits the data,
visible rendering is a Site-setup PR concern - see that list's new item
below).

**Absence-highlighting** (kproj#30 clarified requirement): the old
EAGLE-era site linked every project to its GitHub repo; a KiCad project
silently missing that backing would be a regression from that baseline
that the maintainer should actively see, not a state kproj quietly
tolerates. `finding_for_detection` surfaces this as a non-fatal
`info` `Finding` (never raises, never blocks publish; `source="audit"`
so it renders in the existing Metadata Audit table - see the
`github_link_missing` / `github_link_unpushed` rows in § *Audit
heuristic list*) whenever the link is absent. `PublishWorkflow.run`
merges this finding into the analysis right after DESIGN steps 2-3
(read + analyze), so it surfaces on every outcome including
`private-skip`, not only on a full publish.

For `status == "private"`: no file is written (private-skip outcome). For `status ∈ {"retired", "replaced-by:<X>"}`: `iskicad: 'obsolete'` instead of `true`.

**Site-setup PR scope** (locked in Phase 1 closeout; mandatory Phase 5/6 prerequisite; NOT in kproj itself):

kproj is the driver of the site's evolution from EAGLE-era to KiCad-aware. The site-setup PR brings the live SPCoast site up to consume kproj's authoritative emission contract. None of these are open design questions — they're follow-through work on a decision already taken.

1. Repurpose `electronics.html` (filter on `iskicad`), add `eagle-archive.html` (filter on `iseagle`), update the sidebar TOC to split into "KiCad Projects" + "Eagle Projects" — the migration-framed shape from the Phase 1 closeout.
2. Extend `_data/tags.yml` `allowed-tags` to include `kicad` and any new company names emitted by kproj. Without this, kproj-emitted tags are present in front-matter but don't render as buttons.
3. Extend `_layouts/eagle.html`'s status-conditional block to recognize the v1 taxonomy values (`active`, `retired`, `replaced-by:<X>`) that don't currently match its `mature/released/replaced/broken/experimental` branches. v1 emits the locked kproj taxonomy verbatim; the layout PR adds the new branches.
4. Optionally add quality-badge rendering for `audit`/`drc`/`erc` front-matter (deferred deepening; not v1-blocking). KiCad has DRC/ERC concepts EAGLE did not; surfacing the counts is a KiCad-specific UI evolution.
5. Render `github_url` (when present in the front-matter) as a visible "see/fork this project on GitHub" link on the version page (kproj#30; human-ruled scope split - kproj v1 emits the data, this PR renders it).
6. Future: a dedicated `kicad.html` layout when KiCad-specific UI elements (inline iBOM viewer, inline STEP preview, hierarchical schematic navigation) outgrow `eagle.html`. Out of v1 site-setup-PR scope; tracked as a Phase 6+ deepening candidate.

Body content (below the `---` front-matter terminator): the audit + DRC/ERC findings rendered as two adjacent Markdown tables via `MarkdownTableFormatter`. Optionally followed by README.md content if the user wants verbose project documentation in the version body (Phase 6 decision; for v1, body is just the tables).

`<versions_dir>/<Project>/_index.md` (the project section index) covers project-level metadata; body content is the project's README.md content (always rewritten). It is a single page per project (a Hugo section index), rewritten on each publish to reflect the most-recent-publish project-global state; kproj no longer writes a separate `pages/<Project>.md`.

## Site-repo git workflow

Inside `SitePublisher.publish()` (after all writes are staged via `ChangeJournal`):

```bash path=null start=null
git -C <site_repo> add <touched files>
git -C <site_repo> commit -m "<commit-message>"
journal.mark_committed()
git -C <site_repo> rev-list --count @{u}..HEAD
git -C <site_repo> push    # when ahead and not no_push
journal.mark_pushed()
```

Commit messages per pattern in *Per-service contracts › SitePublisher*. Push eligibility depends on the repository being ahead of upstream, not solely on this invocation making a commit: a final ordinary run flushes commits accumulated by `--no-push`; a `--no-push` or `--dry-run` run reports the debt without pushing. Missing upstream/detached HEAD is an advisory INFO finding. Push target is whatever branch is checked out (user keeps the site repo on the deployment branch; kproj does not `git checkout`).

## Site-management commands (`list`, `delete`)
These commands operate on published site-repo state (not KiCad source resolution), and are intentionally generic so they can scale beyond KiCad-specific workflows while reusing kproj's project/version directory conventions.
- `kproj list [project]` reports discovered versions (`*.md` excluding `_index.md`) for a resolved project identifier. When `[project]` is omitted, it defaults to `.` and resolves from CWD using publish-style project resolution.
- `kproj list --all` lists every discovered published project/version shape.
- List output is one line per project in the format: `<project> [<natural-ordered versions>]`.
- `kproj delete [project] --version <board_rev>` deletes one version page plus its per-version asset subtree.
- `kproj delete [project]` is preview-only: it emits deletion targets and exits non-zero.
- `kproj delete [project] --force` deletes the full project subtree from both `<versions_dir>/<Project>/` and `<assets_dir>/<Project>/`.
Delete safety semantics:
- No interactive reconfirmation prompt (operator-driven workflow).
- Version delete fails on the last published version unless `--force` is provided.
- Last-version delete with `--force` escalates to full-project delete.
- Missing project/version targets fail fast with no writes.
Delete execution + git semantics:
1. Resolve delete targets from `SiteProfile`.
2. Register files under those targets with `ChangeJournal` as `will_modify`.
3. Delete target files/directories from disk.
4. Stage with `git add -A <targets>` and inspect staged names.
5. Commit with delete-specific messages:
   - `delete version <VER>`
   - `delete project <list of VERs deleted>`
6. Push unless `--no-push`, mirroring publish behavior.
`--dry-run` on destructive delete paths is read-only and reports exact paths that would be removed.

## Exit code mapping

`cli/main.py` maps `PublishResult` to process exit codes:

| Code | When |
|---|---|
| 0 | `outcome` in `{published, refreshed, noop, private-skip}` AND no warning/error findings |
| 1 | `outcome` in `{published, refreshed, noop, private-skip}` AND at least one warning/error finding exists |
| 2 | `outcome == failed` (pre-flight failure, mid-pipeline exception, rollback triggered) |

## Dry-run semantics

`PublishRequest.dry_run = True` short-circuits all side effects:

- Skip pre-flight site-repo cleanliness check (no writes will happen anyway).
- Run `KicadProjectReader.read` (read-only).
- Run `MetadataAnalyzer.analyze` (read-only).
- Run `DesignAnalyzer.analyze` (read-only; JSON in-memory only, no JSON files written to disk).
- **Skip** `PcbExporter`, `SchematicExporter`, `IbomGenerator`, `FabPackager`, `SourcePackager` invocations.
- **Skip** all writes to the site repo.
- **Skip** git writes on the site repo; a read-only upstream-ahead probe may run to report pending commit debt.
- Log to stderr: pre-flight/runtime status, a compact findings summary (counts by source/severity), and the would-be public destination. The destination derives `baseURL` from `<site_repo>/hugo.toml`; if unavailable, kproj prints the site-relative URL.

`--dry-run` is read-only and idempotent. Wall-clock time is dominated by the DRC/ERC subprocess invocations (typically seconds per project, longer for boards with many violations).

## Verbosity
`cli.main` calls `common.logging_setup.configure(verbose_level, debug)` after `parse_args` and before `workflow.run`, mapping the CLI flags onto the `kproj`-namespaced logger:
| Flags | kproj logger level | Emits |
|---|---|---|
| (none) | WARNING | Runtime/publish status, compact findings summary, and mechanical failures. |
| `-v` / `--verbose` | INFO | Default output plus subprocess (kicad-cli / iBOM / git) argv on every invocation; per-artifact Make-style regen decisions; `production_stale` tolerance suppression (with mtime delta); BOM/POS candidate selection. |
| `-d` / `--debug` | DEBUG | Everything at INFO plus subprocess return codes and captured stdout/stderr on completion. |
`-d` wins when both flags are present. The stderr handler is attached only to the `kproj` root logger with `propagate=False`, and handler attachment is idempotent (repeat `configure` calls do not stack handlers). Third-party loggers (`jbom`, `urllib3`, ...) keep their pre-configure levels, so a `-d` run does not turn into a firehose from unrelated libraries.
Audit / DRC / ERC findings are always preserved in `PublishResult` for version-page tables/front-matter counts and exit-code mapping. Terminal stderr emits an aggregate findings summary by default and under `-v`; detailed per-finding rows via `StderrFormatter` are emitted only when `-d` is set. Logging remains additive to finding/report generation, not a substitute for it.

## Testing strategy

Per the user's hygiene rule ("Use Test Driven Development for all functionality"), Phase 6 implements tests first, then code (red-green-refactor via `tdd` skill).

### Layer principles

The three test layers each have a different evolution cadence and a different reason to exist; tests at one layer never duplicate the responsibilities of another. (Distinction inherited from jBOM's hard-learned lesson.)

- **Behave Gherkin features (`tests/features/`)** — functional feature testing. The acceptance gate for user-expectation correctness and regression prevention. Each scenario maps directly to a PRD user story; scenarios are written in the *user's vocabulary*, not the implementation's. **Additive only.** Once a scenario is correct, it never changes unless the user-facing behavior it documents changes. New stories add new scenarios; existing scenarios never get rewritten to track internal refactors. These tests never replicate implementation details.
- **Unit tests (`tests/unit/`)** — implementation + internal design testing. Tests the kproj code surface that the Behave scenarios exercise indirectly. **Evolves with the implementation.** When a service's internal contract changes, the unit tests change with it. Unit tests never replicate functional details that belong in Behave scenarios; they exercise types, dataclass shapes, mocked subprocess invocations, and edge cases at the API level. Coverage target is per-service, per-method.
- **Contract tests (`tests/contract/`)** — external-tool surface testing. Validates that kproj's assumptions about kicad-cli + iBOM (output shapes, file layouts, JSON schemas, exit codes) actually hold against the locally-installed binary. **Evolves with the external tool.** When a KiCad version changes the JSON shape of `pcb drc`, the contract test catches it; unit tests with mocked subprocess do not. Contract tests are `@pytest.mark.skipif`-gated on `common.kicad_install.find_kicad_cli()` succeeding so CI without KiCad skips the layer rather than failing it.

**Summary of distinct duties:**

- Behave: "does this user story still hold?" (additive, user-vocabulary)
- Unit: "does this code still do what the design says?" (evolves with code, implementation-vocabulary)
- Contract: "does the external tool still produce what we assume?" (evolves with the external tool)

### Unit tests — `tests/unit/`, pytest

Per service + per model module. Each unit test:
- Constructs a service with controlled config.
- Calls the service's primary method with controlled input (mocked file paths via `tmp_path` fixture; mocked subprocess calls via `monkeypatch` or `subprocess.run` stubs).
- Asserts on the typed return + diagnostics.

Test files:
- `tests/unit/model/test_project_info.py`
- `tests/unit/model/test_finding.py`
- ... (one per model module)
- `tests/unit/services/test_kicad_project_reader.py`
- `tests/unit/services/test_metadata_analyzer.py`
- ... (one per service module)
- `tests/unit/formatters/test_stderr_formatter.py`
- ... (one per formatter)
- `tests/unit/test_config.py`
- `tests/unit/test_cli.py` (argparse plumbing + exit-code mapping)

### Contract tests — `tests/contract/`, pytest

Contract tests validate the *external surface* of every tool kproj invokes. They run real `kicad-cli` against tiny fixture projects and assert on the produced output shape — file names, directory layout, JSON schema, exit codes — not the file *contents*. The goal is to catch a kicad-cli version-skew that would otherwise only surface as a Phase 7 integration failure.

Each contract test is `@pytest.mark.skipif` gated on `common.kicad_install.find_kicad_cli()` succeeding; CI environments without KiCad installed skip the layer rather than fail it. Local developer machines (and the Phase 7 validation host) always run them.

Test files:
- `tests/contract/test_kicad_cli_drc.py` — `kicad-cli pcb drc --format json` produces the expected top-level JSON keys (`source`, `coordinate_units`, `violations`); each violation has `severity`/`type`/`description`/`items[]`.
- `tests/contract/test_kicad_cli_erc.py` — same shape for `kicad-cli sch erc --format json`.
- `tests/contract/test_kicad_cli_sch_export_svg.py` — `--output <tempdir>` is OUTPUT_DIR; produces `*.svg` per sheet; `--pages` selector exists and selects single sheet.
- `tests/contract/test_kicad_cli_sch_export_pdf.py` — verifies whether `--output` is a file or directory for the local kicad-cli build; locks the SchematicExporter implementation choice.
- `tests/contract/test_kicad_cli_pcb_render.py` — `--side top|bottom --preset follow_plot_settings --output <file>.png` produces a PNG.
- `tests/contract/test_kicad_cli_pcb_step.py` — `pcb export step --output <file>.step` produces a STEP file.
- `tests/contract/test_ibom.py` — the discovered `generate_interactive_bom.py` accepts `--no-browser --no-compression --dest-dir --name-format --extra-data-file --dnp-field --extra-fields --include-tracks` and produces a single HTML file named per `--name-format`.
- `tests/contract/test_kicad_install_locator.py` — `common.kicad_install.{find_kicad_cli, find_ibom_script, find_plugins_dir, kicad_version}` return paths that exist and a sane version tuple.

Fixtures for contract tests are minimal (a 1-component PCB with a 1-sheet schematic) so the layer is fast; the goal is shape validation, not project coverage.

### Behave Gherkin features — `tests/features/`

The Gherkin scenarios from PRD.md user stories become Behave features. Each feature exercises `PublishWorkflow.run()` against a fixture project + a fixture site repo (`tmp_path` based).

Feature files:
- `publish.feature` — Stories 1, 13 (publish + no-op).
- `dry_run.feature` — Story 2.
- `project_resolution.feature` — Story 3.
- `findings_surfaced.feature` — Stories 4, 5.
- `metadata_refresh.feature` — Story 6.
- `private_status.feature` — Story 7.
- `batch_safety.feature` — Stories 8, 9 (no-push + mid-pipeline failure rollback).
- `site_repo_cleanliness.feature` — Story 10.
- `verbose.feature` — Story 12.

Stories 14–18 (visitor / consumer-facing) are Phase 7 manual validation against the live site, not Behave scenarios (they cross the Jekyll build).

### Fixtures — `tests/fixtures/`

- `cpNode-Xiao-68x90/` — a minimal fixture project mirroring the Phase 7 target's structure (PCB + SCH + populated title-block). Used by happy-path tests.
- `private-project/` — fixture with `${COMMENT9} = private`.
- `audit-warning-project/` — fixture with audit warnings (e.g. designer not in FirstName LastName form).
- `placeholder-project/` — fixture with `${PROJECTNAME}` literal in title.
- `ibom-missing/` — a fixture used to test pre-flight failure when the iBOM plugin path is patched away.

### Coverage expectations

Per the hygiene rule, all unit + functional tests pass before any commit. Coverage target: 100% of public service methods + Workflow paths. Implementation modules whose only side effect is subprocess invocation (PcbExporter, SchematicExporter, IbomGenerator, DesignAnalyzer) have their subprocess calls mocked in unit tests; their integration with real `kicad-cli` is validated in the contract test layer; full end-to-end use is validated in Behave scenarios against real fixture projects. The three layers together cover the failure modes the Phase 4 reviewer flagged.

## Cross-cutting concerns

### Logging

`logging.getLogger("kproj")` root. Handlers configured in `cli/main.py` based on verbose/debug flags. Format: `<level> [<step>] <message>` (no timestamp — CI logs add their own).

### Secrets

None. kproj v1 does not call the GitHub API. The site-repo `git push` uses the user's locally-configured git credentials (SSH key or credential helper). No `KPROJ_TOKEN` or similar in v1.

### Error handling

- `KicadProjectReader.resolve` failures (zero / multiple `.kicad_pro` candidates) → exit 2 with jBOM's diagnostic.
- Subprocess failures (non-zero exit from kicad-cli / iBOM / git) → captured, surfaced on stderr, trigger ChangeJournal rollback if mid-publish, exit 2.
- File-system errors (permission, disk full) → trigger rollback, exit 2.
- `git push` rejection → `git reset --hard HEAD^` to undo the local commit, exit 2.
- Subprocess timeout (`subprocess.TimeoutExpired`) → captured by the shared subprocess runner (see Subprocess runner section below), surfaced on stderr, rollback, exit 2.
- Signal interruption (`KeyboardInterrupt`, `SIGTERM` handler) → the open ChangeJournal's `__exit__` catches the `BaseException`, performs rollback, re-raises so the process exits with the standard signal-handling exit code.

All exceptions bubble up to `cli/main.py`'s top-level handler, which formats and exits.

### Subprocess runner

All subprocess invocations (kicad-cli, iBOM script, git) go through a shared `common.subprocess_runner` utility that:

- Wraps `subprocess.run` with per-step timeouts (default: 120s for kicad-cli + iBOM, 30s for git operations; both configurable via `~/.kproj.yaml`).
- Captures stdout + stderr into the run's verbose-mode log.
- Translates `subprocess.TimeoutExpired` into a kproj-level `SubprocessTimeoutError` carrying the command + elapsed time.
- Translates non-zero return into a `SubprocessFailedError` carrying the command + stdout + stderr.
- Re-raises `KeyboardInterrupt` after attempting to terminate the child process cleanly (SIGTERM, 5s grace, then SIGKILL).
- Returns a `SubprocessResult` dataclass (`command`, `returncode`, `stdout`, `stderr`, `elapsed_seconds`) on success.

This utility is the only place in kproj that calls `subprocess.run`; services depend on it via import. Mocking `common.subprocess_runner.run` in unit tests is sufficient to stub all external invocations.

### Python imports

kproj imports from jBOM (library-only, per ADR 0003):
- `jbom.application.pcb_project_loader` (project resolution)
- `jbom.services.pcb_reader`, `jbom.services.schematic_reader` (title-block reading)
- `jbom.common.sexp_parser` (S-expression walking for COMMENT9 until upstream PR)
- `jbom.common.types` (TitleBlockMetadata, Diagnostic — reused as foundation for kproj's Finding)

kproj does NOT import:
- `jbom.application.fabrication_orchestration` (kproj reads `production/`, doesn't invoke jBOM)
- `jbom.cli.*` (CLI surface; not for library use)
- `jbom.plugin.*` (KiCad plugin code; kproj is not a plugin)

### Python packaging

`pyproject.toml` (already in the repo): Python ≥3.11, MIT, hatchling build, `kproj = "kproj.cli.main:main"` console-script entry point. `uv sync` for dev environment; CI installs via `pip install -e .[dev]` to avoid the local `tool.uv.sources` override.

### Performance assumption

v1 makes an unbounded assumption that a full `kproj` invocation against a typical SPCoast project is fast enough not to need per-step subsetting (no `--step <name>` flag, no `--only-render` / `--only-ibom` switches). The expected runtime budget is on the order of tens of seconds per project, dominated by kicad-cli's DRC/ERC + iBOM HTML generation + STEP export.

If POC validation or tracer-bullet work proves this assumption wrong — i.e. typical runs are slow enough that quick iteration is painful — BOTH the performance problem AND the debugability/subset problem get re-opened together. The fix could be:

- Adding `--step <name>` for one-shot debugging.
- Parallelizing independent exporters (PCB renders + SVG exports + iBOM are pure functions of the PCB, can run concurrently).
- Adding a cache layer keyed on PCB mtime.

Until empirical evidence justifies it, kproj does not pre-architect for these. The escape hatch is documented in PRD's "Out of Scope" list (`--step` deferred) and ADR 0007 (CLI surface intentionally minimal).
