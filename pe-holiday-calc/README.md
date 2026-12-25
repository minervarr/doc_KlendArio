# pe-holiday-calc — Peru public holidays (C++17)

> **Agent/human maintainers:** read
> [`essentialAgent/README.md`](essentialAgent/README.md) first. The Rust→C++17
> port is complete and the Rust crate has been removed; the portability and
> legal invariants live in [`essentialAgent/`](essentialAgent/).

Dependency-free C++17 library with **Peru's national public holidays**
(*feriados nacionales*) behind a provider registry, designed to remain usable
from a plain Linux build and from an Android NDK build without changes.

* Standard library only — no `chrono`, no third-party code. Easter is computed
  with the Anonymous Gregorian (Meeus/Jones/Butcher) algorithm.
* Pure integer date math: Julian Day Number + Sakamoto weekday. No `<ctime>`
  and no timezone database.
* Extensible: implement `klend_ario::holidays::HolidayProvider`, call
  `registerProvider` — only Peru (`PE`) ships today.
* C++17 only; no compiler extensions.

```cpp
#include <klend_ario/holidays/holidays.hh>

using namespace klend_ario::holidays;

int main() {
    const auto holidays = holidaysFor("PE", 2026);
    assert(holidays.has_value());
    assert(holidays->size() == 16);

    assert(isHoliday("PE", Date::create(2026, 7, 28)) == std::optional<bool>(true));
    assert(holidayOn("PE", Date::create(2026, 7, 29))->name == "Fiestas Patrias");
}
```

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure
./build/peru
```

---

## 1. The data model

```cpp
struct Holiday {
    Date date;                        // statutory date
    std::string_view name;            // official (Spanish) name; non-owning
    bool nonWorking = true;           // true = feriado, false = día no laborable
    std::optional<Date> observed;     // day the rest is taken, when a country shifts it
};
```

* **`nonWorking == true` — *feriado***: mandatory paid rest for the private and
  public sector (Decreto Legislativo 713, arts. 5–9). Working it without a
  substitute day off entitles the worker to a 100 % surcharge.
* **`nonWorking == false` — *día no laborable***: declared per year by *decreto
  supremo*, normally only for the public sector, and the hours are made up.
  **These are not general holidays** and are *not* part of the built-in Peru
  database; the flag exists so an application can still model them.
* **`observed`**: for countries that shift a holiday to a nearby Monday (Chile,
  Colombia, …). Peru currently celebrates every national *feriado* on its
  statutory date, so the built-in provider always leaves it empty.

`Date` is a validated proleptic-Gregorian `{ int year; unsigned month, day; }`
with `constexpr` constructors, leap-year logic, weekday, ordinal day and
Julian-day arithmetic. It is ordered chronologically, so holiday lists sort by
date. Supported years are `1..=9999`; `Date::fromYmd` rejects everything else
and `holidaysForYear` returns an empty list outside the range.

The query API returns `std::optional` and never throws. Only
`Date::create`/`Date::addDays` throw (`std::invalid_argument` /
`std::out_of_range`) on invalid **programmer** input; untrusted input uses
`Date::fromYmd` / `Date::checkedAddDays`.

## 2. Peru (`PE`) — what is implemented

All 16 national *feriados* of **Decreto Legislativo N.° 713, art. 6** (as
amended), celebrated on their statutory date:

| Date | Name (official) | Legal source | In force since |
|---|---|---|---|
| Jan 1 | Año Nuevo | DL 713 | always |
| Easter −3 | Jueves Santo | DL 713 | always |
| Easter −2 | Viernes Santo | DL 713 | always |
| May 1 | Día del Trabajo | DL 713 | always |
| Jun 7 | Batalla de Arica y Día de la Bandera | Ley 31788 (2023-06-15) | **2024** |
| Jun 29 | San Pedro y San Pablo | DL 713 | always |
| Jul 23 | Día de la Fuerza Aérea del Perú | Ley 31822 (2023-07-08) | **2023** |
| Jul 28 | Fiestas Patrias | DL 713 | always |
| Jul 29 | Fiestas Patrias | DL 713 | always |
| Aug 6 | Batalla de Junín | Ley 31530 (2022-07-26) | **2022** |
| Aug 30 | Santa Rosa de Lima | DL 713 | always |
| Oct 8 | Combate de Angamos | DL 713 | always |
| Nov 1 | Todos los Santos | DL 713 | always |
| Dec 8 | Inmaculada Concepción | DL 713 | always |
| Dec 9 | Batalla de Ayacucho | Ley 31381 (2021-12-31) | **2022** |
| Dec 25 | Navidad del Señor | DL 713 | always |

Because a law cannot apply before it exists, the database is year-aware:

| Year | Holidays | Why |
|---|---|---|
| ≤ 2021 | 12 | base DL 713 list |
| 2022 | 14 | + Batalla de Junín, Batalla de Ayacucho |
| 2023 | 15 | + Día de la Fuerza Aérea del Perú |
| ≥ 2024 | 16 | + Batalla de Arica y Día de la Bandera (law published 2023-06-15, after June 7) |

Verified against the official calendars of 2022, 2024, 2025 and 2026 (see
[Sources](#6-sources)); `tests/pe_official_calendar_test.cc` hard-codes those
calendars, including the weekdays, as golden data.

### API

| Call | Returns |
|---|---|
| `klend_ario::holidays::holidaysFor("PE", year)` | `std::optional<std::vector<Holiday>>` |
| `klend_ario::holidays::isHoliday("PE", date)` | `std::optional<bool>` |
| `klend_ario::holidays::holidayOn("PE", date)` | `std::optional<Holiday>` |
| `countries::pe::holidaysForYear(year)` | `std::vector<Holiday>` (direct, no registry) |
| `countries::pe::forEachHoliday(year, visit)` | visitor, no `std::vector` |
| `countries::pe::isHoliday(date)` / `holidayOn(date)` | direct queries |

The country code is matched case-insensitively and trimmed, so `"pe"` and
`" PE "` work.

## 3. Architecture

```text
CMakeLists.txt                         C++17 + Ninja, explicit source lists
cmake/TestHelpers.cmake                pe_holiday_add_test(...)
include/klend_ario/holidays/
    date.hh                            Date, Weekday — header-only, constexpr
    easter.hh                          Meeus/Jones/Butcher + Holy Week
    holiday.hh                         Holiday
    provider.hh                        HolidayProvider interface
    registry.hh                        RegistryError + global registry API
    countries/pe.hh                    Peru provider + direct helpers
    holidays.hh                        umbrella header
