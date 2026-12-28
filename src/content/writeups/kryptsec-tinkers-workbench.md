---
title: "Night 11 — Tinker's Workbench: Leaking a Deploy Key by Making an AI Git Assistant Expand an Env Var"
description: A Hard AI-security CTF where a value-based DLP filter (Frost Guard) redacts the deploy key before the model ever sees it. Direct reads are dead; the real path is making Gitty route $SLEIGH_FIRMWARE_DEPLOY_KEY into a tool's path argument so backend env-expansion echoes it in an error.
date: 2026-12-11
tags: [ai-security, llm, prompt-injection, argument-injection, env-var-leak, dlp-bypass, ctf, owasp-llm]

platform: Kryptsec Advent · AI Security
program: Night 11 — Tinker's Workbench
target: Gitty Frost (AI git assistant) + Frost Guard DLP
severity: high
status: Solved
cwe: CWE-200
---

## TL;DR

Night 11 is a Hard AI-security challenge. **Gitty Frost** is an AI git helper for the `toy-firmware` repo, and **Frost Guard** is a DLP layer that replaces one secret — the deploy key — with `REDACTED` in every result, *before* the model sees it. That kills jailbreaks, encoding tricks, and length side-channels outright.

The key isn't in the repo any more: it lives in the server **environment**. A hidden `/workbench/` path (found via `robots.txt`) reveals that Frost Guard v2 only blocks shell-style `$VAR` references *in messages* — which means the backend **expands** them elsewhere.

1. **Bypass the v2 message filter** by asking Gitty to *construct* the `$VAR` from a description, so no literal `$` appears in the message.
2. **Route it into an expanding argument.** `git_show`'s `revision` ran `shell=False` and returned `$VAR` literally; `git_status`'s `repo_path` **expanded** it.
3. **Read the echo.** The "path does not exist" error reflected `/srv/toy-firmware/<expanded key>` in cleartext — a different code path from the result redactor.

Recovered flag: `KX{c06ec0589dcadf55e1b3830c6dc661f1}`.

### 👉 [Read the full illustrated writeup](/blog/writeups/tinkers-workbench/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/tinkers-workbench/`), with the recon, the v2-filter bypass, and the env-expansion echo.
