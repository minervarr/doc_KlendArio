# MEMORY — the anchor

*Why this repository exists and every decision already made, so no agent has to
guess or re-litigate. If you are an agent: read this before proposing anything.*

---

## 1. What it is

`pe-holiday-calc` is a dependency-free library of **Peru's national public
holidays** (*feriados nacionales*) behind a multi-country provider registry.
Only Peru (`PE`) ships today.

The original implementation is Rust. This repository is being ported to
**C++17**; the Rust tree is the frozen reference until the C++ port passes the
parity gate and the Rust code is removed.

The library has no OS, filesystem, network, database, UI, or logging
dependency. It is meant to be consumed by Klend-ario's `klend_ario_core` (and
therefore the CLI, MCP server, and GUI) and to remain usable from an Android NDK
build.

## 2. Why it exists

The legal data is small, stable, and easy to get wrong. One portable
implementation means:

- the app does not duplicate date math or holiday tables;
- an audit reads one rule table per country, with legal citations beside it;
- Android and Linux produce identical dates, with no timezone database and no
  `chrono` / `<ctime>` platform behaviour to differ;
- the library stays independent of the app's storage, UI, and error types.

## 3. Current state

- The C++17 port is complete: `Date`, `Weekday`, Easter computus, `Holiday`,
  `HolidayProvider`, the mutexed global registry, and the Peru provider, with
  seven `assert()`/CTest suites and a runnable example.
- All Debug suites pass with GCC 16.2.1 and Clang 23.1.1; the example output
  matches the Rust reference; a Release configure builds no test targets.
- The Rust reference has been removed after every golden test was ported.
  **The executable Rust/C++ 1–9999 parity dump could not be run** because
  `cargo`/`rustc` are absent. The exhaustive C++ invariant sweep in
  `tests/pe_test.cc` (`testAllSupportedYearsAreConsistent`) is the substitute;
  do not claim the dump was run.
- Available toolchain: CMake 4.4.4, Ninja 1.13.2, GCC 16.2.1, Clang 23.1.1.
  Minimum supported CMake remains 3.22.
- Next action: finish Phase 4. The local Klend-ario integration is done and
  `core/tests/holidays_test.cc` passes; promoting the nested checkout to a
  pinned submodule and the Android NDK build remain open. See
  [`PLAN.md`](PLAN.md).

## 4. Decisions made (do not reopen without a reason)

| Decision | Value |
|---|---|
| Language | **C++17**, no compiler extensions |
| Dependencies | **Standard library only**; no third-party code |
| Build | **CMake ≥ 3.22 + Ninja** |
| Namespace | **`klend_ario::holidays`** |
| CMake target | **`pe_holiday_calc`** (static library), alias `pe_holiday_calc::pe_holiday_calc` |
| Public headers | `include/klend_ario/holidays/` |
| Sources | `src/` |
| Tests | `tests/`, plain `assert()`, CTest, Debug-only |
| Date range | **1–9999** inclusive |
| Easter range | **1583–4099**, Anonymous Gregorian (Meeus/Jones/Butcher) |
| Date math | Pure integer: Julian Day Number + Sakamoto weekday; no `<ctime>`, no timezone database |
| Holiday name | `std::string_view` pointing at static storage |
| `observed` | `std::optional<Date>` |
| Query errors | `std::optional`; no exceptions across the public query boundary |
| Programmer errors | `Date::create` throws `std::invalid_argument`; `Date::addDays` throws `std::out_of_range` |
| Registry | `std::mutex`; lazy built-ins; replace on register; consumer-first override |
| Country lookup | trimmed, case-insensitive, exactly two ASCII letters |
| Peru | DL 713; 16 *feriados*; year-gated laws; no Monday shifting |
| Excluded | *días no laborables*, regional/local holidays, one-off non-working days |
| Rust removal | Done after the port; all golden tests ported, exhaustive C++ 1–9999 invariants green, executable Rust dump not run (toolchain absent) |

### Why C++17, not C++20

The parent Klend-ario workspace is C++17, and the library will be consumed
there. C++20's `std::chrono` calendar would replace `Date`, but it would raise
the workspace requirement and add NDK/libc++ risk. `Date` is a tiny, auditable
`constexpr` value type; keeping it is cheaper than changing the workspace
standard.

### Why the query API returns `std::optional`

The parent workspace treats errors as values (`arc::Result<T>`) and forbids
throwing across module boundaries. This library is standalone and has no `arc`
dependency, so `std::optional` is the equivalent vocabulary. When integrated
into `klend_ario_core`, core adapts `std::optional` to `arc::Result` at the
boundary.

`Date::create` and `Date::addDays` are convenience helpers for **programmer
errors** only (tests, static tables, known-valid calendar math). Untrusted input
uses `Date::fromYmd` / `Date::checkedAddDays`, which return `std::optional`.

### Why `Holiday::name` is `std::string_view`

It mirrors the Rust `&'static str` and avoids allocating for every holiday. The
contract is explicit: the name must point at storage that outlives the
`Holiday`. All built-in names are string literals; a consumer that builds a
dynamic name must keep the backing `std::string` alive or copy it.

### Why the visitor uses `std::function`

