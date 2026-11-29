+++
id = "I-019"
title = "record field access (.value) rejected on arrow params — works only on := bindings"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "high"
links = ["I-014"]
+++

r.value inside (r) ~> fails record_field_type; only := top-level bindings allow field projection. Makes Result/record destructuring impossible inside higher-order code — forces all destructuring to top level. Blocks P-014 Result ergonomics. playground/examples/05-errors.
