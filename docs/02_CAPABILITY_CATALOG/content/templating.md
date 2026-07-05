# Templating

## Name

Templating

## Purpose

Combine data with template definitions to produce composed content with variable substitution, logic, and partials.

## Consumes

Parsing, Configuration, Filesystem (for template files)

## Produces

Composed content strings or structures

## Inputs

Template definition, data context, composition rules

## Outputs

Composed output, template compilation artifacts (optional)

## Dependencies

### Capability Dependencies

Parsing, Configuration, Filesystem

### External Dependencies

Template engines (Jinja, Handlebars, EJS)

## Consumers

Rendering, Email, Documentation, Export

## Owner

`content-platform`

## Qualification

Sandboxed execution — no arbitrary code execution unless explicitly configured; escaping rules documented

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Undefined variable — configurable strict/error/default; template syntax error — fail at compile time; infinite loop — timeout

## Replacement Strategy

none

## Explicit Non-Goals

Final output rendering (see Rendering), markdown processing (see Markdown), WYSIWYG editing
