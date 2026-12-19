# Quantization — MNN-Pocket-0.3B-Logic-Teacher-soup46 (v1.0.0)

This page documents the quantized GGUF tiers included in v1.0.0: file list, per-tier measured scores, stability changes versus BF16, same-tier Base comparison, and selection guidance. All quantized files are conversions of the released BF16 soup46 weights using the same `llama-quantize` settings; no retraining or re-evaluation with a different prompt/protocol was performed for this page.

## 1. Files and positioning

All GGUFs live under `gguf/` (the three quantized tiers are in `gguf/quantized/`). Every tier uses the same architecture and chat template (`gguf/chat_template.jinja`). **Each tier has its own measured scores; do not use BF16 scores as a substitute for a quantized tier.**

| Tier | File | Bytes | Size vs BF16 | SHA256 | Positioning |
|---|---|---:|---:|---|---|
| **BF16** | `MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf` | 608,214,016 | 100% | `d15b96051444641c8c7aebcdfdb6dbea7bd641139850e424d613d70a98c74ff6` | **Baseline / preferred tier** |
| **Q8_0** | `quantized/MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q8_0.gguf` | 324,361,216 | 53.3% | `f45f58fe6939f06ca8d1e5084d17b67fe296d336ef6f9bda6c439b25f6ea3a66` | **Recommended quantized tier** — smaller download, but `newtpl` and stability regress vs BF16 |
| **Q4_K_M** | `quantized/MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q4_K_M.gguf` | 233,693,184 | 38.4% | `3dad2b5964186c9985ace6a0e785ceb265e877d0f1ec2d2d68fd22b8460e9096` | **4-bit size tier** — noticeable accuracy/stability loss vs BF16 |
| **Q4_1** | `quantized/MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q4_1.gguf` | 217,586,688 | 35.8% | `65de81233b3a40db9c028a2a2fc95b82276c0fc0bfc91d07c8bb4d767ab0dd93` | **Compatibility tier** — compatibility reference only; multiple regressions vs BF16 |

Quantization method: standard llama.cpp `llama-quantize` conversions from the BF16 GGUF (types `Q8_0`, `Q4_K_M`, `Q4_1`; no importance matrix, no retraining). Integrity for all files is listed in `gguf/SHA256SUMS.txt` (quantized paths are relative, e.g. `quantized/...`).

## 2. Evaluation setup and regimes

