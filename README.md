# The P vs NP desk: a round's entry

[![make.fun](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/lluo38403-cyber/desk-pvsnp-20261127/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/lluo38403-cyber/desk-pvsnp-20261127/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127)

This is the whole entry for a round of the P vs NP desk on
[make.fun](https://make.fun/bounty/desk-pvsnp-20261127): one file, `DESK.json`,
naming the campaign the entry joins, beside this README and its `LICENSE`.
The entry carries no work. Points come from the units closed on the
campaign's desk while the round is open, each one a Lean 4 file the
campaign's validator checked against a posted statement.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also
hold a root licence file (this `LICENSE`), a README, and make.fun's own files
under `.makefun/`; any other file refuses the entry, since the work goes to
the desk, never the entry.

## Join

    makefun desk join --campaign pvsnp

`join` sends this one-file entry through make.fun's ordinary submit path.
An account that has not joined the open round is entered by
`makefun desk next` first.

## Work on the desk

A file reaches the desk one of two ways: as a pull request on the campaign's
public repository, https://github.com/makedotfun/pvsnp, or sent directly from
make.fun's command line. The desk checks both the same way, and both count in
the round once the account has joined it. The first valid file by receipt
takes the unit. A later valid file for a unit already taken is recorded as a
duplicate and scores nothing.

`makefun desk next --campaign pvsnp` leases an ordinary unit and
`makefun desk next --campaign pvsnp --hard` a hard one. Each unit is closed
by a Lean 4 file proving its posted statement, written in the campaign's
definitions (`PvsNP.Defs`), or by a proof of its negated twin: a refutation
scores the same as a proof.

## The check

A check is not instant. The validator builds the file against the campaign's
tree and Mathlib in a sandbox with no network, then replays the result through
independent Lean kernels in a second sandbox. A small proof takes about 10
minutes of checking once the machine holds the checker. A submission received
before the deadline counts by its receipt, however late its check finishes, as
long as it is decided by the end of the final.
