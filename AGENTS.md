# Documentation project instructions

## About this project

- This is a documentation site built on [Mintlify](https://mintlify.com), published at https://powershell.kawax.biz/
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Before any Mintlify task, run `mint instructions` and follow the relevant topic

## What this site is

- Japanese-only documentation for people who write PowerShell on company Windows PCs
- The premise: readers mostly have Microsoft Copilot write their scripts. The site teaches them to read, check, and fix that generated code themselves
- Structure:
  - Root (`index`, `copilot/`, `compat`, `migration`): Copilot-first pages, plus compatibility and migration
  - `5.1/`: writing it yourself on Windows PowerShell 5.1 (preinstalled on Windows)
  - `7/`: writing it yourself on PowerShell 7
- Two themes run through everything:
  - Writing scripts that work on both 5.1 and 7
  - Migrating from 5.1 to 7 (5.1 is deprecated in practice; 7 adoption is growing)

## Content boundaries

- Assume a restricted company PC: possibly no admin rights, execution policy may be fixed by group policy, internal rules may limit software. Never recommend weakening security settings (for example `Set-ExecutionPolicy Unrestricted`) or downloading and executing remote code (`Invoke-Expression`, `irm ... | iex`)
- Code examples must work on both 5.1 and 7 unless the page is explicitly about version-specific features. When an example is 7-only, say so and show the compatible form
- Japanese text handling is a first-class topic: script files with Japanese must be saved as UTF-8 with BOM for 5.1; output file encodings differ between versions and must be explicit
- Do not document PowerShell internals or advanced .NET topics unless they serve the read-and-fix goal
- Path convention: assume the script and its target files live together in a VS Code project folder. Examples use relative paths or paths built from `$PSScriptRoot`; `$HOME` is used rarely, only when the home folder itself is meant (never `C:\Users\<name>`). Full paths appear only for locations outside the project, such as Box shared files

## Style preferences

- Write in Japanese. Keep sentences concise, one idea per sentence
- Address the reader directly and practically; assume they can copy-paste but may not know programming terms. Explain terms on first use
- Bold for UI elements, code formatting for commands, paths, and file names
- Prefer concrete examples with realistic paths over abstract placeholders
