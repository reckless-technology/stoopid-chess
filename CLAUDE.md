# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Parent: claude-skills

This repository inherits its working practice from the private `reckless-technology/claude-skills` repository (cloned at
`~/work/claude-skills`; its `workspace/CLAUDE.md` is the cross-repo guide and its skills are linked into
`~/.claude/skills`). Load the `reckless-working-practice` skill before committing, formatting, testing or installing
anything here. This file holds only what is specific to this repository; where it differs from the parent, it wins
here. Skills that apply here: `reckless-working-practice`, `reckless-chess-engines` and `reckless-releases`.


## What this is

Stoopid Chess: a C# chess engine (`StoopidChess.Core` rules + `StoopidChess.Engine` search and UCI
protocol, wrapped by the `StoopidChess.Uci` console) and a GUI over the `StoopidChess.Play`
controller that plays against the built-in engine or any UCI engine: `StoopidChess.Desktop` (SkiaSharp in an SDL3
window, any OS). Its purpose is to be simple, clean and canonical enough that the source teaches chess programming;
strength is secondary. Engine matches and tournaments are Amphitheater's job, not this program's. .NET 10;
`Directory.Build.props` applies nullable, warnings-as-errors and the recommended analyzers to every project.
Read [README.md](README.md) first (it opens with a reading order), then
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the tour and how a click becomes a move,
[docs/BITBOARDS.md](docs/BITBOARDS.md) for the bitboard board and legal move generator, and
[docs/EVALUATION.md](docs/EVALUATION.md) for the evaluation baseline and the log of terms tried. The September 2026
reviews that shaped the restructuring are kept in [docs/history/](docs/history/); their names are out of date.


## Build / test / run

Set up a machine with `tools/setup-dev.ps1` (Windows) or `tools/setup-dev.sh` (Linux, macOS); `-Check` / `--check` only
reports. CI, the release workflow and versioning are in [docs/CI-RELEASES-MATCHES.md](docs/CI-RELEASES-MATCHES.md).

```bash
dotnet build StoopidChess.slnx -c Release                         # everything, on any OS
dotnet build src/StoopidChess.Uci -c Release                      # engine only
dotnet test StoopidChess.slnx -c Release                          # the whole xunit suite, a few seconds
dotnet test tests/StoopidChess.Tests -c Release                   # only the chess tests (Core, Engine, Uci), no graphics stack
dotnet test tests/StoopidChess.App.Tests -c Release               # only Play and the GUI
dotnet test StoopidChess.slnx -c Release --filter "FullyQualifiedName~SearchTests"          # one class
dotnet test StoopidChess.slnx -c Release --filter "Name=KeysAreMaintainedIncrementallyThroughRandomPlay"  # one test
dotnet test StoopidChess.slnx -c Debug                            # with the Debug.Assert checks in Position and Searcher on
dotnet test StoopidChess.slnx -c Release --settings tests/coverage.runsettings --collect "XPlat Code Coverage" --results-directory TestResults/coverage
dotnet run tools/coverage-gate.cs -- TestResults/coverage --uncovered   # per-assembly line coverage, fails under 90%
dotnet run --project src/StoopidChess.Uci -c Release -- bench 5   # deterministic node signature + nps (the test asserts depth 5; CI runs the default, 6)
dotnet run --project src/StoopidChess.Uci -c Release -- perft 3   # all 128 standard perft positions, depths up to 3M nodes
dotnet run --project src/StoopidChess.Desktop                     # the GUI (any OS); -- --smoke, -- --version
```

`.vscode/tasks.json` wraps the same commands and `.vscode/launch.json` debugs the GUI and the engine.

## The testing discipline

Same as the sibling engines pawnstar and trebuchet; the method that spans them (the gates in order, SPRT hypotheses,
pinning options, the harness traps) is the `reckless-chess-engines` skill. Every change must keep the tests green, and:

