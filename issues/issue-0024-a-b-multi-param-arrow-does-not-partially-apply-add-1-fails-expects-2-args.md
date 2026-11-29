+++
id = "I-024"
title = "(a,b) ~> multi-param arrow does not partially apply — add(1) fails 'expects 2 args'"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "low"
+++

Tupled-param arrows are not curried; partial application requires nested a ~> b ~> arrows. Common expectation gap for newcomers — document or support. playground/examples/02-arrows.
