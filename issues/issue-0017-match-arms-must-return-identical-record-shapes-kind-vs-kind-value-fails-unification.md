+++
id = "I-017"
title = "match arms must return identical record shapes — {kind} vs {kind,value} fails unification"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
+++

Typechecker requires all match arms to synthesize the same record type; arms returning different field sets fail even when semantically fine (e.g. error/ok variants). Forces artificial default-field padding. playground/examples/03-data.
