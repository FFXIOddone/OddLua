# OddLua

OddLua provides verified LuAshitacast profiles for `Oddone_29938` on CatseyeXI.

## Current release

Release: `oddlua-2026.08.08`

The repository tree contains the installable generated profiles, shared runtime
helpers, licensing notices, and release integrity files. The same release also
provides an all-in-one generator ZIP for players who want profiles built from
their own scanned gear.

Private character snapshots, diagnostic manifests, private stats databases,
internal facts, oracle fixtures, reports, and live-client state are not
distributed.

Included jobs: `WAR`, `MNK`, `WHM`, `BLM`, `RDM`, `THF`, `PLD`, `DRK`, `BST`,
`BRD`, `RNG`, `SAM`, `NIN`, `DRG`, `SMN`, `BLU`, `COR`, `PUP`, `DNC`, `SCH`,
`GEO`, and `RUN`.

## Downloads

- `oddlua-2026.08.08-profiles-runtime.zip` - ready-made Oddone install
  containing the 22 profiles and shared runtime.
- `oddlua-2026.08.08-generator-source.zip` - all-in-one generator containing
  the guided launcher, GearExport 1.3.0, public stats snapshot, and everything
  needed to generate from your own scan.

For the generator, extract the ZIP and double-click `Start-OddLua.cmd`. See
[GENERATOR.md](GENERATOR.md) for the two-run scan and generation flow. Validate
both release assets against [RELEASE_ASSETS.sha256](RELEASE_ASSETS.sha256).

## Install prepared Oddone profiles

Back up existing LuAshitacast files first.

Copy the shared helpers to:

```text
Ashita/config/addons/luashitacast/common/scale.lua
Ashita/config/addons/luashitacast/common/conditionals.lua
```

Copy the desired job profile from:

```text
profiles/Oddone_29938/<JOB>/<JOB>.lua
```

to one or both supported LuAshitacast profile paths:

```text
Ashita/config/addons/luashitacast/Oddone_29938/<JOB>.lua
Ashita/config/addons/luashitacast/Oddone_<JOB>.lua
```

`keybindings.txt` beside each profile documents that job's optional bindings.

## THF behavior

The THF Treasure set equips Thief's Knife in the main hand, Octave Club in the
off hand, and the strongest available direct Treasure Hunter armor. After two
confirmed Treasure Hunter upgrade messages, it changes to the Dagger set with
X's Knife main and Octave Club off hand to improve kill time without
immediately reapplying the Treasure set.

## Verification and scope

The 22 profiles and both shared runtime files passed LuaJIT syntax validation.
The source candidate passed focused profile/runtime tests and exact
gear-resolution auditing; see [RELEASE_NOTES.md](RELEASE_NOTES.md) for the
evidence boundary and known limitations.

Validate repository/profile files against `SHA256SUMS.txt`.
`SBOM.spdx.json` records the player distribution inventory and license; the
generator ZIP carries its own checksum manifest and SPDX inventory.

OddLua is licensed under the MIT License. See [LICENSE](LICENSE) and
[NOTICE](NOTICE).
