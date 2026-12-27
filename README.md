# PowerPoint Visual & Layout QA Verifier: agent integration kit

Check AI-generated PowerPoint (`.pptx`) presentations for slide layout problems before sending them to a person. The checker reads the slide geometry, renders the deck with LibreOffice Impress, and measures the rendered text. It returns a JSON report with `status` of `pass`, `warn`, or `fail`, plus issue codes and the slide and shape of each issue. It reports problems and does not edit the deck.

- Apify Store listing: https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier
- Actor: `balmy_carving/pptx-visual-layout-qa-verifier`
- Pricing: https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier/pricing

This repository contains integration instructions and discovery files only. The checker itself runs on Apify.

## Office QA Suite

This checker is part of an Office QA Suite. Each checker takes one file per run, accepts a public HTTPS URL or base64, and returns a JSON `pass`, `warn`, or `fail` report.

| Format | Checker | Store listing | MCP endpoint |
| --- | --- | --- | --- |
| Spreadsheets and PDFs | Spreadsheet & PDF QA Verifier | https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier` |
| PowerPoint (`.pptx`) | PowerPoint Visual & Layout QA Verifier | https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier` |
| Word (`.docx`) | Word Visual & Layout QA Verifier | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |
| Charts (SVG, HTML, PNG) | Chart & SVG Visual Layout QA Checker ($0.04/chart) | https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier` |
| HTML email and newsletters | HTML Email & Newsletter Rendering QA Checker ($0.04/email) | https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier` |
| Contract bundles | Contract Bundle Consistency & Cross-Reference Auditor ($0.10/bundle, `contract-bundle` mode of the Word Actor) | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |

