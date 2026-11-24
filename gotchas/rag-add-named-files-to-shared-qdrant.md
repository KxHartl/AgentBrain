---
domain: rag
type: gotcha
author: batracs-autonomous-charging-system
---
# Adding a few new PDFs to the shared Qdrant corpus: `rag ingest` and `rag sync` are the wrong tools

## Context
A project promotes a handful of new sources into `data/sources/` and wants only those added to the
RAG. The project corpus lives in the shared Qdrant collection (`agentbrain_corpus_8b` at
`http://qdrant.lan` in 2026-11; `rag_status` reports it), not in a local `.ai/rag/db/`.

## Solution
Use AgentBrain's own functions for the named files only:
1. `ingest.parse_with_docling(..., pdf_files=[file])`, falling back to `ingest._fallback_parse`.
2. `store_adapter.ollama_embedder()`.
3. `QdrantStore.upsert_chunks(..., domain=..., project=<the repo's name>)`.

This gives the same point IDs and payload as the rest of the corpus. When the shell has no
`QDRANT_URL` / `QDRANT_COLLECTION`, pass the values `rag_status` reports. Run Docling on the CPU
(`CUDA_VISIBLE_DEVICES=""`) when Ollama is loaded; see the warning below. A worked driver, used on
2026-11-24 for four RCC papers (338 chunks), was written for the batracs repository.

## Gotchas / Warnings
- `invoke-rag.sh ingest` (`scripts/rag/ingest.py`) **drops and rebuilds** a local LanceDB table from
  every file, and does not write to Qdrant. It is not "add these files".
- `sync_sources.py` without its sync state treats every file in `data/sources/` as new and
  re-ingests them all. Run from a git worktree, it also tags points with the worktree's folder name
  instead of the project's.
- **Docling on the GPU silently degrades.** When Ollama's server holds most of the VRAM (about
  4.8 of 7.6 GB with qwen3-embedding:8b), Docling runs out of memory and falls back to plain pypdf
  text: tables, headings and slides collapse, a slide deck can come out as one chunk. The run still
  "succeeds". Check the chunk counts, or parse on the CPU.
- Scans without a text layer give 0 characters. They need OCR, and the OCR quality must be checked
  before anything from them is cited.
- Delete only the points you wrote (filter on file name and project) when redoing a pass. The
  collection is shared, and other writers add to it at the same time.
