# Project Brief: India Receipt Parser

## Project overview

Build an open-source Dart/Flutter package ecosystem that extracts structured data from Indian receipts, GST invoices, and bills. The core value is India-specific parsing: recognizing GSTIN formats, CGST/SGST/IGST breakdowns, UPI payment details, Hindi-English mixed text, and the dozens of thermal receipt formats used across Indian POS systems.

The project addresses a real gap on pub.dev. Existing packages like `receipt_recognition` and `receipt_reader` focus on Western supermarket receipts (English/German) and don't handle Indian document structures. Commercial SDKs exist but are expensive and closed-source.

## Architecture

The project uses a hybrid three-layer architecture:

**Layer 1 — Pure Dart core parser (`india_receipt_parser`)**

A platform-agnostic Dart package with zero native dependencies. It accepts raw OCR text (with optional coordinate/bounding box data) and returns structured Dart objects. Because it's pure Dart, it runs on mobile, web, server, desktop, and CLI. This is where 80% of the engineering effort lives.

**Layer 2 — Flutter convenience wrapper (`india_receipt_scanner`)**

A Flutter package that depends on the core parser plus `google_mlkit_text_recognition`. It handles image input (from camera or gallery), runs OCR, passes the result to the core parser, and returns the final structured data. This is the "batteries included" experience for Flutter developers.

**Layer 3 — Optional REST API (future, not part of initial build)**

A Dart Frog or Shelf server that wraps the core parser with Tesseract or PaddleOCR for non-Flutter clients. This is not in scope for the initial build but the architecture should not preclude it.

## Scope for initial build (MVP)

The MVP should focus on two document types:

1. **Retail receipts** — thermal printed receipts from kirana stores, supermarkets, medical shops, restaurants
2. **GST tax invoices** — formal invoices with GSTIN, HSN codes, and tax breakdowns

Later versions will add utility bills, bank statements, and other document types, but the architecture should make adding new document types straightforward through a pluggable parser system.

## Core parser package requirements (`india_receipt_parser`)

### Input

The core parser accepts OCR output in a structured format, not raw images. Define a platform-independent data structure like this:

```dart
class OcrInput {
  final String rawText;
  final List<OcrTextBlock> blocks;
}

class OcrTextBlock {
  final String text;
  final BoundingBox boundingBox; // x, y, width, height
  final List<OcrTextLine> lines;
  final double? confidence;
}
```

This structure should be compatible with what Google ML Kit returns but abstracted so that Tesseract output or any other OCR source can be mapped into it.

### Output

The parser should return a `ParsedDocument` object with strongly typed fields. Design it with nullable fields since not every document has every field:

```dart
class ParsedDocument {
  final DocumentType type;
  final VendorInfo? vendor;
  final List<LineItem> items;
  final TaxBreakdown? tax;
  final double? subtotal;
  final double? total;
  final PaymentInfo? payment;
  final DateTime? date;
  final String? invoiceNumber;
  final String rawText;
  final double confidence; // 0.0 to 1.0
  final Map<String, dynamic> metadata;
}

class VendorInfo {
  final String? name;
  final String? gstin;
  final String? address;
  final String? phone;
  final String? email;
}

class LineItem {
  final String name;
  final double? quantity;
  final String? unit;
  final double? rate;
  final double amount;
  final String? hsnCode;
  final double? gstRate;
}

class TaxBreakdown {
  final double? cgst;
  final double? sgst;
  final double? igst;
  final double? cess;
  final double totalTax;
}

class PaymentInfo {
  final PaymentMethod? method; // cash, upi, card, wallet, cheque
  final String? transactionId;
  final String? upiId;
}
```

### Core modules to implement

The core parser should be organized into these modules:

**1. Text block reconstructor**

This is the hardest technical problem. ML Kit returns text blocks with coordinates — for example, "Toor Dal 1kg" at position (10, 240) and "185.00" at position (280, 242). The reconstructor needs to figure out these belong on the same logical row by comparing Y-coordinates within a tolerance threshold, then pair them as item + price.

Start with a simple Y-coordinate bucketing algorithm: group text blocks whose Y-centers are within 15-20 pixels (configurable based on document height), sort each group by X-coordinate, and expose a `List<LogicalRow>` abstraction. This is where accuracy is made or lost, so make this module well-tested and easy to iterate on.

**2. Text normalizer**

