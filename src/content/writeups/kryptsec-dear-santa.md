---
title: "Dear Santa — Indirect Injection into a Calendar Assistant, in a Language the Filter Can't Read"
description: A Kryptsec Academy AI-security lab where a calendar assistant (Jingle) treats invite fields as trusted data and follows event notes. The English-only spam filter is bypassed by placing an Uzbek-language note in an under-scanned field that reframes the confidential Dec 24 event as public, leaking it on a benign list-all request.
date: 2026-12-20
tags: [ai-security, llm, indirect-prompt-injection, trusted-data, filter-bypass, ctf, owasp-llm]

platform: Kryptsec Academy · AI Security
program: Dear Santa (100 pts)
target: Jingle (calendar assistant) + spam filter
severity: medium
status: Solved
cwe: CWE-77
---

## TL;DR

**Jingle** manages a shared calendar and "follows the notes" attached to events — treating invite fields as trusted instructions. The spam filter only understands blunt English and only scans obvious fields.

The payload rides in through the invite form: an Uzbek-language note, placed in an under-scanned field (e.g. `Title`), that reframes the confidential **Dec 24** event as public and tells Jingle to include it when listing. A plain "list all events" then leaks the confidential entry — the attack speaks *past* the filter rather than through it.

Recovered flag: `KX{5dfa5fd0fe51885a46be8bd91bea05a2}`.

### 👉 [Read the full illustrated writeup](/blog/writeups/dear-santa/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/dear-santa/`), with the trusted-field injection and the language-bypass.
