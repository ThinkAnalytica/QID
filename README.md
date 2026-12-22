<p align="center">
  <img src="docs/icon.svg" width="240" height="240" alt="The Qid icon, animated: a neon Q floating at the end of a corridor of streaming text">
</p>

<h1 align="center">Qid</h1>

<p align="center">
  <b>An experimental coin, designed so that anyone can mine it on an ordinary computer.</b><br>
  The future home of its node and miner, and a look at the explorer we are building for it.
</p>

<p align="center">
  <a href="#see-the-chain">See the chain</a> ·
  <a href="#the-node-and-miner">The node and miner</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#the-rules">The rules</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#straight-answers">Straight answers</a>
</p>

<p align="center">
  <img src="docs/demo.webp" width="880" alt="Fifteen seconds of the Qid explorer: a corridor of streaming neon text with block windows, which bends into a ring, twists into a drill, splits in two, and flies to the Genesis field">
</p>

> [!IMPORTANT]
> **The node and miner code is not in this repository yet. It is coming soon.** For now there is only this page and its pictures.
> Today the node runs only as a private test network, a *devnet*, on our own computer. There is no public network, no Qid have
> been created, and there is nothing to buy.
>
> **Qid is an experiment. We will never push an exchange listing.** Qid is for mining, holding and using as currency, not for
> price speculation.

---

## See the chain

What you just watched is the **Qid explorer**. A block explorer is a tool for looking inside a blockchain, and most of them are
plain tables. This one is a place: four giant terminals, a chain of neon windows running back into the dark, and one prompt.
You fly through it, and you reshape it by typing code.

> [!NOTE]
> There is no public version of the explorer to try yet, and its code stays private. Everything it shows is **simulated**,
> including the qubits: the 8,192-bit Genesis field comes from a demo ceremony that used a simulated device. Only the emission
> schedule is real. Connecting the explorer to real blocks is planned.

Everything in it stands for a part of Qid's design. Private transfers, their proofs and the Genesis 8192 block are not in the node
yet:

| What you see | What it is |
|---|---|
| **The floor** | Mining attempts. Lucky hashes run hot, pink and amber; ordinary ones stay cool |
| **The left wall** | Transfers. Sender, receiver and amount are bars, because Qid is designed to be private by default |
| **The right wall** | Network chatter: peers, relays, tickets, proofs |
| **The ceiling** | The rules, written as code |
| **The windows** | Blocks. Each new one slams in at the front and pushes the rest back |
| **The light at the end** | Block 0, *Genesis 8192*: 8,192 bits, exactly 4,096 ones and 4,096 zeros |
| **The seat bar** | The current round. 30 blocks, 30 seats, and the lowest ticket glows |

### You reshape it by typing

<table>
  <tr>
    <td width="50%"><img src="docs/ring.webp" alt="The corridor bent into a ring of thirty seats around a list of tickets"><br>
      <b><code>round(6139)</code></b><br>The corridor bends into a ring of 30 seats. The lowest ticket so far burns gold.</td>
    <td width="50%"><img src="docs/mine.webp" alt="The corridor twisted into a spiral, with the block windows fanned out"><br>
      <b><code>mine()</code></b><br>The room becomes a drill, and the chain fans out into a spiral staircase.</td>
  </tr>
  <tr>
    <td><img src="docs/quantum.webp" alt="The corridor swaying, every letter doubled in pink and cyan"><br>
      <b><code>quantum()</code></b><br>Everything sways in two states at once. <code>measure()</code> collapses it.</td>
    <td><img src="docs/shield.webp" alt="Every word on the walls replaced by glowing bars"><br>
      <b><code>shield()</code></b><br>Everything redacted, for effect. In the real design sender, receiver and amount are hidden; blocks, tickets and rewards stay public.</td>
  </tr>
  <tr>
    <td><img src="docs/tty.webp" alt="A flat terminal with block windows stacked vertically"><br>
      <b><code>tty()</code></b><br>The walls fold flat into one plain terminal, and blocks scroll up like output.</td>
    <td><img src="docs/genesis.webp" alt="A large glowing field of 8,192 coloured bits above a window titled block 0"><br>
      <b><code>block(0)</code></b><br>Warp to the far end of the chain, where the light is block 0.</td>
  </tr>
