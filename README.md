### Hi, I'm lebat7 👋

Rust developer on **Solana** and discretionary **macro trader** (CME FX futures).
I build low-latency on-chain tooling and I measure before I believe:
my liquidation engine ran in shadow mode against mainnet before risking any capital.

🌐 **[lebat7.github.io](https://lebat7.github.io)**

**Looking for:** a role in Web3 — Rust / Solana engineering, MEV & liquidations, or DeFi risk.

#### Projects

- **[kamino-liquidator](https://github.com/lebat7/kamino-liquidator)** — Kamino Lend liquidation
  engine in Rust: byte-exact decoders for KLend reserves, obligations and Scope oracles,
  fresh-price health recomputation, and live shadow tools streaming accounts over Yellowstone gRPC.
  Tests run against mainnet fixtures.
- **[solana-sniper-architecture](https://github.com/lebat7/solana-sniper-architecture)** — architecture
  and source excerpts of a 16-crate Solana trading bot: ShredStream + Geyser detection,
  hand-rolled transactions (no `solana-sdk`), Jito + direct-TPU sending. And the
  measurements that made me stop it.

#### Stack

Rust · Tokio · tonic / gRPC · Yellowstone Geyser · ShredStream · Jito · Solana JSON-RPC · Python

#### Trading

Intraday / swing on CME FX futures (6E, 6S, 6B), top-down macro read led by the dollar.
That's where the habit comes from: a thesis first, then data to prove or kill it.
