# BIM RAG — Compliance Intelligence System
### Complete Technical Presentation for Industry Mentor

---

## 🏗️ What is This Project? (The Elevator Pitch)

**BIM RAG** is an AI-powered compliance checking system for the construction industry. It reads your building's digital model (IFC file), manufacturer product sheets, building regulations, and project requirements — then lets engineers ask plain-English questions like:

> *"Which walls fail fire safety requirements?"*  
> *"Why is column C1 non-compliant?"*  
> *"What fire rating do the beams have?"*

Instead of an engineer manually reading through hundreds of pages of building codes and cross-referencing them with CAD/BIM models, the system does it in seconds — with every answer citing its exact source.

---

## 🎯 Use Cases

### Use Case 1 — Fire Safety Compliance Audit
**Scenario:** A structural engineer uploads an IFC BIM model and the Tamil Nadu building regulations PDF. They ask:
> *"Which walls fail fire safety?"*

**What happens internally:**
1. System reads all `IfcWall` elements from the BIM model
2. Checks each wall's `FireRating_min` property against L4 regulation (e.g., minimum 120 min)
3. Flags every wall where fire rating < 120 min as `NON_COMPLIANT`
4. LLM generates a plain-English explanation of *why* it failed and *what to upgrade*

**Output:**
```
Wall YC-ST-WA-EIP → NON_COMPLIANT
  Found: 60 min | Required: ≥120 min | Gap: -60 min
  Suggestion: Upgrade to a product with higher fire resistance rating.
  Source: Fire resistance clause 45, L4 Regulation
```

---

### Use Case 2 — Product Selection for Compliance
**Scenario:** Procurement team asks:
> *"Which products meet EI120 fire rating?"*

The system retrieves from L2 product records all manufacturer products with `FireRating_min ≥ 120` and shows them — fully auditable, not hallucinated.

---

### Use Case 3 — Regulatory Query
**Scenario:** Architect asks:
> *"What does clause 58 say about setbacks?"*

The system does semantic search over the L4 vector index and retrieves the exact regulation text — like a specialized search engine over building codes.

---

### Use Case 4 — Property Lookup
**Scenario:** Site engineer asks:
> *"What is the compressive strength of the beams?"*

System retrieves from L1 (IFC) and L2 (product data) the actual compressive strength values, without inventing any numbers.

---

### Use Case 5 — Continuous Learning (Fine-Tuning Loop)
**Scenario:** Engineer marks a response as 👎 "wrong answer" and types the correction.
The feedback is logged to a SQLite database → periodically exported as a JSONL fine-tuning dataset → used to re-train the Llama model to get better over time.

---

## 🏛️ System Architecture (5 Data Layers)

The entire project is built around **5 structured data layers** (L1–L5):

| Layer | Source Format | What It Contains | Output |
|---|---|---|---|
| **L1** | `.ifc` BIM file | Physical building elements (walls, beams, columns, slabs) with geometric properties | `L1_ifc.json` |
| **L2** | Excel / PDF | Manufacturer product data sheets — fire ratings, compressive strength, grades | `L2_product.json` |
| **L3** | PDF / Excel | Construction process documents — procedures, standards | `L3_process.json` |
| **L4** | PDF (Building code) | Building regulations — TNRB 2019, fire clauses, setback rules | `L4_regulation.json` |
| **L5** | Excel / PDF | Project-specific requirements — required fire ratings, scope | `L5_requirement.json` |

---

## ⚙️ Technical Deep Dive — Module by Module

---

### Module 1 — L1: IFC Parser (`src/ingestion/ifc_parser.py`)

**Python Package:** `ifcopenshell` — the industry-standard open-source library for reading IFC (Industry Foundation Classes) files

