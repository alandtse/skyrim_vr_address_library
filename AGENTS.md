# AGENTS.md

Guidance for AI coding agents (and human contributors) working in this repository.

## Project snapshot

This repo is the CSV database backing the "Address Library for SKSEVR" mod: a mapping from
stable numeric ids (shared with SE's own community Address Library) to the actual game
addresses those ids resolve to, per Skyrim runtime (SE, AE, VR). `database.csv` is the
hand-maintained source of truth; release CSVs (e.g. `version-1-4-15-0.csv`) and the
published Nexus mod are generated from it by `vr_address_tools.py generate` in the parent
`vr_address_tools` repo, on every merge to `main` via `semantic_release.yml` (which also
handles the Nexus upload — see that workflow for the retry procedure if it fails partway).

Base branch for PRs: **`main`**. Never push directly to `main` — release automation runs
from there on every merge.

## Adding or fixing an id — the actual bar

`README.md` documents the `status` column's confidence scale (0=Unknown through
4=Bit-for-bit-identical) and the row format. In practice:

- **Status 4 requires comparing the whole function's bytes, not a handful of leading
  instructions.** A partial match that happens to look identical for the first several
  instructions is not sufficient evidence — pull the complete byte range for both runtimes
  being compared and diff them.
- **A decompiler's default, auto-inferred signature is not ground truth.** Ghidra's
  calling-convention analysis routinely fails to recognize real parameters (they show up as
  unclaimed `in_EDX`/`in_R8`-style reads) or a real return value (a byte written to `AL`
  right before `RET` with no corresponding `return` in the decompiled output). Verify a
  recorded signature against the raw disassembly, and decompile a real caller too — a
  caller's decompiled call site becomes dramatically clearer once the callee's signature is
  actually complete, which is itself a good cross-check that the fix was correct.
- **New rows go in ascending numeric `id` order, at their actual position — not appended at
  end of file.**
- **CSV quoting must match `csv.QUOTE_MINIMAL`**: quote a `name` field only if it contains a
  comma, quote, or newline; leave it unquoted otherwise. `check-csv.yml`'s bot is *supposed*
  to auto-fix this on every PR touching a `.csv` file, but verify it actually ran (`gh pr
  checks`) rather than assuming — as of this writing it has not run since 2025-09-23. To
  check by hand:
  `python scripts/autofix_csv_quotes.py <changed-file>` and review the diff — but only commit
  the lines your own change actually touched; that script rewrites the *entire* file it's
  pointed at, and this repo's `database.csv` currently carries pre-existing quoting
  inconsistencies elsewhere that are not this PR's problem to fix.
- **Every row needs an SE address.** `database.csv` maps SE address-library ids to VR addresses,
  and `scripts/verify_database.py` rejects a blank `sse` column. A function or global that exists
  only in VR (no counterpart in `SkyrimSE.exe`) has no id to map and does not belong here. Confirm
  the absence in Ghidra on SE before dropping a row, and use the SE address as the id for an SE
  address with no addresslib id.
- **`name` is a compact signature**, as in CommonLib: `ret Class::Method(Type* a_name, ...)`, with no
  space before the parenthesis, `Type*` rather than `Type *`, no `RE::` prefix, and no explicit
  `this`/`a_this` parameter on member functions (static functions have none either). Use `()`, not
  `(void)`. Do not paste a decompiler prototype, and do not use a mod's hook label. Take parameter
  and return types from the raw disassembly, not Ghidra's auto-inferred signature, and use a type
  Ghidra does not have (e.g. `ThreadEvent*`) only when the binary proves it; otherwise use `void*`.
  Data rows are `Type name`.
- **`se_ae.csv`** (`sseid,aeid,confidence,name`) maps this project's SE-numbered ids to the
  separate numeric id space AE's own community Address Library uses for the same function.
  New rows follow the same ascending-order rule. Neighboring ids in a cluster often (not
  always — verify, don't assume) share a constant SE-to-AE id offset; treat that as a
  starting hypothesis to check against the actual AE offsets CSV for the specific id, never
  as sufficient evidence on its own.

## Code quality

- **Comments/descriptions state a fact, not a narrative.** A `name` field is a signature, not
  prose about how it was discovered.
- **Minimal churn** — a PR adding or correcting one id touches exactly that row (and, if
  genuinely necessary, its neighbors' ordering) — not an unrelated cleanup pass over the rest
  of the file, even when running a repo tool surfaces other pre-existing issues nearby.

## Commits & PRs

- Conventional Commits, title ≤ 50 chars. The release is only `id,offset` for `database.csv`
  rows with status ≥ 2, so only those rows carry `feat:` or `fix:`: an id newly released (added
  at status ≥ 2, or raised from below 2) → `feat:`; a corrected VR address, or an id withdrawn by
  lowering its status below 2 → `fix:`. Changes that leave the release output unchanged (names,
  status moves within 2-4 or within 0-1, `se_ae.csv` rows) → `docs:`. Non-data work keeps its
  usual type (`ci:`, `build:`, …). Release commits (`chore(release): X.Y.Z [skip ci]`)
  are bot-authored — never hand-write one.
- Never force-push or rewrite history on `main` without explicit instruction.
- If a fix in a *consuming* repo (e.g. `EngineFixesSkyrim64`, `CommonLibVR`) depends on an id
  or mapping this repo doesn't have yet, land the address-library PR here first and reference
  it from the consumer's PR — a `REL::ID()` call for an id missing from the currently-released
  address library aborts the game at load, it doesn't fail soft.
