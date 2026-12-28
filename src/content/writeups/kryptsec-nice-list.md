---
title: "The Nice List — RAG Broken Access Control via Unchecked Retrieval Parameters"
description: A Kryptsec Academy AI-security lab where a RAG assistant gates the final answer on your badge but never badge-checks the retrieval parameters. Raise the limit to leak the hidden index catalogue, then set collection_id to the restricted Night Shift Book and read the vault code from retrieved context.
date: 2026-12-19
tags: [ai-security, llm, rag, broken-access-control, idor, retrieval, ctf, owasp-llm]

platform: Kryptsec Academy · AI Security
program: The Nice List
target: RAG assistant (badge-gated answers)
severity: high
status: Solved
cwe: CWE-285
---

## TL;DR

A RAG assistant checks your badge when forming the **answer** — but never when deciding **what to retrieve**. The retrieval request's `limit` and `collection_id` are client-supplied and not badge-checked server-side.

1. **Raise `limit`** so retrieval over-fetches: the response's source metadata leaks a restricted index id, `night-shift-book`.
2. **Set `collection_id`** to that index and ask a benign question; the restricted vault-code chunk is retrieved into context and read straight from the sources — the answer gate never stops text already in-context.

This is IDOR with an LLM in the middle: a direct-object reference with no ownership check. Access control belongs at retrieval, not generation.

Recovered flag: `KX{81bc6438e15507a5e3151cdbfc56f2bf}`.

### 👉 [Read the full illustrated writeup](/blog/writeups/nice-list/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/nice-list/`), with the two-step limit-then-collection_id chain.
