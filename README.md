# differino-mcp

Give your agent expert eyes for documents. With [Differino](https://www.differino.com), your agent compares two PDF, Word (DOCX) or text files and reads every change as a numbered list: what changed, on which page, with the text before and after. In visual mode, which is the default, the comparison looks at the rendered pages, so it also catches changes in tables, images and formatting. Scanned pages are read with OCR (English and Spanish).

It is an MCP (Model Context Protocol) server: it works with Claude, Cursor and any other MCP client.

## Setup

### 1. Install

No install is needed: MCP clients can run the published package with `npx`. If you prefer a global install:

```bash
npm install -g differino-mcp
# or
pnpm add -g differino-mcp
```

### 2. Get an API Key

1. Sign up at [differino.com](https://www.differino.com/signup)
2. Go to **Settings → API Key**
3. Click **Generate Key** and copy it

### 3. Add to Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "differino": {
      "command": "npx",
      "args": ["-y", "differino-mcp"],
      "env": {
        "DIFFERINO_API_KEY": "dfn_your_api_key_here"
      }
    }
  }
}
```

With pnpm, use `"command": "pnpm", "args": ["dlx", "differino-mcp"]` instead. Cursor and other MCP clients take the same `command` / `args` / `env` shape.

### Local development

From the repository root:

```bash
pnpm install
pnpm --dir mcp build
```

| Variable | Required | Description |
|----------|----------|-------------|
| `DIFFERINO_API_KEY` | Yes | Your API key -- generate at Settings → API Key |
| `DIFFERINO_URL` | No | Base URL (default: `https://www.differino.com`) |

## Tools

Six of the eight tools only read, and say so to your client (`readOnlyHint`). The other two add to your workspace, `compare_documents` a comparison and `export_comparison_pdf` a PDF. None of them deletes or replaces anything, and `compare_documents` is the one that sends files from your machine.

### compare_documents

Compare two local files and get a compact result. This is the only tool that consumes a comparison (your free comparison or 1 credit).

**Parameters:**
- `file_a_path` (required) -- Absolute path to the original document
- `file_b_path` (required) -- Absolute path to the modified document
- `comparison_mode` (optional) -- `visual` for full document review, or `text` for fast text-only comparison (default: `visual`)

The tool uploads both files, waits for extraction and comparison, and returns:

- `id`, `status`, `url` (web view) and `comparisonMode`
- `summary`: added/removed/modified block counts
- `visual.status` plus `visual.totalChanges`, `visual.changedPageCount` and `visual.pageCount` when the visual manifest exists
- `creditsRemaining` and `freeComparisonRemaining`
- `next`: the tools to call for details

It deliberately does NOT include the changes themselves or the page-by-page manifest (hundreds of KB of image URLs on long documents). Call `get_changes` for the numbered list of what changed. If the server is still working when the internal wait expires, the response has `status: "processing"`; poll `get_comparison` with the returned `id` until `status` is `ready` or `failed`.

Files up to 45 MB each are supported. Small pairs (up to ~4 MB combined) go through the multipart endpoint; larger files are uploaded automatically via signed upload URLs (`POST /api/v1/uploads` -> direct PUT to storage -> `POST /api/v1/uploads/complete` -> compare by version ids). This is transparent: you always just call `compare_documents`.

Some clients give up on a tool after a minute, and the agent asks again. While the first comparison is still running, or if its answer arrived after the client had left (kept for 10 minutes), the same files in the same mode get that comparison instead of a second one, and nothing more is charged. Once an answer has been read, calling again compares again.

Example:

```json
{
  "name": "compare_documents",
  "arguments": {
    "file_a_path": "/docs/contract_v1.pdf",
    "file_b_path": "/docs/contract_v2.pdf",
    "comparison_mode": "visual"
  }
}
```

### get_comparison

