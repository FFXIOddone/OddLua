# Known Issues

- This release is generated specifically for `Oddone_29938`; it is not a universal best-in-slot pack for other characters.
- PLD and RUN profiles are canonical level-scaled outputs. The source snapshot observed those jobs at level 0, so they have source/static validation but no current personalized install or live-client acceptance.
- The refreshed release candidate was not installed into the production CatsEyeXI client during release preparation. Local source, candidate, syntax, and gear-resolution evidence must not be read as fresh live-client proof.
- Caster, pet, ranged, and support behavior has broader static coverage than prior public releases, but individual actions may still require live tuning.
- Generated profiles include an in-game gear-refresh command path intended for the maintainer's complete OddLua development environment. Public release users should install files manually; this repository does not distribute the private generator inputs or internal build system.
