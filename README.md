# 🦙 Llama PDF Reader

**A non-failing PDF → compact JSON distiller that runs entirely in your browser against your local Ollama, picking the best model for every page.**

Llama PDF Reader loads a PDF, reads it one page at a time, and asks a locally-running Ollama model to regurgitate each page as compact, structured JSON. The result is a lightweight, machine-readable version of the document — a 6 MB scanned budget book becomes a ~100 KB JSON file you can feed to any LLM for evaluation without burning tokens on raw page noise.

It was built around one hard rule: **a page never halts the run.** Every page produces a record — a good one, a flagged one, or an honest error record carrying the raw text — no matter what the PDF or the model does.

---

## Why it exists

Real-world PDFs (county budgets, legal filings, scanned resolutions) are hostile to naive extractors:

- Some pages are **pure scans with no text layer** — text extraction returns nothing.
- Some pages are **dense numeric tables** that small models garble.
- Some pages are **blurry** enough that vision models shrug and call them "blank."
- Long runs **fail at 90%** and take everything down with them.

Llama PDF Reader routes around all four.

## How it works

Each page is classified by its actual content and sent down one of three routes, each with its own auto-picked model:

| Route | Trigger | Best model for the job |
|---|---|---|
| **text** | ≥300 chars of real text, low digit density | mid-size instruct model (~8B sweet spot) |
| **table** | >2,500 chars with >10% digits, or >18% digits | biggest/structured-output model (coder models rank up) |
| **vision** | <300 chars of text — scans, charts, dividers | vision model (page rendered to an image) |

Models are discovered live from your Ollama library and ranked per role; you can override any of the three picks from the dropdowns.

**The reliability ladder** (per page): pixel blank-scan → preferred model → retries with backoff → every other capable model → **cross-route last resort** (a failed scan falls back to text models on whatever text exists; a failed text page falls back to the vision model on the page *image*) → error record with the raw text. Up to 5 rungs deep.

**Blank vs blurry is decided by pixels, not model opinion.** Every vision page is ink-scanned before any model call:

- Under 0.4% ink → instant `blank` + `possible_failed_scan` record, zero model time (divider pages get noted, not lost).
- If a model claims "blank" on a page with measurable ink, it gets one automatic hi-res re-render retry; if it still insists, the record ships flagged `suspect_blurry_not_blank` with the measured ink coverage.

**Ship-anytime.** The queue runs cheap text pages first, then tables, then vision — so a mid-run stop still ships the bulk of the document. Export is enabled from the first finished page; partial exports carry `partial: true` plus `pages_missing`, `pages_with_errors`, and `pages_blank_or_failed_scan` so downstream knows exactly what it's holding. Progress auto-saves to the browser and resumes when you reopen the same PDF.

---

## Install

There is nothing to install for the app itself — `llama-pdf-reader.html` is a single self-contained file (pdf.js, jQuery, and all styling inlined; works offline; no CDN, no build step).

**Prerequisites:**

