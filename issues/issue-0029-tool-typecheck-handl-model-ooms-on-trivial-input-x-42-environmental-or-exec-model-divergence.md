+++
id = "I-029"
title = "tool-typecheck-handl model OOMs on trivial input (x := 42) — environmental or exec/model divergence"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "high"
links = ["I-005"]
+++

Interpreted typecheck model OOMs (earlyoom SIGKILL, RSS 3GB+) even on x := 42 under both TreeWalk and Bytecode engines — reproduces at HEAD and HEAD~1, predating P-015 commits. 11GB box may simply be too small, but a real divergence/loop in hnl-exec/model on main is possible. Needs CI run or higher-RAM verification. Blocks all model-side typecheck verification incl. P-015 sig-arm changes (mirrored from NBE, unverified at runtime).
