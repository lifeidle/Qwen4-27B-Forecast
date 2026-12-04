# Qwen4-27B Forecast

> Tracking the latest public clues and expected performance of Qwen4-27B — the 27B sweet spot, one 24GB card, an ongoing log.

[中文版 →](./README.md) ｜ [Qwen3.8 benchmark archive →](./docs/qwen3.8-benchmark-archive.en.md) ｜ [Evidence log →](./docs/qwen4-evidence-log.md)

**Focus**: latest news and expected quality of Qwen4-27B. The full Qwen3.8-27B benchmark record from the original repo is archived at [`docs/qwen3.8-benchmark-archive.en.md`](./docs/qwen3.8-benchmark-archive.en.md).

---

## Latest news (newest first)

> Grades: 🟢 primary ｜ 🟡 code clues/media ｜ 🔴 rumor/hoax
> Updated 2026-12-04. **27B weights still not released.**

| Time | News | Grade | Source |
|---|---|:---:|---|
| **Dec 4, 13:30** | **Qwen4-35B-A3B full specs**: 256 experts, 8 routed + 1 shared per layer; 35B language + 20B n-gram + 2B MTP; AA Intelligence Index 25, $0.55/task (1/6 of Qwen3.8-27B); Unsloth 3-bit needs 18GB RAM. Article explicitly says "35B shipped first, not the awaited 27B" | 🟢 | [Zhidongxi/Tencent](https://news.qq.com/rain/a/20261204A0925T00) |
| **Dec 4** | **Hugging Face official blog** "Welcome Qwen 4: Cutting-edge intelligence on-device" — no params, license, dates, or mention of 27B | 🟢 | [HF Blog](https://huggingface.co/blog/qwen4) |
| **Dec 4, 02:09 UTC** | Transformers **v5.26.0** released, Qwen4 / Qwen4 MoE stable, example checkpoint `Qwen/Qwen4-27B` | 🟢 | [GitHub Releases](https://github.com/huggingface/transformers/releases) |
| **Dec 3** | PR #51678 "Add qwen4" merged (vasqu, 20 commits / +6977 lines), adds `Qwen4ForCausalLM`, `Qwen4ForConditionalGeneration` | 🟢 | [PR #51678](https://github.com/huggingface/transformers/pull/51678) |
| **Dec 1** | Three Qwen4 variants in OpenVINO / SGLang / ROCm PRs: 4B, 27B (dense), 35B-A3B (MoE); 27B INT4 tested on Intel Arc Pro B70, logits match CPU FP32 | 🟡 | [AlexTech](https://www.alextech.ai/en/news/qwen4-spotted-in-three-variants-across-openvino-sglang-and-rocm) |
| **Nov 29** | X user @ItsmeAjayKV claimed "Qwen4-27B adopts Loop Transformer" — **fact-check rejected**: citation chain true, inference chain zero official evidence | 🔴 | [BestHub](https://besthub.dev/articles/qwen4-27b-loop-transformer-claim-fact-checking-the-viral-tweet-against-inkling-2-mini-7774071e017e) |
| **Nov 26** | "Qwen4-27B-Preview" on HF was a Rickroll hoax (100% Rick, 0% weights); 52 squat repos, zero real weights | 🔴 | [Toutiao](https://www.toutiao.com/article/7712380299459494410) |
| **Nov 16** | Qwen4-Max: 2.4T total / 71B active / 1M context, API-only; smaller open models "coming soon" | 🟢 | Official |
| **Oct 26** | Intel kernel PR #22 leaked 27B arch clues: 5120 hidden, 4-way residual, QSA, INT4; PR deleted (404 now) | 🟡 | [Huxiu/AI Frontline](https://www.huxiu.com/article/4900440.html) |
| **Sep 22** | Apsara Conference announced Qwen4 family, 27B listed as open-weight tier | 🟢 | Official keynote |

### Current assessment

Code support is fully in place (transformers v5.26.0); **only the weights are missing**. Today's open release was 35B-A3B (MoE), not 27B — whether 27B stays dense or changes architecture remains unconfirmed.

| Timeline | Evidence tiers |
|---|---|
| ![Timeline](./assets/qwen4-timeline.svg) | ![Evidence](./assets/qwen4-evidence-tiers.svg) |

---

## Expected specs: known vs speculated

> 🟢 official ｜ 🟡 code clues/reverse-engineering ｜ 🔴 unknown

![Specs](./assets/qwen4-spec-expectations.svg)

| Item | Qwen3.8-27B | Qwen4-27B expected | Grade |
|---|---|---|:---:|
| Architecture | Dense | Dense | 🟡 |
| Hidden size | 5120 | 5120 | 🟡 |
| Attention | GDN + standard | GDN + QSA sparse | 🟡 |
| Residual | Standard | 4-way HC + Sigmoid | 🟡 |
| MTP | — | native 4-token MTP | 🟡 |
| Context | 128K class | 1M class (speculated) | 🔴 |
| Multimodal | Text | Text + image + video | 🟢 |
| License | Apache 2.0 | Apache 2.0 (speculated) | 🔴 |
| INT4 VRAM | ~16GB | 16–24GB | 🟡 |

---

## VRAM estimate (theory, not official)

| Precision | Theoretical weights | With KV cache/activations | Consumer GPU |
|---|---:|---:|:---:|
| BF16 | ~54 GB | 60 GB+ | ❌ multi-GPU |
| FP8 | ~27 GB | 32 GB+ | ⚠️ pro card |
| INT8 | ~27 GB | 30 GB+ | ⚠️ pro card |
| INT4 | ~13.5 GB | 16–24 GB | ✅ single 24GB card |

**Kernel clue** (Intel PR #22, 8x Arc Pro B70, 32K input): TP2 FP8 cut first-token latency from 37.41s to 21.84s (-42%). This is kernel optimization data, **not model quality**.

---

## Watch sources

| Priority | Source | Where | What to watch |
|:---:|---|---|---|
| 1 | Hugging Face @Qwen | `huggingface.co/Qwen` | model card, weights, license |
| 2 | ModelScope | `modelscope.cn/organization/Qwen` | CN mirror, first drop |
| 3 | GitHub transformers | `github.com/huggingface/transformers` | new PRs, releases |
| 4 | Qwen blog | `qwenlm.github.io/blog` | official announcements |
| 5 | Reddit r/LocalLLaMA | — | community leads (verify) |

**Avoid**: 52 squat repos on HF, zero real weights; the "Qwen4-27B-Preview" page is a Rickroll.

---

## Doc index

- `docs/qwen4-evidence-log.md` — evidence ledger with grades
- `docs/qwen4-spec-expectations.md` — how each expectation was derived
- [`docs/qwen3.8-benchmark-archive.en.md`](./docs/qwen3.8-benchmark-archive.en.md) — previous-gen benchmark archive
- `assets/qwen4-*.svg` — Qwen4 tracking charts

---

> **Disclaimer**: This repo aggregates public information. No certainty is claimed about an unreleased model. All expectations carry evidence grades; do not make procurement decisions before official weights.
