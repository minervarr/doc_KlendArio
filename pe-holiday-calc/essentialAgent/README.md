# essentialAgent — everything an agent needs

> Point an agent at this folder and it has the whole picture: what this
> repository is, why it exists, the rules, the C++ port plan, and how it is
> proven. **Start here.**

This folder is the single source of truth for anyone — human or AI — working on
**pe-holiday-calc**. None of it ships to a user. It is the operating manual.

## Read in this order

| # | File | What it answers |
|---|------|-----------------|
| 1 | [`MEMORY.md`](MEMORY.md) | What is this? Why does it exist? What is already decided? |
| 2 | [`AGENTS.md`](AGENTS.md) | The rules: invariants, conventions, commands, definition of done. |
| 3 | [`PLAN.md`](PLAN.md) | Phases, the exact port manifest, the Rust→C++ API mapping, and the parity gate. |
| 4 | [`TESTING.md`](TESTING.md) | How tests are written, registered, and run. |
| 5 | [`skills/pe-holiday-calc/SKILL.md`](skills/pe-holiday-calc/SKILL.md) | The repeatable build/test/port workflow. |

## Current status

The C++17 port is complete: **7 Debug CTest suites pass** with GCC and Clang,
the example matches the Rust reference output, and the Rust crate has been
removed. The executable Rust/C++ 1–9999 dump could not be run because the Rust
toolchain is not installed; the exhaustive C++ invariant sweep in `pe_test` is
the substitute (see [`PLAN.md`](PLAN.md) Phase 2.3). **Phase 4 is in progress:**
the local Klend-ario integration and its parent-side `holidays_test` pass; the
submodule pin and NDK build remain open.

## Reference material

When this repository is checked out inside Klend-ario at
`libs/firstparty/pe-holiday-calc`, these paths are available. Read them freely;
**do not modify them** — they belong to the parent repo and sibling libraries.

| Path | What to take from it |
|---|---|
| `../../../essentialAgent/` | The parent workspace manual: C++17, CMake+Ninja, assert tests, namespace and git rules. |
| `../../../core/src/event.cc` | Howard Hinnant civil-date arithmetic and the house style for pure calendar code. |
| `../../../cmake/TestHelpers.cmake` | The `assert()` + CTest helper this repo mirrors as `pe_holiday_add_test`. |
| `../include/klend_ario/holidays/` | The public value types, provider/registry interfaces, and Peru header. |
| `../src/` | Provider/registry implementations and the Peru rule table with citations. |
| `../tests/` | The assert/CTest suites, including the golden official calendars. |
| `../README.md` | Legal sources, official calendars, API, and assumptions. |

If this repo is cloned standalone, the parent paths above do not exist. The
local rules in this folder are self-contained; the parent manual is only extra
context.

## How this folder is wired into OpenCode

- [`../AGENTS.md`](../AGENTS.md) is loaded automatically from this directory and
  points here.
- [`../opencode.jsonc`](../opencode.jsonc) lists this folder's files under
  `instructions`, so they load every session, and registers
  `essentialAgent/skills` as a skill source.
- The workflow skill is reachable by typing `@pe-holiday-calc`.
- **Start the next session in this repository's root**, not in the parent, so
  the local `AGENTS.md` and `opencode.jsonc` apply.

## Rule for maintainers

When a decision is made, or an invariant is discovered the hard way, **write it
here in the same change**. These files *are* the memory. A decision that is not
written down will be made again — differently.
