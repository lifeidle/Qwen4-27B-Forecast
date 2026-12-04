# Qwen4-27B Forecast

> 从「代码线索」追踪到「实测数据」的单一信息源。
> 当前阶段：**观察期** · 最后更新：2026-12-04

**定位**：追踪 Qwen4-27B 的最新公开线索与预期表现；权重发布后切换为实测。上一代 Qwen3.8-27B 的完整实测记录已归档至 [`docs/qwen3.8-benchmark-archive.md`](./docs/qwen3.8-benchmark-archive.md)。

---

## 最新消息（倒序 · 最新在最上）

> 按时间从新到旧排列。等级：🟢 一手 ｜ 🟡 代码线索/媒体转述 ｜ 🔴 社区传闻/恶搞

| 时间 | 消息 | 等级 | 来源 |
|---|---|:---:|---|
| **12-04 13:30** | **35B-A3B 完整规格披露**：256 专家、每层 8 路由+1 共享；语言 35B + n-gram 20B + MTP 2B；AA 智能指数 25 分，单任务成本 0.55 美元（Qwen3.8-27B 的 1/6）；Unsloth 3-bit 量化 18GB 内存可跑。原文明确「率先开源的是 35B，而非开发者期待的 27B」 | 🟢 | [智东西/腾讯新闻](https://news.qq.com/rain/a/20261204A0925T00) |
| **12-04** | **Hugging Face 官方博客发文**《Welcome Qwen 4: Cutting-edge intelligence on-device》，主打端侧；**未公布任何参数、license、日期**，也未提 27B | 🟢 | [HF Blog](https://huggingface.co/blog/qwen4)（标题已核实，正文抓取受限） |
| **12-04 02:09 UTC** | Transformers **v5.26.0** 正式发布，Qwen4 / Qwen4 MoE 进入 stable，示例 checkpoint 为 `Qwen/Qwen4-27B` | 🟢 | [GitHub Releases](https://github.com/huggingface/transformers/releases) |
| **12-03** | PR #51678「Add qwen4」合并（vasqu，20 commits / +6977 行），新增 `Qwen4ForCausalLM`、`Qwen4ForConditionalGeneration` | 🟢 | [PR #51678](https://github.com/huggingface/transformers/pull/51678) |
| **12-01** | Qwen4 三档型号在 OpenVINO / SGLang / ROCm 的 PR 中被同时点名：4B、27B（dense）、35B-A3B（MoE）；27B 在 Intel Arc Pro B70 上 INT4 测试 logits 匹配 CPU FP32 | 🟡 | [AlexTech](https://www.alextech.ai/en/news/qwen4-spotted-in-three-variants-across-openvino-sglang-and-rocm) / [VQV](https://vqv.me/M6jQj) |
| **11-29** | X 用户 @ItsmeAjayKV 称「Qwen4-27B 采用 Loop Transformer」——**已被事实核查否证**：引用链（Inkling 2 Mini 数据）属实，但推断链零官方证据，且推文把 27B 误读成「270」 | 🔴 | [BestHub 核查](https://besthub.dev/articles/qwen4-27b-loop-transformer-claim-fact-checking-the-viral-tweet-against-inkling-2-mini-7774071e017e) |
| **11-26** | HF 出现「Qwen4-27B-Preview」页面，实为瑞克摇恶搞页（100% Rick, 0% 权重）；全站 52 个仓库皆为抢注，零真实权重 | 🔴 | [今日头条](https://www.toutiao.com/article/7712380299459494410) |
| **11-16** | Qwen4-Max 发布：2.4T 总参 / 71B 激活 / 1M 上下文，仅 API 闭源；预告中小模型「陆续开源」 | 🟢 | 官方公告 |
| **10-26** | Intel 内核 PR #22 泄露 27B 架构线索：5120 隐藏层 / 四路残差 / QSA / INT4；PR 后被删（现 404） | 🟡 | [虎嗅/AI前线](https://www.huxiu.com/article/4900440.html) |
| **09-22** | 云栖大会官宣 Qwen4 系列，27B 列为开源权重档 | 🟢 | 官方 Keynote |

**当前判断（12-04）**：27B 权重仍未发布。今天开源的是 35B-A3B 而非 27B，说明 Qwen4 首款开源型号走了 MoE 路线；27B 是否延续 dense、是否换架构，官方依旧没有定论。代码支持已就位，发布只差权重。

---

## 一、当前状态

```mermaid
stateDiagram-v2
    [*] --> 系列官宣: 2026-09-22
    系列官宣 --> 架构预览: 2026-08 / Qwen3.8-Flash-Next
    架构预览 --> 内核泄露: 2026-10-26 / PR #22
    内核泄露 --> Max发布: 2026-11-16 / 闭源 API
    Max发布 --> 框架支持: 2026-12-03 / PR #51678
    框架支持 --> 35B开源: 2026-12-04 / Apache 2.0
    35B开源 --> 27B权重发布: 等待中
    27B权重发布 --> 实测数据: 待开始
```

**一句话现状**：代码已就位、权重未发布。截至 2026-12-04，官方 Qwen 组织页没有任何 Qwen4-27B 模型卡或权重文件。

---

## 二、发布进度看板

![发布进度看板](assets/progress-board.svg)

```mermaid
flowchart LR
    A["系列官宣<br/>9/22"] --> B["内核泄露<br/>10/26"] --> C["Max 发布<br/>11/16"]
    C --> D["框架支持<br/>12/3"] --> E["35B 开源<br/>12/4"] --> F["27B 权重<br/>待发布"]
    F --> G["实测数据<br/>待开始"]
    style A fill:#d4edda,stroke:#28a745,color:#155724
    style B fill:#d4edda,stroke:#28a745,color:#155724
    style C fill:#d4edda,stroke:#28a745,color:#155724
    style D fill:#d4edda,stroke:#28a745,color:#155724
    style E fill:#d4edda,stroke:#28a745,color:#155724
    style F fill:#fff3cd,stroke:#ffc107,color:#856404
    style G fill:#f8d7da,stroke:#dc3545,color:#721c24
```

| 阶段 | 状态 | 证据强度 |
|---|:---:|:---:|
| 系列官宣（27B 列入开源档） | ✅ 完成 | 一手 |
| 架构预览（Qwen3.8-Flash-Next） | ✅ 完成 | 一手 |
| 内核代码泄露（Intel PR #22） | ✅ 完成 | 一手（已删，有存档） |
| Qwen4-Max 发布（闭源） | ✅ 完成 | 一手 |
| Transformers 支持合并 | ✅ 完成 | 一手 |
| 35B-A3B 开源 | ✅ 完成 | 一手 |
| **27B 权重发布** | ⏳ 进行中 | **无官方消息** |
| 官方模型卡 / license | ❌ 未开始 | — |
| 性能评测数据 | ❌ 未开始 | — |

---

## 三、消息时间线

![消息时间线](assets/timeline.svg)

```mermaid
timeline
    title Qwen4-27B 关键节点
    section 2026
        8月 : Qwen3.8-Flash-Next 发布 / Qwen4 架构预览
        9月22日 : 云栖大会官宣 Qwen4 系列 / 27B 列为开源档
        10月26日 : Intel 内核 PR #22 泄露 27B 架构线索 / 后被删
        11月16日 : Qwen4-Max 发布 / 2.4T 总参 / 仅 API
        11月26日 : HF 出现瑞克摇恶搞页 / 52 个抢注仓库
        12月3日 : transformers PR #51678 合并 / 示例指向 27B
        12月4日 : Qwen4-35B-A3B 正式开源 / 27B 仍缺席
```

---

## 四、规格预期：已知 vs 推测

> 图例：🟢 官方确认 ｜ 🟡 代码线索/社区推测 ｜ 🔴 未知

![规格预期对照](assets/spec-expectations.svg)

| 项目 | 上一代 Qwen3.8-27B | Qwen4-27B 预期 | 状态 |
|---|---|---|:---:|
| 参数规模 | 27B Dense | 27B Dense | 🟡 |
| 隐藏层维度 | 5120 | 5120 | 🟡 |
| 注意力 | GDN + 标准注意力 | GDN + QSA 稀疏注意力 | 🟡 |
| 残差结构 | 标准残差 | 四路 Hyper-Connections + Sigmoid 门控 | 🟡 |
| MTP | — | 原生 4-token MTP | 🟡 |
| 上下文 | 128K 级 | 1M 级（推测） | 🔴 |
| 多模态 | 文本 | 文本 + 图像 + 视频 | 🟢 |
| License | Apache 2.0 | 预计 Apache 2.0 | 🔴 |
| 量化后显存 | 4bit ≈ 16GB | 4bit ≈ 16–24GB | 🟡 |

🟢 来自 transformers v5.26.0 官方文档：`Qwen4ForConditionalGeneration` 处理图像与视频输入，示例 checkpoint 为 `Qwen/Qwen4-27B`。

🟡 来自 Intel PR #22（10 次提交、56 文件）与 llama.cpp 社区逆向分析。**PR 原文明确注明：未提供 QSA 权重，未完成端到端验证。**

---

## 五、显存需求估算

> ⚠️ 以下为理论估算 + 社区推测，**非官方数据**。实际以权重发布后的实测为准。

```mermaid
xychart-beta
    title "27B 参数模型显存理论下限（GB）"
    x-axis ["BF16", "FP8", "INT8", "INT4"]
    y-axis "显存 GB" 0 --> 60
    bar [54, 27, 27, 13.5]
    line [54, 27, 27, 13.5]
```

| 精度 | 理论权重占用 | 加 KV Cache / 激活后 | 消费级显卡可行性 |
|---|---:|---:|:---:|
| BF16 | ~54 GB | 60 GB+ | ❌ 需多卡 |
| FP8 | ~27 GB | 32 GB+ | ⚠️ 专业卡 |
| INT8 | ~27 GB | 30 GB+ | ⚠️ 专业卡 |
| INT4 | ~13.5 GB | 16–24 GB | ✅ 24G 单卡 |

**性能线索**（Intel PR #22，8 张 Arc Pro B70，32K 输入）：TP2 FP8 配置下首 token 延迟从 37.41s 降至 21.84s，降幅约 42%；INT4 接近。这是**内核优化数据，不是模型质量评测**。

---

## 六、消息可信度决策树

```mermaid
flowchart TD
    Q["看到一条 Qwen4-27B 消息"] --> A{"来源是谁?"}
    A -->|"Qwen 官方 / HF @Qwen / 魔搭"| B["✅ 一手可信"]
    A -->|"GitHub PR / 官方文档"| C["✅ 可核查"]
    A -->|"主流媒体转述"| D["⚠️ 需回溯原始来源"]
    A -->|"匿名帖 / 内容农场 / 聚合站"| E["❌ 默认存疑"]
    B --> F{"有权重文件?"}
    C --> F
    F -->|"有"| G["下载实测"]
    F -->|"无"| H["仅作线索记录"]
    style B fill:#d4edda,stroke:#28a745,color:#155724
    style C fill:#d4edda,stroke:#28a745,color:#155724
    style D fill:#fff3cd,stroke:#ffc107,color:#856404
    style E fill:#f8d7da,stroke:#dc3545,color:#721c24
```

---

## 七、证据构成

![证据分级](assets/evidence-tiers.svg)

```mermaid
pie title 当前流通消息的证据分布
    "一手已核实" : 5
    "媒体转述" : 4
    "社区推测" : 6
    "已证伪 / 恶搞" : 3
```

---

## 八、观测源清单

真权重只可能从这些地方出，按优先级排序：

| 优先级 | 源 | 地址 | 看什么 |
|:---:|---|---|---|
| 1 | Hugging Face @Qwen | `huggingface.co/Qwen` | 模型卡、权重文件、license |
| 2 | 魔搭社区 | `modelscope.cn/organization/Qwen` | 国内镜像、首发 |
| 3 | GitHub transformers | `github.com/huggingface/transformers` | 新 PR、release note |
| 4 | Qwen 官方博客 | `qwenlm.github.io/blog` | 正式公告、技术报告 |
| 5 | Reddit r/LocalLLaMA | — | 社区线索（需验证） |

**避坑**：HF 上搜 `Qwen4-27B` 有 52 个仓库，全是第三方抢注，零真实权重、零下载。所谓「Qwen4-27B-Preview」页面是瑞克摇恶搞页（"Never gonna Qwen you up"，跑分清一色 99.9）。

---

## 九、发布后转型清单

当 27B 权重正式发布，按此清单把本仓库从「观察期」切到「实测期」：

- [ ] 仓库描述改为实测定位（仓库名 `qwen4-27b-forecast` 保留）
- [ ] 仓库描述改为「Qwen4-27B 本地实测：部署 / 量化 / 性能 / 评测」
- [ ] README 替换为实测报告（删除本文的推测章节，保留时间线作为历史）
- [ ] 新增 `benchmarks/` 目录，存放跑分、显存占用、推理速度
- [ ] 新增 `quantization/` 目录，存放各精度实测与部署脚本
- [ ] 证据追踪日志归档到 `docs/archive/`

---

## 十、文档索引

- `docs/qwen4-evidence-log.md` — 逐条证据与可信度评级
- `docs/qwen4-spec-expectations.md` — 规格预期的推导过程
- [`docs/qwen3.8-benchmark-archive.md`](./docs/qwen3.8-benchmark-archive.md) — 上一代实测档案（原仓库内容）
- [`docs/qwen3.8-benchmark-archive.en.md`](./docs/qwen3.8-benchmark-archive.en.md) — English archive
- `assets/qwen4-*.svg` — Qwen4 追踪图表

---

> **免责声明**：本仓库聚合公开信息，不对未发布模型做任何确定性承诺。所有「预期」均标注证据等级，官方发布前请勿据此安排生产或采购决策。
