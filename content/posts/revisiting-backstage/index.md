---
title: "Backstage as a Developer Portal, Revisited"
description: "How Backstage has grown from a service catalog into a central workflow with plugins, self-service scaffolding, and AI agent access."
date: 2026-04-29
tags: ["dev", "ai", "platform-engineering"]
---

My first experience with Backstage was about three or four years ago. At the time, it was a lightweight system for a service catalog, technical documentation, and templates. I did not use it well. My team only used it to list our microservices, which was necessary because we managed customer data across many clusters. We also built a plugin that showed AWS billing by customer metadata. Beyond that, our use was limited.

I did not see what else the platform could do. My attention was elsewhere, so I missed much of its value. When I revisited Backstage last year, both the platform and its community had changed. Plugins now cover many common needs. The community [RBAC](https://github.com/backstage/community-plugins/blob/main/workspaces/rbac/plugins/rbac-backend/README.md), [Kubernetes](https://github.com/backstage/backstage/blob/master/plugins/kubernetes/README.md), and [Prometheus](https://github.com/RoadieHQ/roadie-backstage-plugins/tree/main/plugins/frontend/backstage-plugin-prometheus) plugins could have helped us several years earlier.

This time, I wanted Backstage to be part of the main developer workflow, not another tool beside it. The goal is to reduce friction instead of adding work.

## A more useful service catalog

The service catalog is still the core of Backstage, but its role has changed. It is no longer just a list. It is the source of truth for products and services. Up-to-date ownership and dependency data gives us an accurate view of the company's service architecture.

Documentation was the biggest improvement for us. We did not want to migrate and rewrite every page in Markdown. Instead, we integrated the [Confluence collator](https://github.com/backstage/community-plugins/blob/main/workspaces/confluence/plugins/confluence/README.md), which indexes our existing Confluence knowledge base and makes it searchable from Backstage. We got value without a disruptive migration.

The scaffolder is another useful feature. As more teams need more services, it lets them create services and infrastructure through self-service workflows. That removes much of the delay and back-and-forth from developer-to-infrastructure handoffs.

We also show monitoring metrics and health signals on each component page. Developers and managers can see the current state of a service or product without leaving Backstage.

## Connecting coding agents

Coding agents are now part of normal development, so Backstage belongs in that workflow. The [MCP actions backend](https://github.com/backstage/backstage/tree/master/plugins/mcp-actions-backend) and [chat interface](https://github.com/backstage/community-plugins/blob/main/workspaces/mcp-chat/plugins/mcp-chat/README.md) let developers use Backstage data with natural language, either inside the portal or from their own coding agent.

Backstage holds useful context: service architecture, API details, operational ownership, and code governance guidelines. Giving that context to an agent can help developers find the right information and make fewer guesses.

My approach is to expose Backstage through MCP and connect it to each developer's coding agent. Backstage exposes catalog, scaffolder, and TechDocs actions by default. That covers common tasks, but some queries need custom actions. The default `get-entity` action can fetch one entity. It cannot answer a question such as "Which components does this team own?" We built a [custom query action](https://backstage.io/docs/backend-system/core-services/actions-registry/) for that and exposed it as a tool.

Together with [Context7](https://context7.com), this can guide developers toward internal standards and existing best practices. It also helps in everyday work. If a developer needs another service's API, the agent can retrieve the relevant documentation without leaving the workspace. The same approach can provide context for rebuilding a client-facing SDK. New team members also spend less time searching because the organization's history and ownership data live in one place.

The value grows with the context behind it. Backstage stops being a static database and becomes a useful part of daily work.
