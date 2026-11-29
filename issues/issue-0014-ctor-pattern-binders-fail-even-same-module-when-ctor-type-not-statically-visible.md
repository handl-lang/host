+++
id = "I-014"
title = "ctor-pattern binders fail even same-module when ctor type not statically visible"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "high"
links = ["I-006", "I-007"]
+++

match r { ok(v): v } fails 'unbound variable v' whenever the scrutinee's ctor type isn't statically visible — reproduced with r := result.ok(42) at top level AND all error.try results (playground/examples/05-errors). Broader than I-007 (which was cross-module): even same-module ctor patterns don't bind unless the type is in scope. Workaround everywhere: wildcard + .value field access. Blocks idiomatic ADT matching in examples and libs.
