<p align="center">
  <img src="docs/icon.svg" width="240" height="240" alt="The Qid icon, animated: a neon Q floating at the end of a corridor of streaming text">
</p>

<h1 align="center">Qid</h1>

<p align="center">
  <b>A research project for digital cash. Can ordinary computers verify quantum work?</b><br>
  The future home of its testnet code, and a look at its <a href="https://explorer.qid.cash">explorer</a>, which is open.
</p>

<p align="center">
  <a href="#two-testnets">Two testnets</a> ·
  <a href="#see-the-chain">See the chain</a> ·
  <a href="#the-randomx-testnet-node">The node</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#the-rules">The rules</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#straight-answers">Straight answers</a>
</p>

<p align="center">
  <a href="https://explorer.qid.cash"><img src="docs/explorer-demo.webp" width="880" alt="Fifteen seconds of the Qid Explorer: blocks arrive, a round is paid, the ring with its needle turns, then the recorded test chain is checked and an attempt to cheat is caught"></a>
</p>

> [!IMPORTANT]
> **Research stage. No mainnet exists, no Qid exist, and there is nothing to buy.**
> The code isn't in this repository yet; for now there are only this page, its pictures and two small test files.
>
> **Qid is an experiment. We will never push an exchange listing.** Qid is for mining, holding and using as currency, not for
> price speculation.

---

## Two testnets

A testnet is a network for testing, and its units have no value. Qid has two, because it asks two questions. Only RandomQ can lead
to a mainnet, a network whose units are meant to be used as money.

| | RandomX testnet | RandomQ testnet |
|---|---|---|
| **Its job** | A classical reference: how a network behaves when computers crash, split or cheat | To measure what it costs an ordinary computer to check work done by a quantum processor |
| **Computers** | Ordinary processors | Simulators and comparison programs first, quantum processors later |
| **Order of records** | Proof of work | One designated sequencer, checked by two followers. That is not decentralised |
| **Simulation on our own computers** | Yes. The lottery, block space and security were simulated. | Yes. An earlier prototype and version 1, on one computer. |
| **Run on quantum hardware** | Not needed. It uses ordinary processors. | No. Nothing from RandomQ has been sent to a quantum computer. |
| **Tested by us, against our own rules** | Yes, with automated tests and private networks on one computer. The lottery’s settings are under review. | Under way. The figures of version 1 will be published after its review. |
| **Verified by somebody independent** | No. Nobody outside the project has reviewed or repeated a result. | No. Nobody outside the project has reviewed or repeated a result. |
| **Public network** | None. Planned for February or March 2027, if its checks are passed by then. | None. No date is set. |
| **Can it become a mainnet?** | **No, never** | Only if independent testing supports it. The target is 2030 |

A quantum computer was used once, for the rehearsal of Genesis 8192. That rehearsal belongs to neither testnet.

If RandomQ isn't ready in 2030, the launch waits. RandomX does not step in, and no test balance ever turns into Qid.

