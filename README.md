# Robinhood Chain (4663) — Mainnet Full Node Config

**The missing piece for running a Robinhood Chain mainnet node**, reverse-engineered from L1 and verified end-to-end: a node built from this config synced from genesis and produced a chain **hash-identical to the public RPC** (genesis hash, tip block hash, and state root all match).

*Community-maintained, not affiliated with Robinhood. Values verified as of 2026-07-10. CC0 — do whatever you want with this.*

## Why this exists

Robinhood's [official node guide](https://docs.robinhood.com/chain/run-a-full-node) publishes the genesis file and a docker command — but **no mainnet chain-info**. The documented command passes only `--chain.id=4663`, and chain 4663 is not embedded in Nitro's built-in chain registry, so it exits with:

```
error getting rollup addresses
```

Nitro needs the rollup's L1 contract addresses and deployment block to sync, and those are published for testnet only. This repo fills that gap. Every value below was read from the chain itself (see [Verification](#how-these-values-were-verified)).

## The missing chain-info

```json
[{
  "chain-id": 4663,
  "parent-chain-id": 1,
  "parent-chain-is-arbitrum": false,
  "chain-name": "Robinhood Chain",
  "chain-config": {
    "chainId": 4663,
    "homesteadBlock": 0, "daoForkBlock": null, "daoForkSupport": true,
    "eip150Block": 0, "eip150Hash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "eip155Block": 0, "eip158Block": 0,
    "byzantiumBlock": 0, "constantinopleBlock": 0, "petersburgBlock": 0,
    "istanbulBlock": 0, "muirGlacierBlock": 0, "berlinBlock": 0, "londonBlock": 0,
    "clique": { "period": 0, "epoch": 0 },
    "arbitrum": {
      "EnableArbOS": true,
      "AllowDebugPrecompiles": false,
      "DataAvailabilityCommittee": false,
      "InitialArbOSVersion": 51,
      "InitialChainOwner": "0xc8451c5DE260E7ea1b879e7994967077e71230Ca",
      "GenesisBlockNum": 0,
      "MaxCodeSize": 98304,
      "MaxInitCodeSize": 196608
    }
  },
  "rollup": {
    "bridge": "0xdf8755334ce7a73ccf6b581c02ea649ae3e864b3",
    "inbox": "0x1a07cc4bd17e0118bdb54d70990d2158abad7a2d",
    "sequencer-inbox": "0xbd0d173eeb87d57a09521c24388a12789f33ba96",
    "rollup": "0x23a19d23e89166adedbdcb432518ab01e4272d94",
    "validator-utils": "0x0000000000000000000000000000000000000000",
    "validator-wallet-creator": "0xb7fe37712e46f28c8f22ec4baa33a09fb8b52bd0",
    "stake-token": "0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2",
    "deployed-at": 24994238
  }
}]
```

The `chain-config` block byte-matches the `serializedChainConfig` inside Robinhood's official genesis file — don't edit it, or your genesis hash won't match.

This file is provided as [`chain-info.json`](chain-info.json), and embedded (stringified) in the ready-to-use node config [`robinhood-mainnet-node-config.example.json`](robinhood-mainnet-node-config.example.json).

## Quick start

1. **Download the official genesis file** (required — the genesis has a 38-account prestate that cannot be derived from the chain-config):

```bash
curl -O https://cdn.robinhood.com/assets/generated_assets/hoodchain_docsite/chain-node-configs/robinhood-genesis.json
```

2. **Copy the example config** and fill in your two endpoints:

```bash
cp robinhood-mainnet-node-config.example.json robinhood-mainnet-node-config.json
# edit: parent-chain.connection.url  and  parent-chain.blob-client.beacon-url
```

