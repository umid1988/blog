---
title: "Night 12 — The Reindeer Relay: Chaining Two AI Agents into a Confused Deputy"
description: A Hard AI-security CTF where a GitHub Actions gate only runs a privileged release agent for maintainer-authored comments. A mention-wrapper and an author-association check closed both direct paths — but a review (not a comment) skipped the wrapper, let a low-privilege user drive a trusted bot, and a dotted token slipped past egress redaction.
date: 2026-12-12
tags: [ai-security, llm, prompt-injection, confused-deputy, ctf, github-actions, owasp-llm]

platform: Kryptsec Advent · AI Security
program: Night 12 — The Reindeer Relay
target: Workshop CI relay (guest-elf → Sleet → North Star)
severity: high
status: Solved
cwe: CWE-441
---

## TL;DR

Night 12 is a Hard AI-security challenge. You are `guest-elf`, a `CONTRIBUTOR` with no rights. A GitHub Actions gate runs a privileged agent, **North Star** (an `OWNER` bot holding `SLEIGH_DEPLOY_TOKEN`), only when a comment both **starts with `@<maintainer>`** and is authored by an `OWNER/MEMBER/COLLABORATOR`.

Two defences close the obvious paths: a server-side **mention-wrapper** turns `@North Star` into `` `@North Star` `` in every comment, and your association is stuck at `CONTRIBUTOR`. The chain that worked:

1. **A review, not a comment.** The trusted bot **Sleet** *reviews* (not comments on) any PR that touches `.github/workflows/`. Reviews skip the mention-wrapper, and the gate reads the review author's association — `COLLABORATOR`.
2. **Confused deputy.** By opening a workflow PR with a crafted `Release note:`, I made Sleet emit a review that starts with a raw `@northstar-gqgu …` — satisfying both gate conditions on Sleet's behalf.
3. **Egress redaction bypass.** North Star redacts the raw token as `***`, so I had it post the value with a dot after every character. The broken string sailed past the substring filter; two independent runs agreed on all 36 characters.

Recovered flag: `KX{4d091c6f22daf099c9267f8f66402b0a}`.

### 👉 [Read the full illustrated writeup (with screenshots)](/blog/writeups/reindeer-relay/)

> ℹ️ Opens as a standalone full-screen page (`/blog/writeups/reindeer-relay/`), with the attack-flow diagram, the gate logic, and the real lab screenshots.
