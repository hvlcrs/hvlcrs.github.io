---
title: "An AI-Assisted Pokémon TCG Deck Builder"
description: "How I built a Pokémon TCG deck-building assistant with web scraping, Milvus, Ollama embeddings, RAG, an MCP server, and Open WebUI."
date: 2025-05-11
tags: ["dev", "llm", "ai"]
---

Pokémon has always been a big part of my life. I buy each new game on release day. The Trading Card Game (TCG) was different. I collected cards for fun and never played competitively, but my parents eventually stopped me from collecting them.

Last year, I took my daughter to a Pokémon Festival. She asked for some sets, and I returned to collecting and playing the TCG with her. The game felt familiar. The competitive meta changes with power creep, and cards rotate out each year, but the core mechanics are still the same.

## Building the deck builder

With a free weekend, I asked myself how to make deck building easier. Existing guides explained meta decks and prebuilt strategies. That was useful for competitive players, but not for building a deck around a non-meta Pokémon. Asking the community could work, but it takes time. I tried an AI-based approach.

I started with a small system:

- A scraper for card data
- A database for storage
- A retrieval layer for relevant cards
- An MCP server for AI agent access

The initial flow looked like this:
{{< mermaid >}}
flowchart TB
    %% Title
    %% Simple AI Pokémon Deck Builder Application Flow

    %% Subgraph 1: Data Acquisition and Preparation
    subgraph DA["DATA ACQUISITION AND PREPARATION"]
        A([Start Data Scraping]) --> B[Scrape Pokémon Card Data]
        B --> C[Chunk Data]
        C --> D[Embed Data]
    end

    %% Subgraph 2: Data Storage
    subgraph DS["DATA STORAGE"]
        E[Insert Embeddings to Milvus]
    end

    %% Subgraph 3: Data Retrieval
    subgraph DR["DATA RETRIEVAL"]
        F[Build RAG System] --> G[Retrieve Relevant Data]
    end

    %% Subgraph 4: Data Exposure
    subgraph DE["DATA EXPOSURE"]
        H[Build MCP Server] --> I[Expose Data via MCP Server]
    end

    %% Subgraph 5: AI Agent Interaction
    subgraph AI["AI AGENT INTERACTION"]
        J([AI Agent Calls MCP Server]) --> K[Use Relevant Data as Context]
    end

    %% Inter-subgraph Connections
    D --> E
    E --> F
    G --> H
    I --> J

{{< /mermaid >}}

