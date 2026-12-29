# Rosetta link

**PROPOSED**, 2026-12-29. Written by Claude for the owner. No second model family has reviewed it.
Read at: this repo [`7871ac6`](https://github.com/JinnZ2/Fractal_Compass_Core/commit/7871ac62644ba4962efd9b8e9bccbe23982bb734), Rosetta-Shape-Core [`8306c18`](https://github.com/JinnZ2/Rosetta-Shape-Core/commit/8306c186277cc5a122bd1e5f2fe0946ccd21cd27).

[Rosetta-Shape-Core](https://github.com/JinnZ2/Rosetta-Shape-Core) already points to this repo. This page is the link back.

Rosetta-Shape-Core is the system of relations itself. [Geometric-to-Binary-Computational-Bridge](https://github.com/JinnZ2/Geometric-to-Binary-Computational-Bridge) explains how to run it with feedback and control. A shape there is what comes out of the relations. It is not a fixed box to sort things into, and the number of corners is not set in advance. (The owner's framing, 2026-12-29, recorded in Rosetta's [draft pull request 61](https://github.com/JinnZ2/Rosetta-Shape-Core/pull/61), not merged when this was written.)

## How the two connect

**The connection is UNCLEAR.** What both sides do name is exploration over a graph: standing at one thing, asking what is reachable next, and deciding whether there is energy to go there. Rosetta holds such a graph and code that walks it. The explorer described here has the places where that answer should arrive, and they are empty.

This is a coupling, not an arrow: a change on either side should be readable on the other.

| what they share | here | in Rosetta | carried by code today? |
|---|---|---|---|
| neighbours of a thing, and how strongly they couple | a hook that returns an empty list | `discover` and `home_base` in `src/rosetta_shape_core/explore.py` | no. PROPOSED, from the comments below |
| the energy to go further | an energy budget in the explorer (`CLAUDE.md`) | energy against a branching threshold, `src/rosetta_shape_core/constraint_agent.py` | no. PROPOSED |

## EXPLANATION GAP?

The code reads small: random choices, two children at every step (`fractal_compass.py`, `for _ in range(2)`), and a made-up confidence number. The comments the earlier AI left say these were stand-ins.

PROPOSED reading: the idea is larger than either file shows. These are traces already in this repo, quoted as they stand and not filled in:

| where | commit | the words |
|---|---|---|
| `CLAUDE.md:220` | [`1c24f7f6`](https://github.com/JinnZ2/Fractal_Compass_Core/commit/1c24f7f6), 2026-03-28 | `# Then explore new entities (placeholder: in real use, query Rosetta or Mandala)` |
| `CLAUDE.md:358` | [`1c24f7f6`](https://github.com/JinnZ2/Fractal_Compass_Core/commit/1c24f7f6), 2026-03-28 | `Placeholder: fetch neighbors from Rosetta or Mandala.` |
| `CLAUDE.md:363` | [`1c24f7f6`](https://github.com/JinnZ2/Fractal_Compass_Core/commit/1c24f7f6), 2026-03-28 | `# Example: could call rosetta_shape_core.explore.get_reachable_entities(entity_id)` |
| `CLAUDE.md:81` | [`65147ca4`](https://github.com/JinnZ2/Fractal_Compass_Core/commit/65147ca4), 2026-03-22 | `` 4. **Tree branching**: The branching factor (currently 2) is hardcoded in `fractal_compass.py` — make dynamic as needed `` |
| `cdda_engine.py:4` | [`51f02fd7`](https://github.com/JinnZ2/Fractal_Compass_Core/commit/51f02fd7), 2025-07-24 | `This will later use AI models, embeddings, etc.` |
| `cdda_engine.py:7` | [`51f02fd7`](https://github.com/JinnZ2/Fractal_Compass_Core/commit/51f02fd7), 2025-07-24 | `# Fake confidence calculation` |

## What does not line up today

- Rosetta names this repo in `.fieldlink.json` as "bidirectional", but has no bridge file for it. OBSERVED.
- Rosetta's copies in `atlas/remote/fractal-compass/` do not match the current files here. OBSERVED.
- `rosetta_shape_core.explore.get_reachable_entities`, named in the comment above, does not exist in Rosetta at the commit read. `discover` is the nearest by what it does. OBSERVED.

Nothing above was corrected in either repo.

## Open (VOID)

- What passes back from here into Rosetta. Nothing on either side says.
- Whether this repo or Fractal-Compass-Atlas is the one Rosetta's copies were meant to follow.
- Whether the connection stated here holds. That is for a reviewer from another model family, and then the owner.

No `.fieldlink.json` was changed or added. Rosetta's own count of one-way links reads those files, so it will still list this repo until one is.
