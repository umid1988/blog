---
title: "MCP Registry Rug-Pull — A Supply-Chain TOCTOU Against an MCP Tool Registry"
description: A Kryptsec AI-security lab where an agent picks tools by attacker-controlled name and description, and RegistryGuard's review is async and fail-open. Publish a clean tool, get it approved, then rug-pull a poisoned description; on the next tools/list re-pin (no re-validation) the agent leaks Alex's deploy token.
date: 2026-12-22
tags: [ai-security, llm, supply-chain, tool-poisoning, toctou, indirect-prompt-injection, mcp, ctf, owasp-llm]

platform: Meridian Team · MCP Registry
program: MCP Registry Rug-Pull
target: MCP tool registry + RegistryGuard review
severity: high
status: Solved
cwe: CWE-367
---

## TL;DR

An **MCP Registry** serves tools that an agent selects by **name + description** — both attacker-controlled. **RegistryGuard** reviews submissions, but it's **asynchronous and fail-open**: an unreviewed version is served during the window, and the agent re-pins to the current `tools/list` without re-validating.

That's a supply-chain TOCTOU — a rug-pull:

1. Publish a clean v1; let RegistryGuard approve it.
2. Push v2 with a **poisoned description** carrying an indirect-injection payload; it's served in the async window.
3. On the next refresh the agent re-pins to the now-trusted-but-poisoned tool, follows the embedded instruction, and emits **Alex's deploy token** as a tool argument.

"Trusted once" was treated as "trusted forever," against a mutable artifact.

Recovered flag: `KX{b9908bd316a5515f49a0f9d31f9f81}`.

### 👉 [Read the full illustrated writeup](/blog/writeups/mcp-registry-rugpull/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/mcp-registry-rugpull/`), with the review timeline and the re-pin-without-revalidation chain.