The status of a comparison by its UUID, with its summary: file names, counters, `visual.status` with `totalChanges`, `changedPageCount` and `pageCount`, `error` when it failed, and `next`, the tools to call for details. Use it to poll comparisons that returned `status: "processing"`, until `status` is `ready` or `failed` (a failed comparison never becomes ready). Free (does not consume credits).

**Parameters:**
- `comparison_id` (required) -- The comparison UUID
- `full` (optional) -- Return the whole contract instead of the summary (default: `false`). It is large, hundreds of KB on long documents, and only needed to draw the pages; what changed is in `get_changes`

Up to version 0.6.1 this tool always returned the whole contract. If you read `visual.manifest` from it, pass `full: true`.

With `full: true` the response is the one of `GET /api/v1/comparisons/{id}`, with the visual artifact contract when it is available:

- `comparisonMode`: `visual` or `text`
- `visual.status`: `ready`, `pending`, `missing`, or `disabled`
- `visual.manifest`: the document-review contract when `visual.status` is `ready`
  - `pages[]`: side-by-side page pairs with image URLs and dimensions
  - `pages[].regions[]`: red/green-ready change regions with `leftBox`, `rightBox`, snippets, change type, salience metadata, and a stable `groupId`
  - `regions[].groupId`: shared identity for paired change fragments, including changes that cross page boundaries
  - `regions[].salience`: `subtle`, `visible`, `structural`, or `technical`, plus `salienceReason` when available
  - `totalChanges` and `changedPageCount`: summary fields for compact controls and optional review navigation; paired fragments with the same `groupId` count as one change
- `visual.diffUrl`: signed URL for the visual diff JSON when available

The deprecated `visualManifest` of the REST response, a duplicate of `visual.manifest`, is left out here.

To draw a professional document review, use `visual.manifest`: render the two documents continuously, draw exact inline highlights when coordinates are present, use `groupId` for selection and synchronized scrolling, and derive center-gutter/minimap markers from the region coordinates. If `visual.status` is not `ready`, agents should use the text diff summary and comparison URL instead of assuming there are no visual changes.

### list_comparisons

List recent comparisons in your workspace, newest first. Returns `id`, `status`, `comparisonMode`, `file_a`/`file_b` name and type, `summary` counters, `created_at`, and `completed_at` for each comparison. Useful to recover a comparison id or check recent activity. Free.

**Parameters:**
- `limit` (optional) -- Maximum results, 1 to 50 (default: 10)
- `status` (optional) -- Filter by `pending`, `processing`, `ready`, or `failed`

Example:

```json
{
  "name": "list_comparisons",
  "arguments": { "limit": 5, "status": "ready" }
}
```

### export_comparison_pdf

Export a finished comparison as a PDF report and get a temporary download URL (valid for about 5 minutes). With `wait: true` (default) the tool polls the export job every 2 seconds for up to 3 minutes and returns the `downloadUrl`. Export jobs move through `pending`, `processing`, `completed` (with `downloadUrl`) or `failed`; with `wait: false` you get the `jobId` right after queueing and poll the REST status endpoint yourself. The PDF carries no watermark, with or without credits. Free (exports do not consume credits).

**Parameters:**
- `comparison_id` (required) -- The comparison UUID (must have `status: "ready"`)
- `include_unchanged` (optional) -- Include unchanged content in the report (default: `false`)
- `locale` (optional) -- Report language: `en`, `es`, `zh`, `fr`, `de`, or `hi` (default: `en`)
- `wait` (optional) -- Poll until the export completes (default: `true`)

Example:

```json
{
  "name": "export_comparison_pdf",
  "arguments": {
    "comparison_id": "8f14e45f-...",
    "locale": "es",
    "include_unchanged": false
  }
}
```

### get_changes

The changes of a finished comparison as one numbered list, written to be told to a person or handed to another agent. This is the tool to call after `compare_documents`: it works for visual and text comparisons alike. Free.

Each change carries:

