# Changelog

## [Unreleased]

### Changed

- `yoyo review` handles big pull requests: up to 40 changed functions (was a silent 15), ranked non-test first, then by lines changed; the comment says "40 of 89". The diff is split into ~50 KB chunks of whole files reviewed in parallel instead of one call over the whole diff.
- Two-pass review: each chunk proposes candidate defects, then one call checks every candidate against its enclosing function's source and diff hunk and keeps only the ones that hold up.
- The report has `usage` (model calls, input and output tokens) and the comment footer shows it.

### Fixed

- Network errors (connection resets, timeouts) are retried twice, and API and `--json-out` failures say which step failed.

## [1.16.0] - 2026-12-22

### Added

- `yoyo review --max-findings N` (1-20, default 3) and the matching `max-findings` Action input. The prompt and the code cap both follow it, and ranking still keeps the most severe findings first.

## [1.15.1] - 2026-12-22

### Fixed

- The GitHub Action now posts its pull request comment for a `fail` verdict. GitHub runs composite steps with `bash -e`, so the review step used to end on yoyo's exit code 1 before writing its outputs, which skipped the comment.

### Changed

- CI uses `Swatinem/rust-cache`, saves caches only on `main`, and builds with `CARGO_INCREMENTAL=0`, so pull requests restore a warm cache instead of each writing their own.

## [1.15.0] - 2026-12-22

### Added

- `yoyo review --base <ref>` reviews the current branch before merge: it maps the diff to changed functions through the bake index, adds each one's blast radius, runs an optional `--check` command, and asks one model (Anthropic via `ANTHROPIC_API_KEY`, default `claude-opus-5-5`, or OpenAI via `OPENAI_API_KEY` + `YOYO_REVIEW_MODEL`) for a verdict with at most 3 findings. Exit code 1 on a `fail` verdict; `--json` and `--json-out FILE` for machine-readable output.
- `review` MCP tool: the same evidence (changed symbols, blast radius, check result) with no model call, so agents can check their own work before opening a pull request.
- GitHub Action (`action.yml`): installs the release binary, runs `yoyo review`, keeps one pull request comment up to date, and fails the job on a `fail` verdict. Fork pull requests without secrets get an evidence-only `warn`.

### Changed

- The review output contract is enforced in code: findings are capped at 3, a failing check always fails the review, and `pre_existing` findings never fail it.

### Fixed

- CI and release workflows moved from the retired `macos-14` runner to `macos-15`.

## [1.14.3] - 2026-03-24

### Changed

- Intel macOS release automation now consumes a reusable ONNX Runtime asset declared in `packaging/onnxruntime/assets.json`, with a dedicated workflow to rotate that asset when the runtime version changes.

### Fixed

- Homebrew install checks now create their temporary local tap without Git metadata, so Linux formula validation no longer fails on missing Git author identity.

## [1.14.2] - 2026-03-24

### Fixed

- Release automation and Homebrew install checks now target a supported GitHub-hosted Intel macOS runner label, so Intel macOS validation can actually execute instead of being rejected at workflow scheduling time.

## [1.14.1] - 2026-03-24

### Fixed

- Homebrew installs now support Intel Macs by publishing a dedicated `x86_64-apple-darwin` release archive and wiring the formula template to choose the correct macOS artifact for both Apple Silicon and Intel CPUs.

### Changed

- Release automation now computes separate Homebrew SHA256 values for Apple Silicon macOS, Intel macOS, and Linux tarballs before updating the tap formula.
- GitHub Actions now verifies Homebrew installs from both the repo template and the tap formula on Linux, Apple Silicon macOS, and Intel macOS.

## [1.14.0] - 2026-03-15

### Added

- `yoyo.json` can now store project conventions such as languages, frameworks, style rules, and recurring commands so agents can pick up repo context without being re-prompted each session.

### Changed

- `boot` now surfaces `project_conventions` from `yoyo.json` alongside runtime policy guidance, making repo style and framework context part of the base MCP session payload.
- Guarded runtime bootstrap now creates `yoyo.json` as the single repo contract for runtime policy and conventions, with agent-managed guidance instead of the old hidden config model.

## [1.13.1] - 2026-03-15

### Changed

- Bake artifacts now live under `.bakes/latest/` instead of `bakes/latest/`.
- `bake` now adds `.bakes/` to the git exclude file automatically for git repos, including worktree-style `gitdir:` checkouts.
- yoyo now treats `.bakes/` as managed cache and skips both `.bakes/` and legacy `bakes/` artifact directories during indexing and project snapshots; the repo runtime contract lives in `yoyo.json`.

## [1.13.0] - 2026-03-15

### Added

- Baked indexes now persist scope metadata and scope dependency edges, so scoped monorepo context survives SQLite writes and can be reused across read paths.
- Mixed-repo dependency tracking now covers generated and backend edges, which improves dependency-driven scoped invalidation during refreshes.

### Changed

- `bake`, `boot`, and scoped read flows now reuse stored scope summaries and reverse dependency edges instead of rebuilding that context ad hoc.

## [1.12.1] - 2026-03-14

### Fixed

- Clojure indexing, import extraction, and search now use a true tree-sitter-backed analyzer instead of the lightweight s-expression fallback.
- Clojure write guards now derive syntax failures from the parser-backed analyzer, keeping the indexed language slice and guarded write path aligned.

## [1.12.0] - 2026-03-14

### Added

- yoyo now bootstraps `yoyo.json` automatically for supported interpreted languages when a guarded write needs runtime config and the file is missing.

