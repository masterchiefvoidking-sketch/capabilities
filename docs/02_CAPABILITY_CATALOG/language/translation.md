# Translation

## Name

Translation

## Purpose

Convert text or speech content from one human language to another while preserving meaning.

## Consumes

Configuration, Parsing (for structured text), Speech Recognition (for spoken input, optional)

## Produces

Translated text or speech

## Inputs

Source text or audio, source language, target language, domain context (optional)

## Outputs

Translated content, confidence scores, detected source language

## Dependencies

### Capability Dependencies

Configuration, Parsing

### External Dependencies

Translation APIs (Google Translate, DeepL), NMT models

## Consumers

Documentation, Messaging, Email, Search

## Owner

`language-platform`

## Qualification

BLEU or equivalent benchmarks for primary language pairs; proper noun handling documented

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Unsupported language pair — reject; ambiguous source language — request clarification; API quota — fail with backoff

## Replacement Strategy

none

## Explicit Non-Goals

Natural language understanding, sentiment analysis, localization (currency/date formatting), speech synthesis (unless chained)
