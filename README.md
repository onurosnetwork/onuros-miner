# Onuros Miner — Experimental CPU PoW Client

> **SECURITY STATUS: EXPERIMENTAL. The current node mining/template pipeline is disabled in the security containment work. Do not expect accepted blocks or rewards.**

This repository contains a CPU BLAKE3 proof-of-work client and a stress-test package. The miner now validates compact targets, encoded header metadata, payout-address format, and node URL transport before hashing.

## Miner

Build:

```bash
cargo build --release -p onuros-miner
```

Run against a local development node:

```bash
./target/release/onuros-miner --node http://127.0.0.1:8545 --address ONRS_<64_HEX_CHARACTERS> --threads 8
```

Remote node URLs must use HTTPS. No default payout address is embedded. The `--gpu` flag is rejected because GPU mining is not implemented.

The client validates the compact target sign/exponent/mantissa, requires a 160-byte encoded header, and checks that header height and target match the work response. This protects the miner from malformed work responses; it does not make an untrusted pool or node consensus-safe.

## Stress tester

The previous stress harness submitted repeated faucet claims to an HTTP endpoint and counted successful responses as QTPS. It did not submit signed transactions or measure block throughput. It is disabled until a genuine signed transaction workload and independently verified node metrics exist.

## Production limitations

- The current Onuros daemon mining and block-proof pipeline is disabled pending a real transaction proof system and production verifier.
- A miner accepting a 2xx response from a node does not independently prove a block was accepted by consensus.
- Pool reward accounting and PPLNS claims are not validated by this client.
- The miner has not undergone an independent security review or live multi-node testnet evaluation.

## License

Dual-licensed under MIT or Apache-2.0.
