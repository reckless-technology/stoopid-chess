# Setup, CI, releases, versions and matches

Moved here from `CLAUDE.md` (issue 51); `CLAUDE.md` keeps the commands and says when to read this.

## Setting up a machine

**Setting up a machine.** `tools/setup-dev.ps1` (Windows) and `tools/setup-dev.sh` (Linux, macOS) install what
building, testing and debugging need - the .NET SDK of `Directory.Build.props`' target framework (per-user, through
Microsoft's dotnet-install script into `%LOCALAPPDATA%\Microsoft\dotnet` or `~/.dotnet`, when no such SDK is on the
PATH), git, on Linux the libraries .NET and the GUI load - plus the git hooks and the recommended VS Code extensions,
checking each first, so they are safe to run again; `-Check` / `--check` only reports, `-NoPersist` / `--no-persist`
leaves the user's PATH and profile alone. `-Tuning` / `--tuning` adds fastchess and the reference pawnstar under
`~/tools` (the release binaries `tools/tuning-tools.txt` pins by version and SHA-256) and a first self-play baseline.
In VS Code they are the `setup environment`, `setup environment + tuning tools` and `check environment` tasks.

`.vscode/tasks.json` wraps the same commands and `.vscode/launch.json` debugs the GUI and the engine.

## CI and the release workflow

CI (`.github/workflows/ci.yml`) runs on GitHub-hosted runners (free for a public repository), each image pinned by
version - `ubuntu-24.04`, `macos-15` (Apple silicon), `windows-2025` - with setup-dotnet's default install on each
fresh machine; so does `release.yml`. CI runs the full test suite, perft 3 and bench on Linux, on
macOS and (suite only) on Windows, the line-coverage gate on Linux, and publishes self-contained engine + GUI binaries
for all three platforms as artifacts, kept 24 hours (`retention-days: 1`; the organization's artifact
storage is one shared quota); none is released. `release.yml` makes a release from a pushed `vMAJOR.MINOR` tag (or by
hand on `main`): built and tested from nothing on all three platforms, the GUI the download on each (up to 3.0.0
the Windows GUI was the since-removed Windows Forms one), its native libraries - libSkiaSharp and SDL3 - inside the
single file on Linux and Windows and beside the executable in the macOS app, the Windows engine and GUI
eSigner-signed (publishing runs only - each signing spends the allowance), the macOS engine and `Stoopid Chess.app` Developer
ID-signed and notarized, every file checked to report the version and each GUI started, published as
`vMAJOR.MINOR.BUILD`. No source archive is published - the source is the repository, to clone or fork, as in the
sibling engines (README, "Versions and releases"). `gh workflow run release.yml --ref
<branch> -f dry_run=true` proves a change to it without publishing or spending a Windows signing.

## Versioning

- **Versioning** follows the organization's rule (pawnstar, trebuchet, vst-plugins, ir-capture): the
  version is `MAJOR.MINOR.BUILD` from git alone - the nearest annotated `vMAJOR.MINOR` tag and the
  commits since it, stamped by Directory.Build.targets at build time; 0.0.0 with no such tag
  reachable. Nothing in the tree is edited to release: tag `main` `vMAJOR.MINOR` and push the tag,
  and the release workflow creates `vMAJOR.MINOR.BUILD` itself. CI checks out the full history and
  the tags so its builds carry the version. The GUI answers `--version` without starting SDL,
  and `--smoke` starts it, says when its main window opens and quits it ten seconds later with exit
  code 0: the release's check that the Windows GUI starts on a runner whose screen no one watches.


## Checking strength

Strength changes should be checked by self-play or a match against another engine with
   `fastchess`: `dotnet run tools/match.cs -- --opponent <uci engine>` (one file-based C# program for
   Windows, Linux and macOS) builds the engine and runs paired
   games from an openings file (the repo's `tools/openings-6ply.epd`, 200 six-ply positions;
   fastchess defaults to the build `tools/setup-dev.* --tuning` installs
   under `~/tools`, `%USERPROFILE%\tools` on Windows; both engines are deterministic, so openings are essential).
   `dotnet run tools/match.cs -- --baseline` plays the current build against a snapshot in
   `~/tools/stoopid-baseline` (`%USERPROFILE%\tools\stoopid-baseline`) (refresh it with
   `dotnet publish src/StoopidChess.Uci -c Release -o <that dir>` after each accepted change);
   its defaults are the standard test setting, 100 games at 12+0.12.
   **Which to use:** `tools/match.cs` for a quick local check while working (a few dozen games, your own machine,
   nothing to push). For a result worth judging, run the **Match** workflow (`.github/workflows/match.yml`) on
   GitHub-hosted runners: `gh workflow run match.yml -f games=400 -f chunks=10` (it also takes `candidate_ref`,
   `baseline_ref`, `time_control`, `depth` and `opponent=pawnstar`). It builds the candidate (default `main`) and
   either a baseline git ref (default the newest `vMAJOR.MINOR.PATCH` tag, replacing the `~/tools/stoopid-baseline`
   snapshot) or the Pawnstar release pinned in the workflow, plays the committed `tools/openings-6ply.epd` in
   parallel chunks, and pools the result (opening-corrected Elo with a 95 % bar) in the run's job summary. The play
   is done by the shared workflow in the Pawnstar repository (`docs/match-core.md` there), pinned to a commit. The
   openings are 200 positions, one per color-reversed pair, so a match is at most 400 games; there is no SPRT.
   Runners are 2 cores with a CPU model that varies, so strength is comparable within a run, not with a local one.
   What has been tried and what it measured, kept or not, is in [SEARCH.md](SEARCH.md) (search) and
   [EVALUATION.md](EVALUATION.md) (evaluation): add a line there for every change you judge. A 100-game result
   between about +15 and +25 is neither kept nor rejected: a second 100 games are played and the change is judged on the 200.
