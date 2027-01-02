# Scar Mrk

A UCI chess engine written entirely in SCAR, my own programming language
(Structured Concurrency And Regions, [SCAR](https://github.com/wins58xp/Scar)).

*Versión en español más abajo.*

## Features

- Alpha-beta search (negamax) with iterative deepening, aspiration windows,
  quiescence, transposition table, adaptive null move, LMR, (reverse) futility
  pruning, late move pruning, killers, countermoves and history.
- Lazy SMP (`Threads`) over a shared table, `Hash` up to 16384 MB, ponder.
- Syzygy tablebases (`SyzygyPath`).
- NNUE 768 -> 256x2 -> 1 with 4 king buckets, integer inference with AVX2.
- **The network is 100% own:** trained only on Scar Mrk's own self-play games and
  its own evaluations. No evaluations from other engines.
- The internal opening book is off by default (`UseBook`; in release 0.1.1, `UsarLibro`).
  The options had Spanish names up to 0.1.1; those names are still accepted.

## Download

Linux x86-64 static binary (CPU with AVX2) in
[Releases](https://github.com/wins58xp/scar-mrk/releases). Keep `scar_mrk.pesos`
next to the binary: the engine finds it automatically. No Windows build yet.

## Strength

Own test, not an official rating: against Fruit 2.1 at 1 s per move, 300 games,
+230 =51 -19, **+303.6 ± 45.7 Elo**.

## Building from source

With a SCAR compiler from 2026-12-28 or later (the current Scar Nous; the next public
release will be 0.8.0). It needs the `libscarsyzygy` library that `./install.sh` builds:

    scar build --fast uci.scar -o scar_mrk

The release binary was built from commit `ed0a95b`, with the Spanish names of
SCAR 0.5; that commit still builds with SCAR 0.5.

Portable static binary (what the release uses), from the generated C:

    clang -std=c11 -O3 -flto -ffp-contract=off -fbracket-depth=100000 \
      -fstack-protector -D_FORTIFY_SOURCE=2 -DSCAR_FAST -fwrapv -DNDEBUG \
      -static -march=x86-64-v3 -o scar_mrk scar_mrk.c \
      SCAR/native/scarsyzygy.c -lm -lpthread

(`SCAR/` is the folder of the SCAR compiler; `scarsyzygy.c` and Fathom go into
the binary.)

## License

GPL-3.0-or-later, for the code and the network. Copyright (C) 2026 wins58xp.

---

## Español

Motor de ajedrez UCI escrito entero en SCAR, mi propio lenguaje de programación
([github.com/wins58xp/Scar](https://github.com/wins58xp/Scar)).

- Búsqueda alfa-beta con profundización iterativa, ventanas de aspiración,
  quiescencia, tabla de transposición, jugada nula adaptativa, LMR, futilidad,
  poda de jugadas tardías, asesinas, contrajugadas e historia; Lazy SMP, ponder
  y tablas Syzygy.
- Red NNUE 768 -> 256x2 -> 1 con 4 cubetas de rey, **100 % propia**: entrenada
  solo con partidas y evaluaciones del propio motor, sin evaluaciones de otros
  motores.
- Libro de aperturas apagado por omisión.
- Binario estático para Linux x86-64 con AVX2 en *Releases*; `scar_mrk.pesos`
  va junto al binario.
- Medición propia (no es un rating oficial): contra Fruit 2.1 a 1 s por jugada,
  300 partidas, +303,6 ± 45,7 Elo.
- Licencia GPL-3.0-or-later.
