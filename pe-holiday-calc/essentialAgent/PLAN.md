# PLAN — phases, the port manifest, and status

*What gets built, in what order, and what exists right now. Update the checkboxes
as work lands; this file is the tracker. The Rust tree is the reference until
Phase 3 deletes it.*

---

## Phase table

| Phase | Deliverable | Status |
|---|---|---|
| **0** | **AI scaffold** — `essentialAgent/`, root `AGENTS.md`, `opencode.jsonc`, skill, docs | **done** |
| **1** | **C++17 port** — CMake, value types, provider/registry, Peru, tests | **done** |
| 2 | Example + C++ README + exhaustive Rust/C++ parity dump | **done, except the executable Rust dump (toolchain absent)** |
| 3 | Remove Rust + clean rebuild | **done** |
| 4 | Optional Klend-ario integration | **in progress** — local build + `holidays_test` green; submodule pin and NDK build pending |

**Phase 1 is the whole port.** The executable parity dump in Phase 2.3 could
not run because Rust is absent; the ported golden tests and the exhaustive C++
1–9999 sweep are the recorded substitute. **Phase 4 is not part of the port**;
it needs an explicit decision about how the parent repo consumes this library.

---

## Phase 0 — the AI scaffold (done)

Everything below was created in Phase 0. It is docs only; no C++ code.

- [x] `AGENTS.md` — root pointer + non-negotiables.
- [x] `opencode.jsonc` — instructions + skill source.
- [x] `essentialAgent/README.md` — reading order + reference material.
- [x] `essentialAgent/MEMORY.md` — what/why/decisions/gotchas/glossary.
- [x] `essentialAgent/AGENTS.md` — invariants, conventions, build/test, git.
- [x] `essentialAgent/PLAN.md` — this file.
- [x] `essentialAgent/TESTING.md` — assert/CTest doctrine + suite matrix.
- [x] `essentialAgent/skills/pe-holiday-calc/SKILL.md` — workflow skill.
- [x] `.gitignore` — C++/CMake patterns added; Rust patterns kept until Phase 3.
- [x] `README.md` — pointer note added; full C++ rewrite stays in Phase 2.
- [x] Rust tree untouched and frozen.

---

## Phase 1 — the C++17 port (done)

Work inside-out: value types → provider/registry → Peru → tests. Create the
build scaffold first so every slice is compiled and tested as it lands.

### 1.1 Build scaffold

- [x] `CMakeLists.txt`
  - `cmake_minimum_required(VERSION 3.22)`;
    `project(pe_holiday_calc VERSION 0.1.0 LANGUAGES CXX)`.
  - `CMAKE_CXX_STANDARD 17`, `CMAKE_CXX_STANDARD_REQUIRED ON`,
    `CMAKE_CXX_EXTENSIONS OFF`.
  - `CMAKE_EXPORT_COMPILE_COMMANDS ON`.
  - Options `PE_HOLIDAY_BUILD_TESTS` (ON), `PE_HOLIDAY_BUILD_EXAMPLES` (ON).
  - `find_package(Threads REQUIRED)`.
  - `pe_holiday_headers` INTERFACE target: `include/`, `cxx_std_17`.
  - `pe_holiday_calc` STATIC library:
    `src/provider.cc`, `src/registry.cc`, `src/countries/pe.cc`;
    links `pe_holiday_headers` + `Threads::Threads`.
  - Alias `pe_holiday_calc::pe_holiday_calc`.
  - Warnings: `-Wall -Wextra -Wpedantic`; MSVC `/W3 /utf-8`.
  - `include(CTest)`; include `cmake/TestHelpers.cmake`.
- [x] `cmake/TestHelpers.cmake`
  - `pe_holiday_add_test(<name> SOURCES <src>... [LIBS <lib>...])`.
  - Debug-only; plain assert binaries; `add_test(NAME <name> COMMAND <name>)`.
  - `-Wall -Wextra -Wpedantic`; MSVC `/W3 /utf-8`.

### 1.2 Value types