**What it does:**
- Opens `.ifc` BIM model files
- Iterates every `IfcElement` (walls, beams, columns, slabs, doors, windows, etc.)
- Extracts 3 types of data per element:
  1. **Instance-level Property Sets (IsDefinedBy)** — element-specific values like FireRating, LoadBearing
  2. **Type-level Property Sets (IsTypedBy)** — shared properties from the element type (won't overwrite instance values)
  3. **Material Layer Sets (HasAssociations)** — extracts material names and total thickness in mm
- Normalizes IFC property names to canonical cross-layer names:
  - `"FireRating"` → `"FireRating_min"`
  - `"OverallThickness"` → `"Thickness_mm"`
  - `"OverallHeight"` → `"Height_mm"`
- Normalizes entity types: `IfcWallStandardCase` → `"wall"`, `IfcFooting` → `"foundation"` etc.

**Output record example:**
```json
{
  "id": "1IwQbMyrr3zPxzRC_0XKuh",
  "entity_type": "IfcWall",
  "element_type_normalized": "wall",
  "layer": "L1",
  "properties": {
    "Name": "YC-ST-WA-EIP",
    "FireRating_min": 60,
    "Thickness_mm": 200,
    "Material": "Concrete, Steel"
  }
}
```

---

### Module 2 — L2: Product Data Parser (`src/ingestion/product_parser.py`)

**Python Packages:** `pdfplumber`, `openpyxl`

**Two parsing modes:**

**PDF mode** — uses regex patterns to extract structured data from unstructured manufacturer PDFs:
```python
"product_name":   r"Product Name:\s*(.*)"
"fire_rating":    r"Fire Rating\s*(\d+)"
"compressive_strength": r"Compressive Strength\s*(\d+)"
```

**Excel mode** — reads row-by-row using `openpyxl`, treating row 1 as headers and all subsequent rows as product records. Each row becomes one JSON record.

---

### Module 3 — L3 Process & L4 Regulation PDF Parsing (`src/ingestion/base_pdf_cleaner.py`)

**Python Package:** `pdfplumber`

**Smart PDF cleaning pipeline:**
1. **Dynamic crop** — removes top 7% and bottom 7% of each page (headers & footers)
2. **Noise page detection:**
   - Skips pages that are only Roman numerals (preface page numbers)
   - Skips Table of Contents pages (detects dot-leader patterns `.......`)
   - Skips foreword/acknowledgement pages
3. **Text cleaning:**
   - Removes standalone page numbers
   - Removes formula pollution (e.g., `A = 200 N/mm²`)
   - Normalizes whitespace
4. Returns clean text ready for chunking into the vector store

For L4 regulations specifically, the system further segments text into individual regulation clauses with:
- `rule_type` (FireRating, Height, Setback, FSI, Structural, etc.)
- `element_types` (which building elements it applies to)
- `threshold_value` and `operator` (≥, ≤, >, <)

---

### Module 4 — Compliance Engine (`src/inference/compliance_engine.py`)

This is the **core of the system** — 100% deterministic, no LLM involved.

**Algorithm:**
1. For each L1 element (e.g., a wall)
2. Merge L2 product properties if L2 has a matching `element_type_normalized` (L2 fills gaps missing in L1)
3. Find all L4 rules whose `element_types` list contains this element type
4. For each matching rule, extract and parse the threshold (handles "120min", "120 min", 120 int/float)
5. Compare using the rule's operator: `>=`, `<=`, `>`, `<`, `==`
6. Assign status:
   - `COMPLIANT` — passes the check
   - `NON_COMPLIANT` — fails with calculated gap
   - `MISSING_PROPERTY` — property not found in L1 or L2 at all

**Output per element-rule pair:**
```json
{
  "element_id": "1IwQbMyrr3z...",
  "element_name": "YC-ST-WA-EIP",
  "element_type": "IfcWall",
  "property": "FireRating_min",
  "effective_value": 60,
  "required_value": 120,
  "operator": ">=",
  "unit": "min",
  "status": "NON_COMPLIANT",
  "gap": -60,
  "suggestion": "Upgrade to a product with higher fire resistance rating meeting the required 120 min.",
  "source_rule": "Fire resistance clause 45...",
  "source_layer": "L4"
}
```

**Why deterministic?** Because compliance decisions must be auditable and legally defensible. The LLM is only called *after* the engine produces the verdict — to explain it in human language.

---

### Module 5 — Embedding & Vector Store (`src/rag/unified_vector_store.py`)

**Python Packages:** `sentence-transformers`, `faiss-cpu`, `numpy`

**Embedding Model:** `all-mpnet-base-v2` (from `sentence-transformers`)
- A 768-dimension dense embedding model
- Pre-trained on over 1 billion sentence pairs
- Produces semantically meaningful vectors — similar sentences get similar vectors

**How the vector store is built:**
1. All 5 layers (L1–L5) + compliance inference results are converted to text chunks
2. Each chunk is encoded by `all-mpnet-base-v2` into a 768-d float32 vector
3. All vectors are indexed in **FAISS** (Facebook AI Similarity Search) using `IndexFlatL2` (exact L2 distance search)
4. Metadata (layer, element_id, element_type) is stored in parallel arrays

**Why FAISS?**
- Runs 100% locally — no cloud, no API calls
- Sub-millisecond search over thousands of vectors
- Privacy-first: project BIM data never leaves the machine

**At query time:** User question → `all-mpnet-base-v2` encodes it → FAISS finds top-k most similar chunks → returned as context to the LLM

---

### Module 6 — Query Router (`src/retrieval/query_router.py`)

**Python Package:** `sentence-transformers`

Uses **semantic similarity** (not keyword matching) to classify user intent:

| Intent | Example Query | Strategy |
|---|---|---|
| `compliance_check` | "Is this compliant?" | Route to Compliance Engine results |
| `property_lookup` | "What is the fire rating?" | Route to FAISS L1+L2 chunks |
| `inference_explanation` | "Why is column C1 failing?" | Route to FAISS + reranking |
| `general_query` | "Explain TNRB 2019 setbacks" | Full semantic RAG |

**How it works:**
1. Pre-computes mean embeddings of example queries for each intent
2. For every user query, encodes it and computes cosine similarity against each intent embedding
3. Routes to the best-matching strategy

---

### Module 7 — Anti-Hallucination Layer (`src/reasoning/structured_responder.py`)

This is the **most important safety layer**. Before calling the LLM, it intercepts every query and:

1. **Detects entity type** from query keywords (wall, beam, column, slab, etc.)
2. **Detects property** from query keywords (fire rating → `FireRating_min`, thickness → `Thickness_mm`, etc.)
3. **Checks FAISS metadata** for existence of that property in the project data
4. **Branches into 4 paths:**

| Case | Response |
|---|---|
| Property NOT in project | Deterministic "not found" message listing what properties DO exist |
| Compliance data exists | Format COMPLIANT/NON_COMPLIANT verdict (LLM only for explanation) |
| Property found, no compliance data | Describe what we know, LLM explains context |
| General question | Normal RAG + LLM |

**Why this matters:** This prevents the LLM from inventing numbers like "the beam has 150 MPa strength" when that data doesn't exist in the project files.

---

### Module 8 — LLM Layer (`src/reasoning/llm_client.py`)

**Supports two modes:**

#### Mode A — Groq API (default / fallback)
- **Model:** `llama-3.1-8b-instant` (Meta's Llama 3.1 8B, served by Groq)
- **API:** Free-tier Groq API
- **Max tokens:** 1500 (respects Groq's 6000 TPM free-tier limit)
- Response caching with MD5 hash to avoid redundant API calls

#### Mode B — Self-hosted via Google Colab + vLLM (premium mode)
- **Model:** `llama3.1-bim-rag-lora` (the fine-tuned domain-specific model)
- **Served via:** vLLM (high-throughput LLM serving engine)
- **Exposed via:** ngrok tunnel (public HTTPS URL → Colab's localhost)
- **API:** OpenAI-compatible endpoint (so the same client code works)
- **Max tokens:** 4096 (no cost, no rate limit)
- Set `CUSTOM_LLM_URL` in `.env` to switch to this mode

**System Prompt (strict anti-hallucination rules):**
```
1. NEVER invent numerical values. Only state values present in context.
2. If a property is NOT in context, say: "This property is not found in the project data."
3. For compliance: state COMPLIANT or NON_COMPLIANT with exact values and rule reference.
4. For non-compliant items: state (a) value found, (b) value required, (c) gap, (d) suggestion.
5. If context says MISSING_PROPERTY — tell user AND list what properties ARE available.
```

---

### Module 9 — REST API (`src/api.py`)

**Python Package:** `FastAPI` + `uvicorn`

All frontend interactions go through these endpoints:

| Endpoint | Method | Purpose |
|---|---|---|
| `/ping` | GET | Health check |
| `/projects` | GET/POST | List / create projects |
| `/upload` | POST | Upload L1–L5 files, triggers parsing |
| `/run-inference` | POST | Run deterministic compliance engine |
| `/build-vector-store` | POST | Embed all records into FAISS |
| `/query` | POST | Ask a compliance question |
| `/feedback` | POST | Submit 👍/👎 feedback |
| `/history/clear` | POST | Clear chat session |
| `/project` | DELETE | Delete project and all data |

---

### Module 10 — Evaluation (`src/evaluation/compute_metrics.py`)

**Python Packages:** `rouge-score`, `nltk`, `sentence-transformers`, `ragas`

Three categories of metrics:

**RAG Metrics (retrieval quality):**
- **Context Precision** — what fraction of retrieved docs were actually relevant?
- **Context Recall** — what fraction of relevant docs were retrieved?

**LLM Metrics (answer quality):**
- **ROUGE-1 F1** — lexical overlap between generated and ground-truth answers
- **BLEU Score** — n-gram precision of the answer
- **Semantic Similarity** — cosine similarity between `all-MiniLM-L6-v2` embeddings of generated vs. ground-truth answer

**Answer Relevance:**
- Cosine similarity between the question embedding and answer embedding

---

## 🤖 Google Colab — Model Training & Serving

### Notebook: `notebooks/bim_rag_llama_colab.ipynb`

This notebook does **two things** on free Google Colab (T4 GPU, 15GB VRAM):

---

### Part A — Fine-Tuning with QLoRA

**Base Model:** `unsloth/Meta-Llama-3.1-8B-Instruct`  
**Framework:** `unsloth` + `trl` (TRL = Transformer Reinforcement Learning library by HuggingFace)  
**Method:** **QLoRA** (Quantized Low-Rank Adaptation)

**What is QLoRA?**
- The 8B parameter model is loaded in **4-bit quantization** → reduces from ~32GB to ~8GB VRAM
- Instead of updating all 8 billion weights (which is impossible on a free GPU), only **small adapter matrices** of rank 16 are trained
- These adapters are attached to key attention layers: `q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj`
- After training, the adapters are saved separately (not the full model)

**Training configuration:**
```python
Model:         Meta-Llama-3.1-8B-Instruct
Quantization:  4-bit (QLoRA)
LoRA rank (r): 16
LoRA alpha:    16
Max seq len:   8192 tokens
Batch size:    2 per device
Gradient accum: 4 steps (effective batch = 8)
Learning rate: 2e-4
Optimizer:     AdamW 8-bit
LR scheduler:  Linear warmup
Precision:     BF16 (if supported) else FP16
Epochs:        1 (fast iteration)
```

**Training dataset:** `data/finetuning_dataset.jsonl`  
Format — ChatML messages with BIM compliance Q&A pairs:
```json
{
  "messages": [
    {"role": "user", "content": "Which walls fail fire rating?"},
    {"role": "assistant", "content": "Wall YC-ST-WA-EIP is NON_COMPLIANT..."}
  ]
}
```

This dataset is built from **user feedback** — when engineers rate answers 👎 and provide corrections, those are logged by `src/finetuning/db_logger.py` to SQLite, then exported to JSONL.

**Output:** LoRA adapter saved to `models/llama3.1-bim-rag-lora-v2/`

---

### Part B — Serving with vLLM + ngrok

**Steps:**

1. **Load model** — base Llama 3.1 8B + LoRA adapter using `unsloth`
2. **Start vLLM server** — OpenAI-compatible HTTP server on Colab's port 8000
3. **Expose via ngrok** — creates a public HTTPS tunnel:
   ```
   Colab localhost:8000 → https://xxxx.ngrok.io
   ```
4. **Configure locally** — set in `.env`:
   ```
   CUSTOM_LLM_URL=https://xxxx.ngrok.io/v1
   LLM_MODEL_NAME=llama3.1-bim-rag-lora
   ```
5. **Result** — the local BIM RAG system now calls your Colab GPU for all LLM inference, instead of Groq API

**Why vLLM?**
- Handles concurrent requests with PagedAttention (much faster than HuggingFace pipeline)
- OpenAI-compatible API → zero code changes needed

---

## 🔄 Complete End-to-End Data Flow

```
Engineer uploads .ifc file
         │
         ▼
   ifcopenshell parses every IfcElement
         │
         ▼
   L1_ifc.json (element properties, fire ratings, materials)
         │
         ├──── L2_product.json  (from Excel/PDF — pdfplumber, openpyxl)
         ├──── L3_process.json  (from PDF — pdfplumber + noise filter)
         ├──── L4_regulation.json (from PDF — pdfplumber + clause segmenter)
         └──── L5_requirement.json (from Excel — openpyxl)
                    │
                    ▼
         ComplianceEngine (100% deterministic)
         L1 elements × L4 rules → COMPLIANT / NON_COMPLIANT / MISSING_PROPERTY
                    │
                    ▼
         compliance_inference.json
                    │
                    ▼
     all-mpnet-base-v2 encodes all chunks
                    │
                    ▼
         FAISS IndexFlatL2 vector store
                    │
         ┌──────────┘
         │
    User asks question in chat
         │
         ▼
    QueryRouter (semantic intent classification)
         │
         ▼
    StructuredResponder (anti-hallucination check)
         │
    ┌────┴────┐
    │         │
Deterministic  FAISS retrieval
verdict        (top-k similar chunks)
    │         │
    └────┬────┘
         │
         ▼
    LLM (Groq Llama 3.1 / Self-hosted LoRA fine-tuned)
    generates explanation only (never the verdict)
         │
         ▼
    Engineer-readable answer in chat UI
         │
         ▼
    Engineer rates 👍/👎
         │
    If 👎 + correction → SQLite → JSONL → Fine-tune Llama in Colab
```

---

## 🛠️ Full Technology Stack Summary

| Component | Technology | Why This Choice |
|---|---|---|
| BIM/IFC Parsing | `ifcopenshell` | Industry standard, reads all IFC schema versions |
| PDF Extraction | `pdfplumber` | Preserves layout, supports crop/bbox extraction |
| Excel Reading | `openpyxl` | Standard Python Excel library, no MS Office needed |
| Embedding Model | `all-mpnet-base-v2` | Best general-purpose sentence embedding, 768-dim |
| Vector Search | `FAISS` (faiss-cpu) | Local, fast, no cloud dependency |
| LLM (cloud) | `Groq` Llama 3.1 8B | Free tier, fast inference |
| LLM (local) | `vLLM` + ngrok on Colab | Free GPU, OpenAI-compatible API |
| Fine-tuning | `unsloth` + `trl` (QLoRA) | 4-bit quantization fits free T4 GPU |
| Fuzzy Matching | `fuzzywuzzy` | Handles spelling variants in property lookups |
| API Backend | `FastAPI` + `uvicorn` | High performance async Python REST API |
| Evaluation | `ROUGE`, `BLEU`, `RAGAS` | Standard NLP + RAG evaluation metrics |
| Frontend | Vanilla HTML/CSS/JS | Zero dependencies, runs offline |
| Data Storage | JSON files per project | Simple, auditable, no database overhead |
| Feedback Loop | SQLite → JSONL | Lightweight logging for fine-tuning data |

---

## 💡 Key Design Innovations

1. **Deterministic-first architecture** — compliance verdicts are computed by code, not by an LLM. The LLM only generates human-readable explanations. This makes the system legally defensible and auditable.

2. **Anti-hallucination structured responder** — before every LLM call, the system checks if the queried property actually exists in the project data. If not, it returns a deterministic "not found" message without touching the LLM.

3. **Unified 5-layer data model** — by normalizing all sources (BIM, products, regulations, requirements) to the same schema with `element_type_normalized` as the linking key, cross-layer matching is straightforward.

4. **Privacy-first design** — everything runs locally (FAISS, embedding model). No project BIM data is ever sent to the cloud unless the engineer explicitly enables Groq/Colab mode.

5. **Continuous learning loop** — user corrections directly feed the fine-tuning pipeline. The system literally gets smarter from engineer feedback.

6. **Dual LLM strategy** — Groq for everyday use (free, fast), self-hosted Colab model for domain-specific accuracy after fine-tuning.