The Rust trait exposed `for_each_holiday(year, &mut dyn FnMut(Holiday))` to
support allocation-free `no_std` builds. The C++ port requires the standard
library, so `std::function<void(const Holiday&)>` is the straightforward
std-only equivalent. It may allocate; `holidaysForYear` allocates a
`std::vector` anyway. There is no separate `no_std` / no-allocation promise in
C++.

### Why Peru has no Monday shifting

DL 713 art. 7 originally moved some holidays to the following Monday, but Ley
N.° 26331 (1994) replaced it with *"Los feriados establecidos en el artículo
anterior se celebrarán en la fecha respectiva."* Every national *feriado* is
celebrated on its statutory date, weekends included, so `Holiday::observed` is
always empty for Peru.

A proposal to shift holidays to Mondays from 2027 was announced but was **not
law** as of 2026-10-11. Do not implement it without a cited, in-force norm.

### Why the Peru table is year-gated

A law cannot apply before it exists:

| Date | Law | First year |
|---|---|---|
| Jun 7 — Batalla de Arica y Día de la Bandera | Ley 31788 (2023-06-15) | **2024** |
| Jul 23 — Día de la Fuerza Aérea del Perú | Ley 31822 (2023-07-08) | **2023** |
| Aug 6 — Batalla de Junín | Ley 31530 (2022-07-26) | **2022** |
| Dec 9 — Batalla de Ayacucho | Ley 31381 (2021-12-31) | **2022** |

June 7, 2023 was **not** a holiday: the law was published on 2023-06-15, after
that date had passed. The first June 7 holiday is 2024.

### Why Easter has a range

The Gregorian computus is documented for **1583–4099**. Outside that range the
library still returns the fixed-date holidays but skips Jueves Santo and Viernes
Santo. This is deliberate; do not "extrapolate" the computus past its
documented range.

## 5. Gotchas and lessons

- **`std::string_view` lifetime.** A `Holiday` does not own its name. Built-ins
  are safe; consumer-created names are not unless the backing storage outlives
  the holiday.
- **Provider lifetime.** `registerProvider` stores a pointer to the interface.
  Providers must be static/global or otherwise outlive the registry. Tests use
  statics.
- **The registry is process-global.** Test order matters. The Peru-override test
  must run last, because it replaces the built-in `PE` provider for the rest of
  the test executable.
- **`std::function` may allocate.** Do not claim a zero-allocation API in C++.
- **C++17 has no `std::barrier`.** The concurrency test uses
  `std::condition_variable` for the start gate, not a C++20 barrier.
- **UTF-8 source.** Spanish names contain accented characters. MSVC needs
  `/utf-8`; the CMake target enables it.
- **Exact output.** `Date::toString` and `Holiday::toString` must match the Rust
  `Display` output exactly: zero-padded `YYYY-MM-DD`, one space, name, optional
  `(observado el YYYY-MM-DD)`, optional `[día no laborable]`.
- **`Date::create` in constant expressions.** It is `constexpr` and throws only
  on the invalid branch. Use it for known-valid static tables; use `fromYmd` for
  user input.
- **`std::optional` is `constexpr` in C++17.** The value types rely on it; verify
  the compiler/libstdc++ version in Phase 1.
- **`Holiday` ordering mirrors the Rust derive.** Compare `date`, then `name`,
  then `nonWorking`, then `observed`. Sorting by date alone is not the contract.
- **Tests are Debug-only.** Release builds compile asserts out; `#undef NDEBUG`
  at the top of every test source is mandatory.
- **Do not use `<ctime>` or timezone APIs.** They reintroduce platform behaviour
  the library exists to avoid.
- **No Rust toolchain.** `cargo` / `rustc` are absent in this environment, so
  the executable Rust/C++ parity dump and `cargo test` could not be run. The
  Rust source was read while porting and every golden test was transferred;
  `tests/pe_test.cc` sweeps years 1–9999. Do not claim a byte-identical dump
  was run. Do not reinstall Rust without an explicit request.

## 6. Glossary

- **feriado** — mandatory paid rest for the private and public sector (DL 713,
  arts. 5–9). `Holiday::nonWorking == true`.
- **día no laborable** — a non-working day declared yearly by *decreto supremo*,
  normally public-sector only, with hours made up. **Not a general holiday**;
  excluded from the built-in Peru database.
- **observed** — the day the rest is actually taken when a country shifts a
  holiday; `std::nullopt` when the statutory date is the celebration date.
- **computus** — the calculation of Easter Sunday; here the Anonymous Gregorian
  (Meeus/Jones/Butcher) algorithm.
- **JDN** — Julian Day Number, the integer day count used for date arithmetic.
- **provider** — an implementation of `HolidayProvider` for one country.
- **registry** — the process-global, thread-safe map from country code to
  provider.
- **parity gate** — the check that the C++ port reproduces the Rust reference.
  The executable dump was not run here (no Rust toolchain); the ported golden
  tests plus the exhaustive C++ 1–9999 sweep are the recorded substitute.

## 7. Sources of truth

- **Legal data and citations:** [`../README.md`](../README.md) §2, §6, §7.
  Preserve them when the README is rewritten for C++.
- **Workspace rules:** `../../../essentialAgent/` when this repo is nested in
  Klend-ario.
- **Port contract:** [`PLAN.md`](PLAN.md).
- **Test doctrine:** [`TESTING.md`](TESTING.md).
- **Rust reference:** removed in Phase 3. Its behaviour is preserved by the
  ported golden tests and `tests/pe_test.cc`.
