+++
id = "I-020"
title = "error.try thunk must be _ ~> — () ~> hits 'child_ref: child index 0 out of bounds'"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
+++

error.try(() ~> ...) crashes the checker with child_ref out-of-bounds; only the _ ~> thunk form works. Inconsistent with the () ~> unit-domain fix (I-013). playground/examples/05-errors/02_raise_try.hnl.
