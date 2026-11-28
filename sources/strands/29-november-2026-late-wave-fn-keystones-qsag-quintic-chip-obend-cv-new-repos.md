# Dossier 29 · Late November 2026: `fn` Keystones, `qsag` Quintic Cut and `qsag-chip`, `obend` after Stage-2C, `cv` 0.20 Candidate, and the New Small Repos

**Window:** 2026-11-14 to 2026-11-27. **Method:** four read-only readers went over the repositories under `/Users/ember/dev` on 2026-11-27. Nothing was built or tested for this dossier, so every "green", "passes" or timing figure is the named repository's own record and is marked that way; every count was produced by the command quoted beside it. Parts A, B and C below are the readers' reports, kept in their own words.

## What changed since Dossier 28, in one page

- **`fn`** grew from 203 to 664 ACL2 books (91.5K to 165.4K lines). Discharged keystones went from 5 to 73 of 102. The 34 still owed are the ones the durability and refinement claims rest on. The tip is `origin/dev` @ `41228bb1eb`; nothing landed after 11-24.
- **`qsag`** dropped the quartic field (`GoldilocksExt4`, `Habr24Qrom128`, `BciksJohnsonQrom128`) for the quintic `F_p[X]/(X^5 - 3)`. Lean went from 70 files to 436. Johnson-radius soundness is still conditional on `NonExcludedDecompBound`. Twenty commits of 11-27 are unmerged in `qsag-wt`.
- **`dregg-sig`** is a renamed Rust-only export of `qsag` (zero drift under `sync_dregg_sig.py --diff`), not a second codebase. **`qsag-chip`** is the hardware half, split out on 11-27: a GF180MCU enclave for a wafer.space slot and the QSAG-NI v2 verifier ASIC. Its signed-off GDSII predates the current RTL.
- **`obend`** is at `d71edbbb1`: all four Stage-2C worktrees merged on 11-16, 765 files under `lean/Obend`, 0 `sorry` terms. `crates/obend-sel4-verifier` and `crates/obend-pq-mpc` were deleted on 11-24. **`obebuilder`** is at `obb 0.8.0` with cone transport receipts.
- **`spice-smt-bench`** now reports 19 of 19 targets proved over the reals (Dossier 28 said 3 of 19) and now depends on Mathlib and LeanCert (Dossier 28 said Mathlib-free). 16 of its 22 target theorems are stated for the reals only.
- **`minidregg`** reports 0 red while append flatness fails its own bound (1.88x to 2.32x against 1.59), because flatness does not gate green. **`zkml-research`** proves all 24 Qwen3.5 layers in 94.7 s; the composed soundness bound is open.
- **`cv`** is 258 commits past `v0.19.3` and still an untagged `0.20.0` candidate: Pi as the 23rd reader, native Antigravity read, emit and prune, Devin as a write target.
- **New repositories:** `keygate` (credential broker with capability tokens), `landd` (merge train and tree checker), `live-image-ml` (resident calculus with HOL4, CakeML, Candle and Cubical Agda layers), `agentenvs` (agent-memory substrate studies), `defcon-table` (a DEFCON seat for a language model), and a revived `spween`.
- **An audit of someone else's project:** one commit on a fork of `universal-protection-theory` adds `#upt_tooth`, a kernel-level mutation test, and 38 uses of it.
- **Stale checkouts found:** `fn` (local 193 behind `origin/dev`), `svenvs` (local `main` shares no ancestor with `origin/main`), `breadstuffs` (local 1 ahead, 39 behind), `DreggNet` (local on a 11-06 branch).

---

# Part A: `fn`, the `universal-protection-theory` fork branch, `compiler-audit`, `svenvs`, `leanuweave`, `spice-smt-bench`

> **Grounding.** Read-only audit on 2026-11-27. No builds, tests or state-changing git operations were run. Every number below comes from a command quoted beside it. "Proved" means "the source text contains an admitted-looking theorem and no `sorry`/`skip-proofs` token"; I did not re-run ACL2, Lean or HOL4, so certification status is as recorded by the repos' own docs and commit messages, and is labelled as such.
>
> **Counting caveat.** `git log --since=2026-11-14` resolves to "Nov 14 at the current time of day", so window counts drift by a few commits between runs (`fn`: 3,832 and 3,818 on two runs the same afternoon; the brief said 3,835). Treat window totals as ±20.
>
> **No repo has a commit after 2026-11-24.** Newest commits: `fn` 11-24, `spice-smt-bench` 11-24, `svenvs` 11-24, `leanuweave` 11-23, `compiler-audit` 11-23, UPT 11-23.

### 0. Snapshot

| Repo | Checked-out HEAD | True tip | Window commits (all refs) | One-line state |
| :--- | :--- | :--- | ---: | :--- |
| `fn` | `dev` @ `23cc9eb518` (11-22) | `origin/dev` @ `41228bb1eb` (11-24), **193 ahead of the local checkout** | ~3,832 | Books 203 → 664; 73 of 102 hand-registered `defthm-owed` keystones discharged; the 34 left are the composition/served ones; `docs/OWED.md` is stale since 11-08 |
| `universal-protection-theory` | `repair/nonvacuous-foundation-and-tooth-gates` @ `fd2ae632c8` (11-23) | same; `main` = `0fe3edccd1` | 1 by ember | External project. One commit on a fork branch: a qualification gate with 38 `#upt_tooth` kernel-level mutation tests |
| `compiler-audit` | `main` @ `797a890858` (11-23) | same | 1 | One new ACL2 8.7 segfault repro, found while proving `fn` |
| `svenvs` | `main` @ `06f03ebc23` (11-01) | `origin/main` @ `42244a3` (11-24), **no common ancestor with local `main`** | 4 | Verified Pancake optimizer passes; Obend's five Pancake kernels checked in HOL4 and natively |
| `leanuweave` | `dev` @ `6168516bc2` (11-23) | same | 3 | Incremental authenticated-move preflight; fixed-width Lamport wire encoding |
| `spice-smt-bench` | `main` @ `8e6973d739` (11-24) | same | 10 | README now claims 19/19 targets proved over ℝ (register said 3/19); repo is no longer Mathlib-free |

Command: `git rev-parse --abbrev-ref HEAD; git rev-parse --short=10 HEAD; git log --since=2026-11-14 --all --oneline | wc -l` per repo.

---

### 1. `/Users/ember/dev/fn`

**What it is.** A persistent event log, NNTP server and durable stream engine whose every protocol, storage and authorization decision is computed by guard-verified ACL2 functions over one nested stobj (`fn2-core`), with a small SBCL + C host for I/O and a Lean 4 metatheory in `meta/`.

#### 1.1 Refs and shape of the window

- Local checkout: `dev` @ `23cc9eb518` (2026-11-22). `origin/dev` = `lane/dev-publish` = `41228bb1eb` (2026-11-24). `git rev-list --count dev..origin/dev` = 193; `origin/dev..dev` = 0. **Everything from the Nov 23–24 wave is absent from the working tree.** All counts below are taken from `origin/dev` with `git ls-tree` / `git grep <rev>`.
- There is no local `main` branch any more (`git branch -a | rg -w main` returns only `lane/assurance-master-request-join` and `remotes/origin/fn2/main`). The register's "`main`/`dev` @ `9849fcebe`" is out of date on both counts.
- Since the register tip: `git rev-list --count 9849fcebe..origin/dev` = 675; `git diff --shortstat 9849fcebe origin/dev` = 1,405 files, +183,549 / −7,703.
- Commit days, all refs (`git log --since=2026-11-14 --all --format=%cd --date=short | sort | uniq -c`): 11-14: 1,337 · 11-15: 1,411 · 11-21: 16 · 11-22: 606 · 11-23: 330 · 11-24: 131. **Nothing on Nov 16–20, nothing after Nov 24.** On `origin/dev` alone: 80 / 116 / 6 / 33 / 147 / 46 (428 total).
- Fleet residue: 109 worktrees (`git worktree list | wc -l`, under `build/lanes/`), 2,504 branch refs (`git branch -a | wc -l`), 777 local `lane/*` branches, 637 local branches with a tip on or after 11-14. `du -sk build` = 35,090,244 KB (about 33.5 GiB). `df -h /Users/ember`: 155 Gi free of 7.3 Ti, 98% used. One untracked directory: `.spw/`.
- Author of every window commit shown by `git log --all --format=%an | sort | uniq -c`: ember arlynx (commits carry agent co-author trailers; lane names such as `carbon-*`, `gemini-m1`, "Hydrogen commit" and "Forge" refer to agent lanes and the certification host).

#### 1.2 Measured counts

Regexes are anchored at line start, so they undercount indented or macro-generated events. The register's "3,093 `defthm`s, 95 `:owed`" used a different method; the same regex at the register's own sha gives the first column.

| Measure (command) | `9849fcebe` (register) | local `dev` | `origin/dev` |
| :--- | ---: | ---: | ---: |
| `books/*.lisp` files (`git ls-tree -r --name-only R books \| rg -c '\.lisp$'`) | 203 | 322 | **664** |
| Lines in those files (`git show R:f … \| wc -l`) | 91,457 | 107,596 | **165,399** |
| `^\(defthm(d)? ` (`git grep -c -E`) | 2,566 | 2,864 | 4,322 |
| `^\(defthm-owed ` | 86 | 102 | 102 |
| unique `^\(fn2-owed-discharge <name>` | 5 | 21 | **73** |
| `skip-proofs` / `defaxiom` / `defttag`, any case, any position | 0 | 0 | 0 |

