# PDF

## Name

PDF

## Purpose

Create, read, and manipulate PDF documents including text extraction, page rendering, and document assembly.

## Consumes

Rendering (for generation), Filesystem or Storage, Configuration

## Produces

PDF documents, extracted text, rendered page images

## Inputs

Source content (HTML, images, text), PDF file for reading, page operations (merge, split, rotate)

## Outputs

PDF bytes, extracted text, page images

## Dependencies

### Capability Dependencies

Rendering, Filesystem, Storage, Configuration

### External Dependencies

PDF libraries (PDFium, poppler, wkhtmltopdf)

## Consumers

Documentation, Export, OCR, Printing workflows

## Owner

`content-platform`

## Qualification

Generated PDFs open in standard readers; text extraction accuracy measured; password protection supported if documented

## Maturity

`defined` — catalog entry only; no implementation in this repository.

## Failure Modes

Corrupt PDF — fail with diagnostic; unsupported feature — reject with message; render failure — no partial PDF output

## Replacement Strategy

none

## Explicit Non-Goals

Interactive PDF forms (unless extended via ADR), digital signatures, general document editing, HTML rendering (see Rendering)
