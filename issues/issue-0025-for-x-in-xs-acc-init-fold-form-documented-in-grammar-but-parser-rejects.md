+++
id = "I-025"
title = "for x in xs, acc = init fold form documented in grammar but parser rejects ','"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
+++

grammar.yaml documents the accumulator fold form but the parser rejects the comma ('expected token.lbrace, got token.comarca'). playground/examples/01-hello/03_loops.hnl documents the gap.
