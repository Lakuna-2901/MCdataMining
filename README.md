# MCdataMining

Collects and analyses world statistics (mobs, drops, tiles) through the /dm command family. The original messages are in Chinese.
---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [NattoCB/MCdataMining](https://github.com/NattoCB/MCdataMining). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **1.0-lakuna.2** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Maven build added; Paper API 1.21.1; Java 21. The original GBK source encoding is preserved.
- 1.0-lakuna.2: string comparisons in the analysis code fixed (== -> .equals()).
