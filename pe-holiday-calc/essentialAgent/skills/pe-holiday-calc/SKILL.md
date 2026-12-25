---
name: pe-holiday-calc
description: Maintain the Peru public-holidays C++17 library — build/test with CMake+Ninja, preserve the legal data, and keep the assert/CTest suites green.
---

# pe-holiday-calc workflow

Use this when asked to change code in the **pe-holiday-calc** repository. The
rules live in `essentialAgent/AGENTS.md`; this is the step-by-step procedure.

## Before touching code

1. Read `essentialAgent/MEMORY.md` (what/why/decisions) and
   `essentialAgent/AGENTS.md` (invariants).
2. Check `essentialAgent/PLAN.md` for the current phase. Phases 1–3 are done;
   Phase 4 (Klend-ario integration) is opt-in and needs an explicit request.
3. There is **no Rust tree**. It was removed after every golden test was
   ported. Do not resurrect Rust or add a `Cargo.toml`.

## Build & test loop

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
ninja -C build
ctest --test-dir build --output-on-failure
./build/peru
```

Tests are plain `assert()` binaries registered with CTest
(`essentialAgent/TESTING.md`). Tests are Debug-only.

## Making a change (inside-out)

1. **Value type** — extend a header in `include/klend_ario/holidays/`. Keep it
   header-only and `constexpr` where a date must live in a static table.
2. **Provider/registry** — only if the slice needs it. Query APIs return
   `std::optional`; they never throw. `Date::create`/`addDays` throw only on
   invalid programmer input.
3. **Country rules** — add the rule table in `src/countries/<cc>.cc`, with the
   legal citation beside it.
4. **Test first** — add `tests/<name>_test.cc` with `#undef NDEBUG` and plain
   `assert()`. Register it with `pe_holiday_add_test(...)` in `CMakeLists.txt`.
   Use `pe_holiday_headers` for header-only suites, `pe_holiday_calc` for the
   library.
5. **Prove it** — `ninja -C build && ctest --test-dir build
   --output-on-failure` must be green with no warnings.
6. **Record** — update `essentialAgent/MEMORY.md` or the `PLAN.md` status log
   when you make a decision or find a gotcha.
7. **Do not resurrect Rust** — the reference is gone; its golden tests are now
   C++ tests.

## Parity note (historical)

> The Rust toolchain was absent (`cargo` / `rustc` not installed), so the
> executable Rust example and the 1–9999 dump were never produced here. Every
> golden assertion was ported, and `tests/pe_test.cc` sweeps years 1–9999 for
> counts, law gating, Easter presence, ordering and feriado invariants. Do not
> claim a Rust/C++ diff was run. Do not install Rust without an explicit
> request.

## Guardrails

- Standard library only; no third-party dependency.
- No OS headers, no JNI, no platform `#ifdef`s, no filesystem, no network.
- No `<ctime>` or timezone database for date math.
- `Holiday::name` is `std::string_view`; keep the backing storage alive.
- Registry providers must be static/global and outlive the registry.
- The registry is process-global: the `PE` override test runs last.
- Do not change legal data without a cited, in-force source.
- Commit only when asked; this repo has no `./git_wrapper`.
