+++
id = "P-015"
title = "Canonical contract form: .hnl export declarations replace cap/op/handle decls"
status = "open"
created = "2026-11-29"
priority = "high"
labels = ["gate", "packages", "stdlib", "typecheck"]
links = ["P-013"]
+++

***Status:** draft · **Type:** cross-repo policy + loader/tooling ·
**Related:** P-013 (atoms-as-arrows; supersedes ADR-0077 decl forms),
T-151 decl inventory (`P013-T151-remaining-decls.md`), ADR-0160
(lib repos are language packages), ADR-0119 (`~>`/`>>>`/`|||` are
canonical operators)

## Why

~60 `lib-*` repos have `.hnl` sources the gate classifies as
"arrow/contract dialect" and therefore receives **zero**
typecheck/lint/test coverage. Two distinct causes, confirmed by audit:

### 1. The gate detector is staler than the dialect detector

`plugin-ext-detect::detect_dialect` (the authority `hnl typecheck`/
`lint` route on) classifies a file `Arrow` only on: top-level
`cap `/`op `/`handl `/`tag ` decls, call-form combinators
(`arr(`/`first(`/`choice(`/`loop(`/`comp(`/`app(`), `rec {`. A leading
`axiom ` is `Contract`; everything else is `Canonical` — including
`~>` lambdas, `>>>`/`|||` composition (ADR-0119), `export name: Sig
:= impl`, generics-free sigs, and `do {}` blocks.

`scripts/hnl-gate.sh`'s awk `is_canonical` is a *copy* of an older
detector and still flags `~>` and `|||` as arrow markers. Result:
files the canonical tools check fine are skipped by the gate. Measured:

- **lib-math**: 71 `.hnl` files, gate typechecks **1** source + 1 test —
  69 "dialect skipped", all `export Name: Sig` contract decls whose
  only "arrow" token is `~>` inside the signature.
- **lib-math-handl**: 18 impl files (`export add: Add := (a,b) ~> do
  {…}`) skipped for the same reason; `hnl typecheck` parses and checks
  them (it reports a real unify error — see Risks).
- **lib-json** `src/parse.hnl` and friends: `(cs, acc) ~> match …`
  canonical lambdas skipped.

There are 134 `hnl-gate.sh` copies fleet-wide; 125 are byte-identical,
so the fix is one scripted sync (mechanical-change rule: dry-run
script, review, apply).

### 2. `cap`/`op`/`handle` decl files are genuinely unrouted

`hnl typecheck` accepts `Dialect::Arrow` sources **as-is** (exit 0, no
checking) and `hnl lint` skips them. The decl surface is live:
`parse_cap_declarations` → `HandlLibraryPlugin`/`PackagePlugin`
capabilities, `parse_op_declarations` → `with_ops` sig attachment
(T-148), `collect_op_decl_names` → string-callee bindings for
interface-only modules, `handle "x" with y` stripped-but-dead,
`tag name = Type` decls. T-151's sweep already migrated every
Rust-backed atom to `atoms.yaml`; the ~28 remaining decl files are
*deliberately kept* "until spec-driven `.hnl`-impl atoms exist", and
~15 repos' decls are load-bearing for the plugin path.

## Design — the canonical contract form already exists: `export`

The fleet has already converged de-facto: **lib-math, lib-uuid,
lib-collections, lib-math-handl** write contracts and impls as
canonical `export` declarations, which `detect_dialect` routes to the
canonical checker *today*:

```hnl
-- contract / port type (no body):        -- impl (sig checked vs body):
export Add: (Number * Number) ~>[1] Number   export add: Add := (a, b) ~> do { a + b }
export v4: () ~> String                     export greet: String ~> String := name ~> "Hello, " + name + "!"
```

`hnl typecheck` unifies the `:=` body against the declared sig
(verified: mismatches report `cannot unify — expected …, got …`), and
`export` is the module-record export marker `discover_funcs`/the
loader already understand. No new syntax, no second IDL, no engine
dialect work — "the `.hnl` file is the spec" is the most
language-as-data option available.

### Decl → canonical mapping

| decl form | canonical replacement | notes |
| --- | --- | --- |
| `cap "mod.fn"` | **derived**: provided capabilities = `{module}.{export}` for each `export` in the module's sources | loader change (§Loader); `cap` lines keep working during transition (union semantics); explicit `caps:` pin in `pkg.hnl` deferred until a repo needs it |
| `op "mod.fn" : Sig` | `export fn: Sig` (module-local name; qualified name = `{module}.{fn}`) | sig rides the export — the same data T-148 attaches to host atoms; `atoms.yaml` stays the IDL for *native* atoms per P-013 |
| `handle "x" with y` | **drop** | already dead — the Rust name is symbolic, never resolved; the `.hnl` record field is the real binding |
| `tag name = Type` | `export Name: Grade`-style canonical decl (lib-uuid `export Uuid<T>: Grade` precedent) | per-repo check during migration; generics gap below may defer `<T>` forms |
| bare `name ~> body` module (lib-hello) | `export name: Sig := name ~> body` or record literal `{ name: … }` | both already canonical |

### Loader support (small, in `plugin-lib-handl`/`plugin-lib-stdlib`)

