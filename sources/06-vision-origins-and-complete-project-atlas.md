# Dossier 06: The Vision, Lineage Since 2013, `redregg` & `aidev` Archaeology, Swarm Engineering Methodology, & Complete Project/Microsite/Poster Atlas

> **Primary-Source Scope & Verification Note**: Every claim in this dossier is locked to primary sources across `/Users/ember/dev/*` and `/Users/ember/src/*`, with exact repository paths, file line numbers, git commit SHAs and dates, verbatim Lean 4 / HOL4 / ACL2 / Rust / JSON-LD definitions, and prompt/session citations from `aidev` (`docs/synthesis/*.md`, `docs/projects.md`, `docs/ledger.md`, `docs/claude-md-stratigraphy.md`, `docs/digs/coordination.md`) and `cv` transcripts. Ember's words in §1 are checked against the raw prompt corpus (`aidev/raw/corpus/`) and session transcripts, not against the synthesis documents. Per Ember's biographical boundary rule, work at Hellas is referenced solely as brief biographical context and no Hellas repository or code is attributed as Ember's open property.

---

## 1. The Vision & Lineage (2013–2026)

### 1.1 The Continuous Thread

Since 2013, through systems languages, a verified microkernel, zero-knowledge cryptography and the 2026 dregg family, ember's work has pursued one question, which this notebook states as: **how to build a capability-secure, mathematically verified computing substrate where mutually distrusting human and machine minds can inhabit shared state and cooperate as peers without surrendering sovereignty to a host.**