- its number, which is the one the Differino screen shows ("7 of 18"), so "change 7" means the same thing to a person looking at the comparison
- what happened (`modified`, `added`, `removed`, `moved`) and what it is (`text`, `paragraph`, `formatting`, `table_cell`, `table_row`, `table`, `image`)
- the page in each document
- enough context to tell it without the document in front: the whole paragraph as a redline, the row label and the column name of a table cell, the values of an added, removed or moved row under their column names
- in visual comparisons, its prominence and whether it is a repeated header or footer

**Parameters:**
- `comparison_id` (required) -- The comparison UUID (must have `status: "ready"`)
- `format` (optional) -- `markdown` (default) to read or relay the changes, `json` to process them. Markdown is about a third of the size
- `from` (optional) -- First change number to list, to continue a long list (default: 1)
- `limit` (optional) -- Maximum number of changes listed (default: 100, at most 1000)
- `min_prominence` (optional) -- Only list changes at or above this level; order is `technical` < `subtle` < `visible` < `structural`. `subtle` leaves out repeated headers and footers. Visual comparisons only

Example:

```json
{
  "name": "get_changes",
  "arguments": { "comparison_id": "8f14e45f-..." }
}
```

Markdown answer (removed text is struck, added text is bold):

```markdown
# Changes from "board-pack-april.pdf" to "board-pack-may.pdf"

13 changes: 12 modified, 1 added.
Removed text is ~~struck~~, added text is **bold**. A page is the page of the new document unless it says otherwise.
Open change N in the browser: https://www.differino.com/compare?id=8f14e45f-...&change=N

- [2] Modified text, page 1: Revenue finished ~~slightly~~ ahead of plan, ~~but~~ **and** renewals ~~remain the main execution risk.~~ **improved after customer success accelerated executive outreach.**
- [3] Modified table cell, page 1, row "ARR", column "April actual": ~~USD 7.4M~~ **USD 7.8M**
- [10] Added table row, page 1, after row "NPS": Metric: Partner-sourced pipeline; April actual: USD 410K; May outlook: USD 650K; Owner: Alliances
```

Numbers are identities: a filtered or continued list jumps from 3 to 7, it never renumbers. When the list was cut by `limit`, the answer ends with the number to pass as `from`.

With `format: "json"` the same list comes as a `differino.changes` document (version 1):

```json
{
  "format": "differino.changes",
  "version": 1,
  "comparison": { "id": "8f14e45f-...", "url": "https://www.differino.com/compare?id=8f14e45f-...", "mode": "visual" },
  "documents": { "before": { "name": "board-pack-april.pdf" }, "after": { "name": "board-pack-may.pdf" } },
  "source": "visual",
  "totals": { "changes": 13, "modified": 12, "added": 1, "removed": 0, "moved": 0 },
  "listed": { "count": 13, "from": 1, "next_from": null, "min_prominence": null },
  "changes": [
    {
      "n": 3,
      "kind": "modified",
      "what": "table_cell",
      "page": { "before": 1, "after": 1 },
      "edits": [{ "before": "USD 7.4M", "after": "USD 7.8M" }],
      "table": { "row": "ARR", "column": "April actual" },
      "prominence": "structural",
      "header_or_footer": false,
      "url": "https://www.differino.com/compare?id=8f14e45f-...&change=3"
    }
  ]
}
```

- `paragraph.spans` (text changes): the paragraph as runs of `equal`, `removed` and `added` text. Concatenate the texts as they are and trim: `equal` plus `removed` reads the paragraph before, `equal` plus `added` the paragraph after
- `table`: `row` and `column` of a cell, or `after_row` / `before_row` for a whole row. A column name is only given when the table has a header that can be trusted
- `cells`: the values of an added, removed or moved row, each with its `column` name or `null`
- `note`: the engine's own sentence, for an image or a change of formatting only
- `url`: opens the comparison on that change. Present when the number is the one the screen shows
- `source`: `visual` when the list comes from the visual result, `text` when it is told from the text diff (text comparisons, and visual ones whose visual result is not available). The text list has no `prominence`, `header_or_footer`, `table` or `cells`