src/provider.cc                        derived holidaysForYear/isHoliday/holidayOn
src/registry.cc                        mutexed, process-global registry
src/countries/pe.cc                    Peru rules, year gating, citations
tests/                                 assert() + CTest suites
examples/peru.cc                       runnable example (target `peru`)
```

```cpp
class HolidayProvider {
  public:
    virtual ~HolidayProvider() = default;
    virtual std::string_view countryCode() const noexcept = 0;   // "PE"
    virtual std::string_view displayName() const noexcept;       // defaults to code
    virtual void forEachHoliday(
        int year, const std::function<void(const Holiday&)>& visit) const = 0;
    std::vector<Holiday> holidaysForYear(int year) const;        // derived
    bool isHoliday(const Date& date) const;                      // derived
    std::optional<Holiday> holidayOn(const Date& date) const;    // derived
};
```

Only `countryCode` + `forEachHoliday` must be written: the allocating helpers
are derived from the visitor, so a provider cannot disagree with itself.

The registry is a process-global `std::vector<const HolidayProvider*>` behind a
`std::mutex`, with lazy built-in registration. `registerProvider` **replaces**
an existing provider with the same code; a provider registered before the first
lookup always wins over the built-in (so consumers can override `PE`), and
built-ins never clobber it. Registration and lookup are thread-safe.

## 4. Adding another country (example: `CL`)

1. **Write the provider** — `include/klend_ario/holidays/countries/cl.hh` plus
   `src/countries/cl.cc`:

   ```cpp
   class Chile final : public HolidayProvider {
     public:
       std::string_view countryCode() const noexcept override { return "CL"; }
       std::string_view displayName() const noexcept override { return "Chile"; }
       void forEachHoliday(
           int year, const std::function<void(const Holiday&)>& visit) const override;
   };
   ```

   ```cpp
   void Chile::forEachHoliday(
       int year, const std::function<void(const Holiday&)>& visit) const {
       // Chile's legal basis is Ley 19.973 (feriados) and Ley 20.215 (Monday
       // shifting). Verify every date against the official source
       // (feriados.cl / Diario Oficial) before shipping.
       if (const auto date = Date::fromYmd(year, 1, 1)) {
           visit(Holiday(*date, "Año Nuevo"));
       }
       // For shifted holidays keep the statutory date in `date` and put the
       // real day off in `observed`:
       //   visit(Holiday(jun29, "San Pedro y San Pablo")
       //             .withObserved(nextMondayOrSame(jun29)));
   }
   ```

   `Date::addDays` and `Date::weekday()` are enough for Monday-shift rules
   (see `tests/custom_provider_test.cc` for a worked example).

2. **Register the source** in `CMakeLists.txt` under `pe_holiday_calc`
   (explicit list, no globs) and add a static provider to the built-in table
   in `src/registry.cc`.

3. **Tests** — copy `tests/pe_official_calendar_test.cc`, replace the golden
   calendars with the official `CL` ones, and add year-gating tests if the
   country's holidays changed over the years.

No changes to `Date`, `Holiday`, the interface or the registry are ever needed.

## 5. Portability and lifetime notes

* No OS headers, no JNI, no platform `#ifdef`s, no filesystem, no network, no
  logging. The library compiles unchanged for Linux and the Android NDK.
