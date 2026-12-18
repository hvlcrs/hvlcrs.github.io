---
title: "A Hybrid Local and Cloud LLM Setup"
description: "A terminal-first setup that uses omlx for local inference, Hindsight for memory, mcporter for CLI tools, opencode as the client, and cloud models when they fit."
date: 2026-07-02
tags: ["llm", "ai", "opencode", "omlx"]
---

I used to see local and cloud large language models as a choice. Pick a side, commit to it, and move on. I now think both have a place.

Cloud models are better for heavy work such as long-form writing, complex reasoning, coding, and architectural decisions. Local models are useful for sensitive material, private codebases, internal documents, and simple tasks that do not need the compute of a frontier model.

It took time to get the balance right. I tested many tools before I found a stack that worked for me. This is where I ended up and why.

## Choosing a local runtime

I tried Ollama, LM Studio, and omlx.

[Ollama](https://ollama.com) is the easiest to start with. It is also slow. You cannot tune batching, concurrency, or GPU use. On a Mac, it does not fully use Metal Performance Shaders, so it leaves performance unused.

[LM Studio](https://lmstudio.ai) has a good interface, but it is a GUI-first application. I work in a terminal, and running an Electron app in the background just to serve models adds unnecessary work. The Electron process also uses RAM that could go to the model. On a machine with limited memory, that cost is real.

[omlx](https://github.com/Mizistein/omlx) is built for the terminal. It is a single binary with no runtime dependencies. On Apple Silicon, it talks to Metal directly without wrappers or virtualization layers. It also gives me controls for batch size, context length, and GPU layers.

![omlx serving](./local-llm-and-cloud-0.webp)

## Why omlx is faster on a Mac

Apple Silicon uses unified memory, so the CPU and GPU share one memory pool. Model data does not need to cross PCIe or be copied between two memory spaces. Many serving tools treat the system like a discrete GPU and lose that advantage.

omlx uses Metal Performance Shaders directly and maps model weights into shared memory for zero-copy tensor operations. On my 64GB work machine, I can run 13B to 34B parameter models at usable speeds without quantization tricks. The same models on Ollama or LM Studio show 20-40% lower token throughput on identical hardware. I use the same stack on a 16GB personal Mac.

Three details make the difference:

1. A native Metal backend removes the overhead of MoltenVK or CUDA translation layers.
2. KV-cache management pages unused entries to compressed memory.
3. Model-aware scheduling assigns layers to the GPU or CPU.

## Keeping memory between sessions

![hybrid architecture](./local-llm-and-cloud-1.webp)

Every conversation normally starts from scratch. A model has no memory of your projects, preferences, or decisions from last week. I use two tools to fix that.

[Hindsight](https://github.com/vectorize-io/hindsight) is a long-term memory system built into the client. It uses three primitives. `recall` searches past memories. `reflect` combines related memories into an answer. `retain` stores new information. Important facts, decisions, and preferences are saved automatically.

[omlx](https://github.com/Mizistein/omlx) handles model serving. It loads models, unloads them, keeps them warm, and provides one API across local and cloud backends. Hindsight stores what I have learned, and omlx serves the models that use it.

## Hindsight compared with manual notes

Many people keep a `CLAUDE.md` or `AGENTS.md` file for project context, coding conventions, and personal preferences. The file is added to every prompt. It works, but it has two problems. You have to update it by hand, and the entire file goes into every prompt even when most of it is irrelevant. A short file may miss useful context. A large file uses tokens and fills the context window.

Hindsight works by pull instead of push. `retain` captures observations during conversations and stores them as searchable memories. When the model needs context, `recall` uses semantic similarity to return only relevant snippets. `reflect` can combine several related memories into an answer.

The default prompt stays small. The model calls `recall` or `reflect` as tools when it needs them. That avoids manual maintenance, stale rules, and unnecessary token use.

## Turning MCP into CLI tools

I use many MCP servers for language context, git operations, web fetching, database queries, and other common tasks. MCP has one costly habit: each tool's Markdown schema is added to the system prompt. With tens of tools, those schemas can use thousands of tokens before a conversation starts.

I convert MCP servers into CLI commands with [mcporter](https://github.com/openclaw/mcporter). It puts a simple command-line interface in front of each server:

```
mcporter run /path/to/server --tool tool_name '{"arg": "value"}'
```

What was once an `mcp.run({server, tool, args})` call becomes a flat `mcporter` command. The tool definition no longer sits in every prompt.

## Loading tools only when needed

Running tools through mcporter reduced context use a lot. Instead of adding every tool definition to every prompt, I define skills. A skill is a short instruction block that explains what a tool does and when to use it.

The default context stays small because most prompts only need the standard system instructions and the conversation history. Tools are opt-in. When the model needs a capability, it asks for the skill, receives the schema, runs the task, and discards the schema.

This changes the usual 1-4K token overhead per prompt. For most interactions, that overhead drops to zero because no tool schema is loaded until it is needed.

Skills can also be chained. I can search documentation, read a file, and edit it without keeping all three schemas in context at once. The model loads each part only when the step requires it.

## Choosing a terminal client

I tried several terminal AI clients before I settled on opencode.

[Codex](https://github.com/openai/codex) is fast and simple, but its tooling differs from the other clients. Every generic skill or custom agent needs changes to fit the Codex format. Since I run agents locally as well, maintaining rules in several formats is not practical.

[Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) is more capable. I use it often at work, but it is mostly limited to Claude models and has no agent system. Customization stops at a configuration file.

[pi](https://github.com/earendil-works/pi) is small and fast. Everything is flat, and the system prompt is under 100 tokens. More complex work needs detailed prompts or multiple loops.

[opencode](https://opencode.ai) offers more configuration than Claude Code or Codex. It supports several model backends, including local models on omlx and cloud models from Anthropic and OpenAI. It also has an agent system with different tool permissions, skills, MCP support, subagents, and permission rules. I can send quick edits to a local model and heavy reasoning to Claude from the same client.

![opencode terminal](./local-llm-and-cloud-2.webp)

## Moving from pi to opencode

I used `pi` first. I liked the single binary, fast startup, and sensible defaults. Its minimalism became a problem. Adding tools, configuring memory, and integrating MCP required detailed prompts or chained skills. It was extensible in theory, but I spent time forking it or rewriting parts of it.

opencode is a better fit. `pip install opencode` gives a working setup, and I can add agents, skills, permission rules, and model routing through a JSON configuration file. I do not need to fork it or write glue code. pi made me work for each extension. opencode can be configured as the needs grow.

## The stack

{{< mermaid >}}
flowchart TB
    subgraph OC["opencode"]
        HM["hindsight memory"]
        SA["skills + agents"]
    end

    subgraph OM["omlx"]
        L["local Metal"]
        C["cloud API"]
    end

    subgraph MC["mcporter"]
        CLI["CLI tools"]
    end

    HM --> SA
    SA --> L
    SA --> C
    MC --> SA
{{< /mermaid >}}

Everything runs in the terminal. Local work stays local, cloud calls use the same client, and tools load only when a task needs them.