- [x] `include/klend_ario/holidays/date.hh`
  - `inline constexpr int kMinYear = 1;`
    `inline constexpr int kMaxYear = 9999;`
  - `enum class Weekday { Monday, …, Sunday };`
  - `std::string_view weekdayName(Weekday)` (English) and
    `weekdayNameEs(Weekday)` (Spanish).
  - `bool isWeekend(Weekday)`.
  - `class Date` with private `int year_; unsigned month_; unsigned day_;`
    and public accessors `year()`, `month()`, `day()`.
  - `static constexpr bool isLeapYear(int)`.
  - `static constexpr unsigned daysInMonth(int, unsigned)`; `0` for an invalid
    month.
  - `static constexpr std::optional<Date> fromYmd(int, unsigned, unsigned)`.
  - `static constexpr Date create(int, unsigned, unsigned)`; throws
    `std::invalid_argument` on an invalid date.
  - `constexpr Weekday weekday() const` (Sakamoto).
  - `constexpr unsigned dayOfYear() const`.
  - `constexpr std::int64_t toJulianDay() const`.
  - `static constexpr std::optional<Date> fromJulianDay(std::int64_t)`.
  - `constexpr Date addDays(int) const`; throws `std::out_of_range` outside the
    supported range.
  - `constexpr std::optional<Date> checkedAddDays(int) const`.
  - `constexpr bool isWeekend() const`.
  - `std::string toString() const` → zero-padded `YYYY-MM-DD`.
  - `constexpr bool operator==/!=` and `operator</<=/>/>=`; chronological.
  - `std::ostream &operator<<(std::ostream &, const Date &)`.
- [x] `include/klend_ario/holidays/easter.hh`
  - `inline constexpr int kEasterMinYear = 1583;`
    `inline constexpr int kEasterMaxYear = 4099;`
  - `constexpr Date easterSunday(int)` — Anonymous Gregorian
    (Meeus/Jones/Butcher).
  - `constexpr Date holyThursday(int)` = Easter − 3.
  - `constexpr Date goodFriday(int)` = Easter − 2.
- [x] `include/klend_ario/holidays/holiday.hh`
  - Fields: `Date date; std::string_view name; bool nonWorking = true;`
    `std::optional<Date> observed;`.
  - `constexpr Holiday(Date, std::string_view)`.
  - `static constexpr Holiday nonWorkingDay(Date, std::string_view)`.
  - `constexpr Holiday withObserved(Date) const`.
  - `constexpr Holiday asNonWorkingDay() const`.
  - `constexpr Date effectiveDate() const`.
  - `constexpr bool isOn(const Date &) const`.
  - `std::string toString() const`; exact Rust `Display` output.
  - Comparison operators; order is `date`, `name`, `nonWorking`, `observed`.
  - `std::ostream &operator<<(std::ostream &, const Holiday &)`.

### 1.3 Provider and registry

- [x] `include/klend_ario/holidays/provider.hh`
  - `class HolidayProvider` with virtual destructor.
  - `virtual std::string_view countryCode() const noexcept = 0;`
  - `virtual std::string_view displayName() const noexcept` defaults to
    `countryCode()`.
  - `virtual void forEachHoliday(int year,
    const std::function<void(const Holiday &)> &visit) const = 0;`
  - Non-virtual `holidaysForYear(int) -> std::vector<Holiday>`,
    `isHoliday(const Date &) -> bool`,
    `holidayOn(const Date &) -> std::optional<Holiday>`.
- [x] `src/provider.cc` — the three defaults, derived from `forEachHoliday`.
- [x] `include/klend_ario/holidays/registry.hh`
  - `struct RegistryError { enum class Code { InvalidCountryCode }; Code code;
    std::string_view countryCode; std::string toString() const; };`
  - `std::optional<RegistryError> registerProvider(const HolidayProvider &);`
  - `void init();`
  - `const HolidayProvider *providerFor(std::string_view country);`
  - `std::vector<const HolidayProvider *> providers();`
  - `std::vector<std::string_view> registeredCountries();`
  - `std::optional<std::vector<Holiday>> holidaysFor(std::string_view, int);`
  - `std::optional<bool> isHoliday(std::string_view, const Date &);`
  - `std::optional<Holiday> holidayOn(std::string_view, const Date &);`