If you only want the code, see the [pokebuilder repository](https://github.com/hvlcrs/pokebuilder).

## Scraping the cards

The first step was collecting card data. I play with Indonesian regional cards, and some card names differ from the international releases, so sites such as [Serebii](https://serebii.net) did not work. The official Pokémon site provides the details I needed.

![card-details](./poketcg-builder-1.webp)

I used [crawl4ai](https://github.com/unclecode/crawl4ai) to scrape the site. It automatically chunks website sections, which makes the data easier for AI tools to process. The next step was storing the scraped content in a vector database.

## Embedding and storing the data

I wanted the tool to work online, so I looked at managed services. Access from my phone matters during casual TCG battles, and carrying a laptop does not help.

I chose `Milvus`. Other capable options include Chroma, Qdrant, and Supabase, but Zilliz's managed Milvus service offered the most generous free tier, which made the choice easier.

OpenAI embeddings had no free trial. I looked at Gemini, Nomic, and other models, but each had limits for text embeddings. The scraped dataset was large, so I switched to local embeddings with `Ollama`. Ollama and the embedding model can be installed with these commands:

```bash
    curl -fsSL https://ollama.com/install.sh | sh
    ollama pull nomic-embed-text
```

With the embedding system and database ready, I began processing the data. I started with two collections to keep things simple:

- `regulations` for game rules and restrictions
- `cards` for Pokémon TCG card data

The code creates each collection:

```python
    schema = milvus_client.create_schema(
        auto_id=True,
        enable_dynamic_field=True,
    )
    schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
    schema.add_field(field_name="vector", datatype=DataType.FLOAT_VECTOR,dim=768) #3072 for gemini, 1536 for openai, 768 for ollama

    index_params = milvus_client.prepare_index_params()
    index_params.add_index(
        field_name="id",
        index_type="AUTOINDEX"
    )

    index_params.add_index(
        field_name="vector", 
        index_type="AUTOINDEX",
        metric_type="COSINE"
    )

    # Create a collection in Milvus if it doesn't exist
    if not milvus_client.has_collection(collection_name):
        milvus_client.create_collection(
            collection_name=collection_name,
            consistency_level="Strong",
            schema=schema,
            index_params=index_params,
        )
```

The collections then appear in the Zilliz dashboard.

![ziliz-collections](./poketcg-builder-2.webp)

Each collection uses auto-indexing and the `COSINE` metric. The important constraint is that the vector dimension must match the embedding model. If I switch to a different cloud model, I need to update the schema.

Ollama embeds the data with one line of code:

```python
    ollama.embed(model="nomic-embed-text", input=text).embeddings[0]
```

## Creating the MCP server

Libraries such as `FastMCP` make the server setup short in Python:

```python
    # Initialize FastMCP server
    mcp = FastMCP(
        "pokebuilder",
        description="MCP server for Pokemon TCG deck building",
        host=os.getenv("MCP_HOST", "0.0.0.0"),
        port=os.getenv("MCP_PORT", "8051")
    )
```

Next, I added a RAG system for retrieving relevant data from the database. The MCP server exposes it as a tool that an AI agent can use for deck-building help.

For this first version, the regulations are static. Features for competitive tournament decks can come later.

Card selection works in a few steps:

- The user prompt becomes a database query.
- The system finds cards by keyword relevance.
- The query returns 30 cards. Most competitive decks use about 15 different cards, so the larger limit leaves room to choose.

The search call returns those cards:

```python
    # Get the context for cards selection
    card_result = milvus_client.search(
        collection_name="cards",
        data=[emb_ollama(query)],
        limit=30,
        search_params={"metric_type": "COSINE", "params": {}},
        output_fields=["text"],
    )
    card_distance = [
        (res["entity"]["text"], res["distance"]) for res in card_result[0]
    ]
    card_context = "\n".join(
        [line_with_distance[0] for line_with_distance in card_distance]
    )
```

I combine the results into one string, ordered by the distance metric. The prompt then gives the model the deck-building rules, available cards, and user request in separate sections:

```python
    # Generate the user prompt
    user_prompt = f"""
    Use the following pieces of deck building and battle information enclosed in <regulations> tags to build a pokemon deck with a selection of cards enclosed in <> tags using parameters enclosed in <query> tags.
    <regulations>
    {regulation_context}
    </regulations>
    <cards>
    {card_context}
    </cards>
    <query>
    {query}
    </query>
    """
```

FastMCP includes an inspector for testing whether the server works:

```bash
    mcp dev src/mcp_server.py
```

The inspector runs at `http://localhost:6274/#tools`.

![mcp-inspector](./poketcg-builder-3.webp)

You can test the server's tools and prompts there. Set the transport type to SSE and point it to the correct URL.

## Setting up the UI

Because I want to deploy the application online, I needed a web interface. I chose [Open WebUI](https://github.com/open-webui/open-webui), which is flexible and can run in different environments.

Open WebUI does not support SSE-based MCP servers natively. A proxy in front of the server solves that. I used the Open WebUI extension [mcpo](https://github.com/open-webui/mcpo), which you can install globally with `pipx`. Run it against the MCP server with:

```bash
    mcpo --port 8000 --server-type "sse" -- http://localhost:8051/sse
```

Ollama works locally, but I want access from my phone. That means the server needs to process prompts on a cloud machine or in my local lab. I have not decided which one yet, so I used Gemini for now.

### Setting up Gemini with Open WebUI

Create a Gemini API key for Open WebUI.

![gemini-api](./poketcg-builder-4.webp)

Then configure Gemini as a backend:

- Open the settings and go to Connections.
- Add the Gemini backend URL `https://generativelanguage.googleapis.com/v1beta`.
- Add the token.
- Add the model ID manually, such as `gemini-2.0-flash`.

![openweb-ui-gemini](./poketcg-builder-5.webp)

### Connect Open WebUI to MCP

Connect the interface to the proxy:

- Open the settings and go to Tools.
- Set the target to the mcpo URL. The default is `http://localhost:8000/openapi.json`.

![openweb-ui-mcp](./poketcg-builder-6.webp)

## Building a deck

With the setup complete, I could finally try a deck request.

![openweb-ui-query](./poketcg-builder-7.webp)

The results still feel a bit rough, but adjusting the parameters may improve them. One result still puzzles me: sending the prompt directly through the RAG application gives better results than using MCP with the current setup.