- **Capability derivation**: when a module source has no `cap` lines,
  derive caps as `{module_name}.{export_name}` from its `export`
  decls (a light line-scan sibling of `parse_cap_declarations` — same
  resilient, comment-aware discipline; no parser dependency). Fold
  into `PackagePlugin::new` next to the existing atoms.yaml fold-in,
  and into `HandlLibraryPlugin` as a fallback after
  `parse_cap_declarations`. `cap` lines present ⇒ they win (union
  with derived, dedup by `CapabilityId`) so no repo loses surface
  mid-migration.
- **`op`-decl consumers**: for `.hnl`-impl modules the export sig is
  already on the arrow value — `collect_op_decl_names`' string-callee
  role for *interface-only* modules is the one piece needing a
  canonical answer: `export name: Sig` **without** `:=` is the
  contract-only form; the loader treats body-less exports of a
  contract module as the callable-name declarations (verify per
  consumer during migration; worst case a `pkg.hnl` `ops:` list).
- **No `atoms.yaml` `hnl:` impl kind** — rejected: it would be a
  second IDL duplicating the module record the `.hnl` source already
  is. `atoms.yaml` remains exactly what P-013 made it: the IDL for
  atoms whose impl is Rust.

### Gate alignment

Rewrite `is_canonical` in `hnl-gate.sh` to mirror `detect_dialect`:
drop the `~>` and `|||` markers (canonical since ADR-0119), keep the
`cap`/`op`/`handl`/`tag` directives, call-form combinators, `rec {`,
and treat a leading `axiom ` as *checkable* (Contract files are
validated by `hnl typecheck`'s `parse_contracts` arm — include them in
`sources`; `lint` already skips them cleanly). Sync all copies with a
dry-run script.

## Phases

- **P0 — ungate what's already canonical** (this proposal's pilot
  scope): fix `is_canonical`, sync fleet, migrate **lib-hello** as the
  reference repo (`export greet: String ~> String := name ~> …`,
  `packages.rs` wrapper simplified to the raw source — export-form
  modules already eval to records, per the lib-math-handl precedent).
  Expect surfaced type errors on newly-gated files → triage per repo
  (that *is* the coverage).
- **P1 — checker sig-language completion** (engine tasks, tracked
  separately): the canonical checker currently rejects sig forms the
  fleet already writes — see Risks. Until closed, migrated repos use
  the supported subset (single-param arrows, `Unit ~> T`, ungraded
  `~>`).
- **P2 — capability derivation** in the loader + `PackagePlugin`.
- **P3 — migration sweep**, dependency-order:
  1. contract/type repos already on `export` form (lib-math,
     lib-uuid, lib-collections — ungate only);
  2. cap/op contract-copy repos (lib-ip, lib-serve, lib-kv-map,
     lib-stats, lib-ws-whatwg-wasm, lib-archive, lib-arrow-iter, …);
  3. pure-handl impl repos (lib-hello pilot, lib-crypto, lib-encoding,
     lib-parse, lib-test, lib-serialize, lib-tar, lib-base64/hex,
     lib-otlp, lib-json, lib-url-rfc/whatwg, lib-utils, lib-kv);
  4. kernel/vendor copies (kernel/crates/prim, handl-lib-encoding,
     handl-lib-parse);
  5. Rust-backed remainders per T-151 blockers (lib-char-native,
     lib-otlp-c/std, lib-type `type.hnl`, lib-tensor-native) — these
     keep `atoms.yaml`; only their `.hnl` contract copies migrate.

## Risks / open questions

- **Checker gaps surface immediately at P0** — measured on this box:
  - `(a, b) ~>` params type as tuple `[?m1, ?m1]` and do **not** unify
    with product `(A * B)` or comma `(A, B)` sig domains (lib-math-handl
    `add` fails today);
  - `() ~>` params type `[]`, not `Unit`;
  - `export f<T>:` generics → parse error (`token.lt`);
  - `~>[n]` grades → `unsupported type-expr kind 'dim_arrow'`.
  P1 must close these (or the sig language is narrowed) before the
  sweep reaches repos using them (lib-collections, most `-handl`
  impls). Single-param/nullary ungraded sigs — the lib-hello shape —
  work today.
- **Capability drift**: derived `{module}.{export}` assumes cap names
  are module-qualified export names — true for the inventoried repos
  (`hello.greet`, `math.abs`, …) but not guaranteed; the union-with-
  `cap`-lines transition rule plus per-repo verification covers it.
- **`lint` unused-binding noise**: `export greet := …` currently warns
  `binding 'greet' is never used` — exports should be exempt; small
  lint fix, fold into P0.
- **Body-less `export name: Sig` eval**: contract modules are
  types-only today; if any consumer *calls* through an interface-only
  module, the string-callee path (`collect_op_decl_names`) needs the
  canonical answer in §Loader before that repo migrates.

## Non-goals

- No `atoms.yaml` schema change (native atoms unchanged; P-013 stands).
- No removal of `cap`/`op`/`handle`/`tag` parsing — decl forms stay
  load-bearing for unmigrated repos (T-151 stage-3 NO-GO stands until
  the sweep completes).
- No mass migration in this change — P0 is gate + pilot only.
