# BeeHive

Independent node operators. We run validators and full nodes, and we publish the tooling we
built to keep them alive — because the gap between "the node is up" and "the node is healthy"
is where operators actually lose sleep.

Everything below is in production on our own machines before it is published.

## Monad

We have operated a Monad testnet node since April 2026. Our registered testnet validator is [BeeHive #279](https://github.com/monad-developers/validator-info/blob/main/testnet/02ee6af4e7dc0120a41bf76ef9810c98c9b85ebb2fcf50e51b03a6e64c2ee4000e.json).

| Repository | What it is |
|---|---|
| [monad-tools](https://github.com/BeeHiveTeam/monad-tools) | `monad-doctor` — a multi-section pre-flight check with JSON output — and `monad-validator-setup`, the node installer. Works for both full nodes and validators, on testnet and mainnet |
| [monad-grafana](https://github.com/BeeHiveTeam/monad-grafana) | Self-hosted Prometheus and Grafana, a node dashboard, alert rules forwarded to Telegram by monad-tg-bot, and TrieDB metrics `node_exporter` cannot see |
| [monad-tech](https://github.com/BeeHiveTeam/monad-tech) · [live](https://monad-tech.com) | Real-time testnet observability: parallel-execution metrics, block execution breakdown, validator comparison, and an incident timeline with six Monad-specific anomaly detectors |
| [monad-tg-bot](https://github.com/BeeHiveTeam/monad-tg-bot) | Telegram alerts with state-transition filtering, plus a Prometheus bridge that delivers `monad-grafana` alerts without a separate Alertmanager |

Two design choices run through all of it. **Absence of data is not zero** — a probe that could
not run reports "unknown", never "fine", and gates fail closed. And **every check has to work in
all four cases**: full node or validator, testnet or mainnet, because a tool that only works on
the machine its author owns is not a tool.

## Other networks

[provenance-tg-bot](https://github.com/BeeHiveTeam/provenance-tg-bot) — monitoring for a
Provenance (Cosmos SDK) mainnet validator: jail, missed blocks, voting power, sync. Jail
detection compares `jailed_until` against now, because Cosmos never resets it on unjail.

## Currently

- **MOST participant** (Monad Open Source Track), contributing to the pool repositories. Built
  [most-tg-bot](https://github.com/BeeHiveTeam/most-tg-bot) — a Telegram watcher over all seven
  pool repos (claims, freed slots, new PRs, reviews on your own PR); pure-stdlib Python, one file
- Running the public dashboard at [monad-tech.com](https://monad-tech.com)

---

[bee-hive.work](https://bee-hive.work)
