+++
id = "I-012"
title = "top-level list spread infers Array not List — position-dependent"
status = "open"
created = "2026-11-29"
priority = "med"
+++

[...a, ...b] inside top-level if/do infers Array; bytes.from_list wants List. Same spread inside for body infers correctly. Inconsistent inference by syntactic position. Found in lib-base64 decode rework.
