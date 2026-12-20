# docxodus-service

Minimal ASP.NET Core microservice that parses DOCX files into OpenContract JSON format using [Docxodus](https://www.nuget.org/packages/Docxodus).

## Endpoints

### `POST /parse`

Accepts a JSON body with a base64-encoded DOCX file and returns an OpenContractDocExport JSON document containing extracted text, structural annotations with character offsets, and page/token metadata.

**Request:**

```json
{
  "filename": "contract.docx",
  "docx_base64": "UEsDBBQAAAAI..."
}
```

**Response:** OpenContractDocExport JSON with fields such as `title`, `content`, `pageCount`, `pawlsFileContent`, `labelledText`, `docLabels`, and `relationships`.

### `GET /health`

Returns `{"status": "healthy"}` with HTTP 200.

## Docker

The service uses Docxodus **12.4.1** on .NET 10. Consumers rendering DOCX with
the `docxodus` npm package must pin it to **12.4.1** too, so extracted text and
annotation character offsets match the browser renderer.

```bash
docker pull ghcr.io/open-source-legal/docxodus-service:1.2.0-docxodus12.4.1
docker run -p 8080:8080 ghcr.io/open-source-legal/docxodus-service:1.2.0-docxodus12.4.1
```

## Build from source

Requires the .NET 10 SDK.

```bash
dotnet build
dotnet run
```

The service listens on port 8080 by default.

## Part of the Open Source Legal stack

Open-source infrastructure for legal AI. Each project works on its own, and they are built to fit together. docxodus-service parses DOCX for OpenContracts with the Docxodus engine.

| Layer | Project | What it does |
| --- | --- | --- |
| Backend | [OpenContracts](https://github.com/Open-Source-Legal/OpenContracts) | Document backend: ingestion, annotation, permissions, citation graph and agents behind GraphQL, REST and MCP |
| Parse | [Doc Chipper](https://github.com/Open-Source-Legal/doc-chipper) · [Warp-Ingest](https://github.com/Open-Source-Legal/Warp-Ingest) | PDF, DOCX and text in; text, token layout and structure out |
| Word | [Docxodus](https://github.com/JSv4/Docxodus) · [Python-Redlines](https://github.com/JSv4/Python-Redlines) | Render, edit and redline .docx with native tracked changes |
| Extract | [Tabula Razer](https://github.com/Open-Source-Legal/tabula-razer) | Run a fieldset across a corpus and get grounded JSONL per field |
| Data model | [contract-data-model](https://github.com/Open-Source-Legal/contract-data-model) | Token layers, annotations and relationships as Python types and JSON Schema |
| Display | [react-contract-annotate](https://github.com/Open-Source-Legal/react-contract-annotate) | Control-free React viewer and annotator for PDF and DOCX |

Recipe: [give an AI agent Word tracked changes](https://opensource.legal/articles/give-an-agent-word-tracked-changes). More projects and guides at [opensource.legal](https://opensource.legal).

## License

AGPL-3.0