- **Harness:** the same llama.cpp-based five-dimensional suite for all tiers: `logic100`, `newtpl`, and full `eval150` (fact/knowledge50, reason100, clean43, clean41, caps, loops>0, rep>.3, average length), greedy decoding (`temperature=0`, `max_tokens=400`), same context/parallel settings, same scripts. Each tier was evaluated once over the full suite.
- **Open-book vs closed-book:** `logic100`, `reason100`, and `newtpl` are **closed-book** (no retrieval). `eval150` `fact` (`knowledge50`) and `clean43`/`clean41` are **open-book RAG**; `eval150` total is **mixed** (50 open-book fact + 100 closed-book reason).
- **Open-book RAG reference components (not included in this release):** retrieval model **`BAAI/bge-m3`** — local evaluation used a `text-embedding-bge-m3` service with **1024-dimensional** raw embeddings, a local index **PCA-projected to 512 dimensions** and **int8-quantized**, retrieving **top-3** passages; knowledge base = locally curated Chinese Wikipedia corpus of **958,335 entries from 7 parquet shards (full)**; the exact dump date cannot be confirmed and is not asserted. Public links: [BAAI/bge-m3 (Hugging Face)](https://huggingface.co/BAAI/bge-m3), [BAAI/bge-m3 (ModelScope)](https://modelscope.cn/models/BAAI/bge-m3), [Chinese Wikipedia](https://zh.wikipedia.org), [Wikimedia zhwiki dumps](https://dumps.wikimedia.org/zhwiki/). These components are references for data construction/evaluation only and are not in the model repositories. No knowledge base, index, or retrieval service is shipped; plain GGUF/Transformers chat is closed-book. Reproducing open-book `fact`/`clean` needs your own corpus and index (chunk documents → embed/index → retrieve top-3 → inject into the system context → generate → score with the same protocol).
- **Same-tier comparison / template note:** Base and soup46 comparisons use the same-round llama.cpp native-template harness: Base family uses the Base model's native chat template; soup46 family uses soup46 `chat_template.jinja`. Within each family, BF16 and all three quantized tiers use the same template and protocol. The older archived Base BF16=104 result (logic100 60, etc.) belongs to a different backend/environment and is **not mixed into the tables below**.

## 3. Accuracy results

Regime labels: logic100/reason100/newtpl = closed-book; fact/clean43/clean41 = open-book RAG; eval150 total = mixed.

| Model | Tier | logic100 | reason100 | fact (/50) | clean43 (/43) | clean41 (/41) | newtpl strict / fair | eval150 total (/150) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Base | BF16 | 59 | 65 | 31 | 29 | 28 | 50 / 66 | 96 |
| Base | Q8_0 | 52 | 67 | 34 | 32 | 31 | 45 / 61 | 101 |
| Base | Q4_K_M | 64 | 62 | 30 | 28 | 28 | 40 / 55 | 92 |
| Base | Q4_1 | 50 | 58 | 31 | 29 | 28 | 30 / 49 | 89 |
| **soup46** | **BF16 (baseline)** | **69** | **69** | **38** | **36** | **36** | **65 / 66** | **107** |
| **soup46** | **Q8_0** | **73** | **72** | 37 | 35 | 35 | 57 / 59 | **109** |
| **soup46** | **Q4_K_M** | **72** | 65 | 35 | 33 | 33 | 63 / 63 | 100 |
| **soup46** | **Q4_1** | 67 | 68 | 33 | 32 | 31 | 57 / 58 | 101 |

### 3.1 Same-tier difference: soup46 − Base (positive = soup46 better)

| Tier | logic100 | reason100 | fact | clean43 | clean41 | newtpl strict / fair | eval150 total |
|---|---:|---:|---:|---:|---:|---:|---:|
| BF16 | +10 | +4 | +7 | +7 | +8 | +15 / 0 | +11 |
| Q8_0 | +21 | +5 | +3 | +3 | +4 | +12 / **−2** | +8 |
| Q4_K_M | +8 | +3 | +5 | +5 | +5 | +23 / +8 | +8 |
| Q4_1 | +17 | +10 | +2 | +3 | +3 | +27 / +9 | +12 |

**Same-tier conclusion:** soup46 leads Base at every tier on logic100, reason100, fact, clean43, clean41, newtpl strict, and eval150 total. **The only exception is Q8_0 newtpl fair: soup46 59 vs Base 61 (−2)**; BF16 newtpl fair ties at 66 vs 66.

### 3.2 Quantization retention: Qx − same-model BF16 (negative = regression)

| Model / tier | logic100 | reason100 | fact | clean43 | clean41 | newtpl strict / fair | eval150 total |
|---|---:|---:|---:|---:|---:|---:|---:|
| soup46 Q8_0 − BF16 | +4 | +3 | −1 | −1 | −1 | **−8 / −7** | +2 |
| soup46 Q4_K_M − BF16 | +3 | −4 | −3 | −3 | −3 | −2 / −3 | **−7** |
| soup46 Q4_1 − BF16 | −2 | −1 | −5 | −4 | −5 | **−8 / −8** | **−6** |
| Base Q8_0 − BF16 | −7 | +2 | +3 | +3 | +3 | −5 / −5 | +5 |
| Base Q4_K_M − BF16 | +5 | −3 | −1 | −1 | 0 | −10 / −11 | −4 |
| Base Q4_1 − BF16 | −9 | −7 | 0 | 0 | 0 | −20 / −17 | −7 |

## 4. Stability and response length

Cells are `cap / loops>0 / rep>.3 / avg_len_chars` (numbers of responses, and average response length in characters).

| Model / tier | logic100 | newtpl | eval150 · fact | eval150 · reason | eval150 overall |
|---|---|---|---|---|---|
| Base BF16 | 36/19/3/413 | 22/16/2/376 | 2/0/2/187 | 15/9/2/312 | 17/9/4/270 |
| Base Q8_0 | 32/19/2/406 | 25/19/2/382 | 0/0/0/171 | 18/10/2/318 | 18/10/2/269 |
| Base Q4_K_M | 23/17/5/379 | 31/20/3/397 | 1/0/1/204 | 18/7/2/298 | 19/7/3/267 |
| Base Q4_1 | 30/18/4/373 | 32/20/2/415 | 3/0/1/286 | 23/12/4/330 | 26/12/5/315 |
| **soup46 BF16** | **1/13/3/304** | **3/11/1/284** | 1/0/2/138 | **13/8/0/316** | **14/8/2/257** |
| soup46 Q8_0 | 4/15/3/312 | 6/9/2/291 | 0/0/1/129 | 16/4/1/319 | 16/4/2/256 |
| soup46 Q4_K_M | 6/18/1/289 | 4/11/2/262 | 1/0/1/145 | 22/11/3/327 | 23/11/4/266 |
| soup46 Q4_1 | 4/11/4/278 | 3/8/1/290 | 3/0/2/131 | 14/4/3/308 | 17/4/5/249 |

### Stability changes of soup46 quantized tiers vs soup46 BF16

- **Q8_0:** logic100 `cap` 1→4, `loops>0` 13→15, avg 304→312; newtpl `cap` 3→6, `rep>.3` 1→2, avg 284→291 (loops 11→9 improves); reason100 `cap` 13→16, `rep>.3` 0→1, avg 316→319 (loops 8→4 improves); eval150 overall `cap` 14→16, `loops>0` 8→4; fact `rep>.3` 2→1, avg 138→129.
- **Q4_K_M:** logic100 `cap` 1→6, `loops>0` 13→18, avg 304→289; newtpl `cap` 3→4, `loops>0` 11（持平）, `rep>.3` 1→2, avg 284→262; reason100 **`cap` 13→22, `loops>0` 8→11, `rep>.3` 0→3**, avg 316→327; eval150 overall **`cap` 14→23, `loops>0` 8→11, `rep>.3` 2→4**, avg 257→266; fact `rep>.3` 2→1, avg 138→145.
- **Q4_1:** logic100 `loops>0` 13→11 improves, `rep>.3` 3→4, avg 304→278; newtpl `loops>0` 11→8 improves, `rep>.3` 1→1, avg 284→290; reason100 `loops>0` 8→4 improves, **`rep>.3` 0→3**, `cap` 13→14, avg 316→308; fact `cap` 1→3, avg 138→131; eval150 overall `cap` 14→17, `loops>0` 8→4, **`rep>.3` 2→5**, avg 257→249.

## 5. Selection guidance

- **BF16 — baseline / preferred:** best overall accuracy and stability among soup46 tiers; use this by default.
- **Q8_0 — recommended quantized tier (~53% size):** choose when download size matters; logic/reason/eval150 total are higher than BF16, but **`newtpl` drops 8/7 points (strict/fair)** and cap/loop/repetition stability worsens as listed above. Not a free replacement for BF16.
- **Q4_K_M — 4-bit size tier (~38% size):** reason100 −4, eval150 total −7, fact/clean −3, newtpl fair −3; reason/eval150 stability clearly degrades. Not recommended as a default.
- **Q4_1 — compatibility tier (~36% size):** fact −5, clean43 −4, clean41 −5, newtpl −8/−8, eval150 total −6; compatibility reference only, not recommended as a default.

All four tiers were evaluated once per benchmark with greedy decoding (`temperature=0`, `max_tokens=400`). Single-item ±1 differences are evaluation/decoding noise, but the 3–8 point regressions reported above exceed that noise range. Open-book RAG rows (`fact`/`clean43`/`clean41`) are not comparable to closed-book or plain-chat results. See `EVALUATION.md` and `metrics.json` for full BF16 protocols, noise checks, and machine-readable numbers.
