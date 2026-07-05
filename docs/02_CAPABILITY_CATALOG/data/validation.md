# Validation

## Name

Validation

## Purpose

Check data against defined schemas, rules, or constraints and report compliance or violations.

## Consumes

Configuration (schema definitions), Parsing (for structured data)

## Produces

Validation results, error reports

## Inputs

Data to validate, schema or rule set, validation mode (strict/lenient)

## Outputs

Pass/fail result, list of violations with locations and messages

## Dependencies

### Capability Dependencies

Configuration, Parsing

### External Dependencies

Schema languages (JSON Schema, XSD, Protobuf)

## Consumers

Import, Export, Configuration, Verification, Testing

## Owner

`platform-data`

## Qualification

All documented constraints enforced; error messages actionable; performance acceptable for documented data sizes

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Schema not found — fail-closed; unparseable data — report as validation failure; timeout — abort with partial results

## Replacement Strategy

none

## Explicit Non-Goals

Data transformation, data cleaning/repair, business rule execution, authorization checks