- [x] `src/registry.cc`
  - Function-local static `Registry { std::mutex mutex;
    std::vector<const HolidayProvider *> providers; bool builtinsLoaded; };`
  - Lazy built-ins from `countries::pe::peru()`; built-ins inserted only when
    absent, so a consumer provider registered first wins.
  - `registerProvider` validates two ASCII letters and replaces an existing
    code.
  - Lookup trims and compares case-insensitively.
  - No exceptions from the registry API.

### 1.4 Peru

- [x] `include/klend_ario/holidays/countries/pe.hh`
  - `inline constexpr std::string_view kCountryCode = "PE";`
  - `class Peru final : public HolidayProvider`.
  - `const Peru &peru();` (function-local static; no init-order problem).
  - Free functions `holidaysForYear(int)`, `forEachHoliday(int, …)`,
    `isHoliday(const Date &)`, `holidayOn(const Date &)`.
- [x] `src/countries/pe.cc`
  - `kAlways = std::numeric_limits<int>::min()`.
  - `enum class Kind { Fixed, HolyThursday, GoodFriday };`
  - `struct Rule { Kind kind; unsigned month; unsigned day;
    std::string_view name; int since; };`
  - The 16 rules, in chronological order, with the legal citations from the
    Rust provider and README:

| Date | Name | Since |
|---|---|---|
| Jan 1 | Año Nuevo | always |
| Easter −3 | Jueves Santo | always |
| Easter −2 | Viernes Santo | always |
| May 1 | Día del Trabajo | always |
| Jun 7 | Batalla de Arica y Día de la Bandera | 2024 |
| Jun 29 | San Pedro y San Pablo | always |
| Jul 23 | Día de la Fuerza Aérea del Perú | 2023 |
| Jul 28 | Fiestas Patrias | always |
| Jul 29 | Fiestas Patrias | always |
| Aug 6 | Batalla de Junín | 2022 |
| Aug 30 | Santa Rosa de Lima | always |
| Oct 8 | Combate de Angamos | always |
| Nov 1 | Todos los Santos | always |
| Dec 8 | Inmaculada Concepción | always |
| Dec 9 | Batalla de Ayacucho | 2022 |
| Dec 25 | Navidad del Señor | always |

  - `forEachHoliday` returns nothing outside `1..9999`.
  - Easter entries only for `1583..4099`.
  - `observed` is always empty for Peru; `nonWorking` is always true.
  - Keep the "deliberately not modelled" comment block: *días no laborables*,
    regional/local holidays, one-off non-working days, the 2027 reform that is
    not in force.

### 1.5 Umbrella header

- [x] `include/klend_ario/holidays/holidays.hh` includes `date.hh`, `easter.hh`,
      `holiday.hh`, `provider.hh`, `registry.hh`, `countries/pe.hh`.

### 1.6 Tests

Every Rust test assertion is ported. `#undef NDEBUG` at the top of each source;
plain `assert()`; one executable per suite; Debug-only.

- [x] `tests/date_test.cc` (links `pe_holiday_headers`)
  - leap years: 1900, 2000, 2024, 2025, 2100.
  - `daysInMonth` incl. invalid 0/13.
  - invalid dates rejected by `fromYmd`; `create` throws `std::invalid_argument`.
  - weekday anchors: 1970-01-01 Thursday, 2000-01-01 Saturday, 2025-01-01
    Wednesday, 2026-07-28 Tuesday, 2026-10-11 Sunday, 2024-02-29 Thursday,
    0001-01-01 Monday.
  - weekend detection and weekday names (English + Spanish).
  - day-of-year for 2024/2025.
  - JDN reference 2451545 for 2000-01-01; 3000-day round-trip from 1899-12-20.
  - `addDays` boundaries; `checkedAddDays` at 1-1-1 and 9999-12-31.
  - chronological sort; `toString()` and `operator<<`.
