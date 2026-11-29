+++
id = "I-027"
title = "&&/|| typechecker requires Bool operands but eval accepts any — eval/typecheck mismatch"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "low"
+++

1 && 2 fails typecheck ('expected Bool, got Number') yet evaluates fine. Either checker should match eval truthiness or docs should state Bool-only. playground/examples/01-hello/05_operators.hnl.
