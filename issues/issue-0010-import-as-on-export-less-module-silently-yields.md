+++
id = "I-010"
title = "import * as on export-less module silently yields {}"
status = "open"
created = "2026-11-29"
priority = "low"
+++

I-007 made star-import bind declared exports only — correct, but a module with zero export decls gives {} silently even when file ends with a record value. Cost lib-collections agent a wrong turn. Consider a warning when module has bindings but no exports.