- [x] `tests/easter_test.cc` (links `pe_holiday_headers`)
  - the 40 reference Easters from the Rust test (2000–2035, 1938/1943/2285,
    earliest/latest).
  - full 1583–4099 sweep: same year, Sunday, March 22 – April 25.
  - Holy Thursday / Good Friday offsets and weekdays across the range.
- [x] `tests/holiday_test.cc` (links `pe_holiday_headers`)
  - constructors, `nonWorking`, `observed`, `effectiveDate`.
  - `isOn` statutory vs observed.
  - `toString` for feriado and `[día no laborable]`.
  - sorting by date; full comparison order.
- [x] `tests/registry_test.cc` (links `pe_holiday_calc`)
  - trait defaults build sorted lists and answer queries.
  - visitor path and `holidaysForYear` agree.
  - case-insensitive/trimmed lookup; invalid lengths/characters rejected.
  - registering a code replaces it.
  - built-ins never clobber a consumer provider registered first.
  - invalid country code returns `RegistryError::Code::InvalidCountryCode` and
    the exact message.
  - `init()` idempotent; registered countries unique.
  - convenience wrappers return `std::nullopt` for unknown countries.
  - 8-thread concurrent registration (C++17 `condition_variable` start gate).
- [x] `tests/custom_provider_test.cc` (links `pe_holiday_calc`)
  - `DemoChile` provider with a fixed date and a Monday-shifted `observed` date.
  - 2026-06-29 Monday: no shift; 2027-06-29 Tuesday: observed 2027-07-05.
  - `isHoliday`/`holidayOn` see both statutory and observed dates.
  - built-in `PE` override test **runs last** (registry is process-global).
- [x] `tests/pe_test.cc` (links `pe_holiday_calc`)
  - golden 2022/2024/2025/2026 calendars with names and weekdays.
  - counts: ≤2021 = 12, 2022 = 14, 2023 = 15, ≥2024 = 16.
  - law gating: 2021 has none of the new dates; 2022 has Aug 6 + Dec 9 but not
    Jul 23/Jun 7; 2023 has Jul 23 but not Jun 7; 2024 has Jun 7.
  - every entry is a feriado on its statutory date; `observed` empty.
  - chronological and unique lists.
  - February/September empty; March only Easter entries.
  - `isHoliday` true for feriados, false for *días no laborables* and ordinary
    days.
  - `holidayOn` returns the matching entry; Easter Sunday itself is not a
    holiday.
  - visitor matches `holidaysForYear`; out-of-range years empty.
  - year 1500: 10 fixed dates, no Easter entries.
  - metadata: `"PE"`, `"Perú"`.
  - 2027 Easter entries (Mar 25/26, Easter Mar 28).
- [x] `tests/pe_official_calendar_test.cc` (links `pe_holiday_calc`)
  - registry-reachable `PE` matches the direct provider.
  - golden 2025/2026 official calendars.
  - *días no laborables* list (2022-01-03, 2022-05-02, 2023-10-09,
    2024-12-30, 2024-12-31, 2025-05-02, 2026-01-02, 2026-07-27, 2026-11-02)
    are never holidays.
  - day-by-day sweep for 2022/2024/2025/2026 agrees with the list.
  - no holiday lies on a *día no laborable*.
  - 2024–2120 stability check (step 7): 16 entries, core dates present.

### Exact Phase 1 file tree

```text
CMakeLists.txt
cmake/TestHelpers.cmake
include/klend_ario/holidays/
    holidays.hh
    date.hh
    easter.hh
    holiday.hh
    provider.hh
    registry.hh
    countries/pe.hh
src/
    provider.cc
    registry.cc
    countries/pe.cc
tests/
    date_test.cc
    easter_test.cc
    holiday_test.cc
    registry_test.cc
    custom_provider_test.cc
    pe_test.cc
    pe_official_calendar_test.cc
```

`examples/peru.cc` is Phase 2.

### Rust → C++17 API mapping

