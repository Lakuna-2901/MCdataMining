# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([NattoCB/MCdataMining](https://github.com/NattoCB/MCdataMining)) and in this fork's git history.

## [1.0-lakuna.2] — 2026-12-03

Unofficial port of [NattoCB/MCdataMining](https://github.com/NattoCB/MCdataMining) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Maven build added; Paper API 1.21.1; Java 21. The original GBK source encoding is preserved.
- 1.0-lakuna.2: string comparisons in the analysis code fixed (== -> .equals()).

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
