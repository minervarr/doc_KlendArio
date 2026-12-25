# doc_PeHolidayCalc: documentation repository

SPLIT LAYOUT. The original single repository (pe-holiday-calc) was split into three independent sibling
repositories without history. Old path -> new location:

- include/, src/, cmake/, CMakeLists.txt (library only), .gitignore -> src_PeHolidayCalc/ (same relative paths)
- tests/, examples/, and the root CMakeLists.txt that builds and registers everything -> test_PeHolidayCalc/
  (the 7 suites are registered in test_PeHolidayCalc/tests/peh_tests.cmake; variables PEH_SRC_DIR / PEH_DOC_DIR)
- README.md, AGENTS.md, opencode.jsonc, essentialAgent/ -> doc_PeHolidayCalc/ (this repository, same relative paths)
- NOT included anywhere: the local `git_wrapper` binary (ignored, never tracked) and `yupi.sexo` (offensive file).

Where the sections below say "CMakeLists.txt" for tests or `pe_holiday_add_test(...)`, look in
test_PeHolidayCalc/tests/peh_tests.cmake; the helper itself is src_PeHolidayCalc/cmake/TestHelpers.cmake.
Build: cmake -S test_PeHolidayCalc -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug && ctest --test-dir build

---

# AGENTS.md

Dependency-free **C++17** library for Peru's national public holidays
(*feriados*), behind a provider registry; only Peru (`PE`) ships.

`opencode.jsonc` auto-loads `essentialAgent/{AGENTS,MEMORY,TESTING}.md` and the
`pe-holiday-calc` skill. Read `essentialAgent/MEMORY.md` before changing
behavior or legal data; read `essentialAgent/PLAN.md` for phase status.

## Build & test

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure
./build/peru
```

- **`CMAKE_BUILD_TYPE=Debug` is required.** `pe_holiday_add_test()` registers
  test targets only for Debug; with a Release/empty build type it prints a skip
  message and `ctest` finds no suites.
- One suite: `ninja -C build pe_test && ctest --test-dir build -R pe_test --output-on-failure`
- Tests are plain `assert()` binaries; every test source starts with
  `#undef NDEBUG`. Add new suites with `pe_holiday_add_test(<name> SOURCES ...
  LIBS ...)` in `CMakeLists.txt`; use `pe_holiday_headers` for header-only
  suites and `pe_holiday_calc` when the registry/providers are needed.
- CMake lists sources explicitly — **no globs**. Headers are `.hh`, sources
  `.cc`; no test framework and no Cargo/Rust.

## Code facts that are easy to get wrong

- Namespace `klend_ario::holidays`; target `pe_holiday_calc` (static, alias
  `pe_holiday_calc::pe_holiday_calc`); public headers under
  `include/klend_ario/holidays/`.
- `date.hh`, `easter.hh`, `holiday.hh` are header-only `constexpr`; provider
  and registry logic lives in `src/`.
- Query APIs (`holidaysFor`, `isHoliday`, `holidayOn`, `registerProvider`)
  return `std::optional` and never throw. Only `Date::create` / `Date::addDays`
  throw, for invalid programmer input; untrusted input uses `Date::fromYmd` /
  `Date::checkedAddDays`.
- `Holiday::name` is a `std::string_view`; its backing storage must outlive the
  holiday. Registered providers must be static/global and outlive the registry.
- The registry is process-global and mutexed. In `tests/custom_provider_test.cc`
  the built-in-`PE` override must stay last; do not reorder registry tests.
- No `<ctime>`, `std::chrono` calendar types, timezone database, OS headers,
  JNI, platform `#ifdef`s, filesystem, or network. Date math is pure integer
  (Julian Day Number + Sakamoto).

## Legal data (do not "clean up")

- Base list is DL 713; year gating: Jun 7 from 2024, Jul 23 from 2023, Aug 6 and
  Dec 9 from 2022. Counts: ≤2021 = 12, 2022 = 14, 2023 = 15, ≥2024 = 16.
- Peru does **not** shift holidays to Monday: `observed` is always empty, and
  `nonWorking` is always true.
- *Días no laborables*, regional/local holidays, and one-off non-working days
  are deliberately excluded. Never add them without an explicit request.
- Changing a date, name, or first year requires a cited, in-force source.
  Sources and flagged uncertainties are in `README.md` §2, §6, §7.
- Easter is Gregorian, valid 1583–4099; outside that range the movable holidays
  are skipped while fixed dates remain.
- The Rust reference was removed; its golden tests were ported. The executable
  Rust/C++ parity dump was **never run** (no Rust toolchain). Do not claim it
  was, and do not reintroduce Rust.

## Workspace & git

- This is a **git submodule** at `libs/firstparty/pe-holiday-calc` in Klend-ario
  (remote: codeberg `minervarr/pe-holiday-calc`). The parent already integrates
  it via `add_subdirectory` and `core/src/holidays.cc` (adapting
  `std::optional` → `arc::Result`); its tests run through the parent CTest with
  examples OFF.
- **Do not modify the parent repo, `core/`, or sibling libraries from here.**
  An API change here also needs a parent submodule-pin bump, done only when
  asked.
- Commit only when asked. A local `./git_wrapper` exists (ignored, not tracked)
  and accepts only `commit "<msg>"`, `push [--force]`, `save "<msg>" [--force]`,
  and `keys`; it forces identity `nava <nava@noreply.com>` and rejects
  `Co-Authored-By` trailers.
- Never stage `build/`, `build_*/`, `compile_commands.json`, or binaries.
- When you make a decision or discover a gotcha, record it in
  `essentialAgent/MEMORY.md` or the `PLAN.md` status log in the same change.
