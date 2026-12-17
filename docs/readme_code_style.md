# Source Code Style

[Русский](readme_code_style.ru.md) · Authoritative agent specification: [agents/code_style.md](../agents/code_style.md)

## Automatic Formatting

`NaDash` shares the owner-approved **Uncrustify `0.83.0_f`** profile (`uncrustify.cfg`) with `NaWServer`, `NaBTools`, and `NaCBORUIforLVGL`. Do not apply a competing `clang-format` configuration.

From the repository root in PowerShell:

```powershell
.\uncrustify-check.cmd
.\uncrustify-apply.cmd
```

- `uncrustify-check.cmd` checks Git-tracked C/C++ files without modifying them (exit codes: `0` clean, `1` formatting diffs or processing errors, `2` setup/argument error).
- `uncrustify-apply.cmd` formats tracked C/C++ files in place without creating backups, MD5 files, or commits. Do not run apply unless source formatting was requested.
- Both locate `git.exe` and `uncrustify.exe` from `PATH` (no machine-specific paths) and exclude vendored components, generated `assets.hpp`, the archived `Example/` tree, and generated `src/ui/fonts/`.

## Summary of C++ Conventions

- **Indentation & braces:** Tab width 4 for indentation (spaces only for intra-line alignment). Opening braces on a new line; `public`/`private` aligned with class braces.
- **Spacing & declarations:** Pointer/reference symbols next to the identifier (`const Request &request`, `std::uint8_t *data`); no column-alignment padding spaces. No space after `if`/`for`/`while` or inside parentheses; spaces around operators and after `;` inside `for(...)`.
- **Control flow & functions:** Keep existing single-line `if` statements with a simple action; do not join multi-line `if` statements; leave one blank line between function/method definitions (`nl_after_func_body = 2`, `nl_after_func_body_class = 2`, `nl_after_func_body_one_liner = 2`); keep lines within 120 characters and split long calls one argument per line.

See [`agents/code_style.md`](../agents/code_style.md) for the authoritative canonical C++ examples (`MessageBuffer`) and edge-case notes. For non-C/C++ languages (JavaScript, HTML, CSS, C#), follow their local project conventions.
