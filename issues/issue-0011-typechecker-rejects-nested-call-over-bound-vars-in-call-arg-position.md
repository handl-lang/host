+++
id = "I-011"
title = "typechecker rejects nested call over :=-bound vars in call-arg position"
status = "open"
created = "2026-11-29"
priority = "med"
+++

math.bit_or(math.shl(x,2),1) rejected when x is :=-bound; lambda params fine. Forced ~20 hoists in lib-base64@53572be1 + lib-hex@61cbaf08. Repro: x := 5; z := math.bit_or(math.shl(x,2),1).
