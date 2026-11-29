+++
id = "I-026"
title = """o?.name dotted optional-chain fails typecheck — 'unbound wire'; only o?."name" works"""
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
+++

eval.nullish + ?."field" string form work, but the idiomatic dotted form o?.name is rejected by the checker as an unbound wire. playground/examples/01-hello/04_strings.hnl.