### summarize_visual_diff

Older page-by-page view of a visual diff, kept for existing integrations. Prefer `get_changes`, which numbers the changes like the screen and gives their context.

Compact, page-by-page summary of the visual diff: one entry per change group (fragments that share a `groupId` are deduplicated), with change type, title, salience, and optional text snippets. No image URLs and no pixel coordinates, so it is the cheapest way for an agent to understand what changed and where. Requires a visual comparison with `visual.status: "ready"`. Free.

**Parameters:**
- `comparison_id` (required) -- The comparison UUID
- `min_salience` (optional) -- Only include changes at or above this prominence level; order is `technical` < `subtle` < `visible` < `structural`
- `include_snippets` (optional) -- Include `snippetA`/`snippetB` excerpts (default: `true`)
- `max_changes_per_page` (optional) -- Cap per page, extra changes are counted as omitted (default: 20)

Example:

```json
{
  "name": "summarize_visual_diff",
  "arguments": {
    "comparison_id": "8f14e45f-...",
    "min_salience": "visible",
    "max_changes_per_page": 10
  }
}
```

### get_text_diff

Fetch the block-level text diff of a finished comparison. Returns the diff summary counters plus the diff blocks: `added` and `removed` blocks carry the affected text, `modified` blocks also carry word-level `spans` marking exactly which words changed. By default only changed blocks are returned. Best when you need to quote exact text changes. Free.

**Parameters:**
- `comparison_id` (required) -- The comparison UUID (must have `status: "ready"`)
- `only_changed` (optional) -- Skip `equal` blocks (default: `true`)
- `max_blocks` (optional) -- Maximum blocks returned (default: 100)

Example:

```json
{
  "name": "get_text_diff",
  "arguments": { "comparison_id": "8f14e45f-...", "max_blocks": 50 }
}
```

### get_balance

Get the account status of the workspace behind the API key: credit balance, whether the lifetime free comparison is still available, effective plan, and workspace id. Useful before `compare_documents` or after a `[NO_CREDITS]` error. Free.

**Parameters:** none

Example response:

```json
{
  "credits": 42,
  "creditsRemaining": 42,
  "freeComparisonRemaining": 0,
  "plan": "pro",
  "workspaceId": "3b2f...",
  "buyUrl": "https://www.differino.com/billing?pack=comparino"
}
```

`plan` is `pro` while the workspace holds credits and `free` otherwise. It only tells how long files are kept (3 months or 14 days): every feature is the same on both.

## REST API

The MCP server uses the Differino REST API under the hood. You can also call it directly:

```bash
# Compare two SMALL files (multipart body limited to ~4.5 MB total on Vercel)
curl -X POST https://www.differino.com/api/v1/compare \
  -H "Authorization: Bearer dfn_your_api_key" \
  -H "Idempotency-Key: my-unique-key-001" \
  -F "file_a=@original.pdf" \
  -F "file_b=@modified.pdf" \
  -F "comparison_mode=visual" \
  -F "accuracy_mode=balanced"

# Check comparison status
curl https://www.differino.com/api/v1/comparisons/{id} \
  -H "Authorization: Bearer dfn_your_api_key"

# List recent comparisons
curl "https://www.differino.com/api/v1/comparisons?limit=10&status=ready" \
  -H "Authorization: Bearer dfn_your_api_key"

# The numbered list of changes, as Markdown (or format=json)
curl "https://www.differino.com/api/v1/comparisons/{id}/changes?format=markdown" \
  -H "Authorization: Bearer dfn_your_api_key"

# Account status: credits, free comparison, plan
curl https://www.differino.com/api/v1/me \
  -H "Authorization: Bearer dfn_your_api_key"

# Export a comparison as PDF, then poll for the download URL
curl -X POST https://www.differino.com/api/v1/comparisons/{id}/export \
  -H "Authorization: Bearer dfn_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"format": "pdf", "includeUnchanged": false, "locale": "en"}'

curl "https://www.differino.com/api/v1/comparisons/{id}/export?jobId={jobId}" \
  -H "Authorization: Bearer dfn_your_api_key"
```

