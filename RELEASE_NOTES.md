# OddLua 2026.08.08

This release contains the verified Oddone 22-job runtime pack and the new
all-in-one profile generator for players who want profiles built from their own
gear.

## All-in-one generator

Download `oddlua-2026.08.08-generator-source.zip`, extract it to a writable
folder, and double-click `Start-OddLua.cmd`.

The first run safely installs the included GearExport addon and prints the
in-game scan steps. After `/gearexport full`, the second run discovers the
private scan, enriches the bundled public stats snapshot with the user's own
client resources, generates selected positive-level jobs, and optionally
installs them into LuAshitacast with backups and hash verification.

The ZIP includes GearExport 1.3.0, the public CatsEye-derived stats snapshot,
guided launchers, resumable level-range generation, runtime helpers, licenses,
an SPDX inventory, and file checksums. No separate GearExport download, Python
package install, or server-source data build is required for profile
generation.

## Oddone runtime highlights

- Refreshes every `Oddone_29938` profile from one sealed generation candidate.
- Corrects THF Treasure Hunter weapon placement: Thief's Knife main and Octave
  Club off hand.
- Keeps the Treasure set through two confirmed Treasure Hunter upgrade
  messages, then swaps to X's Knife main and Octave Club off hand for faster
  kills.
- Prevents reconciliation/aftercast handling from immediately removing or
  reapplying the intended THF weapon state.
- Applies the shared profile-generation, resolver, set-label, and
  reconciliation corrections across the full 22-job Oddone pack.

## Verification

- Runtime candidate identity:
  `sha256:6f96f792312f9f038dbc164226d688b527b0b2c716e6ea443f34b97a086c9d22`.
- Runtime generation inputs:
  `sha256:b50b31fce9420dda40e5c28f5e96bcf0f9d3f0a16c475d2285a0eb2badea17df`.
- Runtime candidate: 22 jobs, 68 source-candidate files, 24 Lua files with zero
  syntax failures, and 38,695 exact-gear audit rows with zero cases where an
  eligible ranked candidate beat the selection.
- Generator source commit:
  `c50bde748e36940ac45749e0a2c1d6a5a35cc792`.
- Generator archive: 108 payload files and 5,174,376 bytes; two independent
  builds matched SHA-256
  `bb63ee3a30a843e412ab768b34927f7093b47e647535068cec61ddc82ac9aec6`.
- Generator clean-room gate: all 107 embedded hashes verified, SPDX inventory
  loaded, Python and PowerShell launchers parsed, both GearExport Lua files
  passed LuaJIT, and all 544 shipped tests passed.
- An isolated first-run simulation installed and hash-verified all three
  bundled GearExport files and printed the exact scan and rerun instructions.

## Evidence boundary

The generator proof covers deterministic packaging, clean-room execution,
first-run addon setup, focused checkpointed generation, and automated source
tests. It is not fresh production installation or full live-client acceptance.
The runtime release did not change the production install. PLD and RUN were
observed at level 0 in the source snapshot and remain canonical/static rather
than currently personalized live profiles.

The generator uses the `legacy-heuristic` ranking engine: useful owned-gear
selection under maintained rules, not a global BiS or authoritative combat
simulator claim. Its public stats snapshot is derived only from the named
public CatsEyeXI GPL-3.0 source commit and intentionally excludes private
character data and the BG-Wiki override cache.
