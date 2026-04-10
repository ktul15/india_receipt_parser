# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Dart/Flutter package ecosystem for parsing Indian receipts, GST invoices, and bills. It fills a gap in pub.dev where existing receipt parsers target Western formats. The project is specified in `PROJECT_BRIEF.md` and implementation follows 6 weekly phases.

## Packages

Two packages live in this repo:

- **`india_receipt_parser/`** — Pure Dart core parser (zero native deps, platform-agnostic). 80% of engineering effort.
- **`india_receipt_scanner/`** — Flutter wrapper that glues the core parser to `google_mlkit_text_recognition`.

## Common Commands

Run these from within each package directory:

```bash
dart pub get                          # Install dependencies
dart format .                         # Format all Dart files
dart analyze                          # Static analysis (strict lints required)
dart test                             # Run all tests
dart test test/patterns/gstin_test.dart  # Run a single test file
flutter test                          # For the scanner package
```

## Architecture

### Data Flow

```
Image (File/Uint8List/CameraImage)
  → [india_receipt_scanner] ML Kit OCR + image preprocessing
  → OcrInput (rawText + List<OcrTextBlock> with coordinates)
  → [india_receipt_parser] 6-stage pipeline
  → ParsedDocument
```

### Core Parser Pipeline (`india_receipt_parser`)

The pipeline runs in this order:

1. **Text Normalizer** — fixes OCR mistakes (₹ misread as `?`/`7`/`¥`, O/0 confusion, Indian number formats like `1,00,000`)
2. **Text Block Reconstructor** — groups `OcrTextBlock`s by Y-coordinate proximity (15–20px tolerance) into `LogicalRow` lists; this is the hardest module and where accuracy is won or lost
3. **Document Type Detector** — classifies as `retail_receipt`, `gst_invoice`, or `unknown` using heuristics (GSTIN presence, HSN codes, CGST/SGST lines)
4. **Document-Specific Parser** — `RetailReceiptParser` or `GstInvoiceParser`, both implementing `DocumentParser` interface (plugin architecture for adding new types later)
5. **Confidence Scorer** — per-field confidence, cross-validates totals against line items

### Key Interfaces

```dart
// Plugin interface — all new document types implement this
abstract class DocumentParser {
  DocumentType get type;
  bool canParse(OcrInput input);
  ParsedDocument parse(OcrInput input);
}

// Public entry point
final parser = IndiaReceiptParser();
final result = parser.parse(ocrInput);
final result = parser.parseAs(ocrInput, DocumentType.gstInvoice);

// Flutter wrapper entry point
final scanner = IndiaReceiptScanner();
final result = await scanner.scanFromImage(imageFile);
```

### Output Shape

`ParsedDocument` has nullable fields (not every document has every field): `vendor` (name, GSTIN, address, phone, email), `items` (List<LineItem> with HSN codes, GST rates), `tax` (CGST/SGST/IGST/cess breakdown), `subtotal`, `total`, `payment` (method, UPI ID, transaction ID), `date`, `invoiceNumber`, `confidence` (0.0–1.0).

## Indian-Specific Patterns

The `src/patterns/` module handles:
- **GSTIN**: 15-char with checksum (state code + PAN + entity + Z + check digit)
- **Currency**: `₹`, `Rs.`, `INR`, `/-` suffix; Indian lakh/crore grouping (`1,00,000`)
- **Dates**: `DD/MM/YYYY`, `DD-MM-YYYY`, `DD.MM.YYYY`, `DD Mon YYYY`
- **UPI IDs**: `name@bank` format and 12-digit numeric transaction refs
- **HSN codes**: 4–8 digit product classification codes

## Testing

- **Pattern matchers**: 90%+ coverage with positive and negative cases
- **Parsers**: fixture-based tests in `test/fixtures/` (JSON files of ML Kit OCR output → expected `ParsedDocument`)
- **Text reconstructor**: golden tests with real receipt coordinate data
- **Real-world corpus**: 30–50 actual Indian receipts across kirana, restaurant, medical, fuel, GST invoice, utility bill formats

## Code Quality

- `dart analyze` must pass with `package:lints/recommended.yaml` or stricter
- All public APIs require documentation comments
- Use `@immutable`/`@sealed` where appropriate
- No `print` in library code — use a logger abstraction
- Typed exceptions: `ParseException`, `UnsupportedDocumentException`
- Core package must score 130+ pub points

## Development Phases

1. Foundation: data models + pattern matchers with tests
2. Text block reconstructor (with 5–10 real receipt fixtures)
3. Retail receipt parser (target 85%+ accuracy on total/vendor/date)
4. GST invoice parser (GSTIN extraction, HSN codes, tax breakdowns)
5. Flutter wrapper (`mlkit_adapter.dart`, image preprocessing, example app)
6. Documentation and pub.dev publishing

Pause for review after each phase before proceeding.
