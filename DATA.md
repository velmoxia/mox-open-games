# Mox Open Games: what each game records

*Open for comment since 23 December 2026. If something is missing for this data to be useful to you, that is exactly what we want to hear.*

**Part of Human Mox · FCT project 2026.08728.CPCA · Deucalion supercomputer (Portugal)**

Mox Open Games is a small, open set of chess games played by people against an engine of known strength, outside Lichess. It is collected by Velmoxia (Lisbon) and released under CC0 1.0, like the Lichess database.

It is not meant to compete with Lichess in size. Its purpose is narrower: an independent, controlled set to **evaluate** human-like chess models, starting with our own project, Human Mox.

## Where the games come from

| Source | What it is | Status |
|---|---|---|
| Astrolipse chess tables | Chess tables inside a 3D world on the real map. A person sits down and plays an "explorer", which is labelled as a robot. | Collecting since 12 December 2026 |
| Chess in the Garden | A filmed chess game on velmoxia.com. | Built, collection not switched on yet |

## What is recorded for every game

- **The moves**, as standard PGN in the Lichess style.
- **The clock after every move** (`[%clk]`), for both sides. Think time per move can be derived from it.
- **Time control**: 5, 10 or 15 minutes, no increment.
- **The engine and its level**: Stockfish 19 lite, Skill Level 0, 6 or 14 (shown to the player as Beginner, Medium, Strong). It runs in the player's browser.
- **The colour the person played.**
- **The result.**
- **How the game ended**: mate, draw, resignation, time, or the person walked away.
- **The number of moves.**
- **When it was played** (UTC).
- **The source** (Astrolipse table or Garden).
- **A 12-letter code in place of the player.** The same person gets the same code, so games by one player can be grouped. It is derived with a keyed hash and cannot be turned back into an account.

Players are named `Human` and `Stockfish 19 lite (skill N)` in the PGN.

## What is never recorded

- No name, no username, no e-mail. The game record holds no IP address.
- No game at all if the player chooses "Do not save this game" before starting.

## Known limits

- **Small.** The site has few chess players. Expect hundreds of games, not millions.
- **Self-selected.** Whoever happens to play. Casual players, probably weaker on average than the Lichess population.
- **No rating.** We do not know how strong each person is, beyond what their games show.
- **The opponent is not human-like.** It is a weakened Stockfish. Its think time is randomised between about half a second and a few seconds, so engine clock times say nothing about difficulty.
- **The person knows they are playing a robot.**
- **Mobile and desktop are mixed**, and we do not record which.

## The plan

1. Collect a baseline now, against the weakened Stockfish.
2. When Human Mox models exist, let the same public play them under the same conditions.
3. Compare the same measures across both: game length, error size by phase, time use, resignations, how often people come back.

## Questions we are asking

1. What is missing from the list above for this to be useful as an evaluation set?
2. Should we ask players for a self-declared level, or does that add more noise than signal?
3. Should we publish the exact time of each game, or only the date?
4. Is it worth recording the device type (touch or mouse)?
5. For a later blind test (the person does not know whether the opponent is an engine or a human-like model): what would you insist on in the design?

Reply by opening an issue in this repository or by e-mail: info@velmoxia.com.

## Human Mox and FCT

Human Mox is a project to train open, human-like chess models for every playing level. Portugal's Foundation for Science and Technology (FCT) granted it computing time on the Deucalion supercomputer: **project 2026.08728.CPCA**, planned for February to July 2027. The pre-registered plan is at https://doi.org/10.5281/zenodo.24960483 and the public diary at https://velmoxia.com/en/human-mox/.

Collecting these games does not use that computing time. The games are for evaluating the models that will be trained with it.

## Honest note on how this is built

The code is written with AI assistance. The chess, the design of the data and the analysis are the author's. That is one more reason to get the method checked before collecting at scale.

Bernardo Ramos Coelho · Velmoxia · *We take science seriously. The rest is play.*
