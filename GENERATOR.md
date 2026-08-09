# OddLua Generator Package

The generator is available as the separate release asset
`oddlua-2026.08.08-generator-source.zip`. Players installing the prepared
Oddone profiles do not need this package.

## Included

- maintained Python profile-generation source at commit
  `b5f39058c10071157acb58916ed9cc368be05b4e`
- PowerShell and Python entrypoints for building the stats database, building
  one profile, and dry-running or applying all discovered jobs
- all 22 job contracts and required shared runtime files
- the exact `oddlua.combat` support-module import closure required by profile
  generation
- focused standalone tests, MIT license, third-party notice, SPDX 2.3
  inventory, and SHA-256 checksums

## Excluded

- private character or gear exports
- generated profiles or manifests
- SQLite databases and Catseye server source/data
- reports, backups, installed files, logs, credentials, or live-client state
- executable combat research gates, oracle fixtures, private facts, and the
  broader internal combat-core research tree

## Requirements and use

The package requires Python 3.12, Windows PowerShell, and
`cryptography==48.0.0`. It requires your own Catseye-compatible server SQL/item
scripts and `/gearexport full` output; none are bundled.

Extract the ZIP and follow its `README.md`. Build commands require explicit
player identity and snapshot paths. Begin all-job installation with `-DryRun`.
Generated profiles default automatic `refreshgear` launching to disabled,
because the maintainer's private live-refresh environment is not distributed.

The ranking engine is explicitly `legacy-heuristic`; it does not claim global
BiS or authoritative combat-simulator results.

## Verification

Archive SHA-256:

```text
0e787fccce71ef777cda54438ea8907b8b3ba28155c51fbf72425e304ffb0189
```

Two independent package builds were byte-identical. A clean extraction passed
all 94 embedded checksums, compiled 72 Python files, imported both build
entrypoints, and passed all 531 shipped tests.