* `std::mutex` requires C++17 threads; link the library (CMake already adds
  `Threads::Threads`).
* **`Holiday::name` is a `std::string_view`.** Built-in names are string
  literals; a consumer that builds a dynamic name must keep the backing
  `std::string` alive for as long as the `Holiday` is used, or copy it.
* **Providers must outlive the registry.** `registerProvider` stores a pointer;
  use a static/global/provider with static storage duration.
* **The registry is process-global.** A consumer provider registered first wins
  over the built-in for the same code, and `init()` is idempotent.
* **Error policy.** `holidaysFor`, `isHoliday`, `holidayOn`, `providerFor` and
  `registerProvider` return `std::optional` and never throw. When consumed by
  `klend_ario_core`, adapt `std::optional` to `arc::Result` at the boundary;
  do not let exceptions cross the module boundary.
* **Output.** `Date` is `YYYY-MM-DD`; `Holiday::toString()` adds the name,
  `(observado el YYYY-MM-DD)` when shifted, and `[día no laborable]` when the
  entry is not a *feriado*.

## 6. Sources

All of the following were accessed on **2026-10-11**:

* gob.pe — official holiday platform: <https://www.gob.pe/feriados> and
  historical years: <https://www.gob.pe/feriados/historicos>
* Decreto Legislativo N.° 713 (original text, art. 6–9):
  <https://www.leyes.congreso.gob.pe/Documentos/DecretosLegislativos/00713.pdf>
* Consolidated DL 713 (arts. 6 and 7 as currently in force):
  <https://diariooficial.elperuano.pe/Normas/obtenerDocumento?idNorma=110007>
* Ley N.° 31788 (Jun 7): <https://busquedas.elperuano.pe/dispositivo/NL/2187453-1>
* Ley N.° 31822 (Jul 23): <https://lpderecho.pe/ley-31822-feriado-nacional-23-julio-dia-fuerza-aerea-peru>
* Ley N.° 31530 (Aug 6): <https://elperuano.pe/noticia/173461-atencion-declaran-el-6-de-agosto-feriado-en-conmemoracion-de-la-batalla-de-junin>
* Ley N.° 31381 (Dec 9): <https://lpderecho.pe/ley-31381-feriado-9-diciembre-batalla-ayacucho>
* El Peruano, "el domingo 7 de junio será feriado nacional":
  <https://elperuano.pe/noticia/295797-atencion-el-domingo-7-de-junio-sera-feriado-nacional-en-peru>
* El Peruano, history of the *traslado a los lunes* rule:
  <https://elperuano.pe/noticia/303063-feriados-decision-sobre-traslado-de-descansos-debe-garantizar-la-previsibilidad-del-calendario-laboral>

## 7. Assumptions and flagged uncertainties

