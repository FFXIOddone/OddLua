# OddLua Generator Package

The generator is available as the separate release asset
`oddlua-2026.08.08-generator-source.zip`. Players installing the prepared
Oddone profiles do not need this package.

## Included

- maintained Python profile-generation source at commit
  `528e67d0944c024928a92bf9af4d47e0868547bf`
- GearExport 1.3.0 for Ashita v4, including its required `gear_tags.lua`
  companion and install/privacy instructions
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

The package requires Python 3.12, Windows PowerShell, Ashita v4, and
`cryptography==48.0.0`. It still requires your own Catseye-compatible server
SQL/item scripts, but the GearExport addon needed to create the character and
gear inputs is bundled.

Copy the included `addons\gearexport` folder to
`Ashita\addons\gearexport`, keeping `gearexport.lua` and `gear_tags.lua`
together. Load it with `/addon load gearexport`, open the relevant inventory,
merit, and job-point menus, then run `/gearexport full`. The matching input
files are written beneath `Ashita\config\addons\gearexport`.

The full export includes private character, inventory, macro, and settings
data. Keep that output private and do not publish it with generated profiles.

Extract the ZIP and follow its `README.md`. Build commands require explicit
player identity and snapshot paths. Begin all-job installation with `-DryRun`.
Generated profiles default automatic `refreshgear` launching to disabled,
because the maintainer's private live-refresh environment is not distributed.

The ranking engine is explicitly `legacy-heuristic`; it does not claim global
BiS or authoritative combat-simulator results.

## Verification

Archive SHA-256:

```text
63dc28f565c093561b78ef81c05b02e5115b2c0e5452f39b79cea0c34cb4f8cf
```

Two independent package builds were byte-identical. A clean extraction passed
all 98 embedded checksums, compiled 73 Python files, imported both build
entrypoints, passed LuaJIT syntax checks for both GearExport files, and passed
all 533 shipped tests.