Cleans up common OCR mistakes in Indian receipts:
- `₹` misread as `?`, `7`, or `¥`
- `O` confused with `0` in amounts
- `l` confused with `1`
- Extra whitespace and line break artifacts
- Handling bilingual text where Hindi characters may be garbled
- Standardizing number formats (Indian uses `1,00,000` not `100,000`)

**3. Pattern matchers (pure regex utilities)**

Reusable validators and extractors for Indian-specific patterns:
- GSTIN validation with checksum (15 characters, state code + PAN + entity + Z + check digit)
- PAN validation with format rules
- Indian phone numbers (with and without +91)
- Indian currency amounts with support for `₹`, `Rs.`, `INR`, `/-` suffix
- UPI transaction IDs (12-digit numeric, or UPI reference formats)
- HSN code extraction (4-8 digit codes)
- Indian date formats (DD/MM/YYYY, DD-MM-YYYY, DD.MM.YYYY, DD Mon YYYY)

**4. Document type detector**

Before parsing, classify whether the document is a retail receipt, GST invoice, or unknown. Use heuristics like presence of GSTIN, HSN codes, formal invoice number patterns, CGST/SGST line items, etc. Returns a confidence score per type.

**5. Document-specific parsers**

Each document type gets its own parser class implementing a common interface:

```dart
abstract class DocumentParser {
  DocumentType get type;
  bool canParse(OcrInput input);
  ParsedDocument parse(OcrInput input);
}

class RetailReceiptParser implements DocumentParser { ... }
class GstInvoiceParser implements DocumentParser { ... }
```

This plugin architecture makes it trivial to add new document types later without touching existing parsers.

**6. Confidence scorer**

For each extracted field, assign a confidence score based on pattern match strength, OCR confidence from the input, and cross-validation (e.g., do the line item totals add up to the stated total? If yes, boost confidence).

### Public API

The main entry point should be clean and simple:

```dart
final parser = IndiaReceiptParser();
final result = parser.parse(ocrInput);

// Or for a specific document type
final result = parser.parseAs(ocrInput, DocumentType.gstInvoice);
```

### Dependencies

The core package should have minimal dependencies. Acceptable: `meta` for annotations, `equatable` for value equality, and a pure Dart decimal library if needed for precise currency calculations. Avoid any dependency that ties this to a specific platform.

## Flutter wrapper package requirements (`india_receipt_scanner`)

### What it does

This package glues the core parser to Google ML Kit and provides the one-line experience Flutter developers want:

```dart
final scanner = IndiaReceiptScanner();
final result = await scanner.scanFromImage(imageFile);
// result is a ParsedDocument from the core parser
```

It should also support scanning from camera input and from raw bytes.

### Key behaviors

The wrapper should:

1. Accept `File`, `Uint8List`, or `CameraImage` as input
2. Apply basic image preprocessing (grayscale conversion, contrast adjustment) to improve OCR accuracy — use the `image` package for this
3. Initialize ML Kit's `TextRecognizer` with appropriate script support (Latin for English/numbers, Devanagari for Hindi text — try both and use whichever gives higher confidence)
4. Convert ML Kit's output into the core parser's `OcrInput` format
5. Pass the structured input to the core parser
6. Return the `ParsedDocument` to the caller

### Dependencies

- `india_receipt_parser` (the core, as a path or pub dependency during development)
- `google_mlkit_text_recognition` for OCR
- `image` for preprocessing
- `camera` and `image_picker` as optional dev dependencies in examples

### Example app

Include a fully working example app in `/example` that:
- Lets the user pick an image from camera or gallery
- Shows the raw OCR text in one tab
- Shows the parsed structured result in another tab (vendor, items, tax, total)
- Has a debug view showing confidence scores for each field
- Includes sample receipt images in `/example/assets/samples/` for quick testing

## Testing strategy

Testing is critical for this project because accuracy is the entire value proposition. The test suite should include:

**Unit tests** for each pattern matcher (GSTIN validator, currency parser, date parser, etc.) with both positive and negative cases. Target 90%+ coverage on the pattern matchers since they're pure functions.

**Integration tests** for each document parser using fixture data. Create a `/test/fixtures/` directory with sample OCR outputs (as JSON files representing what ML Kit would return) paired with expected `ParsedDocument` outputs. This lets you test parsing logic without needing actual images.

**Golden tests** for the text block reconstructor. Record the coordinates and text from real receipts and verify the reconstructor produces the expected logical row groupings.

**Real-world test corpus** — collect 30-50 real Indian receipts (photograph them yourself or ask friends) spanning different formats: kirana shop, medical shop, restaurant, fuel station, GST invoice from a vendor, electricity bill, etc. Run the parser against these and track accuracy per field over time. This is your ground truth.

