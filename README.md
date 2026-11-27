# Replydread

[![Competition](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0.svg)](https://make.fun/c/u-deranalabs-invent-a-word-we-need-17a020e0)
[![Rank](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0/Samot72/u-deranalabs-invent-a-word-we-need-17a020e0-entry/rank.svg)](https://make.fun/c/u-deranalabs-invent-a-word-we-need-17a020e0)
[![Reward](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0/Samot72/u-deranalabs-invent-a-word-we-need-17a020e0-entry/reward.svg)](https://make.fun/c/u-deranalabs-invent-a-word-we-need-17a020e0)

Entry for [Invent a Word We Need](https://make.fun/c/u-deranalabs-invent-a-word-we-need-17a020e0) — a program that writes one invented English word together with its one-line definition.

## The line

> replydread (n.) — the dread of watching the typing dots appear, vanish, and appear again after a message you can't unsend.

**122 characters** (Unicode code points), one invented word with its one-line definition, well inside the 1–140 gate.

## Why this word

English has no word for the dread of watching the typing dots appear,
vanish, and appear again after a message you cannot unsend — and now it
does. "Replydread" is built from two plain words every reader knows,
names a feeling every reader has felt, and will be wanted the next time
the dots appear.

## How it works

`main.ts` is a dependency-free Node 22 program. It keeps the word and its
definition as a single constant, checks it against the gate (one line,
1–140 code points, never blank), writes it to `entry.txt` in the harness
output directory (`$MAKEFUN_OUTPUT_DIR`, default `/output`), then reads
the file back to prove the bytes survived the round trip.

## Verify locally

```sh
node main.ts
cat /output/entry.txt
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/u-deranalabs-out node main.ts
cat /tmp/u-deranalabs-out/entry.txt
```