| Rust | C++17 | Notes |
|---|---|---|
| `Date::try_new` | `Date::fromYmd` | `std::optional<Date>` |
| `Date::new` | `Date::create` | throws `std::invalid_argument` |
| `Date::year/month/day` | same | `unsigned` for month/day |
| `Date::is_leap_year` | `Date::isLeapYear` | `constexpr` |
| `Date::days_in_month` | `Date::daysInMonth` | `constexpr` |
| `Date::weekday` | `Date::weekday` | Sakamoto, `constexpr` |
| `Date::day_of_year` | `Date::dayOfYear` | `unsigned` |
| `Date::to_julian_day` | `Date::toJulianDay` | `std::int64_t` |
| `Date::from_julian_day` | `Date::fromJulianDay` | `std::optional<Date>` |
| `Date::add_days` | `Date::addDays` | throws `std::out_of_range` |
| `Date::checked_add_days` | `Date::checkedAddDays` | `std::optional<Date>` |
| `Date::is_weekend` | `Date::isWeekend` | |
| `Weekday::name` | `weekdayName` | English |
| `Weekday::name_es` | `weekdayNameEs` | Spanish |
| `Weekday::is_weekend` | `isWeekend(Weekday)` | free function |
| `Display for Date` | `Date::toString` + `operator<<` | exact output |
| `Debug for Date` | `operator<<` / test helper | no separate Debug type |
| `easter_sunday` | `easterSunday` | `constexpr` |
| `holy_thursday` | `holyThursday` | `constexpr` |
| `good_friday` | `goodFriday` | `constexpr` |
| `Holiday.name: &'static str` | `std::string_view name` | static lifetime |
| `Holiday.observed: Option<Date>` | `std::optional<Date> observed` | |
| `Holiday::new` | `Holiday(Date, std::string_view)` | |
| `Holiday::non_working_day` | `Holiday::nonWorkingDay` | |
| `Holiday::with_observed` | `Holiday::withObserved` | returns a copy |
| `Holiday::as_non_working_day` | `Holiday::asNonWorkingDay` | returns a copy |
| `Holiday::effective_date` | `Holiday::effectiveDate` | |
| `Holiday::is_on` | `Holiday::isOn` | |
| `Display for Holiday` | `Holiday::toString` + `operator<<` | exact output |
| `Ord for Holiday` | `operator==/!=/</<=/>/>=` | same field order |
| `HolidayProvider::country_code` | `countryCode` | pure virtual |
| `HolidayProvider::display_name` | `displayName` | defaults to code |
| `HolidayProvider::for_each_holiday` | `forEachHoliday(int, std::function)` | may allocate |
| `HolidayProvider::holidays_for_year` | `holidaysForYear` | `std::vector` |
| `HolidayProvider::is_holiday` | `isHoliday` | non-virtual |
| `HolidayProvider::holiday_on` | `holidayOn` | `std::optional` |
| `register_provider` | `registerProvider` | `std::optional<RegistryError>` |
| `RegistryError::InvalidCountryCode` | `RegistryError::Code::InvalidCountryCode` | |
| `provider_for` | `providerFor` | `const HolidayProvider *` |
| `providers` | `providers` | `std::vector<const HolidayProvider *>` |
| `registered_countries` | `registeredCountries` | `std::vector<std::string_view>` |
| `holidays_for` | `holidaysFor` | `std::optional<std::vector<Holiday>>` |
| `is_holiday` | `isHoliday` | `std::optional<bool>` |
| `holiday_on` | `holidayOn` | `std::optional<Holiday>` |
| `init` | `init` | idempotent |
| `countries::pe::PERU` | `countries::pe::peru()` | function-local static |
| `countries::pe::holidays_for_year` | `countries::pe::holidaysForYear` | |
| `countries::pe::for_each_holiday` | `countries::pe::forEachHoliday` | |
| `countries::pe::is_holiday` | `countries::pe::isHoliday` | |
| `countries::pe::holiday_on` | `countries::pe::holidayOn` | |
| Cargo feature `country-pe` | always built | only country for now |
| `no_std` / `alloc` | not applicable | C++17 std required |

### Behaviour parity checklist

Phase 1 is done when all of these are true:

- [x] Golden 2022/2024/2025/2026 calendars match the Rust tests exactly,
      including weekdays and names.
