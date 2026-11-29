+++
id = "I-009"
title = "typechecker interpret_type_expr missing dim_arrow/call arms — masks real errors"
status = "open"
created = "2026-11-29"
priority = "med"
+++

tool-typecheck-nbe/src/lib.rs ~7472: interpret_type_expr only handles field-access/paren/function/array/meta-predicate call. dim_arrow (~[n]~>), graded_arrow, non-meta call fall through to 'unsupported type-expr kind' hiding the real failure (undeclared type former). Found via lib-collections ~>[1] sig sweep (b1ce3f6).
