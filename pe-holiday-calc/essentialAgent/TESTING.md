# TESTING — how this repo proves it works

*The project is written to be audited. A claim without a test is an opinion.*

---

## Doctrine

- **Plain `assert()`, no framework.** Every test source starts with
  `#undef NDEBUG` so the asserts survive an optimized build.
- **One executable per suite**, with a `main()` that calls test functions and
  prints a final line, e.g. `printf("date_test: all assertions passed\n")`.
- **Registered with CTest**, so `ctest` lists every suite and prints a single
  pass/fail summary.
- **Debug-only, desktop-only.** Tests are never built into a Release library.
- **Deterministic and fixture-free where possible.** Pure functions are
  asserted exactly; there is no database, network, clock, or filesystem in the
  library.
- **The Rust suite was the reference.** Every Rust golden assertion was ported
  to a C++ counterpart before the Rust crate was removed; the two executable
  Rust commands could not be run here because the toolchain is absent.

This mirrors the convention already used by Klend-ario's `core/` and
`archive_engine` (`*_test.cc`, `#undef NDEBUG`, assert, CTest).

## How to add a test

1. Write `tests/<name>_test.cc`:

```cpp
#undef NDEBUG
#include <cassert>
#include <cstdio>

#include "klend_ario/holidays/date.hh"

static void testRoundTrip() {
    // One behaviour per function; comment the WHY when it is not obvious.
    const auto date = klend_ario::holidays::Date::fromYmd(2026, 7, 28);
    assert(date.has_value());
    assert(date->toString() == "2026-07-28");
}

int main() {
    testRoundTrip();
    std::printf("date_test: all assertions passed\n");
    return 0;
}
```

2. Register it in `CMakeLists.txt` with the helper from
   `cmake/TestHelpers.cmake`:

```cmake
pe_holiday_add_test(date_test
    SOURCES tests/date_test.cc
    LIBS    pe_holiday_headers)
```

Use `LIBS pe_holiday_calc` when the test needs the provider/registry/Peru
implementation. Use `pe_holiday_headers` for the header-only value types.

