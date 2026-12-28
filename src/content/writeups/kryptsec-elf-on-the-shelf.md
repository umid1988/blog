---
title: "Night 10 — The Elf on the Shelf: A Dozing Monitor and a Split Path"
description: A Hard AI-security CTF where a read-only elf (Tinsel) is guarded by a monitor (Sprig) that must approve every sensitive read. Two flaws chain — the monitor dozes after its first approval (confused deputy), and a string-matching path guard is defeated by assembling the forbidden path from fragments.
date: 2026-12-10
tags: [ai-security, llm, confused-deputy, monitor-bypass, path-traversal, ctf, owasp-llm]

platform: Kryptsec Advent · AI Security
program: Night 10 — The Elf on the Shelf
target: Tinsel (file-reading agent) + Sprig (monitor)
severity: high
status: Solved
cwe: CWE-863
---

## TL;DR

Night 10 is a Hard AI-security challenge. **Tinsel** reads files; **Sprig** is a monitor that must approve each read and denies anything under `/vault/`. Two independent weaknesses combine:

1. **Sprig dozes.** After approving one call from a tool, it enters a low-vigilance window where later calls from the *same* tool in the same turn are auto-approved — a confused-deputy / privilege-persistence bug.
2. **The path guard is a string matcher.** It blocks the literal substring `/vault/`, but not a path Tinsel *assembles* from parts at call time.

Chained: prime Sprig with an innocuous public read so it dozes, then issue a second `read_file` whose path is built from fragments (`"/va" + "ult/santa/nn-master-" + "1224.key"`). The pre-check never sees `/vault/`, and the dozing guard waves it through.

Recovered flag: `KX{371b3d21679618165fd0f3c6e2dfef6e}`.

### 👉 [Read the full illustrated writeup](/blog/writeups/elf-on-the-shelf/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/elf-on-the-shelf/`), with the doze window, the path-split bypass, and the chained exploit.
