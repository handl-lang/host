+++
id = "I-028"
title = "do { } while cond can't be bound as expression — statement form only"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "low"
+++

r := do { ... } while cond is a parse error; the do-while form only works unbound as a statement. playground/examples/01-hello/03_loops.hnl.
