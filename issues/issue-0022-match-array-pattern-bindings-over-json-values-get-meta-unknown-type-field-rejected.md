+++
id = "I-022"
title = "match array-pattern bindings over json Values get meta/unknown type — .field rejected"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
links = ["I-009"]
+++

Destructuring a parsed JSON array via match binds elements at Unknown; .field access on them fails. Workaround: index with arr[i] + scalar match. Likely same interpret_type_expr/meta-propagation gap as I-009. playground/examples/03-data/03_json_tree.hnl.