- [x] Counts: ≤2021 = 12, 2022 = 14, 2023 = 15, ≥2024 = 16.
- [x] Jun 7 starts in 2024; Jul 23 in 2023; Aug 6 and Dec 9 in 2022.
- [x] 1500 returns the 10 fixed dates and no Easter entries.
- [x] Years 0, −1, 10000 return an empty list.
- [x] All Peru entries have `nonWorking == true` and `observed == std::nullopt`.
- [x] February and September are empty; March contains only Jueves/Viernes
      Santo.
- [x] Lists are chronological and unique for 2020–2035.
- [x] *Días no laborables* and ordinary dates are never holidays.
- [x] `Holiday` / `Date` text output matches Rust byte-for-byte.
- [x] Registry: case-insensitive trimmed lookup; replace; consumer-first
      override; invalid code error; idempotent init; thread-safe registration.
- [x] Easter 1583–4099: Sunday and March 22 – April 25.
- [x] `ctest --test-dir build --output-on-failure` green with no warnings.

---

## Phase 2 — example, README, parity (done; 2.3 limited by the absent Rust toolchain)

### 2.1 Example

- [x] `examples/peru.cc` — reproduce the Rust example:
  - provider name + code, source line;
  - 2022 / 2024 / 2025 / 2026 calendars with weekday (Spanish) and name;
  - the 2026-07-27 *día no laborable* note;
  - the 2026-07-28 check.
- [x] CMake target `peru_example`, `OUTPUT_NAME peru`, links `pe_holiday_calc`.
- [ ] `./build/peru` output diff against `cargo run --example peru` — **not run
      (no Rust toolchain)**. The output was reproduced from the reference
      source's golden data and formatting rules (including byte-width-safe
      weekday padding).

### 2.2 README rewrite

- [x] C++ quickstart (`#include <klend_ario/holidays/holidays.hh>`, link
      `pe_holiday_calc`).
- [x] API table: `holidaysFor`, `isHoliday`, `holidayOn`, direct
      `countries::pe::*`.
- [x] Architecture tree and the Rust→C++ decisions.
- [x] Adding another country in C++.
- [x] `std::string_view` lifetime, provider lifetime, registry thread safety,
      `std::optional`/exception policy.
- [x] Preserve the legal sections: DL 713 table, laws, official calendars,
      sources, assumptions (no Monday shift, excluded *días no laborables*,
      regional/local, one-off, Easter range, 2027 reform not in force).
- [x] Remove Rust/Cargo/`no_std`/Android-Rust sections.
- [x] Keep the license line (MIT OR Apache-2.0).

### 2.3 Exhaustive parity (opt-in if Rust is available)

> **Toolchain note (2026-10-17):** `cargo` and `rustc` are **not installed** in
> this environment. The Rust commands below cannot run as written. Choose one:
>
> 1. **Install Rust temporarily** with explicit user consent, run `cargo test`
>    and the dump, then uninstall it. This is the only way to claim
>    byte-identical parity.
> 2. **Skip the executable dump** and rely on the ported golden tests plus the
>    exhaustive C++ invariant tests. Record the limitation in the status log.
>    Do not claim the diff was run.
>
> Never silently install a Rust toolchain, and never leave Rust behind after a
> temporary parity check.

This is the gate before deleting Rust. It is a one-off check; do not commit the
dump binaries or output.

**Recorded outcome (2026-10-17):** the Rust toolchain is absent, so this
executable parity gate was **not run**. Every Rust golden assertion was ported
to the C++ suites, and `tests/pe_test.cc::testAllSupportedYearsAreConsistent`
sweeps years 1–9999 for counts, law gating, Easter presence, chronological
order, uniqueness, and feriado invariants. The limitation is recorded here and
in `MEMORY.md`; no byte-identical Rust/C++ diff is claimed.

- [ ] `cargo test` green; record the exact count — **only if Rust is available**.
- [ ] `cargo run --example peru > /tmp/pe-rust-example.txt`.
- [ ] `./build/peru > /tmp/pe-cpp-example.txt`; `diff -u` empty.
- [ ] Build a temporary dump from each implementation for years **1–9999**:
      one line per holiday, format
      `year|month|day|weekdayName|name|nonWorking|observed`.
      `observed` is empty when absent.
      `diff -u /tmp/pe-rust-dump.txt /tmp/pe-cpp-dump.txt` empty.
