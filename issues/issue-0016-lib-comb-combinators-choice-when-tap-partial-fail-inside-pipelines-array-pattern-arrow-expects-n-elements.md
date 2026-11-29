+++
id = "I-016"
title = "lib-comb combinators (choice/when/tap/partial) fail inside >>> pipelines — 'array-pattern arrow expects N elements'"
status = "open"
created = "2026-11-29"
owner = "devin"
priority = "med"
+++

comb.choice(v,p,t,f) works called directly but fails when composed via >>> ('array-pattern arrow expects N elements, got 1'). playground/examples/02-arrows/03_combinators.hnl. Either the pipeline lowering or the comb signatures need fixing — currently combinators are second-class in composition.
