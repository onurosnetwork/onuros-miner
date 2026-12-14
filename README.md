# Onuros High-Speed PoW Miner & Stress Tester (`onuros-miner`)

> **Multi-Threaded AVX2/BLAKE3 Proof-of-Work Miner and 1,000 QTPS Stress Testing Harness**

[![License](https://img.shields.io/badge/license-MIT%2FApache--2.0-blue.svg)](LICENSE)
[![CI Test Suite](https://github.com/onurosnetwork/onuros-miner/actions/workflows/ci.yml/badge.svg)](https://github.com/onurosnetwork/onuros-miner/actions/workflows/ci.yml) [![Consensus](https://img.shields.io/badge/consensus-BLAKE3%20PoW-cyan.svg)]()
[![Mini--Pool](https://img.shields.io/badge/mini--pool-PPLNS%20Supported-brightgreen.svg)]()

---

## Workspace Tools

* **`onuros-miner`:** Standalone multi-threaded proof-of-work solver for Windows and Linux. Connects to any Onuros RPC node or decentralized Mini-Pool coordinator with automatic PPLNS 50 ONRS block reward payouts.
* **`onuros-stress`:** High-throughput benchmarking tool generating continuous batches of signed post-quantum MAYO-3 transactions to verify 1,000+ QTPS network capacity.

---

## Quick Start: Mining ONRS

### 1. Build from Source
```bash
git clone https://github.com/onurosnetwork/onuros-miner.git
cd onuros-miner
cargo build --release -p onuros-miner
```

### 2. Run the Miner
```bash
./target/release/onuros-miner \
  --node https://explorer.onuros.com \
  --address ONRS_YOUR_PAYOUT_ADDRESS \
  --threads 8
```

---

## Command-Line Flags

| Flag | Default | Description |
| :--- | :---: | :--- |
| `--node <URL>` | `http://127.0.0.1:8545` | Onuros RPC node or public seed endpoint |
| `--address <ADDR>` | Required | Your `ONRS_...` stealth payout address |
| `--threads <N>` | Auto (CPU cores) | Number of parallel hashing threads |

---

## License

Dual-licensed under MIT or Apache-2.0.