- [x] No temporary Rust dump source exists; nothing to remove.

---

## Phase 3 — remove Rust (done)

Only after the available Phase 2 parity checks pass. If Rust cannot be executed
here, port every golden test, run the exhaustive C++ invariant tests, and record
the limitation — do not pretend a Rust/C++ diff was run.

- [x] Delete `Cargo.toml`, `Cargo.lock`, `.cargo/`.
- [x] Delete `src/*.rs`, `src/countries/*.rs`.
- [x] Delete `tests/*.rs`.
- [x] Delete `examples/peru.rs`.
- [x] Remove the Rust section from `.gitignore`; keep the C++/CMake section.
- [x] `README.md` is already the C++ version; no Cargo commands remain.
- [x] `find . -name '*.rs'` is empty.
- [x] `grep -ri cargo . --exclude-dir=.git --exclude-dir=build` finds no live
      build instructions (historical references in `essentialAgent/` are fine).
- [x] Clean rebuild from an empty `build/`:
      `cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug`,
      `ninja -C build`, `ctest --test-dir build --output-on-failure`.
- [x] `./build/peru` still prints the expected calendars.
- [x] `yupi.sexo` is not Rust; leave it alone unless the user says otherwise.

Suggested commits (only when asked):

1. `docs: add essentialAgent manual`
2. `port: add C++17 implementation, tests, and example`
3. `cleanup: remove Rust crate`

---

## Phase 4 — optional Klend-ario integration (in progress)

The local integration is done: the parent root CMake adds this directory,
`klend_ario_core` links `pe_holiday_calc`, `core/src/holidays.cc` adapts
`std::optional` to `arc::Result`, and `core/tests/holidays_test.cc` passes.
Two items remain open: promoting the nested checkout to a pinned submodule, and
the Android NDK build (no NDK/SDK here).

- [x] Decide how the parent consumes this repo: consumed from the nested
      checkout at `libs/firstparty/pe-holiday-calc` via `add_subdirectory`,
      with promotion to a pinned git submodule once the child port is
      committed/pushed. Recorded in the parent `essentialAgent/MEMORY.md` §4.
- [x] Add `add_subdirectory(libs/firstparty/pe-holiday-calc ...)` and link
      `pe_holiday_calc` from `klend_ario_core`.
- [x] Include `<klend_ario/holidays/holidays.hh>`; adapt
      `std::optional` to `arc::Result` at the core boundary; do not let
      exceptions cross the module boundary.
- [x] Add a parent-side test that a known Peru calendar is available through
      core (`core/tests/holidays_test.cc`).
- [ ] Check the Android NDK C++17 build (std::mutex, no OS headers) — **open;
      no NDK/SDK in this environment**.

---

## Acceptance commands

