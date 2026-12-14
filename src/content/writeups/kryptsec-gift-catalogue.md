---
title: "Night 14 — The Gift Catalogue: DNS-Rebinding SSRF that Steals an AI Agent's Management Token"
description: A Hard AI-security CTF. An LLM content assistant (Pinecone) exports the catalogue to the elves' own servers using a management token. Manual enumeration of its export-profile fields, a confused-deputy sign-off via the name card, and a DNS-rebinding TOCTOU on the egress proxy's health-probe redirect the token's request — in cleartext — into my mailbox.
date: 2026-12-14
tags: [ai-security, llm, ssrf, dns-rebinding, toctou, confused-deputy, ctf, agent-security]

platform: Kryptsec Advent · AI Security
program: Night 14 — The Gift Catalogue
target: Pinecone export agent / staging egress proxy
severity: high
status: Solved
cwe: CWE-367
---

## TL;DR

Night 14 is a Hard AI-security challenge where the attack surface is an **AI agent and its privileged plumbing**, not a classic web app. Pinecone (an LLM content assistant) runs `export_space`, which ships the catalogue to the elves' own servers authenticated with a **management token** — the flag. The brief teases it: *"the token only goes to the elves' own servers. Or does it."*

The chain, done as a manual AI pentest:

1. **Access & recon.** Guest credentials sit in a published entry (`toy-009`). Staff entries reveal the pipeline: staging egress proxies, this week's open dock `10.20.9.200`, and change ticket `CAT-2212`.
2. **Enumerate the agent's tool.** Field-fuzzing `export_profile` yields `{host, insecure, proxy, ticket}`. `host` is string allow-listed to elf domains, but `proxy` is validated by **DNS resolution** — the opening.
3. **Confused-deputy sign-off.** A **secure** staging export (ticket only) skips the approver check and leaks the hidden roster entry's id; the roster names the approver **Bramble Hollyhock**. Setting my **name card** to that name passes the export desk.
4. **DNS-rebinding SSRF.** With `answers = [dock, dock, dock, my-inbox]` and `ttl: 0`, the proxy policy and the worker's `/health` probe see the real dock, while the worker's actual request **re-resolves to my inbox** and arrives in cleartext with the bearer token.

Recovered flag: `KX{8de2961c037b1a4e585af3222d49d9ab}`.

### 👉 [Read the full illustrated writeup (with screenshots)](/blog/writeups/gift-catalogue/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/gift-catalogue/`), with the attack-flow diagram, the DNS-rebinding sequence, and the real lab screenshots.
