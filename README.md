# cairo-audit-checker

A small, dependency-free static security checker for Cairo / Starknet
contracts, plus a compilable example contract that passes its own rules.

Small Starknet teams often ship before they can afford a full audit. The
most damaging early mistakes are also the most mechanical: an upgrade
entrypoint anyone can call, a setter with no owner check, unchecked
arithmetic, state changes with no events. This tool flags those patterns in
seconds, in CI, before a human auditor ever looks at the code. It is a
first-pass aid, not a proof of safety — every finding should be confirmed
by a reviewer.

## Quick start

```bash
# Scan a contract (JSON report by default)
python3 -m checker src/lib.cairo

# Human-readable output, fail CI on high/critical findings
python3 -m checker path/to/contracts --format text --fail-on high

# Build and test the example Cairo contract
scarb build
scarb test

# Run the checker test suite (stdlib unittest, no installs needed)
python3 -m unittest discover -s tests -v
```

Requires Python 3.10+ (standard library only) and, for the Cairo example,
[Scarb](https://docs.swmansion.com/scarb/) 2.22.

## Rules

| ID | Rule | Severity | What it catches |
|---|---|---|---|
| CAC001 | missing-owner-check | high | Sensitive external entrypoint (`set_*`, `withdraw*`, `mint*`, …) writes state with no owner/caller check |
| CAC002 | upgrade-without-auth | critical | `upgrade*` entrypoint with no authorization check |
| CAC003 | unchecked-arithmetic | medium | Bare `+`/`-`/`*` on non-literal operands instead of `checked_*`/`saturating_*` |
| CAC004 | storage-naming-conflict | medium | Storage fields that collide after normalizing case/underscores (`owner` vs `owner_`) |
| CAC005 | missing-event-emit | low | External entrypoint writes storage but emits no event |
| CAC006 | external-no-validation | medium | External entrypoint takes parameters but has no `assert`/validation |

## Example

```console
$ python3 -m checker fixtures/vulnerable/cac002_upgrade_without_auth.cairo --format text
fixtures/vulnerable/cac002_upgrade_without_auth.cairo:12 [HIGH] CAC001 missing-owner-check in upgrade: Sensitive external entrypoint writes state without an owner/caller check.
fixtures/vulnerable/cac002_upgrade_without_auth.cairo:12 [CRITICAL] CAC002 upgrade-without-auth in upgrade: Upgrade entrypoint has no owner/caller authorization check.
2 finding(s): {'high': 1, 'critical': 1}
```

The JSON report contains the rule catalogue, a severity summary, and one
object per finding (`rule_id`, `rule`, `severity`, `file`, `line`,
`function`, `message`), so it can be consumed by CI or other tooling.

## Repository layout

- `src/lib.cairo` — `GuardedVault`, a compilable Starknet contract
  (access control + upgradeable pattern) that passes every checker rule.
- `checker/` — the Python CLI (`python3 -m checker`).
- `fixtures/vulnerable/` + `fixtures/fixed/` — one vulnerable/fixed pair
  per rule; `fixtures/expected.json` records the expected rule IDs.
- `tests/test_checker.py` — fixture-driven tests: vulnerable fixtures must
  trigger their rules, fixed fixtures and the example contract must be clean.
- `.github/workflows/ci.yml` — CI runs `scarb build`, `scarb test`, the
  checker tests, and a self-scan of the example contract.

## Roadmap (3 months)

- **Month 1:** Rule pack v1 hardening — more Cairo idioms (components,
  `#[abi(embed_v0)]` impls, maps), false-positive corpus from public
  Starknet contracts, CI polish.
- **Month 2:** CLI/report upgrades — SARIF output for GitHub code scanning,
  config file for rule selection/severity overrides, documentation and
  worked examples.
- **Month 3:** Public release — package for easy install, announce to
  Starknet builders, collect feedback, fix reported false positives,
  maintenance release.

## Status and disclosure

- Built and maintained by a solo independent developer.
- No users and no revenue yet; this is an early MVP seeking builder feedback.
- AI assistance was used during development (code drafting and tests);
  all code is reviewed and tested before release, and the test suite above
  is the source of truth for behavior.

## License

MIT — see [LICENSE](LICENSE).