1. **Move generation is guarded by perft.** `tests/.../PerftTests.cs` runs every one of the 128
   standard positions (embedded as `src/StoopidChess.Core/Data/perft.epd`). Never weaken it. If a
   perft count changes, the move generator is wrong, not the reference. `MoveGenerationTests` also
   cross-checks the legal generator against a naive reference generator and pins the en passant,
   pin and double-check special cases; `AttacksTests` checks the magic tables (found by a seeded search at start-up) against ray walking
   and the `Bitboard` operations; `MoveListTests` covers the inline move list.
2. **The search is deterministic and has a signature.** `Bench.Run(5)` must equal
   `BenchTests.Depth5Signature` (42,533 nodes; depth 6 is 79,688). Any change to search
   ordering, pruning, evaluation, table size or Zobrist keys changes it. When the change is
   intended, run `stoopid-chess bench 5`, update the constant in `tests/.../BenchTests.cs` and the
   numbers in README.md, and say so in the commit message. Nondeterminism (e.g. time-based
   decisions inside a fixed-depth search) is a bug. Speed is compared at bench depth 9 or more with
   `DOTNET_TieredCompilation=0` (the reason is in the skill, "Harness and benchmark traps"). `EvaluatorRegressionTests` pins the static
   evaluation of eighteen positions, so a refactoring of the evaluator can prove it changed nothing.
3. **Make/unmake must be exact.** `PositionTests.KeysAreMaintainedIncrementallyThroughRandomPlay`
   recomputes the keys after every random move. Anything that touches `Position`'s state must keep the
   incremental keys, the bitboards, the square array and the history consistent;
   `Position.ComputeKeys()` and `Position.IsConsistent()` are the oracles.
4. **Line coverage of the product code stays at 90% or more**, gated in CI on Linux by
   `tools/coverage-gate.cs` (the one place the threshold lives; it also fails when a gated assembly is missing
   from the report). Gated: Core, Engine, Play, the Uci console and the Desktop GUI. Left out, in
   `tests/coverage.runsettings`: the test assembly, the GUI's SDL host (`src/StoopidChess.Desktop/Sdl/`: windows,
   event loop, presenting, file dialogs, clipboard, key codes) and the code generated into `obj/`. So no logic goes in the SDL host: it only calls SDL and the
   views. Every view is product code, tested without a window by drawing it to a bitmap and driving it with
   synthesized events (`ViewHarness`): a new widget, dialog or menu gets a test there (`WidgetTests`, `MenuTests`,
   `BoardViewTests`, `DialogTests`), and the main view's wiring is driven against `FakePlatform` and scripted engines
   (`MainViewTests`). The window's text is `GameText`.
   `GameController`'s failure paths are played against scripted fake engines (`ScriptedEngine`, through the
   internal `GameController.StartExternalEngine` and `UciEngineClient.Connect`).
5. **Check a strength change by a match against a baseline** with `fastchess`: `dotnet run tools/match.cs -- --baseline`
   for a quick local check (a few dozen games), the **Match** workflow (`gh workflow run match.yml -f games=400
   -f chunks=10`) for a result worth judging. Both engines are deterministic, so openings are essential; there is no
   SPRT. **Record every change you judge** as a line in [docs/SEARCH.md](docs/SEARCH.md) or
   [docs/EVALUATION.md](docs/EVALUATION.md). A 100-game result between about +15 and +25 is neither kept nor rejected:
   play a second 100 and judge the 200. How to run both, and their settings:
   [docs/CI-RELEASES-MATCHES.md](docs/CI-RELEASES-MATCHES.md), "Checking strength".

## Architecture rules

The tour is [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md); its "Invariants a change must not break" holds the long form
of these.

- **Dependencies point one way:** Core <- Engine <- Play <- Desktop (which also references Core directly), and
  Uci -> Engine.
- **No `int` squares or raw `ulong` sets in any public API**, Play and the GUI included; `Square` and `MoveList` are
  zero-cost value types, and the bench signature and nps prove it.
