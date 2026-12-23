# Dossier 33 · 3 to 22 December 2026, Second Part: Aurora (`dwwn`), the Release Papers and Their Proofs, `pqtlsn`, Paid Encrypted Inference, and Smaller Repositories

**Scope**: what [Dossier 32](../../sources/strands/32-december-22-2026-trjitt-emberdancer-leanspv-solanasquared-pqtr.md) of the same day leaves out or treats briefly, for repositories with commits from 2026-12-03 to 2026-12-22. For `trjitt`, `emberdancer`, `lean-spv`, SolanaSquared, `.zolean`, the ERC-8551 gate and what was retired, read Dossier 32. The two surveys were made independently on December 22 from local clones without fetching. Here, theorem statements or committed measurement files were opened for the main claims, and nothing was built, proved or measured again. "Public" means that the local record of the public branch contains the work.

---

## 0. Executive Summary & Matrix

1. **The release papers.** [`pqtr`](https://github.com/emberian/pqtr) has seven paper drafts and ten crates. This part says, for each, what is machine-checked, what is measured and what is only on paper. None is deposited or externally reviewed. (§1, with [`pqois`](https://github.com/emberian/pqois) in §2)
2. **The rest of the monorepo.** Private payments and paid encrypted inference on test networks, proofs of Solana slots, a Lean-emitted passkey circuit, RISC-V lifting, and what the shared proof system assumes. (§3)
3. **Aurora.** [`dwwn`](https://github.com/emberian/dwwn), begun December 19, is a typed core language in Lean with a program logic, small verified compilers and a microkernel model. (§4)
4. **A notary for post-quantum TLS**, [`pqtlsn`](https://github.com/emberian/pqtlsn), in more detail. (§5)
5. **Smaller pieces**: `pvp`, `kindliad`, `soa-lean`, a clean-up of `graphplay`, and forks. (§6)

| Repository | Commits in window | Dates | Head read | Languages | Role and state |
|---|---:|---|---|---|---|
| [`dregg-winter-workshop`](https://github.com/emberian/dregg-winter-workshop) | 5,220, including imported history | 12-03 to 12-22 | `7b2e50983` | Lean 4, Rust, Isabelle | Proof system and applications; active |
| [`pqtr`](https://github.com/emberian/pqtr) | 483 (145 public) | 12-21 to 12-22 | `98dafef` | Rust, LaTeX | Post-quantum threshold release; active, unaudited |
| [`trjitt`](https://github.com/emberian/trjitt) | 431 | 12-13 to 12-22 | `34c18d7` | Lean 4, C, Rust | Verified Solana bytecode compiler; active |
| [`pqtlsn`](https://github.com/emberian/pqtlsn) | 361 | 12-08 to 12-17 | `21429c9` | Rust, Lean 4 | TLS notary; unaudited research code |
| [`pvp`](https://github.com/emberian/pvp) | 129, some unpublished | 12-05 to 12-08 | `3162c1a` (public) | Lean 4, Rust, Typst | Complexity-theory manuscripts; no commits since |
| [`dwwn`](https://github.com/emberian/dwwn) | 117 | 12-19 to 12-22 | `c6ab6c5` | Lean 4, C | Aurora; active |
| [`emberdancer`](https://github.com/emberian/emberdancer) | 56 by ember | 12-21 to 12-22 | `57e74a5` | C, GLSL | Firedancer fork; experiment |
| [`pqois`](https://github.com/emberian/pqois) | 45 (8 public) | 12-21 to 12-22 | `932ef37` | Markdown, Isabelle, Python | Design notes and one draft |
| [`cv`](https://github.com/emberian/cv) | 45 (35 public) | 12-21 | `b6238331` (public) | Rust | Session reader; active |
| [`soa-lean`](https://github.com/emberian/soa-lean) | 4 on `main` | 12-05 | `3dd0dac` | Lean 4 | Library |
| [`kindliad`](https://github.com/emberian/kindliad) | 29 | 12-06 to 12-07 | `fe34ec4` | Lean 4, Rust | Two-day build |
| [`graphplay`](https://github.com/emberian/graphplay) | 25 | 12-05 | `e9f894d` | Lean 4 | Library, cleaned up |
| [`dragons-breath`](https://github.com/emberian/dragons-breath) | 21 | 12-03 | `25ae66e` | Rust, Lean 4 | Continued in the monorepo |
| [`lean-spv`](https://github.com/emberian/lean-spv) | 20 | 12-21 to 12-22 | `c2a0fc5` | Lean 4 | SPIR-V semantics; active |
| [`lean-transport`](https://github.com/emberian/lean-transport) | 17 | 12-20 | `6889301` | Lean 4 | Tool |
| [`lean-audit-kit`](https://github.com/emberian/lean-audit-kit) | 13 | 12-15 to 12-20 | `b20f971` | Lean 4, Rust | Tool |
| [`sbpf`](https://github.com/emberian/sbpf), [`ar-lean-svm`](https://github.com/emberian/ar-lean-svm), [`jaune`](https://github.com/emberian/jaune), [`Diffo`](https://github.com/emberian/Diffo) | 10, 10, 3, 3 by ember | 12-13 to 12-21 | see §6.5 and Dossier 32 | Rust, Lean 4 | Forks |
| [`dreggference`](https://github.com/emberian/dreggference), [`hfhss`](https://github.com/emberian/hfhss), [`panzk`](https://github.com/emberian/panzk), [`llama-dark-pouw`](https://github.com/emberian/llama-dark-pouw), [`dsig-v2`](https://github.com/emberian/dsig-v2), [`keygate`](https://github.com/emberian/keygate) | 8, 4, 3, 3, 2, 1 | 12-03 | `d686b16`, `79a411e`, `efface7`, `10b5d7123`, `8d89362`, `575c201` | Rust, Lean 4, C++ | Continued in the monorepo |
| [`qsag`](https://github.com/emberian/qsag) | 2 | 12-03 to 12-12 | `98878d53` | Rust, Lean 4 | Continued in the monorepo |
| [`eth-mainnet-block-recordings`](https://github.com/emberian/eth-mainnet-block-recordings), [`deodeflog`](https://github.com/emberian/deodeflog) | 2, 1 | 12-19 | `7fd71cd`, `547d428` | Rust, Lean 4 | Data set; archived experiment |

---

## 1. Post-quantum threshold release: `pqtr` and its proofs (December 21 to 22, 2026)

A BFT chain can hold a decryption key for a future outcome and release it once that outcome is decided. That gives an encrypted mempool, a sealed auction, or any message meant to open only if a given block is final. The deployed schemes of this kind use pairings, which a quantum computer breaks. [`pqtr`](https://github.com/emberian/pqtr) (Rust, GPL-3.0-or-later, 483 commits in two days) is a set of alternative post-quantum constructions for the same task, with a consensus harness, prototypes and seven paper drafts. The machine-checked part lives in [`dregg-winter-workshop`](https://github.com/emberian/dregg-winter-workshop/tree/main/docs/papers/consensus-release/isabelle), in Isabelle/CryptHOL.

**What is public.** On December 22 the public branch of `pqtr` held 145 of the 483 commits (to `756c413`). Three papers (slot keys, lattice identity-based release, shuffle), every `DEPOSIT.md`, the crates `pqtr-bft`, `pqtr-net` and `pqtr-conformance`, the browser demo and the current versions of the other four papers were still unpublished. This section describes the working copy at `98dafef`, and links only to what the public branch held then. (On December 23 both `pqtr` and `pqois` were pushed in full; the drafts have since been consolidated, see `README.md`.) None of the code has been audited.

### 1.1 What is proved, measured or only designed

"Machine-checked" below means Isabelle/CryptHOL theorems about models, with a classical adversary and an abstract KEM that has ML-KEM's interface. No theorem here is about FIPS 203 itself: the separate session `isabelle-mlkem/`, which states the correctness and chosen-ciphertext theorems for the standard's transform, still leaves them unproved.

| Scheme | Machine-checked | Adversary | Measured | On paper or open |
|---|---|---|---|---|
| Release rules on consensus | An attack on the natural rule for every `f >= 1`; safety of two rules | `f` of `3f+1` validators, adaptive, scheduling the network | Schedules replayed in the Rust harness | Availability in time; other consensus protocols |
| Dealer-free ML-KEM-768 keys (`pqtr-mpc`) | Secrecy reduction with deviations and aborts; an abort names a faulty or late party, never an honest live one | Up to `f`, adaptive with erasures; the deviating set is fixed before each attempt | Bytes per key, `n` = 4 to 100 | A single theorem for the packed variant |
| Slot keys at threshold `2f+1` (`pqtr-tske`) | Generation composed with release after decision, to Module-LWE and Hint-MLWE in the random-oracle model | `f` adaptive, plus `f` honest-but-curious | Work per validator, `n` = 100 to 2,000 | The random-projection lemma |
| Threshold identity-based release (`pqtr-c1`) | Game hops, extraction state machine and share simulation, as separate theorems | `f` static | One run at `n` = 100 | The composed secrecy theorem |
| Committed key schedules (`pqtr-sched`) | Agreement, evidence soundness, secrecy with corruption after the ciphertext | See 1.3 | Sizes and times | Private key delivery |
| Clearing price | The real view equals the ideal view; correctness | `f` static and malicious, plus any traders | Traffic, one process | Preprocessing, channels, adaptive corruption |
| Shuffle | Nothing | Adaptive online, ideal preprocessing | Traffic, one process | All proofs are on paper |

### 1.2 The crates

- **[`pqtr-sched`](https://github.com/emberian/pqtr/tree/main/crates/pqtr-sched)**: release with no setup ceremony. Each member commits alone to a schedule of ML-KEM-768 keys, one per named future event; a sender picks any threshold formula over members and events. An encrypted share costs 1,120 bytes per member.
- **[`pqtr-mpc`](https://github.com/emberian/pqtr/tree/main/crates/pqtr-mpc)**: dealer-free generation of ordinary ML-KEM-768 keys, so senders use the standard's encapsulation unchanged. An aborted session is replayed in public to exclude the validator at fault. At `n = 100` a validator sends 27,519 bytes per key in sessions of 8 keys, or 4,617 bytes in the packed variant with 96 (`docs/MPC_BENCH.txt`).
- **[`pqtr-tske`](https://github.com/emberian/pqtr/tree/main/crates/pqtr-tske)**: per-slot Module-LWE keys that need `2f+1` validators to open, as many as it takes to decide a block. These are not ML-KEM keys. One validator's work per key is 0.064 s at `n = 100` and 1.308 s at `n = 2000` (`crates/pqtr-tske/research/tables.out`). Fewer colluders learn nothing only while at least `2f+1` validators deal.
- **[`pqtr-c1`](https://github.com/emberian/pqtr/tree/main/crates/pqtr-c1)**: lattice threshold identity-based encryption, with one master key for all future blocks and the decided block as the identity. The key part of a ciphertext is 74,400 bytes.
- **`pqtr-bft`** (unpublished): one Tendermint harness for all the schemes, written rule by rule from the published algorithm, with CometBFT's lock rule as a variant. Signatures are real; network, clock and storage are simulated.
- **`pqtr-net`** (unpublished): the same committee as separate processes over TCP. Consensus ran at `n = 100`. Key generation completed at 16 and 64; three attempts at 100 ended without a key (`docs/reports/pqtr-net.md`, December 22).
- **`pqtr-conformance`** (unpublished): runs the Rust beside code exported from the Isabelle models, input for input. Dispute blame, `pqtr-sched` decryption and the `pqtr-c1` mask pool are not compared yet.
- **[`pqtr-core`](https://github.com/emberian/pqtr/tree/main/crates/pqtr-core), [`pqtr-arith`](https://github.com/emberian/pqtr/tree/main/crates/pqtr-arith), [`pqtr-bench`](https://github.com/emberian/pqtr/tree/main/crates/pqtr-bench)**: shared hashing, signatures and transcripts; modular and binary-field arithmetic with AVX2 and NEON kernels; benchmarks.

The integration report of December 22 records every crate compiling and 852 fast tests passing at `b09becf`; heavy tests and mutation runs were not part of that run, and many commits followed.

### 1.3 The seven drafts

All seven are drafts, version 0.1.0. None has been deposited and none has had an external review; each `DEPOSIT.md` says so. Most were rewritten from a blank page on December 22. The summaries follow each draft's own abstract and its list of limitations.

1. **When May a Validator Release Its Share?** ([`papers/consensus-release`](https://github.com/emberian/pqtr/tree/main/papers/consensus-release), older draft public). Attaching a key share to a Tendermint precommit, under a key named by height and value, is insecure at every reconstruction threshold: in a six-round execution an adversary with `f` of `3f+1` validators and control of the schedule obtains every honest share for a value that is never decided. Two rules are safe. A share may travel with a vote if the key is bound to the round and the block, the vote is a locked precommit, and the threshold is exactly `2f+1`; otherwise a validator releases only after its own decision. For release after decision and `M` keys, the advantage is at most `M` times the KEM advantage plus `2^-147`. *Limits:* no model has a clock, so nothing is proved about when a key becomes available, and the CometBFT model is a hand reading of its source.
2. **Stock ML-KEM Keys Without a Dealer** ([`papers/threshold-mlkem`](https://github.com/emberian/pqtr/tree/main/papers/threshold-mlkem), older draft public). Dealer-free generation of ML-KEM-768 key pairs whose secret and error vectors have exactly the standard's distribution, with identifiable abort. *Limits:* only partial results are machine-checked for the packed variant; all validators of the measurements ran in one process.
3. **Slot Keys That 2f Validators Cannot Read** (`papers/tske`, unpublished). A linear key generation where every validator deals a short secret and the signs are chosen after the contributions are committed, so that a common random projection bounds the sum. This supports 2,016 validators, against 105 when each dealer is bounded alone. *Limits:* the `2f` is `f` adaptive corruptions and `f` honest-but-curious validators, for release after the decision.
4. **One Master Key for Every Future Block** (`papers/lattice-tibe`, unpublished). Threshold identity-based encryption from RLWE and NTRU, with distributed key generation, robust extraction, and evidence against every wrong share. It also proves that when shares are exact polynomial evaluations, the per-key randomness cannot be derived from a short shared state; each key therefore consumes a jointly dealt mask, 7.2 MiB received per validator at `n = 100`. *Limits:* static corruption; the machine-checked parts are not composed into one theorem.
5. **Threshold Release Without a Ceremony** ([`papers/silent-release`](https://github.com/emberian/pqtr/tree/main/papers/silent-release), older draft public). The committed schedules of `pqtr-sched`: a release is a 64-byte seed that anyone can check against the commitment. All who decrypt a ciphertext get the same result even if it was malformed on purpose. As an encrypted mempool for Ethereum it claims every requirement stated by Herold except bandwidth. *Limits:* the machine-checked secrecy under late corruption covers a single challenge ciphertext; nothing is proved about private key delivery.
6. **A Clearing Price Without a Book** ([`papers/clearing-price`](https://github.com/emberian/pqtr/tree/main/papers/clearing-price), older draft public). A committee computes the price of a uniform-price batch auction from secret-shared orders, opens only the price and the number of orders, and returns to each trader their own fill. By the draft's measurement each validator sends 0.78 MB per batch (100 validators, 1,000 unit orders, 256 price levels, one process). *Limits:* any `f+1` validators who pool their shares can read every order undetected; and when no bid exceeds any ask, the price equals the highest bid.
7. **Shuffling Shamir Shares with Public Matchings** (`papers/shuffle`, unpublished). A committee permutes shared items by a switching network with public random matchings; 61 layers bring 4,096 items within `2^-40` expected total variation distance of uniform. Each validator sends 28 MB with 100 validators and 32-byte items, in 189 message rounds. *Limits:* all proofs are on paper, and rounds are counted, not timed.

### 1.4 The Isabelle development

[`isabelle/ROOT`](https://github.com/emberian/dregg-winter-workshop/blob/main/docs/papers/consensus-release/isabelle/ROOT) lists the sessions. The statements below were read in the theory files on December 22; the definitions beneath them were not all unfolded.

- **`Consensus_Models`**: `round_free_binding_exposes_all_general` and its CometBFT and line-by-line counterparts ([`consensus_models/Runs_Results.thy`](https://github.com/emberian/dregg-winter-workshop/blob/main/docs/papers/consensus-release/isabelle/consensus_models/Runs_Results.thy)) exhibit, for groups of any size `f`, a reachable state with one honest validator decided on one value while every validator is corrupt or has precommitted the other.
- **`Threshold_MLKEM_Release`, `MPC_Adaptive`, `MPC_Active`**: `release_secure` bounds the release game by the number of keys times the KEM's chosen-ciphertext advantage; `core_adaptive_secure` keeps that bound when the keys come from the protocol; `core_active_secure` adds deviating parties and up to `κ+1` attempts at a cost of `2M(κ+1)` over the size of the check field. `abort_names_faulty` says an abort excludes someone and never an honest validator with a live view ([`mpc_active/Abort_Blame.thy`](https://github.com/emberian/dregg-winter-workshop/blob/main/docs/papers/consensus-release/isabelle/mpc_active/Abort_Blame.thy)).
- **`TSKE_*`, `FO_Transform`**: `tske_e2e_sealed_while_undecided` bounds the composed game for slot keys; `fo_cca` is a general random-oracle bound for the transform those keys use.
- **`C1_Release`**: `scheme_to_hyb6_rlwe` bounds the move from real releases to a uniform challenge by NTRU, RLWE and sampling terms, taking the step from Hint-RLWE to RLWE from the literature as an assumption.
- **`Function_Release`**: `malicious_private` states `REAL = IDEAL` for the clearing price, with ideal preprocessing and private channels.
- **`Consensus_Release_A`**: `agreement`, `evidence_sound` and the secrecy theorems for committed schedules, ticketed lanes and sum-only release.

### 1.5 Research directories, including negative results

`research/` holds Python models, Rust prototypes and design notes. Two record mostly negative results: [`tprf-ibe`](https://github.com/emberian/pqtr/tree/main/research/tprf-ibe), where a proposed shortcut fails at the first release and only a synchronous variant survives, and [`algebraic-timelock`](https://github.com/emberian/pqtr/tree/main/research/algebraic-timelock), which concludes that algebraic time locks are no fairer to ordinary hardware than a hash chain, whether built from isogenies or from lattices. The others are prototypes of the clearing auction, the shuffle, an encrypted mempool over a toy chain, silent-setup variants, and earlier key-generation designs. The [`c1-nonce-matrix`](https://github.com/emberian/pqtr/tree/main/research/c1-nonce-matrix) report calls its own proof a sketch with one hole.

---

## 2. `pqois`: participant-chosen trust between chains (December 21 to 22, 2026)

[`pqois`](https://github.com/emberian/pqois) (45 commits; 8 on the public branch on December 22) holds design notes for a post-quantum system of many independently governed BFT instances, in which each participant chooses whom to trust. Its README says that nothing is built. The public part is a twelve-part [landscape survey](https://github.com/emberian/pqois/tree/main/docs/landscape), prior-art notes and the [design notes](https://github.com/emberian/pqois/tree/main/docs/design). Fixed positions in those notes: every agreeing set tolerates fewer than a third Byzantine members, nobody is sampled into a committee, and nothing depends on staking a token.

**Who Must Be Safe for an Atomic Step?** (`papers/atomic-commit`, unpublished; draft 0.1.0, no external review) concerns an exchange across BFT instances when a whole instance may be corrupt. The participants name a chain of `m` arbiter instances and check every finality certificate themselves, also across validator-set changes. In plain Isabelle/HOL, with perfect signatures and hashes:

- *Agreement* (`theorem_3_agreement`): two participants that stay "steady" (the model's condition on validator-set changes) never apply different outcomes if one arbiter is anchored correctly, for transactions without the exit option.
- *Accountability*: a disagreement yields evidence that names, at every arbiter, more than `f` misbehaving members of one validator set.
- *Termination* (`termination_whatever_others_do`): if every arbiter is safe and live, a safe and live participant that has locked its object reaches an outcome whatever the others do. The time bound is on paper only.
- *Lower bound* (`theorem_11_tradeoff`): if agreement needs `s` safe arbiters and termination needs `l` live ones, then `m < 2l` and `2(m - l) + 1 <= s`. The draft shows every such pair is achievable.

The proof work found the first termination claim false when a participant forks at a validator-set handover; the protocol gained a confirmation step. Any participant can still force a failure, with nothing to show who did, and there is no implementation. Most runs of the explicit-state model use the variant without confirmation.

---
## 3. `dregg-winter-workshop`: one repository for the proof system and what uses it (December 3 to 22, 2026)

[`dregg-winter-workshop`](https://github.com/emberian/dregg-winter-workshop) (AGPL-3.0-or-later; Lean 4 and Rust, with GLSL, TypeScript and Solidity) took in `qsag`, `hfhss`, `dreggference`, `dragons-breath`, `dsig-v2`, `panzk`, `keygate`, `aikwua` and the GPU worker of `llama-dark-pouw` on December 5. Work on those lines has continued there, and the standalone repositories stopped, all but `qsag` on December 3. At `7b2e50983` (December 22) the history dated since December 3 has 5,220 commits, 2,559 of them on December 17 alone; the count includes histories imported on December 5. History was rewritten on December 17 to drop generated files, so older commit hashes, including the heads in Dossier 31, are not on its public branch.

Its README calls it a workshop: parts have run on public test networks, parts are theorems waiting for a first run, and parts are research that nothing depends on. That README is dated December 17 and is already behind the code in the places noted below. Nothing here has had an external audit that this survey could find.

| Directory | Commits touching it | What it holds |
|---|---:|---|
| `dsig-v2/` | 1,850 | The hash-based prover over binary fields, a prover for elliptic-curve signatures, recursion, GPU kernels, and their Lean |
| `dreggference/` | 1,610 | Payments, paid encrypted inference, Solana and Ethereum verifiers, wallet and web app |
| `panzk/` | 1,332 | The semantic zkVM, passkeys, witnessed web calls, Solana slot receipts, SolanaSquared |
| `solana-lift/`, `rvlift/` | 221, 68 | Lifting deployed Solana and RISC-V programs to circuits, with theorems |
| `hfhss/`, `dark-pouw/`, `dragons-breath/` | 143, 32, 33 | Encrypted inference, its GPU worker, and droplet computing |
| `consensus/`, `qsag/`, `identity/`, `keygate/` | 68, 56, 42, 30 | Chain capture and replay, threshold custody, delegated authority, the secrets broker |
| `onion/`, `activities/`, `aikwua/`, `tee-verify/`, `veil/` | 27, 16, 14, 7, 3 | Onion transport, generated control programs, meter telemetry, attestation checks, protocol models |

A commit can count in several rows.

### 3.1 The proof system and what it rests on

The main prover commits to one table of bits, argues about it with sum-checks over 64-bit binary-field words, and opens it with a hash-based scheme. There is no trusted setup. The current record of parameters is [`docs/notes/hyperparameters.md`](https://github.com/emberian/dregg-winter-workshop/blob/main/docs/notes/hyperparameters.md) (audit of December 17, limits added December 18, last edited December 21): one opening of `2^26` bits at 128 classical bits runs from 524 KB at rate 1/2 to 182 KB at rate 1/64, one Zen 5 core. On December 22 the on-chain profiles moved to rate 1/64 with 44 queries (`Common128`) and 66 (`Everyday80`).

What a proof is worth depends on named assumptions. The Lean soundness of the opening is conditional on a cited proximity theorem (`CWYZ26_AffineBaseFoldSound`). The conversion to quantum adversaries is a cited formula, not a theorem. The recursion theorem was carried on December 17 by two assumed premises out of six; a later theorem derives them from narrower assumptions about extraction, which remain assumptions.

The theorems relate to running code in three ways, and the difference matters when reading any claim below:

1. *Lean compiled and linked into the program*: the authorization decisions of `identity/`, the receiver for Solana slot and span receipts, and parts of the opening verifier.
2. *Lean that emits what Rust loads*: circuits, the zkVM's instruction "books", lifted programs. The theorem is about the emitted object.
3. *Lean models of a protocol whose verifier is written in Rust*: the zkVM's own verifier and the Solana settlement program of Dossier 32.

### 3.2 Payments and paid encrypted inference (`dreggference/`, `hfhss/`)

A buyer holds the prompt, the tokens, the nonlinear layers and the keys; a worker multiplies encrypted activations by public weights and is paid per checked answer. The worker sees sizes and timing. The chain sees the deposit and the collection, and has no evidence that the model ran correctly.

- **Test networks.** Private transfers and paid encrypted tokens ran on Solana Devnet and on Ethereum's Sepolia. The Solana deployment was **closed on December 22** (Dossier 32, F1); the monorepo README, dated December 17, still lists it as deployed. The Sepolia contracts are recorded as unchanged, which was not checked on-chain here. The repository's operations note calls its Sepolia purchase of December 16 "a subsidized test service": collecting the fee cost more than the fee.
- **Payment proofs on Ethereum.** In a local EVM on December 17, a transfer cost 11,120,302 gas and a withdrawal 8,616,828 ([`osaka.json`](https://github.com/emberian/dregg-winter-workshop/blob/main/dreggference/crates/dreggference-p3/osaka.json)). That these proofs hide the payment is checked by a screen before release and is not proved. The combined opening estimate for a transfer is 105.7 bits, and the crate's README says that under the workshop's own `Everyday80` accounting the figure would be 41.72 classical bits. Neither payment profile is certified.
- **Speed.** Encrypted inference is far from practical on this hardware: 404.4 s per token for a 2-billion-parameter model on a Ryzen AI 9 HX PRO 370, about 18,700 times slower than plain inference on the same GPU ([`dreggference/README.md`](https://github.com/emberian/dregg-winter-workshop/blob/main/dreggference/README.md), December 15). A later path in a different setup produced five tokens in 76.4 s with synthetic funding, leaving out public routing and live deposits.
- **A 27-billion-parameter run** matched clear execution on all 1,280 projection calls and gave the same five tokens, after 475.68 s of preparation; one run on a shared machine.
- **Privacy theorem.** `stream_reins_pire_ind_cpa_two_hop` ([`StreamReinsPireGame.lean`](https://github.com/emberian/dregg-winter-workshop/blob/main/hfhss/lean/Hfhss/StreamReinsPireGame.lean)) bounds an adversary's advantage by four RLWE advantages, in an abstract model of the scheme. The default parameters are estimated at 96.3 classical and 84.2 quantum bits, with 116.0 KiB uploaded per row; Dossier 31's 54.0 KiB belongs to an older parameter set.
- **Court for a wrong product.** Added December 22 and run only in a local simulator: one Solana transaction judges one output of a matrix product an operator signed. `honest_gemm_not_convicted` ([`SingleHopRoundingAndHiddenScale.lean`](https://github.com/emberian/dregg-winter-workshop/blob/main/dsig-v2/lean/Dsig/Infer/SingleHopRoundingAndHiddenScale.lean)) proves that an output within the rounding contract is never convicted, for any order of additions. That a real GPU kernel meets the contract is an assumption.
- **Inference receipt.** A verifier for a 24-layer Qwen3.5-0.8B receipt (2.49 MB) runs in 0.11 s on one AMD Genoa thread ([`docs/notes/inference-receipts.md`](https://github.com/emberian/dregg-winter-workshop/blob/main/docs/notes/inference-receipts.md), December 22). No public chain checks it; the note says that needs a recursive step.

### 3.3 The semantic zkVM and proofs about Solana (`panzk/`, `solana-lift/`)

The zkVM's instruction set is a "book" of word programs compiled from Lean instead of a processor, and regions not taken cost nothing. `book_hidden_trace_sound` ([`SemVmHiddenBookSound.lean`](https://github.com/emberian/dregg-winter-workshop/blob/main/panzk/lean/PanZk/Zkvm/SemVmHiddenBookSound.lean), December 22) says that whatever table a prover commits, either the trace read from it follows the book or the modelled verifier accepts on at most a small fraction of its coins. It is about the Lean model of the verifier and assumes a correct opening.

- **Slot and span receipts.** One receipt covers a mainnet slot's certificate, proof of history, signatures and state transition: 4,067,496 bytes at `Everyday80` for slot 482,658,308. A span of three slots under one certificate takes 7,924,443 bytes, by commit messages of December 21 and 22. `receive_span_sound` ([`SpanReceipt.lean`](https://github.com/emberian/dregg-winter-workshop/blob/main/panzk/lean/Solana/SpanReceipt.lean)) gives a chain of bank states from the held parent hash to the certified one, or a SHA-256 collision. `span_is_execution` ties that to a formal model of the Solana runtime, assuming a trusted checkpoint and less than 20% faulty stake. The model is not the validator binary.
- **A real transaction.** `tx66_commit` in `solana-lift/` shows the runtime model executing transaction 66 of mainnet slot 482,625,338 with exactly mainnet's recorded changes, taking admission, account loading and two program certificates as hypotheses.
- **Passkeys.** The P-256 half of the passkey proof is now a circuit emitted from Lean, and the hand-written one was deleted. Current sizes are 172,732 bytes at `Everyday80` and 269,840 at `Standard128` ([`PASSKEY.md`](https://github.com/emberian/dregg-winter-workshop/blob/main/panzk/docs/PASSKEY.md)), replacing the 198.9 KB and 335.0 KB of Dossier 31. No timing for the whole new proof is recorded. The proof system is post-quantum; the P-256 signature it vouches for is not.

### 3.4 RISC-V, signatures, authority and the rest

- **`rvlift/`** lifts RISC-V guest programs to circuits. `plan_sound` ([`PlanSound.lean`](https://github.com/emberian/dregg-winter-workshop/blob/main/rvlift/lean/RvLift/Arx/PlanSound.lean)): if the expansion succeeds and every instance and memory access holds, the machine started from the ELF halts with code 0 and the stated output. `run_is_sail` relates its machine to the official Sail RISC-V model under stated conditions; user and supervisor modes and atomics are not covered. A 1,500,090-instruction Fibonacci guest proved in 0.1094 s on one core, a transparent proof of a very repetitive program.
- **Signature batches in `dsig-v2/`.** All 1,110 Ed25519 signatures of one Solana slot prove in 0.60 s warm on a GPU (commit of December 18). Batches of ML-DSA-65 signatures in one lattice opening followed on December 22.
- **`identity/`** holds Authmesh, now the only verifier for grants: its decisions are compiled from Lean, and the separate token formats of `keygate` and `qsag` were deleted on December 17.
- **`qsag/`** moved its capabilities to Authmesh, cut proof-checking time, and compares its Rust schedule with the certified Lean one. The standalone [`qsag`](https://github.com/emberian/qsag) had two commits (December 3 and 12), the second making its Lean bounds parametric in tree height.
- **`dragons-breath/`** gained separate worker processes and a networked condenser. A SmolLM2-135M run with 32 local workers, 3 silent and 2 corrupting, caught 39,060 bad answers and blamed no honest worker ([README](https://github.com/emberian/dregg-winter-workshop/blob/main/dragons-breath/README.md), December 8). Its README also says that with too many corrupt devices an honest one can be blamed.
- **`consensus/`** captures chain data for replay. Jaune, the Lean EVM, re-executed recorded Ethereum block 26,651,203 offline and agreed with every receipt and the state root (commit subject, December 17).

---

## 4. Aurora (`dwwn`): a typed core language with proofs down to small machines (December 19 to 22, 2026)

[`dwwn`](https://github.com/emberian/dwwn) (**Aurora**; AGPL-3.0; 117 commits from December 19, `c6ab6c5`; about 359,000 lines of Lean 4.37.1) is a typed core language in Lean, with an evaluator, a program logic, a rewriting engine, compilers for small verifier programs, a circuit prover, and a model of a capability microkernel called Aul4. Many of its architecture chapters describe intended work.

**What one can write, check and run today.** `aurora% { … }` inside Lean elaborates to a typed term that tracks exact use of resources and public or hidden data ([`docs/SURFACE.md`](https://github.com/emberian/dwwn/blob/main/docs/SURFACE.md)). An evaluator, `evalSem`, runs any such term in Lean. For a narrow fragment (public 64-bit words, bindings, resolved memory) a compiler emits a word verifier. Separately, the `aurora-compile` command takes a JSON or binary statement and emits C99, WebAssembly, Solana sBPF, EVM or SystemVerilog. No file was found that carries an `aurora%` program all the way to the Solana or EVM back ends, and there is no standalone source-file compiler.

**Main theorems** (statements read December 22):

- `evalPublic?_noninterference` ([`Syntax.lean`](https://github.com/emberian/dwwn/blob/main/Aurora/Core/Syntax.lean)): two environments that agree on public inputs give a term with a public result the same checked evaluation.
- `compileWordVerifier_sound` ([`VerifierCompile.lean`](https://github.com/emberian/dwwn/blob/main/Aurora/Surface/VerifierCompile.lean)): when compilation succeeds and the meter suffices, the emitted checks accept exactly when the source evaluates to the claimed word.
- `checkProg_sound` ([`ProgRefine.lean`](https://github.com/emberian/dwwn/blob/main/Aurora/Lithium/ProgRefine.lean)), for the program logic, Lithium: a checked triple holds for every machine whose owned memory satisfies the precondition and every disjoint frame, with termination within the meter.
- `verifyAurmBundle_sound` ([`AuroracMicro.lean`](https://github.com/emberian/dwwn/blob/main/Aurora/MicroKernel/AuroracMicro.lean)): an accepted certificate yields a conversion between the two decoded terms. A separate C checker is compared with it on random tests, not proved. By default a bundle names its own endpoints, so a caller must state the goal to check a particular claim.

**Targets.**

| Target | Theorem | Outside check in the repository |
|---|---|---|
| Solana sBPF v3 | `compileVProgLiveSlots_total`: well-scoped 64-bit programs within stated limits compile and return the right verdict on the mounted machine | LiteSVM scripts |
| Cancun EVM | `compileEvmStack_sound`: with enough gas and bounded calldata, the mounted EVM returns the source verdict | Py-EVM scripts |
| C99, WebAssembly | Soundness for models of execution; text printing and real compilers are outside | Compile-statement script |
| SystemVerilog | Soundness for a cycle model | Two emitted primitives |

RISC-V is an input here, not an output: a table of RV64 instructions, written in this repository, lowers to core terms.

**Aul4**, the kernel model. One transition function covers system calls, exits, time and page walks. `kernelRun_preserves` ([`Preservation.lean`](https://github.com/emberian/dwwn/blob/main/Aul4/Kernel/Preservation.lean)) keeps the kernel invariant over every event list. `revoke_ends_derived_run` ([`Authority.lean`](https://github.com/emberian/dwwn/blob/main/Aul4/Kernel/Authority.lean)) says that after a live endpoint capability is revoked, no later sequence of events lets any thread look up a capability from that epoch or its descendants. `kernelRun_slidingWindow` ([`Schedule.lean`](https://github.com/emberian/dwwn/blob/main/Aul4/Kernel/Schedule.lean)) bounds the processor time charged to a scheduling context in any window of one period by its budget. These are theorems about a Lean model. The C fast path is a hand port tested against it, with no refinement theorem and no measured cycle count.

**Circuit proofs.** `aurora-prove` and `aurora-verify` handle sparse circuits over `GF(2^192)` and are marked experimental. The repository's own [audit](https://github.com/emberian/dwwn/blob/main/docs/CIRCUIT_APRF_AUDIT.md) (December 20, note added December 21) says the four-query profile it measured does not establish 128-bit security, that the quantum step is an assumption, and that hiding of the joint view is not proved. The separate `soundness/` package proves Reed–Solomon and folding facts about the executable code with Mathlib; they do not yet compose into one security theorem.

---

## 5. `pqtlsn`: a notary for post-quantum TLS (December 8 to 17, 2026)

[`pqtlsn`](https://github.com/emberian/pqtlsn) (361 commits, `21429c9`; Rust, Lean 4, JavaScript) notarizes TLS 1.3 connections whose key exchange is ML-KEM or the X25519 hybrid. A prover and one notary, or a prover and a quorum of notary seats, jointly act as the TLS client, so no one party holds the client's keys. The key that opens the server's response is released only after the response ciphertext is committed. The result is a receipt signed with ML-DSA-87.

**What a receipt says.** To anyone who has the seats' public keys: a server holding the certified key for this name completed the handshake, and this response ciphertext was fixed before the prover's side could hold the key. It attests ciphertext; a reader learns the text only if the prover discloses the released secret. It does not say that the prover ran no other session.

**Assumptions and limits, by its README.** The "authenticated" evaluation core prevents both a forged receipt and reading the response before committing to it. The cheaper "asymmetric" core prevents forgery, but a cheating prover can look and retry without getting a receipt. Session resumption is not protected against peeking. Server certificates are still almost always signed classically.

**Proved in Lean** (statements read December 22): a one-time chosen-ciphertext bound for the KEM with keys derived as TLS 1.3 derives them ([`KeySchedule.lean`](https://github.com/emberian/pqtlsn/blob/main/lean-games/PqTlsnGames/KeySchedule.lean)); that ML-KEM decapsulation on two to five shares equals the standard's decryption when no coefficient leaves the rounding margin; and that whole circuit stages compute their specification. Not proved: the composed protocol, garbling, oblivious transfer, or X25519.

**Measured**, by the paper's Table 6 (December 13, two parties, live servers): 1.62 s and 27.7 MB for `www.google.com` with the asymmetric core, 3.01 s and 124.3 MB with the authenticated one. The four live exchanges in that table returned `200 OK` from public Google and Cloudflare pages. No exchange carrying a real credential has been recorded, and the README's older times differ.

**`sol-pqtlsn`**, in the same repository, is a separate set of Solana programs that ask an HTTPS API a question and extract the answer on-chain. Six programs were deployed to devnet on December 13; none is on mainnet.

**Status.** Unaudited research code: "Do not rely on it for anything of value." A paper dated December 13 carries the DOI 10.5281/zenodo.25151450; the record itself was not opened for this survey.

---

## 6. Other new work

### 6.1 `pvp`: catalytic and quantum computation (December 5 to 8, 2026)

[`pvp`](https://github.com/emberian/pvp) (129 commits; the public `dev` branch is at `3162c1a`) holds three manuscripts, a poster, a Rust engine and a Lean development about the boundary between classical, catalytic and quantum computation. A catalytic machine may borrow full memory that it must return unchanged. It does not claim to settle P against BQP.

The README says its first paper proves `PromiseBQL ⊆ PromiseCLP`. The public Lean proves the arithmetic core, that a bounded-error acceptance gap is equivalent to an exact integer comparison. The paper's own argument was not checked here, so the inclusion should be read as a manuscript claim. No commits since December 8.

### 6.2 `kindliad`: an independent Kindelia (December 6 to 7, 2026)

[`kindliad`](https://github.com/emberian/kindliad) (29 commits, `fe34ec4`) is a Lean 4 specification, proof suite and Rust node for the protocol of [Kindelia](https://github.com/kindelia/kindelia), a small proof-of-work computer with hash-based one-time signatures. The compiler from the contract language to a register-level intermediate code preserves the outcome and value, and the remaining work whenever the program does not run out (`evalIr_lowerFile_eq_evalDefFromFar`, [`Lower.lean`](https://github.com/emberian/kindliad/blob/main/Kindliad/Machine/Lower.lean)). Emission of machine code from that intermediate code is tested, not proved, and the common-prefix theorem for the chain assumes a "typical execution". Nothing found shows a running network.

### 6.3 `soa-lean`: anthropics and program equilibrium (December 5, 2026)

[`soa-lean`](https://github.com/emberian/soa-lean) (`3dd0dac`) is a Lean library on algorithmic probability, anthropic reasoning, embedded agency and program equilibrium, begun from Stuart Armstrong's Stream of Observations Assumption. Its main December result is `outcomeCDEPA_open_problem_10`: for every large enough budget, an explicit agent that searches bounded Peano proofs cooperates with one benchmark agent, defects against another, cooperates with itself and is never exploited. The repository presents this as resolving Open Problem 10 of Critch, Dennis and Russell (2022). No outside confirmation was found. A second version, with a single proof checker, assumes Pudlák's bounded-consistency theorem.

### 6.4 `graphplay` after a clean-up (December 5, 2026)

[`graphplay`](https://github.com/emberian/graphplay) (25 commits, `e9f894d`) formalizes equitable partitions of graphs and quantum walks in Lean 4 with Mathlib. The day's work removed 23,318 lines and added 3,950: modules whose statements did not say what their names claimed were deleted, and the README was rewritten to match the theorems that remain, in 127 modules.

### 6.5 Forks around Solana (December 11 to 21, 2026)

- [`sbpf`](https://github.com/emberian/sbpf) (fork; 10 commits by ember, two of them unpublished) adds `trjitt` as a selectable backend to the Solana virtual-machine crate. `trjitt`'s guide now points Agave users to its own adapters instead.
- [`ar-lean-svm`](https://github.com/emberian/ar-lean-svm) (fork of Asymmetric Research's executable Lean model of the Solana runtime; 10 commits by ember on December 17) extends the test harness to replay captured mainnet blocks.
- [`lean-Solana-client`](https://github.com/emberian/lean-Solana-client) (fork) carries a branch with a faster just-in-time compiler and lemmas about its shorter encodings and merged bounds checks, and three branches with replay fixes. Whether any was proposed upstream was not checked.
- One `trjitt` result to read beside the speedups in Dossier 32: in a cold 16-slot catch-up the stock engines won, since compiling cost more than it saved. Agave alone took 3,499 ms on one core, 3,838 ms with `Lazy` and 36,248 ms with `Full` ([`docs/mainnet-full-validator-bench.md`](https://github.com/emberian/trjitt/blob/main/docs/mainnet-full-validator-bench.md)).

---

## 7. Corrections to earlier text in this repository

- **Where the work lives.** `dragons-breath`, `dreggference`, `qsag`, `hfhss`, `llama-dark-pouw`, `panzk`, `dsig-v2`, `keygate` and `aikwua` have continued inside `dregg-winter-workshop` since December 5. Dossier 31 and older rows describe the standalone repositories.
- **Recursion and Fiat–Shamir.** Dossier 32 follows the monorepo README of December 17: two of six recursion premises assumed, no stated Fiat–Shamir hypothesis, a hand-written native verifier. Newer code has moved past that text in part. `CyclePool.tree_residual` derives all six premises from narrower extraction assumptions, the parameter record names a conditional `opening_fs_sound`, and much of the opening verifier is compiled Lean. The remaining assumptions are listed in §3.1.
- **Passkey proofs.** 198.9 KB and 335.0 KB describe a circuit that has been deleted. The current sizes are 172,732 and 269,840 bytes.
- **`StreamReinsPIRe` upload.** 54.0 KiB at `Everyday80` belongs to an older parameter set; the current default is 116.0 KiB.
- **`dragons-breath`.** The run Dossier 31 describes was a simulated 48-device fleet. The December 8 figures above come from separate local processes.

## 8. What this survey did not establish

- No build, proof check, test or benchmark was run. Theorems were read as statements; most proofs, and many definitions beneath them, were not read.
- Timings and sizes given with a commit date come from commit messages, and many were taken on shared, loaded machines.
- The live state of test-network contracts, websites and DOIs was not checked.
- The novelty claims of the paper drafts were not checked.
- Uncommitted work in several repositories is left out.
