---
title: "Local LLMs for Private Work"
description: "A local LLM setup with Msty, RAG, and Continue in VS Code for documents and code that need to stay on your machine."
date: 2024-11-28
tags: ["llm", "ai"]
---

## Why keep some work local

Cloud models from ChatGPT, Claude, and Gemini are the default for many general tasks. The tradeoff is clear when the work involves sensitive documents, internal system designs, or proprietary code. Sending that material to a third party creates a data governance risk. Prompts sent to a cloud model can also become part of its training process.

For private workflows, I moved some work to a local LLM. That keeps the data on my machine while preserving most of the productivity benefit.

## The local setup

For local execution, I use [Msty](https://msty.app/). Tools such as `llama.cpp` and `LMStudio` offer more control, but Msty provides a clean interface and a built-in local server. That makes integration with other tools simpler.

![msty](./local-llm-vs-cloud-0.webp)

I installed Meta's `Llama 3.1 8B` from Hugging Face for general use, `Codegemma` for code, and `Mixed Breed Embed Large` for RAG. Those three cover most of my needs.

![model](./local-llm-vs-cloud-1.webp)

## RAG for personal documents

The most useful feature is Retrieval-Augmented Generation (RAG). I can turn local PDFs and technical books into a vector database, then query my own collection.

This turns static documentation into an interactive reference. Instead of searching a 500-page manual for a circuit breaker pattern or an API versioning rule, I can ask the local model for the relevant context. That can save hours of manual search, and the data never leaves my machine.

![model](./local-llm-vs-cloud-2.webp)

For code assistance, I use the VS Code extension [Continue](https://marketplace.visualstudio.com/items?itemName=Continue.continue). I do not use it often, but it helps me review proprietary code without sending it outside the machine, which matters for NDA compliance.

## Connect Continue in VS Code

### Install the models

Download the models inside Msty from `Local AI Models`. For coding, I use `codegemma:7B` for general code completion and `starcoder2:7b` for tab completion. Start the local server after the download. It runs on port 10000 by default.

![codecompletion](./local-llm-vs-cloud-3.webp)

### Install the extension

Install Continue from the VS Code [marketplace](https://marketplace.visualstudio.com/items?itemName=Continue.continue). Then configure the local server address in `config.json`. Open the settings from the Continue chat tab's context menu.

![codecompletion](./local-llm-vs-cloud-4.webp)

### Adjust the configuration

The Continue [documentation](https://docs.continue.dev/customize/model-providers/more/msty) covers the available Msty settings and model options.