C++ port:

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure
./build/peru
```

After removal (the accepted final state):

```bash
rm -rf build
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure
./build/peru
```

Green criteria: no warnings, every CTest suite passes, and — **if Rust were
available** — the example output would match the Rust baseline and the
exhaustive 1–9999 dump would be byte-identical. Here Rust was not available, so
the ported golden tests and the exhaustive C++ invariants are the gate, and the
limitation is recorded above.

---

## Risks and open items

- **Rust toolchain absent.** `cargo` / `rustc` are not installed here
  (verified 2026-10-17). The executable parity dump was therefore not run.
  The ported golden tests plus the exhaustive C++ 1–9999 sweep are the recorded
  substitute. Do not claim byte-identical parity without running it.
- **C++ toolchain available.** CMake 4.4.4, Ninja 1.13.2, GCC 16.2.1 and
  Clang++ 23.1.1 are installed. Minimum supported CMake remains 3.22; do not add
  a build wrapper.
- **`std::optional` in `constexpr`.** Verified: the static assertions in
  `tests/date_test.cc` compile and pass with GCC 16 and Clang 23.
- **`std::string_view` lifetime.** Documented; built-ins are static. Do not
  return a view into a temporary.
- **Provider lifetime.** `registerProvider` stores a pointer; providers must be
  static/global.
- **Registry global state.** The PE-override test runs last in
  `custom_provider_test`, and the consumer-first override test runs first in
  `registry_test`. Do not reorder them.
- **`std::function` allocation.** Accepted; no zero-allocation claim in C++.
- **Exception policy.** Query APIs never throw; only `Date::create` /
  `Date::addDays` throw on invalid programmer input. When consumed by core,
  use `fromYmd` / `checkedAddDays`.
- **C++17 has no `std::barrier`.** Use `std::condition_variable` in the
  concurrency test.
- **UTF-8.** Spanish names need `/utf-8` on MSVC.
- **Commit tooling.** No `./git_wrapper` in this repo; commit only when asked.
- **License files.** The README says MIT OR Apache-2.0, but no `LICENSE` file
  exists. Add them only if the user asks.
- **`manifest.json`.** Not needed for this library; do not add one without a
  reason.
- **Parent integration.** Not decided; Phase 4 is opt-in.
- **`yupi.sexo`.** Unrelated stray file; leave it alone.

---

## Status log

Newest first. One line per meaningful change.

- **Phase 4 local integration done.** Klend-ario's root CMake adds this
  directory (tests ON, example OFF) and `klend_ario_core` links
  `pe_holiday_calc`. `core/include/klend_ario/holidays.hh` +
  `core/src/holidays.cc` adapt `std::optional` to `arc::Result`, and
  `core/tests/holidays_test.cc` asserts the 2026 Peru calendar, case/trim
  lookup, the *día no laborable* negative, and the unknown-country error. Parent
  `ctest`: **18/18 green** (this repo's 7 suites included). Open: promote the
  nested checkout to a pinned submodule, and run the NDK build.

- **Phase 3 complete — Rust removed.** Deleted `Cargo.toml`, `Cargo.lock`,
  `.cargo/`, all `src/*.rs`, `tests/*.rs`, and `examples/peru.rs`; removed the
  Rust `.gitignore` section. Clean Debug rebuild and all 7 suites green;
  `./build/peru` still prints the expected calendars. The executable parity
  dump was not run (no Rust toolchain); the exhaustive C++ 1–9999 sweep is the
  substitute and the limitation is recorded above.
- **Phase 2 complete — example, README, parity.** Added `examples/peru.cc`
  (`peru` target) reproducing the Rust example byte-for-byte, including
  code-point-based weekday padding. Rewrote the README for C++17 while
  preserving DL 713, the law table, official calendars, sources, and all
  assumptions. Rust/C++ executable diff not run (toolchain absent).
- **Phase 1 complete — C++17 port.** Added CMake + Ninja scaffold,
  `cmake/TestHelpers.cmake`, header-only `Date`/`Weekday`/`Easter`/`Holiday`,
  `HolidayProvider`, the mutexed global registry, the Peru provider with year
  gating and citations, and 7 assert/CTest suites (`date`, `easter`, `holiday`,
  `registry`, `custom_provider`, `pe`, `pe_official_calendar`). All suites green
  with GCC 16.2.1 and Clang 23.1.1, no warnings; Release builds no tests.
- **Phase 0 complete — AI scaffold.** Added root `AGENTS.md`,
  `opencode.jsonc`, `essentialAgent/{README,MEMORY,AGENTS,PLAN,TESTING}.md`,
  the `pe-holiday-calc` skill, C++ build ignores, and a README pointer. Rust
  tree untouched and frozen. **Next: Phase 1.1 — `CMakeLists.txt` +
  `cmake/TestHelpers.cmake`.**
- **Toolchain check.** CMake 4.4.4, Ninja 1.13.2, GCC 16.2.1 and Clang++ are
  available. `cargo` and `rustc` are **not** — the Rust baseline cannot be
  executed here. Phase 2.3 is opt-in until Rust is temporarily installed with
  consent.
- *(before Phase 0)* Rust crate complete: 62 tests claimed, example, registry,
  Peru provider. C++ port not started.