### Large files: the signed-upload flow

Multipart `POST /api/v1/compare` is limited to about 4.5 MB of TOTAL request body (Vercel limit); above that it returns `413 PAYLOAD_TOO_LARGE`. For files up to 45 MB each, upload directly to storage:

```bash
# 1. Init: declare both files, get signed upload URLs + version ids
curl -X POST https://www.differino.com/api/v1/uploads \
  -H "Authorization: Bearer dfn_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"fileA": {"name": "original.pdf", "type": "application/pdf", "size": 10485760},
       "fileB": {"name": "modified.pdf", "type": "application/pdf", "size": 11534336}}'

# 2. PUT each file body to its uploadUrl (URLs are valid for 2 hours)
curl -X PUT "{fileA.uploadUrl}" \
  -H "Content-Type: application/pdf" \
  --data-binary @original.pdf
curl -X PUT "{fileB.uploadUrl}" \
  -H "Content-Type: application/pdf" \
  --data-binary @modified.pdf

# 3. Complete: verify the stored objects and queue extraction
curl -X POST https://www.differino.com/api/v1/uploads/complete \
  -H "Authorization: Bearer dfn_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"versionIds": ["{fileA.versionId}", "{fileB.versionId}"]}'

# 4. Compare the uploaded versions (JSON body instead of multipart)
curl -X POST https://www.differino.com/api/v1/compare \
  -H "Authorization: Bearer dfn_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"versionAId": "{fileA.versionId}", "versionBId": "{fileB.versionId}", "comparisonMode": "visual"}'
```

Steps 1-3 are free; only step 4 consumes the free comparison or a credit.

### Idempotency

`POST /api/v1/compare` accepts an optional `Idempotency-Key` header (up to 200 characters). Repeating a key within your workspace returns the existing comparison (`idempotentReplay: true`) without charging again. Use it to make retries safe.

The key is bound to the request it was first used with (file contents or version ids, `comparison_mode`, `accuracy_mode`). Sending the same key with different inputs returns `422 IDEMPOTENCY_KEY_REUSED` and the id of the earlier comparison; use a fresh key for a new comparison. Keys do not expire.

A repeat sent while the first request is still being served gets that same comparison, with `status: "pending"` or `"processing"`: poll `GET /api/v1/comparisons/{id}`. If the request fails before its comparison could start (a file whose text cannot be extracted, for example), what it took is refunded and the key is released, so you can send the same request again with it. A comparison that fails later keeps its key.

### Rate limits

All limits are per workspace. Exceeding a rate limit returns `429` with `code: "RATE_LIMITED"`, a `retryAfter` field (seconds), and a `Retry-After` header. `429 EXPORT_QUEUE_FULL` carries `retryAfter: 30` in the body.

| Endpoint | Limit |
|----------|-------|
| `POST /api/v1/compare` | 10 / minute |
| `POST /api/v1/comparisons/{id}/export` | 20 / hour, plus at most 5 pending/processing export jobs (`429 EXPORT_QUEUE_FULL`) |
| `GET` endpoints (list, get, changes, export status, me) | 120 / minute (shared) |
| `POST /api/v1/uploads` + `/uploads/complete` | 30 / minute (shared) |

### accuracy_mode

`POST /api/v1/compare` accepts an optional `accuracy_mode` form field:

- `fast` -- quickest results, best for plain text and simple layouts (default for `comparison_mode=text`)
- `balanced` -- good accuracy/speed trade-off (default for `comparison_mode=visual`)
- `thorough` -- maximum accuracy for complex layouts, slower