### Changed

- Auto-generated runtime config now starts from least-privilege defaults: file-targeted commands are scaffolded, `allow_unsandboxed` stays `false`, and runtime checks remain disabled until the user edits the file explicitly.
- Guarded write payloads now surface a warning when yoyo creates `yoyo.json`, including a direct message that users can edit the file if they want broader access.

## [1.11.0] - 2026-03-14

### Added

- Initial Clojure support for `bake`/`symbol`/`supersearch`: function indexing, namespace import extraction, and structured search via a lightweight s-expression analyzer.
- Retry-loop eval coverage now spans Rust and Python fixtures, proving `guard_failure -> inspect -> retry -> success` across compiler-backed and interpreter-backed write guards.

### Changed

- Clojure source files (`.clj`, `.cljs`, `.cljc`) now participate in write guards through a safe syntax check for unbalanced delimiters and unterminated strings.
- Configured runtime feedback now treats `clojure`, `clj`, and `bb` like other interpreters: file-targeted commands are allowed, inline eval forms are rejected, and Clojure runtime failures roll writes back through the shared guard path.
- Fixed Python/Clojure module path normalization so `src/`, `lib/`, and `test/` roots no longer leak into qualified names.

### Fixed

- Release automation now checks out the yoyo source repo before updating the Homebrew tap, so `packaging/homebrew/yoyo.rb.template` is available during formula generation.

## [1.10.0] - 2026-03-14

### Added

- `retry_plan` MCP tool and `yoyo retry-plan` CLI command: turns a failed guarded write into a bounded retry plan with targeted `inspect` context, `next_hint`, and explicit stop conditions.
- Machine-readable `guard_failure` payloads for guarded writes, including `operation`, `phase`, `retryable`, `files_restored`, and per-file structured errors.
- Eval runner coverage for guarded write retries (`guard_failure -> inspect -> retry -> success`) with the Rust fixture task `rw-006`.

### Changed

- Guarded writes now cover interpreter-backed syntax checks for JavaScript, Python, Ruby, PHP, and Bash in the same rollback path as compiler-backed languages.
- Runtime smoke checks are now opt-in and file-targeted only: unsandboxed runtime execution requires explicit config, commands must target `{{file}}` or `{{abs_file}}`, and inline eval forms like `python -c` are rejected.
- Added first-class workflow guidance for recovering from `guard_failure`, then exposed that guidance as a structured MCP/CLI planner instead of leaving retry policy in eval-only glue.

## [1.9.2] - 2026-03-13

### Changed

- TypeScript `inspect(..., signature_only=true)` now uses indexed params and return types instead of falling back to source-sliced declarations.
- TypeScript class methods now carry `parent_type`, so `inspect(..., type_only=true)` groups methods under their class surface like Rust and Go.
- Added TypeScript coverage for indexed signature-only reads and type-only method grouping.

## [1.9.1] - 2026-03-13

### Changed

- `inspect` now uses structured signatures for Rust and Go, so `signature_only` is grounded in indexed params, return types, and receivers instead of mostly source slicing.
- Go method indexing now records receiver ownership, which improves `type_only` grouping and grouped file outlines.
- Added cheap-read coverage for Rust/Go signatures and signature-field roundtrips in the bake DB.

## [1.9.0] - 2026-03-13

### Changed

- Added `judge_change`, a high-level read surface for ownership, invariants, regression risks, and verification planning before edits.
- Moved eval runner runtime artifacts outside the repo-under-test so groundedness checks no longer leak Codex session residue back into yoyo indexing.
- Reframed README and docs around truthfulness and groundedness: `judge_change` for grounded reads, `change` as the error-bounded write surface.

## [1.8.5] - 2026-03-13

### Changed

- MCP `initialize` first-contact guidance now explicitly tells agents to call `boot` and `index` before any repo exploration, making the yoyo bootstrap directive harder to ignore.

## [1.8.4] - 2026-03-12

### Changed

- `script` now exposes the curated task verbs (`boot`, `index`, `inspect`, `search`, `ask`, `map`, `routes`, `impact`, `health`, `change`, `help`) instead of the old mechanism mix, and rejects direct calls to engine internals; `help`, `boot`, and other catalogs now promote the same task-shaped surface while keeping CLI commands available as fallbacks.
- Docs and onboarding copy now tell the same task-first story as the runtime (MCP docs, README, static site, and metrics).

## [1.8.2] - 2026-03-12

### Fixed

- Tests no longer spawn the detached embeddings worker during `bake()`, which avoids tempdir cleanup and shutdown races seen in macOS CI for short-lived engine tests.

## [1.8.1] - 2026-03-12

### Fixed

- MCP `initialize` instructions field rewritten to lead with "INSTEAD OF" replacement directives. Previous phrasing ("REPLACEMENTS: search replaces grep") was buried and ineffective -- agents ignored it and kept using Grep/StrReplace. New phrasing names built-in tools explicitly and leads with the replacement rule on every line.

## [1.8.0] - 2026-03-12

### Changed (breaking)

- MCP tool surface redesigned: 30 tools -> 21. Every tool renamed to a shorter, self-explanatory name. Engine functions unchanged.

### Renames

