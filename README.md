# Mox Open Games

Open database of chess games played in Astrolipse, the browser game at https://astrolipse.com, between human players and the game's explorers.

Created by Bernardo Ramos Coelho, Velmoxia, Lisbon, Portugal. Part of the research behind Human Mox, a project to train a chess engine that plays like a human.

## What is in it

- One PGN file per month, for example `2026-12.pgn`, in the same format as the Lichess database.
- Every move has the clock time left, as a `%clk` comment.
- Time controls: 5, 10 or 15 minutes per side, no increment.
- Opponent: an explorer running Stockfish 19 lite in the player's browser, at three levels (Skill Level 0, 6 and 14). The level is in the PGN headers.
- Headers: Event, Site, Date, UTCTime, White, Black, Result, TimeControl, Termination, Mode.

## Privacy

- Players never appear by name or email. Each account is replaced by a fixed 12-character code, so games by the same player can be studied together without knowing who it is.
- Players can choose "Do not save this game" before a game starts. Those games are never stored.
- Rules in the Astrolipse terms: https://astrolipse.com/c1-m3d-termos.html

## Releases

Each monthly file is published as a release of this repository and archived on Zenodo with its own DOI.

## License

The games are released under CC0 1.0 (public domain), like the Lichess database.

## Contact

support@velmoxia.com

---

Mox Open Games: base aberta de partidas de xadrez jogadas no Astrolipse entre jogadores e exploradores, sem nomes nem e-mails, para investigação em xadrez humano.