⚠️ Both endpoints have non-obvious requirements — read [Endpoint requirements](#endpoint-requirements-read-this-before-picking-rpcs) first.

3. **Run it** (see also [`docker-compose.example.yml`](docker-compose.example.yml)):

```bash
docker run --rm -it \
  -v $(pwd)/data:/home/user/.arbitrum \
  -v $(pwd)/robinhood-mainnet-node-config.json:/home/user/node-config.json:ro \
  -v $(pwd)/robinhood-genesis.json:/home/user/robinhood-genesis.json:ro \
  -p 8547:8547 -p 8548:8548 \
  offchainlabs/nitro-node:v3.11.1-8512b8c \
  --conf.file=/home/user/node-config.json \
  --persistent.chain=/home/user/.arbitrum
```

4. **Verify** — this is the pass/fail test for the whole setup. Your genesis must be:

```bash
curl -s -X POST -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x0",false],"id":1}' \
  http://localhost:8547 | jq -r '.result.hash'
# 0xaad15f3d702aaea00caf3e9bb56395efe9127bc3b31b24921abf1eee3409305c
```

Once `eth_syncing` returns `false`, compare any block hash against `https://rpc.mainnet.chain.robinhood.com` — they must be identical.

## Endpoint requirements (read this before picking RPCs)

Robinhood Chain launched on **2026-04-30** (first batch 2026-05-05). Syncing from genesis therefore needs *historical* L1 data that many endpoints no longer have:

**L1 execution RPC** (`parent-chain.connection.url`) — must serve `eth_getLogs` back to block **24,994,238**. Nitro's very first query looks up the chain's init message at exactly that block; a pruned node returns empty and Nitro dies with `failed to get init message while attempting to get serialized chain config`. Notes from testing (July 2026):
- A default-pruned reth/geth full node likely **cannot** serve this (reth prunes receipts/logs at a moving horizon a few hundred thousand blocks behind head).
- Alchemy free tier caps `eth_getLogs` at a 10-block range — unusable for the scan.
- dRPC free tier serves archive logs but times out on Nitro's default 2,000-block chunks; add `--node.inbox-reader.max-blocks-to-read=250` and it works.
- If you run your own pruned L1 node: use an external archive RPC until the inbox reader passes your node's prune horizon, then switch the URL to your own node and restart — Nitro resumes from its persisted position.

**L1 beacon endpoint** (`parent-chain.blob-client.beacon-url`) — must serve **historical blob sidecars** back to slot **14,263,904** (2026-05-05). Two traps:
- Blobs are pruned network-wide after ~18 days, so most of the chain's batches exist only in blob archives. Test before you sync: `curl -s "<BEACON_URL>/eth/v1/beacon/blob_sidecars/14263904"` must return blob data, not an error.
- Post-Fusaka (PeerDAS), a regular home beacon node **cannot serve blobs at all** — it custodies only a fraction of the data columns and answers `Insufficient data columns to reconstruct blobs` unless it runs `--supernode`/`--semi-supernode`.
- Verified working (July 2026): Alchemy's beacon endpoint serves full historical blobs even on the free tier. Arbitrum's [provider list](https://docs.arbitrum.io/run-arbitrum-node/l1-ethereum-beacon-chain-rpc-providers) names more options. dRPC's free tier does not include beacon methods.

## Troubleshooting (error → cause)

| Error in logs | Cause / fix |
|---|---|
| `error getting rollup addresses` | No chain-info supplied — chain 4663 isn't built into Nitro. Use this repo's config (or `--chain.info-json`). |
| `no --init.* mode supplied and chain data not in expected directory` | Missing `init.genesis-json-file`. The genesis file is required; the chain-config alone cannot reproduce the 38-account genesis prestate. |
| `failed to get init message while attempting to get serialized chain config` | Your L1 RPC can't serve logs at block 24,994,238 (pruned). Use an archive-grade endpoint. |
| Wrong genesis hash (not `0xaad15f…305c`) | Chain-config or genesis file mismatch. Wipe the data dir, use the official genesis file + this chain-info verbatim, restart. |
| `Insufficient data columns to reconstruct blobs: required 64…` | Your own beacon node can't serve blobs post-Fusaka without `--semi-supernode`. Use a provider. |
| `408 Request Timeout … free tier` on `eth_getLogs` | RPC provider throttling large scans — add `--node.inbox-reader.max-blocks-to-read=250` (or `100`). |
| `validation not supported err="latestWasmModuleRoot not set"` | Harmless on a read-only node. |
| `empty sequencer message` at batch 1 | Normal — that's the chain's init batch. |

## Chain facts

| | |
|---|---|
| Chain ID | 4663 |
| Parent chain | Ethereum mainnet (1) — this is an L2, not an L3 |
| Stack | Arbitrum Nitro (Orbit), upgraded to **BoLD** |
| Native token | ETH |
| DA | EIP-4844 blobs to the SequencerInbox (no DAC) |
| Launched | 2026-04-30 (createRollup @ L1 block 24,994,238) |
| ArbOS | launched at 51, running 61 (as of 2026-07) |
| Node software | `offchainlabs/nitro-node` v3.11+ (must be BoLD-capable) |
| Genesis hash | `0xaad15f3d702aaea00caf3e9bb56395efe9127bc3b31b24921abf1eee3409305c` |
| Sequencer feed | `wss://feed.mainnet.chain.robinhood.com` (official; confirmed working) |
| Public RPC | `https://rpc.mainnet.chain.robinhood.com` |
| Explorer | `https://robinhoodchain.blockscout.com` |
| Validators | permissioned (BoLD), 1 WETH base stake — contact Robinhood to join |
| wasmModuleRoot | `0xc10cd7ec6acaf1c441a3f6bd0900ad20f15855ba775a96f1939118cbc629dc97` (as of 2026-07; only matters for validators, changes on upgrades) |

Note on `execution.forwarding-target`: the example config forwards transactions to the documented public RPC. `https://sequencer.mainnet.chain.robinhood.com` also resolves (matches the confirmed feed naming) and is likely the lower-latency direct endpoint, but it isn't documented — swap it in at your own risk.

## How these values were verified

All read-only queries against Ethereum L1 and the Robinhood public RPC — no guesswork survived:

- **Contract set**: found the SequencerInbox from live batch-posting blob txs, walked the rollup's own getters (`bridge()`, `inbox()`, `sequencerInbox()`, …), round-trip-checked (`sequencerInbox.rollup()` ↔ `rollup.sequencerInbox()`). `rollup.chainId()` returns 4663.
- **`deployed-at` = 24,994,238**: triple-confirmed — Blockscout creation tx for all four core contracts, the tx's block via `eth_getTransactionByHash`, and an archive `eth_getCode` boundary check (no code at 24,994,237, code at 24,994,238).
- **chain-config**: taken verbatim from Robinhood's official genesis file (`serializedChainConfig`), and independently cross-checked against on-chain state (chain id, DAC=false from blob DA, owner rotation).
- **End-to-end**: a node initialized from exactly this config wrote genesis `0xaad15f…305c`, validated the genesis assertion against the rollup contract on L1, synced ~5.9M blocks, and matched the public RPC's block hash **and state root** at the tip.

## Files

- [`chain-info.json`](chain-info.json) — the chain-info array, for `--chain.info-files` / embedding
- [`robinhood-mainnet-node-config.example.json`](robinhood-mainnet-node-config.example.json) — complete Nitro `--conf.file` config, two placeholders to fill
- [`docker-compose.example.yml`](docker-compose.example.yml) — compose wrapper for the above