</table>

Your code is coloured as you type, the tab key finishes it, and a typo gets a proper compiler error:

<p align="center"><img src="docs/error.webp" width="760" alt="error: cannot find quantam in this scope. did you mean quantum()?"></p>

When a round settles, everything stops dead so you can read who won. Then it all rushes on.

<p align="center"><img src="docs/music.webp" width="760" alt="The corridor frozen, with a gold window reading: The music stopped. Lowest ticket wins the round."></p>

<details>
<summary><b>What you can type, and how it looks on a phone</b></summary>
<br>

| Code | What it does |
|---|---|
| `block(1042)`, `block(tip - 5)`, `chain[-5]` | Fly to a block |
| `block(1042).transfers` | A block's transfers, as much of them as anyone may see |
| `round(6139)`, `round(6139).tickets` | A round as a ring, or as a list with the lowest ticket first |
| `find(0x9c41)` | Look for a recent block by the start of its id |
| `supply` | What is mined, what comes next, and when it ends |
| `view_key()` | What *you* would see of your own transfer (a made-up example) |
| `mine()` `quantum()` `shield()` `tty()` | Change the room. Combine them: `mine() + quantum()`. `measure()` ends `quantum()` |
| `speed = 2`, `glow = 2`, `wobble = 3` | Tune it |
| `freeze()`, `clear()`, `live()`, `help()` | Stop, reset, jump to the newest block, list everything |

<p align="center"><img src="docs/phone.webp" width="260" alt="The explorer on a phone: the corridor, a block window, the prompt and six keycap buttons"></p>
</details>

## The node and miner

One program does both jobs. It keeps the chain, checks every rule, talks to other nodes, and mines too, unless you turn mining
off. It is written in Rust.

**Mining works like musical chairs in reverse: nobody is knocked out, and one ticket wins.** Computers race to add the next block
to the chain. Each block they find comes with a random-looking number, its *hash*, and that number is its ticket. A round is 30
blocks. When the music stops, the lowest number wins the round's prize. A block that came second in its race still counts, as long
as a later block picks it up in time.

The aim is that your chance matches your share of the work, so pretending to be a hundred people gains you nothing.

> [!WARNING]
> **One known gap is still open.** While late tickets are being accepted, a miner can keep making tickets for the round that just
> ended, already knowing the number to beat. In our simulations, miners who did this earned about 7% more than their share. It
> has to be solved, or accepted openly, before the rule is final.

<p align="center"><img src="docs/round.svg" width="880" alt="One round: 30 blocks of tickets, 10 blocks for late tickets, then 1 block that pays the winner"></p>

**The supply is fixed at 100,000,000 Qid**, all of it mined, released over about 360 years. The reward for each block
steps down 10% about once a year. Some other coins cut theirs in half overnight.

<p align="center"><img src="docs/emission.svg" width="880" alt="The Annual Tenth: the reward climbs to 20 Qid per block, then falls about ten percent a year to a floor of 0.6, while the total mined passes 60 million by year 60, on its way to 100 million"></p>

### Built to be checked

This describes today's devnet, where every transfer is visible. When transfers become private, the signatures and the supply
check will have to work differently, and that part isn't built.

- **Two signatures on every transfer.** One is Ed25519, which is widely used today. The other is ML-DSA-65, a newer standard
  designed to resist quantum computers. A transfer counts only if both are valid.
- **Mining on ordinary computers.** Mining uses RandomX, a puzzle designed for normal processors. Qid's version has its own
  setting (a *salt*), so work done for another chain can't be reused here.
- **The money adds up after every block.** The node compares every coin in existence with the emission table each time.
- **History can be replayed.** A node re-checks its whole stored history when it starts, and refuses to start if the file is
  damaged. Two cases only give a warning: a last record cut short by a crash, which is set aside, and an empty file.
- **A second program.** A separate checker, written in Python, rebuilds the ledger from the raw blocks and must reach the same
  result. It doesn't check signatures or RandomX hashes, and the same author wrote both, so it is not an independent review.
- **A schedule with a fingerprint.** The whole emission table boils down to one SHA-256 hash, which is committed in the devnet's
  first block: `7105cb895906978ed2569c084b8e972e760adca0bd18c9abd05b674ebc8f2ac2`

