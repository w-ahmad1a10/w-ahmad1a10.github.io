---
layout: post
title: "trace-recall — your agent's past, one search away"
description: "Local, private search over your coding-agent history. Your agent forgets — trace-recall remembers."
permalink: /blog/trace-recall.html
---

**Local. Private. Yours.**

Have you ever wondered why your coding agent keeps getting stuck on the same
problem — a small fix you had to point out to it, even though it had already
solved that exact thing last Thursday? Or maybe the answer is buried in yet
another Markdown file.

Why does this happen? An agent has a finite memory. It cannot remember
everything. What if it had the ability to look into the past?

**Trace-Recall gives it that ability.**

<figure>
  <img src="/images/trace-recall/slide-1-forgets.jpg" alt="Your agent forgets — a fix from two weeks ago is gone from its context">
</figure>

<video controls preload="metadata" poster="/images/trace-recall/slide-1-forgets.jpg" style="width:100%;border-radius:8px;border:1px solid #262626;margin:8px 0 24px">
  <source src="/videos/trace-recall-explainer.mp4" type="video/mp4">
</video>

## The problem

A fix from two weeks ago is gone from the model's context. The note, the
error, the file — all still sitting in an old session nobody reads.

Every time an agent solves something — a CUDA misalignment, a dataloader
bug, the right training flag — the solution disappears into a session that
the model will never see again. Two weeks later, the same error shows up and
the agent starts from zero.

Each of these repeated problems halts progress, delays verification results,
and kills iteration speed. Why waste time solving the same problem again and
again?

<figure>
  <img src="/images/trace-recall/slide-2-two-weeks-ago.jpg" alt="Two weeks ago: illegal memory access — where was it fixed?">
</figure>

## Why not just put it in Markdown files?

Because it bloats your agent's context. Why give the agent a solution to a
problem that might never occur again, and waste half its context window on it?

Trace-Recall lets the agent recall the fix at the right moment. It saves time
and keeps the context clean.

## What does Trace-Recall do?

Trace-Recall reads your local coding-agent history and turns it into small
**episodes**: problem → errors → files → fix. Each episode is indexed in two
ways — **BM25** for exact words, error codes and identifiers, and
**embeddings** for meaning. The two ranked lists are fused with **RRF**
(Reciprocal Rank Fusion) into one ranking.

Forked sessions copy the whole transcript, so identical episodes are
deduplicated automatically.

Everything runs through one tiny **stdio MCP server**. Any MCP-capable
harness can use it — Claude Code, OpenCode, Codex CLI, Antigravity, Pi. One
server, one index, every agent.

That also means agents can search **across harnesses**. Codex solved a problem
on Monday; OpenCode can find the answer two weeks later.

## Example: the bug that vanished

**Monday — Codex.** A custom CUDA kernel passes every test. But inside the
real inference pipeline, the output is *sometimes* garbage. No crash, no
error.

You set `CUDA_LAUNCH_BLOCKING=1` to debug it, and the bug disappears.

Codex checks the indexing. Fine. It checks for NaNs in the input. Fine. Hours
later it finds the real cause: the C++ extension launches the kernel without
a stream:

```cpp
my_kernel<<<grid, block>>>(in, out, n);
```

So the kernel runs on the **default stream**, while PyTorch runs on a
**different stream**. The two do not wait for each other, and the kernel
sometimes reads data that is not ready yet.

The fix:

```cpp
auto stream = at::cuda::getCurrentCUDAStream();
my_kernel<<<grid, block, 0, stream>>>(in, out, n);
```

**Two weeks later — OpenCode.** A new kernel gives random wrong outputs.

- **Without Trace-Recall:** hours spent checking math that was never wrong.
- **With Trace-Recall:** it searches *"wrong output, works with
  CUDA_LAUNCH_BLOCKING=1"*, finds Codex's old session, and checks the stream
  first.

<figure>
  <img src="/images/trace-recall/slide-3-retrieval.jpg" alt="Two retrievers, one ranking — BM25 and embeddings fused with RRF">
</figure>

## How it works

<figure>
  <img src="/images/trace-recall/slide-4-dedupe.jpg" alt="Duplicate episodes are removed automatically">
</figure>

1. **Read your sessions.** OpenCode's SQLite store (`opencode.db`, last 30
   days) or Claude Code transcripts. Fork copies and duplicate episodes are
   deduplicated automatically.
2. **Retrieve with two methods.** BM25 matches exact words, error codes and
   identifiers. Embeddings (`bge-small-en-v1.5`) match meaning. RRF fuses the
   two ranked lists into one ranking.
3. **Dedupe.** Forked sessions copy the whole transcript, so identical
   episodes collapse to one.
4. **Serve over MCP.** One tiny stdio server — Claude Code, OpenCode, Codex
   CLI, Antigravity and Pi all use the same one.

<figure>
  <img src="/images/trace-recall/slide-5-mcp.jpg" alt="One MCP server, every agent">
</figure>

The MCP server exposes two tools: `search_past_traces(query, k=5, project=None, mode="hybrid")`
and `get_trace_stats()`. Point any MCP client at it:

| Client | Config file | Print the snippet with |
|---|---|---|
| Claude Code / Desktop | `.mcp.json` / `claude_desktop_config.json` | `trace_recall.cli mcp-config --client claude` |
| OpenCode | `~/.config/opencode/opencode.json` | `--client opencode` |
| Codex CLI | `~/.codex/config.toml` | `--client codex` |
| Antigravity | `~/.gemini/config/mcp_config.json` | `--client antigravity` |
| Pi | `~/.pi/agent/mcp.json` | `--client pi` |

## Does it work?

On 60 hard, paraphrased queries over 2,730 real episodes:

| | nDCG@10 | Recall@10 | Recall@1 |
|---|---:|---:|---:|
| BM25 | 0.42 | 0.57 | 0.27 |
| Embeddings | 0.38 | 0.55 | 0.23 |
| **Hybrid (RRF)** | **0.48** | **0.67** | **0.32** |

<figure>
  <img src="/images/trace-recall/slide-6-results.jpg" alt="Hybrid wins — nDCG, Recall@10 and Recall@1">
</figure>

## Install

```bash
pip install "git+https://github.com/w-ahmad1a10/trace-recall.git[all]"

python -m trace_recall.cli index-opencode --index-dir .trace_index_opencode --backend st
python -m trace_recall.cli mcp-config --client claude
```

Paste the printed snippet into your agent's MCP config. Then ask it to search
past traces — the server searches every index it knows.

<figure>
  <img src="/images/trace-recall/slide-7-closing.jpg" alt="Local. Private. Yours.">
</figure>

**Local. Private. Yours.** Let Trace-Recall help you.

- Repo: [github.com/w-ahmad1a10/trace-recall](https://github.com/w-ahmad1a10/trace-recall)
- Explainer video: [watch on the videos page](/videos/)
