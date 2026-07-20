# THEA Bridge Relayer

The off-chain relayer for **THEA**, the cross-chain bridge between the
[Polkadex](https://polkadex.trade) Substrate chain and Ethereum / EVM networks.

The relayer is the process that sits between the two chains: it watches both
endpoints, translates events into signed cross-chain messages, and submits them
to the other side — driving deposits and withdrawals through the bridge in both
directions.

## What it does

```
        Ethereum / EVM                  Relayer                 Polkadex (Substrate)
   ┌─────────────────────┐        ┌──────────────────┐        ┌──────────────────────┐
   │ TheaLatest contract │── evt─►│ EvmClient        │        │                      │
   │  DepositEvent       │        │  (ethers-rs, ws) │──msg──►│  THEA pallet          │
   │  DepositEventOb     │        │                  │        │  (subxt)             │
   │                     │◄─tx────│ SubstrateClient  │◄──evt──│  outgoing messages   │
   └─────────────────────┘        │  (subxt)         │        └──────────────────────┘
                                  └──────────────────┘
```

- **EVM → Substrate:** subscribes to `DepositEvent` / `DepositEventOb` logs from
  the THEA contract over a websocket and forwards them to the Polkadex THEA
  pallet as deposits.
- **Substrate → EVM:** subscribes to the Polkadex event stream, picks up
  outgoing messages by nonce, gathers the validator ECDSA signatures, and submits
  them to the `TheaLatest` contract (`handle_substrate_message_with_proof`).
- **Ordering:** message flow is nonce-driven in both directions so events are
  relayed exactly once and in order.

## Architecture

The relayer is assembled with a **type-state builder** (`RelayerBuilder`) that
requires both clients to be configured before `build()` will compile, then runs
its event loops concurrently on Tokio:

| Module | Responsibility |
|--------|----------------|
| `src/relayer.rs` | `RelayerBuilder` / `Relayer` — wires the two clients and spawns the relay tasks via `run()`. |
| `src/evmclient.rs` | Ethereum side (`ethers-rs`): event subscriptions, validator-index lookups, and submitting signed messages to the contract. |
| `src/substrateclient.rs` | Polkadex side (`subxt`): event subscription, deposit handling, outgoing-nonce tracking. |
| `src/cli.rs` | Command-line configuration (`structopt`). |
| `src/builder.rs` / `src/traits.rs` | Builder plumbing and shared traits. |
| `src/error.rs` | Unified `RelayerError` type. |
| `thea_abi.json` | ABI of the THEA contract the relayer talks to. |
| `src/metadata.scale` | SCALE metadata for the Polkadex runtime used by `subxt`. |

## Tech stack

- **Rust** (edition 2021), async on **Tokio**
- **ethers-rs** — Ethereum client, websocket event subscriptions
- **subxt** / **subxt-signer** — Substrate (Polkadex) client and signing
- **secp256k1**, **k256**, **ecdsa**, **vrf** — validator signature & VRF handling
- **parity-scale-codec** / **scale-info** — SCALE encoding
- **sled** — embedded storage
- **actix-web** — HTTP surface
- Substrate primitives from `polkadot-sdk` (`sp-core`, `sp-io`, `sp-runtime`, …)

## Prerequisites

- A recent stable **Rust** toolchain (`rustup`).
- Local paths to the Polkadex `thea` pallet and `thea-primitives` crates — these
  are referenced as path dependencies in `Cargo.toml`:
  ```toml
  thea-primitives = { path = "../Polkadex/primitives/thea" }
  thea            = { path = "../Polkadex/pallets/thea" }
  ```
  Check out [Polkadex](https://github.com/Polkadex-Substrate/Polkadex) alongside
  this repo, or adjust the paths, before building.

## Build & run

```shell
# build
cargo build --release

# run (see src/cli.rs for the full set of options)
cargo run --release -- --help
```

The relayer needs endpoints for both chains — an EVM websocket RPC and a
Polkadex node RPC — plus the THEA contract address and a signing key. Provide
these via the CLI flags defined in `src/cli.rs`.

## Related repositories

- **thea-contract-v3** — the Solidity (EVM) side of the bridge.
- **Polkadex** — the Substrate chain hosting the THEA pallet.

## License

See repository headers. Provided as-is; review and test thoroughly before any
production use.