| Old name | New name |
|---|---|
| `llm_instructions` | `boot` |
| `bake` | `index` |
| `slice` | `read` |
| `architecture_map` | `map` |
| `file_functions` | `outline` |
| `supersearch` | `search` |
| `semantic_search` | `ask` |
| `all_endpoints` | `routes` |
| `blast_radius` | `callers` |
| `patch` / `patch_string` / `patch_by_symbol` | `edit` |
| `multi_patch` | `bulk_edit` |
| `graph_rename` | `rename` |
| `graph_create` | `create` |
| `graph_add` | `add` |
| `graph_move` | `move` |
| `graph_delete` | `delete` |
| `pipeline` | `script` |

### Added

- `help` tool: progressive discovery -- returns params, output shape, example, and limitations for any tool on demand. Replaces per-tool descriptions in bootstrap payload.

### Removed (from MCP only -- CLI keeps all)

- `llm_workflows`, `shake`, `find_docs`, `suggest_placement`, `package_summary`, `trace_down`, `patch_bytes`, `api_surface`, `api_trace`, `crud_operations`.

### Changed

- `boot` output leaned to ~500 tokens: tool names grouped by category + 5 concurrency rules. No per-tool descriptions in bootstrap.

### Tests

- 146 tests passing.

## [1.7.2] - 2026-03-11

### Added

- `semantic_search` now surfaces a `note` field when the embeddings index is not yet ready: `"Embeddings index is building in the background — these are TF-IDF results. semantic_search will switch to vector search automatically once ready."` The field is omitted when vector search succeeds normally.
- Stale-embeddings safety: `build_embeddings` deletes `embeddings.db` before rebuilding, so during any rebuild `vector_search` returns nothing → clean TF-IDF fallback with note. No stale results possible.

### Tests

- 5 new tests: `semantic_search_note_present_when_embeddings_missing`, `semantic_search_returns_results_even_without_embeddings`, `e2e_semantic_search_note_absent_when_embeddings_ready`, `e2e_semantic_search_note_present_when_embeddings_absent`, `e2e_semantic_search_tfidf_returns_ranked_results`.
- Total: 146 tests.

## [1.7.1] - 2026-03-11

### Fixed

- Embeddings build now runs in a detached background thread. `bake` returns its JSON immediately after writing `bake.db`; the `embeddings.db` is built in parallel. Eliminates the multi-minute freeze on large repos (VSCode: 68K functions). `semantic_search` may briefly see a stale index while the thread runs — all other tools are unaffected.

## [1.7.0] - 2026-03-11

### Added

