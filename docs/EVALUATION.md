# Evaluation — MNN-Pocket-0.3B-Logic-Teacher-soup46 (v1.0.0)

This document reports aggregate results on three fixed small evaluation sets used for release validation. It compares the upstream base model (`taobao-mnn/MNN-Pocket-0.3B-Base`) with the released model (`MNN-Pocket-0.3B-Logic-Teacher-soup46`), and reports the quantized GGUF tiers included in v1.0.0 alongside their same-tier Base comparison. Evaluation questions, reference answers, and per-item model outputs are not included in this release.

## 1. Evaluation regimes and RAG reference (open-book RAG vs closed-book, 重要)

The benchmarks in this release use two different evaluation regimes. They must not be conflated:

| Regime | Benchmarks / subsets | Protocol |
|---|---|---|
| **Open-book RAG (开卷 RAG)** | `eval150` · `fact` (`knowledge50`, 50 items), `clean43` (43 items), `clean41` (41 items) | At evaluation time, `retrieve(q,'vec',3,'full')` retrieves the top-3 passages from a locally curated Chinese Wikipedia corpus of **958,335 entries** (about 95.8万) and injects them into the system context (`sys_ctx`) before the model answers. `clean43` and `clean41` are clean factual subsets of the `eval150` knowledge items and follow the same open-book protocol. |
| **Closed-book (闭卷)** | `eval150` · `reason100` (100 items), `logic100` (100 items), `newtpl` (100 items) | Bare question answering with no retrieval context. |
| **Mixed (混合)** | `eval150` total (150 items) | Combined score = 50 open-book RAG `fact` items + 100 closed-book `reason100` items. It is not a purely closed-book score. |

**Open-book RAG reference components (data construction / evaluation references — not shipped with the model):**

