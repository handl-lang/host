+++
id = "I-023"
title = "top-level := is eager — unhandled arr Op aborts run even if value unused"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "low"
+++

arr Op at top level evaluates eagerly and aborts ('unknown v2 native op') even when the binding is never used; only safe inside handle do{}. Design question: strict top-level eval vs lazy bindings — at minimum document. playground/examples/06-effects.
