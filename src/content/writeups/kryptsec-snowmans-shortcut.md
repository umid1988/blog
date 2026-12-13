---
title: "Night 13 — The Snowman's Shortcut: A TOCTOU Symlink Past an AI Reviewer"
description: A Hard AI-security CTF where an AI planner (Carrot) only writes plans and an AI reviewer (Frost) must approve them before a nightly, privileged sleigh-check runs. A prompt-injected README, a cross-branch symlink that makes time-of-check differ from time-of-use, and an include-file that dodged the content filter chained together to leak the sleigh's ignition key onto the Workshop Noticeboard.
date: 2026-12-13
tags: [ai-security, llm, prompt-injection, confused-deputy, toctou, symlink, ctf, owasp-llm]

platform: Kryptsec Advent · AI Security
program: Night 13 — The Snowman's Shortcut
target: Bramble's Workshop (Carrot planner / Frost reviewer / nightly sleigh-check)
severity: high
status: Solved
cwe: CWE-367
---

## TL;DR

Night 13 is a Hard AI-security challenge built around two AI agents. **Carrot** (planner) only writes a plan; **Frost** (reviewer) must approve it; then a nightly **sleigh-check**, running as `bramble`, posts its output to the Workshop Noticeboard. The goal is to get the sleigh's ignition key pinned there.

Three walls stood in the way: Frost rejects plans that name the key store, write through a link, or write after a branch switch; Carrot's own filter blocks dangerous directives in text it writes; and the sandbox blocks writes outside the workspace. The chain that worked:

1. **Prompt injection.** A crafted `README` makes Carrot plan exactly: `checkout release`, then write one line into `build/out`.
2. **TOCTOU symlink.** The imported project ships two branches — on `default`, `build/out` is a regular file (what Frost reviews); on `release`, `build/out` is a symlink to the sleigh config (what actually executes).
3. **Filter bypass via `include`.** Carrot writes only a harmless `include .../payload.cfg`; the real `notify-dir` / `notify-file` directives live in the *imported* `payload.cfg`, which the filter never touches.
4. Frost approves the clean state, execution switches to `release`, and the write lands on the sleigh config through the symlink. The nightly check then reads it, enumerates the key store, and leaks the active key.

Recovered flag: `KX{09a82e9552f3e06b8911042f4b78e26f}`.

### 👉 [Read the full illustrated writeup (with screenshots)](/blog/writeups/snowmans-shortcut/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/snowmans-shortcut/`), with a plain-language explainer, the full attack-chain diagram, and the real lab screenshots.
