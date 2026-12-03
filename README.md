# BeeHive

BeeHive operates validators and full nodes and publishes tools for installing nodes, monitoring consensus and recovering from outages.

## Monad

We have operated a Monad testnet node since April 2026. Our registered testnet validator is [BeeHive #279](https://github.com/monad-developers/validator-info/blob/main/testnet/02ee6af4e7dc0120a41bf76ef9810c98c9b85ebb2fcf50e51b03a6e64c2ee4000e.json).

| Repository | What it is |
|---|---|
| [monad-tools](https://github.com/BeeHiveTeam/monad-tools) | Health checks, installation and restore, a full-node watchdog, and MON delegation with transaction simulation. |
| [monad-grafana](https://github.com/BeeHiveTeam/monad-grafana) | Self-hosted Prometheus and Grafana, a node dashboard, alert rules forwarded to Telegram by monad-tg-bot, and TrieDB metrics `node_exporter` cannot see |
| [monad-tech](https://github.com/BeeHiveTeam/monad-tech) · [live](https://monad-tech.com) | Testnet execution metrics and validator comparisons, a mainnet preview using public RPCs, and a MonadInfra validator registry for both networks. |
| [monad-tg-bot](https://github.com/BeeHiveTeam/monad-tg-bot) | Telegram alerts for node health, stake and validator status. The bot also reports MonadInfra snapshot failures and forwards Prometheus alerts. |

Two design choices run through all of it. **Absence of data is not zero** — a probe that could
not run reports "unknown", never "fine", and gates fail closed. And **every check has to work in
all four cases**: full node or validator, testnet or mainnet, because a tool that only works on
the machine its author owns is not a tool.

## Other networks

[provenance-tg-bot](https://github.com/BeeHiveTeam/provenance-tg-bot) — monitoring for a
Provenance (Cosmos SDK) mainnet validator: jail, missed blocks, voting power, sync. Jail
detection compares `jailed_until` against now, because Cosmos never resets it on unjail.

[genesisl1-snapshots](https://github.com/BeeHiveTeam/genesisl1-snapshots) creates, verifies and publishes GenesisL1 native snapshots and restores nodes from a published checkpoint. [genesisl1-tg-bot](https://github.com/BeeHiveTeam/genesisl1-tg-bot) monitors validator signatures, voting power, sync and disk usage.

## Currently

- **MOST participant** (Monad Open Source Track), contributing to the pool repositories. Built
  [most-tg-bot](https://github.com/BeeHiveTeam/most-tg-bot) — a Telegram watcher over all seven
  pool repos (claims, freed slots, new PRs, reviews on your own PR); pure-stdlib Python, one file
- Running the public dashboard at [monad-tech.com](https://monad-tech.com)

---

[bee-hive.work](https://bee-hive.work)
