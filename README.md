# Constant-distance circularity for aligned rotor aggregation, in Lean 4

[![CI](https://github.com/nitromannitol/Aligned-Rotor-Aggregation/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Aligned-Rotor-Aggregation/actions/workflows/build.yml)
[![Comparator audit](https://github.com/nitromannitol/Aligned-Rotor-Aggregation/actions/workflows/comparator.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Aligned-Rotor-Aggregation/actions/workflows/comparator.yml)

**This formalization now lives in [ARW-Critical](https://github.com/nitromannitol/ARW-Critical), in
[`lean/aligned-rotor`](https://github.com/nitromannitol/ARW-Critical/tree/main/lean/aligned-rotor).**
The statements, the build instructions and further changes are there.

It proves that in rotor-router aggregation on `ℤ²`, with every rotor pointing north at first and turning clockwise,
the set occupied by `n` particles from the origin contains every site at distance less than `r − C` and lies within
distance `r + C` of the origin, where `r = √(n/π)` and `C` is one constant for all `n`.

[`lean/rotor-sectors`](https://github.com/nitromannitol/ARW-Critical/tree/main/lean/rotor-sectors) builds on commit
`141e4301927b` of this repository, so its other files stay as they are.

The Lean code of this library was written with AI assistance, using models from Anthropic (Claude).
The proofs follow a text that AI models wrote, [*Constant radial error for aligned rotor aggregation on the square
lattice*](https://github.com/nitromannitol/ARW-Critical/blob/main/supplementary/rotor-walk/aligned-rotor.pdf). No person has verified it, or compared the Lean statements with it.

Licence: Apache 2.0, see `LICENSE`.
