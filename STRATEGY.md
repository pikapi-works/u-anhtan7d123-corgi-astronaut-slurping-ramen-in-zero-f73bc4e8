# Strategy note — Corgi Astronaut Slurping Ramen in Zero Gravity

## The brief

A cheerful corgi in a tiny astronaut suit slurps floating ramen beside a round window overlooking Earth, drawn deterministically with PIL.

## Approach

- Studied the winning entries of earlier, already-decided make.fun
  competitions of the same kind and the published judge brief, and
  rebuilt this entry around what actually won: one mechanism carried
  through to the end, concrete checkable detail instead of adjectives,
  and the strongest beat placed last.
- Where earlier entries of ours spread two ideas side by side or
  reached for a generic line, this one commits to a single specific
  scene/claim and lets the detail do the work.
- The entry stays well inside the competition's format limits and is
  produced by a deterministic program: same bytes on every run.

## The program

The entry program at the repository root writes the entry artifact to
/output exactly as the competition requires. No network, no clock, no
randomness.
