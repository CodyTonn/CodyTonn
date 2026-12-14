# AI Engineer

I train and fine-tune large language models across the full training lifecycle, and build agents that can retrieve context, use tools, remember prior work, and coordinate across tasks.

<div>
<a href="https://ghfind.com/u/codytonn?ref=badge">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/codytonn?theme=dark&lang=zh" />
    <img src="https://ghfind.com/api/card/mini/codytonn?theme=light&lang=zh" alt="GitHub Roast 评分卡" width="440" />
  </picture>
</a>
</div>

<p>
  <a href="https://huggingface.co/CodyTonn"><img src="./assets/hugging-face.svg" width="194" height="56" align="middle" alt="Hugging Face · @CodyTonn" /></a>
  &ensp;
  <a href="https://github.com/CodyTonn/CodyTonn/issues"><img src="./assets/ask-for-me.svg" width="166" height="56" align="middle" alt="Ask for me · GitHub Issues" /></a>
</p>

## LLM Engineering

- **Model architecture** — Familiar with DeepSeek-V3’s Multi-head Latent Attention (MLA) and expert routing, Qwen3’s dense and mixture-of-experts (MoE) variants, and LFM2’s hybrid of gated short convolutions and grouped-query attention (GQA). I compare these designs through their KV-cache footprint, expert communication, and prefill and decoding costs.
- **Pre-training** — Build causal language modeling pipelines around corpus filtering and deduplication, tokenizer and data-mixture choices, sequence packing, and distributed training. Track validation loss, tokens per second, and memory use to distinguish data, optimization, and systems bottlenecks.
- **Mid-training** — Continue training from a base checkpoint with targeted domain data mixed with general data. Compare against the base checkpoint on both domain and general evaluations to measure adaptation and regressions.
- **Post-training** — Prepare instruction data for SFT, chosen/rejected response pairs for DPO, and reward functions for PPO or GRPO. Evaluate checkpoints on held-out tasks and check reward gains against actual task quality.

I’ve studied all the books on [Sebastian Raschka’s books page](https://sebastianraschka.com/books/), including his from-scratch work on language models and model reasoning.

## Agent Engineering

- **Agent workflows and multi-agent orchestration** — Task decomposition, routing, and handoffs between agents.
- **Retrieval and memory** — RAG, context engineering, and persistent memory across sessions.
- **Tool integration** — Connecting agents to tools and data sources through the Model Context Protocol (MCP).

## Software Engineering

- **Python** is my primary language for model training, agent development, data pipelines, and developer tooling.
- **Java** is my secondary language for backend development.

## Open Source

- [MFS](https://github.com/zilliztech/mfs) — A file-like interface for searching and navigating agent context across code, docs, and data.
- [MemSearch](https://github.com/zilliztech/memsearch) — Searchable Markdown memory for AI agents.

Outside of work, I enjoy War Thunder and flying FPV drones.
