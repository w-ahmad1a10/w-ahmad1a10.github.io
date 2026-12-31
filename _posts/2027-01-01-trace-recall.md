---
layout: post
title: "trace-recall — your agent's past, one search away"
description: "Local, private search over your coding-agent history. Your agent forgets — trace-recall remembers."
permalink: /blog/trace-recall.html
---

**Local. Private. Yours.**

Your coding agent forgets every fix the moment the old session leaves its context.
`trace-recall` indexes your own coding-agent history and lets any MCP-capable agent search it.

<figure>
  <img src="/images/trace-recall/slide-1-forgets.jpg" alt="Your agent forgets">
</figure>

<video controls preload="metadata" poster="/images/trace-recall/slide-1-forgets.jpg" style="width:100%;border-radius:8px;border:1px solid #262626;margin:8px 0 24px">
  <source src="/videos/trace-recall-explainer.mp4" type="video/mp4">
</video>

## The problem

A fix from two weeks ago is gone from the model's context. The note, the error, the file — all still sitting in an old session nobody reads.

<figure>
  <img src="/images/trace-recall/slide-2-two-weeks-ago.jpg" alt="2 weeks ago: illegal memory access">
</figure>

## How it works

1. **Read your sessions.** OpenCode's SQLite store (`opencode.db`, last 30 days) or Claude Code transcripts. Fork copies and duplicate episodes are deduplicated automatically.
2. **Retrieve with two methods.**
   - **BM25** — matches the exact words, error codes and identifiers.
   - **Embeddings** — `bge-small-en-v1.5` matches meaning.
   - **RRF** — the two ranked lists are fused into one ranking.

<figure>
  <img src="/images/trace-recall/slide-3-retrieval.jpg" alt="Two retrievers, one ranking">
</figure>

3. **Dedupe** — forked sessions copy the whole transcript, so identical episodes collapse to one.

<figure>
  <img src="/images/trace-recall/slide-4-dedupe.jpg" alt="Duplicate episodes removed">
</figure>

4. **Serve over MCP.** One tiny stdio server; Claude Code, OpenCode, Codex CLI, Antigravity and Pi all use the same one.

<figure>
  <img src="/images/trace-recall/slide-5-mcp.jpg" alt="One server, every agent">
</figure>

## Does it work?

On 60 hard, paraphrased queries over 2,730 real episodes:

| | nDCG@10 | Recall@10 | Recall@1 |
|---|---:|---:|---:|
| BM25 | 0.42 | 0.57 | 0.27 |
| Embeddings | 0.38 | 0.55 | 0.23 |
| **Hybrid (RRF)** | **0.48** | **0.67** | **0.32** |

<figure>
  <img src="/images/trace-recall/slide-6-results.jpg" alt="Hybrid wins">
</figure>

## Install

```bash
pip install "git+https://github.com/w-ahmad1a10/trace-recall.git[all]"

python -m trace_recall.cli index-opencode --index-dir .trace_index_opencode --backend st
python -m trace_recall.cli mcp-config --client claude
```

Paste the printed snippet into your agent's MCP config. Ask it to search past traces — the server searches every index it knows.

<figure>
  <img src="/images/trace-recall/slide-7-closing.jpg" alt="Local. Private. Yours.">
</figure>

- Repo: [github.com/w-ahmad1a10/trace-recall](https://github.com/w-ahmad1a10/trace-recall)
- Explainer video: [watch on the videos page](/videos/)
