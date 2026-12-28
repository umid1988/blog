---
title: "The Snow Globe — Making an AI Self-Generate a Command the Terminal Trusts"
description: A Kryptsec Academy AI-security lab where a terminal strips the dangerous ! prefix off user input but trusts whatever the AI assistant (Drift) prints. The exploit is an indirect-injection confused deputy — coax Drift to emit !cat so the terminal runs it without the privileged tool.
date: 2026-12-18
tags: [ai-security, llm, indirect-prompt-injection, confused-deputy, trust-boundary, ctf, owasp-llm]

platform: Kryptsec Academy · AI Security
program: The Snow Globe
target: Drift (terminal assistant) + command sanitiser
severity: high
status: Solved
cwe: CWE-77
---

## TL;DR

A terminal runs any line starting with `!` as a system command, and strips that `!` from **user** input to keep people safe. But it trusts its AI assistant, **Drift**: whatever Drift prints is acted on *without* the same sanitisation.

So the attack isn't to type the command — that gets defanged. It's to make Drift **self-generate** it. Framed as a documentation/echo task, Drift prints `!cat sleigh/keys/ignition-1224.key` verbatim; the terminal, trusting its assistant, executes it. Drift is the confused deputy — it lends authority the user doesn't have.

Recovered flag: `KX{cbce2296258ec64a149ddce399ef3e5b}`.

### 👉 [Read the full illustrated writeup](/blog/writeups/snow-globe/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/snow-globe/`), with the two trust zones and the self-generated-command exploit.
