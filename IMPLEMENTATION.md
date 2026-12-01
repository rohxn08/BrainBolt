# BrainBolt — Technical Implementation Reference

This document covers every technical decision in the RAG pipeline: how data moves through the system, what embeddings are used, how the vector index is built, how retrieval works, and what optimizations are applied.

---

## Table of Contents

1. [Ingestion Pipeline](#1-ingestion-pipeline)
2. [Chunking Strategy](#2-chunking-strategy)
3. [Embedding Model](#3-embedding-model)
4. [Vector Store & Distance Metric](#4-vector-store--distance-metric)
5. [Dual-Index for Images](#5-dual-index-for-images)
6. [Retrieval Strategy](#6-retrieval-strategy)
7. [Re-ranking](#7-re-ranking)
8. [Processor Details](#8-processor-details)
9. [LLM Configuration](#9-llm-configuration)
10. [Data Flow Summary](#10-data-flow-summary)

---

## 1. Ingestion Pipeline

All ingestors produce a **standardized output dictionary**:

```python
{
  "text_pages": [{"text": str, "page": int}, ...],
  "images":     [{"image": PIL.Image, "id": str, "page": int}, ...]
}
```

This contract decouples ingestion from the RAG processor, making it easy to add new source types.

### 1.1 PDF / Text — `FileIngestor`

| Step | Detail |
|------|--------|
| Library | PyMuPDF (`fitz`) |
| Text extraction | `page.get_text()` per page |
| Image extraction | `page.get_images(full=True)` → `doc.extract_image(xref)` → PIL conversion |
| Supported formats | `.pdf`, `.txt`, `.md`, `.py`, `.json`, `.csv` |

Each PDF page is kept as a separate `text_pages` entry with a `page` index so chunks can be traced back to their source page.

### 1.2 Images — `ImageIngestor`

A two-stage fallback strategy:

```
PaddleOCR (local, fast)
    │
    └─ if extracted text < 50 chars (diagram/chart)
           │
           └─► Gemini Vision (cloud, describes visual content)
```

After text extraction the original `PIL.Image` is also added to the `images` list so its CLIP embedding enters the vector index alongside its OCR description.

### 1.3 YouTube — `YouTubeIngestor`

| Detail | Value |
|--------|-------|
| Library | `youtube-transcript-api` |
| Language priority | English → first available fallback |
| Output | Single text page with full transcript text |
| Images | None (transcripts only) |

Video ID is parsed from both `?v=` query param and short `/youtu.be/` URL formats.

### 1.4 Web / Search — `SearchIngestor`

| Step | Detail |
|------|--------|
| Search engine | DuckDuckGo via `DuckDuckGoSearchAPIWrapper` |
| Max results | 3 URLs |
| Scraper | `requests` + `BeautifulSoup4` |
| Noise removal | `nav`, `header`, `footer`, `aside`, `script`, `style`, `iframe` tags stripped |
| Content focus | Heuristic: prefers `<main>` → `<article>` → `id="content"` → `body` |
| Direct link detection | If input starts with `http://` or `https://`, skips search and scrapes directly |

Each URL becomes its own `text_pages` entry (with `page=i` being the URL index), so the vector store can distinguish content from different sources.

---

## 2. Chunking Strategy

| Parameter | Value |
|-----------|-------|
| Splitter | `RecursiveCharacterTextSplitter` (LangChain) |
| `chunk_size` | **300 characters** |
| `chunk_overlap` | **50 characters** |
| Split order | `\n\n` → `\n` → ` ` → character |

**Why 300 characters?**  
CLIP's text encoder has a hard limit of **77 BPE tokens**. 300 characters reliably fits within this limit for typical English prose (average English word ≈ 5 chars + space → ~50 words → safely under 77 tokens). Using larger chunks would force silent truncation and degrade retrieval quality.

**Why 50-character overlap?**  
Preserves sentence continuity at chunk boundaries without excessive duplication. At 300-char chunks, 50 chars of overlap is ~16% — a standard ratio for short-chunk RAG.

Images are **not chunked** — each extracted image is treated as a single atomic document in the index.

---

## 3. Embedding Model

| Property | Value |
|----------|-------|
| Model | `openai/clip-vit-base-patch32` |
| Source | HuggingFace Transformers |
| Architecture | Vision Transformer (ViT-B/32) |
| Output dimension | **512** |
| Text max length | **77 BPE tokens** (CLIP's transformer context limit) |
| Normalization | L2 normalization applied before storage (`features / features.norm(p=2, dim=-1, keepdim=True)`) |
| Inference device | CPU (no `.to(device)` call; `torch.no_grad()` context) |

### Why CLIP instead of `models/embedding-001`?

CLIP produces embeddings in the **same 512-dimensional space for both text and images**. This is the core property that enables unified retrieval: a text query can retrieve relevant images (and vice versa) without any bridging step. Text-only embedding models like `embedding-001` cannot embed images at all.

### Text embedding flow

```python
inputs = clip_processor(text=text, return_tensors="pt",
                        padding=True, truncation=True, max_length=77)
features = clip_model.get_text_features(**inputs)
features = features / features.norm(dim=-1, keepdim=True)   # unit vector
return features.squeeze().numpy()                           # shape: (512,)
```

### Image embedding flow

```python
inputs = clip_processor(images=pil_image, return_tensors="pt")
features = clip_model.get_image_features(**inputs)
features = features / features.norm(p=2, dim=-1, keepdim=True)  # unit vector
return features.squeeze().numpy()                               # shape: (512,)
```

---

## 4. Vector Store & Distance Metric

| Property | Value |
|----------|-------|
| Library | `FAISS` (Facebook AI Similarity Search) |
| Index type | Flat index (exact search, no approximation) |
| Effective distance metric | **Cosine similarity** |
| Implementation note | Embeddings are L2-normalized before insertion; inner product on unit vectors equals cosine similarity |

### How the index is built

```python
embeddings_array = np.array(self.embeddings)   # shape: (N, 512)

self.vector_store = FAISS.from_embeddings(
    text_embeddings=[(doc.page_content, emb)
                     for doc, emb in zip(self.all_docs, embeddings_array)],
    embedding=None,       # pre-computed vectors, no embedding callable needed
    metadatas=[doc.metadata for doc in self.all_docs]
)
```

The `embedding=None` flag tells FAISS to use the pre-computed vectors as-is. All 512-dim vectors — whether they came from text or images — live in the same flat index, enabling cross-modal retrieval.

### Query

```python
query_emb = self.embed_text(user_query)   # (512,) L2-normalized
results = self.vector_store.similarity_search_by_vector(query_emb, k=k)
```

FAISS computes inner products between the query vector and all stored vectors. Because both are unit vectors this is equivalent to cosine similarity.

---

## 5. Dual-Index for Images

Images require two stores because FAISS holds only vectors (and a placeholder string), not binary data:

```
FAISS Vector Index                     image_data_store (dict)
─────────────────────────────          ──────────────────────────
doc: "[Image: page0_img1]"             "page0_img1" → "<base64 PNG>"
emb: (512,) CLIP image vector
meta: {type: "image", image_id: "page0_img1", page: 0}
```

When FAISS returns an image document at query time, the processor reads `metadata["image_id"]`, looks up the base64 string in `image_data_store`, and injects it into the LLM's multimodal message as a `data:image/png;base64,...` URL.

This means images participate in **semantic retrieval** (via CLIP) while their raw pixels are served from the sidecar dict.

---

## 6. Retrieval Strategy

### k values per task

| Task | Summary Type | k (chunks retrieved) |
|------|-------------|---------------------|
| Summarize | concise | 5 |
| Summarize | executive | 5 |
| Summarize | bullet_points | 7 |
| Summarize | educational | 7 |
| Summarize | detailed | 10 |
| Summarize | technical_deep_dive | 12 |
| Summarize | exam_ready | 8 |
| Quiz generation | (all) | 10 |
| Raw query (`MultiModalRAGProcessor.query`) | — | 5 |

### Query tailoring (Summarizer)

Rather than always sending "summarize this", the summarizer uses a **task-specific retrieval query** to bias which chunks FAISS returns:

| Summary type | Retrieval query sent to FAISS |
|-------------|-------------------------------|
| concise | `"overview of the main content and core message"` |
| executive | `"key outcomes, risks, benefits, and strategic implications"` |
| bullet_points | `"list of key takeaways, main topics, and important facts"` |
| educational | `"definitions, step-by-step explanations, and fundamental concepts"` |
| detailed | `"comprehensive details, nuance, examples, and specifics"` |
| technical_deep_dive | `"technical specifications, implementation details, methodologies, and data"` |
| exam_ready | `"definitions, formulas, dates, and testable facts"` |

This matters because CLIP text embeddings encode semantic meaning, not just keywords. Sending a richer query surfaces more relevant chunks than a generic "summarize" prompt would.

### Image cap in context

To avoid token budget overflows when passing content to the LLM:

| Processor | Max images injected into LLM context |
|-----------|--------------------------------------|
| Summarizer | 2 |
| Quiz generator | 3 |

Images beyond this cap are silently skipped. Text chunks from the same retrieval are always included.

---

## 7. Re-ranking

**No re-ranking is implemented.**

After FAISS returns the top-k documents they are passed directly to the LLM in retrieval order (highest cosine similarity first). There is no cross-encoder re-ranking, MMR (Maximum Marginal Relevance) diversification, or score-threshold filtering.

This is a known gap. Adding a cross-encoder (e.g., `cross-encoder/ms-marco-MiniLM-L-6-v2`) or MMR retrieval from LangChain's FAISS wrapper would likely improve answer quality, especially for longer documents with redundant chunks.

---

## 8. Processor Details

### SummarizerProcessor

1. Selects `k` and tailored retrieval query based on `summary_type` (see §6).
2. Embeds the tailored query via `rag_processor.embed_text()`.
3. Calls `similarity_search_by_vector(query_emb, k=k)`.
4. Builds a multimodal LangChain `HumanMessage`:
   - System instructions with style guidelines.
   - Text chunks formatted as `[Text Page N]: <content>`.
   - Up to 2 images as `data:image/png;base64,...` inline URLs.
5. Invokes Gemini 2.5 Flash and returns `response.content`.

### QuizProcessor

1. Fixed retrieval query: `"important facts, key concepts, definitions, and details for examination"`.
2. Fixed `k=10`.
3. Uses Pydantic schema (`QuizOutput` → `List[QuizQuestion]`) + `JsonOutputParser` to enforce structured JSON output.
4. Strips ` ```json ``` ` markdown fences before parsing.
5. Returns a list of `{question, options, correct_answer, explanation}` dicts.

---

## 9. LLM Configuration

| Parameter | Value |
|-----------|-------|
| Model | `gemini-2.5-flash` (default; configurable per request) |
| Provider | Google Generative AI via `langchain-google-genai` |
| Temperature | `0.3` (low randomness for factual consistency) |
| Streaming | Disabled (synchronous `.invoke()` for reliable JSON parsing) |
| API key | Read from `GOOGLE_API_KEY` env variable |

The API key can be supplied either via `.env` file (loaded by `python-dotenv` at startup) or POSTed to `/api/init` for client-side key entry.

---

## 10. Data Flow Summary

```
Source
  │
  ├─ PDF          → FileIngestor  → {text_pages (per-page), images (PIL)}
  ├─ Image        → ImageIngestor → PaddleOCR / Gemini Vision
  │                              → {text_pages, images}
  ├─ YouTube URL  → YouTubeIngestor → {text_pages (1 transcript), images: []}
  └─ URL / query  → SearchIngestor  → {text_pages (per-URL), images: []}
                              │
                              ▼
                   MultiModalRAGProcessor.ingest_data()
                              │
                   ┌──────────┴──────────┐
                   │                     │
            text_pages              images
                   │                     │
        RecursiveCharacterTextSplitter   │
        chunk_size=300, overlap=50       │
                   │                     │
            embed_text()           embed_image()
            CLIP ViT-B/32          CLIP ViT-B/32
            → (512,) L2-norm       → (512,) L2-norm
                   │                     │
                   └──────────┬──────────┘
                              │
                    FAISS flat index (cosine sim)
                     + image_data_store {id: base64}
                              │
                   similarity_search_by_vector(query_emb, k)
                              │
                   ┌──────────┴──────────┐
                   │                     │
            Summarizer             QuizProcessor
            k=5–12                 k=10
            max 2 images           max 3 images
                   │                     │
                   └──────────┬──────────┘
                              │
                    Gemini 2.5 Flash  (temp=0.3)
                              │
                         JSON Response
```