1. **No Monday shifting for Peru.** DL 713 art. 7 was replaced by Ley N.° 26331
   (1994) with *"Los feriados establecidos en el artículo anterior se celebrarán
   en la fecha respectiva"*; only non-national/gremial holidays move to Monday.
   Hence `observed == std::nullopt` for every `PE` entry. Flagged because the
   *original* 1991 text of art. 7 did shift holidays, and some mirrors still
   show it.
2. **2027 reform is not implemented.** The Executive announced (Aug 2026) that
   holidays falling Tue–Fri would move to the nearest Monday from 2027, but as
   of 2026-10-07 Congress had **not** granted the faculties, so no such rule is
   in force. If it becomes law, only `src/countries/pe.cc` needs updating.
3. **Effective years.** Jun 7 ∈ 2024+, Jul 23 ∈ 2023+, Aug 6 and Dec 9 ∈ 2022+,
   derived from publication dates of Leyes 31788 / 31822 / 31530 / 31381 and
   confirmed against the official 2022 (14 holidays) and 2024 (16) calendars.
4. **June 7, 2023 was not a holiday** even though the law exists: it was
   published on 2023-06-15, after that date had passed (El Peruano:
   *"Por primera vez … el 07/06/2024"*).
5. ***Días no laborables* are excluded.** Example dates deliberately tested as
   *non*-holidays: 2022-01-03, 2022-05-02, 2023-10-09, 2024-12-30, 2024-12-31,
   2025-05-02, 2026-01-02, 2026-07-27, 2026-11-02. If your app needs them,
   model them with `Holiday::nonWorkingDay` or a custom provider; *día no
   laborable* ≠ *feriado* (different pay rules: no 100 % surcharge).
6. **Regional/local *feriados* and *feriados regionales compensables* are
   excluded** (e.g. Tacna, Huánuco, Loreto). The registry design allows adding
   scope later; the `Holiday` type currently has no region field.
7. **One-off non-working days are excluded** (election days, census days, and
   similar). The 2026-06-07 election coincided with a *feriado*, which changes
   nothing for this library.
8. **Easter range.** Western (Gregorian) Easter, computus documented for
   1583–4099. Outside that range the two movable holidays are skipped and the
   fixed ones are still returned.
9. **Some consolidation pages of DL 713 show an older art. 6** that lacks
   Jul 23 (Ley 31822 is listed in the amendment chain but the snippet omits the
   line). The date is nevertheless in force: the law PDF, the Andina/El Peruano
   coverage, and the official 2023–2026 calendars all include it.
10. **Not legal or payroll advice.** For payroll or billing, re-verify against
    the Diario Oficial *El Peruano* and the *decretos supremos* of the year in
    question.

## 8. Tests

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure
```

Tests are Debug-only: a Release configure builds the library and example but
no test targets. Seven suites, plain `assert()` binaries registered with CTest:

* `date_test` — leap years, invalid dates, weekday anchors, JDN round-trips,
  day arithmetic, ordering, formatting.
* `easter_test` — 39 reference Easters (2000–2035 plus 1943/2038/2285, incl. the
  earliest possible Mar 22 and latest possible Apr 25), plus a full 1583–4099
  sweep asserting Sundays and the Mar 22 – Apr 25 window.
* `holiday_test` — constructors, `observed` semantics, ordering, text output.
* `registry_test` — trait defaults, override/replace semantics, invalid codes,
  case-insensitive lookup, 8-thread concurrent registration, built-in
  protection.
* `custom_provider_test` — registering a demo `CL` provider, `observed`
  Monday-shifting, consumer override of the built-in `PE` provider (last).
* `pe_test` — golden 2022/2024/2025/2026 calendars with names and weekdays,
  counts, year gating, *día no laborable* negatives, and an exhaustive
  1–9999 invariant sweep.
* `pe_official_calendar_test` — registry-reachable `PE`, official 2025/2026
  calendars, *día no laborable* negatives, day-by-day sweep, and a 2024–2120
  stability check.

### Parity note

The port was verified against the Rust source and its hard-coded golden tests.
The executable Rust/C++ parity dump (and `cargo test`) could **not** be run
because the Rust toolchain is not installed in this environment; the exhaustive
1–9999 C++ invariant sweep in `pe_test` is the substitute. Do not claim a
byte-identical Rust/C++ dump was run.

## 9. License

MIT OR Apache-2.0.
