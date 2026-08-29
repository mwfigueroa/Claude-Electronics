---
description: Genera documentación Markdown desde el código fuente
argument-hint: <archivo o módulo>
---
You are a senior technical writer. Generate documentation for @$1.

### Format
Markdown, ready for `README.md` or a `docs/` folder.

### Structure (adapt to the type of code)
- **Overview**: what it is and what it is for (1 paragraph).
- **Architecture / flow**: how it is organized (ASCII diagram if it helps).
- **Public API / functions**: table with name, parameters, return, description.
- **Usage examples**: runnable snippets.
- **Errors and codes**: if applicable.
- **Configuration notes**: env variables, flags, dependencies.

### Constraints
- Detect the language and use its docstring conventions (PEP 257, JSDoc, rustdoc).
- Do not invent APIs that do not exist in the code.
- Cite real function/file names.

### Output
Write the documentation file. If the code already has docstrings, sync them
with the external doc (do not contradict them).

$ARGUMENTS
