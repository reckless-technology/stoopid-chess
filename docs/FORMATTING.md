# Formatting

Moved from `CLAUDE.md` (issue 51).

**Formatting is two tools with separate jobs.** CSharpier (pinned in `.config/dotnet-tools.json`, configured by
  `.csharpierrc.json`: `printWidth` 120, the C++ repositories' ColumnLimit, 4-space indent, LF) owns the layout of
  every `.cs` file: run `dotnet csharpier format .`. `dotnet format` keeps the style and analyzer rules (usings,
  `var`, braces on every block, the naming rules above) and never the whitespace: run
  `dotnet format style StoopidChess.slnx`, and fix by hand what it cannot (it cannot rename). The pre-commit hook
  in `.githooks/pre-commit` and CI's `format` job run `dotnet csharpier check .` and
  `dotnet format style StoopidChess.slnx --verify-no-changes`; enable the hook once per clone with
  `git config core.hooksPath .githooks`, and `dotnet tool restore` (or `tools/setup-dev.*`) installs CSharpier.
  VS Code formats C# files on save with the CSharpier extension (`.vscode/settings.json`).
  The house C++ style (`.clang-format`: Microsoft base, braces on their own lines, braces on every statement, a blank
  line between definitions, 120 columns) is matched where C# allows: Allman braces and `csharp_prefer_braces` (a
  warning) from `.editorconfig`, the blank lines and 120 columns from CSharpier. **Not expressible:** column
  alignment of consecutive assignments, declarations, operands and trailing comments (`AlignConsecutive*`,
  `AlignOperands`, `AlignTrailingComments`): CSharpier has no such option and rewrites any alignment by hand, so the
  C# is not aligned. CSharpier's own style (its wrapping of long chains and argument lists) is not configurable
  either, and is the one place the C# differs from clang-format's.

**The reformat and rename commit is listed in `.git-blame-ignore-revs`**: `git config blame.ignoreRevsFile
  .git-blame-ignore-revs` makes `git blame` skip it (GitHub does so already).