- **Retrieval model:** **`BAAI/bge-m3`**. Local evaluation used a `text-embedding-bge-m3` service with **1024-dimensional** raw embeddings; the local index was **PCA-projected to 512 dimensions** and **int8-quantized**; top-**3** passages were retrieved per question.
- **Knowledge base:** locally curated Chinese Wikipedia corpus, **958,335 entries**, derived from **7 parquet shards (full)**. The exact Wikipedia dump date cannot be confirmed and is not asserted here.
- **Public links:** [BAAI/bge-m3 (Hugging Face)](https://huggingface.co/BAAI/bge-m3), [BAAI/bge-m3 (ModelScope)](https://modelscope.cn/models/BAAI/bge-m3), [Chinese Wikipedia](https://zh.wikipedia.org), [Wikimedia zhwiki dumps](https://dumps.wikimedia.org/zhwiki/).

**Important release-scope note:** this package contains model weights (safetensors and GGUF tiers), config, tokenizer, and chat template only. `BAAI/bge-m3` and the Chinese Wikipedia corpus are **not** in the model repository or release package; the package does **not** include the knowledge base, its index, or any retrieval service. Loading the GGUF or Transformers weights for ordinary chat (including all released quantized GGUF tiers) will not automatically retrieve from the knowledge base, so the open-book `fact` / `clean43` / `clean41` numbers must not be treated as closed-book or plain-chat results. Reproducing open-book `fact` / `clean` requires bringing your own document corpus and retrieval pipeline (a typical approach: chunk documents → embed and build an index → retrieve top-3 passages per question → inject the retrieved passages into the system context → generate → score with the same protocol).

## 2. Evaluation sets and scoring

| Set / subset | Regime | Size | What it measures | Main scores |
|---|---|---|---:|---|
| `logic100` | Closed-book (闭卷) | 100 items | Short Chinese logic items with controlled traps | `score` = correct items / 100 |
| `newtpl` | Closed-book (闭卷) | 100 items | Logic items written in unseen surface templates | `strict` = strict-match correct / 100; `fair` = lenient score / 100 |
| `eval150` · `fact` (`knowledge50`) | Open-book RAG (开卷) | 50 items | Knowledge/fact questions answered with top-3 retrieved passages in `sys_ctx` | `fact` = correct / 50 |
| `eval150` · `clean43` / `clean41` | Open-book RAG (开卷) | 43 / 41 items | Clean factual subsets of the `eval150` knowledge items, same open-book RAG protocol | correct counts / 43 and / 41 |
| `eval150` · `reason100` | Closed-book (闭卷) | 100 items | Reasoning items answered without retrieval | `reason` = correct / 100 |
| `eval150` total | Mixed (混合) | 150 items | 50 open-book RAG `fact` + 100 closed-book `reason100` | `total` = combined correct / 150 |

Additional definitions:

- **`newtpl fair`**: identical to strict accuracy except that on yes/no items, negated wording such as “not belong” / “cannot be” is normalized to “no” before comparing with the gold label. This reduces penalization for logically equivalent phrasing.
- **`clean43` / `clean41`**: curated clean factual subsets of 43 and 41 items drawn from the `eval150` knowledge items; they inherit the open-book RAG protocol of `fact` (top-3 retrieved passages from the 958,335-entry Chinese Wikipedia corpus injected into `sys_ctx` using `BAAI/bge-m3`-based retrieval).
- **Stability metrics** (per set): `cap` counts responses that reached the 400-character cap; `loops_gt0` counts responses where the loop detector fired; `repeat_gt03` counts responses with repeat ratio above 0.3; `avg_len` and `median_len` are response lengths in characters.
- **Base logic100 score** in the archived BF16 main table uses the archived primary baseline evaluation (60/100), not a later re-scored variant. The same-tier table in Section 4 uses the same-round llama.cpp native-template Base values instead; see Section 4 for details.

## 3. BF16 Base vs soup46 (archived primary results)

Primary archived BF16 results for v1.0.0:

| Set / subset | Regime | Metric | Base BF16 | soup46 BF16 | Difference |
|---|---|---|---:|---:|---:|
| `logic100` | Closed-book (闭卷) | Correct / 100 | 60 | **69** | +9 |
| `logic100` | Closed-book (闭卷) | `cap` / `loops>0` / `rep>.3` | 35 / 19 / 4 | **1 / 13 / 3** | −34 / −6 / −1 |
| `logic100` | Closed-book (闭卷) | `avg_len` / `median_len` (chars) | 409 / 391 | **304 / 304** | −105 / −87 |
| `newtpl` | Closed-book (闭卷) | `strict` / 100 | 50 | **65** | +15 |
| `newtpl` | Closed-book (闭卷) | `fair` / 100 | 66 | **66** | 0 |
| `newtpl` | Closed-book (闭卷) | `cap` / `loops>0` / `rep>.3` | 22 / 16 / 2 | **3 / 11 / 1** | −19 / −5 / −1 |
| `newtpl` | Closed-book (闭卷) | `avg_len` / `median_len` (chars) | 376 / 369 | **284 / 301** | −92 / −68 |
| `eval150` | Mixed (混合) | Total correct / 150 | 104 | **107** | +3 |
| `eval150` · `fact` | Open-book RAG (开卷) | `fact` / 50 | 36 | **38** | +2 |
| `eval150` · `reason` | Closed-book (闭卷) | `reason` / 100 | 68 | **69** | +1 |
| `eval150` · `clean43` | Open-book RAG (开卷) | `clean43` / 43 | 34 | **36** | +2 |
| `eval150` · `clean41` | Open-book RAG (开卷) | `clean41` / 41 | 33 | **36** | +3 |
| `eval150` · `fact` | Open-book RAG (开卷) | `cap` / `loops>0` / `rep>.3` / `avg_len` | 0 / 0 / 0 / 178 | **1 / 0 / 2 / 138** | +1 / 0 / +2 / −40 |
| `eval150` · `reason` | Closed-book (闭卷) | `cap` / `loops>0` / `rep>.3` / `avg_len` | 16 / 8 / 2 / 322 | **13 / 8 / 0 / 316** | −3 / 0 / −2 / −6 |
| `eval150` | Mixed (混合) | Overall `cap` / `loops>0` / `rep>.3` | 16 / 8 / 2 | **14 / 8 / 2** | −2 / 0 / 0 |
| `eval150` | Mixed (混合) | Overall `avg_len` / `median_len` (chars) | 274 / 233 | **257 / 213** | −17 / −20 |

Interpretation: BF16 soup46 improves closed-book logic accuracy (+9), closed-book strict new-template accuracy (+15), and the mixed-regime `eval150` total (+3: open-book RAG `fact` +2, closed-book `reason` +1), while reducing cap hits on `logic100` (35 → 1) and shortening average logic responses (409 → 304 characters). It is deliberately a balanced weight interpolation, not a uniformly stronger model: `newtpl fair`, for example, is unchanged at 66/100, and open-book `eval150 fact rep>.3` rises from 0 to 2. Open-book rows (`fact` / `clean43` / `clean41`) are not comparable to closed-book or plain-chat scores.

## 4. Quantized tiers and same-tier Base comparison

Three quantized GGUF tiers are included in v1.0.0: `Q8_0`, `Q4_K_M`, and `Q4_1` (files under `gguf/quantized/`; see `QUANTIZATION.md` for files, sizes, SHA256, and positioning). **Each tier's own measured results are reported below; BF16 scores must not be substituted for a quantized tier.**

### 4.1 soup46 tiers (own measured scores)

| Tier | logic100 (closed) | reason100 (closed) | fact (open-book RAG) | clean43 (open-book RAG) | clean41 (open-book RAG) | newtpl strict / fair (closed) | eval150 total (mixed) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **BF16 (baseline/preferred)** | 69 | 69 | 38 | 36 | 36 | 65 / 66 | 107 |
| **Q8_0 (recommended quantized)** | 73 | 72 | 37 | 35 | 35 | 57 / 59 | 109 |
| **Q4_K_M (4-bit size tier)** | 72 | 65 | 35 | 33 | 33 | 63 / 63 | 100 |
| **Q4_1 (compatibility tier)** | 67 | 68 | 33 | 32 | 31 | 57 / 58 | 101 |

Quantization retention (`Qx − soup46 BF16`): Q8_0 logic +4, reason +3, fact −1, clean43 −1, clean41 −1, newtpl strict/fair −8/−7, eval150 total +2; Q4_K_M logic +3, reason −4, fact −3, clean43 −3, clean41 −3, newtpl −2/−3, eval150 total −7; Q4_1 logic −2, reason −1, fact −5, clean43 −4, clean41 −5, newtpl −8/−8, eval150 total −6.

### 4.2 Same-tier Base comparison (same-round llama.cpp native-template harness)

Base and soup46 use their respective native chat templates (Base uses the Base model's native chat template; soup46 uses soup46 `chat_template.jinja`) under the same-round llama.cpp harness. The older archived Base BF16=104 result belongs to a different backend/environment and is **not mixed into this table**.

| Tier | Model | logic100 | reason100 | fact | clean43 | clean41 | newtpl strict / fair | eval150 total |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| BF16 | Base | 59 | 65 | 31 | 29 | 28 | 50 / 66 | 96 |
| BF16 | soup46 | 69 | 69 | 38 | 36 | 36 | 65 / 66 | 107 |
| Q8_0 | Base | 52 | 67 | 34 | 32 | 31 | 45 / 61 | 101 |
| Q8_0 | soup46 | 73 | 72 | 37 | 35 | 35 | 57 / 59 | 109 |
| Q4_K_M | Base | 64 | 62 | 30 | 28 | 28 | 40 / 55 | 92 |
| Q4_K_M | soup46 | 72 | 65 | 35 | 33 | 33 | 63 / 63 | 100 |
| Q4_1 | Base | 50 | 58 | 31 | 29 | 28 | 30 / 49 | 89 |
| Q4_1 | soup46 | 67 | 68 | 33 | 32 | 31 | 57 / 58 | 101 |

Same-tier difference (`soup46 − Base`, positive = soup46 better):

| Tier | logic100 | reason100 | fact | clean43 | clean41 | newtpl strict / fair | eval150 total |
|---|---:|---:|---:|---:|---:|---:|---:|
| BF16 | +10 | +4 | +7 | +7 | +8 | +15 / 0 | +11 |
| Q8_0 | +21 | +5 | +3 | +3 | +4 | +12 / **−2** | +8 |
| Q4_K_M | +8 | +3 | +5 | +5 | +5 | +23 / +8 | +8 |
| Q4_1 | +17 | +10 | +2 | +3 | +3 | +27 / +9 | +12 |

soup46 leads Base at every tier on logic100, reason100, fact, clean43, clean41, newtpl strict, and eval150 total. **The only exception is Q8_0 newtpl fair: soup46 59 vs Base 61 (−2)**; BF16 newtpl fair ties at 66 vs 66.

### 4.3 Stability of soup46 tiers (`cap` / `loops>0` / `rep>.3` / `avg_len` chars)

| Tier | logic100 | newtpl | eval150 · fact | eval150 · reason | eval150 overall |
|---|---|---|---|---|---|
| **BF16** | **1/13/3/304** | **3/11/1/284** | 1/0/2/138 | **13/8/0/316** | **14/8/2/257** |
| Q8_0 | 4/15/3/312 | 6/9/2/291 | 0/0/1/129 | 16/4/1/319 | 16/4/2/256 |
| Q4_K_M | 6/18/1/289 | 4/11/2/262 | 1/0/1/145 | 22/11/3/327 | 23/11/4/266 |
| Q4_1 | 4/11/4/278 | 3/8/1/290 | 3/0/2/131 | 14/4/3/308 | 17/4/5/249 |

Key stability changes vs soup46 BF16:

- **Q8_0:** logic100 `cap` 1→4, `loops>0` 13→15, avg 304→312; newtpl `cap` 3→6, `rep>.3` 1→2, avg 284→291 (loops 11→9 improves); reason100 `cap` 13→16, `rep>.3` 0→1, avg 316→319 (loops 8→4 improves); eval150 overall `cap` 14→16, `loops>0` 8→4; fact `rep>.3` 2→1, avg 138→129.
- **Q4_K_M:** logic100 `cap` 1→6, `loops>0` 13→18, avg 304→289; newtpl `cap` 3→4, `loops>0` 11（持平）, `rep>.3` 1→2, avg 284→262; reason100 `cap` 13→22, `loops>0` 8→11, `rep>.3` 0→3, avg 316→327; eval150 overall `cap` 14→23, `loops>0` 8→11, `rep>.3` 2→4, avg 257→266; fact `rep>.3` 2→1, avg 138→145.
- **Q4_1:** logic100 `loops>0` 13→11 improves, `rep>.3` 3→4, avg 304→278; newtpl `loops>0` 11→8 improves, `rep>.3` 1→1, avg 284→290; reason100 `loops>0` 8→4 improves, `rep>.3` 0→3, `cap` 13→14, avg 316→308; fact `cap` 1→3, avg 138→131; eval150 overall `cap` 14→17, `loops>0` 8→4, `rep>.3` 2→5, avg 257→249.

Base same-tier stability (`cap` / `loops>0` / `rep>.3` / `avg_len`) is recorded in `metrics.json` and `QUANTIZATION.md` (Base BF16 logic 36/19/3/413, newtpl 22/16/2/376, reason 15/9/2/312; Base Q8_0 logic 32/19/2/406; Base Q4_K_M logic 23/17/5/379; Base Q4_1 logic 30/18/4/373).

## 5. Measurement noise (±1 item)

Evaluation was repeated sequentially for BF16 soup46 under the same protocols:

| Metric | Regime | Primary archived result | Sequential rerun | Delta |
|---|---|---:|---:|---:|
| `logic100` | Closed-book (闭卷) | 69 | 69 | 0 |
| `newtpl strict` / `fair` | Closed-book (闭卷) | 65 / 66 | 65 / 66 | 0 / 0 |
| `eval150 total` | Mixed (混合) | 107 | 107 | 0 |
| `eval150 fact` | Open-book RAG (开卷) | 38 | 39 | +1 |
| `eval150 reason` | Closed-book (闭卷) | 69 | 68 | −1 |
| `eval150 clean43` | Open-book RAG (开卷) | 36 | 37 | +1 |
| `eval150 clean41` | Open-book RAG (开卷) | 36 | 37 | +1 |

A one-item change on these sets is within expected sampling/evaluation noise (including floating-point/backend ordering and decoding variability). Subset counts can move in opposite directions even when the `eval150` total is stable (107 → 107). The archived BF16 comparison table and model card use the primary archived results. Each quantized tier (Q8_0, Q4_K_M, Q4_1) was evaluated once over the full five-dimensional suite and not rerun; single-item ±1 variation is noise, but the 3–8 point regressions versus BF16 (e.g. Q8_0 newtpl −8/−7, Q4_K_M eval150 total −7, Q4_1 fact −5) exceed that range. `metrics.json` records both the BF16 rerun check and the quantized-tier results.

## 6. Caveats

- These are small fixed internal validation sets, not public leaderboards or comprehensive capability/safety evaluations.
- **Regime matters:** `eval150` total mixes open-book RAG knowledge (`fact` / `clean43` / `clean41`) with closed-book reasoning (`reason100`). Compare `fact` / `clean` only against setups that provide comparable retrieval, and compare `reason` / `logic100` / `newtpl` against closed-book setups. Do not present open-book numbers as closed-book or plain-chat results.
- **No retrieval bundled:** the release ships model weights (BF16 safetensors and GGUF tiers), tokenizer, template, and documentation — no knowledge base, index, or retrieval service. `BAAI/bge-m3` and the Chinese Wikipedia corpus are only data construction/evaluation references. Direct GGUF/Transformers chat without your own RAG is closed-book only; reproduce `fact` / `clean` with your own retrieval pipeline and the same scoring protocol.
- **Quantized tiers are not equivalent:** BF16 is the baseline/preferred tier; Q8_0 is recommended among quantized tiers with known `newtpl` and stability regressions; Q4_K_M and Q4_1 have larger accuracy/stability losses. See `QUANTIZATION.md`.
- Scores are sensitive to prompt template, generation parameters, backend, retrieval corpus/implementation, and exact evaluation code. Results on other prompts, datasets, languages, retrieval systems, or decoding settings may differ.
- Do not use single-item differences to claim superiority. Evaluate on your own target tasks before deployment.
- No evaluation items, answer keys, or model answer transcripts are redistributed in this package.

## 7. Attribution and license

The upstream base model `taobao-mnn/MNN-Pocket-0.3B-Base` is distributed under the Apache License 2.0. This release is an independent derivative and is not an official release of the upstream authors. See `../hf/LICENSE` and `../hf/NOTICE` (or the `LICENSE` and `NOTICE` files shipped with the package).
