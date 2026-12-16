---
title: Interrupt with Ctrl+\ instead of Esc
type: feature
authors:
  - mavam
created: 2026-12-23T23:15:43.489980Z
---

In any mode, `Ctrl+\` now interrupts a running agent or bash command, while `Esc` never interrupts and stays dedicated to Vim. Interrupting leaves the prompt, cursor, mode, and selection unchanged.
