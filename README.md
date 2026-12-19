---
license: apache-2.0
language:
- zh
- en
library_name: transformers
pipeline_tag: text-generation
base_model: taobao-mnn/MNN-Pocket-0.3B-Base
tags:
- mnn-pocket
- logic
- reasoning
- knowledge-qa
- edge
- small-language-model
- gguf
---

# MNN-Pocket-0.3B-Logic-Teacher-soup46

**Version v1.0.0** · Chinese short-logic & knowledge-QA · 0.3B-class research model

> **非官方衍生版本 / Unofficial derivative.** This model is modified, fine-tuned, and weight-interpolated from `taobao-mnn/MNN-Pocket-0.3B-Base`. It is **not** an official release of taobao-mnn, the MNN project, or the MNN-Pocket authors, and it is not endorsed by them. 本模型基于 `taobao-mnn/MNN-Pocket-0.3B-Base` 修改、微调并做权重融合，**并非** taobao-mnn / MNN 作者官方版本，也不代表原作者立场。

- **Author:** hao
- **Repositories:** [Hugging Face 主模型](https://huggingface.co/lhaody/MNN-Pocket-0.3B-Logic-Teacher-soup46) · [Hugging Face GGUF](https://huggingface.co/lhaody/MNN-Pocket-0.3B-Logic-Teacher-soup46-GGUF) · [ModelScope 主模型](https://www.modelscope.cn/models/dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46) · [ModelScope GGUF](https://www.modelscope.cn/models/dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46-GGUF) · [GitHub](https://github.com/newlhaody00/MNN-Pocket-0.3B-Logic-Teacher-soup46)
- **License:** Apache License 2.0 (full text in `LICENSE`; attribution in `NOTICE`)
- **Suggested external name:** `MNN-Pocket-0.3B-Logic-Teacher-soup46`
- **Release version:** `v1.0.0`

---

## 中文

### 1. 简介

`MNN-Pocket-0.3B-Logic-Teacher-soup46` 是一个约 0.3B 参数（约 3 亿参数）的中文短逻辑与知识问答研究模型，面向端侧/本地小模型实验、短逻辑推理演示和知识问答测试。它沿用上游 `MNN-Pocket-0.3B` 的模型结构（Qwen3 风格，28 层，隐藏维度 896），发布权重为 BF16 safetensors，并提供 BF16 GGUF 与三档量化 GGUF（`Q8_0` / `Q4_K_M` / `Q4_1`）供 llama.cpp 使用。

### 2. 版本与制作方式

- **版本：** `v1.0.0`。
- **底座：** `taobao-mnn/MNN-Pocket-0.3B-Base`（Apache-2.0）。
- **制作路线：** 在同一个 Base 底座上，通过参数高效微调（LoRA 适配器，随后合并回底座权重）以及自蒸馏 / replay 数据训练，得到逻辑微调分支（`v8`）与自蒸馏/replay 分支（`merged_selfdistill`）。本版本不是直接拿其中某一个单模型发布，而是在两组同架构权重上做线性插值：

  `W(soup46) = 0.54 × merged_logic_teacher_v8 + 0.46 × merged_selfdistill`

- **“甜点”版本：** `soup46` 是权重插值比例扫描中在逻辑、推理、知识准确率与输出稳定性之间最均衡的版本（54% : 46%）。
- **没有做的事：** 没有更换更大的底座模型，没有改变网络结构，也不是全参数重训；插值在公共 BF16 张量上完成（310 个公共张量），不包含额外训练阶段。
- **交付格式：** BF16 safetensors（Transformers 格式）与 llama.cpp GGUF（BF16 基准档 608,214,016 字节；另有 `gguf/quantized/` 下的 Q8_0、Q4_K_M、Q4_1 三档，均使用随附 `chat_template.jinja`）。
- **量化档定位（重要）：** **BF16 为基准/首选**；**Q8_0 为推荐量化档**（体积约 53%，但 `newtpl` 与稳定性较 BF16 有回退）；**Q4_K_M 为 4-bit 体积档**（约 38%，推理/总分与稳定性下降）；**Q4_1 为兼容档**（约 36%，多项准确率回退，仅作兼容对照）。各档必须按自身实测成绩解读，不能用 BF16 分数代替；完整对比见第 4 节与 `docs/QUANTIZATION.md`。

### 3. 用途与局限

**适用场景**

- 中文短逻辑题、真假判断、简单关系推理的教学演示或原型验证。
- 中文常识 / 知识问答的小模型研究基线。
- 0.3B 级端侧/本地部署实验、llama.cpp 与 Transformers 推理流程验证，以及权重插值、自蒸馏数据配方的复现研究。

**不适用场景（重要）**

- **非高风险用途。** 不要用于医疗、法律、金融、安全或其他会影响人身/财产/权利的高风险决策。
- 不适合高精度事实检索、长程复杂数学、复杂代码生成、长上下文推理或需要严格一致性的生产任务。
- 模型未经专门的安全对齐，可能生成错误、过时、有偏见、不完整或不当内容；任何实际使用都应有人工复核和领域防护。
- 模型能力继承自 0.3B 级上游底座及本项目的实验配方，不能假定其具备超出评测范围的能力。

**评测口径（开卷 RAG vs 闭卷，重要）与噪声说明**

- **开卷 RAG 成绩与参照组件：** `eval150` 的知识类 `fact`（`knowledge50`，50 题）及其干净知识子集 `clean43`、`clean41` 为**开卷 RAG** 成绩。评测时使用 `retrieve(q,'vec',3,'full')` 从约 95.8 万条（958,335 条）中文维基百科语料检索 top-3 片段，将结果注入系统上下文（`sys_ctx`）后作答。**检索/语料参照组件（不随模型仓库分发）：** 检索模型为 **`BAAI/bge-m3`**；本机评测使用 `text-embedding-bge-m3` 服务、原始 **1024 维**向量，本地索引经 **PCA 降至 512 维、int8 量化**，检索 **top-3**。知识库为本地整理的中文维基百科语料，**958,335 条，来自 7 个 parquet shards（full）**；无法确认具体 dump 日期，本文不声明日期。公开链接：[BAAI/bge-m3（Hugging Face）](https://huggingface.co/BAAI/bge-m3)、[BAAI/bge-m3（ModelScope）](https://modelscope.cn/models/BAAI/bge-m3)、[中文维基百科](https://zh.wikipedia.org)、[Wikimedia 中文维基 dumps](https://dumps.wikimedia.org/zhwiki/)。
- **闭卷成绩：** `eval150` 的 `reason100`（100 题）、`logic100`（100 题）与 `newtpl`（100 题）为**闭卷裸答**成绩（不提供检索上下文）。
- **混合总分：** `eval150` 总分（150 题）是**混合口径**：开卷 `fact` 50 题 + 闭卷 `reason100` 100 题；不能把它当作纯闭卷成绩。
- **重要提示：** `BAAI/bge-m3` 与中文维基语料仅是数据构建/评测参照，**不在模型仓库或发布包中**；本发布包只包含模型权重、配置、tokenizer 与对话模板，**不包含知识库、索引或检索服务**。直接加载 GGUF / Transformers 裸聊是闭卷模式，不会自动带入知识库；开卷 `fact` / `clean43` / `clean41` 数字依赖上述检索设置，不能当作闭卷或裸聊成绩。复现开卷 `fact` / `clean` 需自备语料并建索引（通用步骤：文档切块 → 向量化建索引 → 按问题检索 top-3 片段 → 注入系统上下文后生成 → 用同一口径判分）。
- 以下成绩来自三套固定小型内部评测集（`logic100`、`newtpl`、`eval150`），题量小，不等同于全面的能力或安全评测；评测原题、标准答案与逐题输出不随本发布提供。
- 主表使用归档主评测结果。对 soup46 做独立顺序复跑时，`logic100` 69、`newtpl` 65/66、`eval150` 总正确 107 均不变；`eval150` 子集出现 `fact` 39（+1）、`reason` 68（−1）、`clean43` 37（+1）、`clean41` 37（+1）。**单题级别 ±1 的波动属于评测/采样噪声**，不应过度解读。
- 结果会随 prompt 模板、生成参数（采样/贪心、最大长度）、推理后端、检索语料/实现和精确评测实现而变化。请在自己的目标任务上重新验证。

### 4. 评测摘要（Base 对比 soup46）

完整口径、稳定性指标定义与复跑记录见随发布文档 `docs/EVALUATION.md`、`docs/metrics.json` 与量化专页 `docs/QUANTIZATION.md`。

| 评测 | 口径 | 指标 | Base | soup46 v1.0.0 | 变化 |
|---|---|---|---:|---:|---:|
| `logic100` | 闭卷 | 正确 / 100 | 60 | **69** | +9 |
| `newtpl` | 闭卷 | strict 正确 / 100 | 50 | **65** | +15 |
| `newtpl` | 闭卷 | fair 正确 / 100 | 66 | **66** | 0 |
| `eval150` | 混合（开卷 `fact` 50 + 闭卷 `reason100` 100） | 总正确 / 150 | 104 | **107** | +3 |
| `eval150` · `fact`（`knowledge50`） | 开卷 RAG | 正确 / 50 | 36 | **38** | +2 |
| `eval150` · `reason`（`reason100`） | 闭卷 | 正确 / 100 | 68 | **69** | +1 |
| `eval150` · `clean43` | 开卷 RAG | 正确 / 43 | 34 | **36** | +2 |
| `eval150` · `clean41` | 开卷 RAG | 正确 / 41 | 33 | **36** | +3 |

稳定性与输出长度（`cap` = 答到 400 字上限题数；`loops>0` = 检测到循环题数；`rep>.3` = 重复度超过阈值题数；均长为字符数）：

| 评测 | 口径 | Base：cap / loops>0 / rep>.3 / 均长 | soup46：cap / loops>0 / rep>.3 / 均长 |
|---|---|---|---|
| `logic100` | 闭卷 | 35 / 19 / 4 / 409 | **1 / 13 / 3 / 304** |
| `newtpl` | 闭卷 | 22 / 16 / 2 / 376 | **3 / 11 / 1 / 284** |
| `eval150` · `fact` | 开卷 RAG | 0 / 0 / 0 / 178 | 1 / 0 / 2 / 138 |
| `eval150` · `reason` | 闭卷 | 16 / 8 / 2 / 322 | **13 / 8 / 0 / 316** |

简评：soup46 在闭卷逻辑（+9）、闭卷新模板严格判分（+15）以及混合口径 `eval150` 总分（+3；其中开卷 RAG `fact` +2、闭卷 `reason` +1）上优于 Base，并显著减少了逻辑题写到上限的比例（35 → 1）与平均长度（409 → 304 字）；但它是均衡取舍而非全面提升（例如闭卷 `newtpl` fair 持平 66，开卷 `eval150 fact` 的 `rep>.3` 为 2 而非 0）。**开卷 RAG 的 `fact` / `clean43` / `clean41` 行不能与闭卷或直接加载模型的裸聊成绩直接比较。**

#### 4.1 量化档实测与同档 Base 对照（同轮 llama.cpp 原生模板 harness）

**各量化档自身实测成绩（不是 BF16 分数；口径同上：开卷 RAG / 闭卷 / 混合）：**

| 档位（定位） | logic100（闭卷） | reason100（闭卷） | fact（开卷 RAG） | clean43 / clean41（开卷 RAG） | newtpl 严/宽（闭卷） | eval150 总（混合） | 较 BF16（logic/reason/fact/clean43/clean41/newtpl严/宽/总） |
|---|---:|---:|---:|---:|---:|---:|---|
| **BF16（基准/首选）** | 69 | 69 | 38 | 36 / 36 | 65 / 66 | 107 | —（基准） |
| **Q8_0（推荐量化档，约 53% 体积）** | 73 | 72 | 37 | 35 / 35 | 57 / 59 | 109 | +4 / +3 / −1 / −1 / −1 / −8 / −7 / +2 |
| **Q4_K_M（4-bit 体积档，约 38%）** | 72 | 65 | 35 | 33 / 33 | 63 / 63 | 100 | +3 / −4 / −3 / −3 / −3 / −2 / −3 / −7 |
| **Q4_1（兼容档，约 36%）** | 67 | 68 | 33 | 32 / 31 | 57 / 58 | 101 | −2 / −1 / −5 / −4 / −5 / −8 / −8 / −6 |

**各档较 BF16 的回退与稳定性变化：**

- **Q8_0（推荐量化档）：** 体积 324,361,216 字节（BF16 的约 53%）；logic100 +4、reason100 +3、eval150 总 +2，但 **`newtpl` 严/宽 −8/−7**，fact −1、clean43/41 各 −1；稳定性回退：logic100 `cap` 1→4、`loops>0` 13→15、均长 304→312；reason100 `cap` 13→16、`rep>.3` 0→1（`loops>0` 8→4 改善）；newtpl `cap` 3→6、`rep>.3` 1→2；eval150 总体 `cap` 14→16。
- **Q4_K_M（4-bit 体积档）：** 体积 233,693,184 字节（约 38%）；reason100 −4、**eval150 总 −7**，fact/clean 各 −3、newtpl 严/宽 −2/−3（logic100 +3）；稳定性明显变差：reason100 `cap` 13→22、`loops>0` 8→11、`rep>.3` 0→3；eval150 总体 `cap` 14→23、`loops>0` 8→11、`rep>.3` 2→4；logic100 `cap` 1→6、`loops>0` 13→18。
- **Q4_1（兼容档）：** 体积 217,586,688 字节（约 36%）；**fact −5、clean43 −4、clean41 −5、newtpl 严/宽 −8/−8、eval150 总 −6**，logic100 −2、reason100 −1；reason100 `rep>.3` 0→3，eval150 总体 `rep>.3` 2→5，fact `cap` 1→3；仅作兼容对照。

**同档 Base vs soup46（同一轮 llama.cpp 原生模板 harness）：** 在 BF16、Q8_0、Q4_K_M、Q4_1 四个档位中，soup46 的 logic100、reason100、fact、clean43、clean41、newtpl strict 与 eval150 总分均高于 Base；**唯一例外是 Q8_0 的 `newtpl` fair：soup46 59 对 Base 61（−2）**（BF16 fair 为 66 vs 66 持平）。同档 Base 实测（顺序：logic/reason/fact/clean43/clean41/newtpl严/宽/总）：BF16 `59/65/31/29/28/50/66/96`、Q8_0 `52/67/34/32/31/45/61/101`、Q4_K_M `64/62/30/28/28/40/55/92`、Q4_1 `50/58/31/29/28/30/49/89`。更早归档旧口径 Base BF16=104（logic100 60 等）属另一评测后端/环境，**不与本表混比**；完整同档差值、量化保留度与稳定性表见 `docs/QUANTIZATION.md`。

**选择建议：** **BF16 为基准/首选**；需要更小体积时可选 **Q8_0**（推荐量化档，约 53% 体积），但须接受 `newtpl` 与稳定性回退；**Q4_K_M** 仅作 4-bit 体积档、**Q4_1** 仅作兼容档，均不建议作为默认替代。量化档与 BF16 各点均只跑一次完整五维，单题 ±1 属噪声，但上述 3–8 分退步超出噪声范围。

### 5. 快速开始

**方式 A：llama.cpp（推荐；BF16 首选，量化档按需）**

从 GGUF 发布包获取 `MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf`（基准/首选）与 `chat_template.jinja`，放在同一目录后运行。使用量化档时，从 `gguf/quantized/` 取对应文件并把 `-m` 指向它（模板不变）。以下启动方式均为**闭卷裸聊**（不包含检索）；如需开卷知识问答，请在调用模型前自行接入检索增强（RAG）流程，将检索片段注入系统上下文。

```bash
./llama-server \
  -m MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf \
  --chat-template-file chat_template.jinja \
  --jinja -c 16384 --parallel 8 -t 6
```

要点：

- `--chat-template-file chat_template.jinja --jinja`：强制使用本模型配套的 ChatML 风格模板，避免模板不一致导致答非所问。
- `-c 16384 --parallel 8`：服务上下文 16384、8 个并行槽位；训练/评测时最大序列长度为 2048，更长上下文未做质量验证。
- `-t 6`：CPU 线程数示例；可按机器调整。如使用 GPU offload，可自行加 `-ngl`。
- 命令默认仅本机监听；如需调整监听设置，只在受信环境中开放并加访问控制，切勿直接暴露到公网。
- 单轮命令行对话：

```bash
./llama-cli \
  -m MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf \
  --chat-template-file chat_template.jinja \
  --jinja -c 16384 -t 6 --temp 0
```

**量化 GGUF（按需，位于 `gguf/quantized/`）：** 三档量化文件与 BF16 使用同一架构和模板，只需替换 `-m`；例如推荐量化档 Q8_0：

```bash
./llama-server \
  -m quantized/MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q8_0.gguf \
  --chat-template-file chat_template.jinja \
  --jinja -c 16384 --parallel 8 -t 6
```

Q8_0 是推荐量化档（约 53% 体积），但 `newtpl` 与稳定性较 BF16 有回退；Q4_K_M 为 4-bit 体积档、Q4_1 为兼容档，请按第 4 节实测成绩选用，默认仍推荐 BF16。

**方式 B：Transformers（可选）**

需要 `torch`、`transformers`（以及使用 `device_map="auto"` 时的 `accelerate`）。将 `model_id` 替换为实际模型仓库 ID 或本地模型目录：

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(
    model_id, device_map="auto", dtype="bfloat16"
)

messages = [
    {"role": "system", "content": "你是一个简洁、准确的中文助手。"},
    {"role": "user", "content": "所有玫瑰都是花，有些花很快凋谢，所以有些玫瑰很快凋谢。这个推理正确吗？"},
]
prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
with torch.no_grad():
    output = model.generate(**inputs, max_new_tokens=256, do_sample=False)
print(tokenizer.decode(output[0][inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

### 6. 模型与文件说明

- **架构：** `Qwen3ForCausalLM`，28 层，隐藏维度 896，14 个注意力头 / 2 个 KV 头，`head_dim=64`，FFN 中间维度 2560，词表 65,536，`tie_word_embeddings=true`，BF16，约 3 亿参数。
- **上下文：** 配置中位置编码上限 40,960；训练/评测最大序列长度 2048；GGUF 示例使用 16384 上下文，超出训练长度的行为未验证。

| 文件 | 说明 |
|---|---|
| `config.json` | 模型架构与超参数 |
| `generation_config.json` | 默认生成配置（EOS/PAD） |
| `model.safetensors` | BF16 模型权重（约 605.7 MB） |
| `tokenizer.json` | 分词器词表与合并规则 |
| `tokenizer_config.json` | 分词器配置 |
| `chat_template.jinja` | 对话模板（**llama.cpp 需显式传入 `--chat-template-file` 与 `--jinja`**） |
| `LICENSE` | Apache License 2.0 全文 |
| `NOTICE` | 衍生关系与上游署名说明 |
| `SHA256SUMS.txt` | 本仓库文件 SHA256 校验值 |

GGUF 发布包（`gguf/` 目录；与 `hf/` 共用同一模型仓库或分仓库发布均可）包含：

- **基准/首选 BF16：** `MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf`（608,214,016 字节）。
- **量化档（`quantized/`）：** `MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q8_0.gguf`（324,361,216 字节，推荐量化档）、`MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q4_K_M.gguf`（233,693,184 字节，4-bit 体积档）、`MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q4_1.gguf`（217,586,688 字节，兼容档）。
- **通用文件：** `chat_template.jinja`、`LICENSE`、`NOTICE`、`README.md`、`SHA256SUMS.txt`（校验和覆盖 4 个 GGUF 及模板/文档/许可文件，量化档使用 `quantized/...` 相对路径）。

### 7. 许可、衍生关系与致谢

- 本发布沿用 **Apache License 2.0**；完整许可文本见 `LICENSE`，修改说明与署名见 `NOTICE`。
- 上游底座：[`taobao-mnn/MNN-Pocket-0.3B-Base`](https://huggingface.co/taobao-mnn/MNN-Pocket-0.3B-Base)（Apache-2.0）。感谢 MNN 与 MNN-Pocket 团队开源底座模型与工具链。
- 本发布是独立衍生版本，与上游作者无隶属或背书关系；上游名称与商标仅用于如实说明来源。
- 使用者应自行遵守 Apache-2.0 及适用法律法规，并对下游使用负责。

### 8. 作者与仓库地址

- 作者 / Author: hao
- Hugging Face: [lhaody/MNN-Pocket-0.3B-Logic-Teacher-soup46](https://huggingface.co/lhaody/MNN-Pocket-0.3B-Logic-Teacher-soup46)
- ModelScope: [dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46](https://www.modelscope.cn/models/dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46)
- GitHub: [newlhaody00/MNN-Pocket-0.3B-Logic-Teacher-soup46](https://github.com/newlhaody00/MNN-Pocket-0.3B-Logic-Teacher-soup46)

---

## English

### 1. Overview

`MNN-Pocket-0.3B-Logic-Teacher-soup46` is a ~0.3B-parameter (about 300M parameters) research model for short Chinese logic problems and knowledge question answering. It targets small-model experiments, local/edge demos, and lightweight evaluation. It keeps the upstream Qwen3-style architecture (28 layers, hidden size 896) and is released as BF16 safetensors plus llama.cpp GGUF files: the BF16 baseline and three quantized tiers (`Q8_0`, `Q4_K_M`, `Q4_1`).

### 2. Version and construction

- **Version:** `v1.0.0`.
- **Base model:** `taobao-mnn/MNN-Pocket-0.3B-Base` (Apache-2.0).
- **Recipe:** Starting from the same base, parameter-efficient supervised fine-tuning (LoRA adapters, later merged into base weights) plus self-distilled/replay data training produced two fine-tuned branches: a logic-teacher branch (`v8`) and a self-distillation branch (`merged_selfdistill`). This release is a weight-space linear interpolation of those two same-architecture branches:

  `W(soup46) = 0.54 × merged_logic_teacher_v8 + 0.46 × merged_selfdistill`

- **“Sweet spot” version:** `soup46` (54% : 46%) is the balanced interpolation chosen from a weight-interpolation ratio scan for logic, reasoning, knowledge accuracy, and output stability.
- **What it is not:** It does **not** use a larger base model, change the architecture, or perform full-parameter retraining. Interpolation is performed over shared BF16 tensors (310 shared tensors); there is no additional training stage.
- **Formats:** BF16 safetensors for Transformers and llama.cpp GGUF (BF16 baseline, 608,214,016 bytes; plus quantized `Q8_0`, `Q4_K_M`, `Q4_1` under `gguf/quantized/`; all use the bundled `chat_template.jinja`).
- **Quantized tier positioning (important):** **BF16 is the baseline / preferred tier**. **Q8_0 is the recommended quantized tier** (about 53% of BF16 size, but `newtpl` and stability regress versus BF16). **Q4_K_M is the 4-bit size tier** (about 38%, with accuracy and stability regressions). **Q4_1 is the compatibility tier** (about 36%, with several accuracy regressions; compatibility reference only). Each tier has its own measured scores — do not substitute BF16 numbers for a quantized tier. See Section 4 and `docs/QUANTIZATION.md`.

### 3. Intended use and limitations

**Intended use**

- Chinese short logic problems, yes/no judgment, simple relational reasoning demos, and prototyping.
- Research baseline for small-model Chinese knowledge QA.
- Local/edge 0.3B deployment experiments, llama.cpp/Transformers integration checks, and research on weight interpolation and self-distillation/replay recipes.

**Out of scope and limitations**

- **Not for high-risk use.** Do not use for medical, legal, financial, safety, or other decisions affecting people, property, or rights.
- Not suitable for high-precision fact retrieval, long-form complex math, complex code generation, long-context reasoning, or production tasks needing strict reliability.
- The model has not been specially safety-aligned. It may produce incorrect, outdated, biased, incomplete, or inappropriate content. Use human review and domain safeguards.
- Capabilities are bounded by the 0.3B-class base model and the experimental recipe; do not assume abilities beyond the evaluated scope.

**Evaluation regimes (open-book RAG vs closed-book, important) and noise note**

- **Open-book RAG scores and reference components (not shipped with the model):** `fact` (`knowledge50`, 50 items) and its clean knowledge subsets `clean43` and `clean41` in `eval150` are **open-book RAG scores**. At evaluation time, `retrieve(q,'vec',3,'full')` retrieves top-3 passages from a locally curated Chinese Wikipedia corpus of **958,335 entries** (about 95.8万) and injects them into the system context (`sys_ctx`) before answering. **Reference components for data construction/evaluation:** retrieval model **`BAAI/bge-m3`**; local evaluation used a `text-embedding-bge-m3` service with **1024-dimensional** raw embeddings, a local index projected by **PCA to 512 dimensions** and **int8-quantized**, retrieving **top-3** passages. Knowledge base: locally curated Chinese Wikipedia corpus, **958,335 entries from 7 parquet shards (full)**; the exact dump date cannot be confirmed and is not asserted here. Public links: [BAAI/bge-m3 (Hugging Face)](https://huggingface.co/BAAI/bge-m3), [BAAI/bge-m3 (ModelScope)](https://modelscope.cn/models/BAAI/bge-m3), [Chinese Wikipedia](https://zh.wikipedia.org), [Wikimedia zhwiki dumps](https://dumps.wikimedia.org/zhwiki/).
- **Closed-book scores:** `reason100` (100 items) in `eval150`, `logic100` (100 items), and `newtpl` (100 items) are **closed-book, no-retrieval** scores.
- **Mixed total:** the `eval150` total (150 items) uses a **mixed regime**: open-book `fact` (50 items) + closed-book `reason100` (100 items). Do not treat it as a purely closed-book score.
- **Important:** `BAAI/bge-m3` and the Chinese Wikipedia corpus are references for data construction/evaluation only and are **not in the model repository or release package**. This release contains model weights, config, tokenizer, and chat template only — it does **not** include the knowledge base, index, or retrieval service. Loading the GGUF / Transformers model for plain chat is closed-book and will not automatically retrieve; the open-book `fact` / `clean43` / `clean41` numbers depend on this retrieval setup and must not be treated as closed-book or plain-chat results. Reproducing open-book `fact` / `clean` requires your own corpus and index (typical steps: chunk documents → embed and build an index → retrieve top-3 passages per question → inject into the system context → generate → score with the same protocol).
- Results come from three small fixed internal validation sets (`logic100`, `newtpl`, `eval150`). They are not a comprehensive capability or safety evaluation, and evaluation questions, gold answers, and per-item generations are not included in this release.
- The main table uses the archived primary results. In an independent sequential rerun of soup46, `logic100` 69, `newtpl` 65/66, and `eval150` total 107 were unchanged; `eval150` subsets moved to `fact` 39 (+1), `reason` 68 (−1), `clean43` 37 (+1), `clean41` 37 (+1). **Single-item ±1 variation is evaluation/decoding noise** and should not be over-interpreted.
- Scores depend on prompt template, decoding settings (greedy/sampling, max length), inference backend, retrieval corpus/implementation, and exact evaluation code. Re-validate on your own tasks.

### 4. Evaluation summary (Base vs soup46)

Full definitions, stability metrics, and rerun details are available in the accompanying release documents `docs/EVALUATION.md`, `docs/metrics.json`, and the quantization page `docs/QUANTIZATION.md`.

| Benchmark | Regime | Metric | Base | soup46 v1.0.0 | Change |
|---|---|---|---:|---:|---:|
| `logic100` | Closed-book (闭卷) | Correct / 100 | 60 | **69** | +9 |
| `newtpl` | Closed-book (闭卷) | Strict correct / 100 | 50 | **65** | +15 |
| `newtpl` | Closed-book (闭卷) | Fair correct / 100 | 66 | **66** | 0 |
| `eval150` | Mixed (open-book `fact` 50 + closed-book `reason100` 100) | Total correct / 150 | 104 | **107** | +3 |
| `eval150` · `fact` (`knowledge50`) | Open-book RAG (开卷) | Correct / 50 | 36 | **38** | +2 |
| `eval150` · `reason` (`reason100`) | Closed-book (闭卷) | Correct / 100 | 68 | **69** | +1 |
| `eval150` · `clean43` | Open-book RAG (开卷) | Correct / 43 | 34 | **36** | +2 |
| `eval150` · `clean41` | Open-book RAG (开卷) | Correct / 41 | 33 | **36** | +3 |

Stability and response length (`cap` = number of 400-character cap hits; `loops>0` = responses triggering the loop detector; `rep>.3` = repeat ratio above 0.3; average length in characters):

| Benchmark | Regime | Base: cap / loops>0 / rep>.3 / avg len | soup46: cap / loops>0 / rep>.3 / avg len |
|---|---|---|---|
| `logic100` | Closed-book (闭卷) | 35 / 19 / 4 / 409 | **1 / 13 / 3 / 304** |
| `newtpl` | Closed-book (闭卷) | 22 / 16 / 2 / 376 | **3 / 11 / 1 / 284** |
| `eval150` · `fact` | Open-book RAG (开卷) | 0 / 0 / 0 / 178 | 1 / 0 / 2 / 138 |
| `eval150` · `reason` | Closed-book (闭卷) | 16 / 8 / 2 / 322 | **13 / 8 / 0 / 316** |

In short, soup46 improves closed-book logic (+9), closed-book strict new-template accuracy (+15), and the mixed-regime `eval150` total (+3: open-book RAG `fact` +2, closed-book `reason` +1), while sharply reducing logic cap hits (35 → 1) and average response length (409 → 304 characters). It is a balanced trade-off, not a uniform gain: closed-book `newtpl` fair is unchanged at 66, and open-book `eval150 fact` has `rep>.3` of 2 instead of 0. **The open-book RAG rows (`fact` / `clean43` / `clean41`) must not be compared directly with closed-book scores or plain-chat results from loading the model alone.**

#### 4.1 Quantized tiers and same-tier Base comparison (same-round llama.cpp native-template harness)

**Each quantized tier's own measured scores (not BF16 scores; same regimes: open-book RAG / closed-book / mixed):**

| Tier (positioning) | logic100 (closed) | reason100 (closed) | fact (open-book RAG) | clean43 / clean41 (open-book RAG) | newtpl strict / fair (closed) | eval150 total (mixed) | Change vs BF16 (logic/reason/fact/clean43/clean41/newtpl strict/fair/total) |
|---|---:|---:|---:|---:|---:|---:|---|
| **BF16 (baseline / preferred)** | 69 | 69 | 38 | 36 / 36 | 65 / 66 | 107 | — (baseline) |
| **Q8_0 (recommended quantized tier, ~53% size)** | 73 | 72 | 37 | 35 / 35 | 57 / 59 | 109 | +4 / +3 / −1 / −1 / −1 / −8 / −7 / +2 |
| **Q4_K_M (4-bit size tier, ~38%)** | 72 | 65 | 35 | 33 / 33 | 63 / 63 | 100 | +3 / −4 / −3 / −3 / −3 / −2 / −3 / −7 |
| **Q4_1 (compatibility tier, ~36%)** | 67 | 68 | 33 | 32 / 31 | 57 / 58 | 101 | −2 / −1 / −5 / −4 / −5 / −8 / −8 / −6 |

**Regressions and stability changes versus BF16:**

- **Q8_0 (recommended quantized tier):** 324,361,216 bytes (about 53% of BF16); logic100 +4, reason100 +3, eval150 total +2, but **`newtpl` strict/fair −8/−7**, fact −1, clean43/clean41 −1 each. Stability: logic100 `cap` 1→4, `loops>0` 13→15, average length 304→312; reason100 `cap` 13→16, `rep>.3` 0→1 (`loops>0` 8→4 improves); newtpl `cap` 3→6, `rep>.3` 1→2; eval150 overall `cap` 14→16.
- **Q4_K_M (4-bit size tier):** 233,693,184 bytes (about 38%); reason100 −4, **eval150 total −7**, fact/clean −3 each, newtpl strict/fair −2/−3 (logic100 +3). Stability clearly degrades: reason100 `cap` 13→22, `loops>0` 8→11, `rep>.3` 0→3; eval150 overall `cap` 14→23, `loops>0` 8→11, `rep>.3` 2→4; logic100 `cap` 1→6, `loops>0` 13→18.
- **Q4_1 (compatibility tier):** 217,586,688 bytes (about 36%); **fact −5, clean43 −4, clean41 −5, newtpl strict/fair −8/−8, eval150 total −6**; logic100 −2, reason100 −1. Stability: reason100 `rep>.3` 0→3, eval150 overall `rep>.3` 2→5, fact `cap` 1→3; compatibility reference only.

**Same-tier Base vs soup46 (same-round llama.cpp native-template harness):** across BF16, Q8_0, Q4_K_M, and Q4_1, soup46 is higher than Base on logic100, reason100, fact, clean43, clean41, newtpl strict, and eval150 total. **The only exception is Q8_0 `newtpl` fair: soup46 59 vs Base 61 (−2)** (BF16 fair ties at 66 vs 66). Same-tier Base results (logic/reason/fact/clean43/clean41/newtpl strict/fair/total): BF16 `59/65/31/29/28/50/66/96`; Q8_0 `52/67/34/32/31/45/61/101`; Q4_K_M `64/62/30/28/28/40/55/92`; Q4_1 `50/58/31/29/28/30/49/89`. An older archived Base BF16=104 result (logic100 60, etc.) comes from a different backend/environment and **is not mixed into this table**; full same-tier deltas, retention, and stability tables are in `docs/QUANTIZATION.md`.

**Selection guidance:** **BF16 is the baseline / preferred tier.** For smaller downloads, **Q8_0** is the recommended quantized tier (~53% size), accepting the `newtpl` and stability regressions. **Q4_K_M** is the 4-bit size tier and **Q4_1** is the compatibility tier; neither is recommended as a default replacement for BF16. Each tier was evaluated once over the full five-dimensional suite; ±1 item variation is noise, while the 3–8 point regressions above exceed noise.

### 5. Quick start

**Option A: llama.cpp (recommended; BF16 preferred, quantized tiers optional)**

Place `MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf` (baseline / preferred) and `chat_template.jinja` in the same directory, then run. For a quantized tier, take the matching file from `gguf/quantized/` and point `-m` to it (same template). The launch commands below are **closed-book plain chat without retrieval**; for open-book knowledge QA, connect your own retrieval-augmented generation (RAG) pipeline before calling the model and inject retrieved passages into the system context.

```bash
./llama-server \
  -m MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf \
  --chat-template-file chat_template.jinja \
  --jinja -c 16384 --parallel 8 -t 6
```

- `--chat-template-file chat_template.jinja --jinja` forces the bundled ChatML-style template to avoid format mismatch.
- `-c 16384 --parallel 8` serves a 16384 context with 8 parallel slots; training/evaluation used a maximum sequence length of 2048, and quality at longer contexts has not been validated.
- `-t 6` is an example CPU thread count; tune it for your machine, and add `-ngl` if using GPU offload.
- The command listens locally by default. If you change the listening settings, keep the endpoint on trusted networks and add access controls; do not expose it directly to the public internet.
- One-shot CLI chat:

```bash
./llama-cli \
  -m MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf \
  --chat-template-file chat_template.jinja \
  --jinja -c 16384 -t 6 --temp 0
```

**Quantized GGUF (optional, under `gguf/quantized/`):** the three quantized files share the same architecture and template; only `-m` changes. Example for the recommended quantized tier Q8_0:

```bash
./llama-server \
  -m quantized/MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q8_0.gguf \
  --chat-template-file chat_template.jinja \
  --jinja -c 16384 --parallel 8 -t 6
```

Q8_0 is the recommended quantized tier (~53% size) but has `newtpl` and stability regressions versus BF16; Q4_K_M is the 4-bit size tier and Q4_1 is the compatibility tier. Choose by the measured results in Section 4; BF16 remains the default recommendation.

**Option B: Transformers (optional)**

Requires `torch`, `transformers`, and `accelerate` if using `device_map="auto"`. Replace `model_id` with the final repository ID or a local model directory:

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(
    model_id, device_map="auto", dtype="bfloat16"
)

messages = [
    {"role": "system", "content": "你是一个简洁、准确的中文助手。"},
    {"role": "user", "content": "所有玫瑰都是花，有些花很快凋谢，所以有些玫瑰很快凋谢。这个推理正确吗？"},
]
prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)
inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
with torch.no_grad():
    output = model.generate(**inputs, max_new_tokens=256, do_sample=False)
print(tokenizer.decode(output[0][inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

### 6. Model and files

- **Architecture:** `Qwen3ForCausalLM`, 28 layers, hidden size 896, 14 attention heads / 2 KV heads, `head_dim=64`, intermediate size 2560, vocabulary 65,536, `tie_word_embeddings=true`, BF16, ~300M parameters.
- **Context:** config `max_position_embeddings=40960`; training/evaluation max sequence length 2048; GGUF examples serve 16384 context, behavior beyond the training length is unvalidated.

| File | Description |
|---|---|
| `config.json` | Model architecture and hyperparameters |
| `generation_config.json` | Default generation config (EOS/PAD) |
| `model.safetensors` | BF16 model weights (~605.7 MB) |
| `tokenizer.json` | Tokenizer vocabulary and merges |
| `tokenizer_config.json` | Tokenizer configuration |
| `chat_template.jinja` | Chat template (**required in llama.cpp via `--chat-template-file` + `--jinja`**) |
| `LICENSE` | Full Apache License 2.0 text |
| `NOTICE` | Derivative relationship and upstream attribution |
| `SHA256SUMS.txt` | SHA256 checksums for the files in this repository |

The GGUF package (`gguf/` folder; may be uploaded with the main repository or as its own repository) contains:

- **BF16 baseline / preferred:** `MNN-Pocket-0.3B-logic-teacher-v8-soup46-bf16.gguf` (608,214,016 bytes).
- **Quantized tiers (`quantized/`):** `MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q8_0.gguf` (324,361,216 bytes, recommended quantized tier), `MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q4_K_M.gguf` (233,693,184 bytes, 4-bit size tier), `MNN-Pocket-0.3B-Logic-Teacher-soup46-v1.0.0-Q4_1.gguf` (217,586,688 bytes, compatibility tier).
- **Shared files:** `chat_template.jinja`, `LICENSE`, `NOTICE`, `README.md`, `SHA256SUMS.txt` (checksums cover all four GGUFs plus template/documentation/license files, using `quantized/...` relative paths).

### 7. License, attribution, and acknowledgments

- Released under the **Apache License 2.0**; see `LICENSE` for the full terms and `NOTICE` for modification and attribution details.
- Upstream base: [`taobao-mnn/MNN-Pocket-0.3B-Base`](https://huggingface.co/taobao-mnn/MNN-Pocket-0.3B-Base) (Apache-2.0). Thanks to the MNN and MNN-Pocket teams for the open base model and tooling.
- This is an independent derivative and is not affiliated with or endorsed by the upstream authors. Upstream names are used only for factual attribution.
- Users are responsible for complying with Apache-2.0 and applicable laws and for their downstream use.

### 8. Author and repositories

- Author: hao
- Hugging Face: [lhaody/MNN-Pocket-0.3B-Logic-Teacher-soup46](https://huggingface.co/lhaody/MNN-Pocket-0.3B-Logic-Teacher-soup46)
- ModelScope: [dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46](https://www.modelscope.cn/models/dyang00/MNN-Pocket-0.3B-Logic-Teacher-soup46)
- GitHub: [newlhaody00/MNN-Pocket-0.3B-Logic-Teacher-soup46](https://github.com/newlhaody00/MNN-Pocket-0.3B-Logic-Teacher-soup46)
