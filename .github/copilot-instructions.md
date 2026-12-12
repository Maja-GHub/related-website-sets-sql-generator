# Copilot instructions

## Project context

The README describes an intended SQL query generator for Google Chrome Related Website Sets JSON data, with normalized relational data and sample queries. At present, the repository contains no implementation, input dataset, schema, SQL queries, or tooling beyond its README and these instructions.

## Architecture and validation

No build, test, or lint commands are configured. Do not claim that a schema, generator, or SQL dialect already exists. Before implementing SQL, ask for or derive from task-provided evidence the target dialect, source JSON shape, and expected normalized output. Validate using the specified database or SQL parser when one is established; there is no repository test command yet.

## Working guidance

- Inspect relevant repository files before making changes and keep documentation consistent with actual implementation.
- Make the smallest change that meets the task; avoid inventing data fields or compatibility requirements.
- Report validation that could not be performed because no database or tooling is configured.
- Keep changes explicit and do not add dependencies or unrelated files without need.
- Never expose credentials or other secrets. Ask when a missing requirement affects schema or query semantics.
