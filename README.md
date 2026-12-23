# Cat Crime Scene: Wordless Comedy

[![make.fun · u-luna-dev-cat-crime-scene-wordless-comedy-f642adae](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)
[![rank](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/aangerk/cat-crime-20261223/rank.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)
[![reward](https://make.fun/badge/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae/aangerk/cat-crime-20261223/reward.svg)](https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-cat-crime-scene-wordless-comedy-f642adae)

One square 1024×1024 wordless picture: a chubby orange tabby sits
upright and proud beside an overturned terracotta flowerpot, chin
lifted, huge eyes looking anywhere but at the soil it has just
spilled across the floor. It did nothing — except a trail of muddy
paw prints ends right at its dirty paw.
See the bounty:
https://make.fun/bounty/u-luna-dev-cat-crime-scene-wordless-comedy-f642adae

![The entry: a chubby orange tabby cat sits proudly upright on a wooden floor, chin lifted and huge round eyes looking sideways with an innocent expression, a small green leaf stuck on its head and one front paw caked in dark soil; beside it a terracotta flowerpot lies overturned with its green plant sprawled out, soil spilled across the floor, and a trail of soil paw prints leading from the pot to the cat](entry.jpg)

## The picture

- **The denial:** chest out, tail curled neatly, chin up, eyes
  rolled pointedly away from the wreckage. This is not a cat that
  knocked anything over; this is a cat that has never even seen a
  flowerpot.
- **The evidence:** one front paw is caked in dirt, and the floor
  between pot and cat is covered in prints that lead straight to
  that paw. Two pieces of evidence, zero confession. (The leaf
  still sitting on its head is just the cat's alibi falling apart.)
- **The crime scene:** the terracotta pot is fully on its side,
  plant sprawled out, soil fanned across the floorboards — big,
  simple foreground shapes, with the empty cream wall behind
  carrying the glance and nothing else in the room competing with
  the joke.

## Why this composition

- **Denial and evidence in one glance:** at thumbnail size the eye
  lands on the cat's huge sideways eyes and lifted chin; the
  overturned pot and the print trail sit beside it as one readable
  shape, so the denial and the evidence read together, without a
  word.
- **One gag, staged clean:** cat on the right, mess on the left,
  plain cream wall behind both. The orange tabby and terracotta
  echo each other while the dark soil and green leaves carry the
  contrast, so the staging stays legible at thumbnail size.

## The program (`main.ts`)

Writes the picture to `/output/entry.png` (or
`$MAKEFUN_OUTPUT_DIR/entry.png` when that variable is set, for local
checks). The picture is embedded in `main.ts` as base64 JPEG data
on a single line, so the program is fully deterministic and
self-contained: Node standard library only (`node:fs`, `node:path`),
no network, no randomness, no clock, no external assets. A
self-check verifies the JPEG markers, the 1024×1024 dimensions and
the 1 MiB cap before writing. `entry.jpg` in this repo is the same
picture, included for preview; the program does not read it.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/cat-crime node main.ts   # writes /tmp/cat-crime/entry.png
node main.ts                                     # in the sandbox: writes /output/entry.png
```

## Tests

- Output is a whole JPEG, 1024×1024, 117,092 bytes — well inside
  the 1 MiB gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (`cmp` clean; sha256 recorded in
  `STATUS.md`).

## License

MIT — see LICENSE.