1. **[Ollama](https://ollama.com)** running locally (default `http://127.0.0.1:11434`).
2. **At least one text model**, and ideally one of each role:

```
ollama pull qwen2.5:7b        # text route — fast, capable prose/JSON
ollama pull qwen3-coder:30b   # table route — structured output (any big model works)
ollama pull qwen3-vl          # vision route — reads scans and charts
```

Missing a role is fine — the app warns and falls back (e.g. no vision model → scanned pages go to the text model on whatever text exists).

3. **Let the browser talk to Ollama** (one-time). Pick either:
   - **Option A:** PowerShell → `setx OLLAMA_ORIGINS "*"` → quit and restart Ollama. Then open `llama-pdf-reader.html` directly by double-clicking it.
   - **Option B:** no Ollama change — serve the folder from localhost (allowed by default): `python -m http.server 8080` in this folder, then open `http://localhost:8080/llama-pdf-reader.html`.

   If the app can't reach Ollama it shows this exact fix in a banner.

## Use

1. Open the app → **Connect** (models auto-populate, best per role pre-selected).
2. **Drop a PDF** on the target. You'll see the page grid with each page's route color-coded (blue = text, orange = table, purple = vision).
3. **Start.** Watch chips fill: green = done, yellow = blank/failed scan, red = error. Stats bar shows ETA, tokens/s, route counts, blank count, and live PDF→JSON size ratio.
4. **Click any page chip** to see its JSON next to the rendered page image, and re-run it as text/table/vision with one click if you disagree with the result.
5. **Export JSON** (one document object) or **JSONL** (one record per line) — anytime, including mid-run.

A 113-page mixed document typically takes 30–60 minutes depending on how often the big table model is hit. For a faster rough pass, set the Table model dropdown to your ~7B model.

## Configure

Everything lives under **Advanced settings** in the app — no config files:

| Setting | Default | What it does |
|---|---|---|
| Vision threshold | 300 chars | Pages with less extracted text than this go to the vision route |
| Timeout | 240 s | Per-request cap (big vision/table calls can be slow on first model load) |
| Retries per model | 2 | Attempts before moving down the fallback ladder |
| Concurrency | 1 | Parallel pages. Keep 1 for a single GPU; Ollama queues anyway |
| Context (num_ctx) | 8192 | Context window requested per call |
| Render width | 1100 px | Image size for vision pages (auto-bumped 1.6× on blurry-suspect retries) |
| Force vision | off | Route every page through the vision model |
| System prompts | built-in | Both route prompts are editable in-app; the JSON schema lives inside them |

Temperature is pinned to 0 and Ollama JSON mode (`format:"json"`) is always enforced.

## Output format

```jsonc
{
  "document": {
    "name": "…pdf", "pages": 113, "sha256_16": "…",
    "generated": "2026-07-02T…", "generator": "llama-pdf-reader/1.1",
    "models_used": {"qwen2.5:7b": 30, "qwen3-coder:30b": 60, "qwen3-vl:latest": 23},
    "partial": true,                    // only present if shipped midway
    "pages_missing": [104, 105],        // exactly what's absent
    "pages_with_errors": [],
    "pages_blank_or_failed_scan": [6, 8]
  },
  "pages": [
    {
      "page_type": "table",             // cover|toc|narrative|table|resolution|chart|mixed|blank|other
      "title": "…", "summary": "…",
      "key_points": ["…"],
      "figures": [{"label": "…", "value": "812,173", "unit": "$"}],
      "tables": [{"title": "", "columns": ["…"], "rows": [["all", "cells", "are", "strings"]]}],
      "entities": {"orgs": [], "people": [], "places": []},
      "dates": ["…"],
      "flags": ["signature_present"],   // also: blank, possible_failed_scan, low_quality,
                                        //       suspect_blurry_not_blank, handwritten, continued_from_previous
      "_meta": {"page": 5, "route": "vision", "model": "qwen3-vl:latest",
                "ms": 21400, "tokens_in": 1213, "tokens_out": 402, "ink_coverage": 0.031}
    }
  ]
}
```

All numbers are preserved **as written, as strings** (`"812,173"`) — never bare JSON numbers, which silently corrupt on thousand separators. Failed pages appear as `{"error": "...", "raw_text_excerpt": "..."}` so nothing is ever silently dropped.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| "Can't reach Ollama (likely CORS)" banner | See Install step 3 — set `OLLAMA_ORIGINS` or serve via localhost |
| First page takes minutes | Model cold-load into VRAM; subsequent pages are much faster |
| Pages flagged `possible_failed_scan` | The pixel scan found a truly blank page — check the source document |
| Pages flagged `suspect_blurry_not_blank` | Page has ink but the model can't read it — try a bigger vision model or rescan the original |
| Wide tables have shifted columns | Known small-model limit — click the page chip and retry with the table route / a bigger model |
| Run interrupted | Just reopen the app and re-drop the same PDF — it resumes from saved progress; or export the partial result |
| Want a clean re-run | **Clear saved progress**, then Start |

## Files

- `llama-pdf-reader.html` — the entire application (single file, ~1.6 MB)
- `README.md` — this file
- `fable-validation-report.md` — original validation run against a 113-page county budget (16 pages live-tested; the bare-number-corruption bug this tool's prompts now prevent was found there)

*Formerly known as "Fable" — saved progress from Fable runs still resumes under the new name.*