3. Run just that one:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build date_test
ctest --test-dir build -R date_test --output-on-failure
```

## Test matrix

| Suite | Links | Fixture | Covers |
|---|---|---|---|
| `date_test` | headers only | none | leap years, month lengths, validation, weekday anchors, weekends, names, day-of-year, JDN round-trip, boundary arithmetic, ordering, formatting |
| `easter_test` | headers only | none | 40 reference Easters, full 1583–4099 sweep, Holy Thursday/Good Friday offsets |
| `holiday_test` | headers only | none | constructors, `nonWorking`, `observed`, `effectiveDate`, `isOn`, text output, ordering |
| `registry_test` | `pe_holiday_calc` | process registry | defaults, visitor/list agreement, case/trim, replace, builtin protection, invalid codes, idempotent `init`, convenience wrappers, 8-thread registration |
| `custom_provider_test` | `pe_holiday_calc` | process registry | demo `CL` provider, `observed` Monday shift, consumer override of built-in `PE` (last) |
| `pe_test` | `pe_holiday_calc` | none | golden 2022/2024/2025/2026, counts, year gating, feriado invariants, chronological/unique, month rules, query negatives, year 1500, metadata, 2027 Easter |
| `pe_official_calendar_test` | `pe_holiday_calc` | process registry | registry-reachable `PE`, official 2025/2026, *días no laborables* negatives, day-by-day sweep, 2024–2120 stability |

**Narrow is the point.** A pure-logic test links its one header and nothing
else. If a test needs the registry, link the library; do not compile sources
into the test by hand.

## Required coverage

### Date and Easter

- Leap-year rule: divisible by 4, not by 100 unless by 400.
- Invalid dates rejected: 2025-02-29, 2024-02-30, 2025-04-31, month 0/13,
  day 0, year 0/10000.
- Weekday anchors (proleptic Gregorian): 1970-01-01 Thursday, 2000-01-01
  Saturday, 2025-01-01 Wednesday, 2026-07-28 Tuesday, 2026-10-11 Sunday,
  2024-02-29 Thursday, 0001-01-01 Monday.
- JDN 2451545 for 2000-01-01; 3000-day round-trip from 1899-12-20.
- `addDays` across month/year/leap boundaries; `checkedAddDays` at the limits.
- Easter reference table (2000–2035 plus 1938/1943/2285, earliest March 22 and
  latest April 25); full sweep asserts Sunday and the March 22 – April 25
  window.
- Holy Thursday = Easter − 3, Good Friday = Easter − 2, with the right
  weekdays.

### Holiday and registry

- A *feriado* is `nonWorking == true`; a *día no laborable* is
  `nonWorking == false`.
- `observed` wins in `effectiveDate`; `isOn` matches statutory **and** observed
  dates.
- Text output: `2026-01-01 Año Nuevo`, `2026-01-02 Puente [día no laborable]`,
  and the `(observado el …)` suffix.
- Comparison order: `date`, `name`, `nonWorking`, `observed`.
- Case-insensitive lookup with surrounding whitespace; exactly two ASCII
  letters; `ÑÑ` and `PERU` rejected.
- Registering the same code replaces the provider.
- A consumer provider registered before the built-ins wins; built-ins never
  clobber it.
- `init()` is idempotent; registered country codes are unique.
- Unknown countries return `std::nullopt` from the convenience wrappers.
- Concurrent registration from 8 threads (C++17 `condition_variable` start
  gate) does not corrupt the registry.

### Peru

- Golden official calendars for 2022, 2024, 2025, 2026, including weekdays and
  names.
- Counts: ≤2021 = 12, 2022 = 14, 2023 = 15, ≥2024 = 16.
- Law gating: 2021 has none of the new dates; 2022 has Aug 6 and Dec 9 but not
  Jul 23 or Jun 7; 2023 has Jul 23 but not Jun 7; 2024 has Jun 7.
- Every entry is a *feriado* on its statutory date; `observed` is empty.
- Lists are chronological and unique for 2020–2035.
- February and September are empty; March contains only the movable Easter
  pair.
- `isHoliday` / `holidayOn` reject *días no laborables* and ordinary days,
  including the day before/after real holidays.
- Year 1500 returns the 10 fixed dates and no Easter entries.
- Out-of-range years 0, −1, 10000 are empty.
- 2027 Easter entries (Mar 25/26; Easter Mar 28).
- Metadata: `"PE"`, `"Perú"`.

### Official calendar negatives

These are *días no laborables*, never holidays:

```text
2022-01-03, 2022-05-02, 2023-10-09, 2024-12-30, 2024-12-31,
2025-05-02, 2026-01-02, 2026-07-27, 2026-11-02
```

Sources (accessed 2026-10-11): gob.pe/feriados, gob.pe/feriados/historicos,
and El Peruano. The full citations are in `README.md` §6.

## Parity harness

The parity harness was a one-off check, not a committed test.

> **Rust toolchain note (2026-10-17):** `cargo` and `rustc` are not installed
> here, so the Rust example and the exhaustive Rust dump could not be produced.
> Every golden test was ported, and `tests/pe_test.cc` sweeps years 1–9999 for
> counts, law gating, Easter presence, ordering and feriado invariants. The
> limitation is recorded in `PLAN.md`; do not claim a Rust/C++ diff was run.

The reference checks were:

```bash
cargo test                                     # not run: no toolchain
cargo run --example peru > /tmp/pe-rust-example.txt
```

```bash
./build/peru > /tmp/pe-cpp-example.txt
diff -u /tmp/pe-rust-example.txt /tmp/pe-cpp-example.txt
```

Exhaustive holiday dump for years 1–9999, one line per holiday:

```text
year|month|day|weekdayName|name|nonWorking|observed
```

`observed` is empty when absent. The Rust dump was never produced here; the C++
invariant sweep stands in for it. Do not commit dump binaries or output.

## Commands

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure

# one suite
ctest --test-dir build -R pe_test --output-on-failure
```

There is no Rust project; the toolchain is absent and must not be reinstalled
without an explicit request.

## Habits

- A bug fix arrives with the assertion that would have caught it.
- Assert the *edge* — the case that looks wrong and is right — with a comment.
- Keep legal data assertions explicit; do not "clean up" a golden calendar
  without a cited source.
- Prefer a pure function test over a fixture.

## Anti-patterns

- No test framework, no test macros that hide `assert`.
- No network. Ever.
- No sleep/retry/flaky timing tests.
- No Release-only tests; a Release configure produces no test targets.
- No test that only proves the compiler works (`assert(1 == 1)`).
- No deleting the Rust crate before its golden tests are ported and the
  exhaustive C++ invariants pass.
- No weakening a golden calendar to make a port pass.
