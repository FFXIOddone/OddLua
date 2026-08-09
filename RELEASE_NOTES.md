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

## Evidence boundary

This is source/candidate validation, not fresh production installation or
live-client acceptance. The production install was intentionally not changed
during this release. PLD and RUN were observed at level 0 in the source
snapshot and therefore remain canonical/static profiles rather than currently
personalized live profiles.
