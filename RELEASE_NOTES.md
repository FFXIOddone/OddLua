# OddLua 2026.08.08

This release replaces the outdated public profile bundle with a verified,
Oddone-only distribution covering all 22 jobs.

## Highlights

- Refreshes every `Oddone_29938` profile from one sealed generation candidate.
- Corrects THF Treasure Hunter weapon placement: Thief's Knife main and Octave
  Club off hand.
- Keeps the Treasure set through two confirmed Treasure Hunter upgrade messages,
  then swaps to X's Knife main and Octave Club off hand for faster kills.
- Prevents reconciliation/aftercast handling from immediately removing or
  reapplying the intended THF weapon state.
- Applies the shared profile-generation, resolver, set-label, and reconciliation
  corrections across the full 22-job Oddone pack.
- Removes stale Aahtacos and Pleasebanme bundles, diagnostic manifests, and the
  obsolete standalone generator from the current public distribution.
- Adds the maintained generator as a separate developer source ZIP with
  portable required inputs, MIT licensing, an SPDX inventory, and checksums.

## Verification

- Candidate identity: `sha256:6f96f792312f9f038dbc164226d688b527b0b2c716e6ea443f34b97a086c9d22`
- Generation inputs: `sha256:b50b31fce9420dda40e5c28f5e96bcf0f9d3f0a16c475d2285a0eb2badea17df`
- Candidate structure: 22 jobs, 68 source-candidate files, and 24 Lua files
  checked with zero syntax failures.
- Exact gear audit: 22 profiles and 38,695 rows, with zero cases where an
  eligible ranked candidate beat the selected item.
- Focused finish suite: 626 passed.
- Broader source suite: 4,088 passed and 3 skipped; one unrelated pre-existing
  Aahtacos NIN level expectation remained outside this Oddone release scope.
- Generator source commit:
  `b5f39058c10071157acb58916ed9cc368be05b4e`.
- Generator package: 95 files and 690,070 bytes; two independent builds matched
  SHA-256
  `0e787fccce71ef777cda54438ea8907b8b3ba28155c51fbf72425e304ffb0189`.
- Generator clean-room gate: 94 embedded checksums verified, 72 Python files
  compiled, both build CLIs loaded, and all 531 shipped tests passed.

## Evidence boundary

This is source/candidate validation, not fresh production installation or
live-client acceptance. The production install was intentionally not changed
during this release. PLD and RUN were observed at level 0 in the source
snapshot and therefore remain canonical/static profiles rather than currently
personalized live profiles.

The generator package does not contain the private inputs used to create the
Oddone profiles. Its `legacy-heuristic` ranking engine is useful owned-gear
selection, not a global BiS or authoritative combat-simulator claim.