> [!NOTE]
> Checking RandomQ on a laptop, at a size that matters, is what we hope to achieve. **We have not shown that it is possible.**
> [How one experiment would run](https://thinkanalytica.com/randomq/) · [What has run so far](https://thinkanalytica.com/evidence/) ·
> [The whitepaper, draft 0.5.1](https://whitepaper.qid.cash/)

## See the chain

The **[Qid Explorer](https://explorer.qid.cash)** is open. An explorer is a page for looking inside a blockchain. A green switch lets you
choose between two chains:

| | **Demo** | **Testnet** |
|---|---|---|
| What you see | An invented chain that follows the RandomX testnet's rules | A recording of a private test: 1,060 blocks, mined with RandomX by four nodes on one Mac |
| Blocks | A new one about every 3 seconds | From block 1 to block 1,060. You can play it back |
| Can you check it? | No, it is invented | **Yes.** Your own browser does it |

It is not a live network, because no public Qid testnet exists yet. Nothing it shows has value or ever turns into Qid.

<p align="center"><img src="docs/explorer-chain.webp" width="880" alt="The first page: the number of blocks, a search field, the newest blocks as small windows, and the current round with its thirty seats"></p>

### Don't trust it, check it

One button makes your browser work through the whole recording from its raw bytes. Then you can try to cheat, and see how it's caught. The check can't show that
the blocks were really mined, and it doesn't check the signatures.

<p align="center"><img src="docs/explorer-caught.webp" width="880" alt="Caught: block 401 pays 600 units for round 12, but its pot holds 60"></p>

### The music stops

Thirty blocks make a round, and the lowest ticket wins. Sometimes a block that lost the race for its place still wins the round. That happened once in the
recording, in [round 6](https://explorer.qid.cash/#/testnet/round/6):

<p align="center"><img src="docs/explorer-late-winner.webp" width="880" alt="Round 6 of the recording: a dotted needle, because a late ticket by test node 2 won"></p>

## The RandomX testnet node

This is the software of the RandomX testnet. What it mines are test units without value. One program does both jobs. It keeps the chain, checks every rule, talks to other nodes, and mines too, unless you turn mining
off. It is written in Rust.

**Mining works like musical chairs in reverse: nobody is knocked out, and one ticket wins.** Computers race to add the next block
to the chain. Each block they find comes with a random-looking number, its *hash*, and that number is its ticket. A round is 30
blocks. When the music stops, the lowest number wins the round's prize. A block that came second in its race still counts, as long
as a later block picks it up in time.

The aim is that your chance matches your share of the work, so pretending to be a hundred people gains you nothing.

> [!WARNING]
> **Some gaps are still open.** While late tickets are being accepted, a miner can keep making tickets for the round that just
> ended, already knowing the number to beat. In our simulations, miners who did this earned 7 to 8% more than their share. We have
> found settings that bring this below 1%, but they make another attack pay better, and they are not adopted yet. A miner can also
> leave for another coin when a round is nearly decided. Every fix we tested for that brings a new problem.

<p align="center"><img src="docs/round.svg" width="880" alt="One round: 30 blocks of tickets, 10 blocks for late tickets, then 1 block that pays the winner"></p>

**The proposed supply of a mainnet is exactly 100,000,000 Qid**, released over about 360 years. Nothing has been issued, and test
units are not part of it. The testnet follows the same schedule so that we can test it. The reward for each block
steps down 10% about once a year. Some other coins cut theirs in half overnight.

<p align="center"><img src="docs/emission.svg" width="880" alt="The Annual Tenth: the reward climbs to 20 Qid per block, then falls about ten percent a year to a floor of 0.6, while the total mined passes 60 million by year 60, on its way to 100 million"></p>

### Built to be checked

This describes today's devnet, where every transfer is visible. When transfers become private, the signatures and the supply
check will have to work differently, and that part isn't built.

- **Two signatures on every transfer.** One is Ed25519, which is widely used today. The other is ML-DSA-65, a newer standard
  designed to resist quantum computers. A transfer counts only if both are valid.
- **Mining on ordinary computers, on this testnet only.** It uses RandomX, a puzzle designed for normal processors. Qid's version
  has its own setting (a *salt*), so work done for another chain can't be reused here.
- **The money adds up after every block.** The node compares all test units in existence with the emission table each time.
- **History can be replayed.** When it starts, a node checks the rules and signatures of its whole stored history again. It
  remembers the proof of work it has already checked; the `replay` command computes that again too. It refuses to start if the
  file is damaged. Two cases only give a warning: a last record cut short by a crash, which is set aside, and an empty file.
- **A second program.** A separate checker, written in Python, rebuilds the ledger from the raw blocks and must reach the same
  result. It doesn't check signatures or RandomX hashes, and the same author wrote both, so it is not an independent review.
- **A schedule with a fingerprint.** The whole emission table boils down to one SHA-256 hash, which is committed in the devnet's
  first block: `7105cb895906978ed2569c084b8e972e760adca0bd18c9abd05b674ebc8f2ac2`

## Run it

> [!NOTE]
> This is how it runs for us today. **You can't run it yet, because the code isn't here**, and some commands may change before it
> is. This first version is a devnet: it only ever talks to your own computer.

You will need Rust 1.89 or newer, CMake, a C++ compiler and Python 3. Each node uses about 300 MB of memory and one CPU core,
and more cores while it catches up.

**Start a small network.** Run this from the project folder; it takes about 10 to 15 minutes. Four nodes mine 220 blocks, then
prove that they agree. One of them is killed halfway and has to come back with its history intact:

```bash
scripts/devnet.sh
```

**Run one node and mine with it:**

```bash
cargo run --release -- run \
  --genesis genesis/devnet-fast.json \
  --data devnet-data/solo \
  --listen 127.0.0.1:19001 --control 127.0.0.1:19002 \
  --key miner1 --threads 1
```

**Ask it things** from another terminal. Swap `status` for any command in the first table below. The second table lists options
for the `run` command above.

```bash
cargo run --release -- ctl 19002 status
```

| Command | What it does |
|---|---|
| `status` | Height, newest block, difficulty, peers, blocks mined here |
| `block 41` | One block, with its transfers, tickets and round receipt |
| `balance ADDRESS` | What that address can spend now, and what is still maturing. `status` shows your own address as `payout` |
| `pause`, `resume` | Stop or start mining |
| `stop` | Shut the node down |

| Option | What it does |
|---|---|
| `--threads N` | Mining threads. The default is 1; use 0 to run a node without mining |
| `--key LABEL` | Who gets the rewards. On a devnet this is a public label, **not a wallet** |
| `--peer 127.0.0.1:PORT` | Another node on your computer to connect to. Repeat it for more |
| `--genesis FILE` | Which network. `devnet-fast` makes a block about every 3 seconds, `devnet-120s` every 2 minutes |

## The rules

Where a rule belongs to one network only, the table says so.

| Rule | Value | Status |
|---|---|---|
| Supply of a mainnet | Exactly 100,000,000 Qid. No premine, no founder share, no reserve | Decided; nothing issued |
| Its schedule | 2.5, 5, 10, then 20 Qid per block; then 10% less about every 382 days; a long floor of 0.6 until about year 299; then a slow fade, ending about year 360 | Decided; the block timing needs a review for RandomQ |
| Privacy | Every transfer hides sender, receiver and amount | Decided, **not built yet** |
| First block of a mainnet | *Genesis 8192*: a public ceremony with measured qubits | Decided; the measuring was practised once on an IBM chip |
| Work that could secure a mainnet | Quantum work that ordinary computers can check (RandomQ) | Direction decided; **not shown to be possible** |
| Proof of work, RandomX testnet only | RandomX | Decided |
| Reward maturity, RandomX testnet | Spendable after 1,000 blocks, about 33 hours | Decided |
| Block time, RandomX testnet | 2 minutes, difficulty adjusted every block | Proposed; our runs use 3 seconds |
| Round, RandomX testnet | 30 blocks, then 10 for late tickets | Tested in simulation; the settings are under review |
| Reward split, RandomX testnet | 20% and all the fees to the miner of the block, 80% to the winner of the round | Tested in simulation; under review |
| Rewards for quantum work | None proposed | Open |
| Keys | ML-DSA-65 with Ed25519, and an SLH-DSA recovery key | Proposed for visible transfers, to be reworked for private ones; the recovery key is a placeholder |

### What this version does not do

- **No privacy yet.** Transfers in the devnet are fully visible. Shielded transfers are a separate, later piece of work.
- **No real network.** The node refuses any address outside your own computer.
- **No wallet.** Devnet keys are made from public labels, so anyone can recompute them.
- **No outside audit.** Nobody independent has reviewed the code or its cryptography.

## Roadmap

These are proposed objectives, not promises. A step counts as done only when dated evidence supports it, and a date moves if the
evidence is late.

| Year | Objective |
|---|---|
| **2026, now** | A separate baseline for each testnet. The RandomX node runs privately; RandomQ's first version runs in simulation |
| **2027** | More RandomX testing, and first comparisons of RandomQ simulations with quantum hardware. A public **RandomX testnet** is planned for February or March, if its checks are passed by then |
| **2028** | Other people and providers repeat the results |
| **2029** | A candidate protocol is evaluated, and its operation is rehearsed |
| **2030** | A public decision whether to launch the **RandomQ mainnet**, with the reasons to launch or to wait |

Before the public testnet opens, the lottery's settings have to be decided, the node has to be compared with our laboratory, outside
review has to begin, and a legal review is due. [What has to be true before a mainnet](https://whitepaper.qid.cash/#readiness)

## Straight answers

<details>
<summary><b>How do you say Qid?</b></summary>
<br>Like <i>quid</i>. Some people say <i>kid</i>, and that is fine too. It is written like a name: Qid.
</details>

<details>
<summary><b>Can I mine Qid on my laptop?</b></summary>
<br>No. No mainnet exists, so there is no Qid to mine. When the RandomX testnet opens to the public, a laptop will be able to mine
test units there. They have no value and never turn into Qid.
</details>

<details>
<summary><b>Can I buy it?</b></summary>
<br>No. There is no presale, no token sale and no allocation. No Qid exist. Anyone who offers you some is lying.
</details>

<details>
<summary><b>Will Qid launch on RandomX if RandomQ takes longer?</b></summary>
<br>No. RandomX will stay a research testnet. If RandomQ needs more work in 2030, we'll publish the outstanding questions and
continue testing.
</details>

<details>
<summary><b>Does a quantum computer secure Qid today?</b></summary>
<br>No. No mainnet exists, and no quantum computer orders or checks anything in Qid. One was used once, in a practice run for a
future first block.
</details>

<details>
<summary><b>Is it quantum-proof?</b></summary>
<br>Nobody can promise that. Today's devnet uses signatures that NIST standardised to resist quantum computers, next to a classical
one, so a forger would have to break both. Private transfers will need a different design, and none of this has been audited.
</details>

<details>
<summary><b>Will it be listed on exchanges?</b></summary>
<br>We will never push a listing. Nobody needs our permission to list a coin like this, so others might. But we won't apply, pay
fees, make markets or promote a price.
</details>

More at [qid.cash](https://qid.cash).

## License

No license has been chosen yet, so all rights are reserved for now.

Nothing here is an offer, an investment, financial advice or a promise of value. There is nothing to buy, so do not pay anyone for
Qid. Experimental software can fail.

<p align="center"><br><img src="docs/icon.svg" width="72" height="72" alt=""><br><sub>Qid is an experiment by ThinkAnalytica.</sub></p>