- Incremental bake (#154): `bake` now skips files where `mtime_ns + bytes` match the cached index. Sub-second re-bakes on large repos when only a handful of files changed. First bake (or `bake.db` absent) is still a full parse; subsequent bakes skip unchanged files.
- Streaming incremental write (#155): `write_bake_incremental` updates only changed/new files in the existing DB — no full-index accumulation, no DB recreation. Unchanged file rows are left in place; removed file rows are purged.
- `BakeFile.mtime_ns`: modification time (nanoseconds since UNIX epoch) stored in `files` table. Zero means "unknown" — file will be re-parsed on next bake.
- `BakeSummary.files_skipped`: optional field in `bake` output showing how many files were served from cache. Omitted when zero.
- `load_file_fingerprints(db_path)`: reads `(mtime_ns, bytes)` per file from existing DB for fingerprint comparison.
- Automatic schema migration: existing `bake.db` files gain the `mtime_ns` column on first incremental bake via `ALTER TABLE`.

### Tests

- 8 new tests: `mtime_ns` round-trip, fingerprint load (empty + populated), incremental add/remove/update, function scope isolation on incremental write.
- Total: 141 tests.

## [1.6.0] - 2026-03-11

### Changed (breaking)

- Bake index migrated from JSON (`bake.json`) to SQLite (`bake.db`). The index is now stored in `bakes/latest/bake.db`. Old `bake.json` files are ignored — re-run `bake` to rebuild. This fixes stack overflows on 81K+ file repos (TypeScript, VSCode) and eliminates multi-MB JSON parse on every tool call. WAL journal mode, normalized schema, indexed lookups.
- New module `src/engine/db.rs`: `write_bake_to_db` + `read_bake_from_db` — full schema with tables for meta, languages, files, functions, calls, types, type_fields, impls, endpoints.
- `embed.rs` reads from `bake.db` instead of `bake.json`.

### Tests

- 23 new DB tests covering: meta round-trip, languages, files with imports, function fields, visibility all variants, optional fields, call site normalization, many functions (200), type kinds, type fields cross-contamination prevention, impl with/without trait, endpoints with optional handler, write overwrite idempotency, full round-trip combining all entity types.
- Total: 134 tests.

## [1.5.3] - 2026-03-11

### Fixed

- `symbol --include-source` now caps output at 500 lines for monster functions (closes #149, #151). Functions exceeding the cap get the first 500 lines + a `slice(file, start, end)` hint pointing at the rest. Prevents context overflow on large Zig generics (ReplicaType, 136K tokens) and large TypeScript functions (createTypeChecker, 1.35M tokens).
- Same cap applied to `flow --include-source` handler output and stdlib symbol lookups.
- 3 new unit tests for `cap_source` helper.

## [1.5.2] - 2026-03-11

### Fixed

- llm_instructions prime_directives reframed as "yoyo + linux together" — accurate framing backed by benchmark findings
- Token benchmark eval harness (evals/token_benchmark/): 12 tasks, 5 dimensions, works on any repo
- Benchmark results included for yoyo, ripgrep (52K lines), tokio (102K lines)

## [1.5.1] - 2026-03-10

### Fixed

- Release workflow now extracts the matching CHANGELOG section and uses it as the GitHub release body automatically — no more manual `gh release edit` after every tag.

### Tests

- 6 new query-mode tests: stop-words-only → empty, nonsense → empty, case insensitivity, decision map hit, metapattern hit, result cap at 10.
- Total: 111 tests.

## [1.5.0] - 2026-03-10

### Added

- `llm_workflows` query mode: pass `query=` (MCP) or `--query` (CLI) with a natural-language string to get top-ranked workflows, decisions, and antipatterns by relevance. Stop words are filtered so "how do I rename a symbol" ranks the three rename workflows first. Replaces blind paging through 27 workflows with intent-directed lookup.
- `llm_workflows` compact view: `--view compact` returns paginated summaries with section cursors for iterative exploration.
- `health` compact view: `--view compact`, `--limit`, `--cursor` for paginated health sections.
- `ResponseView`, `CompactSection`, `build_compact_section`, `parse_section_cursor` shared infrastructure in `types.rs`.

### Fixed

- `health` feature envy false positives: common names (`new`, `len`, `push`) now excluded from `name_to_file` (only unambiguous names kept); cross-tree calls (e.g. `src/` envying `evals/`) filtered out.

### Tests

- `llm_workflows_query_returns_ranked_matches`: verifies rename queries surface graph_rename workflows and sorted scores.
- `llm_workflows_query_delete_dead_code`: verifies dead-code queries surface the safe-delete workflow.
- `llm_workflows_compact_view_sections_reference_catalog`: updated for new 5-arg signature.

## [1.4.12] - 2026-03-10

### Fixed

- Rust recovered call-edge dedupe: removed redundant whole-function macro rescans in Rust call indexing and normalized dedupe to prefer qualified edges per source line. This removes the noisy duplicate helper calls in `symbol` output after the macro/expansion merge and closes #141.
- Go dead-code false positives: `health` now excludes Go runtime `init` functions from dead-code reporting while still flagging ordinary unused helpers. This closes #143.
- `symbol` ranking: exact case-sensitive and exact-name matches now outrank suffix variants and private helpers. Real-repo dogfood on `google/go-github` now ranks `github/NewClient` ahead of `newClient`. This improves #142 but does not close it.
- Added regression coverage for Rust recovered-call dedupe, Go `init` dead-code exclusion, exact exported match preference, and exact-name-over-suffix ranking.

### Verified

- Real-repo dogfood after a clean binary reinstall:
  - `google/go-github`: `health` no longer flags Go `init` functions as dead code
  - `google/go-github`: `symbol --name NewClient` now ranks `github/NewClient` first
  - local repo: `symbol --name build_registry` no longer emits duplicate unqualified Rust helper edges
  - `ratatui`: Rust symbol indexing still returns sane call graphs after the ranking changes

## [1.4.11] - 2026-03-10

### Fixed

- Rust macro-hidden call edges: Rust analysis now runs a narrow compiler-assisted expansion pass (`cargo +nightly rustc -Zunpretty=expanded,identified`) for macro-bearing crates and merges recovered call edges back into the source index when the mapping is unambiguous. This fixes call-site visibility through `macro_rules!` indirection such as `invoke!(work)` and closes #58.
- Rust dead-code false positives: `health` now recognizes function-item references like `get_or_init(build_registry)`, excludes trait-impl methods from dead-code reporting, and preserves Rust helper usages referenced through serde defaults and closure-heavy macro bodies. This closes #137.
- Added regression coverage for function-item usage, trait-impl dead-code exclusions, serde default refs, macro-body nested calls, closure-heavy helper calls, and compiler-expansion recovery of macro-hidden call edges.

## [1.4.10] - 2026-03-10

### Fixed

- `supersearch`: recover from natural-language helper queries by retrying with extracted identifier-like tokens and falling back to line search when AST search returns no matches. This closes the dogfood gap where queries like `call sites of resolve_project_root` returned `matches: []` even though usages existed.
- Project-root resolution for indexed tools: subdirectory `path=` inputs now walk up to the baked project root, and missing-bake errors now suggest the likely project root when possible.
- Added regression coverage for natural-language `supersearch` recovery, empty-result fallback behavior, and subdirectory bake/root resolution.

## [1.4.9] - 2026-03-10

### Fixed

- **Guardrail hole — invalid UTF-8 silent pass**: all `if let Ok(...) = from_utf8` guard patterns changed to explicit `match` — UTF-8 decode failure is now a hard rejection, not a silent no-op. Affected: `multi_patch`, `patch_bytes`, `graph_rename`, `graph_move` (src + dst). Discovered by adversarial test: byte offsets that split a multi-byte UTF-8 character (e.g., `é` = 0xC3 0xA9) would produce corrupt bytes, bypass the guard, and land on disk.
- **Guardrail hole — Zig extension not checked**: `.zig` files returned `vec![]` from `ast_check_str` (unknown extension no-op). Wired `tree-sitter-zig` (already a dep) into the checker — Zig syntax errors are now caught pre-write.
- 3 new adversarial tests: `multi_patch_rejects_when_offsets_split_multibyte_utf8_char`, `ast_check_str_catches_invalid_zig_syntax`, `ast_check_str_passes_valid_zig`. 81 tests total.

## [1.4.8] - 2026-03-10

### Fixed

- Compiler guardrails: added `ast_check_str` pre-write guard to `multi_patch`, `graph_rename`, `graph_add`, `graph_create`, and `graph_move`. All 5 mutating paths now reject invalid syntax before touching disk. Previously only `patch`, `patch_string`, `patch_by_symbol`, and `patch_bytes` were guarded.
- `graph_move`: restructured to compute both source and destination in memory, check both ASTs, then write both — previously source was written before the dest check ran, leaving files in inconsistent state on dest rejection.
- `ast_check_str` visibility: promoted to `pub(super)` to allow use from `graph.rs`.
- 6 new tests: `multi_patch_rejects_invalid_rust_syntax`, `multi_patch_allows_valid_rust_edit`, `graph_rename_succeeds_and_updates_all_occurrences`, `graph_add_rejects_wrong_entity_type_for_language`, `graph_add_allows_valid_rust_fn_scaffold`, `graph_move_rejects_when_dest_has_invalid_syntax_and_leaves_both_files_untouched`. 78 tests total.

## [1.4.7] - 2026-03-10

### Fixed

- `sig_hash`: normalize module path prefixes before hashing — `super::CallSite` and `crate::lang::CallSite` now resolve to the same ISG node. All 14 `collect_calls` variants correctly hash to one node. 2 new unit tests. Closes #136.

## [1.4.6] - 2026-03-10

### Added

- `IndexedFunction`: new `sig_hash: Option<String>` field — structural signature fingerprint, hash of `(param_types, return_type)`. Name-agnostic: two functions with different names but identical type contracts share a hash.
- `compute_sig_hash(param_types, return_type)` helper in `src/lang/mod.rs`.
- Rust analyzer: populates `sig_hash` for every `function_item` by extracting param types and return type from the AST via tree-sitter.
- `symbol` output: `sig_hash` field included when present.
- `health` duplicate_code: second pass groups by `sig_hash` — flags structural duplicates (different names, identical contracts) across files, tagged as `"Structural Duplicate"` / `"Unify Contract"`. Closes #135.

## [1.4.5] - 2026-03-10

### Fixed

- `symbol stdlib`: TypeScript detection now tries npm, pnpm, and yarn in order — first valid `typescript/lib` dir wins. Previously only `npm root -g` was probed.

## [1.4.4] - 2026-03-10

### Added

- `symbol`: TypeScript stdlib lookup via `npm root -g` → `<global_node_modules>/typescript/lib`. When `stdlib=true`, walks the bundled `.d.ts` declarations and returns matches tagged `is_stdlib: true`. Follows the same pattern as Zig/Go/Rust — zero new tools.

## [1.4.3] - 2026-03-10

### Added

- `script`: 3 new workflows in `llm_workflows` — cross-reference health smells, batch blast-radius scan, dead code visibility triage. LLMs now know when to reach for script vs individual tool calls.
- `script`: 4 integration tests against the fixture (symbol, health, dead code triage, file_functions aggregation). Closes #133.
- `llm_workflows` antipattern: "calling multiple tools sequentially and combining their outputs manually — use script."
- `script` tool description rewritten to lead with when to use it, not what it is.

## [1.4.2] - 2026-03-10

### Added

- `symbol`: new `stdlib: bool` parameter. When true, walks installed toolchain stdlib dirs (Zig via `zig env`, Go via `go env GOROOT`, Rust via `rustc --print sysroot`), fast-scans for the symbol name, parses candidate files, and returns matches tagged `is_stdlib: true`. Project results are always ranked first. Zero new tools — extends `symbol` in place.
- `SymbolMatch`: new `is_stdlib` field (omitted from JSON when false).

## [1.3.7] - 2026-03-09

### Fixed

- `bake`: excluded `.git/` directory from indexing. `hidden(false)` walk caused all git object blobs to be indexed as `"other"` — inflating file counts from ~130 to 1635. Fixed with `filter_entry` on `.git`. 1 new test.

## [1.3.6] - 2026-03-09

### Added

- `graph_add`: `entity_type="test"` generates a language-idiomatic test scaffold for the named function. Rust: `#[test] fn test_foo()`, Go: `func TestFoo(t *testing.T)`, TypeScript: `it("foo", () => {})`, Zig: `test "foo" {}`, Python: `def test_foo()`. No new tools — zero surface area added. Closes #111.

## [1.3.5] - 2026-03-09

### Added

- `graph_add`, `graph_create`: accept optional `params`, `returns`, and `on` arguments to generate typed, language-idiomatic function signatures. When params are provided, generates correct syntax for Rust, Go, TypeScript, Zig, and Python — including `impl` blocks (Rust) and method receivers (Go). Falls back to bare scaffold when omitted. Closes #110.

## [1.3.4] - 2026-03-09

### Fixed

- `supersearch`: accepts `pattern` as an alias for `query` when the value is not a valid mode (`all|call|assign|return`). Eliminates grep muscle-memory errors where models pass `pattern="search_term"` instead of `query="search_term"`. Closes #114.

## [1.3.3] - 2026-03-09

### Fixed

- `patch`, `patch_string`, `patch_bytes`: pre-write AST validation via tree-sitter. Patch is now rejected with a structured error before any file is modified when the new content contains syntax errors. File is guaranteed unchanged on rejection. Closes #109.

## [1.3.2] - 2026-03-09

### Fixed

- `bake`: replaced hardcoded directory exclusion list with `.gitignore`-aware walking via the `ignore` crate. Respects `.gitignore`, `.git/info/exclude`, and global gitignore. Build artifacts (`dist/`, `.next/`, etc.) are excluded automatically when listed in `.gitignore` — no yoyo-specific config needed. Closes #105.

## [1.3.1] - 2026-03-09

### Fixed

- `find_docs`: `doc_type` is now optional — defaults to `"all"`. Was failing with "Missing required argument" when omitted.
- `package_summary`: `package` is now optional — defaults to `""` (matches all packages). Was failing with "Missing required argument" when omitted.

## [1.3.0] - 2026-03-09

### Added

- **`llm_workflows` tool** — on-demand reference catalog: 21 combination workflows, decision map, antipatterns, metapatterns. Closes #101.
- **`llm_instructions` slimmed down** — drops workflows/decision_map/antipatterns/metapatterns (~8k tokens saved per session bootstrap). Now returns only the lean tool catalog, prime directives, and concurrency rules (~2k tokens).
- Bootstrap instructions updated: 30 tools, mentions `llm_workflows` as the on-demand reference companion.

## [1.2.1] - 2026-03-09

### Added

- **`output_shape` on `ToolDescription`** — every read tool in the catalog now includes a JSON skeleton of its top-level output fields. Serialised as part of `llm_instructions`, so pipeline spec authors can see exact field names (e.g. `large_functions`, `dead_code`, `results`) without running the tool first. Closes #100.

## [1.2.0] - 2026-03-09

### Added

- **`pipeline` tool** — execute a sequential multi-tool workflow from a single JSON spec. Each step has `id`, `tool`, `args`, and an optional `if` condition. Steps can reference previous step output via `{{step_id.field[N].subfield}}` template refs. False conditions skip the step without stopping the pipeline. Errors stop the pipeline and report which step failed.
  - Template resolver: whole-string refs preserve type (number stays number, array stays array); embedded refs do string interpolation
  - Condition evaluator: `{{expr | length == N}}`, `!= N`, `> N`, `>= N`, `< N`, `<= N`; bare `{{expr}}` is a truthy check
  - Full dispatcher: all 28 existing tools callable by name from a pipeline step
  - CLI: `yoyo pipeline --spec '[...]'` or `--spec-file pipeline.json`
  - 51 new tests (31 unit, 13 e2e) — 85 total passing
- **`pipeline` in `llm_instructions`** — added to tool catalog (category: `orchestration`) and workflow catalog ("Run a multi-tool workflow")

## [1.1.2] - 2026-03-09

### Fixed

- **`patch` returns `patched_source`** — all three patch modes (name, content-match, line-range) now include the written content in the response. Models can verify inline without a follow-up `symbol` call. Makes `patch` output clearly superior to `Edit`.
- **`patch` description strengthened** — now explicitly states "replaces Edit/Write for all function-level changes — never use Edit on a function body". Same pattern as supersearch ("replaces grep/rg").
- **Antipattern added to `llm_instructions`** — "using Edit or Write to modify a function body" is now a named antipattern with explanation: no reindex, no syntax check, line drift. Applies to all customers, not just sessions with CLAUDE.md.

## [1.1.1] - 2026-03-09

### Fixed

- **`trace_chain` / `trace_down` / `flow` resolution improved** — `resolve_candidate` now uses `qualified_name` and `module_path` before falling back to heuristics. Previously, ambiguous names like `process` or `get` in multiple files were resolved by file-path substring or directory proximity — frequently wrong. Now: exact `qualified_name` match first (e.g. `engine::process`), then exact `module_path` match (Go packages), then `crate::` prefix stripping for Rust, then existing heuristics as fallback. Closes #93.
- 5 unit tests added for `resolve_candidate` covering Rust qualified names, `crate::` prefix, Go packages, and trivial receiver passthrough.

## [1.1.0] - 2026-03-09

### Added

- **Zig language support** — `bake`, `symbol`, `supersearch`, `file_functions` all work on `.zig` files
  - AST-aware parsing via `tree-sitter-zig v1.1.2`
  - Indexes `function_declaration` nodes with correct visibility (`pub` = public, default = private)
  - Complexity scoring: `if`, `for`, `while`, `switch`, `catch`, `try` branches counted
  - Type indexing: `const Name = struct/enum/union/opaque { ... }` detected from `variable_declaration` nodes
  - Call collection: `call_expression` with `field_expression` (obj.method) qualifier support
  - Import extraction: line-based `@import("...")` detection

### Fixed

- **supersearch hardcoded language filter removed** — `supersearch` previously only searched TypeScript, JavaScript, Rust, Python, and Go files; all other indexed languages (C, C++, Java, Kotlin, Zig, etc.) were silently skipped. Now all indexed files are searched — AST search if the analyzer supports it, line-based fallback otherwise.

## [1.0.2] - 2026-03-08

### Fixed

- Stale `god_functions` references updated to `large_functions` in `index.rs`, `cli.rs`, and `evals/run.py` — health v2 renamed this field in v1.0.0 but these files were never updated; evals were silently scoring 0 for `health_large_functions` tasks

## [1.0.1] - 2026-03-08

### Fixed

- Tool count corrected to 28 everywhere (was 27 in two hardcoded strings)
- Stale `patch_by_symbol` reference in CLAUDE.md replaced with correct `patch` + `name=` usage

### Refactored

- **Tool registry unified**: `ToolEntry` in `build_registry()` is the single presentation-layer source of truth — schema and handler live adjacent. `list_tools()` and `call_tool()` both derive from it. Adding a tool = one entry.
- **Tool descriptions unified**: `tool_catalog()` (engine layer) is now the canonical source for all tool descriptions. `build_registry()` derives via `d("name")` — no hardcoded description strings in the MCP layer.
- **Drift prevention**: `mcp::tests::registry_and_catalog_names_are_in_sync` test — CI fails if a tool exists in one place but not the other.
- **Dead code removed**: `extensions()` method removed from `LanguageAnalyzer` trait and all 13 language implementations (never called anywhere).
- Architecture layers principle added to CLAUDE.md: engine is stable core, presentation layers (MCP + CLI) are adapters.

## [1.0.0] - 2026-03-08

### Breaking changes

- **`health` tool schema rewritten** — all signals now grounded in Fowler's *Refactoring* catalog.
  - `god_functions` → **`large_functions`** (Fowler: Large Function)
  - `duplicate_hints` → **`duplicate_code`** (Fowler: Duplicate Code)
  - Every entry gains `smell` (canonical name), `refactoring` (concrete move), `why` (human-readable reasoning with exact numbers)

### Added

- **`long_methods`** — Fowler: Long Method. Functions > 30 lines (screen-size rule). Refactoring: Extract Function.
- **`feature_envy`** — Fowler: Feature Envy. Functions with more cross-file calls than same-file calls (≥ 3 cross-file). Refactoring: Move Method.
- **`shotgun_surgery`** — Fowler: Shotgun Surgery. Functions called from ≥ 4 different files; one change, many edit sites. Refactoring: Move Method / Extract Class.
- **`insider_trading`** — Fowler: Insider Trading. File pairs with bidirectional coupling (≥ 2 calls each direction). Refactoring: Hide Delegate / Move Method.

### Thresholds and rationale

| Signal | Threshold | Source |
|---|---|---|
| Large Function | complexity > 10 AND fan_out > 5 | McCabe: > 10 is high risk; fan_out > 5 = too many dependencies |
| Long Method | lines > 30 | Fowler: fits on one screen |
| Feature Envy | cross-file > same-file AND cross-file ≥ 3 | Fowler: more interested in another module |
| Shotgun Surgery | called from ≥ 4 files | Fowler: every change touches many places |
| Insider Trading | ≥ 2 calls in each direction | Fowler: excessive bidirectional coupling |

## [0.23.1] - 2026-03-08

### Fixed
- `yoyo` (no args) now shows the actual binary path in the MCP config snippet instead of the hardcoded `/usr/local/bin/yoyo`. Homebrew users now see `/opt/homebrew/bin/yoyo` — the correct path they can paste directly.

## [0.23.0] - 2026-03-08

### Added
- **Metapatterns** — `llm_instructions` now includes a `metapatterns` key with five high-level workflow shapes: "Orient → Scope → Read", "Read → Safety → Write → Verify", "Suspect → Confirm → Remove", "Orient → Place → Scaffold → Implement", "Trace → Read → Fix". Each shape lists the abstract phases, the concrete yoyo tools that implement each phase, and the named workflows that are instances of it. Agents that learn the five shapes need fewer retries — the right tool sequence follows immediately from recognising the problem shape.
- **`playbook/metapatterns.md`** — Documents the discovery, the five shapes, why order matters in each, and how they are encoded in the codebase.

## [0.22.9] - 2026-03-08

### Fixed
- Homebrew auto-update: HOMEBREW_TAP_TOKEN secret now set, formula will update on release.

## [0.22.8] - 2026-03-08

### Fixed
- Homebrew formula auto-update was never running — `GITHUB_TOKEN`-created releases don't trigger `release: published` events in other workflows. Moved `update-homebrew` job directly into `release.yml` so it runs reliably after every tag.

## [0.22.7] - 2026-03-08

### Fixed
- `yoyo` with no arguments now shows a 4-step getting-started guide: index project, Claude Code MCP config, hook setup, restart. No more "No command provided."

## [0.22.6] - 2026-03-08

### Added
- `yoyo update` CLI command — self-updates to the latest GitHub release, replaces the binary in-place, codesigns on macOS automatically. Works for manual install users.
- `update_available` field in `llm_instructions` response — when a newer version is available, agents see it immediately and can surface it to the user. Field is absent when up to date.
- Update check is cached for 24h in `~/.cache/yoyo/update-check` — no GitHub API spam on every session.

## [0.22.5] - 2026-03-08

### Fixed
- `trace_down`: returns a structured `{"supported": false, "language": "...", "reason": "...", "alternatives": [...]}` response instead of an empty chain when called on non-Rust/Go code. Closes #77 (Option C).
- `flow`: populates `chain_warning` field in response when handler language doesn't support chain tracing, instead of silently returning empty `call_chain`.
- Tool descriptions: `all_endpoints`, `flow`, `api_trace`, `crud_operations` now list supported frameworks explicitly. `blast_radius` notes import-graph language scope. `api_surface` notes TypeScript-only.

## [0.22.4] - 2026-03-08

### Fixed
- All 27 tool schema descriptions enriched with preference hints, pairing context, and gotchas. Agents now know *when* to use each tool, what to pair it with, and what to avoid — visible in tool schemas before any tool is called. Closes #76.

## [0.22.3] - 2026-03-08

### Fixed
- MCP `instructions` string rewritten: parallel `llm_instructions`+`bake` on first contact, combination philosophy front and centre, key combos listed, `patch_by_symbol` reference removed, `flow` added to replacements.

## [0.22.2] - 2026-03-08

### Added
- `llm_instructions` now includes 4 combination-focused workflows: "Safely delete dead code" (`health` → `blast_radius` → `graph_delete`), "Fix a broken API endpoint end-to-end" (`flow` → `symbol` → `multi_patch`), "Rename with safety check" (`blast_radius` → `graph_rename` → `symbol`), and "Orient to an unfamiliar codebase" (`shake` → `architecture_map` → `api_surface` → `all_endpoints` → `health`). Agents now learn the combination patterns that make yoyo effective, not just individual tool names.

## [0.22.1] - 2026-03-08

### Fixed
- macOS release binary now ad-hoc signed in CI — Gatekeeper no longer kills it with exit 137 on first run.

## [0.22.0] - 2026-03-08

### Added
- **`flow` tool** — vertical slice in one call: endpoint → handler → call chain to db/http/queue boundary.
  Replaces the `api_trace` + `trace_down` + `symbol` three-step. Parameters: `endpoint` (path substring),
  `method` (optional), `depth` (default 5), `include_source` (bool). Returns `endpoint`, `handler`,
  `call_chain`, `boundaries`, `unresolved`, and a human-readable `summary`. Available via MCP and CLI.
- **`graph_create` tool** — create a new file with an initial function scaffold and auto-reindex.
  Errors if the file already exists or if the parent directory is missing. Language detected from
  extension or overridden via `language` param. Supports Rust, Python, TypeScript, Go, and others.
  Available via MCP and CLI (`yoyo graph-create --file <path> --function-name <name>`).

### Fixed
- **`slice` MCP params** renamed `start`/`end` → `start_line`/`end_line` to match the field names
  returned by `symbol`. Agents can now pass `symbol` output directly to `slice` without translation.
  CLI (`--start`/`--end`) unchanged.

### Internal
- Extracted `trace_chain` BFS helper from `trace_down` — shared by both `trace_down` and `flow`.
- 11 new tests: 6 for `graph_create` (unit), 5 for `flow` (e2e with real endpoint fixture).

## [0.2.4] - 2026-03-04

### Added
- **Patch by symbol** — `patch` can now target a function by name instead of file/line range.
  CLI: `yoyo patch --symbol <name> --new-content "..." [--match-index N]`. MCP: pass `name`
  (and optional `match_index`) instead of `file`/`start`/`end`. Resolves location from the bake
  index; same sort order as `symbol` (exact match first, then complexity). Range-based patch
  (`--file`, `--start`, `--end`) unchanged.

---

## [0.2.3] - 2026-03-04

### Added
- **TypeScript class methods and arrow functions** — `bake` now indexes class methods
  (`method_definition`, including `constructor`) and named arrow functions: `const fn = () => ...`
  and `fn = () => ...` (from `variable_declarator` and `assignment_expression`). Modern TS/JS
  codebases are fully covered; verified on notion-to-github.
- **`symbol --include-source`** — When set (CLI: `--include-source`, MCP: `include_source: true`),
  each symbol match includes the function body inline in the `source` field. Eliminates the
  symbol → slice two-step; one call returns location and full source.

### Changed
- **Known limitations** — Removed “Class methods and arrow functions” from README; both are now
  supported for TypeScript.

---

## [0.2.2] - 2026-03-04

### Fixed
- **CI race condition** — macOS binary was missing from releases because both matrix jobs
  raced to finalize the same GitHub release. Release creation is now a separate job that
  runs first; build jobs only upload assets.

---

## [0.2.1] - 2026-03-04

### Fixed
- **`supersearch` always uses AST walk** — previously the default (`context=all, pattern=all`)
  bypassed the AST walker entirely and fell through to plain `line.contains()`, making it
  equivalent to grep. Now the AST walker runs for all supported languages regardless of flags.
- **Deduplicated results by line** — the AST walk emitted one match per AST node, causing
  duplicate line entries when multiple identifiers on the same line matched the query.
- **Removed "currently best-effort" framing** from `context` and `pattern` flags in CLI help
  and MCP schema — filters are now reliable and enforced.

---

## [0.2.0] - 2026-03-04

### Added
- **Rust language support** — `bake` now indexes Rust `fn` items and methods in `impl` blocks;
  endpoint detection for attribute-style routes (`#[get("/path")]`, Actix-web / Rocket).
- **Python language support** — indexes `def` functions and decorated endpoints
  (`@app.get`, `@router.post`, Flask/FastAPI style); complexity accounts for `if`, `elif`,
  `for`, `while`, `try`, `with`, and conditional expressions.
- **AST-aware `supersearch` for Rust and Python** — context/pattern filters
  (`identifiers`, `strings`, `comments`, `call`, `assign`, `return`) now work across all
  three supported languages, not just TypeScript.

### Changed
- **`LanguageAnalyzer` trait** — new plugin architecture in `src/lang/`. Adding a language
  now requires one file + one registry entry; zero changes to `engine.rs`.
- **`BakeIndex` fields** renamed from `ts_functions`/`express_endpoints` to
  `functions`/`endpoints` with added `language` and `framework` fields. Old indexes are
  backward-compatible via `#[serde(default)]` — re-run `bake` to refresh.
- **Shared AST walker** — `walk_supersearch` is now a single generic function in
  `lang/mod.rs` parameterized by `NodeKinds`; duplicate per-language walkers removed,
  reducing overall codebase complexity by ~20 units.
- **Shared helpers** — `line_range` and `relative` lifted to `lang/mod.rs`; no longer
  copied per language.

### Dogfooding note
This release was developed with yoyo indexing itself. `shake` and `api_surface` surfaced
the complexity hotspots that drove the refactor strategy; `symbol`, `file_functions`, and
`slice` replaced most manual file reads during implementation. Key gap discovered and fixed:
yoyo previously had no Rust support, so it could not index its own engine — now it can.
