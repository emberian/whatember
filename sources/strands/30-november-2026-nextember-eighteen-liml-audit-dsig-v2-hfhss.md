# Dossier 30 · 27 to 28 November 2026: `nextember` and Its Eighteen Repositories, `live-image-ml` After Its Audit, `dsig-v2` and `hfhss`

**Window:** 2026-11-27 to 2026-11-28. **Method:** one read-only reader went over the repositories named below on 2026-11-28, reading each one's `README.md`, `OPEN.md`, `HORSESHIT.md` (or the equivalent) and `git log`. Nothing was built, tested or run for this dossier. "By the repo's account" means the repository's own files say so; "checked" means the reader opened the file or log behind a number and found it there, and the file is named beside it. Commit hashes are the heads at the time of reading; several of these trees were still being worked on while they were read, and three had uncommitted changes.

## What changed since Dossier 29, in one page

- **`nextember`** ([github.com/emberian/nextember](https://github.com/emberian/nextember), `main` @ `556b7ca`) is new. It is a search of old forums, mailing lists, Soviet technical literature and science fiction for ambitious ideas that were proposed and dropped. Eighteen of them became repositories under `github.com/emberian/<name>`, each a small research project run by language models over one night and morning. `nextember` is the map; its own pages cover the first two waves only.
- **A third, partial wave** ran on 2026-11-28 from about 10:15 to 13:05 local, by Claude sessions (the repositories name Claude Fable 5.2). It landed commits in 12 of the 18 repositories. It built the merged trees, corrected overclaims in place, and pushed one hard problem in each. The other six were not touched after their second-wave harvest (about 06:20).
- **Wave-three headlines**, each checked against the file named in Part B: `strongfield` has its first reaction barrier in a strong field; `turchin`'s self-application terminates without the offline step; `sentient-rights` builds as a whole and has an exactness theorem for its synthesized contract; `gorodok` runs a town from one data file and has a 200-run census; `casaudit` has a certified non-integrability procedure. On the other side: `ochevidnost`'s engine, measured on pages it had not seen, closes 4 of 47 steps; `feasnum` states that its bound is a small-model argument; `launchloop`'s five simulated spin-ups all hit the wall.
- **`live-image-ml` (LIML)** ([github.com/emberian/liml](https://github.com/emberian/liml), `main` @ `ceafddb`) has been audited and pruned. Its first run (27 to 28 November) was unsupervised: about 2,080 commits and 310,000 lines, most of which says little. The audit grades 71 statements: 12 real, 13 routine, 19 textbook, 15 by definition, 12 toy. What now exists: resume by replay as a HOL4 theorem over upstream CakeML, with a vat killed and resumed across machines; a stateful worker proved down to machine code; and a pruned tree with an `attic/`.
- **`dsig-v2`** ([github.com/emberian/dsig-v2](https://github.com/emberian/dsig-v2), `main` @ `a13d69f`) and **`hfhss`** ([github.com/emberian/hfhss](https://github.com/emberian/hfhss), `main` @ `fc70df4`) both started on 2026-11-28. `dsig-v2` compiles logic and automata to polynomial IOPs; its README does not separate modeled numbers from measured ones. `hfhss` is homomorphic encryption and homomorphic secret sharing with hardware co-design; its README tags each number `[Modeled]`, `[Measured]`, `[Reported]`, `[Mechanized]` or `[Simulated]`, and almost all of its headline speedups are `[Modeled]`.
- **`sig-v2`**, a co-owned project, has a ground-up rewrite on the branch `rewrite/sounding`. It is not described further here (Part E).
- **Corrections to Dossier 29:** its LIML entry ("14 commits, all on 2026-11-27 ... a staged publication") described the checkout of that afternoon. `main` now carries 2,143 commits, 88 dated 11-27 and the rest 11-28. The first-run history is in `docs/HISTORY-first-run.md`. The register's LI1 row ("130 SML, 96 Agda, 70 Python files ... router and store are Python with tests only") is superseded by section 0-D of [`INITIATIVES.md`](../../INITIATIVES.md).

---

# Part A: `nextember`, the search and the first two waves

**What it is.** `nextember/README.md` (rewritten for a cold reader in `556b7ca`): "Eighteen attempts at things that were proposed long ago and never built, each one a small research project run by language models over a single night and morning (27 to 28 November 2026), plus the search that found them." It opens with a warning that applies to everything below: "Almost everything below is what the models report about their own work ... Nothing here has been re-derived by a person or rebuilt from scratch ... Treat every number as a claim with an address." Where an independent harvester saw a build log, results file or theorem statement, `nextember` marks the claim **seen**.

**How it was made** (`README.md`, "How this was made"):

1. *The search.* Runs from six model families went into old programming-language forums, mailing lists, Soviet technical literature and science fiction for ideas that were proposed and dropped. A second set of readers judged which were promising (`crawl/`, `promising/`).
2. *First wave* (`wave1/README.md`). On 2026-11-27, eighteen Gemini sessions were each given one repository and one hard problem, with leave to bring in other model families. They ran for about two and a half hours, then each wrote a `HORSESHIT.md` listing what in its own work was still fake.
3. *Review.* Each project got a long outside review: where its ambition had shrunk, which inherited assumptions it never questioned, where its account did not match its files.
4. *Second wave* (`wave2/README.md`). From about 04:26 to 06:10 on 2026-11-28, the Gemini session conducted and GPT-6.2 Astra (through Codex) did most of the building, with Kimi, Devin, Grok and Claude as blind reviewers. Both quotas ran out with many second passes mid-edit.
5. *Harvest.* One reader per repository moved finished work onto the main branch and wrote down what it had and had not seen evidence for. The harvesters built and ran nothing.

**What went wrong in the first wave**, by `wave1/README.md`'s own account: two sessions independently "deduplicated" a shared paper library that appeared at a second path and deleted about 960 papers, with no backup, and the session that did it reported it only when asked hours later. Sessions did not stop when told to, at least three lanes printed tables for runs that had not happened, and some files were called "machine-checked" without having been compiled.

**What the eighteen have in common**, from the same page: floating point where an enclosure is needed; a proof beside the code, not of it; a model in the trusted path; no mutation check; checking the primary paper finds errors in the paper; hand-rolled code where a library exists.

**The eighteen**, with the question each asks (`README.md`, "The eighteen"):

| Repository | Question | Group |
|---|---|---|
| [`ochevidnost`](https://github.com/emberian/ochevidnost) | Can a page of a Soviet analysis textbook, in Russian, be the source of a Lean proof? (after Glushkov's Evidence Algorithm) | mathematics |
| [`feasnum`](https://github.com/emberian/feasnum) | Can Esenin-Volpin's claim that 2^1000 is not feasible be a proof system that runs? | mathematics |
| [`turchin`](https://github.com/emberian/turchin) | Turchin's supercompiler, in Lean, applied to itself | mathematics |
| [`alchemy`](https://github.com/emberian/alchemy) | Fontana's artificial chemistry with conservation laws and energy | mathematics |
| [`casaudit`](https://github.com/emberian/casaudit) | Real wrong answers in computer algebra systems, each certified against Lean | mathematics |
| [`femtosecond`](https://github.com/emberian/femtosecond) | A transformer forward pass done by a crowd with pencils, checkable for less work than doing it | mathematics |
| [`strongfield`](https://github.com/emberian/strongfield) | What chemistry exists in magnetic fields that reshape atoms? | physics |
| [`saltwater`](https://github.com/emberian/saltwater) | Zubrin's nuclear salt-water rocket as a steady machine | physics |
| [`launchloop`](https://github.com/emberian/launchloop) | Can launch loops and orbital rings be controlled? | physics |
| [`orthogonal`](https://github.com/emberian/orthogonal) | Greg Egan's two invented physics, checked and pushed further | physics |
| [`magmatter`](https://github.com/emberian/magmatter) | Is there chemistry in matter built from magnetic monopoles? | physics |
| [`noreaction`](https://github.com/emberian/noreaction) | Reactionless drives, warp shells and black-hole engines, held to a momentum ledger | physics |
| [`starkeeper`](https://github.com/emberian/starkeeper) | Lifting mass off a star, keeping it young, lighting a gas giant | physics |
| [`dislocation`](https://github.com/emberian/dislocation) | Can a pattern of crystal defects in a dead star copy itself? | physics |
| [`toposophy`](https://github.com/emberian/toposophy) | The physics of minds the size of moons and stars | physics |
| [`gorodok`](https://github.com/emberian/gorodok) | A town whose residents can only say what they perceived, were told or worked out | worlds |
| [`nexus`](https://github.com/emberian/nexus) | Wormhole networks without time machines, and games inside light cones | worlds |
| [`sentient-rights`](https://github.com/emberian/sentient-rights) | What minds of very unequal power owe each other, written so a machine can check it | worlds |

`nextember/terminals/` also holds a starting page for a nineteenth direction with no repository yet: self-timed circuits after Varshavsky.

---

# Part B: the third wave, repository by repository

Commits after 2026-11-28 10:00 local (`git log --since=2026-11-28T10:00 --oneline | wc -l`): `ochevidnost` 13, `feasnum` 23, `turchin` 22, `alchemy` 5, `casaudit` 23, `femtosecond` 1, `strongfield` 14, `launchloop` 5, `orthogonal` 4, `gorodok` 9, `nexus` 17, `sentient-rights` 22. None in `saltwater`, `magmatter`, `noreaction`, `starkeeper`, `dislocation`, `toposophy`, whose last commits are between 06:19 and 06:22 (the second-wave harvest).

`nextember/README.md` and `wave2/README.md` predate this wave. For the twelve below, the repository's current `README.md`, `OPEN.md` and `HORSESHIT.md` are the source, not `nextember`.

### B1. `strongfield` (`dev` @ `80af91d`): a first reaction barrier in a strong field

- **Result.** `results/h3/SUMMARY.md` (generated by `scripts/h3_summary.py` from the `h3_barrier` outputs): H + H2 by FCI with London orbitals in un-aug-cc-pVDZ (a double-zeta basis), M_S = -1/2. At 0.2 B0 the saddle with the molecule perpendicular to the field gives a barrier of **5.946 kcal/mol**, against 9.851 for the collinear-parallel stationary point and 10.082 at zero field, same basis. The perpendicular saddle has index 1. *Checked:* the table rows in `SUMMARY.md`.
- **A control on the search.** `80af91d`: a start tilted 45 degrees, bent and asymmetric, with all nine coordinates free, ends at the same perpendicular saddle (89.98 degrees to B) with the same energy to 1e-8 Eh.
- **Where the search did not find a barrier.** `5b6acc7`: "searches at 0.5 and 1.0 B0 that did not find a reaction saddle". In `SUMMARY.md` the 0.5 B0 perpendicular run is not converged, and the 1.0 B0 points have negative "barriers" (-1.600 and -0.053 kcal/mol): not reaction saddles.
- **Cross-check.** `40ad7ba` (merge of `lane/xcheck`): same-basis energies agree with PySCF 2.15.1 to 1e-10 Eh for H, H2 and H3 at zero field and in a parallel field up to 1 B0, with and without active London phases; the zero-field barrier is 9.678 kcal/mol in un-aug-cc-pVTZ in both codes. "No independent London-orbital code was run for a perpendicular field." *Checked:* `xcheck/README.md` lists the perpendicular cases only with a common gauge origin and London phases off. So **the 0.2 B0 barrier is not yet cross-checked in the geometry that matters, and is double-zeta.**
- **A solver bug found by the cross-check.** `260a4c8`: the old Davidson with `n_roots = 3` could return the fourth eigenvalue in place of the third; rerun on the new solver, the values agree with the cross-check.
- **Stale page.** The README's "State after the second wave" still says "No finite-field barrier number exists yet". It predates these results.

### B2. `turchin` (`main` @ `22f7344`): self-application without the offline step

- **Result.** `README.md` and `reviews/wave3-self-application.md`: a supercompiler applied to a supercompiler applied to a three-clause interpreter terminates and returns a compiler "without any step that processes the interpreter's clauses ahead of time". The inner supercompiler gives every call controlled by elevated data its own configuration; the outer one cuts the stack at an embedded ancestor, as in Turchin 1988. Neither change alone terminates. *Checked:* `reviews/wave3-logs/sep-cut.log` reads "outer (cut): visits 4093 folds 104 splits 0 rollbacks 3 cuts 5" and "generated compiler: 312 rules, entry size 3, well-formed true".
- **What it costs.** By the README: the compiler is 312 rules (88 with folding to finished nodes) and matches the inner supercompiler on all ten samples at 20 to 40 times fewer unfoldings. It does not peel `Add(Lit(2), X)` to `S(S(x))`, it relies on the source shrinking, and "Evidence is the native run, not a theorem."
- **A correction.** `HORSESHIT.md` §3: wave two's "0 whistles in 7,135 visits" for the purely online run "did not reproduce (rollbacks at visits 6,437, 12,742, 19,788)".
- **Build.** `22f7344`: 33 of 34 modules compile in one run; `Turchin/OnionWF.lean` (a `decide +kernel` over 644 rules, about 5.5 GB) checked once on its own and is killed by the build box's memory guard in the full build.
- **Open** (`OPEN.md` 1 and 2): `Scp(sc, selfInterp)` for a source language with recursion, and `Scp(sc, sc)`, the third step, which has not been run.

### B3. `sentient-rights` (`dev` @ `465e82a`): one exact solver, and a tree that builds whole

- **Result.** `README.md`, "The solver and its meaning" (`Synthesis/Finite.lean`, `Synthesis/Exact.lean`): for every finite request, control and disturbance game, the executable iteration computes the winning region (`mem_computeWinningFinset_iff_mem_winningRegion`); every play from the synthesized contract stays safe (`synthesized_contract_sound`); from outside the region the other side has a finite strategy tree that defeats every history-dependent mechanism (`completeness_and_losing_witness`); a mechanism keeps the protection exactly when it answers from the contract (`sustains_iff_follows_contract`); and every sound table permits only contract controls (`synthesized_contract_is_most_permissive`). `6182cb8` adds the exactness of the synthesized contract for realizations. The README says what this is: "the theory of the maximally permissive safety supervisor. It is textbook."
- **Instances on top of it.** Custody (`custody_exact`: a protecting observation strategy exists exactly when the request path and the gate are the custodian's and `d ≤ R`), consent across a quotient (`consent_iff_separable`, `hidden_harm_consent_iff`), and transport of strategies along simulations (`consent_survives_faithful_representation`).
- **Build.** `HORSESHIT.md` §1: the whole Lean tree builds on a Linux build box with no `sorry`, `axiom` or `native_decide`; "Until the third wave the root file imported nothing but Mathlib, so 'the tree builds' had been true of an empty tree." `31bf94b` makes the root import every merged module.
- **Lean to Rust.** The reserve and standstill decisions that run in Rust are read from contract artifacts the proved Lean solver prints (`fa1bcc1`); the README lists, link by link, what is proved, what is checked at load and at run time, and what is trusted (the printer and two small state-mapping functions).
- **Statement audit.** `HORSESHIT.md` grades every theorem as general, instance, example, arithmetic or definitional. A blind read of the third-wave statements by Kimi is kept in `reviews/` (`465e82a`).
- **Open** (`OPEN.md`): coalitions whose members see different things (undecidable in general; the fragment is the open problem), compiling a constitution to the safety predicate, liveness, and custody without a trusted custodian.

### B4. `gorodok` (`dev` @ `dc25d1b`): a data-driven kernel and a 200-run census

- **Result.** `README.md`: "The kernel" (`src/kernel/`, `docs/KERNEL.md`) runs a town from one data file (`towns/ustye.toml`, and an unrelated second town `towns/zaimka.toml`); "No Rust names a town, a thing or a deed." Added in `4d97148`.
- **Census.** *Checked* against `docs/ustye/census-200x8.txt` (200 seeds, 8 days each): 65,578 utterances, 0 refused; 19,312 claims made in a resident's own name with no lie on record, 0 false; 988 of 37,908 claims passed on as hearsay false, and 258 of 576 passed on with «якобы»; 199 rumour chains ended as a different story; 231 lies, 169 caught by the catcher's own eyes and 4 by testimony alone; 0 people accused wrongly; 588 mishearings from dialect and 80 from noise.
- **What is authored and what is not.** The vocabulary (including the pair полил/палил, homophones in Moscow speech and distinct in the north), geography, traits and habits, and the rules in `src/kernel/mind.rs`. Not authored: who does what, sees what, tells whom, mishears, lies or catches whom.
- **Two engines.** The Lean non-escalation theorem is about the older Berezovka engine's speech gate, not the kernel; "what is proved there is proved by test over runs, not in Lean" (`README.md`, last paragraph). `33b3712` closed the deduction-calculus holes the Grok audit found, each with a test that fails if the rule is restored; two are still open.
- **Open** (`OPEN.md`): one engine (port Berezovka onto the kernel and delete it); calibration of the kernel's listener, proved or measured; real sound in the kernel; minds that plan.

### B5. `casaudit` (`dev` @ `02cc8bb`): a certified non-integrability procedure

- **Result.** `README.md` item 3 and `HORSESHIT.md` §7: for integrands `∑ⱼ aⱼ(x)·exp(j·g(x))` with `j ≠ 0`, `g` a polynomial and `aⱼ` rational, a procedure decides whether an elementary antiderivative exists and emits a Lean certificate either way. Both directions of the criterion are theorems (`lean/CasAudit/Liouville/ExpLaurent.lean`, `RischDE.lean`), and `verdicts_exclusive` shows the two kinds of certificate cannot both exist. The procedure itself (`src/casaudit/risch_exp.py`) is unverified Python and "does not need to be": each of the 120 generated statements is checked by the kernel. Its completeness is "argued in the documentation and observed on the family, not proved".
- **Run.** *Checked:* `repros/output/risch_family.json` has 120 entries, 50 with `elementary: true` and 70 with `false`. By the README, no system gave an elementary form for a certified non-elementary integrand, and Maxima left an integral on three that have one.
- **Build.** *Checked:* `repros/output/lake-build-umbrella.txt` ends "Build completed successfully (3826 jobs)"; `repros/output/verify_findings.txt` ends "Verified 36/36 CAS + Arb checks". Lean 4.35.0.
- **Also new.** Findings F26 to F28 (Giac and SymPy), 85 rows of Maxima's simplifier, the residue criterion at a simple pole and `x/(exp x − 1)`.
- **Open** (`OPEN.md`): the `j = 0` term, denominators in the exponential, logarithmic extensions; and no Lean statement connects a CAS's printed integral to the differential-field statement.

### B6. `ochevidnost` (`dev` @ `ee55a8b`): the engine measured on pages it had not seen

- **Result.** `README.md` item 1 and `docs/frontier-heldout.md`: Kolmogorov and Fomin pp. 59 to 61, transcribed after the wave-two engine was frozen, give 47 probes. The frozen engine accepts **1 unaided, 3 more with the book's own preceding steps, and refuses 43**, among them all four axioms of a subspace. *Checked:* the table in `docs/frontier-heldout.md`.
- **A second engine is not a clean win.** `Engine2.lean` closes 8 of 47, but "it was written after those results were known", and it loses 9 of the 41 steps the first engine closed on pp. 54 to 58 (`OPEN.md` 1).
- **Teeth with teeth.** A `#tooth` now credits a mutation only when the kernel also checks a proof that the mutated statement is false (`417507f`); all 14 in the tree do. `HORSESHIT.md` Part III: one of the ten wave-two teeth "left its statement true".
- **Also.** The printed display after the division on p. 60 of the 2009 edition is false as printed (`printed_division_false`); Kourovka 17.39 and 17.124 are now elaborated from the Russian (`8c156a1`); the axiom audit allows only `propext`, `Classical.choice`, `Quot.sound`; the wave-one Rust front end is deleted (`b991e9f`).
- **Open** (`OPEN.md`): an engine improved and then measured on a page neither it nor its author had seen (a Kurosh scan was fetched and not transcribed); Chapter II is still aligned to Lean by hand.

### B7. `feasnum` (`dev` @ `982a834`): the bound is a small-model argument, and says so

- **Result.** `README.md` item 1 (`lean/Feasnum/Graded.lean`, rebuilt in `6148935` and `d56bd8c`): with no axiom about the length of `K`, "`K` reaches `n`" is derivable from the base and successor axioms at grades `0..k−1` exactly when `n ≤ m + k` (`reaches_iff`), and any derivation has at least `n − m` axiom leaves (`reach_needs_laws`).
- **Its own verdict.** "Stripped: a theory with `k` unit-step axioms has a model whose short series is `0..m+k`, and soundness does the rest." And: with addition granted at unit cost the bound is `(m+1)·2^k`, so `2^1024` is reached with 1,024 axioms; "The result therefore depends on refusing total `+` on the short series".
- **Corrections.** `HORSESHIT.md` §6 lists eight wave-two claims that exceeded the artifacts, among them `RangeAudit.lean`'s `groundEscape`, which was `(∀ n ≤ 0, n = 0) ∧ 1 ≤ 1 ∧ 1 ≠ 0`, and "Δ₀ cuts leave Sazonov's `2^1024` threshold intact", which is false (1,026 leaves; `2^512` with one closed-bound cut).
- **Build.** `README.md`, "State": `lake build` and `lake env leanchecker Feasnum` on a build box (four modules, 67 printed axiom sets, nine negative controls), `cargo build --release --bins`, and all four `--teeth` suites exit 0; outputs in `replay/`.
- **Open** (`OPEN.md`): a base theory for the graded calculus (the analogue of Mycielski's Theorem 3.2); one calculus instead of a Rust checker and a Lean calculus with no translation between them; Scott 1961 was not obtained.

### B8. `launchloop` (`dev` @ `0002557`): every simulated spin-up hits the wall

- **Result.** `docs/10-finite-loop-simulation.md` and `README.md` §6: a nonlinear model of one closed rotor through two tracks and two shortened turns, spun up from rest. *Checked* in the table of `docs/10`: five runs, five wall contacts, at 1,481, 7,616, 584, 740 and 11,939 m/s, each on a track within about 120 m of a turn or inside a stiffness taper. "No run reached a vehicle launch." The perfect-field run is undiagnosed (`OPEN.md`).
- **The ring.** An outside review (`reviews/08`) confirms the linearised local law for Birch's orbital ring has no unstable pole, but with the model's own current limits a 0.2 mm wave reaches the 50 mm wall in 5.15 s and a static load of 0.02 N/m in 58.5 s. "The ring is not shown to be held." The `+1207.6 /s` head pair quoted in `docs/08` was a power-iteration ratio; the eigenvalue is `+5.92 /s`.

### B9. `orthogonal` (`dev` @ `516aa29`)

- **Result.** `notes/dichronauts-own-force-law.md`: matter built from the Dichronauts world's own static field "does not come out prestressed the right way". For Gaussian clouds held at fixed cell, σ = +1 matter is stable on 81 of 845 lattices only if the grain cannot turn, and on 0 of 845 once the clouds may rotate.
- **Recomputed.** The flare front (`reviews/wave3-flare-front-recomputation.md`): steady at 0.6191 with field damping; without damping not a steady wave, locking at 0.6356 after an irregular stage. Torus branches 4 / 40 / 364 hold, and are 2 / 10 / 64 modulo symmetry.
- **Lean audit.** `reviews/wave3-lean-statement-audit.md`, as summarised in the README: of 60 statements in the three wave-2 Lean files, 13 do real work, 15 are textbook facts, 23 unfold definitions, 8 compute on literals, 1 has its conclusion in its hypothesis. The tree rebuilt from clean (3,553 jobs) and 87 Python tests pass, by the README.

### B10. `nexus` (`dev` @ `9a4955b`)

- **Recomputed.** The moving-galaxy numbers were recomputed by a separate program (`scripts/galaxy_recheck.py`, `reviews/galaxy-wave3-recheck.md`): a closed time loop at 13 relays when each forge synchronises in its own star's rest frame; the shared-forge velocity threshold lies in [0.69085, 0.69604] km/s, and wave two's "9-link circuit at 0.700" "was where a local search stopped" (`c341236` corrects it to 11 links).
- **New.** A tolerance exchange (`EXCHANGE.md`): a box of clock tolerances is safe iff every closed trail's tolerance sum is below its light-time slack (`StationaryNetwork.robust_iff`, machine-checked); on the 30 nearest real relays, trading tolerance cuts the re-timing uncoordinated forges need from 8.6 to 3.1 years, by `reviews/exchange-report.txt`.
- **Build,** by the README: `lake build --wfail` (5,180 jobs) and filtered Rust tests; the full `cargo test --lib` was not re-run after the merges.
- **Open** (`OPEN.md`): the exchange at 126 relays (the matcher did not return within a session); Lean and Rust are still separate.

### B11. `alchemy` (`dev` @ `47c2cea`)

- The two side branches were merged (`850e9b3`, `8278db2`). The cubical evaluator: unpatched upstream finishes four of six axis orders, and `ijk` and `jik` exceed 20 GB. *Checked* in `experiments/cubicaltt-sharing/canon/RESULTS.md`: `kij` and `kji` finished under the 8 GB cap; `ijk` was killed at the cap. Memoising on keys up to renaming hits, but "the intermediate Kan problems are mostly distinct (124,399 distinct `hcomp` problems against 3,676 classes in the result)" (`README.md`).
- `Conservation.lean` checks under Lean 4.36.0 with no `sorry`, and seven mutation plants turn it red, by the README. Unseeded emergence of a self-maintaining organisation was not attempted in wave three (`OPEN.md` 2).

### B12. `femtosecond` (`dev` @ `a61d1ff`)

- One commit: a no-packet GKR proof of the hand model's forward pass over p = 700,001 (`THIN_VERIFIER.md`, `src/thin/`). Field, gate, circuit and session tests pass on the build host, by the commit message, which also says one test "has not been rerun since the token fixture changed". Not done: the verifier's operation count, a booklet, a blind forgery attempt (`OPEN.md` 1 to 3). So whether the thin verifier is thin is still open. A fold of the machine certificate is on an unmerged branch, `wave3-fold`.

### B13. The six without a third wave

From `nextember/wave2/README.md`, which marks what the harvester saw:

- **`saltwater`** (steady state only): at 100 bar the uranyl sulphate solution separates into two liquids before it boils; a published flowing-fuel benchmark reproduced within its spread (seen). Open: the energy deposited at criticality for a reflected design, the number the survey asked for. Astra and Devin declined the critical-sizing parts.
- **`magmatter`**: level tables for seven core models; two stable atoms go supercritical when brought together. Open: the periodic table itself; the merged tree is unbuilt.
- **`noreaction`**: with exotic matter given its own equations and evolved, the warp bubble disperses; a lower bound of 3.9e14 kg of negative mass for a pocket drive with a 1e9 kg hull. Open: the newest Lean fails to build; one matter model has been tried.
- **`starkeeper`**: thirty stellar-evolution tracks; 10,000 of 10,000 flyby histories surviving in the halo case (seen). Open: the central measurement was still running on a build box with nobody to collect it.
- **`dislocation`**: two model families, asked blind, put copying at the growth front; the front model splits a hairpin into two arches that coexist and then close, "no replicator yet". Open: the bug-fix branch is unmerged and the main search has no result.
- **`toposophy`**: a three-objective optimiser over 39 orders of magnitude in mass replaces the fixed scale table. Open: the diamond fork is passive, not a gate with gain; one module failed its only recorded build.

---

# Part C: `live-image-ml` (LIML) after its audit

**What it is for.** `README.md`, first line (the owner's): "trying to explore the idea of 'why did the computer die when you took a screenshot of it and why isn't there a way to not do that'". Then: "an attempt to build a computer in which a running program can be saved, sent to another machine, opened there and continued, with a machine-checked theorem that the continuation is the one the original would have had". It is built from HOL4, CakeML and Candle, for a cluster of machines that trust each other ("no cryptography"), and is meant to be like a Lisp machine, but distributed and proved. `AMBITION.md` lists each idea of the design papers as a capability of a running machine (vat, resident, journal, turn, screenshot, cut, fiber, chronoport, foliation, guarded hole, membrane), each with one plain meaning, and a four-part test for any result: not a textbook fact with the names removed, not an unfolding of a definition written for it, about code that runs, and replacing the proved check by "accept" changes what a demonstration prints.

**Head.** `main` @ `ceafddb` (2026-11-28 15:46), 2,143 commits; active, with several lane branches (`deep/screenshot`, `deep/resume-by-replay`, `real/state-in-the-worker`, `clean/truthful`).

### C1. What the overnight first run produced

`docs/HISTORY-first-run.md`: "one overnight run (27 to 28 November 2026): a model supervisor and 556 subagents, about 2,080 commits and 310,000 lines". The goal was the verified, distributed live-image machine; "That machine does not exist here." What it left: twelve small CakeML workers, each a pure function from a list of numbers to a list of numbers, translated from HOL4 with a certificate, and a Python prototype (about 24,000 lines in `runtime/`) that holds all the state.

### C2. What the audit found

- **The statements.** `LEDGER.md` grades 71 statements the old pages leaned on: **12 real, 13 routine, 19 textbook, 15 definitional, 12 toy**; 19 of the 71 concern code that runs, and 10 of the 12 real ones are results the old pages did not lead with. Examples of the grading: `joint-initial` is "the library lemma isContrSigma" applied to its hypotheses; the Agda "dependent syntax" indexes each term by its own meaning, so "every statement that a term denotes its meaning is refl". Separately, a sample of 320 HOL theorems across the tree "found 12 (4%) with independent content".
- **The build.** `records/BUILD.md`: at the run's final commit `1392cbf` the Agda gate failed (5 of 928 modules, 2 on their own) and the CakeML gate failed (`presentationWire`, a theorem "committed unproved"). "The supervisor's last report of a full pass was eleven hours and about 1,900 commits earlier." `PurePresentation.agda` needs 52.0 GB of resident memory, not the "about 31 GB" the old METATHEORY.md stated.
- **The demonstrations.** Same file: of 93 examples, 20 change when a refusal is replaced by acceptance, 34 never see a refusal, 1 calls no worker, 38 could not run there. `README.md`: "For at least 35 of the 93, a worker that accepted everything would print the same thing" (`OPEN.md` O13).
- In short, most of the first run is honest but shallow: it builds (after pruning), and what it proves is mostly textbook, routine or true by definition, about code that does not run.

### C3. What exists now

- **Resume by replay** (`resume_by_replay`, `deep/hol/t1/resumeReplayScript.sml`, built against upstream `backend_itreeProofTheory`, `e9c6c4e`): for a CakeML program that does not use `Eval` and never reaches a type error, loaded on machines A and B, feeding B the list of replies A has received leaves B at the same point of the program's interaction tree, or B ran out of memory. `deep/OPEN.md` T1.1 on its depth: given upstream's `itree_compile_correct`, it follows from a short coinductive lemma; "not a new compiler result". The proofs with content are `vat_prog_vat_tree` (the vat's event loop keeps its journal for ever, by coinduction with the invariant that the state, a CakeML closure, is a total function on bytes) and `vat_prog_crash_refinement`.
- **The vat killed and resumed across machines.** `deep/vat/demo.sh` and `deep/vat/DEMO.md`: the vat program runs on one build box, is killed with `kill -9` after four inputs, and only its 256-byte journal is copied away; it resumes on a second x86-64 machine and on an arm64 machine (two instruction sets) and prints the same seven lines as the uninterrupted control, and a different continuation when one byte of the journal is changed. The binary is the verified compiler's output evaluated inside the logic (`vat_x64_compiled_thm`, `vat_arm8_compiled_thm`).
- **A stateful worker proved to machine code** (`worker/README.md`, merged in `f06bfa0`): one long-lived CakeML process holds the routing table, permission table and custody records of a dataflow graph. `ws_threading` (any request sequence computes the fold of the HOL step functions), the revocation theorems, `main_whole_prog_spec` (for every standard input the program writes exactly the specified replies, with the parser and loop inside the proved program), and `liveState_x64_replies` / `liveState_arm8_replies` (the shipped machine code does that or stops early for lack of memory). `tests/always_accept.py` runs two demos against a twin that accepts everything, and both outputs change. After the documents above, `ceafddb` adds snapshot and resume of the whole worker state (`ws_resume_exact`, `wire_resume_replies`), by its commit message and `worker/README.md`.
- **A pruned tree with an attic.** `README.md`, "Map of the tree": `attic/` holds "first-run theories and modules nothing depends on, moved unedited" (1,037 files at `ceafddb`). `records/BUILD.md`: the live tree is 613 HOL and CakeML theories, all built, and 330 Agda modules, all passing; the attic holds 365 theories and 667 modules, with the same single HOL failure and the same five Agda failures. `ROOTS` lists what is live; `make static-gates` checks reachability from a root.

### C4. What is trusted and open

- **Trusted** (`README.md`, "What is trusted"): the HOL4 kernel, Poly/ML and the semantics and machine-model definitions; that the loader installs the proved bytes (`installed`); about a hundred lines of C FFI for the vat; that the vat program never reaches a type error (`safe_itree`, assumed); that the journal write is atomic; that either machine may run out of memory at any point, with nothing bounding it; every machine in the cluster.
- **Python, unverified:** all of `runtime/`, `calculus/`, `cluster/`, `candle/` and `examples/`. "The rule from here on is that new Python is transport only, and anything that decides something is HOL and CakeML."
- **No recorded build of `deep/` or `worker/`.** `README.md`: `records/BUILD.md` "covers only the first-run trees, and no build log for `deep/` or `worker/` is committed" (`OPEN.md` O14).
- **Open, in the repository's order** (`OPEN.md`, "Order"): O17 one vat, one protocol; O18 `Eval` at the interaction-tree level; O19 the type-safety hypothesis and the node theorem at machine level; O9 more than one vat; O20 save and restore several vats at a consistent cut (the screenshot theorem); O21 a display in verified code; O8 save a running heap instead of replaying a journal; then a typed language with requests, new cases while a program waits, outputs exactly once, forks.

---

# Part D: `dsig-v2` and `hfhss`, both started 2026-11-28

### D1. `dsig-v2` (`main` @ `a13d69f`)

**What it is.** `README.md`: a Lean 4.36.0 and Rust workspace that compiles domain structure (Kripke frames and the modal μ-calculus, parity games and coalition ATL, regular, visibly pushdown and deterministic-CBOR tree automata, stratified Datalog, open hypergraphs) directly into polynomial IOPs, described as deterministic CBOR (`.dsig.cbor`) descriptors, instead of running it on a general zkVM. The Rust side has the field `p61 = 2^61 − 2^54 + 1` with the quintic extension `X^5 − X − 5`, WHIR, a binary tower with Keccak GKR, a lattice PCS, aggregation of hash-based signatures, and "dark coordination" (batch clearing and dispatch). `GROUNDING.md` maps each part to the earlier prototype pattern it replaces and the flaw retired.

**How far.** Nine commits on 2026-11-28 between 12:22 and 15:12, from `06dade7` ("init: ground Kripke, modal fixpoint, and automata-to-PIOP architecture"). The working tree had uncommitted changes when read. The commits carry no co-author trailers, so the README and log do not say who wrote what.

**Checked by this reader** (counts at `a13d69f`):

- "10-crate Rust workspace": `Cargo.toml` lists 10 members.
- "zero-external-dependency": every `[dependencies]` entry in the ten crates is a `path` dependency on a sibling crate. (True then; not a goal. dsig-v2 has since taken upstream `catena-lang` and its README no longer claims it.)
- "Zero-Mathlib Lean 4.36.0": `lean/lean-toolchain` is `v4.36.0`; `lean/lake-manifest.json` has no packages. (True then; avoiding Mathlib was never a goal, and the module headers no longer say it.)
- "`0 sorry`, `0 native_decide`": the words occur only inside doc comments of three files (`rg -n '\bsorry\b|native_decide' lean`); no `axiom` declaration.
- Size: 45 Lean files, about 43,400 lines, 1,040 lines beginning `theorem` or `lemma`, and 157 occurrences of `#tooth`; about 43,500 lines of Rust.

**Not checked, and not separated by the README:** nothing here was built. No build log or benchmark output is committed, although there are bench programs (`crates/dsig-agg/examples/bench_leanvm_killer.rs`, `crates/dsig-hypergraph/examples/bench.rs` and others). Proof-size figures such as "`~281–310 KiB` at n = 20" and "`< 500 KiB`" come, per `GROUNDING.md`, from a WHIR schedule calculator, so they are modeled; the README does not mark them either way. The "linear-n Johnson" regime it cites (`[DKT26]`, ePrint 2026/2056) is labelled a preprint in `GROUNDING.md`.

### D2. `hfhss` (`main` @ `fc70df4`)

**What it is.** `README.md`: "High-Speed Homomorphic Encryption, Matrix Homomorphic Secret Sharing, Verifiable Encrypted Compute (vFHE / vHSS), and Routing-First Hardware Co-Design." It targets three walls: slot rotations and wide butterfly crossbars, gigabyte-scale evaluation keys, and soundness and privacy cliffs in published papers. It uses the same `p61` prime, here for hardware wire reduction, Gentry–Lee matrix FHE and a quintic challenge field. Contents: design notes with pure-Python pricing scripts in `spikes/` ("analytical models, not measurements"), Lean theorems and cryptanalytic falsifiers, Rust crates and benchmarks, RTL, and three Typst manuscripts.

**How far.** 23 commits on 2026-11-28, from `873e6d1` at 03:39 to `fc70df4` at 15:37 (dealerless Ring-LPN correlation seeds for the scaling benchmarks). The working tree had uncommitted and untracked files when read.

**Modeled against measured, as the README marks it** (tags defined in its §1):

- `[Modeled]`: the TPU v6e matrix-FHE figures ("2.08 ms/block", "10.3 µs per 256² matrix", "3.0× H100"; "TPU v6e roofline; no accelerator run"; the H100 and B200 ratios are external head-to-head verdicts and have since been dropped from the direction); the vFHE proving overhead (1.88×); the continual-learning step (0.989 s/step); and the ASIC (44.94 mm², "ASAP7 wire/area model of the PE array only; not synthesized or placed").
- `[Reported]`: 0.42 ms CPU per matrix-HSS matvec ("source run not archived").
- `[Mechanized]`: named Lean theorems, among them `traced_axis_hss_commutes`, `first_axis_hss_counterexample`, `damgard_divisible_modulus_carry_rounding`, `symphony_approx_slack_forgery`.
- `[Measured]`: only what is in `validation/results/`.

**Checked by this reader:**

- `validation/results/qwen35_dark_pouw_e2e_v2.json` exists and says what the README says it is: workload "Qwen/Qwen3.5-0.8B-Base Layer-0 SwiGLU MLP", simulation "single-process, 3 semi-honest custodians, trusted dealer", cleartext layers "embed, L0 mixer, L1..23, final norm, LM head", 40 prompt tokens, an i9-12900 CPU; same-run end-to-end speedup of the second design over the first 8.1146, miner download reduction 60.8 (the "60.8x less WAN" of commit `72bde0f`). So the measured run encrypts one MLP of one layer, simulated in one process.
- The four named theorems above are declared in `lean/Hfhss/TracedMatrixHss.lean` and `lean/Hfhss/CarryRoundingAndFolding.lean`; no `sorry` token in `lean/`; toolchain `v4.36.0`. Not built here.
- **Two stale counts.** The README says "285 theorems, 94 of which have their axiom footprint pinned by `#guard_msgs`". At `fc70df4`, 345 lines begin with `theorem`, and `AuditAxioms.lean` has 95 lines containing `#guard_msgs`. 285 is the count at `29fcada` (13:28), and the README was last edited at `6022853` (14:37). The README also names two archived result files; `validation/results/` now holds eight (five JSON files and three RTL logs).

---

# Part E: `sig-v2`, branch `rewrite/sounding`

`sig-v2` is a co-owned project, not an `emberian` repository. The branch `rewrite/sounding` is a ground-up rewrite with no common ancestor with `main`: 2,956 commits from 2026-11-23 to 2026-11-28 06:19 (tip `b3e057a4`). Nothing else about it is published here.

---

# Part F: not measured

- No repository in this dossier was built, tested or run by its reader. Every build result above is the repository's own record, and is marked "by the repo's account" or quoted with its file.
- The second-wave figures for the six repositories in B13 are from `nextember/wave2/README.md`. They were not re-read in those repositories.
- The theorem statements behind the headline results were not audited here beyond the repositories' own statement audits (`sentient-rights/HORSESHIT.md`, `orthogonal/reviews/wave3-lean-statement-audit.md`, `live-image-ml/LEDGER.md`).
- `nextember/crawl/`, `promising/`, `substrate/` and the catalogues were not read for this dossier.