- **`Position` comes only from FEN** and changes only by make/unmake; every mutator must leave `Checkers` right.
- **`Sdl/` holds no logic**: it only calls SDL and the views, which is what keeps the views testable without a window.
- **`GameController` is single-threaded**, and a reply is always handled after a yield, never inside the call that
  started the search.
- **Regenerate the application icon** with `tools/make-icons.py` and commit what it writes when the SVG changes.

## Conventions

- .NET idioms: file-scoped namespaces, records for data, `ArgumentNullException.ThrowIfNull` on public entry points,
  `CancellationToken` last, nullable returns rather than `Try`/`out` pairs. No static mutable state.
- **Names follow Microsoft's "C# identifier naming rules and conventions"**, enforced as warnings in `.editorconfig`
  (IDE1006, which `dotnet format style` fails on): PascalCase for types, namespaces, methods, properties, events,
  constants and `static readonly` fields (including private ones); camelCase for locals and parameters; `_camelCase`
  for private and internal instance fields; `I` on interfaces, `T` on type parameters. The single `_` marks a field,
  not a type (2026-11-10). `_camelCase` also marks the rare mutable static; underscores appear nowhere else, except a
  declaration mirroring a native name (`SDLK_*`), which would be exempt in its own `.editorconfig` section (none is
  declared: the SDL3 bindings are a package). The shared naming rules are in
  `~/.claude/skills/reckless-working-practice/references/naming-and-formatting.md`.
- **Booleans** follow the shared rule; the exceptions here are the standard `TryX` pattern, `Contains`/`Matches` and
  the other collection-style predicates, framework-shaped members such as `MoveNext`, the view hierarchy's
  `OnPointerDown`/`OnKeyDown`/`OnWheel` handlers (their `bool` is "handled") and `UciSession.HandleCommand` (its
  `bool` is "keep running"). Review holds this; `.editorconfig` cannot.
- **Format with two tools**: `dotnet csharpier format .`, then `dotnet format style StoopidChess.slnx` (the pre-commit
  hook and CI's `format` job check both; enable the hook with `git config core.hooksPath .githooks`, and `dotnet tool
  restore` installs CSharpier). The C# is not column-aligned, which CSharpier cannot express. Detail, and the
  blame-ignore file: [docs/FORMATTING.md](docs/FORMATTING.md).
- Everything must build, test and run on Linux, macOS and Windows (CI enforces it): no Windows-only APIs outside an
  `OperatingSystem.IsWindows()` guard.
- **The evaluation stays hand-crafted.** No NNUE or other learned evaluation in this engine, ever; that is what pawnstar
  and trebuchet are for. Improve strength through hand-written terms, search and speed only.
- Commit messages describe the change and, for search or eval changes, the new bench signature.
- **Versions come from git alone**: tag `main` `vMAJOR.MINOR`, push the tag, and the release workflow does the rest;
  nothing in the tree is edited to release ([docs/CI-RELEASES-MATCHES.md](docs/CI-RELEASES-MATCHES.md), "Versioning").

## Before you...

| Before you... | Read |
|---|---|
| change the code's structure, Position, GameController or the GUI's layers | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), "Invariants a change must not break" |
| touch move generation or the bitboards | [docs/BITBOARDS.md](docs/BITBOARDS.md) |
| change the evaluation | [docs/EVALUATION.md](docs/EVALUATION.md) (and the log of terms tried) |
| change the search | [docs/SEARCH.md](docs/SEARCH.md) |
| run a match, an SPRT-style comparison or a bench | `~/.claude/skills/reckless-chess-engines/SKILL.md`, then "Checking strength" in [docs/CI-RELEASES-MATCHES.md](docs/CI-RELEASES-MATCHES.md) |
| change CI, `release.yml`, signing or the version | [docs/CI-RELEASES-MATCHES.md](docs/CI-RELEASES-MATCHES.md), and the `reckless-releases` skill |
| format, rename or add a hook | [docs/FORMATTING.md](docs/FORMATTING.md) |
| commit, or set up a machine | the `reckless-working-practice` skill |
