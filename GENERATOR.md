# OddLua All-in-One Generator

The generator is the release asset
`oddlua-2026.08.08-generator-source.zip`. Players installing only the prepared
Oddone profiles do not need it.

## Fastest path

1. Extract the ZIP to a normal writable folder.
2. Double-click `Start-OddLua.cmd`.
3. Let OddLua install or update the included GearExport addon when prompted.
4. In game, run `/addon load gearexport`, open the relevant inventory, merit,
   and job-point menus, and run `/gearexport full`.
5. Double-click `Start-OddLua.cmd` again.
6. Select the positive-level jobs to generate and choose whether to install the
   resulting profiles into LuAshitacast.

The launcher discovers the matching private scan, overlays the user's own
client item resources onto a private working copy of the bundled public stats
snapshot, generates with resumable level-range checkpoints, backs up existing
files, and SHA-256 verifies each installed copy.

## Included

- guided double-click launchers and maintained Python generator at commit
  `c50bde748e36940ac45749e0a2c1d6a5a35cc792`
- GearExport 1.3.0 for Ashita v4, including `gear_tags.lua`
- a bounded public CatsEye-derived stats snapshot, so no server-source data
  build is required
- all 22 job contracts and required shared runtime files
- resumable generation and optional LuAshitacast installation with backups
- focused standalone tests, licenses, third-party notice, SPDX 2.3 inventory,
  and SHA-256 checksums

No separate GearExport download, Python package installation, or Catseye server
source checkout is required for the guided profile flow.

## Requirements

- Windows PowerShell
- 64-bit Python 3.12 or newer
- Ashita v4
- LuAshitacast for optional profile installation
- the user's own `/gearexport full` scan

The full export contains private character, inventory, macro, and settings
data. It is read locally and is never part of the release. Keep exports,
generated manifests, reports, and backups private.

Generated profiles default automatic `refreshgear` launching to disabled,
because the maintainer's private live-refresh environment is not distributed.
The ranking engine is explicitly `legacy-heuristic`; it selects useful owned
gear under maintained rules but does not claim global BiS or authoritative
combat-simulator results.

## Data and licensing boundary

The bundled stats snapshot is derived only from the exact public CatsEyeXI
GPL-3.0 source commit recorded in the ZIP's SPDX inventory and notice. It
contains no private character dump or BG-Wiki override cache. The archive
includes the applicable upstream GPL text alongside OddLua's MIT license.

## Verification

Archive SHA-256:

```text
bb63ee3a30a843e412ab768b34927f7093b47e647535068cec61ddc82ac9aec6
```

The archive is 5,174,376 bytes with 108 payload files. Two independent builds
were byte-identical. A clean extraction verified all 107 embedded hashes,
loaded the three-package SPDX inventory, parsed the Python and PowerShell
launchers, passed LuaJIT syntax checks for both GearExport files, and passed all
544 shipped tests. An isolated first-run simulation installed and hash-verified
all three GearExport files and printed the exact in-game scan and rerun steps.
