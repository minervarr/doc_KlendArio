# AGENTS — the operating manual

*Rules for writing code in `pe-holiday-calc`. [`MEMORY.md`](MEMORY.md) says what
and why; this file says how. [`PLAN.md`](PLAN.md) says what is next.*

---

## 1. Repository map

Current tree:

```text
CMakeLists.txt                      C++17 + Ninja build
cmake/TestHelpers.cmake             pe_holiday_add_test(...)
include/klend_ario/holidays/        public headers
src/                                C++ sources
tests/                              assert()+CTest suites
examples/peru.cc                    C++ example
README.md                           C++ docs + legal sources
```

CMake lists sources explicitly; it never globs. The Rust reference was removed
in Phase 3 after its golden tests were ported; do not add it back.

## 2. Non-negotiable invariants

1. **C++17, standard library only.** No compiler extensions, no third-party
   dependency, no vendored code.
2. **Namespace `klend_ario::holidays`; target `pe_holiday_calc`.** Public
   headers live under `include/klend_ario/holidays/`. This library is not
   `klend_ario_core`; it is a module core can link.
3. **No platform code.** No OS headers, no JNI, no `<windows.h>`, no
   `#ifdef _WIN32` / `__ANDROID__`, no filesystem, no network. It must compile
   for Linux and the Android NDK unchanged.
4. **No `<ctime>` and no timezone database.** Date arithmetic is pure integer
   math (JDN + Sakamoto). Timezones are a frontend concern.
5. **Errors are values at the query boundary.** `holidaysFor`, `isHoliday`,
   `holidayOn`, `providerFor`, and `registerProvider` use `std::optional` and
   do not throw. `Date::create` / `Date::addDays` throw `std::` exceptions only
   for invalid programmer input; untrusted input uses `fromYmd` /
   `checkedAddDays`.
6. **`Holiday::name` is `std::string_view`.** It must point at storage that
   outlives the holiday. Built-ins use string literals.
7. **Registry providers must outlive the registry.** Use statics/globals.
8. **CMake + Ninja only.** No Make wrapper, no other generator.
9. **Tests are plain `assert()` binaries, registered with CTest, Debug-only.**
   `#undef NDEBUG` in every test source. No test framework.
10. **No Rust.** The Rust reference was removed after the C++ port and its
    golden tests were ported. Do not resurrect it or add a `Cargo.toml`.
11. **Peru data is legal data.** Do not change a date, name, or first year
    without a cited, in-force source. Preserve the exclusions in `MEMORY.md`.
12. **Stay in the current phase.** See [`PLAN.md`](PLAN.md). Do not start
    integration into Klend-ario without being asked.
13. **Do not modify the parent Klend-ario repository or sibling libraries.**
    This is its own git repository. The one exception is the explicitly
    requested Phase 4 integration, limited to the parent root CMake wiring, the
    `core/` adapter + test, and the parent manual.

## 3. Build & test

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure
./build/peru
```

Tests are Debug-only; a Release configure produces no test targets. The test
helper is `pe_holiday_add_test` in `cmake/TestHelpers.cmake`.

> **The Rust toolchain is not installed here** (`cargo` / `rustc` absent,
> verified 2026-10-17). The Rust crate has been removed; the executable parity
> dump could not be run. See [`PLAN.md`](PLAN.md) Phase 2.3.

Do not use Cargo; there is no Cargo project.

## 4. Conventions

- **Files:** headers `.hh`, sources `.cc`, `#pragma once`.
- **Naming:** `PascalCase` types, `camelCase` functions/methods, `k`-prefixed
  constants (`kMinYear`, `kEasterMaxYear`), member fields camelCase.
- **Namespaces:** `klend_ario::holidays`, with `countries::pe` for the provider.
- **Header-only `constexpr`:** `date.hh`, `easter.hh`, and `holiday.hh` are
  header-only so dates can live in static/constexpr tables. `provider.hh` and
  `registry.hh` declare interfaces; their logic lives in `.cc` files.
- **Includes:** standard library first, then project headers. Public headers
  use `<klend_ario/holidays/...>`; internal includes use quotes. Never put
  `using namespace` in a header.
- **Std vocabulary:** `std::optional`, `std::string_view`, `std::vector`,
  `std::function`, `std::mutex`, `std::array`, `std::int64_t`, `std::size_t`.
  Do not hand-roll these.
- **Formatting:** `Date::toString` uses zero-padded `YYYY-MM-DD`. Use
  `std::snprintf` or `<iomanip>`; keep the output byte-identical to Rust.
- **Comments:** explain *why*, not what. Preserve the legal citations and the
  "deliberately not modelled" list from the Rust provider.
- **No globs in CMake.** List every source and test.
- **Warnings:** the library and tests build with `-Wall -Wextra -Wpedantic`
  (MSVC `/W3 /utf-8`). A new warning is a failure.

## 5. Definition of done

A change is done when:

1. It builds Debug with no new warnings.
2. `ctest --test-dir build --output-on-failure` passes, **and** the new
   behaviour has a test that would fail without the change.
3. The public query API has no new throwing path; invalid input is handled with
   `std::optional`.
4. The portability rules hold: no OS headers, no JNI, no platform `#ifdef`s.
5. The decision or gotcha is written into this folder (usually `MEMORY.md` or
   the `PLAN.md` status log).
6. The Rust reference was not extended, and the parity gate was not bypassed.
7. No build artifacts or generated files are staged.

## 6. Git

- **Commit only when asked.** This standalone repo has no `./git_wrapper`.
  If the workspace wrapper is explicitly installed here, use it; otherwise
  plain `git` is acceptable in this repo. Never run the parent wrapper from the
  wrong directory.
- Do not push unless asked.
- Never commit `build/`, `build_*/`, `compile_commands.json`, object files,
  libraries, or the Rust `target/`.
- Suggested history: (1) `docs: add essentialAgent manual`, (2) `port: add
  C++17 implementation and tests`, (3) `cleanup: remove Rust crate`.
- Do not modify the parent repository or sibling libraries from here.

## 7. Do not

- Do not add a dependency, even a header-only one.
- Do not use `<ctime>`, `std::chrono` calendar types (C++17 lacks them), or a
  timezone database for holiday dates.
- Do not resurrect Rust or add a new `Cargo.toml`.
- Do not change the Peru table without a cited legal source.
- Do not put business logic in tests or the example.
- Do not add a GUI, Android JNI layer, database, network, or logging.
- Do not invent a Monday-shift rule for Peru; it is not in force.
- Do not start Klend-ario integration without being asked.
