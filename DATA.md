# Mox Open Games: what each game records

*Open for comment since 23 December 2026 (updated on 25 December: Chess in the Garden has a second setting, Chess on the Starship, collecting under the same rule). If something is missing for this data to be useful to you, that is exactly what we want to hear.*

**Part of Human Mox · FCT project 2026.08728.CPCA · Deucalion supercomputer (Portugal)**

Mox Open Games is a small, open set of chess games played by people against an engine of known strength, outside Lichess. It is collected by Velmoxia (Lisbon) and released under CC0 1.0, like the Lichess database.

It is not meant to compete with Lichess in size. Its purpose is narrower: an independent, controlled set to **evaluate** human-like chess models, starting with our own project, Human Mox.

## Where the games come from

| Source | What it is | Status |
|---|---|---|
| Astrolipse chess tables | Chess tables inside a 3D world on the real map. A person sits down and plays an "explorer", which is labelled as a robot. | Collecting since 12 December 2026 |
| [Chess in the Garden](https://velmoxia.com/chess-in-the-garden/) | A calm game against Luna, an opponent on film, on velmoxia.com. | Collecting since 23 December 2026 (trial version) |
| [Chess on the Starship](https://velmoxia.com/chess-on-the-starship/) | The same game in another setting: Iris, a 3D robot on a starship, instead of Luna. Same rules, engine, level and clocks. | Collecting since 25 December 2026 (trial version) |

## What is recorded

The Garden already follows the rule we wrote for all our games (`spec 1`). The Astrolipse tables still use the older one and will move to it. This table is exact.

Chess on the Starship is the Garden with another opponent and another place. Everything said below about the Garden is true for it too, and both send `source` as `jardim`. To tell them apart, use `level` (`Luna` or `Iris`), `build` (`jardim-…` or `nave-…`) or the PGN `Event` (`Velmoxia Chess in the Garden` or `Velmoxia Chess on the Starship`). The device keeps one player code for both, so the same person can be compared in the two settings.

| | Astrolipse chess tables | Chess in the Garden |
|---|---|---|
| Moves, as PGN in the Lichess style | yes | yes |
| Time per move | clock after every move (`[%clk]`) | time spent on every move (`[%emt]`), and the clock after it (`[%clk]`) when there is one |
| Time control | 5, 10 or 15 minutes, no increment | 10+0, 10+5, 15+10, 20+0, 30+0 or no clock |
| Engine | Stockfish 19 lite, Skill Level 0, 6 or 14 | Stockfish 19 lite, Skill Level 5. The first replies come from a small list of openings, shuffled so that games do not start alike |
| Colour the person played | yes | yes |
| Result | yes | yes |
| How the game ended (mate, draw, resignation, time, walked away) | yes | yes, and who ended it (person or engine) |
| Number of moves | yes | yes |
| Whether the person asked for a hint on a move | no hints exist | yes, per move |
| When it was played | date and time (UTC) | month only |
| Player code | 12 letters; the same person gets the same code | 12 letters made at random on the device; the same browser keeps the same code |
| Time until the first piece is touched | no | yes, per move (`[%ft]`) |
| Pieces picked up and put back before the move | no | yes, per move (`[%hes]`) |
| Whether the person left the screen during a move | no | yes, per move (`[%blur]`) |
| Touch or mouse | no | yes |
| Order of the games by the same player, and whether a game follows the last one | from date and time | yes |
| Aids on screen (legal moves, coordinates, last move, hints, evaluation bar) | no | yes |
| "Did it feel like playing a person?", 1 to 5 | no | optional, asked after the game |
| How much chess the person plays (new to it, now and then, seriously) | no | optional, asked once |
| Shortest game kept | any | any, from the person's first move; games left halfway are kept too |

In Astrolipse the 12-letter code is derived with a keyed hash and cannot be turned back into an account. In the Garden it is random, made on the device when the person says yes, and it is not linked to anything. In both it only lets games by one player be grouped.

Garden games carry no day and no time, and we do not know whose code is whose. That is deliberate, and it has a cost: once published, a Garden game cannot be withdrawn on request. The player is told this before playing.

In the Garden, the time of the first move starts when the person presses Start, so it includes the greeting by Luna or Iris.

Players are named `Human` and `Stockfish 19 lite`, with its skill level, in the PGN.

## Consent

- **Astrolipse tables:** games are saved by default, as stated in the terms, and the player can choose "Do not save this game" before starting.
- **Chess in the Garden and Chess on the Starship:** the player is asked once, before the first game in either of them, with two buttons of the same size and nothing preselected: "Yes, share my games" or "No, just play". After each game there is a "Leave this one out" button. If the page is closed halfway through a game, that game is sent as `abandoned`; the player is told so before saying yes.

## What is never recorded

- No name, no username, no e-mail. The game record holds no IP address.

## Known limits

- **Small.** The site has few chess players. Expect hundreds of games, not millions.
- **Self-selected.** Whoever happens to play. Casual players, probably weaker on average than the Lichess population.
- **No rating.** We do not know how strong each person is, beyond what their games show.
- **The opponent is not human-like.** It is a weakened Stockfish. Its think time is randomised between about half a second and a few seconds, so engine clock times say nothing about difficulty.
- **The person knows they are playing a robot.**
- **The opponent does not look the same everywhere.** Luna is a filmed character and Iris is a 3D robot. The engine behind them is identical, so any difference in how people play is about the setting, but the choice of setting is theirs and not random.
- **Mobile and desktop are mixed.** The Garden records touch or mouse; the Astrolipse tables do not.

## The plan

1. Collect a baseline now, against the weakened Stockfish.
2. When Human Mox models exist, let the same public play them under the same conditions.
3. Compare the same measures across both: game length, error size by phase, time use, resignations, how often people come back.

## Questions we are asking

1. What is missing from the list above for this to be useful as an evaluation set?
2. The Garden asks for a self-declared level, once and optionally. Does that add more signal than noise?
3. The Garden keeps a random player code and only the month. Is the order of the games enough, or do you need the exact time?
4. Hesitations, the first touch and leaving the screen are recorded in the Garden. Would you use them, and how?
5. For a later blind test (the person does not know whether the opponent is an engine or a human-like model): what would you insist on in the design?

Reply by opening an issue in this repository or by e-mail: info@velmoxia.com.

## Human Mox and FCT

Human Mox is a project to train open, human-like chess models for every playing level. Portugal's Foundation for Science and Technology (FCT) granted it computing time on the Deucalion supercomputer: **project 2026.08728.CPCA**, planned for February to July 2027. The pre-registered plan is at https://doi.org/10.5281/zenodo.24960483 and the public diary at https://velmoxia.com/en/human-mox/.

Collecting these games does not use that computing time. The games are for evaluating the models that will be trained with it.

## Honest note on how this is built

The code is written with AI assistance. The chess, the design of the data and the analysis are the author's. That is one more reason to get the method checked before collecting at scale.

Bernardo Ramos Coelho · Velmoxia · *We take science seriously. The rest is play.*