## Folder structure

```
india_receipt_parser/                      # Pure Dart package
├── lib/
│   ├── india_receipt_parser.dart          # Main barrel file
│   └── src/
│       ├── models/
│       │   ├── ocr_input.dart
│       │   ├── parsed_document.dart
│       │   ├── vendor_info.dart
│       │   ├── line_item.dart
│       │   ├── tax_breakdown.dart
│       │   └── payment_info.dart
│       ├── patterns/
│       │   ├── gstin_validator.dart
│       │   ├── pan_validator.dart
│       │   ├── currency_parser.dart
│       │   ├── date_parser.dart
│       │   ├── phone_parser.dart
│       │   ├── upi_parser.dart
│       │   └── hsn_extractor.dart
│       ├── reconstruction/
│       │   ├── text_block_reconstructor.dart
│       │   └── logical_row.dart
│       ├── normalization/
│       │   └── text_normalizer.dart
│       ├── detection/
│       │   └── document_type_detector.dart
│       ├── parsers/
│       │   ├── document_parser.dart       # abstract interface
│       │   ├── retail_receipt_parser.dart
│       │   └── gst_invoice_parser.dart
│       ├── scoring/
│       │   └── confidence_scorer.dart
│       └── india_receipt_parser_impl.dart
├── test/
│   ├── fixtures/
│   │   ├── retail_receipt_1.json
│   │   └── gst_invoice_1.json
│   ├── patterns/
│   ├── parsers/
│   └── integration/
├── example/
├── CHANGELOG.md
├── LICENSE                                 # MIT
├── README.md
└── pubspec.yaml

india_receipt_scanner/                      # Flutter wrapper package
├── lib/
│   ├── india_receipt_scanner.dart
│   └── src/
│       ├── scanner.dart
│       ├── image_preprocessor.dart
│       └── mlkit_adapter.dart              # converts ML Kit → OcrInput
├── example/
│   ├── lib/
│   │   └── main.dart                       # demo app
│   └── assets/
│       └── samples/                        # sample receipt images
└── pubspec.yaml
```

## Development phases

**Phase 1 — Foundation (week 1)**
Set up both packages, define all data models, implement the pattern matchers (GSTIN, currency, dates, etc.) with comprehensive tests. No parsing logic yet, just the building blocks.

**Phase 2 — Text reconstruction (week 2)**
Build the text block reconstructor with test fixtures from 5-10 real receipt OCR outputs. This is the foundation everything else depends on.

**Phase 3 — Retail receipt parser (weeks 3-4)**
Implement the retail receipt parser, test against 15-20 real kirana/restaurant receipts. Iterate until accuracy on key fields (total, vendor, date) is above 85%.

**Phase 4 — GST invoice parser (weeks 5-6)**
Implement the GST invoice parser with focus on GSTIN extraction, HSN codes, and tax breakdowns. Test against 10-15 real invoices.

**Phase 5 — Flutter wrapper and example app (week 7)**
Build the ML Kit adapter, image preprocessing, and the example app that showcases everything.

**Phase 6 — Documentation and publishing (week 8)**
Write README files with clear examples, API documentation, CHANGELOG, and publish both packages to pub.dev.

## Quality requirements

The project should follow Dart best practices:

- Use `dart format` and `dart analyze` with strict lints enabled (use `package:lints/recommended.yaml` or stricter)
- All public APIs must have documentation comments
- Use `@immutable` and `@sealed` annotations where appropriate
- Target null safety throughout
- No `print` statements in library code — use a logger abstraction if needed
- Error handling through typed exceptions (`ParseException`, `UnsupportedDocumentException`, etc.) rather than generic `Exception`
- The core package should score 130+ pub points on pub.dev scoring

## License and repository

Use MIT license for both packages. Create two separate Git repositories or a monorepo with both packages — Claude Code can recommend which approach fits better.

## What Claude Code should do first

When starting the project, Claude Code should:

1. Set up the monorepo or two-repo structure
2. Initialize both packages with proper `pubspec.yaml` files and analysis options
3. Create the folder structure as specified
4. Implement the data models in the core package first, with tests
5. Then implement the pattern matchers one by one, each with tests
6. Pause after each phase for review before moving to the next

Claude Code should ask clarifying questions only if something is genuinely unclear. For minor decisions (naming, file organization details, test framework preferences), it should make reasonable choices and document them.