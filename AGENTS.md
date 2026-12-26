# LAYOUT UPDATE 2026-12-26 (read before the table below)

Applied after the split table below: `core/` was flattened into the root of `src_Klendario` (`core/include` -> `include`, `core/src` -> `src`, `core/sql` -> `sql`; the target is still `klend_ario_core`, defined in the root `CMakeLists.txt`). `cli/{CMakeLists.txt,src}` and `mcp/{CMakeLists.txt,src}` (developer front ends) moved to `test_Klendario/cli` and `test_Klendario/mcp`. The submodule `libs/firstparty/archive_engine` is now `libs/firstparty/src_ArchiveEngine` (library flattened, no `core/`). `src_Klendario/ESSENCE.tex` states the boundary. Build output of the CLI/MCP is under `build/cli`, `build/mcp` of `test_Klendario`. This file and the other Markdown documents are still Markdown: converting them to `.tex` is a pending proposal.

# SPLIT LAYOUT (read first)

This project (originally one repository, `Klend-ario`) is now split into three sibling repositories,
with no history and nothing nested between them:

| Old path (original repository) | New location |
|---|---|
| `CMakeLists.txt`, `core/{CMakeLists.txt,include,sql,src}`, `cli/{CMakeLists.txt,src}`, `gui/{CMakeLists.txt,src}`, `mcp/{CMakeLists.txt,src}`, `alarm/{CMakeLists.txt,src}`, `libs/thirdparty/sqlite3mc`, `packaging/arch/PKGBUILD`, `scripts/` (build tool, without `scripts/tests`), `.gitignore`, submodules `libs/firstparty/archive_engine` (now `src_ArchiveEngine`), `libs/firstparty/pe-holiday-calc` (now `https://github.com/minervarr/src_PeHolidayCalc.git`; its 7 suites moved to `test_PeHolidayCalc` and are registered by `test_Klendario` through `PEH_TEST_DIR`), `assets/fonts` | `src_Klendario` (same paths) |
| `core/tests`, `cli/tests`, `gui/tests`, `mcp/tests`, `alarm/tests`, `gui/tools/*`, `demo/*.py`, `scripts/tests`, `cmake/TestHelpers.cmake` | `test_Klendario` (same relative paths; root `CMakeLists.txt` builds everything and registers the 37 ctest tests) |
| `README.md`, `ROADMAP.md`, `AGENTS.md`, `merged.md`, `manifest.json`, `opencode.jsonc`, `essentialAgent/`, `docs/manual/`, `android/README.md`, `demo/README.md`, `gui/README.md`, `mcp/README.md` | `doc_Klendario` (same paths) |
| `git_wrapper` (binary) | not in any repository: use the installed `git_wrapper` (it has its own repository, `git_Wrapper`) |

Build and test everything from the test repository:
`cmake -S test_Klendario -B build -G Ninja && cmake --build build && ctest --test-dir build`
(add `-DKLEND_BUILD_GUI=ON` for the window, `klend_ario_capture` and `klend_ario_edit_bench`).
The application alone: `cmake -S src_Klendario -B build -G Ninja` (submodules checked out).
Where the text below says `build/cli/...`, with the test repository the binaries are under `build/klend_src/...`;
commands such as `ctest` or the targets `*_test` are now run from `test_Klendario`. The engines (Vk canvas,
font engine) are the sibling repositories `src_VkCanvasLbLaw` and `src_VulkanFontEngine` (override with
`-DVK_CANVAS_DIR=` / `-DFONT_ENGINE_DIR=`). The text below is historical and has not been rewritten.

---

# AGENTS.md

The full agent manual for this repository lives in **`essentialAgent/`**.
Read [`essentialAgent/README.md`](essentialAgent/README.md) first, then
[`essentialAgent/AGENTS.md`](essentialAgent/AGENTS.md).

The non-negotiables, so they apply even before you read further:

- **`core/` is portable** — no OS SDK includes, no JNI, no `#ifdef _WIN32`, and
  it must not know a frontend exists.
- **The database lives in `arc::fs::layout("klend_ario").state`** — never in
  `home`/`data`, never beside the executable.
- **Never create the user's directories** — startup uses `LayoutScope::App`;
  Music/Downloads/Pictures/Documents are resolved from `user-dirs.dirs`, not
  invented or created by opening a database.
- **Namespace `klend_ario::`; targets `klend_ario_core` / `klend_ario_cli`** —
  never reuse the `ae`, `arc`, or `vce` prefixes (they belong to sibling libs).
- **CMake + Ninja only.** Tests are plain `assert()` binaries registered with
  CTest, Debug-only.
- **Errors are `arc::Result<T>` values**, not exceptions across modules.
- **Holidays come from `pe_holiday_calc`** — the first-party submodule at
  `libs/firstparty/pe-holiday-calc` (`https://github.com/minervarr/src_PeHolidayCalc.git`). Core exposes them through
  `klend_ario/holidays.hh` and adapts `std::optional` to `arc::Result`; never
  duplicate date math, and never edit the submodule from the parent.
- **Desktop-first** — Linux is the only active platform; Android is deferred,
  so no JNI/NDK/gradle work until Phase 7 is reopened.
- **UTC and half-open days** — store Unix seconds UTC; a day is `[0, 86400)`;
  local zones are display-only, and NTP belongs to the runtime.
- **Performance first, but measured** — SQLite stays until a benchmark beats it;
  JSON is a candidate, not a decision.
- **Captured requirements** — notes, 10 h dynamic sleep, G-SHOCK sync, and NTP
  are planned post-MVP; see `essentialAgent/REQUIREMENTS.md`. Do not build ahead.
- **Commit/push with `./git_wrapper`** — submodules first, single identity, no
  `Co-Authored-By` trailers.
- **The demo is a consumer** — `demo/klend_ario_demo.py` drives the built
  binaries with a throwaway `--db`; it never touches the real state DB, links
  `core/`, or adds Python dependencies. See `essentialAgent/DEMO.md`.
- **Stay in the current phase.** See `essentialAgent/PLAN.md`.
