+++
id = "I-008"
title = "arrow-combinator keywords (first/arr/choice/loop) can never be exported"
status = "open"
created = "2026-11-29"
priority = "med"
+++

Lexer emits token.keyword.* for combinator names; export/binding positions can't spell them. export "first" parses but module_prep emits invalid record key. lib-collections renamed to first_ (b1ce3f6). Fix: module prep quoted-key export path or keyword-escape syntax.
