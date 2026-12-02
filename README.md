<div align="center">

# Silica Sapiens

### Long-Context Narrative Intelligence & Local-First Creative AI Infrastructure

Open benchmarks, GPU inference tooling and continuity engines that let open-weight models
read, remember and verify book-length fiction — without unpublished manuscripts ever leaving the author's control.

[![Website](https://img.shields.io/badge/web-silicasapiens.dev-0b0f19?style=for-the-badge)](https://silicasapiens.dev)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-silica--sapiens-ffcc4d?style=for-the-badge)](https://huggingface.co/silica-sapiens)
[![License](https://img.shields.io/badge/license-Apache--2.0-3b82f6?style=for-the-badge)](https://www.apache.org/licenses/LICENSE-2.0)

</div>

---

## What we build

A 300k-word serialized novel is ~400k tokens of state: characters, relationships, timelines, world rules and voice.
Today only closed frontier APIs can hold that state, so authors either leak unpublished drafts to the cloud or give up
on AI help. We build the open stack that closes that gap:

```mermaid
flowchart LR
    M[Manuscript<br/>100k+ tokens] --> W[Sliding-window<br/>context assembly]
    W --> K[Continuity<br/>knowledge graph]
    K --> V[Voice-fidelity<br/>verifier]
    V --> G[Serverless GPU batch inference<br/>Modal · RunPod · vLLM · open weights]
    G --> R[Cited findings<br/>back to the author]
```

## Open source

| Repository | What it is |
|---|---|
| [**modal-longcontext-bench**](https://github.com/silica-sapiens/modal-longcontext-bench) | Serverless-GPU benchmark harness (Modal + vLLM, RunPod/OpenAI-compatible) for long-context narrative continuity — P/R/F1, false-alarm rate and citation accuracy, swept from native to 128k tokens |
| [**silica-continuity-kit**](https://github.com/silica-sapiens/silica-continuity-kit) | Local-first continuity checker for long-form fiction (characters, setting, timeline) over Ollama / any OpenAI-compatible endpoint |
| [**nosana-ollama-worker**](https://github.com/silica-sapiens/nosana-ollama-worker) | Long-context open-model inference worker for decentralized GPUs + TTFT / throughput / needle-recall benchmark |

## Open data

| Dataset | |
|---|---|
| [**longform-continuity-bench-v0**](https://huggingface.co/datasets/silica-sapiens/longform-continuity-bench-v0) | Hand-written bilingual (EN / 中文) minimal-pair benchmark: 48 samples, 11 contradiction categories, verbatim evidence spans. Apache-2.0 |

## Products

- **Editorial Engine** — cross-chapter continuity and style-consistency engine for long-form manuscripts.
- **MZX Writing Studio** — local-first, bring-your-own-key long-form writing workbench, built on the MZX writing platform.

## Company

Silica Sapiens LLC · Wyoming, USA · building in public with a ~8,000-follower creator & developer community on Bilibili.

📫 [yongliang@silicasapiens.dev](mailto:yongliang@silicasapiens.dev) · [founder@silicasapiens.dev](mailto:founder@silicasapiens.dev) · [LinkedIn](https://www.linkedin.com/in/%E6%B0%B8%E4%BA%AE-%E4%B8%81-106498453/)
