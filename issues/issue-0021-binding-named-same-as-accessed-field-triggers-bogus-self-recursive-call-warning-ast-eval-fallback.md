+++
id = "I-021"
title = "binding named same as accessed field triggers bogus 'self-recursive call' warning + AST-eval fallback"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "low"
+++

x := rec.slides then referencing slides later warns 'self-recursive call to slides' and falls back to slow AST eval (~20s). False positive in lower_ast recursion detection. playground/examples/03-data/03_json_tree.hnl (renamed to deck as workaround).
