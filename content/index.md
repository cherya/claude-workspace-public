---
title: Home
---

# Personal AI Assistant Setup

This is a documentation of my personal AI assistant setup that runs on a VPS and integrates with Telegram.

## What This Is

A self-hosted Claude-powered assistant that:
- Responds to messages in Telegram via [Takopi](https://github.com/nuclearthinking/takopi)
- Maintains a knowledge base in Obsidian format
- Publishes notes to the web via Quartz
- Manages everything through natural language

## Components

- [[quartz|Quartz]] — Static site generator for Obsidian notes
- [[takopi|Takopi]] — Telegram bot interface for Claude
- [[claude-code|Claude Code]] — AI assistant CLI
- [[obsidian-mcp|Obsidian MCP]] — Knowledge base integration

## Architecture

```
Telegram → Takopi → Claude Code → Tools
                         ↓
                    Obsidian MCP
                         ↓
                   Knowledge Base
                         ↓
                      Quartz
                         ↓
               Cloudflare Pages
```

## Quick Links

- [Private Notes](https://notes.cherya.boo) (protected)
- [GitHub: Takopi](https://github.com/nuclearthinking/takopi)
- [Quartz Documentation](https://quartz.jzhao.xyz)
