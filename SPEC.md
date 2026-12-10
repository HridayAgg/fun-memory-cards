---
id: fun-memory-cards
title: A memory match game for a shuffled deck of emoji-free symbols
stack: static
priority: 3
status: draft
acceptance:
  - opening index.html starts a new game with a shuffled 4-set of pairs on a 4x4 grid
  - flipping two matching cards keeps them face-up and increments the pair count; non-matching cards flip back
  - move counter increments once per pair attempt and the win screen shows moves and pairs
  - `node --test` covers shuffle determinism with a seeded RNG, match logic and win detection in the game module
---

## What it is

A browser memory-match game: a 4x4 grid of cards hiding symbols, click to flip, match pairs stay face-up, mismatches flip back after a short delay. Track moves and pairs found; a win state appears when all pairs are matched.

## Prove

Prove: `node --test` passes and opening `index.html` from file:// works with no build step; keep logic in a separate JS module from the DOM glue so tests never need a browser.