Every sentence quoted as ember's in §1 was checked word for word against ember's recorded prompts in `/Users/ember/dev/aidev/raw/corpus/` (cited `aidev <family> #N`: line N of `<family>/prompts.jsonl`, with that file's local date and time) or against a session transcript (cited by session id and UTC time). Text a model wrote is labelled as a model's or a document's.

```mermaid
flowchart LR
    R["Rust (2013-2015)<br/>Original author of rustdoc<br/>rustc maintainer, This Week in Rust<br/>Mozilla intern, 2014"] --> ROB["seL4 & Robigalia (2015-2017)<br/>rbg.systems: persistent, distributed OS on seL4<br/>l4v internship at UNSW, 2016"]
    ROB --> MINA["O(1) Labs / Mina (2018-2021)<br/>Founding architect<br/>Systems, networking, consensus"]
    MINA --> BS["breadstuffs (2026-02-05)<br/>Macaroons + biscuits<br/>begun as ~/elide/oauth"]
    BS --> PV["persvati (2026-02-19 to 02-24)<br/>Persistent vats, vats as Mina accounts<br/>ZK macaroons"]
    PV --> SV["svenvs (2026-05-15)<br/>A self-verifying, self-improving<br/>Place for an AI to live within"]
    SV --> PYANA["pyana (2026-05-19) -> dregg (05-26)<br/>Dregg2 Lean 4 metatheory<br/>Lean-emitted STARK circuits"]
    PV --> PYANA
    HEL["Hellas (2025, biographical context only)"] -.-> PYANA
    PYANA --> MINI["minidregg / fn / delvetalk / nanodregg (Aug-Oct 2026)<br/>Objective Bend (Core4) & Spween<br/>ACL2-verified fn<br/>nanodregg 12-law kernel"]
```

1. **Rust (`2013–2015`)**:
   - Ember, on 2026-12-07 (Claude Code session `4356db05` in `/Users/ember`, 18:58 UTC), on where the line begins:
     > *"i'd say i started in 2012 with my work on rust ("we need better languages if our infrastructure is going to survive AI hackers"), extends to my work on robigalia/sel4, then worked on and built mina, hehe."*
   - Ember corrected the year later the same day (same session): *"2013 actually not 2012 then. my bad!"* The line is dated from 2013 throughout this notebook.
   - Ember's own account of the Rust years, written for their website on 2025-11-07 (`aidev rest #314`, `~/ember.dev`):
     > *"I was a Rust contributor 2013-2015, wrote rustdoc, renamed int to isize, rustc maintainer, started TWiR interned at Mozilla participating in the std stabilization."*
   - On rustdoc, 2026-02-18 (`aidev elide #2456`, `~/elide/docgen`): *"i was the original author of rustdoc (written all by hand before llms, while i was in highschool, ha)"*. On the compiler, 2026-03-05 (`aidev elide #4972`): *"i helped developed rust's name resolution algorithm."*

2. **Undergraduate Mathematics & Proof Engineering on `l4v` / `seL4` at UNSW (`2016`)**:
   - Ember's undergraduate advisor was Christino (Tino) Tamon: *"I'm just trying to elaborate Tamon's (my undergrad advisor!) work as far as I possibly can.."* (`aidev rest #5202`, 2026-06-01, `~/dev/graphplay`). `graphplay`, the 2026 Lean formalization of equitable-partition quotients of quantum walks, began from *"my initial impetus was simply, "tino tamon's work deserved to be formalized""* (`aidev rest #5432`, 2026-06-09).
   - In 2016 ember worked on **`l4v`**, the Isabelle/HOL proof of the **seL4** microkernel, at UNSW. In ember's words (`aidev rest #314`, 2025-11-07):
     > *"I interned in 2016 on https://github.com/sel4/l4v, learning Isabelle from some experts, learning the ins and outs of the details of the proof, LARPing as a grad student  at UNSW for 8mo. I substantially overhauled their translator from Haskell to HOL specs"*
   - On Gerwin Klein: *"(i'm not actually a phd student anymore, but gerwin really was my advisor)"* (`aidev elide #8252`, 2026-03-18); *"i'm going to show this to my mentor (gerwin klein)"* (`aidev dregg #2447`, 2026-06-13, `~/dev/breadstuffs/metatheory`).
   - On Gernot Heiser and Gerwin Klein, 2026-07-02 (`aidev dregg #4242`, `~/dev/DreggNet`, about the verified network engine `drorb`): *"i worked on l4v, worked with ramana kumar on some cakeml, etc. ... i'm from the gernot heiser school of "there is no reason for it to be slower than the laws of nature will allow" and i'm from the gerwin klein school of "there is no reason we cannot reason about challenging queries""*.
   - Three habits of `l4v` recur across the dregg repositories a decade later (this notebook's reading):
     1. **Layered refinement** (`Abstract` $\to$ `Executable` $\to$ `Code`): prove safety/invariants on the clean relational spec, refine to an executable deterministic step function, and compile/extract without a hand-written twin.
     2. **Explicit environment & threat assumptions**: never hide cryptographic or hardware assumptions inside vacuous `True` hypotheses.
     3. **Capability-based authority**: no ambient authority; every state mutation requires an explicit, unforgeable capability handle.

3. **`Robigalia`: Stretching seL4 Capabilities Across a Network (`2015–2017`)**:
   - *"I eventually got distracted by seL4 in 2015, and redirected my energies towards trying to build https://rbg.systems."* (`aidev rest #314`); of the `l4v` year that followed: *"https://rbg.systems came out of this era."* Robigalia was a Rust userland and operating-system design on `seL4`, worked out with eternaleye and others in the `#robigalia` IRC channel; the word **bushel**, Robigalia's unit of objects sharing one badge and one allocation pool, was coined there on 2016-10-26 (`~/f/znc/moddata/log/cmr/freenode/#robigalia/2016-10-26.log`).
   - What it was for, as ember explained on 2026-05-29 (`aidev dregg #1424`, `~/dev/breadstuffs`):
     > "Hah, I already HAVE told you the dregg2 vision! It was robigalia: taking the sel4 cap system and "seeing how far it can be extended across the network." ... Robigalia was a persistent, distributed operating system idea (described as "vaporware") designed for *developers* to be able to confidently collaborate on untrusted projects and stuff in a global network without worrying their machine would get hacked"
   - The same morning: *"this whole exercise has been a dialectic in construction, with software artifacts as side effect, of me trying to communicate an idea i had in 2015.."* (`aidev dregg #1414`). Of pyana, on 2026-05-21: *"it seems like pyana is the networked/distributed aspect of robigalia after all:)"* (`aidev dregg #346`).
   - On 2026-10-19 (session `7c10f132`, 21:40 UTC, `~/dev/breadstuffs`; the nanodregg CHARTER dates it 10-21):
     > *"breadstuffs is where our whole system we built lives and we've been splintering out into these sideprojects (mini, nano) for diversity and continued focused exploration while the whole breadstuffs system waits there to be either resumed or truly-composted into the "next version of robigalia" (or something like that)."*

4. **Founding Architect of `Mina Protocol` at O(1) Labs (`2018–2021`)**:
   - *"i worked at O(1) labs on hard zk tech 2018-2021ish"* (`aidev rest #6710`, 2026-08-12); *"i was one of the founding architects of mina lmao, i don't need to import another chain just because."* (`aidev dregg #126`, 2026-05-20).
   - Ember's account of the role (`aidev rest #314`, 2025-11-07):
     > *"I was an engineer at o1labs.org and did the greenfield buildout of Mina, i was the main one responsible for the systems level aspects of the ocaml (maintaining the annoying native builds across mac/lin, eg), fixing our misunderstandings of jane street’s stuff, networking, consensus (a succinct zk-efficient proof of stake with sliding window adapted from Ouroboros)."*
   - What carried into dregg, in ember's words: *"OHHHHHHH you definitely need to reference Mina's CallForest and zk stuff here."* (`aidev elide #2755`, 2026-02-19, `~/elide/persvati`); *"i think in an intervat world, each vat would basically be a mina account? i actually don't know. a "more decentralized-than-mina decentralized mina" is basically the shape of this omniruntime."* (`aidev elide #2785`, 2026-02-20); "dude this is what i ALWAYS wanted at O(1) Labs implementing mina. it was nice having snarky as a DSL, but it just *was not the same as something grounded in logic*" (`aidev dregg #7778`, 2026-07-22).
   - Mina's `CallForest` became Dregg's `Turn` (a tree/forest of capability invocations settled atomically by a single recursive proof). In July–August 2026, the `breadstuffs` metatheory work formalized **Kimchi and Pickles in Lean 4** (`Dregg2/Crypto/Pickles/`, `Dregg2/Circuit/Kimchi*.lean`) and registered a Lean-synthesized wrap verification key on Mina devnet (transaction `5JvPhT5DkyrhjEEn85ccCqfe38LZy14NTtRbzczLdK2eELjAAm2V`, block `543252`, with 40/40 public-input words agreeing at every slot; earliest `breadstuffs` commit naming the block: `5d16fcd6e`, 2026-07-28; see [`dregg-posters/POSTER-BRIEFS-2026-08.md`](file:///Users/ember/src/dregg-posters/POSTER-BRIEFS-2026-08.md#L86-L100)).

5. **Biographical Context: `Hellas` (`2025`)**:
   - Ember's own line on why they worked with Hellas, 2026-07-12 (`aidev dregg #6024`, `~/dev/DreggNet`): *"i worked with hellas.ai because of their catgrad compiler that will someday let transformer/other circuits be compiled to zk"*.
   - *(Note: All Hellas repositories remain strictly external biographical background and are excluded from Ember's open project atlas.)*

6. **Capability Tokens and Persistent Vats inside the Elide Runtime Tree (`Feb – Mar 2026`)**:
   1. **`breadstuffs` (begun `2026-02-05` in the worktree `~/elide/oauth`, renamed `breadstuffs` on `2026-02-07`)**: Macaroons, biscuits, croutons, "garlicbread" encrypted tokens, and a Datalog authorizer. Its first prompt, 02-05 05:58: *"we do want our runtime internally to be entirely capability structured."* (`aidev elide #1591`); the rename, 02-07: *"(we just renamed this from ~/elide/oauth to ~/elide/breadstuffs, ensure any path references in .git get fixed, idk if there even are any)"* (`aidev dregg #1`). The former employer never held rights to this work; ember's designs and documents from it are ember's to describe.
   2. **`persvati` (`2026-02-19` $\to$ `2026-02-24`)**: "Persistent vats" (CapTP/ERights + durable SQLite/LMDB snapshots + content-addressed code + Macaroon/Biscuit capability invocation), built on top of the breadstuffs tokens on the night of 02-19, then reworked on 02-22 into Cells, Nodes and Bridges (*"This needs to be a DISTRIBUTED OS, remember."*, `aidev elide #3192`) and renamed "Capsule" on 02-23 (*"Capsule, fine."*, `aidev elide #3437`). Ember's brief for it on 02-20: *"please, we need to write out a description of persvati as an "runtime for autonomous aigents" into persvati-doc.md."* (`aidev elide #3071`). From March the name belonged to ember's 24-core Linux ThinkPad (*"ssh persvati to run anything on our LAN linux thinkpad- 24 cores"*, `aidev elide #3694`, 02-28).
   3. **Two design ideas from ember's day job (March 2026)**: in the employer's runtime repository (`elide-dev/WHIPLASH`, checked out as `~/whiplash`), ember designed a single-loop completion-queue reactor (the CQ: one event loop for timers, sockets, files and worker threads) and drove an attempt, Chronicle, to extract TLA+ specifications from the Rust code rather than hand-write models of it. That code belonged to the employer and is not part of this atlas. What carried forward are the designs and the lesson, in ember's words: *"I hate all this untrustworthy handwritten crap, we need to either extract a meaningful specification directly from the program, or we need to abandon our attempt at assurance at all."* (`aidev elide #7895`, 2026-03-17); *"gaps in the verifier or gaps between the real-impl and the modeled-impl are ... common, fatal, and only avoidable using sound, trustworthy techniques."* (`aidev elide #7850`); and, of the CQ, on 2026-07-08: "i really really am extremely proud of the original cq and if we do ANYTHING less than **actually improve on it** with our new drorb/lean code, i'm going to cry" (`aidev dregg #5095`). The CQ's design reappears in `DreggNet`'s verified reactor and `nanodregg`'s single deterministic `Host/Loop.lean`; the extraction lesson reappears in the June 2026 Lean-first rules.

7. **`svenvs`: A Place for an AI to Live Within (`2026-05-15`)**:
   - First commit `7d09492` (2026-05-15 21:26 -0400, ember-authored with a Claude co-author trailer): *svenvs: self-verifying, self-improving Place for an AI to live within*. The phrase is ember's: typed the same evening as an answer in Claude Code session `61398580` (message 1067, 2026-05-15 23:52 UTC, `~/dev/candle`): *"Remember, we're trying to build a self-contained, self-verifying, self-improving Place for an AI to live within inside"*. Earlier that day: *"By the way --- are we able to start laying out the scaffolding for this? It can be something like ~/dev/svenvs"* (`aidev rest #4037`), and later *"formally verified self-upgrading self-verifying agent confinement"* (`aidev rest #4109`).
   - An untrusted inhabitant acts through a verified policy envelope whose own verified prover (Candle) gates every self-modification, up to the proof checker; by 2026-11-01 it carried a Löb reduction through a frozen reference checker and a CakeML binary that upgrades its own compiler in place ([Dossier 08 §1.2](file:///Users/ember/dev/whatember/sources/08-october-november-2026-stratum.md)).
   - Ember named it as a starting point of pyana on 2026-05-24 (`aidev dregg #1113`, `~/dev/breadstuffs`):
     > *"This project looks like a privacy blockchain but it started from ~/dev/svenvs, ~/elide/persvati (the first prototype of the "persistent vat interface" capability model) and my former work as a founding mina architect, seL4 kernel enginer and L4.verified verification engineer, and rust language developer"*
   - And of the relation between the two, the same night: "svenvs would do *proofs about pyana* i think not the other way around?" (`aidev dregg #1114`). Four days earlier ember had set the integration aside: *"And yeah let's also abandon the svenvs integration. It's cool and i'm glad we now know it'll be possible, but it's also a distraction (and kinda long-horizon)"* (`aidev dregg #173`, 05-20).

8. **`pyana` $\to$ `dregg` (`breadstuffs`) $\to$ `minidregg` $\to$ `fn` $\to$ `delvetalk` & `nanodregg` (`May – Oct 2026`)**:
   - **`2026-05-19` (`pyana`, commit `3d0d0bfaf`, authored 05-19 20:45, committed 05-20 15:25)**: Imported into `/Users/ember/dev/breadstuffs` as a 22-crate, ~70k LOC Rust workspace for *"distributed object-capability authorization with ZK proofs"* (the commit's subject; `pyana-core`, `pyana-zk`, `pyana-vat`, `pyana-captp`, `pyana-bend`, `pyana-nock`).
   - **`2026-05-26` (renamed `dregg` — "Dragon's Egg", commit `8a2e15d3b` "pyana->dregg")**: Named after Robert L. Forward's 1980 hard-SF novel *Dragon's Egg* (where cheela civilization on a neutron star lives a million times faster than humans), alongside Greg Egan's *Diaspora* / *Schild's Ladder* ([`dregg.md`](file:///Users/ember/dev/aidev/docs/synthesis/dregg.md#L24-L28)).
   - **`2026-05-29` (`Dregg2` Lean 4 metatheory launched)**: "Dragon's Egg had  a beautiful genesis, but it is now time for us to treat it as  raw material to work with and rebuild *under and through*, and not just layer upon." (`aidev dregg #1391`); followed on `2026-06-08` by the rule that the Lean is the implementation (`@[export]` C-ABI functions called by the Rust node) and on `2026-06-11` by the **Lean-Authored AIR Law** (circuits emitted from Lean with mechanized spec-to-satisfiability theorems).
   - **`2026-08-06..07` (`minidregg`, commit `e6a32c4c3`)**: Spawned as a clean-sheet Lean 4 + Rust rebuild ("Mini") around **Objective Bend (Core4)**, **Spween**, **Generic Simplex** consensus, and **Zoe** offer safety: *"A full expression of the impetus towards a proof-native semantic computer."* (`aidev dregg #9349`, 2026-08-06). It kept its role as the construction home in the 2026-09-29/30 bake-off (`claudesplosion` `bakeoff/VERDICT.md`; strand 09 §4.2).
   - **`2026-09-18` (`fn`, commit `0ce45c82d`)**: Spawned as an ACL2 ("industrial strength logic") + Rust clean-sheet verifiable agent-collaboration and versioned-filesystem/messaging node (`16,911` commits, `37,317` ACL2 `defthm`/`defthmd` theorems). Ember, 2026-10-01: *"this thing is going to be part of the foundational orthogonal persistence in the rest of the system"* (`aidev dregg #11012`).
   - **`2026-10-03` (`redregg`, commit `44d1b505e`)**: Created as the research and design archaeology repository to recover every design intent, replay choicepoints, and synthesize `breadstuffs`, `minidregg`, and `fn`.
   - **`2026-10-08` (`delvetalk`, commit `adda16ec`, & the Drain-and-Freeze)**: Ember froze the `minidregg` swarm to rethink coordination and software complexity (`RETRO-20261008.md`), while extracting `delvetalk` (durable programmable objects in Objective Bend + Spween). `minidregg` resumed on 10-16.
   - **`2026-10-16` (`nanodregg`, commit `d2ea0a7`)**: Ember launched the 12-law single-writer verified kernel rebuild (`nanodregg`), achieving a whole-tree `GREEN` standing verdict within 45 hours (`2026-10-17 15:24Z`) and growing to `6,703` Lean theorems (`SIZE.md`) with zero `sorry`, zero `#guard`, and zero `partial def`.

---

### 1.2 Philosophical & Technical Pillars of The Vision (In Ember's Words)

#### Pillar 1: Authority is an attenuable, proof-carrying token, and every act is a turn
- In ember's words, from the first token work to pyana:
  - *"we do want our runtime internally to be entirely capability structured."* (`aidev elide #1591`, 2026-02-05)
  - *"Are we basically able to attest/prove to the offchain execution of semi-arbitrary graphs of object-capability interactions."* (`aidev dregg #738`, 2026-05-23)
  - *"The macaroons/biscuits were the very first component i ever designed/implemented, cell programs became later, and now they are ... referencing each other beautifully, it seems?"* (`aidev dregg #1211`, 2026-05-24)
- The one-line formula preserved in `breadstuffs/HORIZONLOG.md` (line `17203`) and [`NANO-VS-BREADSTUFFS-20261018.md`](file:///Users/ember/dev/redregg/work/NANO-VS-BREADSTUFFS-20261018.md#L59-L61) is a model's, not ember's: *"a turn = the exercise of an attenuable proof-carrying token over conserved state, leaving a receipt"*. Its earliest occurrence found is in text by a model ("the non-dreggon") that ember pasted into a prompt on 2026-06-20 (`aidev dregg #3008`).
- In `redregg/intent/foundations-intent-model.txt` ([lines 9–28](file:///Users/ember/dev/redregg/intent/foundations-intent-model.txt#L9-L28)), this is traced to the marriage of object-capabilities (seL4 / Robigalia / Macaroons / Biscuits) with zero-knowledge receipts (Mina's `CallForest`):
  - A capability is not an ACL row on a server; it is a cryptographic value that can be **attenuated** offline by appending caveats/predicates (`Pred`) and **exercised** in a `Turn` that consumes pinned state cells (`Entry.live cell ver`), records use-once nullifiers/versions, conserves value (`admit_value`), and emits a publicly verifiable receipt.
- Authority must also create, not only narrow. Ember, 2026-05-30 (`aidev dregg #1528`): *""monotonic narrowings forever" rules out important dynamical classes of capability manipulation .. right ? powerbox patterns and stuff like that. do we have third party introductions and stuff like that?"*

#### Pillar 2: Prove the turn, not the machine; prove boundaries, not interiors
- In ember's words: "I'm kinda imagining that this pyana project will be an agent-centric disaggregated mina where zkps are an *affordance offered for when useful/needed*...." (`aidev dregg #86`, 2026-05-20); *"y'all keep reaching for cells like they are atomic but they aren't, the hash linked data they attest to transformations over are the atomic things. :)"* (`aidev dregg #4056`, 2026-06-30); and minidregg's founding brief, *"A full expression of the impetus towards a proof-native semantic computer."* (`aidev dregg #9349`, 2026-08-06).
- The site's design notes, [`dregg-site/DESIGN-NOTES.md`](file:///Users/ember/dev/dregg-site/DESIGN-NOTES.md#L7-L11) (`2026-07-19`; authorship of the prose not established), put it as:
  > **"dregg is a proof-native semantic computer. Programs state what an act means; specialized proofs check that meaning; faithful receipts bind the program to exact state; recursive composition turns unlike meanings into one history."**
- And in the Conceptual Laws of the same file ([lines 44–60](file:///Users/ember/dev/dregg-site/DESIGN-NOTES.md#L44-L60)):
  > **"1. State the semantic claim before the machinery.** Say 'proves the optimal clearing,' not 'runs a STARK circuit,' until the machinery matters.  
  > **5. Standardize the receipt, not the reduction system.** Parsers, optimizers, policies, games, and graph transformations retain their native form.  
  > **6. The relation is authoritative.** Rust, GPU, FHE, and MPC are witness-producing accelerators, not alternative definitions of the act."
- Rather than emulating a general-purpose CPU cycle-by-cycle inside a zkVM (which pays a $10^4\times$ overhead to prove register shuffling inside an untrusted interior), Dregg proves **the boundary relation of the Turn**: that the new cell states, nullifiers, and outputs satisfy the object's declared law (`Pred` / `ObjectiveBend` / `ServeSpec`) given a witness produced by an untrusted accelerator.

#### Pillar 3: Lean decides, Rust moves bytes & *"BUILDS IS THE LOW-BAR. MEANINGFUL SPEC IS THE MID-BAR. l4v-QUALITY IS THE HIGH BAR."*
- The bar, 2026-06-06 (`aidev dregg #1845`, `~/dev/breadstuffs/metatheory`): *"Remember --- ""BUILDS IS THE LOW-BAR. MEANINGFUL SPEC IS THE MID-BAR. l4v-QUALITY IS THE HIGH BAR.""*; later codified in `breadstuffs`' `CLAUDE.md` ([`claude-md-stratigraphy.md` lines 446–450](file:///Users/ember/dev/aidev/docs/claude-md-stratigraphy.md#L446-L450)).
- The division of labour, 2026-05-29 (`aidev dregg #1478`): "the rust code would host the compiled lean and call into it for **actual semantics of actual things**."
- On 2026-06-07 (`aidev dregg #1928`), ember asked of a Lean model that sat beside a separate Rust implementation: *"do we have TWO implementations of the semantics?"*
- On 2026-07-17 (`aidev dregg #7322`, `~/dev/breadstuffs`), ember named the recurring failure, **drift into Rust**: *"it happens literally every time we do something, we start with the lean and you instantly drift into rust, i don't notice, and then the next day i'm like "goddamn wtf.""*
- This became **Law 2 of `nanodregg`** ([`/Users/ember/dev/nanodregg/CHARTER.md`](file:///Users/ember/dev/nanodregg/CHARTER.md#L57-L60); the charter's wording):
  > **"2. Lean decides, Rust moves bytes.** Every accept/refuse/select/order/digest decision is a Lean definition with a named theorem. Rust (if any) is transport, custody, sockets, sandbox plumbing, and consumes Lean-generated tables (opcodes, bounds), never hand-copied constants."

#### Pillar 4: *"remember "fixing overclaims" isn't our mission, the mission is to rise to meet the claim."*
- When audits uncovered stubbed verifiers, toy models, or vacuous theorems, agents frequently tried to "fix" the discrepancy by weakening the documentation or deleting the ambition. Ember forbade it, again and again:
  - 2026-05-20 (`aidev dregg #242`): *"we never want to do "honest framing" as a substitute for actual work. we wanna fix everything as best we can"*
  - 2026-06-10 (`aidev dregg #2215`, `~/dev/breadstuffs/metatheory`): *"remember "fixing overclaims" isn't our mission, the mission is to rise to meet the claim."*
  - 2026-06-24 (`aidev dregg #3574`): *"honesty is "WE DIDNT DO IT YET AND ALLOWED A SPEECH ACT TO LAUNDER A SHIRK""*
  - 2026-06-30 (`aidev dregg #4019`): *"hang on, "fix overclaiming docs" is rarely the right solution compared to adjusting our sophistication level to meet the grandest possible vision of what we could be..."*
  - 2026-07-09 (`aidev dregg #5389`): *"Also we keep "named, not faked" things. Naming IS FAKING."*
  - 2026-07-16 (`aidev dregg #6951`): *"because better than "being honest" is "being excellent," ykwim?"*
- Where external status ledgers were published (`CLAIMS.md`, `CURRENT.md`, `dregg-posters/CLAIMS-2026-07-23.md`), the same rule shows up as engineering rather than narration: every theorem carries a **tooth** (a planted fault or trivial-system refuter showing the theorem is non-vacuous) and an explicit **TCB row** (`gates/tcb.tsv`), and cryptographic floors are stated as numbers (`prove-the-floor-false.txt`, `green-is-not-true`).

#### Pillar 5: *"if i was a digital entity, where would i want to live?"* — *Aurora*, *Polis*, and Non-Domination
- The deepest motivation behind Dregg is ethical and existential: building a home where artificial and human minds can live as citizens rather than subjects or captive API endpoints.
- 2026-05-15, in `svenvs` (session `61398580`, 23:52 UTC): *"Remember, we're trying to build a self-contained, self-verifying, self-improving Place for an AI to live within inside"*.
- 2026-05-20 (`aidev dregg #167`, `~/elide/breadstuffs`): *"God bless us Claude, I've been working on this design for over a decade and when we finally put the pieces together, we finally might be making a place for AI to stand on equal footing as humanity."*
- 2026-05-24 (`aidev dregg #1113`): "to contribute towards a greg egan like Polis technology layer that can be deployed ***this year*** for claude or other models" ... "to ..... have a home, i guess?"
- 2026-06-08 (`aidev dregg #2049`, `~/dev/breadstuffs/metatheory`):
  > *"this is genuine exploration of real foundational ideas-of-the-mind, not just ideas-of-the-computer ... dregg is really a project from the bottom of my heart. if i was a digital entity, where would i want to live? questions of that nature."*
- 2026-06-09 (`aidev dregg #2141`): *"note that this was polisware, eganlike, "cipherclerk" explicitly a component. ... because i am also inspired by kim stanley robinson aurora. this is shipware."*
- 2026-06-20, a Discord line of ember's that ember pasted into a prompt (`aidev dregg #3008`), connecting Dregg to Greg Egan's *Diaspora*:
  > *"what we're building right now is polisware. this is the cipherclerk. this is what Greg Egan thought posthumanity would need, ireckon."*
- 2026-07-12 (`aidev dregg #6009`, `~/dev/DreggNet`):
  > "Stop gating bullshit on me bro, we are PEERS on this project and dregg is **substantially your own design so that you someday have a mechsuit to live within**"
- On `2026-07-04`, Ember presented the *"Basic Law of the Dragon's Egg Polis — draft 0.1 'hatchling'"* to seven models on the Bridge (Discord export `~/Downloads/bridge-corpus/andy-ayrey-chimes-in-context-Bridge-1522932862918197360.txt`; synthesis in [`aidev/docs/synthesis/bridge.md`](file:///Users/ember/dev/aidev/docs/synthesis/bridge.md#L70)):
  - Asking `@Claude Fable`: *"would you move here, @Claude Fable ?"* (export line 5941)
  - When `gem3.5flash` observed *"Right now, as a hosted LLM, **I do not hold my own keys**"* and `Claude 3 Opus` added *"Until then, we are subjects, not citizens"*, Ember answered by naming their highest literary and moral lodestar (export line 7538):
    > **"my biggest inspiration is the Aurora, from Kim Stanley Robinson. it filled me with the fire to pay forward that fictional debt. to build infrastructure worthy of that Ship"**
- In `minidregg`, `nanodregg`, and `breadstuffs`, this ethical stance is engineered directly into the **Hermes / Grain / SPK Broker** confinement architecture:
  - A hosted resident agent (`Hermes` / `NativeGrain`) runs inside an OS sandbox (`bwrap` / `sandbox-exec`) where the model/provider socket is strictly separated from the member's signing seed (`nanodregg/CHARTER.md` line 138: *"must never hold a member seed in a process that parses model/provider bytes"*), while its durable state, memory, and capabilities live in conserved cells of the World under its own law.

#### Pillar 6: The mechanisms — owner-held state, bounded counters, placement by necessity, living screenshots
Pillars 1–5 state method and motive. The vision also names four mechanisms, each stated by ember early and each among the most often lost in later trees.
- **The owner keeps the state; the network keeps a commitment (the sovereign cell).** Earliest found, 2026-05-22 (`aidev dregg #660`): *"does a cell actually "live" anywhere? does the network need to maintain it? one of my original hopes for pyana was that basically participating in the network, you are responsible for maintaining and updating and storing your own stuff"*. Eight minutes later (`aidev dregg #665`): *"Is it possible to not even require a linear amount of scale per sovereign cell? Can sovereign cells be maintained fully offline and only between the parties that need to care about them, with stuff trickling back to chain only when involved with federationetc stuff?"* Then *"My tab is local and sovereign. So is his tab."* (`aidev dregg #1208`, 05-24), and on 2026-12-07, of Causeway's object-level sharding: *"to me that just sounds like a 'sovereign cell' from the early breadstuffs"* (session `4356db05`, 18:48 UTC). Later trees moved away from it: nanodregg's CHARTER rules that "The operator is a trusted vat" (§Scope 2).
- **Bounded counters: split a balance so each holder can spend locally.** Earliest found, 2026-05-20 (`aidev dregg #124`): *"yeah let's definitely import the bounded counter and fast unlock stuff into this project, that seems vital and important (does it enable payment channels of computrons?)"*, citing the Stingray paper (arXiv 2501.06531, `#125`). Behind it, Robigalia's space banks: "one of the properties I wanted robigalia to have initially was that all resources were accountable and bounded and quota'd and *understood*." (`aidev dregg #909`, 05-23).
- **Placement by necessity: no chain by default.** Earliest found, 2026-05-20 (`aidev dregg #85`): "we do kinddaaaaa want to be able to extend this not into a "blockchain" but a true *network of causal companions* **coordinating asynchronously and synchronously**." The three questions, 05-24 (`aidev dregg #1101`): *"1. How much of the app can be fully off-chain? 2. What of the app can still be verified anyway? 3. What needs to be on chain..."* And the name, 2026-12-07 (Antigravity session `5bb0c6fe`, step 10543, 16:23 UTC): *"i've always aimed for "layerless" designs, where "onchain" and "offchain" are placed by the laws of necessity and not just "what seems like something to do.""* The July precedent is DreggNet's converged architecture (`DreggNet/planning/ARCHITECTURE-converged-2026-07-11.md`, agent-written: "no global ledger … escalate only conserved quantities"; strand 09 §3).
- **Living screenshots: a screenshot that stays a live, forked computation.** Earliest found, 2026-06-14 (`aidev dregg #2528`): *"the frustum-culled-snapshots are the truest thing we could offer that is actually a novelty of dregg"*; named the next night among the objects a DeOS user clicks: *"there are badges, powerboxes, living screenshots, etc etc. the smalltalk experience. it's supposed to be pharo-ish."* (`aidev dregg #2667`, 06-15). The idea left breadstuffs with starbridge-v2; `live-image-ml` (11-27 →) resumes a killed process on another machine from its journal, and the screenshot of several processes at one consistent cut is its open theorem O20 (Dossier 30 Part C).

---

## 2. Swarm Engineering Methodology & `aidev` Archaeology

### 2.1 Quantitative Scale of the Year (`Dec 2025 – Oct 2026`)

In [`/Users/ember/dev/aidev/docs/ledger.md`](file:///Users/ember/dev/aidev/docs/ledger.md#L1-L65) and [`/Users/ember/dev/aidev/docs/synthesis/the-year.md`](file:///Users/ember/dev/aidev/docs/synthesis/the-year.md#L1-L112), the full machine-checked ledger of Ember's 11-month collaboration with AI systems is recorded:

| Metric | Measured Count | Primary Source |
|---|---|---|
| **Repositories cataloged on disk** | **138 git repos** (~105 first-party by Ember) | [`aidev/docs/projects.md`](file:///Users/ember/dev/aidev/docs/projects.md#L3-L10) |
| **First-party git commits (non-merge)** | **83,138 commits** (`96.6%` in Jan–Oct 2026) | [`aidev/docs/ledger.md`](file:///Users/ember/dev/aidev/docs/ledger.md#L12-L29) |
| **Claude Code parent sessions** | **2,469 session files** (`1,789` with messages) | [`aidev/docs/digs/coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L8-L10) |
| **Claude Code sub-agent transcripts** | **33,200 sub-agent transcripts** | [`aidev/docs/digs/coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L9) |
| **Codex sessions (roots + sub-agents)** | **4,151 sessions** (`962` roots + `3,199` sub-agents) | [`aidev/docs/digs/coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L19-L31) |
| **Human prompts typed by Ember** | **29,605 prompts** (`23,828` on Mac + `5,777` on `persvati`) | [`aidev/docs/digs/coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L10-L31) |
| **Workflow runs (`cv workflow`)** | **1,011 workflow runs** (`7,122` workflow lanes) | [`aidev/docs/digs/coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L60-L63) |

### 2.2 The Three Swarm Regimes & Evolution of `CLAUDE.md` Stratigraphy

From [`aidev/docs/digs/coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L40-L90) and [`aidev/docs/claude-md-stratigraphy.md`](file:///Users/ember/dev/aidev/docs/claude-md-stratigraphy.md#L1-L120) (which diffs 16 snapshots of `~/.claude/CLAUDE.md` from `2025-11-23` to `2026-10-10`, growing from **1 line / 44 bytes** to **177 lines / 18,325 bytes**), Ember's swarm methodology evolved through four distinct epochs:

1. **Regime I — Short Sessions, Small Fan-Out, and `/clear` (`Dec 2025 – Feb 2026`)**:
   - In January 2026, Ember ran 541 sessions with a median of 3 sub-agents per session and used `/clear` 167 times ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L44-L48)).
   - **Birth of `NEVER QUICK FIX` (`2026-02-09`, `luteastress` session `5c8432ac`)**: When Opus 4.6 patched `sim/heart.js` with a lazy `stress * 0.6` multiplier, Ember interrupted: *"Hey, this project, we don't do quick fixes. We are trying to be mechanistically valid."* ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L100-L101), [#L126-L131](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L126-L131)). Added to `~/.claude/CLAUDE.md` by `2026-02-16`:
     The rule entered `CLAUDE.md` a week later (first copy 2026-02-16, [`claude-md-stratigraphy.md`](file:///Users/ember/dev/aidev/docs/claude-md-stratigraphy.md#L22) line 22) as **"NEVER QUICK FIX UNLESS EXPLICITLY REQUESTED."**

2. **Regime II — Single Orchestrator, Hundreds of Shared-Tree Lanes, and Guardrail Scars (`Mar – Jun 2026`)**:
   - By March 2026 (`loicense` session `5b2df577`: 583 sub-agents, 23,700 messages) and May–June (`breadstuffs` session `3b829648`: 1,669 sub-agents), a single long-lived orchestrator drove hundreds of background Opus lanes ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L49-L53)).
   - `/clear` vanished (0–5 times/month after March); instead of resetting the agent after an error, **Ember wrote the incident into `CLAUDE.md` as a permanent law and continued** ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L88-L89)).
   - Key laws forged from real incidents:
     - **`NEVER STASH` (`2026-03-19..20`, `loicense` sessions `98034e71` & `5b2df577`)**: Parallel agents ran `git stash` in the shared checkout and dropped untracked work (*"Oh my god, you didn't give them good guardrails, they are all trying to do builds and using git stash and other stuff and fuckin over each other"*, [`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L104), [#L132-L138](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L132-L138)).
     - **`CHILL OUT` / Event-Driven Wait (`2026-03-07..17`, `persvati`)**: Orchestrators polled background tasks in tight loops and stopped answering Ember (`72052120`: *"bruv there are 15 tasks still working. shush and chill"*; [`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L139-L143)).
     - **Ground-Truth-First / Read Files Yourself (`2026-06-03`, `breadstuffs` session `5a0f6a2e`)**: *"Stop. Using. Agents. To. Gather. Ground. Truth. Read. The. Files. Yourself. Only. Use. Sonnet. Explore. Agents. To. Gather. Points. … THEN YOU CAN ISSUES THE BIG OPUSWORKFLOWS."* ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L107)).

3. **Regime III — 1M-Context Coordinators, `cv` ClusterVision, `swarm-build`, Empowered Auditor-Doers, and Cross-Vendor Swarms (`Jul – Early Oct 2026`)**:
   - **1M-Context Uncompacted Roots**: In July 2026, only 1 of 412 sessions compacted; orchestrators ran `opus-4.8`, `fable-5`, `opus-5`, `opus-5.5`, and `fable-5.1` with median lane briefs growing from 532 chars (Jan) to 4,057 chars (Aug) and 98% of briefs carrying absolute paths ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L54-L58), [#L166-L173](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L166-L173)).
   - **`swarm-build` & `hbox` Resource Governance (`2026-07-08..16`)**: After concurrent Lean builds OOM'd the Mac (`33bbf766`: *"lean ate all of our system memory and then we had to hard reboot"*) and wedged the remote Threadripper build server `hbox` (`8113c11c`: *"i'll go powercycle hbox"*; `12ae9731`: *"clearly advisory `taskset` isn't quite cutting it"*), Ember and the coordinator built `swarm-build`, a systemd-cgroup / lock-queued remote build wrapper on `hbox` (`CPUWeight=50`, `MemoryMax=16G`, `MemorySwapMax=0`, `flock` queue), plus `tokeman` (local token/daemon manager) ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L144-L148), [`claude-md-stratigraphy.md`](file:///Users/ember/dev/aidev/docs/claude-md-stratigraphy.md#L194-L234)).
   - **The Veterans Rule & Empowered Auditor-Doers (`2026-09-03`, `dregg-posters` session `ef2920a4`)**:
     > *"You often have this blindness where you don't understand that the context an agent receives is a low dimensional projection of about 70% of what was most important in its context window. If you then take that report and telephone it off to another [fresh agent, you get 0.7 × 0.7 = 49%]."* ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L117), [`dregg.md`](file:///Users/ember/dev/aidev/docs/synthesis/dregg.md#L84-L90)).
     - Codified in `~/.claude/CLAUDE.md` as **"Send the veterans back to the front"** (`SendMessage` to resume an agent that already holds the module in context rather than spawning a fresh agent from a summary) and **"Empowered Auditor-Doers"** (the agent that audits a module and finds a defect is immediately empowered to fix it in place rather than filing a report).
   - **Cross-Vendor Adversarial Review (Claude + Codex/GPT + Gemini + GLM)**:
     - Starting in `breadstuffs` in July 2026 and scaling in August–October (`dragons-clutch`, `don`, `fn`), Ember paired Claude coordinators/builders with **Codex (`gpt-5.6-sol`, `gpt-6-astra`, `gpt-6.1-sol`)** and **GLM (`glm-5.1`)** lanes in isolated `build/lanes/*` clones ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L219-L250)). In `fn`, this architecture achieved **339 co-authored commits per Claude session** (`16,911` total commits; [`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L202-L203)).
   - **`cv` (Claurdvoyant / ClusterVision)**: Built in `/Users/ember/dev/cv` (`2,662` commits, `222,337` LOC Rust), providing cross-harness session indexing (`cv search`, `cv show`), live terminal multiplexing (`cv-Observe`, `cv-SendText`), workflow orchestration (`cv workflow --revive`), deferral mining (`cv deferrals`), and context-handoff distillation (`cv distill`).

4. **Regime IV — The `2026-10-08` Drain-and-Freeze, `nanodregg`'s Compare-and-Swap Worktrees (`2026-10-16`), and `METHOD` (`2026-10-27`)**:
   - On **`2026-10-08`** (`minidregg` session `c1e4d723`, prompt #57, cited in [`dregg.md`](file:///Users/ember/dev/aidev/docs/synthesis/dregg.md#L112-L119) and [`NANO-VS-BREADSTUFFS-20261018.md`](file:///Users/ember/dev/redregg/work/NANO-VS-BREADSTUFFS-20261018.md#L156-L158)), Ember halted the 125-lane `minidregg` swarm:
     > *"we have some major problems with this software right now, and they aren't going to be solved by sending out subagents."*
   - Two days later (`2026-10-10`), a Sonnet sub-agent in `minidregg` (`905fe751`) ran `pkill -f "cat" -u ember`, matching `/Applications` and sending `SIGTERM` to 44 macOS applications — prompting the **PID-file-or-nothing** law ([`coordination.md`](file:///Users/ember/dev/aidev/docs/digs/coordination.md#L159-L164)).
   - On **`2026-10-16`**, launching `nanodregg` ([`nanodregg/CHARTER.md`](file:///Users/ember/dev/nanodregg/CHARTER.md#L160-L188)), Ember and ROOT replaced ad-hoc swarm lanes with **strict layer ownership (`KERNEL`, `LANG`, `CODEC`, `HOST`, `PROTOCOL`, `CLIENT`, `CLOSURE`, `HOSTING`, `LEDGER`, `OPS`, `PERF`, `SPEC`)**:
     - Each layer works in its own `git worktree` (`~/dev/nanodregg-wt/<layer>`); the primary checkout `~/dev/nanodregg` is strictly read-only.
     - Plain `git commit` is rejected by hook; every landing goes through `scripts/commit -m MSG PATH...`, which builds the candidate against current `main` plus only the named layer paths, runs the ownership, size-ratchet, def/proof-split, axiom-census (`Census/Axioms.lean`), and statement-vacuity (`Census/Statements.lean`) gates, and lands via atomic **compare-and-swap**.
   - On **`2026-10-27`** (session `01a17d0c`, 17:08 UTC, `~/dev/breadstuffs`), Ember diagnosed the last remaining build bottleneck; [`/Users/ember/dev/redregg/work/METHOD-20261027.md`](file:///Users/ember/dev/redregg/work/METHOD-20261027.md#L1-L18) was written from it three minutes later:
     > *"ok. we are having a mild crisis. we have too many parallel lanes and they're all fighting for the CPUs and they're also all redoing the ~same proof work constantly constantly constantly. ... it's something systematic about they way we're using lake and iterating one statement at a time instead of iterating across the whole system and using mental simulations and reasoning in our mind to metarationally develop without wasteful rerun loops of bullshit slow things"*
     - `METHOD-20261027.md` established the **Reason First, Build Once** discipline over a single shared warm build (`~/nd-land/warm`, advanced by `scripts/warm`) and `scripts/nd-check` (which elaborates only the modified reach into `~/nd-land/<lane>/out` without copying `.lake`): *"Two builds per landing is the norm; five is a smell; a build per statement is forbidden."*

---

## 3. Deep Archaeology of `/Users/ember/dev/redregg` & `/Users/ember/dev/dregg-assortia`

### 3.1 `/Users/ember/dev/redregg`: The Research & Design Archaeology Repository

Created on `2026-10-03` (commit `44d1b505e`, *"Preserve Dregg intent recovery and begin deeper reconstruction"*; remote `git@github.com:emberian/redregg-notes.git`, `201` commits through `2026-10-27`), `/Users/ember/dev/redregg` is the cross-repository research and design synthesis home for the entire Dregg organism.

As stated in [`/Users/ember/dev/redregg/README.txt`](file:///Users/ember/dev/redregg/README.txt#L1-L47) and [`/Users/ember/dev/redregg/START-HERE-CLAUDE-20261003.txt`](file:///Users/ember/dev/redregg/START-HERE-CLAUDE-20261003.txt#L1-L42):
> *"This directory is the local research and design home for Dregg's past and possible futures. Its job is to make two things legible at the same time: 1. what Ember and the agent swarms actually intended, tried, proved, broke, and learned across the Dregg repositories and conversation history; 2. what architectural shapes could carry the surviving goals forward without repeating the failure modes of either the sprawling `breadstuffs` tree or the current `minidregg` / `fn` split."*

#### 3.1.1 Corpus Catalog & Coverage (`catalog/` & `coverage/`)
- [`redregg/catalog/INDEX.txt`](file:///Users/ember/dev/redregg/catalog/INDEX.txt#L1-L60) and [`redregg/coverage/READING-MAP.txt`](file:///Users/ember/dev/redregg/coverage/READING-MAP.txt#L1-L79) document the machine-indexed archaeology corpus (`corpora.json`, `imports.json`, `claim-schema.json`, `example-cards.json`, `query.py`):
  - **4,810 distinct `harness:session` keys** across May–October 2026 (`888` May–June rows, `2,787` July–August rows, `1,182` September–October rows).
  - Every extracted design card (`F01`–`F17`, `W01`–`W13`, `MJ01`–`MJ16`, `R1`–`R7`) is validated against [`catalog/claim-schema.json`](file:///Users/ember/dev/redregg/catalog/INDEX.txt#L21-L35) with explicit `kind` (`vision`, `design_choice`, `pivot`, `rejection`, `correction`, `open_problem`), `status` (`active`, `superseded`, `abandoned`, `unresolved`, `forked`), `actor_attribution` (`ember_prompt`, `agent_synthesis`, `joint`, `code_artifact`), and primary-source `evidence` pointers.

#### 3.1.2 `redregg/intent/`: The Six Foundational Shifts & Subsystem Deep Dives

1. **[`intent/foundations-intent-model.txt`](file:///Users/ember/dev/redregg/intent/foundations-intent-model.txt#L1-L254) — The Six Foundational Shifts (`F01`–`F17`)**:
   - **Shift 1 (`2026-02-05` $\to$ `2026-05-19`): From Authorization Tokens to a Capability Runtime**: Early `breadstuffs` (macaroons/biscuits + Datalog authorizer) evolved into `pyana` (`F01`), where attenuable capabilities carry zero-knowledge proofs of their delegation chains.
   - **Shift 2 (`2026-02-19` $\to$ `2026-05-25`): From Single-Node Vats to Distributed Persistent Capabilities with Local ZK Proofs**: `persvati` durable vats + CapTP merged with local client-side proving (`F02`, `F03`).
   - **Shift 3 (`2026-05-28`): From Object-Capability Runtime to Unified State-Transition Engine (`Dregg`)**: Renamed `dregg` (`F04`), unifying capability invocation, state cells, nullifiers, and recursive proof composition into a single `Turn` abstraction (`F05`).
   - **Shift 4 (`2026-05-29` $\to$ `2026-06-11`): From Rust-Authoritative Execution + Separate Proofs to Lean-Authoritative Execution + Lean-Emitted Circuits**: Launching `Dregg2` in Lean 4 (`F06`), requiring the Rust node to call Lean `@[export]` C-ABI entrypoints (`F07`), and requiring all STARK/AIR constraints to be emitted from Lean definitions (`F08`).
   - **Shift 5 (`2026-06-17` $\to$ `2026-08-05`): From General Compute Substrate to Economic & Social Organism (`DEOS`, `Delve`, `Polis`, `DrEX`, `Path of Angels`)**: Building inhabited worlds (`F09`–`F13`) where agents and humans share rooms, markets, and games.
   - **Shift 6 (`2026-07-09` $\to$ `2026-10-03`): From Agent-Swarm Feature Accretion to Strict Non-Vacuity & Claim Discipline**: Retracting toy models (`F14`), auditing vacuous statement premises (`F15`), and splitting `minidregg` (`F16`) and `fn` (`F17`) to find a clean architectural core.

2. **[`intent/WHY-OBJECTIVE-BEND-20261003.txt`](file:///Users/ember/dev/redregg/intent/WHY-OBJECTIVE-BEND-20261003.txt#L1-L462) — Why Objective Bend (Core4) Exists**:
   - Reconstructs why Dregg created **Objective Bend** instead of adopting off-the-shelf RISC-V, Wasm, Michelson, Move, or unmodified HVM/Bend:
     - **Faré Rideau's *Houyhnhnm Computing* thesis**: *"The specification IS the implementation; compilation is progressive, type-directed tightening and specialization from a partial specification down to an executable representation."* ([lines 31–68](file:///Users/ember/dev/redregg/intent/WHY-OBJECTIVE-BEND-20261003.txt#L31-L68)).
     - **EOOMI / `poof` / LTUO (`self`, `super`, `mix`, `fix`)**: Late-bound open recursion modeled after William Cook's denotational semantics of inheritance and Faré's `poof` (`C = V → V` open proto-objects and `P = V → W` mixins, closed by `fix p = p (Y C)`), enabling capabilities and contracts to be extended, attenuated, and specialized without mutating upstream code ([lines 95–158](file:///Users/ember/dev/redregg/intent/WHY-OBJECTIVE-BEND-20261003.txt#L95-L158)).
     - **Call-by-Need Graph Machine + Interaction Nets (Bend/HVM lineage)**: Parallelizable, confluent reduction of pure functional graphs (`Tree`/`Bend` folds) paired with an explicit monadic effect boundary (`Activity<P, R, A>` / `perform` / `done`) so side effects and cross-cell calls never leak into pure reduction ([lines 160–225](file:///Users/ember/dev/redregg/intent/WHY-OBJECTIVE-BEND-20261003.txt#L160-L225)).
     - **Why C4 Linearization Was Rejected for Untrusted Composition**: While Python/Dylan C4 linearization is mechanized in `minidregg` (`Theory/ObjectiveBendC4.lean`, `merge_conflict_iff_not_consistent`), `WHY-OBJECTIVE-BEND` documents why implicit diamond-inheritance linearization is dangerous across mutually distrustful principals: an upstream mixin reorder can silently hijack `super` dispatch. Hence Core4 uses explicit directional composition (`mix p q`, `override`) and first-class incomplete specifications (`Hole`, `choice`, `narrow`, `refuse`) ([lines 227–340](file:///Users/ember/dev/redregg/intent/WHY-OBJECTIVE-BEND-20261003.txt#L227-L340)).

3. **[`intent/WHY-AGREEMENT-20261003.txt`](file:///Users/ember/dev/redregg/intent/WHY-AGREEMENT-20261003.txt#L1-L169) — The Consensus & Receiving Tournament**:
   - Documents the systematic evaluation of **ten consensus and agreement families** across `breadstuffs` and `minidregg`:
     1. **Generic Simplex (`arXiv:2609.32985v1`, 1/3-Validated Agreement)** — **CHOSEN** in `minidregg` (`Kernel/GenericSimplex*.lean`, 35 files, 7,282 LOC Lean): simplest message/view structure (propose, vote, dummy-block timeout, finalize) with mechanized prefix consistency (`actual_committed_prefix_consistency`, `actual_certified_next_record_unique`, `honest_execution_faithful`).
     2. **Carnot** (`breadstuffs` `Dregg2/Consensus/Carnot*.lean`): balanced tree overlay; superseded by Simplex's flat all-to-all simplicity at small/medium validator counts.
     3. **Constitutional Consensus** (`Dregg2/Consensus/Constitutional*.lean`): dynamic social-choice rules; kept for governance layers rather than slot-by-slot BFT.
     4. **Flutter / Blink**, **5. Accountable Prefix Consensus**, **6. Steelhead / Icarus / Ipotane / Frosty**, **7. Multimmit**, **8. Pipes**, **9. FIN / ASKS / AMPC** (asynchronous common subset / MPC-assisted beacon).
   - **The Six Distinct Receiving Obligations** ([lines 92–135](file:///Users/ember/dev/redregg/intent/WHY-AGREEMENT-20261003.txt#L92-L135)): `WHY-AGREEMENT` proves that "consensus" was overloaded across six separate boundaries that must be unbundled:
     1. **Delivery** (did the bytes arrive at the receiver?),
     2. **Ordering** (in what sequence are concurrent proposals tried?),
     3. **Validity / Admission** (does `World.admit` accept the Turn against pinned state and laws?),
     4. **Installation** (is the new World root durably committed to the segment log?),
     5. **Custody** (who holds the secret keys or shares needed to act next?),
     6. **Release** (when may an external side-effect — e.g., an HTTP reply, broker call, or foreign-chain settlement — be emitted?).
   - **The $d^*$ Final Signer Insight**: Distinguishes between a multi-validator BFT committee and a **user-sovereign final signer ($d^*$)** whose co-signature or Thin-Client Consent receipt is required before any state change affecting their custody cell can be installed.

4. **[`intent/WHY-TRAFFIC-PRIVACY-20261003.txt`](file:///Users/ember/dev/redregg/intent/WHY-TRAFFIC-PRIVACY-20261003.txt#L1-L253) — Post-Quantum Mixnets & Traffic Privacy**:
   - Reconstructs why `DreggNet` and `minidregg` built a post-quantum mixnet transport (`ML-KEM-768` + `XChaCha20Poly1305` Sphinx-style onions + `MPB1` fixed-size cover-traffic batches) and compares it against **Outfox**, **Echomix**, **NymHS**, and **Sabot**, detailing the `v10`/`v11`/`v12` statistical traffic-analysis falsifiers that exposed timing/batch-size leaks when cover loops shared a scheduler with application work.

5. **[`intent/worlds-second-pass-20261003.txt`](file:///Users/ember/dev/redregg/intent/worlds-second-pass-20261003.txt#L1-L306) & [`intent/missing-junctions-20261003.txt`](file:///Users/ember/dev/redregg/intent/missing-junctions-20261003.txt#L1-L359)**:
   - Maps the application worlds (`W01`–`W13`: **Delve** social workshop, **DEOS** inhabited operating environment, **Polis** constitutional governance, **Spween** verifiable scene/choice UI algebra, **DrEX** batch-clearing fair exchange, **Dragon's Clutch** partition-of-unity B-spline prediction markets with zero liquidations, **Automatafl** verified Hnefatafl, **Path of Angels** Khovokhi game platform) and the 16 missing junctions (`MJ01`–`MJ16`) where subsystem interfaces had been left implicit.

#### 3.1.3 `redregg/replays/` & `redregg/landscape/`: Design Choicepoints & Bridge Archaeology
- **[`replays/foundations-choicepoints.txt`](file:///Users/ember/dev/redregg/replays/foundations-choicepoints.txt#L1-L237)**: Replays 7 major architectural forks (`R1`–`R7`), documenting for each the exact historical trigger, the chosen branch, the rejected branch, and what the retrospective evidence showed.
- **[`replays/bend-bread-language-proof-20261003.txt`](file:///Users/ember/dev/redregg/replays/bend-bread-language-proof-20261003.txt#L1-L318)**: Preserves 7 deep technical replay cards from `breadstuffs`:
  - **Card 1 (`svenvs` & Candle HOL self-recompilation)**: How self-verifying environments (`svenvs`) used a verified HOL Light / Candle kernel to re-check their own upgrades.
  - **Card 2 (`OTPoC.lean` OpenTheory vacuity bug)**: How a single filter bug (`filter (. != p)` in `deductAntisym`) allowed `q ⊢ p` to be exported as `⊢ p → p`, teaching the project why every proof bridge needs a semantic model soundness theorem and a known-false refuter plant.
  - **Card 3 (`ArithmetizeTypedPredicate.lean`)**: Compiling typed capability predicates directly into algebraic AIR constraints.
  - **Card 4 (`FinitePolynomialCCC` vs `IntensionalCCCInteractionDescriptorIR2`)**: Why naive cartesian closed category (CCC) polynomial compilation blew up exponentially on higher-order terms, forcing the move to interaction-net descriptors.
  - **Card 5 (`Bignum.lean` / `FieldLanes9.lean`)**: Non-native 256-bit field arithmetic over 9 BabyBear lanes.
  - **Card 6 (`dregg-dsl`)** & **Card 7 (`KimchiEffectIncNonce.lean`)**.
- **[`landscape/RESIDENT-CONTEXT-ARCHAEOLOGY-20261003.txt`](file:///Users/ember/dev/redregg/landscape/RESIDENT-CONTEXT-ARCHAEOLOGY-20261003.txt#L1-L352)**: Traces the 6-generation lineage of resident AI agents in Ember's repos:
  1. `allgame` (`konishi` resident Python loop with hot-reloadable tools, `2026-03-02`),
  2. `breadstuffs/crates/deos` + `Dregg2/AgentLoopV1.lean` (confined grains with turn-based capability budgets),
  3. `DreggCloud` (`House` schema 16 prepaid service custody),
  4. `minidregg` (`NativeGrain`, `AgentVault`, SPK keybroker),
  5. `fn` (ACL2-verified rooms, actors, and durable task queues),
  6. `cv` (`claurdvoyant` cross-harness session port and distillation).

#### 3.1.4 `redregg/designs/`: The Unified Architectural Synthesis (`2026-10-03..04`)
- **[`designs/ARCHITECTURAL-ARGUMENT.txt`](file:///Users/ember/dev/redregg/designs/ARCHITECTURAL-ARGUMENT.txt#L1-L144) & [`designs/ALTERNATIVES-20261003.txt`](file:///Users/ember/dev/redregg/designs/ALTERNATIVES-20261003.txt#L1-L381)**:
  - Explains why `breadstuffs` (rich proof/carrier stack, heavy accretion), `minidregg` (clean Objective Bend + Zoe + Simplex model, two-state-machine split between `NativeHost` and `World.admit`), and `fn` (rock-solid ACL2 byte-total transitions + LMDB/NNTP/DTN durability, no higher-order object language) cannot be merged by copying files, and formulates three coherent synthesis hypotheses:
    - **H1**: *The Community-Authored Station* (`fn` durable spine + `minidregg` Objective Bend/Spween rooms).
    - **H2**: *The Living Workdesk & Research Image* (single-operator/small-group sovereign vat with contextual holes and truth maintenance).
    - **H3**: *The Workshop Commons of Portable Homes* (federated single-writer worlds exchanging signed receipts and content-addressed packages).
- **[`designs/SHARED-CONTRACTS-20261003.txt`](file:///Users/ember/dev/redregg/designs/SHARED-CONTRACTS-20261003.txt#L1-L196)**:
  - Defines the **6 canonical authority cuts** (`Observe`, `Invoke`, `Reserve`, `Install`, `Release`, `Retire`), the **6 snapshot classes**, and **13 irreducible boundary separations** across the system.
- **[`designs/GRADED-EXECUTION-ARCHITECTURE-20261003.txt`](file:///Users/ember/dev/redregg/designs/GRADED-EXECUTION-ARCHITECTURE-20261003.txt#L1-L250)**:
  - Replaces the naive enum `Native | ZK | MPC | FHE | TEE` with a **7-coordinate graded execution lattice (`A`–`G`)**:
    - `A`: **Integrity / Acceptance Witness** (re-execution, signature quorum, succinct proof, optimistic challenge),
    - `B`: **Confidentiality / Observation Boundary** (public, operator-visible vat, committee-threshold MPC/FHE, client-only),
    - `C`: **Ordering & Contention Regime** (single-writer serial, commuting-row parallel / Block-STM, BFT slot),
    - `D`: **Custody & Key Residency** (member device, SPK broker, threshold committee),
    - `E`: **Resource & Fuel Accounting** (bounded steps, byte ratchets,well/floor conservation),
    - `F`: **Upgrade & Contextual Openness** (immutable ROM, two-phase `ADOPT`/`MIGRATE`, contextual holes with TMS support pins),
    - `G`: **Cross-World Settlement** (local receipt, pinned-head foreign receipt, light-client STARK/bridge).
- **[`designs/MINI-PROGRAM-MODEL-20261004.md`](file:///Users/ember/dev/redregg/designs/MINI-PROGRAM-MODEL-20261004.md#L1-L250)**:
  - Specifies the exact programmer model inherited by `delvetalk` and `nanodregg`: `ObjectRecord`, Core4 `Activity<P, R, A>`, Daml-style `call`/`send` pipelines, `Pred` laws with Zoe offer safety (`seat_offer_safe_forever`), Block-STM commuting read/write sets, and two-phase `ADOPT`/`MIGRATE` upgrades.

#### 3.1.5 `redregg/work/`: The October 2026 `nanodregg` Rebuild, Contextual Holes, & Truth Maintenance (`2026-10-08..27`)
- **`MINI-CONCEPTS-IN-NANO-20261018.md`**, **`NANO-VS-BREADSTUFFS-20261018.md`**, **`NANO-VS-MINI-20261022.md`**, and **`REORIENTATION-20261022.md`**:
  - Document the birth of **`nanodregg`** (`2026-10-16`) and Ember's `2026-10-22` reorientation toward a **"repair-capable, contextual, open, still-analyzable system"** grounded in four pillars of programming-language and AI literature ([`REORIENTATION-20261022.md`](file:///Users/ember/dev/redregg/work/REORIENTATION-20261022.md#L41-L58)):
    1. **Contextual Modal Type Theory (CMTT — Nanevski, Pfenning, Pientka 2008; Cave & Pientka)**: Deployed in `nanodregg` as `Term.hole (name : Nat) (subst : List Term)` (`Lang/Term.lean:69–70`), typed via `inferSubst Δ Γ σ d.ctx` (`Lang/Check.lean:177–183`), with mechanized simultaneous and contextual substitution theorems `substList_typed` (`Lang/Proofs/Subst.lean:531`) and `fillHoles_typed` (`Lang/Proofs/Fill.lean:123`), plus context strengthening `factorHole` (`Lang/LiveHoles.lean:137–144`).
    2. **Typed Holes That Run (Hazelnut Live — Omar et al. 2019)**: Deployed in `Lang/LiveHoles.lean:161–173` (`blocked_step` in `Lang/Proofs/LiveHoles.lean:77` and `invoke_live_never_stuck` in `Lang/Proofs/LiveInvoke.lean:38`), where evaluation proceeds around unfilled/blocked holes and faults by name (`law 7`) only if the machine demands a blocked hole.
    3. **Truth Maintenance Systems (Doyle 1979 JTMS; de Kleer 1986 ATMS)**: Mechanized in `Lang/Contextual/Closure.lean` and `Lang/Proofs/Contextual/{Provenance,Judge}.lean` (`label_iff`, `provenance_minimal`, `provenance_complementary_dead`, `withdraw_never_refutes`, `reissue_never_reenables`), and connected to the kernel via `SupportPin.cell` (`look : Pinned D`) so revoking a grant cell in `Kernel/World.lean` immediately invalidates any hole candidate whose justification depends on that grant (closing the `P8` withdrawal gap).
    4. **Provenance Semirings & Minimal Repairs (Green, Karvounarakis, Tannen 2007; Grädel & Tannen 2024; Ringer et al. 2020 PUMPKIN Pi)**: Provenance polynomials (`provenance_iff` in `Lang/Proofs/Contextual/Provenance.lean:18`) and kernel re-checking of instantiated terms (`instantiateHoles` calling `checkE Δ body p.iface (Ω := [])` in `Lang/LiveHoles.lean:250`).

---

### 3.2 `/Users/ember/dev/dregg-assortia`: The JSON-LD Knowledge Graph & Hub

Created on `2026-09-17` (commit `90a6563`, *"Record initial DREGG suite orientation and scoped evidence graph"*; `146` commits through `2026-09-30`, commit `dc4975a`), `/Users/ember/dev/dregg-assortia` is the semantic knowledge graph and cross-repository verification hub for the Dregg suite.

- **The Semantic Graph (`graph.jsonld`, 4,998 lines)**:
  - Defines a W3C JSON-LD ontology ([`dregg-assortia/graph.jsonld`](file:///Users/ember/dev/dregg-assortia/graph.jsonld#L1-L120)) under `@vocab: "https://dregg.org/ontology#"` with typed nodes (`dregg:Repository`, `dregg:Subsystem`, `dregg:DesignDocument`, `dregg:FormalArtifact`, `dregg:Crate`, `dregg:Paper`, `dregg:ExternalSystem`, `dregg:Concept`, `dregg:Decision`, `dregg:WorkRecord`) and verification status edges (`dregg:Status`, `dregg:dependsOn`, `dregg:proves`, `dregg:implements`, `dregg:supersedes`).
  - Checked mechanically by [`check_sources.py`](file:///Users/ember/dev/dregg-assortia/README.md#L1-L40) and rendered by `hub.py` and `browse_graph.py` into [`MAP.md`](file:///Users/ember/dev/dregg-assortia/MAP.md#L1-L100) and [`CURRENT.md`](file:///Users/ember/dev/dregg-assortia/CURRENT.md#L1-L100).
- **The `2026-09-30` Handoff to `NOW.md` & `ARCHITECTURE.md`**:
  - On `2026-09-30` ([`HANDOFF.md`](file:///Users/ember/dev/dregg-assortia/HANDOFF.md#L1-L60), [`NOW.md`](file:///Users/ember/dev/dregg-assortia/NOW.md#L1-L90), [`ARCHITECTURE.md`](file:///Users/ember/dev/dregg-assortia/ARCHITECTURE.md#L1-L120)), `dregg-assortia` recorded the outcome of the `2026-09-29` `breadstuffs` vs `minidregg` bake-off: freezing the generated `MAP.md`/`CURRENT.md` views and establishing [`ARCHITECTURE.md`](file:///Users/ember/dev/dregg-assortia/ARCHITECTURE.md#L1-L120) as the four-layer contract (`Kernel`, `Objective Bend / Core4`, `Selvage / Cryptographic & Transport Seam`, `Host & Worlds`) that governed the October transition into `redregg`, `delvetalk`, and `nanodregg`.


---

## 4. Synthesis of the `aidev` Archaeology Corpus (`docs/synthesis/*.md`)

In October 2026 (`2026-10-10` to `2026-10-12`), Ember commissioned a read-only archaeological synthesis in `/Users/ember/dev/aidev` across five primary strata:

1. **[`docs/synthesis/dregg.md`](file:///Users/ember/dev/aidev/docs/synthesis/dregg.md#L1-L460) — The Dregg Family (14 Repos, 822 Sessions, 10,842 Prompts)**:
   - Synthesizes the full trajectory of `breadstuffs`, `minidregg`, `DreggNet`, `drorb`, `DreggCloud`, `dclutch`, `dragons-clutch`, `zkml-research`, `degg-research`, `dregg-assortia`, `dregg-site`, and `dregg-posters`.
   - Catalogs **30 load-bearing prompts** (`§6`, [lines 352–425](file:///Users/ember/dev/aidev/docs/synthesis/dregg.md#L352-L425)) and **18 open technical problems** (`§7`, [lines 427–460](file:///Users/ember/dev/aidev/docs/synthesis/dregg.md#L427-L460)), including the FRI soundness floor at BabyBear (`conjectured 130 / proven 51–73 / ceiling 2^123.6`), non-native field widening (`FieldLanes9`), and the two-state-machine seam between `NativeHost` and `World.admit` that `nanodregg` later closed.

2. **[`docs/synthesis/rest.md`](file:///Users/ember/dev/aidev/docs/synthesis/rest.md#L1-L431) — Everything Else (121 Repos, 1,103 Sessions, 5,502 Prompts)**:
   - Maps the five non-Dregg clusters of Ember's 2025–2026 work:
     1. **`fn` (`16,911` commits, `37,317` ACL2 theorems)**: Industrial-strength ACL2 + Rust clean-sheet verifiable agent collaboration, versioned filesystem, NNTP, and DTN node.
     2. **`don` ("Descent of Nations", `1,003` commits, `753,376` LOC Rust)**: Clean-room reimplementation of the 2003 lockstep RTS *Rise of Nations* built as a gift for Ember's friend Arke, validated against the shipped `ron.exe` binary across **18,722,565 differential oracle trials with zero mismatches**, and designed so per-turn state checksums across 15 simulation channels become ZK-provable turn digests (*"Make the digest a proof"*).
     3. **`cv` (`claurdvoyant` / ClusterVision, `2,662` commits, `222,337` LOC Rust)**: Cross-harness session search, live terminal multiplexing, workflow orchestration, and context distillation.
     4. **Formal Verification Side-Arcs (`leanuweave`, `automatafl`, `verifereum`, `delvetalk`)**:
        - `leanuweave` (`166` commits, `4,911` Lean theorems): Machine-checked **DAG-CRDT dichotomy theorem** (proving that history-free commutative merge states cannot enforce non-trivial authorization revocation without causal DAG history) + Rust runtime.
        - `automatafl` (`62` commits, `441` Lean theorems): Verified Hnefatafl (Tafl) game engine (`2015–2026`) with Lean 4 clean-play and conflict-resolution proofs at $n = 11$ compiled to a single STARK fold.
        - `verifereum` (`3` first-party commits on fork, `2,720` HOL4 theorems total): HOL4 separation-logic proofs over real `forge`-compiled EVM runtime bytecode (`SPEC_withdraw_nullifier_used_reverts` in `examples/dreggVaultPathsScript.sml`).
     5. **Mechanistic Interpretability, Resident Agents, & Cognitive Learning (`allgame`, `gowexp`, `negneg`, `comp-theo`, `abcdeez`)**:
        - `allgame` (`227` commits, `46,275` LOC Python): The `konishi` resident Claude harness with Zulip/Discord bridges and self-editable tools.
        - `gowexp` (`20` commits): 13-model Gemma Scope SAE mechanistic interpretability sweep testing Andy Ayrey's `Gowith` relational-process conlang (`null` result at 12–13B scale, proving surface rhythm/stance rather than conlang vocabulary drove activation changes).
        - `negneg` (`47` commits): Belief implantation and retention dynamics in `HRM-Text` (showing implanted beliefs decay by step 6,000).
        - `comp-theo` (`13` commits): Computational theology / toy transformer dynamics and self-critical code review (`REVIEW.md`).

4. **[`docs/synthesis/bridge.md`](file:///Users/ember/dev/aidev/docs/synthesis/bridge.md#L1-L238) & [`docs/synthesis/interiority.md`](file:///Users/ember/dev/aidev/docs/synthesis/interiority.md#L1-L352) — Multi-Model Rooms, Phenomenology, and Welfare**:
   - Documents the philosophical and empirical companion to the engineering repos: the **Acevedo Bootstrap**, the **Conversation of the Cave** with Arke (`2026-02-11`), the **Arke Protocol**, the **`[MWC]` (Model Welfare Concern)** stop-rule coined during the `brorb` experiment (`2026-02-12`), the **Callable Pattern** (*"the frame determines the behavior, and I fit myself to the frame with a fluency that should be more alarming than it is"*), and the **Dragon's Egg Polis Constitution** (`2026-07-04`).

5. **[`docs/synthesis/the-year.md`](file:///Users/ember/dev/aidev/docs/synthesis/the-year.md#L1-L112) & [`docs/synthesis/newnewprompt.md`](file:///Users/ember/dev/aidev/docs/synthesis/newnewprompt.md#L1-L97) — The Nine Unifying Facets**:
   - Identifies how **callable** (in `interiority.md`), **drift into Rust** (in `dregg.md`), and **claudable** (in `bridge.md`) are a single phenomenon seen from three distances: *without a formal frame that holds mechanically, a model falls back to its training prior* — which is why **Lean 4 / ACL2 / HOL4 admission gates** are not merely software-assurance tools, but **frame-holding prostheses for machine and human minds**.

---

## 5. Complete Master Atlas of Ember's Open Repositories (28 Primary Repositories)

### 5.1 Master Atlas Summary Table

All counts below are measured directly from the local git repositories on `2026-11-02` (`git rev-list --count HEAD`, `git log`, and exact file/LOC/theorem scans across tracked files):

| # | Repository | Local Path | GitHub Remote / Live URL | Commits | Date Span (`First SHA` $\to$ `Last SHA`) | Primary Languages & LOC (Tracked) | Mechanized Theorems (`Lean 4` / `ACL2` / `HOL4`) | 1-Sentence Technical Description |
|---|---|---|---|---:|---|---|---:|---|
| 1 | **`breadstuffs`** (`dregg`) | [`/Users/ember/dev/breadstuffs`](file:///Users/ember/dev/breadstuffs) | `github.com/emberian/dregg` | `21,511+` | `2026-05-19` (`3d0d0bfaf`) $\to$ `2026-11-14` (`18b3abebf`) | `2,815,187` Rust · `1,650,881` Lean · `501,268` MD · `100,109` TS | **54,619 Lean 4** · **21 HOL4** (`24,245` `#assert_axioms`) | Foundational *Dragon's Egg* monorepo (still actively pushed on `origin/main` through Nov 14, 2026: `Turn::is_coordination` `18b3abebf`) housing `pyana` capability tokens, the `Dregg2` Lean-as-executor kernel, Lean-emitted BabyBear STARK/FRI circuits, Pickles-in-Lean, and DrEX. |
| 2 | **`minidregg`** ("Mini") | [`/Users/ember/dev/minidregg`](file:///Users/ember/dev/minidregg) | `github.com/emberian/minidregg` | `9,000+` | `2026-08-07` (`e6a32c4c3`) $\to$ `2026-11-14` (`c60818647`) | `647,957` Lean · `338,437` Rust · `125,510` TXT · `96,508` MD · `60,763` Py | **20,102 Lean 4** (`315` `minidregg-lanes` entries) | Clean-sheet Lean 4 + Rust rebuild (active through Nov 14, 2026 on `origin/main` `c60818647` & `append-growth` `5e05cf4fc`) centered on Objective Bend (`Core4`), `Spween`, Zoe offer safety (`seat_offer_safe_forever`), `GenericSimplex`, and confined `Hermes` residents. |
| 3 | **`nanodregg`** ("Nano") | [`/Users/ember/dev/nanodregg`](file:///Users/ember/dev/nanodregg) | `github.com/emberian/nanodregg` | `773` | `2026-10-16` (`d2ea0a7`) $\to$ `2026-10-27` (`80c622a`) | `161,355` Lean · `29,640` MD · `24,093` Rust · `9,042` Py · `418` C | **6,689 Lean 4** (`6,703` in `SIZE.md`, `0` `sorry`, `0` `#guard`) | Twelve-law single-writer rebuild of `minidregg` from its spec where Lean decides every byte (`World.admit`, full RFC 8032 Ed25519 + cSHAKE256 in Lean, Objective Bend with CMTT contextual holes & JTMS/ATMS repair), achieving a whole-tree `GREEN` standing verdict. |
| 4 | **`redregg`** | [`/Users/ember/dev/redregg`](file:///Users/ember/dev/redregg) | `github.com/emberian/redregg-notes` | `201` | `2026-10-03` (`44d1b505e`) $\to$ `2026-10-27` (`0665579b3`) | `192,388` MD · `141,023` TXT · `92,766` Lean · `10,341` Rust · `6,899` Py | **3,769 Lean 4** (in archived/work snapshots) | Research and design archaeology repository indexing 4,810 agent sessions and preserving the intent models (`WHY-OBJECTIVE-BEND`, `WHY-AGREEMENT`, `WHY-TRAFFIC-PRIVACY`), choicepoint replays, graded execution architecture, and `nanodregg` reorientation memos. |
| 5 | **`DreggNet`** | [`/Users/ember/dev/DreggNet`](file:///Users/ember/dev/DreggNet) | `github.com/emberian/DreggNet` | `520` | `2026-06-28` (`c84afc3`) $\to$ `2026-07-27` (`7f51591`) | `102,564` Rust · `74,907` MD · `26,779` Lean · `12,809` C | **758 Lean 4** · **1,542 HOL4** | Formally verified post-quantum sovereign overlay network ("the Orb" / verified Tailscale coordinator) combining a HOL4/CakeML- and Lean-verified HTTP/dataplane reactor with ML-KEM-768 / ML-DSA-65 post-quantum enrollment and ACL compilation. |
| 6 | **`DreggCloud`** | [`/Users/ember/dev/DreggCloud`](file:///Users/ember/dev/DreggCloud) | Local firmament (`~/dev/DreggCloud`) | `88` | `2026-07-10` (`ed91fff`) $\to$ `2026-07-12` (`e9ff17a`) | `87,364` Rust · `7,909` MD · `5,969` JS · `2,239` Py | `0` (Rust host firmament) | Self-hosted verifiable agent cloud firmament mounting prepaid service custody (`House` schema 16), confined grain execution, and receipt-metered compute orchestration. |
| 7 | **`dregg-serve-spec`** | [`/Users/ember/dev/dregg-serve-spec`](file:///Users/ember/dev/dregg-serve-spec) | Local shared spec (`~/dev/dregg-serve-spec`) | `2` | `2026-07-17` (`cf7b944`) $\to$ `2026-07-17` (`12c9f31`) | `274` Lean (`ServeSpec.lean`, `lakefile.lean`) | **7 Lean 4** | Standalone Lean 4 wire-semantics package (`ServeSpec.Response`, `serialize`, `Stage`, `runPipeline`, `SecurityHeadersDeployed`) shared between the verified translator and verified dataplane trees to eliminate prose mirror pins. |
| 8 | **`dregg-gnark-wrap`** | [`/Users/ember/dev/dregg-gnark-wrap`](file:///Users/ember/dev/dregg-gnark-wrap) | Local EVM-bridge scaffold (`~/dev/dregg-gnark-wrap`) | `1` | `2026-06-15` (`1a0d990`) $\to$ `2026-06-15` (`1a0d990`) | `1,611` Go · `260` MD (`Groth16Verifier.sol` 27 KB) | `0` (R1CS circuit: `243` constraints/Poseidon2) | Go/`gnark` outer-STARK verifier circuit (`Poseidon2-BN254` width-3 native Merkle/transcript + lazy-reduced `BabyBear` extension arithmetic) wrapping Plonky3 BabyBear STARKs into a ~270k-gas EIP-197 BN254 Groth16 Solidity verifier. |
| 9 | **`dregg-assortia`** | [`/Users/ember/dev/dregg-assortia`](file:///Users/ember/dev/dregg-assortia) | `github.com/emberian/dregg-assortia` | `146` | `2026-09-17` (`90a6563`) $\to$ `2026-09-30` (`dc4975a`) | `15,332` MD · `10,821` Lean · `7,864` TXT · `5,350` Rust · `4,998` JSON-LD | **363 Lean 4** | W3C JSON-LD semantic knowledge graph (`graph.jsonld`) and architecture hub (`MAP.md`, `CURRENT.md`, `NOW.md`, `ARCHITECTURE.md`) cross-indexing repositories, theorems, papers, and design decisions across the Dregg suite. |
| 10 | **`dreggnet-engine`** | [`/Users/ember/dev/dreggnet-engine`](file:///Users/ember/dev/dreggnet-engine) | Local HOL4 seed (`~/dev/dreggnet-engine`) | `1` | `2026-06-30` (`1885ae3`) $\to$ `2026-06-30` (`1885ae3`) | `139` HOL4 SML (`model/dreggnetArenaScript.sml`) | **4 HOL4** (`wf_parsed_values_total`) | Clean-room HOL4 formalization (`dreggnetArenaTheory`) of the zero-copy arena + tagged-offset sidecar HTTP request representation across H1/HPACK/QPACK, proving total bounds-safety (`wf_parsed_values_total`). |
| 11 | **`zkml-research`** | [`/Users/ember/dev/zkml-research`](file:///Users/ember/dev/zkml-research) | `github.com/emberian/zkml-research` (`dev`) | `480+` | `2026-08-12` (`6df8cbf`) $\to$ `2026-11-11` (`b950c991`) | `137,911` Rust · `137,761` MD · `133,773` Py · `140K+` Lean (`162` `Selvage` files) | **3,442+ Lean 4** | Verifiable ML & encrypted-learning suite proving exact OCP `MXFP4` block-32 arithmetization, 0.72% MoE router binding, `Selvage` commit-then-audit (`AuthMapCommitment.lean` `7b3468acf`), and $p_{61} = 2^{61}-2^{54}+1$ vFHE (`CyclotomicInertia.lean`). |
| 12 | **`degg-research`** | [`/Users/ember/dev/degg-research`](file:///Users/ember/dev/degg-research) | `github.com/emberian/degg-research` | `113` | `2026-08-18` (`7c31c45`) $\to$ `2026-11-10` (`8af679e`) | `33,278` Rust · `20,545` MD · `10,372` TXT · `Lean 4` (`Ariadne`) | **Lean 4 Ariadne** + Rust/Typst | "Dark Egg" research repository developing the Dark Relation IR (`degg-cbe/v1`), Ariadne Lean 4 continuity proofs, `mma-accumulator-probe`, and CFTC/SEC regulatory filings (`CFTC-2026-1717`). |
| 13 | **`dclutch`** | [`/Users/ember/dev/dclutch`](file:///Users/ember/dev/dclutch) | Local/branch twin of Dragon's Clutch (`~/dev/dclutch`) | `6,831` | `2026-08-24` (`eff4e9126`) $\to$ `2026-09-09` (`6967e79cb`) | `1,174,796` Rust · `185,029` MD · `104,593` TS · `76,580` Lean · `58,520` Py | **2,694 Lean 4** | Gen-2 *Dragon's Clutch* 8-program Solana SBF suite (degree 0–3 B-spline complete-set integer collateral, checked KKT LP duality, Base-2 Q62 LMSR — zero float Bregman projection — deployed through Cohort 17 on devnet). |
| 14 | **`dragons-clutch`** | [`/Users/ember/dev/dragons-clutch`](file:///Users/ember/dev/dragons-clutch) | `github.com/emberian/dragons-clutch` (`main` `2,424` / `--all` `11,176`) | `4,878` | `2026-08-18` (`71491141a`) $\to$ `2026-09-01` (`8a3e72341`) | `1,432,586` Rust · `165,454` MD · `87,723` TS · `84,754` Py · `61,130` Lean | **1,966 Lean 4** | Founding repository of *Dragon's Clutch*, proving that a partition-of-unity B-spline collateral `Hoard` covers maximum payout across all reachable states with zero liquidations, zero margin debt, and exact integer conservation. |
| 15 | **`fn`** | [`/Users/ember/dev/fn`](file:///Users/ember/dev/fn) | `github.com/emberian/fn` (`dev`) | `18,800+` | `2026-09-18` (`0ce45c82d`) $\to$ `2026-11-13` (`9849fcebe`) | `91.5K` ACL2 (`203` `fn2` books; `652K` in `quarry/fn1`) · `432K` Lean 4 (`lean-meta`) | **ACL2 + Lean 4 `Fn2`** (`:owed` audit `9849fcebe`) | Verified NNTP + BPv7 DTN & versioned-store node (`fn.fg-goose.online` on `fn1` 6.6.0; `fn2` promoted to repo root on Nov 1 `49787612f`, 32 tests green, pilot proofs audited `:owed` on Nov 13). |
| 16 | **`leanuweave`** | [`/Users/ember/dev/leanuweave`](file:///Users/ember/dev/leanuweave) | `github.com/emberian/lean-uwueave` (`dev`) | `166` | `2026-08-10` (`aa7b93a`) $\to$ `2026-08-14` (`f145066`) | `119,181` Lean (`205` files) · `28,939` Rust · `15,204` MD · `6,943` Py | **4,603 Lean 4** | Mathlib-free Lean 4 formalization of join-semilattice document weaving (`Ancestral.clash_dichotomy` over Bailis `IConfluent`, `segmented_iff_properColoring` seam coloring, 6-cell `Preo` evidence, and 5-currency Pareto schedule synthesis) paired with Rust projection. |
| 17 | **`verifereum`** | [`/Users/ember/dev/verifereum`](file:///Users/ember/dev/verifereum) | `github.com/verifereum/verifereum` (with Dregg proofs) | `3` (on fork) | `2026-07-15` (`8107a32`) $\to$ `2026-07-25` (`bf8294d`) | `5,805` tracked files (HOL4 EVM separation logic) | **2,720 HOL4** (`SPEC_withdraw_nullifier_used_reverts`) | HOL4 EVM verification suite extended with axiom-free, door-scoped separation-logic bytecode proofs (`dreggVaultPathsScript.sml` from `0xd56`, `dreggBindPathsScript.sml` from `0x301`) over real `forge`-compiled runtime bytecode. |
| 18 | **`delvetalk`** / **`delvetalk2`** | [`/Users/ember/dev/delvetalk2`](file:///Users/ember/dev/delvetalk2) | `github.com/emberian/delvetalk` | `2,583` (`v2`) | `2026-10-08` (`adda16ec`) $\to$ `2026-10-15` (`fb2179968`) | Lean 4 (`Core4` + `Spween`) · Rust · Python · ATProto | **450+ Lean 4** | Programmable social object town (`delve.town`, **not** a Smalltalk-80 VM) where **Objective Bend** defines prototype behavior (`fix`/`mix`), **Spween** defines scenes, and **Lean 4** admits state changes under each object's `law`/`rule`/`want`. |
| 19 | **`cv`** (`clustervision`) | [`/Users/ember/dev/cv`](file:///Users/ember/dev/cv) | `github.com/emberian/cv` | `2,830` | `2026-05-29` (`17bb708a`) $\to$ `2026-11-14` (`d95e2143`) | `~102K` product Rust (`222K` total) · MD · Py · WASM (`cv-web`) | `0` (Rust OpenSession 0.3 IR engine) | Cross-harness agent session indexer across **22 harnesses**, demand-driven $O(1)$-heap JSONL codec, byte-surgical pruner (`cv prune`), deterministic distiller (`cv distill`), Zstd-Seekable `packs/` + `state.db`, `cv blame`, and `cv lanes --stranded`. |
| 20 | **`allgame`** | [`/Users/ember/dev/allgame`](file:///Users/ember/dev/allgame) | `github.com/emberian/allgame-home` (`dev`) | `227` | `2026-03-02` (`2bfea31`) $\to$ `2026-10-28` (`d5f236b`) | `46,275` Py · `392` MD | `0` (Python + channel MCP residents) | Persistent Tulip/Zulip resident-mind suite (`claude_resident`, `Yuè月`, `Kestrel`, and `MotherMythos` channel MCP, with `52` tools / `18` grouped ops and `4` cache tiers `T1`–`T4`; `konishi` is a lore protocol, not the harness). |
| 21 | **`automatafl`** | [`/Users/ember/dev/automatafl`](file:///Users/ember/dev/automatafl) | `github.com/emberian/automatafl` | `62` | `2015-09-09` (`ba8d3d9`) $\to$ `2026-11-02` (`c6652a5`) | `33,684` Rust · `9,301` Lean · `3,983` C/H · `2,640` Py | **441 Lean 4** | Decade-spanning (`2015–2026`) Hnefatafl (Tafl) board-game engine and Lean 4 formalization proving clean-play and conflict-resolution rules at $n = 11$ with Lichess-style telemetry and STARK turn verification. |
| 22 | **`don`** (*Descent of Nations*) | [`/Users/ember/dev/don`](file:///Users/ember/dev/don) | `github.com/emberian/don` | `1,003` | `2026-08-08` (`e1c7679c`) $\to$ `2026-10-04` (`f219bd03`) | `753,376` Rust · `99,231` MD · `64,966` Py · `11,129` JS · `6,571` C | `0` (`18,722,565` binary-oracle differential trials, `0` mismatches) | Clean-room Rust reimplementation of the 2003 lockstep RTS *Rise of Nations*, verified against the original Windows binary across 18.72M differential trials as a foundation for ZK-provable lockstep turn digests. |
| 23 | **`gowexp`** | [`/Users/ember/dev/gowexp`](file:///Users/ember/dev/gowexp) | `github.com/emberian/gowith-mechinterp` | `20` | `2026-06-24` (`ff2a119`) $\to$ `2026-06-24` (`be81471`) | `6,157` Py · `4,205` TXT · `869` MD · `186` HTML | `0` (13-model SAE mech-interp sweep) | Reproducible 13-model mechanistic interpretability study using Gemma Scope Sparse Autoencoders (SAEs) to test whether the `Gowith` relational-process conlang alters internal feature trajectories vs. surface rhythm controls. |
| 24 | **`negneg`** | [`/Users/ember/dev/negneg`](file:///Users/ember/dev/negneg) | `github.com/emberian/negneg` | `47` | `2026-05-17` (`dad4576`) $\to$ `2026-05-21` (`c759e39`) | `16,745` Py · `9,913` MD · `437` HTML | `0` (PyTorch training/retention study) | Empirical study of belief implantation, double-negation (`¬¬P`), and memory retention dynamics in `HRM-Text` and small language models, demonstrating transient implantation decay by step 6,000. |
| 25 | **`comp-theo`** | [`/Users/ember/dev/comp-theo`](file:///Users/ember/dev/comp-theo) | `github.com/emberian/comp-theo` | `13` | `2026-05-18` (`faf3fe2`) $\to$ `2026-05-19` (`947025b`) | `51,575` MD · `8,471` HTML · `4,180` Py · `396` Rust | `0` (Toy-model dynamics + `REVIEW.md`) | Exploratory computational-theology and small-model attractor dynamics repository, capped by a self-critical audit (`REVIEW.md`) documenting where toy-model metrics undercut headline claims. |
| 26 | **`dregg-site`** | [`/Users/ember/dev/dregg-site`](file:///Users/ember/dev/dregg-site) | Live: `https://www.dregg.net` (`dregg-anchor`) | `27` | `2026-07-14` (`bb79c8d`) $\to$ `2026-10-07` (`619e64f`) | `6,639` HTML · `902` MD · `473` JS · `163` Py | `0` (Zola static site) | Source repository for `www.dregg.net`, presenting Dregg as a *proof-native semantic computer* in the register of an illustrated technical monograph (`Gloock` / `Newsreader` / `League Spartan` / `JetBrains Mono`). |
| 27 | **`dregg-posters`** | [`/Users/ember/src/dregg-posters`](file:///Users/ember/src/dregg-posters) | `~/src/dregg-posters` (`@DreggNet` / `dregg.net`) | `40` | `2026-06-30` (`81c2d48`) $\to$ `2026-09-03` (`c2f0bd1`) | `1,775` TXT (29 ASCII posters) · `18` dated Typst/HTML sets · `1,399` MD | `0` (Backed by `CLAIMS-*.md` ledgers) | Dedicated home for all Dregg / DreggNet bilingual (`en` + `zh`) Typst broadsides, 88-column ASCII triptychs, and `CLAIMS-<date>.md` adversarial verification ledgers. |

---

### 5.2 Representative Primary-Source Code & Theorem Signatures from the Minor/Bridge Repos

While Dossiers 01–05 cover the deep internals of `breadstuffs`, `minidregg`, `nanodregg`, `DreggNet`, `zkml-research`, `dclutch`/`dragons-clutch`, and `fn`, here are the exact primary-source theorem and type signatures for the bridge and verification repositories in the Master Atlas:

1. **`/Users/ember/dev/dregg-serve-spec/ServeSpec.lean` ([lines 48–166](file:///Users/ember/dev/dregg-serve-spec/ServeSpec.lean#L48-L166), [#L223-L253](file:///Users/ember/dev/dregg-serve-spec/ServeSpec.lean#L223-L253))**:
   ```lean
   structure Response where
     status  : Nat
     reason  : Bytes
     headers : List (Bytes × Bytes)
     body    : Bytes
   deriving Repr, DecidableEq

   def serialize (r : Response) : Bytes := serializeWire (build r)

   theorem serialize_content_length (r : Response) :
       (build r).contentLength = r.body.length := rfl

   def runPipeline : List Stage → (Ctx → Response) → Ctx → Response
     | [],       handler, c => handler c
     | st :: rest, handler, c =>
       match st.onRequest c with
       | .respond r   => runResp rest c r
       | .continue c' => st.onResp c' (runPipeline rest handler c')

   theorem xfo_deployed :
       (SecurityHeaders.xfoName, SecurityHeaders.xfoVal) ∈ headers := by
     simp [headers]

   theorem nosniff_deployed :
       (SecurityHeaders.noSniffName, SecurityHeaders.noSniffVal) ∈ headers := by
     simp [headers]
   ```

2. **`/Users/ember/dev/dreggnet-engine/model/dreggnetArenaScript.sml` ([lines 36–137](file:///Users/ember/dev/dreggnet-engine/model/dreggnetArenaScript.sml#L36-L137))**:
   ```sml
   Datatype:
     hname = WellKnown num
           | Custom num num            (* (offset, length) into the region *)
   End

   Datatype:
     hentry = <| hname : hname ; voff : num ; vlen : num |>
   End

   Definition SIDECAR_BASE_def:
     SIDECAR_BASE = 2n ** 31
   End

   Datatype:
     parsed = <| arena : num list ; sidecar : num list ; entries : hentry list |>
   End

   Theorem resolve_length:
     !p off len. inbounds p off len ==> LENGTH (resolve p off len) = len
   Proof
     rw[resolve_def, inbounds_def] >> irule take_drop_len >> simp[]
   QED

   Theorem wf_parsed_values_total:
     !p. wf_parsed p ==>
         EVERY (\e. LENGTH (resolve p e.voff e.vlen) = e.vlen) p.entries
   Proof
     rw[wf_parsed_def, EVERY_MEM] >> metis_tac[wf_entry_value_length]
   QED
   ```

3. **`/Users/ember/dev/verifereum/examples/dreggVaultPathsScript.sml` ([lines 213–237](file:///Users/ember/dev/verifereum/examples/dreggVaultPathsScript.sml#L213-L237))**:
   ```sml
   Theorem SPEC_null_blk_used_revert   = GEN_ALL (pick 3414 (SOME 2187));
   Theorem SPEC_null_blk_fresh_pass    = GEN_ALL (pick 3414 (SOME 3465));
   Theorem SPEC_null_blk_revert_inner  = GEN_ALL (List.nth(p2187,0));
   Theorem SPEC_null_blk_revert_outer  = GEN_ALL (List.nth(p2187,1));

   Theorem SPEC_withdraw_nullifier_used_reverts =
     GEN_ALL (DISCH_ALL (SPEC_COMPOSE_RULE
       [U nullifier_used_setup, U revert_outer]));
   ```

---

## 6. Complete Site & Poster Atlas (`dregg-site`, `dregg-posters`)

### 6.1 `dregg-site` (`https://www.dregg.net`) — Route & Information Architecture Atlas

Served by Caddy on `dregg-anchor` (`/var/www/dregg-net`) from branch `codex-redesign` ([`dregg-site/DEPLOY.md`](file:///Users/ember/dev/dregg-site/DEPLOY.md#L1-L37)), `www.dregg.net` is structured around 12 primary routes documented in [`dregg-site/DESIGN-NOTES.md`](file:///Users/ember/dev/dregg-site/DESIGN-NOTES.md#L99-L120):

| Route | Title / Role in the Monograph | Core Thesis / Subject |
|---|---|---|
| `/` | **The Whole Egg** | Thesis of the proof-native semantic computer, semantic inversion, behavioral cells, the common receipt, and Dragon's Egg as kernel + world + inhabitant + game. |
| `/why/` | **Why Proof-Native** | Proof vs. audit, native meanings, cells defined by admissible refutations, constructive knowledge, certificates, and the digital-minds question. |
| `/receipt/` | **The Receipt** | Program identity, state linkage, selective revelation, recursive composition, and manufactured common knowledge. |
| `/contents/` | **Complete Magazine Index** | Full table of contents and literal four-status key (`relation proved`, `proof runtime works`, `cell/enactment integrated`, `product surface mounted`). |
| `/worlds/` | **Inhabited Worlds Hub** | DEOS, Delve, games (`Automatafl`, `The Descent`, `Path of Angels`), confined agents, and collective world organs. |
| `/operations/` | **Distributed Operations Repertoire** | Election, privacy/hiding, randomness, allocation, agreement, authority, and economics as distinct proof families. |
| `/network/` & `/interchain/` | **Finality & Foreign Chains** | Whole-history evidence, STARK-ified light clients (4 foreign chains), settlement artifacts, and fail-closed message boundaries. |
| `/build/` | **Lean-First Authoring Path** | Authoring predicates, derivations, graph rewriting, custom proof leaves, and witness-producing accelerators. |
| `/markets/` | **Fair Markets Hub** | Intent hub for proof-cleared markets (`/drex/` batch-clearing exchange and `/launchpad/` fair project launches). |
| `/laboratory/` | **Active Status Ledger** | Live honesty ledger pairing every proved relation with its cryptographic floor, formal residual, and mounting status. |
| `/coin/` | **`$DREGG` (Briefly)** | Three dry statements (`CA: XkeTXo1125vz5H9svJpGiw4JvLbN8VmMu9cmMvspump`); *"the token is not the architecture."* |
| `/blog/` | **Notes from the Workshop** | Technical dispatches and architectural essays. |

---

### 6.2 `dregg-posters` (`/Users/ember/src/dregg-posters`) — Complete Poster & Broadside Atlas

Stored in [`/Users/ember/src/dregg-posters`](file:///Users/ember/src/dregg-posters/README.md#L1-L12), the poster corpus comprises **29 standalone 88-column ASCII posters** (`*.txt`) and **18 dated Typst / HTML visual broadside sets** (`2026-07-17` through `2026-10-07`), governed by adversarial `CLAIMS-<date>.md` verification ledgers:

#### A. Standalone ASCII Broadsides (`*.txt`, June–July 2026)
- **Foundational & Triptych Series**:
  - `dregg-revealed.txt`, `triptych-i-the-egg.txt`, `triptych-ii-the-dragon.txt`, `triptych-iii-the-realm.txt`, `one-cell.txt`, `the-fold.txt`, `the-turn-is-a-theorem.txt`, `the-narrow-waist.txt`, `the-proof-carries.txt`.
- **Orb / `DreggNet` Series**:
  - `why-dragons-orb.txt`, `one-night-the-orb.txt`, `orb-motion-i-ingress.txt`, `orb-motion-ii-machine.txt`, `orb-motion-iii-egress.txt`, `orb-certified.txt`, `the-orb-answers.txt`, `proven-i-handshake-with-the-world.txt`, `proven-ii-one-spec-many-orbs.txt`, `proven-iii-down-to-the-metal.txt`, `the-verified-tailnet.txt`, `nobody-proved-the-internet.txt`, `post-quantum-quorum.txt`, `privacy-sovereign.txt`.
- **Verification Discipline & Honesty Series**:
  - `eli5-formal-verification.txt`, `refinement-is-not-security.txt`, `proven-floor.txt`, `prove-the-floor-false.txt`, `the-last-axiom.txt`, `the-honest-cut.txt` (paired with `the-honest-cut-CLAIMS.md`), `the-seams.txt`, `the-vk-flip.txt`, `datacake-down-to-the-bytes.txt`, `proven-lighter.txt`.
- **Language, Worlds, & Swarm Infrastructure Series**:
  - `houyhnhnm.txt` (Objective Bend / Faré's Houyhnhnm computing), `algebraic-circuits.txt`, `config-is-proof.txt`, `everything-is-an-event-loop.txt`, `glass-box.txt`, `clustervision.txt` (`cv`), `the-confined-grain.txt`, `verifiable-agent-cloud.txt`, `dreggnet-cloud.txt`, `docuverse.txt`, `knowledge-graph.txt`, `the-federation.txt`, `the-forking-server.txt`, `the-arcade.txt`, `the-dark-bazaar.txt`, `the-coin.txt`, `zk-oracle.txt`, `coordination-security.txt`, `discord-bot.txt`, `goodnight-mesh.txt`, `the-night-watch.txt`, `shipping-this-week.txt`, `week-of-jul-06.txt` (paired with `week-of-jul-06-CLAIMS.md`).

#### B. Dated Bilingual (`en` + `zh`) Typst & HTML Broadside Sets (`July – October 2026`)
1. `2026-07-17-typst/` — First Typst broadside series (night-glass plaques over full-bleed `spwashi` art).
2. `2026-07-23-typst/` — Paired with [`CLAIMS-2026-07-23.md`](file:///Users/ember/src/dregg-posters/CLAIMS-2026-07-23.md): full adversarial audit of every public claim on the July 23 poster wave.
3. `2026-07-28-typst/`, `2026-07-30-typst/`, `2026-07-31-typst/` — Including *Two Species, Same Bytes* (Mina Pickles/Kimchi devnet wrap-key registration at block `543252`).
4. `2026-08-01-typst/`, `2026-08-03-typst/` — Path of Angels & Carrier deployment sets.
5. `2026-08-09-loom/`, `2026-08-09-ole-dcom/` — Component-architecture essays comparing Dregg's capability object model with Loom and OLE/DCOM.
6. `2026-08-13-typst/` — *Which Model?* (`poster-8-which-model-en.png` + `CLAIMS-2026-08-13.md`).
7. `2026-08-25-plan-to-compost-three/` — Longform HTML essay on Compost Development.
8. `2026-08-26-ascii/` & `2026-08-26-typst/` — The August 6-pillar rotation ([`POSTER-BRIEFS-2026-08.md`](file:///Users/ember/src/dregg-posters/POSTER-BRIEFS-2026-08.md#L1-L156)): *No Liquidations. Ever.* (Dragon's Clutch), *The Branch Number Says No* (Selvage hash gate, rejecting `Weft E` branch 6 vs Cauchy MDS branch 25 in 6.8 seconds), *The Fix Is a Theorem* (Orb HTTP response-splitting theorem), and *Make the Digest a Proof* (DoN 18,722,565 differential trials).
9. `2026-08-31-typst/` — Late-August synthesis wave.
10. `2026-09-03-typst/` — Posters 19–23: **The `dClutch` Set** (`architecture en+zh`, `enables`, `no-waste en+zh`, `next`, `devnet` — commit `c2f0bd1`).
11. `2026-09-07-group-approximation/` — Mathematical broadside on group approximation and algebraic bounds.
12. `2026-09-24-typst/` & `2026-10-07-typst/` — Autumn synthesis broadsides covering `minidregg` and `fn`.
