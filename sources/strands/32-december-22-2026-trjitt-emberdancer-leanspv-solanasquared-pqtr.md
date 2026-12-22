# Dossier 32 · 4 to 22 December 2026: `trjitt`, `emberdancer`, `lean-spv`, SolanaSquared, and Release After Consensus

**Window:** `2026-12-04` to `2026-12-22`. **Method:** direct read of each repository at the commit named beside it: READMEs, commit messages, Lean, Isabelle, Rust and C sources, and committed benchmark notes. Nothing was rebuilt or re-measured for this survey, so every time and throughput below is the repository's own, on the machine it names. Three Solana Devnet accounts were queried on `2026-12-22`, and that query is the one observation made here first. Uncommitted work is left out. Two repositories, `pqtr` and `pqois`, and one `zkml-research` commit were ahead of their public branches at survey time; those places are marked *(unpushed)*.

## What moved since Dossier 31, in one page

- **[`trjitt`](https://github.com/emberian/trjitt)** (`main` @ `34c18d7`) is new. It is a Solana bytecode (sBPF v0 to v3) JIT compiler written in Lean 4, for x86-64 and ARMv8-A, with theorems about the machine code it writes. On the x86-64 model the optimized image of mainnet's SPL Token program is covered in full: `3,644 / 3,644` blocks. Its backend contract, `VerifiedTarget`, has no instance yet on either processor.
- **[`emberdancer`](https://github.com/emberian/emberdancer)** (`main` @ `57e74a5`) is new: a fork of Firedancer with `trjitt` inside its sandboxed tiles. It replays 200 consecutive mainnet slots, 80 seconds of chain time, in `2.75 s` on 8 execution tiles against `10.88 s` for the Firedancer commit it forks, with all 200 signed bank hashes reproduced. It has never voted on a live network.
- **[`lean-spv`](https://github.com/emberian/lean-spv)** (`main` @ `c2a0fc5`) is new, and two days old: SPIR-V 1.6, structured control flow, subgroup execution and the Vulkan memory model in Lean 4, with theorems about the words of `.spv` files.
- **[`dregg-winter-workshop`](https://github.com/emberian/dregg-winter-workshop)** (`main` @ `7b2e50983`) absorbed most of the Dec 3 constellation as subtrees on Dec 5. Its new centre is **SolanaSquared**, a ledger that settles on Solana by a proof that a Solana program checks itself. That check has run in LiteSVM, a local simulator, and not on a public cluster.
- **[`pqtr`](https://github.com/emberian/pqtr)** and **[`pqois`](https://github.com/emberian/pqois)** are new: post-quantum threshold release tied to a consensus decision, and atomic commit between independent chains. The first is research code with Isabelle proofs. The second is designs, a paper and proofs; its README says "Nothing here is built yet".
- **Retired or closed:** the mid-December private-payments deployment on Solana Devnet, the relay and worker services behind it, and the `DRGWIBE1` threshold scheme, whose partial decryptions leak information about the master secret. The three Devnet programs of Dossier 31 were *not* closed (Part F).

---

# Part A: `trjitt` (`main` @ `34c18d7`), a JIT Compiler with Theorems About Its Output

**Repository:** [`github.com/emberian/trjitt`](https://github.com/emberian/trjitt) · Lean `4.37.0-rc2` · 431 commits since `2026-12-13`

### A1. What is proved

The last complete environment audit (`f8577ce`) covers `458` compiled modules with `94,678` declarations, of which `64,369` are theorems. Every theorem depends on Lean's three standard axioms only. There is no `sorry`, no custom axiom, no `bv_decide` and no `native_decide`. The tree has grown since: `694` Lean files under `Trjitt/` at the survey commit, which that audit has not yet been rerun over.

The instruction-set models were written by other people. ARMv8-A is `leanprover/LNSym`, x86-64 is Zellic's `x86-formal-verification-research`, both vendored at pinned revisions. The sBPF semantics are adapted from Anatoly Yakovenko's `lean-svm-jit`, which is also a baseline in the benchmarks.

The theorems speak about the bytes the production emitters write, from the C call to the return. If the reference interpreter halts, the native image returns with the same exit code, compute units, halt location and result.

| Compiled as | x86-64, SPL Token blocks covered | ARM64 |
| --- | ---: | ---: |
| Unoptimized | `3,546 / 3,546` | `3,546 / 3,546` |
| `Quick` | `3,546 / 3,546` | `1,810 / 3,546` |
| `Full` | `3,644 / 3,644` | `1,909 / 3,644` |

Coverage is all or nothing for a program, so the optimized theorems apply to SPL Token on x86-64 and not on ARM64. The counts are native evaluations of a checker that is proved sound; they are not kernel theorems themselves.

### A2. What the proofs caught

The README lists nine defects found in shipped code generation while proving it, each fixed with a regression test or a theorem. Three examples:

- `or64 r1, 0; jeq r1, 0` skipped its compare and branched on stale flags (`c0e65db`).
- Two equal public keys could compare unequal when one of them crossed a region boundary (`a1f6210`).
- A call into the second slot of an `lddw` cut its block in half, so a program that returns `ok` reported an overrun (`9600b15`, `9222cee`).

### A3. What is measured

- **Whole mainnet blocks.** 17 captured blocks replay to their signed bank hashes in all four compiler modes. On slot `482,653,434`, warm, one Zen 5 core, `full` cuts Agave's block execution from `124.66 ms` to `67.91 ms`.
- **Contention on one pool** (`docs/symbolic-pool-fission.md`). Swaps on one pool are normally one long critical section. The engine records how each swap depends on the pool's bytes and keeps only that dependence in order: `859,616` PumpSwap swaps per second on 16 virtual CPUs, `74×` in-order execution on one, with the same outcomes and account bytes. The model is proved (`ff56dce`); the C engine is tested against in-order execution. A reducer for concentrated-liquidity pools is proved and tested (`70fbc26`), and the split-execution engine does not call it.
- **Quotes on a GPU** (`docs/gpu-quote-library.md`). 16,384 variations of one call per batch, host to host on a Radeon RX 6750 XT: `1.78 M/s` for a PumpSwap swap with 7 cross-program calls, `2.29 M/s` for Whirlpool, `3.26 M/s` for Pump.fun, `3.84 M/s` for Raydium CPMM. These are independent quotes against one starting state, not swaps that follow each other.
- **Eight lanes at once** (`docs/avx512-native-simd8-jit.md`). The AVX-512 backend is `4.7×` faster than the scalar JIT on compute-dense code and *slower* on real token programs: `3.5×` slower on SPL Token's `TransferChecked`. Its instruction encoder has a proved round trip, except for byte swaps.

### A4. Someone else's measurement

Bastian Millan's block race replays 128 mainnet blocks inside Agave `4.5.1` on one core, with rules frozen beforehand. `trjitt full` at an older commit (`07b430f`) ran whole transactions `1.39×` as fast as Agave. The race's own engine, Fang, reached `4.38×`; its author calls it experimental and not yet proved. `trjitt`'s own documentation reports the result and points to it.

### A5. What is open

- No `VerifiedTarget` instance on either processor. `Trjitt/EndToEnd.lean` still takes one as a parameter.
- Cross-program invocation is outside the transaction theorems. A final-memory theorem exists on ARM64 only.
- The `Lazy`, `Compact` and eight-lane modes have component theorems and no whole-program one.
- The C, Rust and GLSL around the generated code is trusted and tested, not proved.

---

# Part B: `emberdancer` (`main` @ `57e74a5`), Mainnet Replay

**Repository:** [`github.com/emberian/emberdancer`](https://github.com/emberian/emberdancer) · fork of Firedancer at `dc59571` · begun `2026-12-21`

### B1. The replay

The workload is slots `482,658,242` to `482,658,441`: `136,961` transactions and `6.83` billion compute units, 80 seconds of chain time. It runs through the validator's real replay, execution, account and JIT processes, each in its own sandbox, on one 16-vCPU EPYC Genoa server. Accounts start in cache. Figures are medians of 5 runs, or 15 for the last row's final column.

| Execution tiles | Upstream Firedancer `dc59571` | `emberdancer`, first boot | Warm (stored native code) | With kept paths |
| ---: | ---: | ---: | ---: | ---: |
| 1 | `28.31 s` | `15.33 s` | `13.96 s` | `11.98 s` |
| 4 | `11.22 s` | `5.52 s` | `4.37 s` | `3.81 s` |
| 8 | `10.88 s` | `5.10 s` | `3.88 s` | **`2.75 s`** |

Every run, upstream's included, reproduced `200 / 200` signed bank hashes. `emberdancer`'s columns also use three JIT tiles on cores of their own. A later build took `2.56 s` (`2.53` to `2.69`) against `2.77 s` for the build in the table, four runs each on a day when the server was rarely quiet. That is 29 to 31 times the speed at which the chain produced these slots.

The clock covers block assembly, transaction signatures, the 200 finality certificates, execution, account hashing and the bank-hash check. It excludes network input, per-shred signature checks, the snapshot load, voting and block production.

### B2. Why locks were the limit

`docs/MAINNET_WORKLOAD_200SLOT.md` records what orders these transactions, and it explains why upstream gains 3% from its last four tiles:

- One proprietary market maker's program executes `43.3%` of the compute units and accounts for `76%` of the time on the critical path.
- Consecutive updates of that maker share a sequence number, two ring-buffer cursors and the fee payer's balance, and almost nothing else.
- Of `7,862` pool edges on the longest chains, `274` carry pool data that the later transaction reads. The rest is mostly arbitrage that finds nothing to do.

**Kept paths** are the answer: a recorder traces where every output byte comes from, and dependent transactions on known paths run as one unit and commit once. `138,404` path executions were checked against full execution with no difference. Nearly all of the gain comes from that one market maker's transactions.

### B3. Four changes, each with its own measurement

| Change | Commit | Before | After |
| --- | --- | ---: | ---: |
| Incremental BLAKE3 account hashing (`fd_lthash_tree`), one worker / eight | `4fcd00d` | `1,056` / `615 ms` | `353` / `137 ms` |
| Signatures eight at a time with AVX-512 IFMA, one core, `196,021` signatures | `8381a79` | `3.57 s` | `1.48 s` |
| Conflict graph built in parallel with a keyed account hash, per slot | `81c4b81` | `1.60 ms` | `1.09 ms` |
| Copy only the 4 KiB chunks written, tiles without kept paths | `57e74a5` | `4.21 s` | `3.47 s` |

The first three are in the block executor used by the harness. The commit for the first says that the validator's tiles take the same time as before. The last one is in the tiles. A further fix (`32deaa0`) gave the table that recognizes canonical token programs 64 sets of 4 ways, so two programs can no longer evict each other.

### B4. What is open

It has not run as a voting node. New execution paths are opt-in. The mainnet capture is described but not in the repository, so a stranger cannot rerun the headline from a clone alone. The C code around the compiler is differentially tested, not proved.

---

# Part C: `lean-spv` (`main` @ `c2a0fc5`), Theorems About Compiled Shaders

**Repository:** [`github.com/emberian/lean-spv`](https://github.com/emberian/lean-spv) · `MIT OR Apache-2.0` · Lean `4.37.0-rc2` · 20 commits, `2026-12-21` to `2026-12-22`

`lean-spv` formalizes the compute subset of SPIR-V 1.6 from machine-readable sources instead of prose:

1. **Binary format.** Opcode and operand tables generated from Khronos' `spirv.core.grammar.json`, and a codec with a proved round trip.
2. **Control flow.** Structured dominance, ported from Klimis and others (POPL 2023).
3. **Subgroups.** The SIMT-Step operational semantics of Chen and others (PLDI 2026), with undefined behaviour made explicit.
4. **Memory.** The scoped Vulkan memory model, from Khronos' Alloy model and Dat3M's `.cat` files, with data-race-freedom theorems and litmus tests.

On top of these, `Verify` decodes and lifts a binary inside the Lean kernel, so a theorem is about the file. Two shaders compiled by `glslc -O` are proved race-free and correct in every execution the model allows: a 64-word sum and an addition of partial LtHashes (`40e7779`). The compiler from structured sBPF programs carries its theorem down to the bytes (`c2a0fc5`, `compileSbpfBytes_vulkan_refines_sbpf`). For any subgroup size and any consistent execution, the host reads the final state of the sBPF machine.

**Limits.** That last theorem holds when the compiler returns bytes, and it returns them only if a proved checker accepts its own output. That the checker accepts every compiled program is tested, not proved. The input is *structured* sBPF, not arbitrary deployed programs. What a vendor's driver does with the shader is outside the model. The library reports no `sorry`, `axiom`, `bv_decide` or `native_decide`.

---

# Part D: `dregg-winter-workshop` (`main` @ `7b2e50983`)

**Repository:** [`github.com/emberian/dregg-winter-workshop`](https://github.com/emberian/dregg-winter-workshop) · AGPL-3.0-or-later · `3,641` tracked Lean files

On `2026-12-05` `dsig-v2`, `panzk`, `dreggference`, `hfhss`, `qsag`, `dragons-breath` and `keygate` were imported as subtrees, and `aikwua` lives here too. Their standalone repositories have barely moved since Dec 3. The workshop's README is dated `2026-12-17` and says of itself that "much of the newest work is typechecked and not yet run". Most of this part is newer than that sentence and should be read with it.

### D1. SolanaSquared

SolanaSquared is a ledger whose accounts are Solana accounts or accounts that carry their own verifier key. A batch of transactions becomes one proof, and a vault program on Solana settles it.

- **The kernel** (`1e1a4c460`, `157a4c416`). Whatever the proof backend, an asset's total changes only by what the vault took in less what it paid out (`solanaSquared_zero_inflation`). The proved step is a book of 16 regions. What the book cannot check, it leaves as named claims in a public digest.
- **Programs.** Token and System transfers enter as conservation steps with no bytecode run (`0ec00dd37`, `ade011f99`). Other sBPF programs are proved instruction family by instruction family, with their system calls and cross-program invocations (`9b48e5d00`).
- **Many orders on one pool** (`5d9f9e5bb`). A constant-product pool settles a batch of orders by one proof, whose theorem says that the net effect equals the transactions one after another. `1,024` orders take `0.57 s` on one core at 4 GHz, `542 KB`, at the 80-bit `Everyday80` target. Owners sign before anybody knows the price.
- **Nesting** (`6395a5c6f`, `847773819`). An instance can settle inside another one. Folding two batches of three actions into one proof took `77 s` and `19 GB`.
- **Wallets** (`830706395`, `b656f675b`). An account can be a quorum of ML-DSA-65 devices, with the signatures aggregated into one proof. The recorded size is `1,514` bytes per signature at 128 signatures, against `3,309` for one ML-DSA-65 signature. Checking a batch of 128 takes `42.9 ms`.

**Settlement on Solana.** The vault first trusted a committee's quorum (`ef9ba4748`). Now the Solana program checks the proof itself, over as many transactions as that takes, each below the compute limit (`fb1dc2adf`, `5071071b8`). At the `Common128` target over `GF(2^192)`, in LiteSVM:

| Batch | Compute units | Transactions | Proof |
| --- | ---: | ---: | ---: |
| 3 actions | `50.2M` | 60 | `194,064 B` |
| 21 actions | `58.0M` | 74 | `243,320 B` |
| 100 actions | `64.4M` | 88 | `289,440 B` |

The cost hardly depends on the number of actions, so a small batch is a poor bargain. In the first version three actions cost `114.1M` units by proof and `16.2M` by simply running them (`fb1dc2adf`).

Two later rules cover failure (`667021287`). The program establishes a batch's leftover claims from evidence, so that a corrupt committee cannot settle an unverified one. If the committee dies, `WIND_OUT` freezes the vault and lets every holder of the last settled ledger withdraw once. Claims of post-quantum wallets and gates, and programs that invoke others, are still refused on that route.

### D2. The `.zolean` kernel: checking Lean-style proofs inside a proof

`.zolean` proves that a dependent-type derivation checks, without showing it. On Dec 22 (`f303ebddc`) its conversion rule was found to be untyped, and the checker accepted a certificate of `False` in an environment with no axioms. The judgment is now typed, `Γ ⊢ a ≡ b : A`, in the specification, the checker and the emitted 24-region book. The old derivation is kept as a test that must fail. `zkLeanSemBook_regions_sound` says that an accepting run gives a proof term for its goal or a hash collision among its blocks. Of 676 standard-library names, 669 pass. That no certificate proves `False` is not proved: it needs a model.

The hiding prover's memory for a table of `2^35` bits fell from over `68 GiB` to about `13` and then `9.55 GiB`, with the proof unchanged (`3a2c517ba`, `b8ffa0497`).

### D3. The proof system underneath

| Result | Commit | What it says, and what it leaves |
| --- | --- | --- |
| PikkuFold receipt verifier in EVM bytecode | `ac23cb727` | If the compiled contract returns nonzero, the reference verifier accepts. No unproved hypothesis about the bytecode remains; the only machine condition is an empty stack. Security of the reference protocol is a separate matter. |
| Keccak-f[1600], all 24 rounds, by GKR | `f7d97c05b` | Soundness of the packed verifier's Lean transcription, with an explicit error. The Rust conformance test had not been run at that commit; it passed later the same day (`9bcd1715a`). |
| One-hot checks and shift/store routing (after Magnetar) | `024595ae5`, `9dd7ec822` | Two evaluations where there were three; routing with nothing committed. Sound and complete. |
| Proximity test by polynomial multipliers | `496b45afb`, `7b2e50983` | A test for Reed–Solomon rows with no proximity conjecture: 33 queries at rate 1/16 for `2^-128`, where the scalar test's Johnson-bound query term alone needs 64. What it certifies is a fraction `P/D`, not a codeword. |
| Spine soundness over coprocessors' own coins | `fc6c0e9f5` | Replaces a contract no sum-check could satisfy. The four slab coprocessors still have the older deterministic form. |
| Runs bound to the state they start from | `666a24656` | A run could settle under any `pre_root`; the new entry reads it. The hiding verifier's theorems do not cover this entry yet. |
| Confidential 64-bit transfers over `Ring71` | `36c92d1b7` | Conservation, noise bound and exact decoding, given successful extraction and honest registered keys. |

The README names what recursion still assumes: two of six premises, `resolve` and `resolve2`. Fiat–Shamir is not yet a stated hypothesis, and the native verifier is hand-written Rust.

### D4. Verifiable inference with something at stake

- **The prover.** `zkml-research` cut the 24-layer Qwen3.5-0.8B receipt to `19.5` to `19.8 s`, or `15.4 s` with masks prepared, at a `10.6 GiB` peak and with byte-identical output (`dee47eec`, *unpushed*). The earlier `212 s` was measured on another machine. Stated security is `128.8` bits quantum, and the per-round terms come from the literature.
- **The gate.** `9dd2d40bb`, `10895774d` and `66dc29dfa` implement ERC-8551, an Ethereum interface for actions that wait on an inference claim. The contracts are written in Lean and compiled to EVM bytecode. A payment was released on a real proof in one transaction of about `16.0M` gas, and a batch of eight claims takes `14.72M`. These runs are in the Jaune EVM, not on a public chain, and the network they prove is a small withdrawal screen, not Qwen.
- **Qwen on SolanaSquared** (`bd7db6723`). A SolanaSquared account can release a withdrawal on a receipt of the 24-layer model. The receipt is too large for Ethereum or Solana to check directly.
- **What the screen is worth.** `docs/notes/inference-receipts.md` says it plainly: the policy can make four requests and flags one of them, which "is a table a contract could hold". The window is 16 tokens. The same note compares the system with Lucid Computing's Sekisho, which proves a 400-billion-parameter model over 1,024 tokens.
- **Mixture-of-experts routing** (`f09b8ffcd`, `cef14202b`). A set of experts is exactly the router's top `k` when one threshold expert and its slacks check out, and 144-byte tensor commitments have certified sampling bounds. No mixture-of-experts model has been proved end to end with these.

### D5. Other machines

The RISC-V semantics used for lifting are now derived from the official Sail model: 62 instruction entries, each equal to the table's by reflexivity (`ec9c3b9de`). EVM work runs on a fork of **[`jaune`](https://github.com/emberian/jaune)**, the executable EVM specification by [`skbaek`](https://github.com/skbaek/jaune); the fork's three commits move it to Lean `4.37.0-rc2`, drop the Mathlib dependency and speed up jump lookups. **[`eth-mainnet-block-recordings`](https://github.com/emberian/eth-mainnet-block-recordings)** publishes fourteen Ethereum blocks with proofs of the state they touch. Two of the fourteen hold everything their execution reaches.

---

# Part E: Releasing a Secret When a Chain Decides (`pqtr`, `pqois`)

### E1. When a validator may publish its share

**[`pqtr`](https://github.com/emberian/pqtr)** (`dev` @ `98dafef`, *unpushed*; public `main` @ `756c413`) begins with a negative result. The natural design attaches a decryption share to a Tendermint precommit, under a key named by height and value. In a six-round execution, an adversary with `f` of `3f+1` validators and control of message timing collects every honest share for a value that is never decided. The honest validators follow the protocol throughout.

Two rules are safe. A share may ride on a vote if the key is bound to the round and the block, the voter is locked, and the threshold is exactly `2f+1`. Otherwise a validator releases only after it has itself decided. Both rules are machine-checked in Isabelle/CryptHOL for models of Tendermint and of CometBFT's locking rule. The theories, 29 sessions, are published in the workshop (`bb29f66bf`).

### E2. The constructions

| Crate or paper | What it does | Status and limit |
| --- | --- | --- |
| `pqtr-sched`, *Threshold Release Without a Ceremony* | No joint setup. Each member derives one ML-KEM-768 key per event from a 32-byte master secret, publishes a Merkle root, and releases a 64-byte seed. | Confidentiality machine-checked in the random-oracle model. A ciphertext grows by `1,120` bytes per committee member. |
| `pqtr-mpc`, *Stock ML-KEM Keys Without a Dealer* | A committee generates standard ML-KEM-768 keys in shared form, so senders use FIPS 203 unchanged. | `27.5 kB` sent per validator per key at `n = 100`. The packed `4.6 kB` variant is only partly machine-checked. The KEM is abstract in the proof. |
| `pqtr-tske` | Per-slot lattice keys that only `2f+1` validators can open. | Fewer colluders learn nothing only while at least `2f+1` validators deal. |
| `pqtr-c1`, *One Master Key for Every Future Block* | Threshold identity-based release for any identity. | The game hops are machine-checked; the rest is on paper. `7.2 MiB` received per validator per extracted key at `n = 100`. |
| `function-release-rs`, *A Clearing Price Without a Book* | An auction that opens the price and the number of orders, and to each trader its own fill. | `94` bytes per order on chain. One process plays every party. Preprocessing is analyzed on paper. |

The README is direct about the state of this work: "nothing here is audited, and several earlier versions were found broken".

### E3. Atomic commit between chains that do not trust each other

**[`pqois`](https://github.com/emberian/pqois)** (`dev` @ `932ef37`, *unpushed*; public `main` @ `76dd59d`) asks who has to be honest when two independent chains swap assets. In the paper's protocol the parties name a chain of arbiter instances. Correct participants never apply different outcomes if one arbiter is safe, and any disagreement yields transferable evidence against more than `f` members of one validator set. The price is that termination needs all arbiters live, and the paper proves that a trade of this kind is unavoidable.

Safety, accountability, the lower bound and termination without its time bound are checked in Isabelle/HOL, including committee hand-offs. Mechanizing it broke things: two theorems failed for instances that fork at a hand-off (`14d9675`, `d4b5bd8`), and the rules were changed. Relays, clocks and sealed payloads are not modelled, and there is no implementation.

---

# Part F: Closed, Retired, and Still Running

### F1. The mid-December payments deployment on Devnet

`74ff44ee9` closed the private-payments deployment that ran on Solana Devnet in December ("Pool5"): its verifier, its core program and its proving keys. The relay, sponsor and worker services were removed. The treasury went from `10.42` to `52.43 SOL`, so about `42.0 SOL` of test funds came back. Another `0.48 SOL` is stranded for good, because the closed core had no instruction to return it. An earlier verifier, holding `5.02 SOL`, was still open. The Plonky3-based payment crate and the matching Sepolia deployment were not retired by any commit read here; the crate is still in the tree.

### F2. The Dec 3 programs are still there

Dossier 31 described three programs on Solana Devnet. On `2026-12-22` all three were still deployed, with their program data in place: `dreggference-program` (`Dn9oFTTP…`), `dreggference-col-dispute` (`CRAoVPes…`) and `qsag-solana-sbf` (`9heTwnYu…`). The closing note says that nothing depends on the dispute court any more. New work has moved to the SolanaSquared vault, so these are best read as finished demonstrations.

### F3. `DRGWIBE1`

`DRGWIBE1` was a threshold scheme for releasing a key under a condition. It was retired on Dec 22 (`82b120b7d`, `6297f4f6f`) for three reasons recorded in its source:

- a seat's partial decryption gives away information about the secret-dependent term, which a test now demonstrates;
- its noise budget was never proved;
- it is not identity-based, whatever its name suggests.

It has no drop-in successor. `pqtr-c1` serves identities chosen by the sender, and per-ticket `pqtr-sched` keys serve deposits recorded on a chain. `pqtr-tske` covers neither case: it needs a committee of `3f+1` and is not identity-based. The bounded `SecGatedRelease` mode in the same file is not affected. Later the same day the retired code was deleted, and escrow release moved to committed `pqtr-sched` slot keys, which no theorem covers yet (`1d91db532`).

### F4. `qsag`

[`qsag`](https://github.com/emberian/qsag) (`main` @ `98878d53`) had one commit in this window, which makes its 80-bit bounds parametric in the tree height. A copy still lives in the workshop, whose qsag proofs and oracles were being repaired as late as Dec 22.

---

# Part G: Tools and Neighbours

- **[`pqtlsn`](https://github.com/emberian/pqtlsn)** (`main` @ `21429c9`): a notary for TLS 1.3 with post-quantum key exchange, where no single party holds the client's keys. It has notarized exchanges with live servers, so far with placeholder credentials, so the notarized answers are authentication errors. Research code, not audited. A 13-page paper is on Zenodo ([10.5281/zenodo.25151450](https://doi.org/10.5281/zenodo.25151450)).
- **[`lean-audit-kit`](https://github.com/emberian/lean-audit-kit)** (`b20f971`, 0.8.0): finds costly shapes in compiled Lean, vacuous hypotheses, definitions no theorem would notice changing, and one meaning written several times across projects.
- **[`lean-transport`](https://github.com/emberian/lean-transport)** (`6889301`, v0.4): repairs proofs after a definition changes, and reports theorems that survive a change they should not survive.
- **[`Diffo`](https://github.com/pae-labs/Diffo)**: a differential tester for Lean models, by Yifeng He and others at pae-labs. Ember contributed three commits, including stateful traces for 0.3 (`d15fe07`). The project counts 148 confirmed errors across 19 projects.
- **[`deodeflog`](https://github.com/emberian/deodeflog)** (`547d428`): defeasible deontic logic in Lean, a two-day experiment, archived on purpose. It includes a four-rule counterexample to a proposition of a 2013 paper.
- **[`cv`](https://github.com/emberian/cv)** (public `main` @ `b6238331`): a message bus for coordinating agents on several machines, and search that covers sub-agents. It is still untagged past `v0.19.3`.
- **[`tokeman`](https://github.com/emberian/tokeman)** (`c2cf944`, past `v0.5.0`): quota tracking for Claude Code, Codex and other coding tools. Two commits in this window.

---

## What would change these conclusions

1. **`trjitt`:** a `VerifiedTarget` instance for x86-64, with `EndToEnd.lean` applied to it.
2. **`emberdancer`:** the 200-slot capture published, so that somebody else can run the table; then a node that votes.
3. **`lean-spv`:** a theorem that the emitter's checker accepts everything the compiler produces.
4. **SolanaSquared:** one batch settled by proof on public Devnet, with its compute units beside the LiteSVM ones.
5. **`.zolean`:** a model of the kernel's type theory, and with it consistency.
6. **`pqtr` and `pqois`:** the current branches pushed, an outside reading of the release rules, and a consensus client that runs one of them.