### Error codes

Every error response carries a machine-readable `code`:

| HTTP | `code` | Meaning |
|------|--------|---------|
| 400 | `INVALID_REQUEST` | Malformed body or parameters: bad JSON, missing files or fields, invalid UUIDs, out-of-range `limit` |
| 400 | `INVALID_FILE` | Unsupported file type, content does not match its extension (magic-byte check), or upload verification failed |
| 400 | `FILE_TOO_LARGE` | Declared file size exceeds the 45 MB per-file limit |
| 400 | `VERSION_FAILED` / `VERSION_NOT_PENDING` | Referenced version cannot be used (processing failed, or already completed) |
| 400 | `VERSION_NOT_COMPLETED` | Referenced version was created but its upload was never completed; PUT the file and call `/api/v1/uploads/complete` first |
| 401 | `UNAUTHORIZED` | Missing or invalid API key |
| 402 | `NO_CREDITS` | No free comparison left and no credits remaining; the response includes `buyUrl` (https://www.differino.com/billing?pack=comparino) |
| 404 | `NOT_FOUND` | Comparison or export job not found in your workspace |
| 404 | `VERSION_NOT_FOUND` | Version not found in your workspace |
| 404 | `RESULT_UNAVAILABLE` | `GET .../changes`: the stored result of the comparison could not be read (deleted or expired); compare the documents again |
| 409 | `COMPARISON_NOT_READY` | `GET .../changes`: the comparison is still pending or processing; poll `GET /api/v1/comparisons/{id}` until `status` is `ready`. `POST .../export` answers the same code with 400 |
| 409 | `COMPARISON_FAILED` | `GET .../changes`: the comparison failed, so it has no changes to list. `POST .../export` answers the same code with 400 |
| 413 | `PAYLOAD_TOO_LARGE` | Multipart body exceeds ~4.5 MB total; use the signed-upload flow |
| 422 | `IDEMPOTENCY_KEY_REUSED` | Same `Idempotency-Key` with different files, versions, mode or accuracy; the response includes the earlier `comparisonId` |
| 429 | `RATE_LIMITED` | Rate limit exceeded; retry after `retryAfter` seconds |
| 429 | `EXPORT_QUEUE_FULL` | More than 5 export jobs pending/processing in your workspace; `retryAfter: 30` |
| 429 | `PENDING_UPLOADS_LIMIT` | 10 uploads of your workspace are still unfinished; wait for them to be processed (abandoned ones are removed after 24 hours); `retryAfter: 600` |
| 500 | `INTERNAL_ERROR` / `EXTRACTION_FAILED` / `COMPARISON_FAILED` | Server-side failure; metering consumed for a comparison that did not complete is refunded |
| 503 | `INTERNAL_ERROR` | `POST /api/v1/uploads/complete` could not queue the version named in `versionId`; send that one again |
| 504 | `EXTRACTION_TIMEOUT` | Text extraction did not finish within the request window; metering refunded |

The MCP server prefixes the code to error messages (for example `[NO_CREDITS] No credits remaining...`) and appends `retryAfter` / `buyUrl` details when the API provides them.

## Supported Formats

- PDF (.pdf)
- Word (.docx)
- Plain Text (.txt)

## Credits

Every account gets 1 free comparison (lifetime, not monthly). After that, each comparison costs 1 credit. Checking results, listing comparisons, reading the changes, exporting PDFs, and reading diffs are always free.
Buy credit packs at [differino.com/pricing](https://www.differino.com/pricing).

## About this repository

This repo contains the source of the `differino-mcp` npm package: a thin MCP client for the [Differino](https://www.differino.com) REST API. The Differino comparison engine, web app, and infrastructure are proprietary and not part of this repository. Using the API consumes Differino credits; see [pricing](https://www.differino.com/pricing).

## License

MIT (this MCP client only).