Chart & SVG Visual Layout QA Checker costs $0.04/chart, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/chart-svg-visual-layout-qa-verifier`. [Starter kit](https://github.com/jmeitz-claw/chart-svg-visual-layout-qa-verifier-mcp).

Contract Bundle Consistency & Cross-Reference Auditor costs $0.10/bundle, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/contract-bundle-consistency-auditor`. [Starter kit](https://github.com/jmeitz-claw/contract-bundle-consistency-auditor-mcp).

HTML Email & Newsletter Rendering QA Checker costs $0.04/email, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/html-email-visual-layout-qa-verifier`. [Starter kit](https://github.com/jmeitz-claw/html-email-visual-layout-qa-verifier-mcp).

## Price per check

Pay-per-event. Platform usage costs are included in these prices.

| Event | Price | When it is charged |
| --- | --- | --- |
| `pptx-checked` | $0.03 | Once per checked `.pptx` deck, after the report is saved |
| `apify-actor-start` | $0.00005 | When the Actor starts (once for up to 1 GB of memory, then once per GB) |

There is no additional charge for writing the report to the dataset.

No `pptx-checked` event is charged when the run input is invalid, when the URL is rejected or the download fails (for example HTTP 404), or when the file is rejected as an unsupported type (`INPUT_UNSUPPORTED_TYPE`) or as too large (`INPUT_TOO_LARGE`). The automatic start event is separate and can apply to failed runs.

A deck that is checked and contains layout problems is charged. A file named `.pptx` that cannot be read as a presentation (`PPTX_UNREADABLE`) also produces a charged report, as do reports for zero slides, render failures, and engine timeouts.

## Endpoint

The checker is exposed through Apify's hosted MCP server, scoped to this one Actor:

```
https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier
```

- Transport: Streamable HTTP.
- Tool name: `balmy_carving--pptx-visual-layout-qa-verifier`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` when an Actor tool that starts a run is loaded.
- Authentication is required to run the Actor. Use either:
  - Apify OAuth sign-in, if your MCP client supports OAuth, or
  - the header `Authorization: Bearer <APIFY_TOKEN>`, where the token is your Apify API token or a prepaid, spend-capped token that an agent buys from Apify AGI (agentic payments, minimum $1, experimental).

You can also call the default Apify MCP server at `https://mcp.apify.com` and run the Actor by name with `call-actor`.

## Cursor

Add to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` globally:

```json
{
  "mcpServers": {
    "pptx-visual-layout-qa": {
      "url": "https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

If you prefer OAuth sign-in, omit the `headers` object. Do not commit a real token to a repository.

## Claude Desktop and claude.ai

Add a custom connector with the scoped URL:

1. Open **Customize**, then **Connectors** (in Claude Desktop: **Settings**, then **Connectors**).
2. Add a custom connector named `PowerPoint Layout QA` with the URL `https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier`.
3. Under **Sign-in method**, choose **OAuth** to sign in to Apify, or **API key** with **Authorization: Bearer** and paste your Apify API token.

Claude connects to remote MCP servers from Anthropic's cloud, so the server must be reachable on public HTTPS port 443. `mcp.apify.com` is.

## LangChain (Python, `langchain-mcp-adapters`)

```python
import os
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient(
    {
        "pptx_visual_layout_qa": {
            "transport": "http",
            "url": "https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier",
            "headers": {"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        }
    }
)
tools = await client.get_tools()
```

## CrewAI

```python
import os
from crewai import Agent
from crewai.mcp import MCPServerHTTP

agent = Agent(
    role="Presentation QA reviewer",
    goal="Check generated PowerPoint slides before delivery",
    backstory="Reviews presentations produced by other agents.",
    mcps=[
        MCPServerHTTP(
            url="https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier",
            headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
            streamable=True,
        )
    ],
)
```

## Direct REST call

`POST /v2/actors/:actorId/run-sync-get-dataset-items` runs the Actor and returns its dataset items in the HTTP response. The response is HTTP 408 if the run exceeds 300 seconds.

```bash
curl -X POST \
  "https://api.apify.com/v2/actors/balmy_carving~pptx-visual-layout-qa-verifier/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"fileUrl": "https://example.com/decks/quarterly-review.pptx"}'
```

`https://example.com/...` is a placeholder. Use a public HTTPS link to your own file.

## Direct MCP call

```bash
# Example tools/call body. Send it only after the MCP initialize handshake,
# and include the Mcp-Session-Id header if the server returned one.
curl -X POST \
  "https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "balmy_carving--pptx-visual-layout-qa-verifier",
      "arguments": {"fileUrl": "https://example.com/decks/quarterly-review.pptx"}
    }
  }'
```

The Actor tool returns the run's storage IDs, not the report itself. Read the report with `get-dataset-items` and the returned dataset ID, or with `get-key-value-store-record` for the `OUTPUT` key.

## Input

Provide exactly one of `fileUrl` or `fileBase64`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fileUrl` | string | — | Public HTTPS URL of one `.pptx` file. |
| `fileBase64` | string | — | Base64-encoded `.pptx` content. Use instead of `fileUrl`. Requires `fileName`. |
| `fileName` | string | — | Required with `fileBase64`, for example `deck.pptx`. Optional with `fileUrl`. Use a name ending in `.pptx`. |
| `checks` | array | all | Subset of `render`, `off_slide`, `overflow`, `overlap`, `blank`, `fonts`, `placeholders`. Omit to run all checks. |
| `minFontPt` | integer | `10` | Rendered text smaller than this size (in points) is reported as `PPTX_FONT_TOO_SMALL`. Must be greater than 0. |
| `maxBytes` | integer | `20971520` | Maximum file size (default 20 MiB). A larger base64 file returns `INPUT_TOO_LARGE`; a larger download fails the run. Neither is charged `pptx-checked`. |
| `maxSlides` | integer | `100` | Decks with more slides are rejected with `INPUT_TOO_LARGE`. |
| `failOnWarnings` | boolean | `false` | If `true`, any warning makes the status `fail`. |

## Issue codes

### Layout

| Code | Severity | `checks` value | Meaning |
| --- | --- | --- | --- |
| `PPTX_TEXT_OVERFLOW_BOX` | error | `overflow` | Rendered text extends outside its text box (about 2 pt tolerance). |
| `PPTX_TEXT_OVERLAP` | error | `overlap` | Rendered text from two shapes overlaps. |
| `PPTX_TEXT_OFF_SLIDE` | error | `off_slide` | Rendered text extends beyond the slide bounds, or text in a shape that extends beyond the slide is detected as clipped or unable to fit on the slide. |
| `PPTX_SHAPE_OFF_SLIDE` | warning | `off_slide` | A shape's box extends beyond the slide bounds (1 pt tolerance). |
| `PPTX_TEXT_HIDDEN_BY_SHAPE` | warning | `overlap` | Text is covered by an opaque shape above it. |

### Fonts

| Code | Severity | `checks` value | Meaning |
| --- | --- | --- | --- |
| `PPTX_FONT_MISSING` | warning | `fonts` | A declared font is not installed and has no available alias. |
| `PPTX_FONT_TOO_SMALL` | info | `fonts` | Rendered font size is below `minFontPt` (default 10 pt). |
| `PPTX_FONT_AUTOSHRUNK` | info | `fonts` | PowerPoint autofit shrank the rendered text below its declared size. |

### Slide content

| Code | Severity | `checks` value | Meaning |
| --- | --- | --- | --- |
| `PPTX_BLANK_SLIDE` | warning | `blank` | The slide has no visible content and little variation in rendered pixels. |
| `PPTX_PLACEHOLDER_TEXT` | warning | `placeholders` | Leftover template text, such as `Lorem ipsum`, `TODO`, `TBD`, `{{...}}`, `[insert ...]`, or `Click to add title`. |
| `PPTX_EMPTY_PLACEHOLDER` | info | `placeholders` | A visible placeholder is empty. |
| `PPTX_PICTURE_HEAVY_SLIDE` | info | `render` | The slide is mostly pictures with little text. |

### File and processing

| Code | Severity | `checks` value | Meaning |
| --- | --- | --- | --- |
| `PPTX_UNREADABLE` | error | Always checked | The file is a corrupt zip or not a valid `.pptx` package. |
| `PPTX_NO_SLIDES` | error | Always checked | The presentation has no slides. |
| `PPTX_RENDER_FAILED` | error | When rendering | LibreOffice could not export the deck, or the export timed out. |
| `PPTX_SLIDE_COUNT_MISMATCH` | warning | `render` | The number of rendered pages differs from the number of visible slides. |
| `INPUT_UNSUPPORTED_TYPE` | error | Always checked | The file is not a `.pptx` file. |
| `INPUT_TOO_LARGE` | error | Always checked | The file exceeds `maxBytes` or `maxSlides`. |
| `ENGINE_TIMEOUT` | error | Always checked | The check exceeded the overall time limit. |

## Output

One dataset item per checked file, also stored as the `OUTPUT` key-value record. `summary.errorCount` is the number of error issues and equals `summary.errors`. `summary.warningCount` is the number of warning issues and equals `summary.warnings`. Example from a clean 3-slide deck:

```json
{
  "reportVersion": "1.0",
  "engineVersion": "0.1.0",
  "status": "pass",
  "file": {
    "name": "clean.pptx",
    "type": "pptx",
    "sha256": "f83dcd2057fddd2f61d2d422ed4e0e0dd3908d87c57bf9cc60e356f91a87e125",
    "bytes": 30371
  },
  "deck": {
    "slideCount": 3,
    "visibleSlideCount": 3,
    "renderedPages": 3,
    "slideWidthPt": 720,
    "slideHeightPt": 540
  },
  "summary": {
    "errors": 0,
    "warnings": 0,
    "info": 0,
    "errorCount": 0,
    "warningCount": 0,
    "slidesChecked": 3,
    "pagesChecked": 3,
    "issueCount": 0
  },
  "fonts": {
    "declared": [
      "Calibri"
    ],
    "missing": [],
    "substituted": [
      {
        "declared": "Calibri",
        "resolved": "Carlito"
      }
    ]
  },
  "issues": [],
  "notChecked": [
    "content accuracy",
    "narrative quality",
    "investment credibility",
    "macro execution"
  ],
  "checksRun": [
    "render",
    "off_slide",
    "overflow",
    "overlap",
    "blank",
    "fonts",
    "placeholders"
  ],
  "runId": "<actor run id>"
}
```

A failed verification (`status: "fail"`) is still a successful run when the report was produced. Read `status` in the report. `warn` means the report contains only warnings or informational issues. With `failOnWarnings: true`, warnings make the status `fail`; informational issues alone do not.

## Discovery files

- [`llms.txt`](llms.txt): short guide for AI agents.
- [`.well-known/agent-card.json`](.well-known/agent-card.json): A2A Agent Card describing this service, its access endpoints, prices, and input/output schema. [`.well-known/agent.json`](.well-known/agent.json) is the same file under the older name. These files are useful only when hosted at a domain you control.
- [`server.json`](server.json): metadata for the official MCP Registry, describing the remote Apify MCP endpoint above.

## Limits and notes

- Only `.pptx` files are supported.
- Rendering uses LibreOffice and can differ from Microsoft PowerPoint. Calibri, Cambria, Arial, Times New Roman, and Courier New are mapped to Carlito, Caladea, Liberation Sans, Liberation Serif, and Liberation Mono when the original font is not installed.
- Layout checks are heuristics. Grouped shapes, rotated shapes, tables, charts, and SmartArt can lead to missed issues or false alarms.
- Not checked: content accuracy, narrative quality, investment credibility, and macro execution. No OCR is performed on images.
- `fileUrl` must be public HTTPS. Private, loopback, and link-local hosts are rejected, including after redirects. Use `fileBase64` if you do not want the file downloaded from a URL.
- Do not send files containing secrets or personal data you are not allowed to share with a third-party service.
