# quandon-ir8547

> **Assertion this repository will satisfy:**
> Given any algorithm and key length, the library returns the correct NIST IR 8547 status with the clause citation attached, at 100% branch coverage.

The rules, separated from the scanner so they can be tested exhaustively, cited in a client
report, and reused in Stage 2.

Includes a regression test asserting that the key-size exemptions present in the November 2024
draft are **absent** - they were removed when IR 8547 was finalised on 27 October 2026. Any
assessment scored before that date was scored against rules that no longer hold, and that test
is what proves this library knows the difference.

## Status

Stage 1, week 0. Scaffold only. Built in weeks 1-11.

## Licence

Apache-2.0.
