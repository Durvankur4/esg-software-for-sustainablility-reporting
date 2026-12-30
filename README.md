# Verity: Energy Evidence Extraction

A web app that helps sustainability reporting teams turn electricity bills and fuel receipts into structured records, checking each AI-extracted value against its source before exporting it.

## Demo

<!-- TODO: add demo GIF -->
<!-- TODO: add live demo link -->
**TODO:** Add a demo GIF or short video showing a user uploading a sample bill, correcting an extracted field, verifying the record and exporting it.

**Live demo:** TODO: add live link.

## Why it matters

Sustainability teams collect energy and fuel data from bills and receipts that arrive as PDFs and images. Copying these values by hand is slow, and automated extraction still needs a way to show where each number came from. Verity keeps the original document, the extracted value and the supporting quote together so a reviewer can check the data before it is used in a report.

This MVP prepares source data only. It does not calculate emissions, generate sustainability reports or certify compliance.

## Features

- **Document upload:** Accepts one PDF, JPG or PNG up to 10 MB. File type, data URL and size are checked on the server.
- **Content-based classification:** A vision model classifies the document as an electricity bill, fuel receipt or unsupported document, based on its contents rather than its filename.
- **Field-level evidence:** Each field returns a value, a supporting quote and a status of extracted, missing or uncertain. Empty values are marked missing instead of being filled in.
- **Side-by-side review:** Displays the original document next to editable extracted fields.
- **Verification before export:** Critical fields must have values before the user can verify a record. JSON and CSV exports become available only after verification, and they distinguish originally extracted values from human corrections.
- **Cloud or local models:** Uses Mistral by default or a local Ollama vision model. Provider credentials stay on the server.
- **Sample documents:** Includes fictional electricity bills and fuel receipts as PNG and PDF files.

| Electricity bill | Fuel receipt |
| --- | --- |
| Provider, invoice number and date | Supplier, receipt or invoice number, transaction date |
| Billing period, electricity consumption and unit | Fuel type, quantity and unit |
| Total amount and currency | Total amount and currency |

## Architecture

```mermaid
flowchart TD
    U["Browser: /evidence/extract"] -->|"POST /api/document-extraction"| API["Next.js API route"]
    API --> X["src/lib/document-extraction.ts"]
    X --> V["Validate file type, data URL and size"]
    V -->|"PDF"| PDF["Render first page with macOS sips"]
    V -->|"JPG or PNG"| P{"EXTRACTOR_PROVIDER"}
    PDF --> P
    P -->|"mistral, default"| M["Mistral vision API"]
    P -->|"ollama"| O["Ollama vision model"]
    M --> N["Normalize fields, evidence and statuses"]
    O --> N
    N --> R["Browser: review and edit fields"]
    R --> H["User verifies record"]
    H --> E["Download JSON or CSV"]
```

## Tech stack

| Component | Technology |
| --- | --- |
| Application | Next.js 15 App Router, React 19, TypeScript |
| Extraction | Mistral Chat Completions API or Ollama |
| Validation and export | Browser and server TypeScript, JSON, CSV |
| Development checks | ESLint, TypeScript compiler |
| Static landing page | GitHub Actions and GitHub Pages |

## Quickstart

Requires Node.js 20 or later and a [Mistral API key](https://console.mistral.ai/), or Ollama for local extraction. Image uploads work without additional tools; PDF uploads require macOS because the server uses `sips` to render them.

```bash
git clone https://github.com/Durvankur4/esg-software-for-sustainablility-reporting.git
cd esg-software-for-sustainablility-reporting
npm ci
cp .env.example .env
```

Add your `MISTRAL_API_KEY` to `.env`, then start the app:

```bash
npm run dev
```

Open [http://localhost:3000/evidence/extract](http://localhost:3000/evidence/extract). Download one of the fictional samples from that page, upload it, extract the fields, review them, and verify the record to export it.

### Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `EXTRACTOR_PROVIDER` | `mistral` | `mistral` or `ollama` |
| `MISTRAL_API_KEY` | None | Required when using Mistral; server-side only |
| `MISTRAL_MODEL` | `mistral-small-latest` | Mistral vision model |
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | Ollama server address |
| `OLLAMA_MODEL` | `gemma4:12b` | Ollama vision model |

To run locally with Ollama, install Ollama, run `ollama pull gemma4:12b`, and set `EXTRACTOR_PROVIDER=ollama` in `.env`.

### Checks

```bash
npm run lint
npm run typecheck
npm run build
```

### Deployment

Deploy to a host that runs a Next.js server, such as Vercel, and set the environment variables there. Do not expose `MISTRAL_API_KEY` through a `NEXT_PUBLIC_` variable. Because PDF rendering currently depends on macOS, use PNG or JPG uploads on Linux hosts. Add authentication and rate limiting before making the app publicly available.

The GitHub Actions workflow deploys only the static landing page in `pages/`. It cannot run document extraction.

## Results / benchmarks

<!-- TODO: add measured results -->
No extraction benchmark results are recorded on the default branch. The included documents are samples for trying the app.

| Measurement | Value |
| --- | --- |
| Document classification accuracy on N labeled electricity bills, fuel receipts and unsupported documents | TODO |
| Exact-match accuracy per extracted field | TODO |
| Supporting quotes that actually appear in the source document | TODO |
| Fields corrected by a human reviewer per document | TODO |
| Median and p95 extraction latency per document | TODO |
| Cost per document with Mistral | TODO |

## Project structure

```text
esg-software-for-sustainablility-reporting/
├── app/
│   ├── page.tsx                       # Home page
│   ├── evidence/extract/page.tsx      # Extraction page
│   └── api/document-extraction/route.ts
├── src/
│   ├── components/                    # App layout, navigation and review UI
│   └── lib/document-extraction.ts     # Validation, model calls and normalization
├── public/demo-samples/               # Fictional bills and receipts
├── pages/index.html                   # Static GitHub Pages landing page
├── .github/workflows/pages.yml
├── package.json
└── .env.example
```

## Roadmap

1. Replace the macOS-only PDF renderer with a cross-platform renderer and add multi-page document support.
2. Add a labeled evaluation set and automated tests for extraction, normalization and export.
3. Add authentication, rate limiting and persistent storage with a review history, then use verified records to estimate emissions.

## Author

[Durvankur Chavan](https://github.com/Durvankur4)