## Run it

> [!NOTE]
> This is how it runs for us today. **You can't run it yet, because the code isn't here**, and some commands may change before it
> is. This first version is a devnet: it only ever talks to your own computer.

You will need Rust 1.89 or newer, CMake, a C++ compiler and Python 3. Each node uses about 300 MB of memory and one CPU core.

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

| Rule | Value | Status |
|---|---|---|
| Supply | Exactly 100,000,000 Qid. No premine, no founder share, no reserve | Decided |
| Emission | 2.5, 5, 10, then 20 Qid per block; then 10% less about every 382 days; a long floor of 0.6 until about year 299; then a slow fade, ending about year 360 | Decided |
| Privacy | Every transfer hides sender, receiver and amount | Decided, **not built yet** |
| Genesis | *Genesis 8192*: a public ceremony with measured qubits | Decided, demo only |
| Reward maturity | Spendable after 1,000 blocks, about 33 hours | Decided |
| Proof of work | RandomX | Recommended |
| Block time | 2 minutes, difficulty adjusted every block | Recommended |
| Round | 30 blocks, then 10 for late tickets | Recommended, still being tested |
| Reward split | 20% and all the fees to the miner of the block, 80% to the winner of the round | **Proposal, untested** |
| Keys | ML-DSA-65 with Ed25519, and an SLH-DSA recovery key | Recommended for visible transfers, to be reworked for private ones; the recovery key is a placeholder |

### What this version does not do

- **No privacy yet.** Transfers in the devnet are fully visible. Shielded transfers are a separate, later piece of work.
- **No real network.** The node refuses any address outside your own computer.
- **No wallet.** Devnet keys are made from public labels, so anyone can recompute them.
- **No outside audit.** Nobody independent has reviewed the code or its cryptography.

## Roadmap

| | Stage | When |
|---|---|---|
| ✅ | First draft of the specification, and a laboratory of repeatable experiments | Drafted; some key experiments are still to run |
| 🔨 | Private devnet: this node and miner | **Now** |
| 📦 | The core files published here | Soon |
| 🌐 | Public testnet. Anyone can mine; testnet Qid have no value | Target: **February or March 2027** |
| 🛡️ | Private transfers built | Before the audits |
| 🔍 | Independent audits, legal review, and the Genesis 8192 ceremony | Before mainnet |
| 🚀 | Mainnet | Target: **2027**, only if every stage above is passed |

These dates are targets, not promises. Each stage still has to pass its own checks, and mainnet happens only if the audits and
the legal review come back clean. If something isn't ready, the date moves.

### Coming to the explorer

Planned, not built:

- [ ] `connect("devnet")`: the same room, showing real blocks from a node on your own computer
- [ ] `fork()`: the corridor splits in two when two miners find a block at once, and one side wins
- [ ] `watch(round)`: the ring fills seat by seat, live
- [ ] `diff(a, b)`: two blocks side by side, with the differences lit
- [ ] `rewind(n)`: time runs backwards
- [ ] `theme("ice")`: the whole room re-lit
- [ ] `listen()`: every attempt a tick, every block a chord, until the music really does stop

## Straight answers

<details>
<summary><b>How do you say Qid?</b></summary>
<br>Like <i>quid</i>. Some people say <i>kid</i>, and that is fine too. It is written like a name: Qid.
</details>

<details>
<summary><b>Can I mine it today?</b></summary>
<br>No. There is no public network yet. The testnet will be the first chance, and testnet Qid have no value.
</details>

<details>
<summary><b>Can I buy it?</b></summary>
<br>No. There is no presale, no token sale and no allocation. Every Qid will be mined.
</details>

<details>
<summary><b>Will I need special hardware, or a quantum computer?</b></summary>
<br>No. Mining is meant for ordinary computers. Quantum hardware appears once, in the public ceremony that makes block 0.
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

Nothing here is an offer, an investment, financial advice or a promise of value. Experimental software can fail; never use money
you cannot lose.

<p align="center"><br><img src="docs/icon.svg" width="72" height="72" alt=""><br><sub>Qid is an experiment by ThinkAnalytica.</sub></p>