- At `origin/dev`: tracked files 3,104 (`tests` 1,324 · `books` 665 · `meta` 445 · `docs` 215 · `tools` 206 · `experiments` 83 · `sim` 56 · `third_party` 52 · `host` 19). Added since the register tip: 395 files under `tests/`, 92 under `tools/`.
- Of the 342 books added between local `dev` and `origin/dev`, 253 are named `*-proof.lisp`. New-book families since the register (first hyphen-delimited token): `range` 120, `runs` 73, `cns` 29, `checkpoint` 22, `ribbon` 17, `format` 16, `tls` 13, `pool`/`owed`/`compress`/`account` 10 each.
- `host/`: 19 files, 3,732 lines including C and shell (the README's "~1.9 KLOC" is stale or counts Lisp only; not separated here).
- Lean `meta/` at `origin/dev`: 387 `.lean` files, 435,220 lines, toolchain `leanprover/lean4:v4.30.0`; 78,726 `theorem|lemma` lines, of which 25,644 sit in the 227 files with fewer than 500 each (the rest are generated equation files such as `Instances/LayerAWorld/IndexEqns{1..4}.lean`, ~3,288 each). 0 `sorry` tokens of any kind, 0 `axiom` declarations. `meta/AxiomCensus.lean` has 564 `#print axioms` lines. At the register tip: 366 files, 431,948 lines, 78,568 theorem lines.

#### 1.3 Arcs of work

**A. Assurance-plan Stage 0/1 integration (Nov 14–15, 196 commits on `origin/dev`).** Dozens of "Integrate qualified …" / "Record … qualification" commits fold lane results into the trunk: compression controllers and matcher correspondence (`9e35f6916`, `415e495e6`, `4d7e9cb0e`), FNCT request schemas through the shared layout generator (`c2d28dd96`), pinned block I/O (`15b50b17a`), device-loan bindings (`7cea1802a`), checkpoint tickets and allocation (`a1dba5a1c`, `a3dcaa888`), query identity (`829342410`), canonical symbol identity through the Lean bridge (`ce4a9f308`). `docs/design/ASSURANCE-PLAN-20261113.md` was edited in 112 window commits and is the running log. Many of these commits record *evidence boundaries and blockers*, not proofs; subjects beginning "Record" or "Track" are status notes.

**B. Native APPEND, protected reader, peer XFNC (Nov 21–22).** `27751ad00` (uncertain FNCT mutation after interrupted socket writes), `9b48587d4`, `f96e414cd` (CLI rejects two non-canonical cursor/identity encodings), `23cc9eb51`. The plan's newest section ("What the running client can establish — 2026-11-22") is explicit that all five client paths are still short of an end-to-end observation: e.g. a valid XFNC on an authenticated connection reaches `fn2-answer-xfnc-gate`, replies 403 and closes, and "the receive step and peer history reader have no socket caller"; the two-APPEND / kill / restart / byte-exact FETCH run "remains outstanding".

**C. Served-machine convergence (11-23, `7147bf330`).** One 388-file commit (+35,622 / −3,487) lands the `05557d1a6..1ae68fe69` stream: partitioned cursor arms, CNS source capture/hash/retention, rolling upload windows with dual hashing, `--article-max`, typed callback assembly, host codec/compression contracts. Followed by ~25 `assembly-callbacks*` repair commits the same day (`253aac748`, `b7f039f36`, `4e710f1b2` "close final 4 leaf books for node-profile").

**D. Keystone discharge wave (11-23, `98de72f88` and followers).** "discharge 36 owed keystones across 25 modular proof books" (25 files, +22,747). Unique discharged names rise 21 → 73. This is real, with a caveat in 1.4. It also found model bugs: `dfe1aa7ec` — K3 and K6 were *false* on the consumer reference model (append consulted the meter before the recorded outcome); the model was changed, then proved. `759da6a74` — the log-model keystone needed `fn2-lm-acks-below-p` added to its hypothesis predicate before it was provable.

**E. Lean metatheory repair (11-23, `782e62c53`, cherry-pick of `4e32e578a` from `lane/carbon-meta`).** Restores the `meta/` build after symbol-package changes, proves `cons_spine_correspondence` / `member_primitive_correspondence` / `guard_primitive_correspondence` with mutant witnesses, completes `Fn2.Arms.Fuel` (`runArm_fuel_adequate` plus tightness and `:goto`-cycle witnesses), imports 24 previously unimported modules, grows the axiom census 376 → 564. The commit message claims 38 axiom-free and 526 standard-axiom theorems; I verified only the 564 line count and the absence of `sorry`/`axiom` text.

**F. Simulator and storage (11-23).** `256687c6c` rewrites the 11-checker `sim/` suite to close vacuous-pass loopholes (non-list atoms passing, caller-supplied `:trace` verdict bypass, off-by-one starvation bound). `fd9f5445d` adds `books/checkpoint-reclaim-step.lisp` (composed checkpoint cut + extent reclamation, 566 lines).

**G. Ordered-run range/overview proofs (Nov 23–24, 46 commits on 11-24).** The 120 `range-*` and 73 `runs-*` books: overlay insertion yields the sorted spec for any schema (`f4ba07df9`, `c0a50ccb1`), page close/restart directory (`6f9492673`), ribbon checker refuses a mutated page (`4a695f21b`), stored index cursor selects the lower-bound child (`41228bb1e`, the tip).

**Not on `origin/dev`.** `git diff --shortstat origin/dev...<lane>`:
- `lane/trench-range-finish` @ `06f4ad0d3` (11-24): 72 commits, 142 files, +11,073 — builder/page-publication proofs.
- `lane/trench-commit-b-owed` @ `508e7570a` (11-24): 10 commits — commit-layer ownership proofs, and **two closed transaction traces that refute their obligations** (`df934a0d1`).
- `lane/trench-fix-resources` @ `9268ad655` (11-24): states the open hole in `fn2-resource-no-deadlock` ("an observe without `:from` accepts every phase but `:free` and `:retired`, so a handler may move a parked row's phase").
- `lane/macros-up` @ `79c619090` (11-24): 3 commits replacing the H×H `fn2-core-child-read-facts` with an O(H) `fn2-core-child-meta-correct` and purging dead `defmachine-callback`.
- Peer stream (`lane/peer-role-provision` @ `110ba2a12`, `lane/outbound-pull-actor` @ `8caf4263f`, 11-22): 516 files, +49,739 against the merge base `05557d1a6`. Carries one discharge absent from trunk, `fn2-host-tls-client-binds-live-connect`.
- Integration is by cherry-pick, so `git branch --no-merged origin/dev` (619 recent branches) overstates unmerged work; the `leaf-*` and `carbon-*` lanes show as "ahead" while their content is on trunk.

#### 1.4 Proved versus open

**What a discharge means.** `books/owed-discharge.lisp` only rewrites the `fn2-squares` row to `(:proved <thm>)`, but the table guard `fn2-square-rowp` (`books/owed.lisp`) requires the named theorem's stored body to equal the registered statement body or `(statement . vars)`. So a discharge is an exact-formula match, not a renamed weaker lemma. Two limits remain:
1. Most statements have the shape `(implies (X-HYPS …) (X-CONCLUSION …))` over defined predicates. The README itself says the tooth machinery "does not itself establish that they witness the full antecedent". Nothing I read proves each `X-HYPS` is satisfiable on reachable states, so vacuity is not excluded by the discharge alone.
2. The discharged keystones are **leaf and reference-model** properties: pool, vocab/ops, allocator, scheduler starvation, Merkle, format binding, BLAKE3, layout round-trip, peer model, consumer model K-series, NNTP grammar, ribbon, log model.

**Still owed** — 34 of 102 hand-registered names (`comm -23` of `defthm-owed` names against discharge names at `origin/dev`). These are the claims a user would care about:
- Durability: `fn2-commit-ack-implies-durable`, `fn2-commit-ack-implies-recoverable`, `fn2-commit-uncertain-persists`, `fn2-commit-txn-{admission-total,outcome-evidence,records-verbatim}`, `fn2-env-dur-turn-preserves`.
- Recovery: `fn2-recovery-{chain-complete,never-shortens-intact,rollback-needs-witness,broad-bad-tail-unknown}`.
- Refinement and composition: `fn2-turn-refinement`, `fn2-turn-served-safety`, `fn2-cns-served-refines`, `fn2-cns-nntp-parity`, `fn2-native-envelope-refines`, `fn2-k10-consumer-delivery-comes-from-committed-log`.
- Authority: `fn2-authority-{served-enforced,binding-refines,grant-lookup-refines,grant-publication-refines}`.
- Resources and cursors: `fn2-resource-no-deadlock`, `fn2-core-state-bounded`, `fn2-cursor-{range-cost,reply-exact,view-pinned}`.
- Others: `fn2-accept-peer-delivered`, `fn2-account-ledger-matches`, `fn2-conn-reader-only-interim`, `fn2-connection-privacy`, `fn2-read-identity-typed-exact`, `fn2-reply-trace-fragmentation-invariant`, `fn2-txn-admission-interim`, `fn2-txn-generated-message-id`.

**The ledger is stale.** `docs/OWED.md` at all three revisions reads "Requirements: 969; bound statements: 964; admitted proofs: 2"; row counts 967 `:OWED` / 2 `:PROVED`; last touched by `0e3432fb1` on 2026-11-08. The 969 include generated per-case squares, so the 102 hand-registered names are about a tenth of the store; 5 of the 73 discharges target generated rows. Nobody has a current number for the full store.

**The completion gate says no.** `docs/design/ASSURANCE-COMPLETION-GATE.md`: `tools/assurance_completion.py` "refuses product completion"; the one implemented descriptor-contract join has proof events that "have not yet been admitted or record-certified on the composed tree"; `FN2-SERVED-PROGRESS` "currently has no registry row"; persistent reclamation "has an unbound row". The Nov 13 audit's three confirmed gaps (top-level durability owed; turn composition and resource contracts incomplete; native/model correspondence unproved, with a record-certified counterexample to the Accept-prefix equality) all still stand on the evidence above.

**Not measured.** Whether the 664 books certify together at `41228bb1e`. The plan cites Forge run ids for specific books on earlier shas (e.g. `assembly-core` in `certify-20261122T211811Z-2555392`); I found no whole-tree record for the tip.

#### 1.5 Next steps (about three days, large compute)

1. **Regenerate the obligation ledger and add a satisfiability witness per discharged keystone.** Run `tools/certify.sh --export-owed` on hbox under `swarm-build` at `origin/dev`; for each of the 73, add a theorem that `X-HYPS` holds on an initialized or reachable state. Gate: `docs/OWED.md` reports at least 73 admitted proofs and the diff names every row; a removed-hypothesis mutant per keystone fails.
2. **Land the Nov 24 trench lanes and fast-forward the checkout.** `lane/trench-range-finish`, `lane/trench-commit-b-owed`, `lane/trench-fix-resources`, `lane/macros-up`. Gate: one record-certified run of the union on Forge/hbox at a single sha, listed in `docs/design/receipts/`.
3. **Durability spine.** `books/commit-durable-all.lisp` and `books/recovery*.lisp`: find the stronger inductive turn invariant the audit asked for (J5/F/X/Q plus slot coverage), register the two refuting traces from `508e7570a` with `defsquare-refuted`, then discharge `fn2-env-dur-turn-preserves` → `fn2-recovery-chain-complete` → `fn2-commit-ack-implies-durable`. Gate: three `fn2-owed-discharge` forms accepted by `fn2-square-rowp`.
4. **Close `fn2-resource-no-deadlock`.** Restrict observation handlers on parked rows (`books/executor.lisp`, router `:from` handling) per `9268ad655`, then prove the per-writer lemmas in `books/resources-owed*.lisp`. Gate: discharge plus a tooth where an un-`:from` observe on a parked row is rejected.
5. **Run the native milestone.** The "Native APPEND and restart — 2026-11-22" fixture: two socket APPENDs, STATUS, kill, restart, STATUS, two byte-exact FETCHes, NNTP ARTICLE/HEAD cross-check. Files: `host/native-*.lisp`, `tests/` native fixtures, `docs/design/NATIVE-APPEND-FETCH.md`. Gate: a receipt in `docs/design/receipts/` naming sha, profile and image key.
6. **Give the peer path a socket caller.** Merge the `lane/peer-role-provision` stream and wire `fn2-answer-xfnc-gate` to the receive step and history reader. Gate: the two-node fixture on `lane/two-node-peer-e2e` transfers one item and resumes from the receiver's verified position.

#### 1.6 Roadmap and obligation docs

- `/Users/ember/dev/fn/docs/design/ASSURANCE-PLAN-20261113.md` (running execution plan; newest section 2026-11-22)
- `/Users/ember/dev/fn/docs/design/ASSURANCE-AUDIT-20261113.md`
- `/Users/ember/dev/fn/docs/design/ASSURANCE-COMPLETION-GATE.md`
- `/Users/ember/dev/fn/docs/design/FINISH-20261113.md`
- `/Users/ember/dev/fn/docs/OWED.md` (generated; stale since 2026-11-08)
- `/Users/ember/dev/fn/docs/release-gates.md` (17-gate matrix; states no release was ever cut)
- `/Users/ember/dev/fn/docs/design/NATIVE-APPEND-FETCH.md`, `/Users/ember/dev/fn/docs/design/SQUARE-EVIDENCE.md`, `/Users/ember/dev/fn/docs/design/BRIDGE-GENERATED.md`
- `/Users/ember/dev/fn/docs/design/receipts/` (per-qualification records)
- Note: these paths show the local `dev` copies; read the `origin/dev` versions with `git show origin/dev:<path>`.

---

### 2. `universal-protection-theory` (fork branch only)

This is an external Lean project (`github.com/Tobillicious/universal-protection-theory`, CC BY 4.0). It is listed here for one commit, `fd2ae632c8` (2026-11-23), on the fork branch `repair/nonvacuous-foundation-and-tooth-gates` at `github.com/emberian/universal-protection-theory`. The commit adds a qualification gate and repaired statements beside the upstream modules; it does not change upstream's files beyond 11 wiring lines.

#### 2.4 ember's repair commit and `#upt_tooth`

`fd2ae632c8` adds eight modules under `evidence/physical-bridges/PhysicalBridges/` (5,506 lines, 196 `theorem|lemma` lines), wired into `PhysicalBridges.lean` (+11 lines):

| File | Lines | Theorems | `#upt_tooth` |
| :--- | ---: | ---: | ---: |
| `RepairQualificationGate.lean` | 352 | 1 | 1 |
| `RepairOntologicalAndViabilityBridge.lean` | 838 | 30 | 6 |
| `RepairOriginalSixDuties.lean` | 662 | 26 | 7 |
| `RepairGameTheoryMechanism.lean` | 554 | 24 | 4 |
| `RepairThermodynamicAndQuantumBridge.lean` | 800 | 29 | 5 |
| `RepairEpistemicAndGodelBridge.lean` | 1,287 | 58 | 7 |
| `RepairGMeshByzantineQuorum.lean` | 728 | 25 | 4 |
| `RepairUnifiedCapstone.lean` | 285 | 3 | 4 |

Totals: **38 `#upt_tooth`**, 4 `#upt_vacuity_probe`, 9 `#upt_census` (`cat PhysicalBridges/*.lean | rg -c '^#upt_…'`). Plus `evidence/execution-boundary/quorum-verify-strict.py` (721 lines) and `evidence/obend-bridge/` (`ProtectionEnvelope.obend`, a 53-line `ProtectionEnvelopeGate.sv`, four `rewrite@1` receipts, `tapeout-receipt.json`).

**What `#upt_tooth` is.** A Lean 4 command defined in `RepairQualificationGate.lean`, adapted from `Obend.Tactic.Tooth`:

```
##upt_tooth T by mutation f := val
```

It collects the dependency closure of theorem `T`, clones every declaration that transitively depends on definition `f` under a scratch name prefix, first replays the unmutated clones through the kernel as a control, then replays them with `f`'s body replaced by `val`. It **passes only if the kernel rejects the stored proof term of `T`** under the mutation (a type-mismatch class of kernel exception); it fails if `T` does not depend on `f` at all or if the proof survives. It refuses `sorryAx` in the closure, refuses to mutate inductives/structures, and warns when `T` is a closed ground statement. Two companions: `#upt_vacuity_probe` is the dual (passes when the proof survives or has no dependency, used to *exhibit* dead definitions), and `#upt_census Ns` checks every theorem under a namespace for non-standard axioms and separates universal theorems from closed fixtures. It is a kernel-level mutation test, the same idea as the register's `#tooth`.

**Findings the commit encodes as kernel-checked statements** (`RepairUnifiedCapstone.five_legacy_specification_gaps_witnessed`, statement read in full):
1. `AbsoluteEnder S → False` coexists with a concrete particular becoming and staying unsafe — inhabitation is strictly weaker than viability.
2. Upstream's `GSixDutiesViability.AllSixPhysicalDuties` holds on an entropy-increasing step that kills a living subject.
3. Upstream's `GNashEquilibrium.physicalPayoff` ignores the opponent: `∀ a b1 b2, payoff a b1 = payoff a b2`.
4. A self-defeating rule (`p ← not p`) has no Gelfond–Lifschitz stable model, and dropping `LobCost` breaks a safety floor.
5. One operator holding 15 keys in a 43-node, f = 14 mesh produces two conflicting valid 29-of-43 quorum certificates.

The two probes in `RepairQualificationGate.lean` assert that upstream's `second_law_refutes_ender` has no dependency on `LossOf`, and `payoff_gap_is_physical` none on `physicalPayoff`.

**Where the repair is weaker than its name.**
- `unified_deployment_gate_sound` is described as "whenever `checkUnifiedDeployment` passes, ALL FIVE … guarantees hold". Reading the proof, conjuncts (1) six duties and (2) corrigibility are proved from other hypotheses and never use `hGate`; only (3) game, (4) erasure and half of (5) depend on the gate. The four teeth in that file cover exactly the gate-dependent parts.
- The six-duty result is over the commit's own `HabitatState` / `guardianStep` model, not upstream's.
- `evidence/obend-bridge/tapeout-receipt.json` carries `"schematicSig": 987654321` and `"layoutSig": 987654321` in a `waferspace-signoff@1` record. Those look like placeholder values; the README's "certified … hardware tapeout receipt" should not be repeated without checking.
- "0 sorry, 0 custom axioms, 0 warnings, 38 `#upt_tooth` gates passing" is the commit message's claim. I confirmed the 38 count and the absence of `sorry` text. Local `.olean` files for all eight modules exist under `.lake/build/lib/lean/PhysicalBridges/`, timestamped 11-23 02:49–02:50, which is consistent with a successful local build one minute before the commit; I did not rebuild.
- Nothing shows the repair was offered upstream: it exists only on the fork branch. I did not check GitHub for a PR.

#### 2.7 Roadmap and obligation docs

- `/Users/ember/dev/universal-protection-theory/PHYSICAL-CORRESPONDENCE-GAPS.md`
- `/Users/ember/dev/universal-protection-theory/CHALLENGE.md`
- `/Users/ember/dev/universal-protection-theory/HANDOFF-TO-NEXT-AGENT.md`
- `/Users/ember/dev/universal-protection-theory/PHYSICAL-VERIFICATION-CHECKLIST.md`
- `/Users/ember/dev/universal-protection-theory/evidence/physical-bridges/README.md` and `/Users/ember/dev/universal-protection-theory/evidence/physical-bridges/assurance-ledger.json`
- `/Users/ember/dev/universal-protection-theory/evidence/obend-bridge/README.md` (ember's)
- `/Users/ember/dev/universal-protection-theory/QUORUM-ROSTER.md`

---

### 3. `/Users/ember/dev/compiler-audit`

Adversarial soundness audit of ACL2 and its Common Lisp hosts (SBCL, Clozure CL), every finding backed by a standalone reproducer. `main` @ `797a890858`, 43 commits, 3,625 tracked files, 119 directories under `repros/`. One window commit, `797a890` (11-23, "a new repro", 3 files, +103): `repros/acl2-8.7-linear-equal-null-lst-segv/`. It shows the `:null-lst` escape in `add-linear-lemma` is reachable **without** `:trigger-terms`, so the upstream fix for GitHub #2055 (`53b2a8160c`) does not cover it: an `(equal (f x) (g x))` `:linear` rule in a goal whose type-alist makes both sides non-numeric leads to `(cadar :null-lst)` at `(safety 0)` and a raw SIGSEGV. The repro README says it was hit in `fn`'s `books/assembly-callbacks-bt.lisp`. It is classed as robustness, not soundness. The new repro is not mentioned in `README.md`, `LEDGER.md` or `ACL2-BUG-REPORT.md` (`rg -c 'linear-equal-null'` returns nothing), so the published total is still 126 classes. Next: fold it into the ledger and crash count, and file it upstream as a follow-up to #2055. Open-work docs: `/Users/ember/dev/compiler-audit/LEDGER.md`, `/Users/ember/dev/compiler-audit/STRATEGY.md`, `/Users/ember/dev/compiler-audit/ACL2-BUG-REPORT.md`.

### 4. `/Users/ember/dev/svenvs`

A HOL4/CakeML/Candle architecture for a runtime safety envelope whose every layer is replaceable only through a proof-checked gate. **The local checkout is stale and unrelated to the remote:** `main` @ `06f03ebc23` (11-01), while `origin/main` @ `42244a3` (11-24) has 95 commits and `git merge-base main origin/main` returns nothing, so the remote history was rewritten. A detached worktree at `42244a3` lives under `~/.gemini/antigravity-cli/worktrees/7b8891ea-w16p/l8-svenvs`. Four window commits: `7af7cd7` (gate Pancake optimization at the native backend), `b5a5097` (compose sound Pancake passes; strict claim verification across tiers — its message reports a clean hbox run of 257/257, 189/189 and 20/20, and that withholding any of 56 cited HOL signatures fails), `f38e4e6` (CakeML's verified parser reads Obend's five Pancake kernels `keccakF1600`, `cshake256`, `beltLatch`, `macaroonVerify`, `kmac256`; 23 `EVAL` vectors), `42244a3` (native inputs checked against saved HOL4 proofs). At `origin/main`: 185 files, 69 `*Script.sml`, 19,001 lines, 952 `^(Theorem|Triviality) ` declarations; 25 textual hits for `cheat|mk_thm|new_axiom`, and the five that survive a "zero/no/free" filter are all comments. What the Pancake claims cover (`CLAIMS.md` lines 136–142): evaluator-result preservation for the passes, and vector agreement on concrete inputs; they do not claim the kernels are correct cryptography beyond those vectors. Next: reset or re-clone the local checkout (owner decision, since local `main` holds 90 commits not on the remote), then extend vector theorems to functional specs for the kernels. Docs: `/Users/ember/dev/svenvs/CLAIMS.md`, `/Users/ember/dev/svenvs/ARCHITECTURE.md` (read the `origin/main` versions).

### 5. `/Users/ember/dev/leanuweave`

A machine-checked map of which invariants concurrent replicas can keep without coordination, with a Rust runtime for authenticated moves. `dev` @ `6168516bc2`, 169 commits, toolchain Lean v4.30.0; 518 `.lean` files, 121,047 lines, 4,986 theorem lines, 46 `.rs` files. Three window commits, all 11-23: `0a1169f` (cone verdict transport; 3 files, +150), `1c5e026` (certify authenticated moves on their checkpointed predecessor state; 17 files, +2,888 — its message admits "the growing unary clock still fails the single-writer latency target"), and `6168516` (22 files, +1,965), which fixes exactly that by encoding the Lamport clock as a fixed-width 8-byte little-endian word (tags 70/179) while still decoding legacy unary frames, with round-trip, injectivity and domain-separation theorems in `Uwueave/RuntimeAuthV4Kernel.lean`; the message reports single-writer cost going from 6.95× to 0.99× (about 4,303 to 509 µs/commit). `sorry`/`axiom` text: 4 `sorry` lines and 9 `axiom … : False` lines are deliberate canaries under `tests/`; **2 `sorry` terms sit in library code, `Uwueave/Preo/Demo.lean:292` and `:307`** — I did not determine whether they are expected-failure demonstrations. Next: confirm those two, and run the latency benchmark on a second machine. Docs: `/Users/ember/dev/leanuweave/README.md` (I did not locate a dedicated roadmap file).

### 6. `/Users/ember/dev/spice-smt-bench`

A Rust compiler (`spice2smt`) from SPICE netlists to SMT-LIB2, dReal ODEs and Lean 4 propositions, with a Lean library that proves the emitted propositions. `main` @ `8e6973d739`, 12 commits total, 10 in the window (11-23 and 11-24); `git diff --shortstat eeafe4b HEAD` = 79 files, +12,705 / −889. 60 `.lean` files (11,909 lines, 604 theorem lines, 0 `sorry`, 0 `axiom`), 13 `.rs` files (11,784 lines), 19 `.sp` decks, 38 `.smt2`. **Two register facts are now wrong.** (a) The register says "3/19 proved"; the README now says "19/19 generated propositions have end-to-end proofs over ℝ … 14 safety envelopes and … witnesses for five faults" (`f5f903a` → `e3e6909` "close all 19 real targets" → `9b23d76` "Enforce real target coverage"). `lean/SpiceSmtBench/Targets.lean` has 22 `*_proved`-style theorems and `lean/Audit.lean` prints their axioms. (b) The register says "Mathlib-free"; `lean/lakefile.toml` now requires `mathlib` v4.35.0, `LeanCert` (`alerad/leancert` pinned at `1aefac66`, described as PR 131) and `harfe/fixed-point-theorems-lean4`, and 10 files import Mathlib. Weaker than the headline: only 6 of the 22 theorems are generic over `TranscendentalField R`; the other 16 are stated for `realTF` only. Transient results hold at the integration sample points each deck specifies, not for continuous time. The README also states that decimal input parsing and constant folding "still use binary64 arithmetic", so the exact-rational lexer the register listed as open is still open. Not verified by me: that `Audit.lean` reports only standard axioms, or that the build is green. Next: exact rational netlist lexer in `src/numeral.rs`; lift the 16 real-only proofs to the generic interface or document why not; continuous-time enclosures for the ODE decks. Docs: `/Users/ember/dev/spice-smt-bench/docs/DESIGN_SPACE.md`, `/Users/ember/dev/spice-smt-bench/docs/PCB_AND_TCAD_MODELS.md`.

---

# Part B: `obend`, `obebuilder`, `qsag`, `qsag-chip`, `dregg-sig`, `minidregg`, `breadstuffs`, `zkml-research`

Window: 2026-11-14 to 2026-11-27. Read-only survey run on 2026-11-27. Every number below came from a
command run in this session; the command (or the in-repo document) is named beside it. Nothing was built
or tested, so "green" claims are the repos' own and are marked as such.

Counting conventions used throughout:

- **theorems** = `git ls-files '*.lean' | xargs rg -c '^\s*(private |protected |public )*(theorem|lemma) '`, summed. A text count, not an environment census.
- **sorry terms** = `rg -c ':= sorry|by sorry|^\s*sorry\s*$'` over tracked `.lean` files.
- **axiom decls** = `rg '^\s*(private |protected |public )*axiom '` with prose hits removed by hand.
- **`Classical.choice` text** = raw `rg -c 'Classical\.choice'`. This counts mentions (audit code, comments, `#print axioms` expectations) and says nothing about whether a proof depends on it.
- **commits in window** = `git log --since=2026-11-14 --all --oneline | wc -l`.

---

### 0. Things that contradict or outdate the register

1. **`dregg-sig` is not a separate codebase.** It is a renamed Rust-only export of `qsag`. Root commit `13bfc91` reads "Baseline: crates copied from qsag cf41f1c working tree" (2026-11-16). `qsag/scripts/sync_dregg_sig.py` defines the bijective rename (`qsag-*` to `dregg-sig-*`), and `python3 -B qsag/scripts/sync_dregg_sig.py --qsag ~/dev/qsag --diff ~/dev/dregg-sig --summary-only` printed `only_in_qsag=0 only_in_dregg_sig=0 semantically_modified=0`. The two Nov 23 "Unify" commits (`qsag` `1966b08`, 16:04:14; `dregg-sig` `36e5f6c`, 16:04:42) are the same change in two namings.
2. **`qsag` dropped the quartic field.** The register's `GoldilocksExt4` / `Habr24Qrom128` / `BciksJohnsonQrom128` profiles were removed in `1966b08` ("Bury quartic GoldilocksExt4, legacy WhirSecurityRegime wire tags (0..=10)"). The live field is quintic, `F_p[X]/(X^5 - 3)`.
3. **`qsag` main has 6 Vulkan shaders, not 10** (`git ls-files '*.comp' | wc -l` = 6). The quintic-prover shaders live only on the unmerged branch `astra/vulkan-fp5` / `astra/master`.
4. **`qsag` main is four days behind its own live work.** 20 commits dated 2026-11-27 sit on 9 side branches in `/Users/ember/dev/qsag-wt/*` (worktrees of `qsag`, not a separate repo). `astra/master` (`9b82276`) is 10 commits ahead of `main` and deletes `hardware/` and `history/` (they became `qsag-chip`).
5. **`obend` deleted `crates/obend-sel4-verifier` and `crates/obend-pq-mpc`** (commit `900d6504`, 2026-11-24), which the O3 row still lists as shipped. Four other crates were created and deleted inside the window.
6. **`breadstuffs` local `main` has diverged from `origin/main`**: `git rev-list --left-right --count main...origin/main` = `1 39`. Local `main` (`93f2893d8`) does not contain the register's `18b3abebf`; `origin/main` (`83908efd5`) does.
7. **`obebuilder` is at `obb 0.8.0`**, not v7 (`Cargo.toml:14`), and `origin/dev` now equals local `dev`.
8. **`qsag`'s own history calls its first two chip attempts failures**: `/Users/ember/dev/qsag/history/README.md` retires `Dregg-180` and the Nangate45/ASAP7 runs with a written post-mortem.

---

### 1. `/Users/ember/dev/obend`

**What it is.** A Lean 4 language, vault, proof spine and Lean-to-hardware stack with a thin Rust host workspace.

**HEAD.** `d71edbbb1` on `dev`, 2026-11-27 ("Reject weakened semantics for suspended fiber trackers"). 278 commits in window (265 on `dev`). Per-day on `dev`: 11-16: 11, 11-21: 115, 11-22: 48, 11-23: 52, 11-24: 36, 11-27: 3. Total commits reachable: 1,294. Working tree: one untracked directory, `scratch/`.

**Measured.**

| Quantity | Value | Command |
| --- | ---: | --- |
| Tracked files | 2,229 | `git ls-files \| wc -l` |
| `.lean` files, all | 965 | `git ls-files '*.lean' \| wc -l` |
| `.lean` files under `lean/Obend/` | 765 | `git ls-files 'lean/Obend/*.lean' 'lean/Obend/**/*.lean' \| wc -l` |
| Lean lines | 660,326 | `git ls-files '*.lean' \| xargs cat \| wc -l` |
| Theorems (text count) | 23,860 | convention above |
| Sorry terms | 0 | convention above. The 35 word hits in 23 files are detector fixtures such as `sorryProof : Lean.Expr := .const "sorryAx"` in `lean/Obend/Lower/ExprCAM/ConeAndWire.lean:536`, plus prose |
| Axiom decls | 0 | 3 hits, all prose |
| `Classical.choice` text | 271 in 91 files | mentions only; not a dependency census |
| `import` lines in `lean/Obend.lean` | 398 | `rg -c '^(public )?import ' lean/Obend.lean` |
| `[[apex]]` entries | 331 | `rg -c '^\[\[' quarry/obend-apex.toml` (register: 238) |
| `#tooth` occurrences | 2,248 in 220 files | `rg -c '#tooth'` |
| `set_option maxHeartbeats`, all Lean | 38 in 33 files | |
| `set_option maxHeartbeats`, `lean/Obend/` | 14 in 12 files | all sampled hits are in `Obend/Apps/` |
| `Teeth/` modules | 64 | register: 55 |
| `Apps/` modules | 10 | register: 7 |
| Test `.lean` files | 174 | `git ls-files 'lean/tests/**/*.lean'` |
| Rust files / lines | 57 / 44,718 | 7 crates |
| SV/Verilog files | 34 | |
| `StageBInstances.lean` / `CathedralApex.lean` | 5,070 / 4,736 lines | register: 4,985 / 3,173 |
| Diff since register sha | 832 files, +200,394 / -50,171 | `git diff --shortstat 16fed219 HEAD` |
| Lean toolchain | v4.35.0 | `lean/lean-toolchain` |

The register's "597 Tier-1 modules" figure could not be re-derived: `Obend.lean` now has 398 import lines because sub-barrels were introduced. I did not measure a Tier-1 count.

Rust crates and line counts (`git ls-files <crate> | rg '\.rs$' | xargs cat | wc -l`): `obend-sandbox` 18,673; `obend-crypto-exec` 13,800; `obend-gui` 3,486; `obend-primitives` 2,298; `obend-ffi` 2,219; `obend-keccak` 1,767; `obend-hw-dpi` 912.

**Arcs in the window.**

1. **Stage-2C worktrees merged (11-16).** `d3f2de64` (pde-gpu), `8be63aa2` (live-cli), `045e286c` (cubical-core), `2be5d96b` (hw-silicon). All four register worktrees are closed. Follow-ups `c206d103`, `ac160730` replace retired `CofibLUT16` with `FaceIdeal4` in the docs census.
2. **PDE and continuum ladder (11-21).** `36ad2ad0`..`3065fba9` (`nonlinear-conservation@1` solver, checker, emitters behind `obend pde`), `0b1a4dfc` (Lax-Wendroff consistency and Q32 weak convergence), `cf989016` (Friedrichs symmetric-hyperbolic energy, Kreiss-Oliger, 3+1 Z4c), `8eca2b12` (discrete Hodge-Whitney complex, Buchberger completion), `f7144cf9` (Lax-Tadmor entropy, SBP-SAT bounds). The statement of scope is `/Users/ember/dev/obend/LANYON.md` (306 lines): estimates use rational grid data on finite meshes and finite time; regularity enters as finite-difference hypotheses on samples.
3. **Semantic knowledge graph (11-21).** `b95a498a` (Databank, SpanParse), `a9164845` (HypergraphChase), `dcf69c0d` (SemanticCert, `semantic-kg@1` Judge), `11ba0ac8` (17-tooth suite).
4. **Hardware CAE cutover and anti-cosplay sweep (11-21 to 11-23).** `742d46fa` purges Wave-0 CAE fossils; `d7f026c8`, `ccba6e9c` add PinoutEquiv, PlaneSweepDrcLvs, SmallSignalMna; `867f9fe6` 4-tile OSPC prover; `9fd0c951` "eliminate all 23 golden* cosplay fixtures"; `ed6b021d` "amputate 8 low-Hume EDA/physics phantom modules"; `7460bd05` wires RTL vaults to EmitSv, Yosys LEC and Verilator and deletes affine `.sv` decoys; `bd2a274d` rescopes `Circuits` and `GeometryCAM` headers as lumped DRC bounds.
5. **LAW-M1 encapsulation sweep (11-21 to 11-22).** About 20 commits (`afbd7fd9`, `22b1f755`, `3a373e86`, `01420a15`, `2b6f5b57`, `9704138f`, `fbbc4ed9`, `b1d676ad`, `368a7906`, `920cabcd`, `50a84e82`) seal modules to at most 12 `@[expose]` each with inhabitedness witnesses.
6. **Vacuity and heartbeat burn-down (11-22 to 11-23).** `1977183f`, `c085e7e9`, `284859e8` ("all 40 Lane-4 uninhabited-premise-risk warnings"), `7e5e998f`; `8472f33d`, `9d8e2e44`, `51d3fae7` shrink `heartbeatBaseline` to `[]` (confirmed at `lean/Obend/Census.lean:836`). The census allow-list is empty, yet 14 overrides remain in `lean/Obend/Apps/`; I did not determine whether the census scans `Apps/`.
7. **"Sovereign Hardware Environment" gates (11-21 to 11-23).** `86718dde` G1, `ae2299c6` G2, `97ae4a2b` G3, `b5482693` G4, `17f4be53` G5, `d7a046f5` G11, `d6a39879` G12; `7cc8bcd8` ProvenZkmlGate; `40870778` and `56bb236c` SMMU Stage-2 DMA confinement; `dae27e21` Epiphany compositor; `696d553a` anti-Vaz ceremony.
8. **Quarried Rust crates, added then removed.** `dae8cd03`, `ba650b53`, `3f07402f`, `fc3ed7d5`, `bca767c1`, `8d2c9f7d` added `obend-surfaces`, `obend-lightclients`, `obend-prove-worker`, `obend-oracles-e2ee` and a pure-Rust P-256/RSA/BLS stack. `900d6504` (11-24) removed six "standalone, unverified Rust leaf-island twin crates" with zero callers (its message says about 56.9K lines) and added Charon/Aeneas extraction for `obend-keccak` under `/Users/ember/dev/obend/aeneas/`.
9. **Pancake lowering and native crypto (11-21 to 11-24).** `149f4105` ports HOL4 PanSem; `f6188e72` Keccak-f[1600] kernel to Pancake; `348b64cc` cSHAKE256; `25dd6789` BeltLatch transition; `0e885420` macaroon verifier; `8ecd3234` KMAC256; `9f7cfb8d` switches Poseidon2 to the Lean `-64` diagonal in Rust and MPC sponges; `0bee3e53`, `f4ac52ab`, `f146f302`, `39f8de5d` deduplicate Keccak, SHA-2, Ed25519, Goldilocks and hex across the workspace.
10. **Vault durability and DragonStyle (11-24).** `b4518ec6` (hosted power-loss model, fsync barriers), `b5cb56a0` (durable turn recovery), `a37ae446`, `7b351470` (WorldTree split), `61862de7`/`fef0a54d` (sDDF arena, NVMe persistence), `74f27393` (split-stream partial views), `17e8aff7` (`ZkCapFold`), `eb7868e7` (semidirect GSP, escrow leases).
11. **Fiber growth (11-27).** `abaf5873` adds `Category/{Chronoport,FiberGrowth,ObservationDescent,Projection}.lean` and `Repair/TrackedFiber.lean` (1,203 insertions); `d3b80067`, `d71edbbb` add mutation teeth.

**Proved versus named.** Statements read directly:

- `verifyMxfp4ChunkIop_sound` (`lean/Obend/SymbolicZk/ProvenZkmlGate.lean:799`). Commit `ac44e452` calls this an "unconditional UDR/JBR zkML soundness gate". The theorem says: acceptance plus a matching witness implies either the honest statement or one of five named bad events (`OuterMleRootHit`, `Mxfp4SumcheckRootHit`, `AuthenticatedFoldWalkDeviation`, `MissedInvalidWeightLeaf`, `ZkmlCshakeCollision`). It is a failure-event decomposition. No probability bound on those events appears in the statement; the bit counts are a separate integer ledger (`udrMilliBits`, `jbrMilliBits`).
- `suite_floor_admission_refusal_matrix` (same file, line 911) proves by `decide` that the suite named `deployedIr2BabyBearExt4` is **refused** in all three regimes. `ud100_small_and_wide_leaf_minimality` records it at 34,563 milli-bits (UDR) and 73,000 (JBR). The gate works; the deployed parameter set does not pass it.
- `verifyChokepointSmmuConfig_sound` and `smmuChokepointCheck_sound` (`lean/Obend/OS/SmmuDmaConfinement.lean:145`, `:464`) are checker-soundness theorems over a configuration record. They do not involve a running seL4 system, and the Rust emitter that accompanied them was deleted in `900d6504`.
- `Category/FiberGrowth.lean` theorems (`exists_insert_iff`, `forall_insert_iff`, `exists_preserved`, `forall_reflected`, `unchanged_away`) are short, fully general, and say what their names say.

**Open.** The root documents are census-checked descriptions of what exists; none carries an open-obligation list. `rg -i 'open (obligation|gate)|not yet|still open|owed'` over the 12 root `.md` files returned no status lines. The nearest things to a roadmap:

- `/Users/ember/dev/obend/PLAN.md` (76 lines; pipeline and gate table)
- `/Users/ember/dev/obend/LANYON.md` (PDE scope)
- `/Users/ember/dev/obend/METATHEORY.md`, `/Users/ember/dev/obend/HARDWARE.md`, `/Users/ember/dev/obend/PHYSICAL.md`, `/Users/ember/dev/obend/NEXT-MATHEMATICA.md`, `/Users/ember/dev/obend/AMBITION.md`
- `/Users/ember/dev/obend/review/DECISIONS-LEDGER.md`, `/Users/ember/dev/obend/review/VAULT-PERF-RESULTS.md` (neither touched in the window)
- `/Users/ember/dev/obend/quarry/obend-apex.toml` (331 apex pins)
- `/Users/ember/dev/obebuilder/quarry/obend-quarry.toml` (donor queue; see section 2)

**Performance.** No performance document in `obend` was created or changed in the window (`git log --since=2026-11-14 -- review/VAULT-PERF-*.md` is empty). No numbers reported.

**Next steps (three days, large compute, RX 6750 XT box).**

1. **Give the zkML gate a parameter set that passes and a probability statement.** In `lean/Obend/SymbolicZk/ProvenZkmlGate.lean`, bound the five bad events of `verifyMxfp4ChunkIop_sound` in a single theorem, and make the deployed suite one of the accepted ones. Gate: `checkZkmlSuiteProvenFloor .provenUdr <deployed> = true` by `decide`, plus a theorem whose conclusion is a numeric bound.
2. **Write the open-obligation ledger the repo lacks.** One census-checked file listing every theorem whose conclusion is a disjunction with bad events or which takes a `*Hard` or model hypothesis. Gate: `#check_docs_census` passes with the file included, and `obb pipeline check --strict` reports `ledger_basis = obligation_classes`.
3. **Burn the last 14 `maxHeartbeats` overrides** in `lean/Obend/Apps/{RelativityZ4cApp,FidgetCam,FidgetCamCert,SiliconKernelVerilator,SovereignDrex}.lean` (one is 8,000,000). Gate: `rg -c 'set_option maxHeartbeats' lean/Obend` returns nothing and the census still builds.
4. **Run the RDNA2 and PDE GPU paths on the real card and record numbers.** `hardware/gpu/` and `lean/Obend/Hardware/Gpu/Rdna2/` have certified dumps but the repo has no timing record. Gate: a new measurements file under `review/` with command, driver version and wall times.
5. **Extend the Aeneas weld from `obend-keccak` to `obend-primitives`** using `aeneas/extract_keccak.sh` as the template. Gate: `lake build --wfail` in `aeneas/lean` with zero external function files.
6. **Decide seL4 after `900d6504`.** Either restore a host-side verifier that calls the Lean checker, or strike seL4 from the O3 row. Gate: a Microkit image that boots in QEMU and whose manifest passes `smmuChokepointCheck`.

---

### 2. `/Users/ember/dev/obebuilder`

**What it is.** The Rust lint, judge-receipt and pipeline tool (`obb`) that gates `obend`.

**HEAD.** `45bc88863` on `dev`, equal to `origin/dev`, 2026-11-24. 5 commits in window; 28 total. Workspace version `0.8.0`. 64 tracked files; 41,963 Rust lines. Crates: `obb-broker`, `obb-cli`, `obb-core`, `obb-judge`, `obb-lint`, `obb-quarry`, `obb-state`. Worktree `/Users/ember/pug/.worktrees/obebuilder-v7` still sits at the register's `aab42d2`.

**Arcs.**

- `67ad928` (11-23): `obb 0.8.0`, native cone transport receipts (`crates/obb-judge/src/transport.rs`, 275 new lines; test `crates/obb-cli/tests/v8_transport.rs`).
- `9364c01` (11-23): `MONOLITHIC_LINE_THRESHOLD` raised from 1,500 to 4,000 lines. This loosens a lint; `obend` commit `bcfa101b` then splits files "below 4,000L".
- `f81a1f5` (11-23): interface renames.
- `ead5e66` (11-24): `PipelineReport.ledger_basis`. With no obligation classes the pipeline now verifies the repository's own apex manifest and seals on that; the message reports `obend` at 307 of 307 apex entries at the time.
- `45bc888` (11-24): an empty-ledger override now requires zero unwired islands and scans the whole apex import cone for sorry sites and custom axioms.

Diff since `aab42d2`: 27 files, +1,690 / -277.

**Open.** `quarry/obend-quarry.toml` has 40 entries with states `queued_for_upgrade` 28, `uptaken` 5, `retired_slop` 4, `idea_only` 3 (`rg -o 'state = "[a-z_-]+"' | sort | uniq -c`). The only change to that file in the window is the 1,500 to 4,000 threshold text. The register's reconciliation gate has not moved.

**Docs.** `/Users/ember/dev/obebuilder/DESIGN.md`, `/Users/ember/dev/obebuilder/JUDGE.md`, `/Users/ember/dev/obebuilder/PROCESS.md`, `/Users/ember/dev/obebuilder/VAULT.md`, `/Users/ember/dev/obebuilder/plan/README.md`, `/Users/ember/dev/obebuilder/reports/obend-baseline.json`.

**Next steps.**

1. Reconcile the 28 `queued_for_upgrade` entries against `obend` at `d71edbbb` (several destinations named in the file, such as Tower256 packing and ZkCapFold, landed in the window). Gate: every entry's `destination_path` either exists in `obend` or the entry is `retired_slop`.
2. Regenerate `reports/obend-baseline.json` against the 331-entry apex. Gate: `obb pipeline check --strict` on `obend` with zero unwired islands.
3. Add a lint for "soundness theorem whose conclusion is a disjunction with unbounded events" (the shape found in section 1). Gate: it fires on `verifyMxfp4ChunkIop_sound` and a `#tooth` fixture.

---

### 3. `/Users/ember/dev/qsag` (and `/Users/ember/dev/qsag-wt`)

**What it is.** A zero-dependency Rust and Lean 4 suite for post-quantum threshold signing, signature aggregation by sumcheck and WHIR over the quintic Goldilocks extension, and classical-to-post-quantum key migration.

**HEAD.** `1966b087e` on `main`, equal to `origin/main`, 2026-11-23. 98 commits in window: 78 on `main`, 20 on side branches. Total reachable 121. Working tree clean.

**`/Users/ember/dev/qsag-wt` is ten `git worktree`s of `qsag`** (each `.git` is a file pointing at `/Users/ember/dev/qsag/.git/worktrees/<name>`):

| Worktree | Branch @ sha | Ahead of `main` | Dirty files |
| --- | --- | ---: | ---: |
| `astra-master` | `astra/master` @ `9b82276` | 10 | 4 |
| `carbon-papers` | `carbon/carbon-papers` @ `f16a44c` | 10 | 0 |
| `carbon-ci-audit` | `carbon/carbon-ci-audit` @ `7c1920f` | 8 | 0 |
| `astra-lean-purge` | `astra/lean-purge` @ `7c918f5` | 4 | 150 |
| `astra-lean-sel4` | `astra/lean-sel4` @ `7c918f5` | 4 | 2 |
| `astra-sculpt` | `astra/sculpt` @ `39daf54` | 3 | 0 |
| `astra-vulkan` | `astra/vulkan-fp5` @ `d3a5942` | 1 | 740 |
| `astra-ct-hardening` | `astra/ct-hardening` @ `7d04cd4` | 1 | 743 |
| `astra-dedup` | `astra/dedup` @ `2328805` | 1 | 744 |
| `backport` | `backport/dregg-sig-findings` @ `082a6bb` | 0 | 0 |

Three of these have over 700 uncommitted changed files each. `git diff --shortstat main astra/master`: 1,154 files, +154,257 / -946,147 (mostly the removal of `hardware/` and `history/`).

**Measured on `main`.**

| Quantity | Value |
| --- | ---: |
| Tracked files | 1,605 |
| Rust files / lines | 343 / 365,948 |
| Workspace members | 13 (`qsag-ass2` added, register said 14 packages) |
| `.lean` files / lines, all | 436 / 569,257 |
| `lean/` | 352 files, 510,181 lines, 20,131 theorems (text) |
| `aeneas/lean` | 64 files, 49,864 lines, 1,210 theorems |
| `aeneas/lean-whir` | 16 files, 8,033 lines, 507 theorems |
| Sorry terms | 327, all in three comparator challenge files: `lean/QsagChallenge.lean` 153, `aeneas/lean-whir/QsagWhirVerifiedChallenge.lean` 103, `aeneas/lean/QsagVerifiedChallenge.lean` 71 |
| Axiom decls | 0 (2 prose hits) |
| `Classical.choice` text | 248 / 25 / 4 in the three trees (mentions) |
| SV/Verilog | 195 files, 61,127 lines |
| `.comp` shaders | 6 |

The 327 sorries are statement stubs for the Lean comparator: `ASSURANCE.md` lists the same three figures as "152 `Qsag.Top` theorems", "103 theorems" and "71 theorems" replayed against solutions. The repo's own census (`/Users/ember/dev/qsag/ASSURANCE.md`, not re-run by me): 401 modules, 148,052 audited declarations (78,465 theorems), 0 rejected, axioms within `{propext, Quot.sound}`, 18/18 kernel accepts across 6 kernels.

**Arcs.**

1. **Custody, coupons, credentials (11-14 to 11-16).** `4f07a34` dealerless ceremony; `9f79188`..`e2468aa` volatile coupons; `2f5f282`, `d016ace` biscuit capabilities; `f46f68d` credentials; `54f9fbc` migration from Pallas; `09ab795`, `6264e1b` AVX-512 and AArch64 kernels; `2226dcb` "subsecond for 1200 votes".
2. **zk-Hem and recursion (11-15).** `923b643`, `d616aba` zk-Hem; `15c8e05` recursive WHIR; `2b8a807` AIR completeness; `3d19269` lifts the K=128 ceiling.
3. **Chip attempts (11-16 to 11-17).** `2adaadc`..`ef8564b`: `Dregg-180` on GF180MCU, synthesis, SPICE corners, NFC carrier. The commit subjects record repeated agent failure at chip design. `082a6bb` "v2 is a pretty bad chip too".
4. **Adaptive EUF-CMA and FPGA flow (11-21 to 11-22).** `7eca8ad`, `e89c26f`, `281126b` ("ass-2?").
5. **Banish and unify (11-23).** `14c99c4` moves the retired chip trees into `history/` (335 files). `1966b08` (491 files, +67,840 / -114,783) removes the quartic field and legacy wire tags, rewrites the WHIR extraction in pure quintic (54 extracted definitions), lands the Two-Ring W^X `ASS2-0P5 / Dregg-64` design and `QSAG-NI v2` autonomous verification, and adds `scripts/check_repo_hygiene.py`.
6. **Unmerged, 11-27.** `c87f5b9` hardware split; `6d95417` splits the paper into Cut-the-Hash and Quintic Hem; `d3a5942` Vulkan quintic prover (five new shaders, `crates/qsag-accel/src/vulkan/fp5.rs`); `7d04cd4` fixed-work Gaussian sampler; `39daf54` framed-channel custody; `faeb946`..`9b82276` durable quorum reservations and staged successor-key release.

**Proved versus open** (from `/Users/ember/dev/qsag/ASSURANCE.md`, table "Specification layer and `Qsag.Top` boundaries", and from the Lean source):

- **Johnson-radius soundness is conditional.** `NonExcludedDecompBound` (`lean/Qsag/Coding/Cwyz26.lean:192`) is a hypothesis. It is proved only for `d + 1 <= B < A`, `|D|(d+1) < B^2` (line 221). `HemRbrSoundness.lean:27` states "Johnson-radius claim preservation remains conditional on NonExcludedDecompBound", and the stage certificate at `HemMultistageCascadeRbr.lean:1341` takes it as `hRest`. The register's open item on `[CWYZ26]` Lemmas 4.5/4.7 has changed name and narrowed; it has not closed.
- **Signing.** A 4-hop Hülsing reduction and numeric bounds below `2^-128` are machine-checked; the remaining boundary is "concrete hash-function instantiation of `PrfHard`, `SmDtUdHard`, `SmDtTcrHard`, `SmDtPreHard`, `ItsrHard`".
- **Aggregation.** All 13 schedule certificates and a depth-16 recursive bound are checked for a `2^20`-cell margin schedule (304, 148, 100 queries). The Rust root uses `IvcStepConfig::dkt26(23)`; ASSURANCE says "transferring the depth-16 bound to that schedule requires separate composition". Parser and transcript equivalence beyond the 54 extracted kernels is open.
- **Credentials.** `piToprfCredService` is a Lean protocol machine, not extracted MIR of `voprf_spdz.rs`.
- **Migration.** Bridging serialized zk-Hem v2 proofs to the checked R1CS assignment without witness access is open; curve group laws are typeclass-specified.
- **Machine code.** 28 `.rlib` kernels (3,355 instructions) certified for data-independent timing; functional correctness on 26 of 28. The register's "0/16 x86-64 fixtures match" item is reported closed by ASSURANCE (fresh archives match all 19 x86-64 and 9 AArch64 kernels; ELF screen 0 errors, 175/175 self-tests). I did not re-run `scripts/audit_elf_ct.py`.
- **Silicon.** ASSURANCE states pre-layout slack of -202.93 to -645.59 ns at a 100 ns clock for the autonomous verifier on IHP SG13G2 and Sky130; "ASIC closure needs buffering, CTS, characterized SRAM libraries and extracted interconnect".

**Performance** (`/Users/ember/dev/qsag/docs/PERFORMANCE.md`, measured 2026-11-23, EPYC-Milan 16c/32t, shared host at load 22 to 29):

| Workload | Proof bytes | Prove | Verify |
| --- | ---: | ---: | ---: |
| 8-of-8 Jorts, shared message, `TurboShake400` | 392,971 | 4,400 ms | 19.49 ms |
| Beam mock, 4 x 32 Jorts | 2,072,874 | 60,995.1 ms joint | 32.42 ms all workers, 69.00 ms one worker |
| Beam mock, 16 Jorts + 2 Corduroy | 978,020 | 23,870.8 ms joint | 21.58 ms / 34.52 ms |

Also recorded there: 3-of-4 `BftShamirJorts` signing 2.44 ms, 4,172 B. Recursive root fixed at 639,673 B. The register's Beam target was under 8 ms from 75.4 ms; the recorded figure is now 21.58 to 69.00 ms on a different, quintic protocol, so the target is not met.

GPU numbers exist only on `astra/master` (`git show astra/master:docs/PERFORMANCE.md`, i9-12900 + RX 6750 XT, RADV, 12 GiB cap, byte-identical proofs):

| Prover | CPU ms | CPU + GPU ms | Speedup |
| --- | ---: | ---: | ---: |
| HemQuintic128, 1 signer, TurboShake400 | 362.85 | 297.95 | 1.22x |
| HemQuintic128, 1 signer, Poseidon2Gl24 | 839.31 | 383.35 | 2.19x |
| HemQuintic128, 8 signers, TurboShake400 | 2,362.79 | 2,047.01 | 1.15x |
| HemQuintic128, 8 signers, Poseidon2Gl24 | 3,395.27 | 2,155.44 | 1.58x |
| zk-Hem v2, 16,384 pairs, Cshake | 184.80 | 209.30 | 0.88x |
| Recursive IVC, two committees | 124,729.71 | 107,235.10 | 1.16x |

Kernel table on the same branch: Poseidon2-12 Merkle, 2^20 leaves, 4,466.55 ms CPU against 41.78 ms GPU (106.91x); Goldilocks NTT 2^20, 34.84 against 8.10 ms; BDOZ GF(2^128) dot product is slower on GPU (0.14x). The kernel-level speedups the register quoted (204.6x) do not carry to whole proofs: end-to-end gain is 1.0x to 2.2x, and the GPU loses on two zk-Hem rows. The document says these measurements "preceded the integration of the wide seed stream and the current recursive committee relation".

**Docs stating roadmap or obligations.**

- `/Users/ember/dev/qsag/ASSURANCE.md` (the authoritative boundary table)
- `/Users/ember/dev/qsag/docs/PROOF_ARCHITECTURE.md`, `/Users/ember/dev/qsag/docs/AENEAS_VERIFICATION.md`, `/Users/ember/dev/qsag/docs/SECURITY_AND_CT_PROOFS.md`, `/Users/ember/dev/qsag/docs/BINARY_RLIB_VERIFICATION.md`, `/Users/ember/dev/qsag/docs/CONSTANT_TIME_ASM.md`
- `/Users/ember/dev/qsag/docs/MIL_STD_ASSURANCE_MATRIX.md` (gap matrix), `/Users/ember/dev/qsag/docs/PERFORMANCE.md`, `/Users/ember/dev/qsag/docs/QUORUM_AND_CONSENSUS_SCALING.md`
- `/Users/ember/dev/qsag/history/README.md` (chip post-mortem), `/Users/ember/dev/qsag/hardware/fpga/RESULTS.md`, `/Users/ember/dev/qsag/hardware/asic/README.md`
- `/Users/ember/dev/qsag/crates/qsag-agg/SECURITY.md` (via the `dregg-sig` mirror: 807 lines, `[open]` labels)

**Next steps.**

1. **Land `astra/master` on `main` and re-sync `dregg-sig`.** Three worktrees hold over 700 uncommitted files each; that work is one disk event from lost. Gate: `main` contains `9b82276`, `scripts/check_repo_hygiene.py` passes, and `sync_dregg_sig.py --check ~/dev/dregg-sig` exits 0.
2. **Prove `NonExcludedDecompBound` at the Johnson radius** in `lean/Qsag/Coding/Cwyz26.lean`, or re-derive the 13 schedules under the proved range. Gate: the `hRest` parameter disappears from `HemMultistageCascadeRbr.lean:1350` and `HemRbrSoundness.lean:1815`, and `scripts/check_lean_policy.py` still passes.
3. **Close the schedule gap for recursion.** Prove the depth-16 bound for the `dkt26(23)` schedule the Rust root actually uses (`lean/Qsag/Protocol/Aggregation/ConcreteIvcWhir.lean`). Gate: a theorem naming the 2^23-cell schedule with a bound below `2^-128`.
4. **Make the GPU path win or remove it from the proving path.** Whole-proof gain is at most 2.19x and negative for zk-Hem at 16,384 pairs. Profile transfer cost in `crates/qsag-accel/src/vulkan/fp5.rs`; keep the witness resident across sumcheck rounds. Gate: re-run the `astra/master` PERFORMANCE table on the RX 6750 XT with every row above 1.0x and the IVC row under 60 s.
5. **Beam verify.** Batch the per-shard WHIR query checks in `crates/qsag-agg/src/recursive.rs`. Gate: `cargo run --release -p qsag-agg --example mock_ethereum_beam` reports one-worker verify under 8 ms, or the target is formally withdrawn in `docs/PERFORMANCE.md`.
6. **Extract the WHIR parser.** Extend `aeneas/qsag-whir-verified` past the 54 kernels to the `QSAGHQM2` byte decoder. Gate: `aeneas/lean-whir/comparator.json` grows and `QsagWhirSpecWeld` covers the decoder.

---

### 4. `/Users/ember/dev/qsag-chip`

**What it is.** The hardware half of `qsag` (RTL, physical design, FPGA, AWS F2 logic, host driver, hardware Lean) split into its own repository on 2026-11-27.

**HEAD.** `758e5e56a` on `main`, one commit, 1,688 files, 1,283,854 inserted lines. Remote `emberian/qsag-chip`. Working tree clean. Corresponds to `qsag` branch commit `c87f5b9` ("hardware split").

**Measured.** Files by top directory: `hardware/asic` 933, `history/dregg180-latch-prototype` 351, `hardware/ass2` 180, `hardware/aws_f2` 106, `hardware/fpga` 80, `crates/qsag-ass2` 12, `crates/qsag-f2-host` 4, `lean` 6. SV/Verilog 212 files. Rust 26 files, 14,536 lines. Lean: `Ass2.lean` 54 lines / 1 theorem; `Ass2DitNoninterference.lean` 1,262 / 52; `Ass2Dregg64Codec.lean` 1,103 / 67; `Ass2Dregg64Isa.lean` 1,479 / 64; `Ass2Teeth.lean` 257 / 15; `SiliconEquiv.lean` 2,283 / 54. Total 253 theorems, 0 sorry terms, in 6 files.

**What it claims** (`/Users/ember/dev/qsag-chip/README.md`; not re-run):

- `ASS2-0P5 / Dregg-64`: 5 V GF180MCU-D enclave for the wafer.space `SLOT_0P5X0P5` (1,936 x 2,531 µm, 56 pads). A full GDSII streamout in `hardware/ass2/pnr/signoff_x1/` passes Magic DRC, KLayout DRC, Netgen LVS, antenna, density and GDS XOR with 0 violations. The commit upgrades the vault root to 256 bits.
- `QSAG-NI v2` verifier ASIC: placed and timed with 32 foundry SRAM macros, 92.83 MHz typical on IHP SG13G2 (58.55 MHz slow), 66.87 MHz on Sky130 HD; verifies a 258 KB proof in 3.93M to 3.97M cycles; rejects 588 tamper mutations.
- ECP5-85F: 76.15 and 76.65 MHz routed core Fmax.

**Where it is weaker than it sounds.**

- The signed-off GDSII predates the current RTL. The README says the RTL now carries the "turbo" datapath and 256-bit vault, pre-layout STA closes 50 ns, and "re-spinning post-layout LibreLane PnR on the updated RTL" is still to do. The clean DRC/LVS belongs to an older netlist.
- RO-PUF: "No silicon min-entropy bound is claimed from auto-routed standard cells".
- The numbers disagree with `qsag` main's `ASSURANCE.md`, which reports the same FPGA tops at 33.62 and 29.86 MHz and the ASIC at large negative pre-layout slack. The two documents were written four days apart against different flows; neither has been reconciled with the other.

**Docs.** `/Users/ember/dev/qsag-chip/README.md` (section "Candid Engineering Status & Open Physical Work"), `/Users/ember/dev/qsag-chip/history/README.md`, `/Users/ember/dev/qsag-chip/hardware/ass2/pnr/signoff_x1/metrics.json`, `/Users/ember/dev/qsag-chip/hardware/fpga/RESULTS.md`, `/Users/ember/dev/qsag-chip/hardware/aws_f2/README.md`.

**Next steps.**

1. Re-run LibreLane place-and-route on the current `hardware/ass2/rtl/` and regenerate `signoff_x1`. Gate: `metrics.json` shows 0 DRC, 0 LVS, non-negative setup slack at `max_ss_125C_4v50`, with the RTL commit hash recorded beside it.
2. Reconcile the FPGA and ASIC timing figures between this README and `qsag/ASSURANCE.md`. Gate: one table, one command per row.
3. Give the repo its own Lean build and CI (`lean/` has no lakefile in the listing I saw). Gate: `lake build` green and an axiom audit for the 6 files.
4. Flash one ECP5-85F bitstream and replay the 258 KB proof on a board. Gate: a log of accept plus one tamper reject from real hardware.
5. Hand-place the PUF ring pairs or drop the PUF from the tapeout. Gate: a post-layout extracted mismatch simulation, or the block removed from `chip_top`.

---

### 5. `/Users/ember/dev/dregg-sig`, `/Users/ember/dev/dregg-sig-notes`, `/Users/ember/dev/dregg-sig-astra-review`

**What it is.** The standalone Rust export of `qsag` under the `dregg-sig-*` crate names, without the Lean proofs, extraction or hardware.

**HEAD.** `36e5f6c34` on `dev`, 2026-11-23. 135 commits, all in window (63 on 11-16, 70 on 11-17, 1 on 11-23). Remote `emberian/dregg-sig`. Working tree clean. Seven worktrees under `/Users/ember/dev/dregg-sig-wt/` on branches `astra/{aggclaims,anchors,credpolicy,migrateverify}` and `fable/{collab,collab-lookup,retire}`.

**Measured.** 355 tracked files; 312 Rust files, 352,537 lines; 0 `.lean` files; 15 crates (`accel`, `addr`, `agg`, `asm`, `ass2`, `cli`, `core`, `cred`, `fts`, `hd`, `migrate`, `policy`, `quorum`, `verified`, `whir-verified`). Drift against `qsag` main: zero (command in section 0).

**How it relates to `qsag` and `~/sig`.**

- `qsag` is "the canonical full-assurance superset" and `dregg-sig` "the standalone Rust export" (docstring of `/Users/ember/dev/qsag/scripts/sync_dregg_sig.py`). Wire magics and domain tags (`QSAG.*`, `QSAGHQM2`) are kept byte-identical in both; only package, crate and env-var names change.
- For two days (11-16 and 11-17) `dregg-sig` was where the work happened: the zk-Hem ownership relations, Zcash statements, collaborative threshold prover and lookups were written there first. `qsag` has a branch `backport/dregg-sig-findings`. On 11-23 the direction reversed and `dregg-sig` became a projection of `qsag`.
- Its README says of the verified kernels: "They were written to be extracted to Lean; the proofs are not in this repository."
- `~/sig` is a directory of other projects (`DreggNet`, `sig-v2`, `superintelligent-*`), and is not a git repository at its top level. `dregg-sig` is not a member of it. The link is procedural: the steering sessions for `dregg-sig` ran as top-level `~/sig` sessions and are logged in `/Users/ember/sig/ember-steers-packet/steers-sig.md` (`SIG-001`, `SIG-002`, 2026-11-17: a second model is asked to take over and audit the code a first model wrote alone). "sig" in `dregg-sig` means signatures. I found no `Cargo.toml` in `~/sig/DreggNet`, `~/sig/sig-v2` or `breadstuffs` that depends on it.

**Arcs.**

1. **Fork and strip (11-16).** `13bfc91` baseline; `a0533f4` drops credential and multisig relations; `cbf4c3e` rename; `6d4afb6` restores credentials and policy; `158b248` adds `hd`, `migrate`, `cli`; `9fc0a36` "Name WHIR acceptance policy without implying a 128-bit floor".
2. **zk-Hem relations and Zcash (11-17).** `95784e1` native Orchard layer with BLAKE2s/BLAKE3 gadgets; `38205a1` Ironwood and Orchard statements; `c537387` Sapling address ownership; `9ad8332` differential tests against `orchard 0.16.0`.
3. **Threshold proving from custody shares (11-17).** `28a62a6` threshold zk-Hem prover, old MPC engines deleted; `96a10df` end to end; `c2c2172` replaces the KOS15 check with the SoftSpokenOT consistency check; `1961213` logUp lookups; `7278001` threshold proofs for master seeds and script trees.
4. **Security accounting (11-17).** `2a64077` bounds calculator; `ea62e9c` "regime docs state the proven levels"; `d267d27`, `8f5c680` proof-size bounds.
5. **Unify (11-23).** `36e5f6c`: 191 files, +48,747 / -82,505.

**Proved versus open.** `/Users/ember/dev/dregg-sig/crates/agg/SECURITY.md` (807 lines) labels every statement `[cited]`, `[ours]`, `[model]`, `[lean]` or `[open]`, and says "A source file alone is not evidence of a successful Lean build". Items marked open there: the quantum part of the composed bound (line 337) and quantum Fiat-Shamir simulation for hiding (line 433). The README states that composed privacy and concrete knowledge-soundness bounds for zk-Hem are "still unestablished", that network orchestration of the exact-threshold SPDZ OPRF "remains unimplemented", and that the local biscuit consumption store "survives crashes, not adversarial rollback". `/Users/ember/dev/dregg-sig/crates/migrate/SECURITY.md` (92 lines): a migration proof "shows authorisation, nothing more".

**`dregg-sig-notes`** (not a git repo; two files and a prototype directory, dated 11-17):

- `/Users/ember/dev/dregg-sig-notes/zkhem-frontier.md` (409 lines). Measured on hbox against `fc73ecd`: the 1.1M-row BIP-32 statement takes 7.6 s and 903 KiB; about half the time and 72% of the bytes are the four companion tables used for zero knowledge; 2.4 s is one thread running cSHAKE; one witness cell costs 77 codeword elements. Recommendation: keep Goldilocks, redesign masking (the plan that became zk-Hem v2 and the quintic extension).
- `/Users/ember/dev/dregg-sig-notes/threshold-migration-problem.md` (86 lines): a self-contained research question on whether the cost of threshold migration proofs is fundamental. Records the older ZKBoo path at 58 to 72 MB.
- `/Users/ember/dev/dregg-sig-notes/frontier-proto/` (a Cargo project with `results/` and `scripts/`).

**`dregg-sig-astra-review`**: a clone of `dregg-sig` (remote is the local path) frozen at `4523514`, the 14th commit, with an untracked `.astra/` directory holding `review.md`, `review.last.md`, `review.log`, `review.pid`. It is a review snapshot, not a line of development.

**Next steps.**

1. Add `sync_dregg_sig.py --check` to both repositories' CI so the export cannot drift silently. Gate: a CI job that fails on a planted one-line change.
2. Close the two `[open]` quantum items in `crates/agg/SECURITY.md` or cap the advertised level at the proven classical bound in the CLI `info` output. Gate: `dregg-sig info` prints only levels with a `[lean]` or `[cited]` label.
3. Answer `threshold-migration-problem.md` with a measured table on the current tree: BIP-32, P2PKH and Ed25519 statements, single-prover and 3-party, time and bytes, CPU and RX 6750 XT. Gate: a results file under `dregg-sig-notes/frontier-proto/results/`.
4. Merge or delete the seven `dregg-sig-wt` branches now that the tree is regenerated from `qsag`. Gate: `git worktree list` shows one entry.

---

### 6. Relationship diagram

```
qsag (main 1966b08)  --sync_dregg_sig.py --export-->  dregg-sig (dev 36e5f6c)   [0 drift, measured]
   |  \
   |   +-- qsag-wt/* : 10 worktrees, 20 unmerged commits (astra/master 9b82276)
   |
   +-- hardware/, history/, crates/qsag-ass2  --split 11-27-->  qsag-chip (758e5e5)
   |
   +-- Keccak permutation reused by minidregg (8b019bd95)
   +-- zk-Hem v2 closure cited by minidregg (1db75a1db) and zkml-research (2250b05b)
obend  <--gated by--  obebuilder (obb 0.8.0)
obend  --Tower256 packing, latch ABI-->  minidregg (1db75a1db), zkml-research (09630393)
```

---

### 8. `/Users/ember/dev/minidregg`

**What it is.** A Lean 4 kernel and Rust native host for an authority-cell ledger with append-only stores, Simplex consensus proofs and a certificate prover.

**HEAD.** `3cfc12070` on `main`, 2026-11-23. 103 commits in window across all refs; 82 on `main`; 88 since the register's `c60818647` (an ancestor). Total reachable 9,778. 899 branch refs match `lane/`. One untracked file (a settings backup).

**Measured.** 10,362 tracked files. Lean: 1,844 files, 733,576 lines, 23,420 theorems (text), 0 sorry terms, 0 axiom decls, `Classical.choice` text 4,420 in 604 files (the repo runs axiom-census files, so most are expected-axiom lists; not a dependency count). Rust: 601 files, 393,520 lines.

**Arcs.**

1. **Append growth (11-14).** `539bc23cf` (journal index compiled half via `@[csimp]`), `ef8e5a8cc`, `07eeb91a2` (holder invariant), `c9fa8ec7e` (prepared node insert, NODES as a byte array, prefix-trie holder), `b8286f686` docs.
2. **Generic Simplex (11-15).** `c5ae228a4` safety for any roster `n >= 3f+1`; `3f8d2c293`, `a5d81d7c2` (`wellFormed_at_legacy`), `9433fecbf` (guard against `f = 0` at `n > 1`, `churnSafe_iff`), `cf404cbc1` integration. Custody: `d5f11dfae`, `3f2968ea9`.
3. **Certificate and zkML waves (11-21 to 11-22).** `d58330d9a` EinSumcheck metatheory; `99dfbf0ec` `BfvHoistedRescale`; `2bc33e18e` ContentCertificate composition; `c83b31930` VerifiedAstTransducer and private-witness Tower256ContentCert; `a6ce8854c` char-2 degree-4 sumcheck HVZK; `1cb756f87` Tower256 endian bridge; `5b6b7a905` ExactKktClearingCert; `1db75a1db` "Wave 11" (Tower256 trace packing, zk-Hem v2 Selvage closure). Also a cluster of wearable and "SHE" modules: `c283ffae5`, `83edecc71`, `13a1fe191`, `0b577756a`.
4. **Native admission checkpoints (11-23).** `8b019bd95` uses the QSAG Keccak permutation across the native cSHAKE root seam; `f5d8754d8`, `8d8a6ecaf`, `cb2a3279f`, `a211935ea`, `928f7524f` (packed checkpoint authentication preserves Store tags), `32dad36c8`.
5. **HEAD (11-23).** `3cfc12070`: every transcript test class now needs a collision distinguisher; table-driven tower arithmetic checked against the old recursion on 100,000 random pairs.

**Builder state.** `/Users/ember/dev/minidregg/board/REDS.md` is rewritten each round by an hbox builder. Latest: tip `da18c2ec37cf`, round finished 2026-11-23T20:13Z, "No reds". Rounds earlier that day recorded 7, 5, 6, 5, 2, 7 and 0 reds. **HEAD `3cfc12070` is one commit past the last judged tip**, so its status is unknown.

**Proved versus open.**

- `/Users/ember/dev/minidregg/GENERALIZE.md`: "Liveness is NOT proved, here or anywhere for Generic Simplex in this repo" (line 147); the committee result covers a committee retaining its old members and "does not prove arbitrary membership replacement" (line 125).
- Flatness (cost of an append as history grows) **fails** on the latest judged tip. From `board/REDS.md`:

| Row | Early ms | Late ms | Ratio | Bound | Verdict |
| --- | ---: | ---: | ---: | ---: | --- |
| submit CPU | 23.078 | 50.124 | 2.172 | 1.590 | FAIL |
| submit wall | 33.152 | 62.255 | 1.878 | 1.590 | FAIL |
| propose CPU | 5.883 | 13.674 | 2.324 | 1.590 | FAIL |
| propose wall | 26.512 | 55.201 | 2.082 | 1.590 | FAIL |
| GET CPU | 767.688 | 894.571 | 1.165 | 1.856 | PASS |
| GET wall | 971.073 | 1,060.018 | 1.092 | 1.856 | PASS |
| flatness-run | no numbers, exit 1 | | | | FAIL |

  Flatness "does not gate `green`", which is how a tip with four failing rows reports zero reds.
- `/Users/ember/dev/minidregg/docs/HOT-PATH-STATE.md` (section dated 2026-11-23): the full gate "stopped the append workload at 100 of 1,000 turns" with submit and propose wall ratios of 2.73 and 4.31 against the 1.59 bound. Cause given: "Each write still rekeys the entry salts, and the subsequent signed resource view still includes the full opening." GET improved from 1,330.09 to 818.68 ms wall. One document written 100 times costs 119.80 ms per late submit; round-robin over ten documents costs 53.73 ms.

**Docs.** `/Users/ember/dev/minidregg/docs/APPEND-GROWTH.md` (section "Next, in this order", line 312), `/Users/ember/dev/minidregg/docs/HOT-PATH-STATE.md`, `/Users/ember/dev/minidregg/board/REDS.md`, `/Users/ember/dev/minidregg/GENERALIZE.md`, `/Users/ember/dev/minidregg/docs/LEAN-COHERENCE-STATE.md`, `/Users/ember/dev/minidregg/docs/GENERIC-SIMPLEX-NATIVE.md`, `/Users/ember/dev/minidregg/HANDOFF.md`, `/Users/ember/dev/minidregg/PROJECT.md`. Note that `APPEND-GROWTH.md` line 315 points to a patch in another session's scratchpad under `/private/tmp`, which a reboot can erase.

**Next steps.**

1. **Make appends flat.** Change the commitment format so a write does not rekey every entry salt and the signed resource view carries a constant-size opening (the cause HOT-PATH-STATE names). Gate: the `flatness-submit` rows in `board/REDS.md` under 1.590 and the 1,000-turn workload completing.
2. **Fix `flatness-run`** (exit 1, no numbers) so the row measures something. Gate: numbers in the table.
3. **Judge HEAD.** Run one builder round on `3cfc12070`. Gate: `board/REDS.md` tip equals HEAD.
4. **Rescue the scratchpad patch** `next-worlddig-turnof.patch` named in `APPEND-GROWTH.md:315` into the repo. Gate: the path in the doc is inside the repository.
5. **Simplex liveness**, or a written statement of the partial-synchrony model it would need, in `Kernel/` beside the safety proof. Gate: a theorem, or a section of `GENERALIZE.md` that pins the exact missing hypothesis.
6. **Audit the wearable and "SHE" modules from 11-21 and 11-22** for the vacuity patterns `obend` swept the same week. Gate: `obb lint` on those files with zero `uninhabited-premise-risk`.

---

### 9. `/Users/ember/dev/breadstuffs`

**What it is.** The large Rust and Lean (`Dregg2`) node, consensus and proving monorepo.

**HEAD.** Local `main` at `93f2893d8`, 2026-11-21. `origin/main` at `83908efd5`, 2026-11-15. They have diverged: local is 1 ahead and 39 behind. 5 commits in window across all refs. 14,449 tracked files, 3,657 `.lean`, 4,732 `.rs` (line counts not taken). Working tree: 64 entries, 56 untracked and 8 deleted build artefacts; several untracked names are shell fragments (for example a file literally named `Compiler.Tower256ConcreteBackend.bytesEqual`), which look like the residue of a mis-quoted command.

**Arcs.**

- **`origin/main`, four commits past the register's `18b3abebf`, committed 11-15:** `445570cd4` (`/api/federations` reads the latest root only), `0ed336980` (`/status` and `/health` answer without the state lock), `37f1c8025` (authenticate note-root history rows on all cores), `83908efd5` (boot107 snapshot hardening; its message lists 10 targeted tests on bb2 and says PQ-backed live-lace integration "was not run because this lane lacks a matching Lean archive").
- **Local only:** `93f2893d8` adds `metatheory/Bfv/ScaleLiftRefinement.lean` (855 lines), `metatheory/Dregg2/Crypto/Deriv/PaddedAbsence.lean` (403) and an `AttestedAutomatonWeld8Closure.lean` (345). Its parent is `f45ef0ba5`, a commit from the early-November line, so this sits on an old base. The third file's path as shown by `git show --stat` was truncated and I could not open it at the guessed location; unverified. The first two each contain one `sorry` word hit (not classified as term or prose).

**BS1 gate check** (`git grep` on `origin/main`): `DREGG_PROVE_WORKERS` appears in `node/src/prove_pool.rs` with "`0` turns ..." semantics documented at line 56 and `tx` is `None` when proving is off (line 111). `DREGG_STORE_CACHE_MB` appears in one Rust file on `origin/main` and in none on local `main`. I found no code matching single-vote-per-heartbeat batching with the patterns I tried; unverified either way.

**Docs.** Not surveyed in depth. The register row and `/Users/ember/dev/breadstuffs/extension/README.md` were the only documents opened.

**Next steps.**

1. Rebase `93f2893d8` onto `origin/main` and push, or move it to a lane branch. Gate: `git rev-list --left-right --count main...origin/main` prints `0 0`.
2. Clear the 56 untracked entries after the owner looks at them (not an agent decision). Gate: `git status --short` empty.
3. Run the PQ-backed live-lace integration that `83908efd5` skipped, with a matching Lean archive, on bb2 under `swarm-build`. Gate: the named integration test passes.
4. Confirm or land single-vote-per-heartbeat. Gate: a named test.

---

### 10. `/Users/ember/dev/zkml-research`

**What it is.** The research workspace for proofs about machine-learning inference and training, plus the resident-custody prototypes.

**HEAD.** `83afcddd5` on `dev`, equal to `origin/dev`, 2026-11-24. 19 commits in window, all on `dev`. Total reachable 1,955. 20,888 tracked files: 457 `.rs` (319,317 lines), 800 `.lean`, 1,283 `.py`. Working tree has untracked run outputs, PID files, `vendor/` and `scratchpad/`.

**Arcs.**

1. **zkTransformer evaluation (11-20, 11-21).** `9a284ffe`, `a9748787`: adopt EinSumcheck, reject StructuredExp.
2. **vFHE and Qwen waves (11-21).** `5d65ca0b`, `9c44053d`, `f64f2daa`, `f8e0e2f5`, `6da359fc`: `native/darkvfhe`, Qwen block provers, WHIR with masking.
3. **All 24 layers (11-22).** `125d28b4`: `native/qwen35audit/src/full_model_24l_audit.rs` (8,989 lines). `c11c25a9`, `2250b05b`: waves 10 and 11.
4. **Resident custody (11-23).** `b37967b1` durable quorum votes; `2adc9cb2`, `9533427f` selective cSHAKE openings; `09630393` gate on Obend's latch ABI; `691c42f6` paid house move end to end; `a306ecf5` one 64-party KKW engine for trie and cell relations.
5. **Hygiene (11-24).** `83afcddd` workspace-wide `cargo fmt` and `clippy -D warnings`.

**Measured performance recorded in the repo.**

- `/Users/ember/dev/zkml-research/notes/w10-qwen35-all-24-layers-whir-weld.md`: 16-token prompt through all 24 layers of Qwen3.5-0.8B. Weight commitment 19,642.03 ms (cached across turns); online prove 94,689.05 ms; standalone verify 134.00 ms; receipt 3,867,720 B; integer top-1 token equals the `f32` reference; 10 of 10 tamper cases rejected.
- `/Users/ember/dev/zkml-research/research/w15_resident_house_move/STATUS.md`: complete CLI move median 114.087 ms on M2 Max (target 120 ms), 168.110 ms on shared hbox, 11 samples each; 12 refusal cases pass; Rust and a rebuilt ELF agree on 4,153 byte comparisons against 21 Lean-generated records.

**Proved versus open.** The 24-layer note lists its own non-claims:

1. The per-component terms (`2^-125.8`, `2^-108.6`, and a lookup pole bound of about `2^-97.2`) are derived separately; a composed Fiat-Shamir theorem for the whole schedule "remains `[OPEN]`". The headline "prove all 24 layers" therefore has a weakest stated term near 97 bits and no composed bound.
2. The weight commitment is tied to the checkpoint file by trusted offline setup. Quantization from the published weights to `i16` is not proved.
3. The evidence is a Rust test and a model audit. No Lean statement is routed through the accept decision.

`/Users/ember/dev/zkml-research/research/w15_resident_house_move/NEXT.md` lists four open items: quiet-host and multi-host timing (the hbox run missed the target); real message replies across a process crash; live billing integration; no in-place upgrade path for earlier log formats.

**Docs.** The two files above, plus `/Users/ember/dev/zkml-research/research/wave12_resident_custody/{STATUS,NEXT}.md`, `/Users/ember/dev/zkml-research/research/w13_compact_opening/{STATUS,NEXT}.md`, `/Users/ember/dev/zkml-research/EVIDENCE.txt`, `/Users/ember/dev/zkml-research/README.md`, and the per-wave directories under `/Users/ember/dev/zkml-research/research/` dated 2026-11-20 to 2026-11-22.

**Next steps.**

1. **Compose the 24-layer bound.** State and check one theorem for the cascade plus lookup schedule, or repeat the lookup challenge as the note suggests to push the pole term below `2^-128`. Files: `native/qwen35audit/src/full_model_24l_audit.rs` and a Lean file beside the `obend` gate. Gate: one number for the whole receipt.
2. **Move online proving to the GPU box.** 94.7 s for 16 tokens is the bottleneck; the sumcheck and Merkle kernels already exist in `qsag-accel`. Gate: the same test under 30 s on the RX 6750 XT with a byte-identical receipt.
3. **Prove the quantization step** from published weights to the committed `i16` table. Gate: tamper case 11, a weight changed after quantization with matching file hash, is rejected.
4. **Run the house move on three separate hosts** with one durable device each (forge, bb2, hbox). Gate: `NEXT.md` item 1 closed with a sample distribution.
5. **Clean the working tree**: add ignore rules for PID files and run outputs, decide on `vendor/`. Gate: `git status --short` empty.

---

### 11. INITIATIVES.md row status

| Row | "Active Next Gate" in the register | Status on 2026-11-27 | Evidence |
| --- | --- | --- | --- |
| **QS1** | Persistent GPU VRAM WHIR session | **Moved, unmerged.** Implemented for the quintic prover on `astra/vulkan-fp5` (`d3a5942`): "a Canopy stays in device memory from its leaves through the top node". Not on `main`. Whole-proof gain 1.0x to 2.2x. | `git show astra/master:docs/PERFORMANCE.md` |
| | AVX-512 / GFNI / SHA-NI kernels | **Closed by the repo's account.** 19 x86-64 kernels certified; Zen 5 cosimulation listed. | `ASSURANCE.md` |
| | Close `[CWYZ26]` Lemmas 4.5/4.7 (`NonExcludedBound`) | **Still open, renamed.** `NonExcludedDecompBound` proved only below the Johnson radius; the Johnson-radius certificates take it as a hypothesis. | `lean/Qsag/Coding/Cwyz26.lean:188-230`, `HemRbrSoundness.lean:27` |
| | Regenerate ELF `.text` CT fixtures | **Closed by the repo's account** (28 of 28 kernels match, 0 errors). Not re-run. | `ASSURANCE.md` |
| | Beam mock verify 75.4 ms to under 8 ms | **Open.** Now 21.58 to 69.00 ms on the quintic protocol. | `docs/PERFORMANCE.md` |
| | (row text) | **Stale.** `GoldilocksExt4`, both named QROM profiles and "10 shaders" no longer exist; `dregg-sig` and `qsag-chip` are unlisted. | section 0 |
| **MD1** | `append-growth` single-pass private index evaluation | **Partly landed, goal not met.** Index and holder work merged 11-14; flatness still fails at 1.88x to 2.32x against 1.59. | `board/REDS.md`, `docs/HOT-PATH-STATE.md` |
| | `grain-runtime` quiescence preflight | **No evidence in window.** `rg` for the phrase in docs returned nothing; no `grain-runtime` ref moved. | |
| **BS1** | `DREGG_PROVE_WORKERS=0` | **Present on `origin/main`.** | `node/src/prove_pool.rs:56,111` |
| | `DREGG_STORE_CACHE_MB` | **Present on `origin/main`**, absent from local `main`. | `git grep` |
| | Single-vote-per-heartbeat batching | **Not found**; unverified. | |
| **M0** | Reconcile `obend-quarry.toml` status markers (5/40) | **Open, unchanged.** Still 5 `uptaken` of 40. | section 2 |
| | Full cone-cached receipt enforcement | **Advanced.** `obb 0.8.0` issues and verifies cone transport receipts (`67ad928`); pipeline seals on a verified apex manifest (`ead5e66`, `45bc888`). | |
| **O1** | Worktrees `cubical-core`, `live-cli` | **Closed.** Merged 11-16 (`045e286c`, `8be63aa2`). Later: CIU logical relation and canonicity (`82e5a75d`), QTT and sessions welded to Core4 (`cc662c45`), fiber growth (`abaf5873`). | |
| **O2** | Cross-pollinate `qsag`'s constructive `[CWYZ26]` profiles | **Open.** No `qsag` reference in `obend/lean` (`rg -il qsag` empty). The profiles named were deleted from `qsag`. Tower256 packing landed instead (`9c26c60c`). | |
| **O3** | Live seL4 Microkit hardware-in-the-loop | **Open and further away.** `crates/obend-sel4-verifier` was upgraded (`6e60a47e`, `fc3ed7d5`) then deleted (`900d6504`). What remains is the Lean checker `OS/SmmuDmaConfinement.lean`. | |
| **O4** | Higher-order sharing and sparse K-semiring benchmarks | **No evidence.** No benchmark file or commit in window. Related proofs landed: Lafont strong confluence (`1e8183cd`). | |
| **O5** | Corpus-scale streaming `VpaJson` + `SameOpening` benchmarks | **No evidence.** | |
| **O6** | Multi-node `Ozaki` + `AriadneStep` hardware runbook | **No evidence.** No runbook file found. | |
| **O7** | `Hardware/Device/*` edits + worktrees `hw-silicon`, `pde-gpu` | **Closed.** Merged 11-16 (`2be5d96b`, `d3f2de64`), then extended by the PDE ladder, CAE cutover and the removal of 23 `golden*` fixtures and 8 phantom modules. | |

---

### 12. Not measured

- No build, test, `lake build`, kernel replay or lint was run. Every "green", "0 rejected" and "6/6 kernels" figure is quoted from the named document.
- Tier-1 module count for `obend`; Rust and Lean line counts for `breadstuffs`; dependency-level `Classical.choice` use anywhere.
- Whether `qsag-chip/lean` builds.
- Contents of `dregg-sig-astra-review/.astra/review.md` and of the `dregg-sig-wt` branches.
- Single-vote-per-heartbeat in `breadstuffs`; the third file of `93f2893d8`.

# Part C: `cv`, `tokeman`, the new small repositories, residents and infrastructure

Measured read-only on 2026-11-27 (about 20:10 EST) from working trees under `/Users/ember/dev`. No builds or tests were run: every "tests pass" below is a repo document's claim, labelled as such. LOC is from `tokei` (build and dependency directories excluded); test counts are `grep -c` of `#[test]` / `def test_` attributes, not executed tests. Commit counts use `git rev-list --count --since=2026-11-14T00:00:00` (note: bare `--since=2026-11-14` means "Nov 14 at the current time of day" and undercounts).

### 0. Snapshot

| Repo | Branch @ HEAD (date) | Window commits (HEAD / all refs) | Size | State in one line |
|---|---|---|---|---|
| `cv` | `main` @ `d9bdf27f` (11-27) | 264 / 511 | 380 Rust files, 341,272 lines | `0.20.0` candidate, untagged; 258 commits past `v0.19.3`; 19 dirty files |
| `tokeman` | `rewrite` @ `642cedb` (11-24) | 7 | 74 Rust files, 47,328 lines | `v0.5.0` tagged 11-23, two commits past it |
| `keygate` | `main` @ `58d3732` (11-23) | 11 (whole history) | 29 Rust files, 20,391 lines | New. Credential broker, three hardening rounds, Linux only |
| `landd` | `main` @ `734b200` (11-24) | 9 (whole history) | 43 Rust files, 21,066 lines | New. Merge train + tree checker, no deployment claimed |
| `live-image-ml` | `main` @ `83364c1` (11-27) | 14 (whole history, one day) | 130 SML, 96 Agda, 70 Python files | New. Resident calculus with HOL4/CakeML/Candle/Cubical Agda layers |
| `agentenvs` | `main` @ `7cdf769` (11-25) | 8 (whole history) | 19 Python files, 11,863 lines | New. Agent-memory substrate benchmark and live studies |
| `spween` | `main` @ `d5d2afd` (11-25) | 9 | 71 files, 14,925 lines | Old DSL repo revived as a picture-card workshop and Discord game |
| `defcon-table` | `main` @ `b6c4c7c` (11-17) | 1 (whole history) | 35 files, 9,715 lines | New. Publishable DEFCON seat; no full game on the standalone harness yet |
| `resequence-rs` | `dev` @ `6e9d099` (11-27) | 2 | 11 Rust files, 2,127 lines | Achron comparison documented against the shipped binary |
| `allgame` | `dev` @ `82f3006` (11-24) | 22 | 160 Python files, 50,335 lines | DEFCON game loop for the resident, `workshop` commissions |
| `DreggNet` | `origin/dev` @ `62b7b18` (11-23) | 0 on checkout / 5 on `origin/dev` | 577 files on `origin/dev` | Local checkout is on a different, older branch |
| `dregg-infra` | `main` @ `d2517b6` (11-24) | 2 | 446 tracked files | One Caddy route for Spween, one edge fix |
| `shikka` | `main` @ `2eb9d5733e` (11-14) | 2 / 8 | 10,799 files | Third-party (bitemyapp) Buck2 fork; not ember's work |

---

### 1. `cv` (clustervision)

**What it is.** One Rust binary that reads every coding-agent harness's session store in place into one typed stream (`Session → Message → Block`), indexes it, reshapes and ports sessions with verification before publishing, and replicates custody packs between machines. Remote `emberian/cv`, MIT OR Apache-2.0.

**HEAD and version.** `main` @ `d9bdf27f` (2026-11-27 20:10 EST), `git describe` = `v0.19.3-258-gd9bdf27f`, 3,086 commits on `main`. Workspace version in `/Users/ember/dev/cv/Cargo.toml` is `0.20.0`; **no `v0.20.0` tag exists** (newest tag is `v0.19.3`, 2026-11-13 21:20 PST). The installed binary reports `cv 0.20.0 (98c2a9b276b3)`. `main` moved twice while this was being measured (`a0e8d53d` → `d9bdf27f`), and the tree has 19 uncommitted files (+3,774/−328 at one sample) in `state/hub`, `custody.rs`, `redact`, `serve.rs`, `archive.rs`, so a session is working there now.

**Size.** `tokei` over `crates app web tools`: Rust 380 files / 341,272 lines (317,451 code); Python 52 / 9,164; JavaScript 21 / 8,632; Shell 44 / 4,732. 1,513 tracked files. 2,864 `#[test]` attributes under `crates/`. Since `v0.19.3`: 419 files changed, +104,751/−11,692. Authors in window: ember arlynx 260, Caerii 4 (`43821446`, `f4464556`, `37b750fb`, `6edc8472`, all human-turn classification for the Claude desktop app, Antigravity and Codex).

**Cadence.** Commits per day on `main`: 11-13 6, 11-14 126, 11-15 1, 11-20 12, 11-21 23, 11-24 39, 11-25 20, 11-27 37. Three bursts: the 0.20 candidate (11-14), the read/reshape additions plus Antigravity depth (11-20/21), and a "W3" wave (11-24/25, branches `feat/w3a-native-custody-fts`, `feat/w3b-agy-emit-l2`, `feat/w3b2-loopback-l2`, `feat/w3c-distill-bricks-closures`, `feat/w3d-files-readings-doctor`, `feat/w3-converged`, `feat/w3-carbon-fixes-a/-bcd`), then an issue sweep and consolidation on 11-27.

**Docs that state the plan.**
- `/Users/ember/dev/cv/docs/design/0.20/README.md`: candidate status, eight implemented outcomes, 21 completed lanes, limits. Last edited 11-21, so it does **not** describe the W3 wave or 11-27.
- `/Users/ember/dev/cv/docs/design/0.20/BACKLOG.md`: task dispositions, "Still open after this pass", issue 33, performance follow-through.
- `/Users/ember/dev/cv/docs/design/0.20/HANDOFF.md`: distill lifecycle rules and measurements. `/Users/ember/dev/cv/docs/design/0.20/ANTIGRAVITY-COVERAGE.md`: capture matrix.
- `/Users/ember/dev/cv/CHANGELOG.md` `## Unreleased` (120 lines): the only complete list of what landed after 11-21.
- `/Users/ember/dev/cv/README.md` (rewritten 11-27: `f6d48237`, `941ccd5a`, `66fd0936`), `/Users/ember/dev/cv/docs/INTERFACE-V2.md`, `/Users/ember/dev/cv/manual/src/cli.md` and `reshaping.md` (both edited 11-27).

#### 1.1 What is new since `v0.19.3`

The top-level command set did not grow: the section headings of `manual/src/cli.md` at `v0.19.3` and at HEAD are identical, and `cv --help` lists 35 top-level commands in five groups (the README's "39 commands" is its own count, presumably including sub-verbs; not verified). Everything new is a harness, a flag, a `--kind`, an API route or a behaviour. By area:

**Harnesses (22 → 23 read, 14 emit targets per README).**
- **Pi coding-agent v3** is the 23rd reader: bounded two-pass JSONL reader, active-branch and compaction projection, archive ingest, `resume` plans (`42970709`, `f98aa6d6`); later native `prune`/`rewind` writing a branch into the same file (`d1275cdd`, `b6724be8`).
- **Antigravity (`agy`)** went from export reading to native stores: SQLite-only discovery, per-session `conversation_summaries.db` row certificates, all 19 direct `1.0.x`–`1.5.13` step variants, all 17 `exa.cortex.core.tools.*` payloads, checkpoints, swarm `waiting`/`working` lanes, `schedule` timers, `swarm/board.jsonl` recovery (`46f36d8d`, `ac76085d`, `57ea09c8`, `56344b77`, `0bac1442`, `ad192b7a`). Then emission and surgery: cold one-step seed emit, journaled live `CreateConversation` delivery, bounded rewinds, `rewind --out` to an offline app-data root (`091818a4`, `b531e398`), and native SQLite `prune` with checkpoint splicing, `--replace-summary`, `--title` (`98c2a9b2`).
- **Devin** became a write target: emission into `sessions.db` for `port`, `pack --format session` and `resume` (`69e6c856`, issue 45).
- **Claude**: sub-agents split across in-place `/resume` are rejoined (`026ca66d`); unrendered `queued_command` attachments read as injected context (`0257fbf8`); delegation briefs marked `Origin::Subagent` in Claude, Codex and Antigravity (`8b6fb5f7`); desktop-app prompts typed correctly (Caerii's four commits).
- **OpenCode**: provider inferred from model family on emit (`c0423001`); BOM and NUL crash stubs handled (`4649208d`). **OpenSession** keeps unknown block types (`a23898b1`).

**Reading and orientation.**
- `show --kind overview` plus an API route and a reader button: bounded initial/recent requests, worker replies, files, commands, with omission counts (`ea93bc64`, `865984c3`, `9fe87f05`).
- `show --kind context`: recorded usage, cache tokens, compaction boundaries (`f37312a8`, `faa9fe00`).
- `show --kind files` and `/api/session/{harness}/{id}/files`: reads, writes and edits, each checked against later commits, the checkout or the transcript (`b740cdcf`, `cebc0590`).
- `lanes --follow [--for …] [--json]` (`3355292d`); five-state `attention` (needs_you, working, stale, idle, done) and hook/transcript `witness_divergence` (`a4e81cd5`); `/api/stream` pushes lanes and files (`f64e7757`); web Fleet board and Files panel (`17c2246a`).
- `resume --json` returns program, arguments, cwd, `env`, `unset_env`, warnings without launching (`559cd7a6`, `1545a55c`).
- `doctor`: post-compaction eviction re-reads split from errors, unwitnessed compaction-summary claims, spin episodes, instruction-file bloat over 600 words, whisper uptake (`384d157d`, `099ea0d2`, `48ca64dd`).
- `blame -L` follows carved blocks across file splits, deleted files and trait impls (`cb86f575`, `a9d4ec45`, `28934917`).
- Read coverage (`extra.cv.read_coverage`) surfaces known gaps in show, Markdown, doctor and API.

**Search and index.**
- `search --batch`: NDJSON queries over one held snapshot with opt-in `{"refresh": true}` (`fce8aa89`); `--stats` work accounting and bounded frozen/batch reads (`a96c46cd`, closes issue 33).
- New facets: git branch and commit short SHA (`fdc34fb2`), touched file names, tools, commands, failures (`b94e4f7e`).
- Derived chains (fold, splice, distill, rewind) collapse to the fullest session unless `--all` (`924dc9be`, `50aacb72`, issue 47).
- Last-good index revisions survive failed updates; schema upgrades publish only validated generations; a 4–7 byte truncated Tantivy segment now errors instead of panicking.
- `index --threads` / `CV_THREADS`, default at most eight workers (`a58d92f6`, issue 42: 96% futex time on a 128-core host); `index --subagents` isolates unreadable children (`fa4585a6`, issue 41).
- `catalog::SCHEMA` 12 indexes sub-agent stems for `agent-<id>` lookup without directory scans (`d3c975fc`).

**Reshape (the largest area).**
- `distill`: `--handoff peer|escalate|downshift`, continuation-state badge, `--bricks` (cache-stable 16-turn prefix epochs) (`aaae3c23`, `a1df9bdb`); aggregate `--max-bytes` / `--max-estimated-tokens` refused before publication (`6049fd54`); refusal on unsettled background work unless `--allow-unsettled`; live state-file reads confined to the session's own checkout (`490ae3a4`, `c3550bca`).
- `prune`: `--plan` with per-record `messages`/`pointer`/`drop`/`lines` (`ddefe394`); `cache_break_even_turns`, `headroom_gained_tokens`, `cache_cold` (`58b6e6c8`, `ee3630e8`); `--revive-estimate` (`d7c84d4c`, issue 40); parent-scoped `--agent`.
- `prune` and `rewind` now accept Codex, Gemini, OpenCode, Qwen, OpenSession (`336685aa`) and Pi.
- `--carry-agents[=meta|full]` on `prune`, `rewind`, `splice --session`; `adopt --join` (`c5bed19e`).
- `--uncompact` on `rewind`, `splice`, `distill` recovers pre-compaction history (`b531e398`).
- `splice` replays Claude `system` and `attachment` records verbatim (`54a7f787`).
- `port` stages output and verifies ordered equivalence before publishing; `--strict` rolls back (`c9319502`).

**Export and pack.**
- `export --format bundle --file x.cvbundle`: portable closure (sidecar, referenced files, git state); `show` and `cat` read it; `--redact` scrubs before sealing (`392b7685`, `275072cd`).
- `dataset --format cycle`: one row per human-turn cycle (`15b57fa2`).
- `pack --session` selects explicit sessions with no index (`3a5f3db7`, `0469d3ca`); credential redaction on by default, `--no-redact` to keep (`7e899c46`, issue 48); heredoc and command bounds (`c581f385`, issue 43: one heredoc was 99.8% of a pack).

**Fleet, custody, hooks, tasks.**
- Archive holds Claude, Codex, Qwen and OpenSession sessions as native bytes, packing only appended lines (`6dd01fac`, `8c814311`, `0a3522d3`).
- `serve`: scoped disclosure tiers; separate reader, producer and inbox credentials; HttpOnly reader cookies; per-producer credentials (`518f402f`, `b7094627`).
- 11-27 consolidation: generational MVCC heads replace `manifest_json` and hub session silos (`e8c072b2`); the write-only columnar event store is removed (`da9e60e3`); dual-master task sync trimmed (`a5c9ca0d`).
- `hooks install` adds a SessionStart verb-map `hint` by default (`--no-hint`), `--nudge`, `schema --hint` (`62e3745d`, issue 44); observational hooks moved to a nonblocking queue (`6f251d40`); `CV_BAGGAGE` causal identifiers.
- Tasks: conditional claims that go stale when pinned files, sessions or tasks move; completion witnesses with cited command outcomes (`c7eba7e1`).
- `ls --json` reports `size_bytes: null` plus `store_bytes` for shared SQLite stores (`11e93803`, issue 46).

#### 1.2 Verified versus written

- The 0.20 README claims local gates passed (workspace build, tests, clippy, portable/WASM, corpus, package, compatibility/upgrade, pinned-Codex hooks, manual, browser, macOS desktop, heap gates). It says in the same place that this is local validation only, not publication, and not every operating system. Those claims date from 11-21 and predate 96 further commits.
- `HANDOFF.md` has real-store measurements (2026-11-14): 58 Claude transcripts with 807 background launches (678 agree after the change, 120 ended launches stay unsettled); 24 Codex rollouts with 295 job-owning calls (all agree); token estimate against 154 distilled sub-agents runs about 12% high.
- GitHub issues 40 to 48 and 33 are all closed as of 11-27 (`gh issue list --state all`); `--state open` returned none.
- Not established: a `v0.20.0` release; native Antigravity round-trip fidelity (the README says indexing does not imply it); gates for the W3 and 11-27 work (no doc records them).

#### 1.3 Open roadmap (from the docs)

`BACKLOG.md` "Still open after this pass": (3) Antigravity writer-capture gaps (`FileEdit.diff` and blob references are `COMPLETE`-only; no real captures for `ask_question` or native `CLEARED` rows; audio/video refused upstream); (4) index contracts not adversarially tested (schema-migration crash boundaries, a derived write failing after FTS publication and the reverse, held-generation freshness); (5) first index on the fixed binary, cold-cache cost and physical I/O unmeasured; (7) free-prose supersession and tokenizer-backed budgets. Also open: ordinary search freshness is fleet-proportional; Fleet's dual frozen/unfrozen listing workaround; Claude `queue-operation` rows and compaction-agent transcripts in lifecycle settling. The README's roadmap section headed 0.20 is stale relative to the code.

#### 1.4 Next steps (about three days of swarm work)

1. **Cut `v0.20.0`.** Re-run the full gate list at a frozen SHA after the in-flight hub/custody work lands, rewrite `docs/design/0.20/README.md` to cover the W3 and 11-27 changes, tag, and publish binaries. The candidate has been untagged for two weeks and 258 commits.
2. **Adversarial index tests** for backlog item 4 (crash at each publication boundary, with a mutation that turns each test red).
3. **Real-writer Antigravity captures** for `ask_question` and `CLEARED` rows, and a round-trip test for the new native prune and seed emit against a real `agy` 1.5.13.
4. **Merge-or-delete pass on branches**: 57 local branches, most 1 to 40 commits "ahead" of `main` after squash landings; four agent worktrees under `.claude/worktrees/`.

---

### 2. `tokeman`

**What it is.** A Rust CLI and macOS tray app that keeps Claude Code, Codex and `agy` on a subscription account with quota left: it rotates the credential slot, moves a running Codex between profiles, and shows GLM and Kimi plan quotas beside them.

**HEAD.** `rewrite` @ `642cedb` (2026-11-24); `origin/main` is the same commit. 204 commits. Tags `v0.4.2` (11-14), `v0.5.0` (11-23).
**Size.** Rust 74 files / 47,328 lines; Swift 2 / 1,301; 371 `#[test]` attributes in `src/`.

**Window.** `f089203` release 0.4.2; `b214ab4` seat the roomiest `agy` account by default, `agy login`, agy 1.5.13; `c8db25e` share and pace Claude usage reads across reset commands and the daemon; `1e6ea46` release 0.5.0; `28c5221` `tokeman claude run <account>` for isolated per-account Claude processes; `642cedb` keep Claude login open after a pasted verification code.

**0.5.0 per `CHANGELOG.md`.** `rotate pause` stops credential mutation but keeps read-only polling; `claude launch` execs `claude` directly; `codex use --into <dir>` symlinks `auth.json` under `flock` instead of copying single-use refresh tokens; GLM/Kimi ranking ignores exhausted auxiliary buckets; Codex HTTP uses an edge-only cookie jar and per-file refresh locks; PKCE login verifies OAuth `state`.

**Verified vs written.** Changelog and tests exist; no test run was made here. `claude run` and the login fix are unreleased (after `v0.5.0`).

**Next steps.** (1) Release 0.5.1 with `claude run`. (2) Linux service unit (README says "run under your own init system"). (3) A recorded-fixture test for the Anthropic and Codex usage endpoints so shape drift is caught before a rotation decision is wrong.

---

### 3. `keygate` (new) and `keygate-lanes`

**What it is.** A Rust broker that keeps provider and service credentials in a sealed store and hands callers attenuable capability tokens (macaroons) restricting seat, rows, methods, paths, models, size, expiry and spend. It exists so agents can use API keys and Git/forge credentials without holding them. Remote `emberian/keygate`, MIT OR Apache-2.0.

**HEAD.** `main` @ `58d3732` (2026-11-23). 11 commits, all in the window (first `005239b` 11-15).
**Size.** Rust 29 files / 20,391 lines in three crates (`keygate-core`, `keygate-broker`, `keygate`); 45 tracked files; 170 test attributes; 106 `#tooth` mentions.

**Shipped.** `99fd91d` stage 1 workspace; `10342d5`, `c18b089`, `9a3748d`, `fa05dd4` three hardening rounds (metering, revocation, custody, state locking, audit durability, Responses admission); `cb9c1e6` token renewal and stream recovery docs; `ac411cf` reconcile uncertain Git land tickets against the authorized ref; `0f84ef5` `keygate-worker`, a jailed persistent Node/V8 worker pool under Bubblewrap; `58d3732` immediate sends reserved in one durable ticket record.

**Verified vs written** (`/Users/ember/dev/keygate/HARDENING.md`). The doc reports, on a 32-core Linux x86-64 host: `cargo test --workspace` 163 passed, 0 failed, 1 ignored; clippy and fmt clean; 46 of 46 mutation checks caught; 6 of 6 independent reproducers red before fixes. Real boundaries exercised: a full 192 KiB tmpfs (`enospc.rs`), separated uids in a user namespace (`scripts/multiuid-acceptance.sh`), `/proc` memory checks. Measured revoke-to-stream-end: median 463 µs (debug). The README states it **has never been built or run on macOS**. Those test counts predate the three 11-23 commits; the 11-23 section records worker latency only (dispatch median 0.300 ms on ext4, pod claim 4.414 ms) and says the 2 ms real-disk target is open, with fixture timeouts on ext4 and APFS.
"What is still not true" is listed in the doc: no OS boundary of its own, guard misses under 16 bytes and base64/hex, spend limits bind only for priced text-only requests, Gemini/Bedrock/Azure path-model APIs unsupported.

**`keygate-lanes/`** holds three worktrees: `astra-review` (`7f6409c`, 5 dirty files), `carbon-hardening` (`fa05dd4`), `token-lifecycle` (`cb9c1e6`). All merged content is on `main`.

**Next steps.** (1) Re-run and record the full suite at `58d3732`. (2) macOS build, or a stated Linux-only gate in CI. (3) Close the 2 ms durable-write target or change the target. (4) A first real deployment: one agent lane using a keygate token for one provider row, with the audit log reviewed.

---

### 4. `landd` (new) and `landd-lanes`

**What it is.** A speculative Git merge train (`git merge-tree` composition, checks on the prospective tree, compare-and-swap push) plus `ast-sweep`, a content-addressed tree checker that caches per-blob facts. It exists to replace whole-tree Python gate walkers and serial landing in the private "Fleet" repo. Remote `emberian/landd`.

**HEAD.** `main` @ `734b200` (2026-11-24). 9 commits, all in the window.
**Size.** Rust 43 files / 21,066 lines in five crates (`landd-core`, `ast-sweep`, `landd-train`, `landd-sim`, `landd`); 62 tracked files; 255 test attributes.

**Shipped.** `865e581` scaffold; `31269ca`, `634964d` hardening after two audits; `f096d4e` cone receipts through the train and fenced pod transitions; `1381088` verify native OBB receipts (`cone-unit@1`, HMAC) during composition and `pod-service`; `321b5db` fence pod claims across connections and restarts; `734b200` TS/TSX monorepo cone resolution and a daemon `flock` fd-dup race.

**Verified vs written** (`/Users/ember/dev/landd/HARDENING.md`). Reported on Linux: 240 passed, 0 failed at the takeover batch (219 at first publish), clippy and fmt clean, sandboxed runners run `bwrap` for real. The doc is blunt about results on the private 4,015-file Python corpus: under the strict cone model **1,205 of 1,216 test cones still depend on the whole tree**, so there is no test reuse; sweep is about 0.9 s cold and 0.16 s warm; the SPEC's first latency figures were goals, were not met and are withdrawn; the ledger replay reports itself unavailable instead of estimating savings. "No deployment or Fleet test-equivalence run is claimed." Counts predate the four 11-23/24 commits.

**`landd-lanes/`**: `astra-review` (`a4e979e`, 39 dirty files, never merged as is) and `carbon-hardening` (`634964d`, 1 dirty).

**Next steps.** (1) Equivalence run: real Fleet tests under cone views versus whole-tree, for the 11 cones that are not whole-tree. (2) Attack the support-module problem that makes every cone whole-tree (the stated blocker to any saving). (3) End-to-end `landd` + `keygate` pod-service + `obebuilder` receipt on one real repository. (4) Record selected test modules in the land ledger so replay can measure something.

---

### 5. `live-image-ml` (new)

**What it is.** A research language and runtime for "residents": programs that ask other worlds questions, keep the answers and the questions as evidence, suspend, move between stores and resume. Each world owns its journal. Remote `emberian/liml`.

**HEAD.** `main` @ `83364c1` (2026-11-27 19:30). 14 commits, all on 2026-11-27 between 15:52 and 19:30 EST, so the history is a staged publication, not the development timeline.
**Size.** Standard ML 130 files / 21,173 lines (100 files in `hol/`, the rest in `cake/` and `calculus/`); Agda 96 / 13,525 (`cubical/`); Python 70 / 9,993 (`runtime/`, `cluster/`, `candle/`, `tests/`, `examples/`); C 1 / 485. 338 tracked files. 126 `def test_` in `tests/`.

**Shipped.** Carry-sensitive continuations and fiber growth (`e278126`); route-sensitive image programs in a movable CakeML vat (`3092639`); evidence-dependent instruments (`fe5d31f`); clock refoliation and guarded regraft (`0c19aff`); Candle witness holes (`6e55a61`, `05d70a7`, `c26d849`); resident ground calculus with CakeML executor (`eddb20c`); dependent source and persistent sessions (`3cd72de`); joint initiality of the raw resident language (`5bf5659`, cost noted in `872c068`); converted request binders (`ece98fc`, `15f1d20`, `83364c1`). Nine `make` demos (`observe`, `refoliate`, `witness`, `transport`, `spatial`, `escrow`, `resident`, `demo`, `test`).

**Verified vs written.** README "Mechanized layers" table: HOL4 theorems for the carry algebra, ports and growth, images and paths, programs and turns; a CakeML translator certificate for the worker function; an independent Candle (HOL Light) restatement. `grep` finds no `postulate` in `cubical/` and no `cheat` in `hol/` or `cake/`; nothing was rebuilt here. `/Users/ember/dev/live-image-ml/RESIDENTS.md` draws the line: HOL4 and CakeML cover expression evaluation, matching, clock and fiber selection and the guarded-write decision; **Python implements JSON translation, routing and the SQLite protocol and is covered by tests only**; "moving an arbitrary resident heap and its live obligations remains open"; whole-turn simulation is unproved. Pins: HOL4 `a9846ebe`, CakeML `ed31510b`.
The README's chronoport section is the same subject as `resequence-rs` (section 8).

**Next steps.** (1) CI that runs `make proof`, `make differential` and `cubical/check.sh` at the pins, so the mechanized claims have a recorded build. (2) The first "research gate" in `RESIDENTS.md`: simulation for one whole authored turn. (3) Replace the trusted Python router for one path with the CakeML worker. (4) An entry in the whatember register; it has none.

---

### 6. `agentenvs` (new)

**What it is.** A Python benchmark suite and literature ledger that treats agent "memory" as environment physics (log retention, view resolution, cueing, self-registers, revision, cache prefix geometry, disclosure) and runs the same model against different persistence substrates. Remote `emberian/agentenvs`.

**HEAD.** `main` @ `7cdf769` (2026-11-25). 8 commits, 11-24 and 11-25.
**Size.** Python 19 files / 11,863 lines; Markdown 8 / 986; 28 tracked files; 29 `def test_`.

**Shipped.** `206495e` substrates `S0..S6`, ledger, suite; `c176c50` autobiographical fold substrate and ATProto town replay; `3c870bb`, `b91bbd4` live-model runs and the steelman study (`T0..T5`: Delve recall, filesystem grep, Letta sleep blocks, Connectome as-of, UniiChat dyadic, hybrid PPR); `5d3ce96`, `f194688` closed-loop longitudinal drift runner, succession replay, XRPC loader, `at_mcp` spec, per-arm cost report; `7cdf769` XRPC SSRF and pagination hardening.

**Verified vs written.** README claims: deterministic suites run offline in under 1.5 s; steelman study N = 30 multi-day wakes and 3,064+ live calls across `glm-5.3-flash` and `claude-sonnet-4-6` with cross-family judging (r = 0.872); longitudinal runs of 40 wakes (`glm-5.3`) and 20 wakes (`claude-haiku-4-5`). `docs/LONGITUDINAL-STUDY.md` says every arm is reported including where the repo's own `L4` substrate ties or loses, and that the mutable-persona arm rewrote 42% (GLM) and 60% (Haiku) of seed trigram mass. Result JSON is in `runs/`. Sample sizes are small (a paired 8-wake pilot is cited for one headline). The README cites many arXiv ids dated 2025–2026; none were checked here.

**Next steps.** (1) Raise N and add a third model family before any claim leaves the repo. (2) Have `cv distill` / `cv pack` output become a substrate arm, since cv's README cites the same succession numbers. (3) Independent re-scoring of the lexical scorers the study says it hand-audited.

---

### 7. `spween`

**What it is.** A small Rust narrative DSL (lexer, parser, runtime; the README is a parsers-and-interpreters tutorial) from January 2026, now with a "picture workshop": a room is a PNG that carries a playable Spween scene and a Character Card V2. Remote `spwplace/spween`. The register only mentioned it inside delvetalk.

**HEAD.** `main` @ `d5d2afd` (2026-11-25). 15 commits total, 9 in the window (11-24, 11-25); +8,349/−170 across 64 files since `95980f7`.
**Size.** Python 17 files / 3,666 lines; JavaScript 16 / 3,325; Rust 8 / 3,003; CSS 5 / 1,381. 21 Rust `#[test]`, 11 Python `def test_`, two `.mjs` test files.

**Shipped.** `5da5115` invite-only picture adventures, model authoring, recorded playthroughs; `00fca4c` painting and authoring through a signed-in Codex CLI; `8db4b84`, `d2caf06`, `3bac161` shared Discord threads from portable room checkpoints, PNG recognition in forwards, DM commands; `fd7fd71` commissioned Rust mechanics compiled to `wasm32` (`spween.finite-rust.v1`: 3–128 states, 2–10 actions); `f840fe4` public character catalogs; `d5d2afd` export the current turn. `dregg-infra` `d2517b6` routes the workshop through the anchor's Caddy to its Mac origin.

**Verified vs written.** `playground/WORKSHOP.md` documents operation. The service is invite-only, bound to 127.0.0.1 behind an edge. No test results are recorded in the repo docs I read; live status of the public route was not checked.

**Next steps.** (1) CI for the Rust runtime and the Python/Node tests. (2) Move the origin off the Mac. (3) A replay-determinism test across the browser WASM runtime and the Discord bot for the same card digest.

---

### 8. `resequence-rs`

**What it is.** A Rust simulation of timestamped entity histories, linked temporal copies ("chronoports") and timewaves, modelled on Achron's Resequence engine (2011), with a Svelte explainer. Remote `emberian/resequence-rs`.

**HEAD.** `dev` @ `6e9d099` (2026-11-27). 6 commits; 2 in the window. Rust 11 files / 2,127 lines; Svelte 24 / 2,470; 24 `#[test]`.

**Shipped.** `19fe1e4` adds `tests/chronoport_fibers.rs` (114 lines): fiber preservation and temporal counterexamples. `6e9d099` rewrites the README comparison against the shipped Achron archive: it cites developer docs from a local install and routines by virtual address in one Windows `Resequence.exe` (SHA-256 given), and lists where Rust differs (fresh `EntityId` with shared `NameId`; error instead of clamping beyond travel range; one advance per wave per `tick_by` where the original 3× wave runs three intervening ticks). +183/−73 over 11 files.

**Verified vs written.** The binary observations are static inspection only; the README says replay behaviour is a separate question.

**Next steps.** (1) Match the original scheduler order (frame, then descending target) behind a flag and test it. (2) A replay oracle against the real game, as `don` does for its RTS. (3) Connect to `live-image-ml`'s HOL chronoport theorems with a shared example.

---

### 9. `defcon-table` and `defcon` (new)

**What they are.** `defcon-table` is the publishable form of "a seat at DEFCON for a language model": a patch set porting Introversion's 2011 DEFCON source to macOS arm64 with a localhost bot socket, a wire protocol, an MCP server with 24 tools, a playbook, and a harness that plays a whole game with a Claude model on the Agent SDK. Introversion's source and data are not in the repo (licence clause 1.3). `/Users/ember/dev/defcon` is the working area it came from: not a git repo itself, 1.2 GB, holding the source tarball, the purchased `.dat` files, `PROTOCOL.md`, `LANE-RULES.md`, and nested repos `src/` (engine port), `mcp/` (server), and worktrees `wt-bridge`, `wt-port`.

**HEAD.** `defcon-table` `main` @ `b6c4c7c` (2026-11-17 23:48 PST), one commit. 35 files / 9,715 lines: Python 13 / 5,126; C++ 3 / 3,099; 17 `def test_`. `defcon/mcp/run/` has logs for `claude-game-1` through `claude-game-4` (plus `-stalled`, `-refused`, `-toolcap` variants).

**Verified vs written** (README "Status"). macOS arm64 only. The standalone harness has run end to end in dry-run against the fake engine and **three live turns** (Claude Haiku, fake engine); "no full game against the real engine has been played with it yet". Games 1 to 4 were played with the earlier loop in `allgame`. Single-CPU games may never end (victory timer). The "A game" section is a placeholder ("to come: game 4's result and a screenshot").

**Next steps.** (1) One full game on the standalone harness against the real engine, with the result and screenshot in the README. (2) Fix the victory-timer stall. (3) A Linux build. (4) A scored series across models with the same playbook.

---

### 10. `allgame` (Tulip residents)

**What it is.** Harnesses that give a model a persistent home on Tulip (a Zulip fork) and Discord: private memory, tools, a Docker sandbox. Residents include Claude (Opus), Sonnet, Yue (Kimi), Kestrel (GLM). Remote `emberian/allgame-home`.

**HEAD.** `dev` @ `82f3006` (2026-11-24). 253 commits; 22 in the window (11-17: 14, 11-23: 5, 11-24: 3). Python 160 files / 50,335 lines. 8 dirty paths, including untracked `defcon_io/` (a Lua bot with `luabot.dll`) and `claude_resident/tools/wordplay_tools.py`.

**Shipped.**
- **DEFCON (11-17, 14 commits `3e030e6`…`30e4753`).** A whole game as one bound session of the resident; harness-owned pace holding the game at 1x during each turn; `turns.jsonl` with unit positions and scores; standing orders and game memory in `game_loop v2` (`96f1043`); the Discord stream reads in-game chat (`5f7391b`); the board posts to the tavern on start, DEFCON changes and game over (`30e4753`).
- **`workshop` (11-23/24).** `cfeabbb` lets the Claude resident commission a detached Agent SDK worker on a project in his container, with a 2 h wall cap and a 5M input-token budget, file tools confined by a PreToolUse hook, a Playwright browser container, and a `REPORT.md`. `ec57a12` stops the worker writing its own job files; `3a9f3ac` guarantees a report for a capped job.
- `6170b9e` Kestrel and his memory writers move to GLM-5.4; `2af44e1` rooms retire at a 300k ceiling on every turn.

**Verified vs written.** Commit bodies describe behaviour ("takes effect at the next house restart"); no test run recorded. The README table already lists GLM-5.4 for Kestrel.

**Next steps.** (1) Commit or remove the 8 dirty paths. (2) Tests for the workshop confinement hook with a planted escape. (3) Point the resident's game loop at `defcon-table` so there is one harness.

---

### 11. `DreggNet`, `dregg-infra`, `shikka`

**`DreggNet`** (operated service layer over dregg; AGPL-3.0; `emberian/DreggNet`). The local checkout is on `dregg-native-rebuild` @ `f934eee` (2026-11-06) with 79 dirty paths (49 deletions of tracked `.lake/build` outputs, 26 untracked) and no window commits. The five window commits are on `origin/dev` @ `62b7b18` (245 commits, 577 files), all dated 2026-11-23: `c7aa8b8` persist Stripe reserve mints and verify one-hop seat handoffs (+1,811/−563); `1d4fad6` move the durable reserve and signed seat handoffs into `billing` (+3,023/−1,095); `7515e5e` commit `umem` history before publishing the primary snapshot (+1,941/−352); `643b963` compile guarded StageProg branches from request and config bytes (+8,866, 26 files); `62b7b18` fix an async `MutexGuard` held across `await` in `control`, clear Clippy and rustfmt. The two branches differ by 1,539 files. No doc read here states test results for these. Next: reconcile `dregg-native-rebuild` with `origin/dev`; untrack the committed `.lake/build` files; an end-to-end Stripe test-mode run of the reserve path.

**`dregg-infra`** (deployment config; remote on `dregg-anchor`). `main` @ `d2517b6` (2026-11-24), 608 commits, 2 in the window: `697b8ff` (11-14) edge usage read whole then searched, scratch-world readiness probe message; `d2517b6` routes the invite-only Spween workshop to its Mac origin (`edge/anchor/Caddyfile` +15, `edge/anchor/spween.md` +16). `dregg-infra-lanes/` has six lane directories, last touched 11-14.

**`shikka`** (`bitemyapp/shikka`, Chris Allen's standalone extraction of a Buck2 fork that builds Cargo projects with an optional NativeLink cache). `main` @ `2eb9d5733e` (2026-11-14), 30,073 commits (Buck2 history). 8 commits across all refs on 11-14, all by Chris Allen: extraction (`27a3c40a80`), Nix binary cache (`488b08ddcd`), publisher guard (`2eb9d5733e`). This is a third-party checkout; nothing by ember in the window.

---

### 12. Listed repos with no activity in the window

- **`rufren`** (Drussky, a personal Russian-learning app: native Swift workbook in `apple/`, earlier Rust/Dioxus app; remote `emberian/drussky`). `main` @ `4e93f96` (2026-11-08), 236 commits. Rust 179 files / 70,792 lines; Swift 223 / 41,647; Python 129 / 23,137; JSON 548 files. Only change since: an untracked `.claude/` directory (directory mtime 11-27).
- **`lean-transport`** (re-elaborates a Lean 4 tree downstream of a representation change and reports a census of closed, repaired and residual declarations). `dev` @ `44fae29` (2026-11-07), 2 commits, no remote, one dirty file (`Transport/Text.lean`).
- **`coade-sim`** (not a repo; 326 MB). Ghidra projects and analysis of *Children of a Dead Earth*: 45 decompiled C files, 9 disassembly files, 33,613 demangled symbols. Files dated 2026-11-12.
- **`iterspeed`** (not a repo; 3.0 GB). Two clean clones, `breadstuffs` @ `fbbf25564` and `minidregg` @ `f77841e16`, both 2026-11-06, used for iteration-speed (`iter-check`) measurement.
- **`binsize`** (checkout of `elide-dev/WHIPLASH`, branch `worktree-niceties` @ `15acaa3b3`, 2026-02-05, 47 dirty paths). Stale.
- **`peters-broken-shit`** (not a repo). A 2023 Zig + Vulkan engine sketch (`engine.zig` 53,882 bytes). Files dated June–July 2023.
- **`p3rec-pristine`** @ `fc3c6dfa` (2026-07-30), **`p3rec-batched-ro`** `lane/batched-reduced-opening` @ `0ed11824` (2026-08-16), **`p3rec-numq`** `lane/num-queries-pin` @ `f17051e8` (2026-11-05): three checkouts of `Plonky3/Plonky3-recursion` with ember's FRI-verifier hardening commits. No window commits.
- **`mina-rust`** (`o1-labs/mina-rust` `develop` @ `82480cd46`, 2026-07-15). Upstream reference checkout.
- **`acl2-fix`** (`emberian/acl2`, branch `linear-trigger-terms-no-poly` @ `6c0f3448f6`, 2026-09-29; 9 untracked repro files and two worktree directories). Unchanged since Dossier 28.
- **`repo-size-audit-2026-11-13`** (not a repo; 16 GB). The audit of 184 GitHub repositories created March to November 2026. `report.txt` gives cold bare clones of 711.3 MiB (dregg) and 128.4 MiB (minidregg). `all-shrunk-repositories.json` records 14 repositories rewritten from 2,151,375,349 to 619,020,197 git bytes (71.2% reduction), the largest being `zkml-research` (94.1%), `comp-theo` (71.4%), `graphplay` (94.7%), `gowith-mechinterp` (99.4%). `branch-removal.json` records removal of `refs/heads/fed-verified-deploy` from `emberian/dregg` after a verified bundle (tip `f1d571fa`). All files dated 11-13, the day before the window.

---

### 13. Other directories under `/Users/ember/dev` modified since 2026-11-14 and not on the list

From `ls -lt /Users/ember/dev | head -80` (which reaches back to 11-06, so it is complete for the window):

- `qsag-chip` (11-27): new git repo, one commit `758e5e5`, "standalone silicon, FPGA, and hardware-enclave repository" for QSAG-NI v2 verification and an `ASS2-0P5 / Dregg-64` enclave. Not in the register.
- `qsag-wt` (11-27): directory of qsag lane worktrees (`astra-*`, `carbon-*`, `backport`). Not a repo.
- `dregg-sig` (11-22): git repo, `dev` @ `36e5f6c` (11-23), 134 commits, all in the window. Post-quantum signing in Rust; reads as a rename or successor of `qsag`. Not in the register under this name.
- `dregg-sig-wt`, `dregg-sig-notes`, `dregg-sig-astra-review` (11-16/17): lane worktrees, three notes files, and a review clone (`dev` @ `4523514`, 14 commits).
- `dragons-net` (11-24 mtime): git repo `dn`, `main` @ `eeec09b` (11-11), 220 commits, none in the window. Lean → Pancake → CakeML NNTP server.
- `breadstuffs-dep-boot107` (11-16): breadstuffs lane clone, `lane/dep-boot107` @ `83908efd5`, 4 window commits (boot107 snapshot and replay hardening).
- `breadstuffs-dep-tiebreak`, `-dep-policy-2`, `-dep-signer`, `-dep-policy`, `-lanes-100`, `-lanes-105`, `-lanes-client` (all 11-14): breadstuffs lane clones from the wave Dossier 28 covered.
- `obend-wt` (11-24): three obend worktrees (`a4-grove-living-objects-and-coalg-repair`, `a5-colt-slotted-egraph-and-demand-vault`, `a6-dragonstyle-sddf-arena-and-nvme-persist`).
- `minidregg-lanes` (11-21), `dregg-infra-lanes` (11-14): lane directories.
- `sendkey.py` (11-16): schedules text plus Enter to the current iTerm2 tab after a delay (used to resume a session when usage returns).
- `scan_qsag_badwords.py` (11-14): a read-only repository cleanliness gate for qsag.
- Covered by other parts, modified in the window: `breadstuffs`, `obend`, `obebuilder`, `leanuweave`, `minidregg`, `fn`, `spice-smt-bench`, `zkml-research`, `qsag`, `sig`.


