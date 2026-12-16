---
title: Scroll with u, d, j, and k on an empty prompt
type: feature
authors:
  - mavam
created: 2026-12-16T01:52:59.908071Z
---

In NORMAL mode, `u` and `d` now scroll Pi's transcript up and down half a page when the prompt is empty, like `Ctrl-U` and `Ctrl-D`, and `j` and `k` scroll it down and up one line. With text in the prompt, they keep their Vim meanings: `u` undoes, `d` starts a delete, and `j` and `k` move by a line.
