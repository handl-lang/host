+++
id = "I-015"
title = ".0/.1 product field access fails — record_field_type 'field name must be a string'"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
+++

Product values from *** yield arrays at the surface layer; .0/.1 selection hits record_field_type. (a,b) ~> destructuring works instead. playground/examples/02-arrows/02_products.hnl documents the workaround. Either teach .0/.1 on products or document the limitation.
