+++
id = "I-013"
title = "() ~> unit-domain function rejects f() call — 'callee domain is []'"
status = "open"
created = "2026-11-29"
priority = "high"
+++

node_runtime := () ~> do{...} then node_runtime() fails typecheck 'missing argument — callee domain is []' (lib-js/src/worker/index.hnl:121). () domain should mean takes-unit, f() must be valid. Fix agent d72974ad in flight.
