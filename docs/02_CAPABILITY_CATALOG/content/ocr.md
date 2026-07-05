# OCR

## Name

OCR

## Purpose

Extract machine-readable text from images or scanned documents containing visual text.

## Consumes

Image Processing (for preprocessing), Configuration

## Produces

Extracted text, bounding boxes, confidence scores

## Inputs

Image containing text, language hints, output format (plain text, hOCR, ALTO)

## Outputs

Recognized text, per-word/line bounding boxes, confidence scores

## Dependencies

### Capability Dependencies

Image Processing, Configuration

### External Dependencies

OCR engines (Tesseract, Google Vision, Azure OCR)

## Consumers

Import, Indexing, PDF, Search

## Owner

`media-platform`

## Qualification

Accuracy benchmarks for documented document types and languages; confidence thresholds documented

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

No text detected — return empty with low confidence; unsupported language — reject; poor image quality — warn with degraded results

## Replacement Strategy

none

## Explicit Non-Goals

Handwriting recognition (unless extended via ADR), document layout analysis, image generation, PDF creation
