# Falling-block rules reference

Research for [issue 9](https://github.com/copperkite-sandbox/reefstack/issues/9), checked 2026-12-24. Defaults are suggestions for the v1 spec, to be tuned by playing.

## Recommended defaults

| Mechanic | Default for Reef Stack |
|---|---|
| Rotation | Quarter turns both ways, four states per piece. If blocked, try one cell sideways, the other side, then one cell up. The long piece also tries two cells sideways. |
| Randomizer | Shuffle all seven shapes, deal them, repeat. |
| Gravity | `max(100, 800 × 0.85^(level − 1))` ms per row. Level up every 10 lines. |
| Lock delay | 500 ms on the ground; up to 10 resets per piece. |
| Key repeat | 170 ms delay, then one cell every 40 ms. |
| Line score | `100 × lines² × level`: 100 / 400 / 900 / 1600 at level 1. |
| Drop score | Soft drop 1 per cell, hard drop 2 per cell. |
| Board | Not 10 × 20. Try 9 wide × 16 tall (see [the ruling](#what-tetris-holding-v-xio-protects)). |

**Source quality.** Numbers marked **[code]** were read in source code: a [disassembly of NES Tetris](https://github.com/CelestialAmber/TetrisNESDisasm/blob/94581c0306fa0009fe11fde48222875549d15b8b/main.asm) (US version, 60 frames/s) or the open-source game [NullpoMino](https://github.com/nullpomino/nullpomino/tree/4de098dd0b48d991247313d8dba30b9721e6f9d9). Numbers marked **[wiki]** come from fan wikis. The Tetris Company's design guideline is not officially public, so guideline numbers could not be checked against the original.

## Rotation and wall kicks

A wall kick nudges a piece when its plain rotation is blocked.

| Option | Behaviour |
|---|---|
| None | NES: a blocked rotation is undone. [code: `rotate_tetrimino`] |
| Simple sideways | In place, 1 right, 1 left. The long piece never kicks, and some L/J/T cases are refused. [[wiki](https://harddrop.com/wiki/TGM_Rotation)] |
| Full tables (SRS) | Five positions tested per rotation, with separate data for the long piece. [[wiki](https://harddrop.com/wiki/SRS)] |

**Default:** try these offsets in order and take the first that fits; otherwise the rotation fails.

1. In place.
2. One cell sideways: right first for clockwise, left first for counter-clockwise. This keeps mirrored pieces fair.
3. One cell the other way.
4. One cell up (helps against the floor).
5. Long piece only: two cells sideways, in the same left/right order.

An up-kick always uses one lock-delay reset, and none are allowed once the resets run out. Otherwise a piece could climb forever.

## 7-bag

| Option | Behaviour |
|---|---|
| Independent random | Each piece is unrelated to the last, so droughts have no limit. |
| Re-roll on repeats | Remembers recent pieces and re-rolls matches. NullpoMino includes 4- and 6-roll versions. [code: `History4RollsRandomizer`, `History6RollsRandomizer`; seen in the file list, not read] |
| 7-bag | Shuffle all seven, deal, reshuffle. [code: [`BagRandomizer`](https://github.com/nullpomino/nullpomino/blob/4de098dd0b48d991247313d8dba30b9721e6f9d9/nullpomino-core/src/main/java/net/omegaboshi/nullpomino/game/subsystem/randomizer/BagRandomizer.java)] |

With a 7-bag there are 5,040 orders per bag, at most 12 other pieces between two of the same shape, and at most four S/Z pieces in a row. [[wiki](https://harddrop.com/wiki/Random_Generator); the limits also follow from the method]

**Default:** plain 7-bag with a Fisher–Yates shuffle and no first-piece rule. Pass in the random source so tests can use a seed. Refill the queue early enough that the three-piece preview is always full.

## Gravity by level

| Option | Numbers |
|---|---|
| NES frame table | 48 frames per row at level 0 (about 800 ms), 6 at level 9 (100 ms), 2 at level 19, 1 from level 29. [code: `framesPerDropTable`] |
| Formula curve | `(0.8 − (L−1) × 0.007)^(L−1)` seconds: 1.0 s at level 1, 0.355 s at 5, 0.064 s at 10, 0.007 s at 15. [[wiki](https://harddrop.com/wiki/Tetris_Worlds); the page's exponent is garbled in text form, but the results match its table] |

NES play levels up every 10 lines from a level 0 start. [code: `incrementLines`]

**Default:** start at level 1, add a level every 10 lines, and use `max(100, 800 × 0.85^(level − 1))` ms per row.

| Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 12 | 14+ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ms per row | 800 | 680 | 578 | 491 | 418 | 355 | 302 | 256 | 218 | 185 | 134 | 100 |

The 100 ms floor keeps late levels playable. Soft drop is one row every 40 ms, always faster than gravity.

## Lock delay

| Option | Behaviour |
|---|---|
| None | NES: the piece locks on the first gravity step it cannot take. [code: `drop_tetrimino`] |
| Step reset | The timer restarts only when the piece falls a row. [[wiki](https://harddrop.com/wiki/lock_delay)] |
| Move reset, unlimited | Any successful move or rotation restarts it, so a piece can be stalled forever. [[wiki](https://harddrop.com/wiki/Infinity)] |
| Move reset, capped | 0.5 s, up to 15 resets. [[wiki](https://tetris.wiki/Tetris_Guideline); the shared cap of 15 is also in NullpoMino's [`Standard.rul`](https://github.com/nullpomino/nullpomino/blob/4de098dd0b48d991247313d8dba30b9721e6f9d9/nullpomino-run/config/rule/Standard.rul)] |

**Default:** 500 ms, capped move reset.

- The timer runs only while the piece is resting on something.
- Falling to a new lowest row restarts the timer.
- A successful move or rotation while resting also restarts it, and uses one of 10 resets. The count never refills for that piece.
- With no resets left, the piece locks as soon as it is resting.
- Hard drop locks at once. Soft drop does not.

## Key auto-repeat

| Option | Delay, then repeat |
|---|---|
| NES | 16 frames, then every 6 (about 267 ms, then 100 ms). [code: `DAS_RESET`, `DAS_DELAY`] |
| Guideline recommendation | 10 frames, then every 2 (about 167 ms, then 33 ms). [[wiki](https://tetris.wiki/Tetris_Guideline)] |
| Instant | No repeat interval: the piece jumps to the wall. Offered by some fan games. [[wiki](https://harddrop.com/wiki/DAS)] |

**Default:** move once on key press, wait 170 ms, then move every 40 ms. If both directions are held, the latest press wins. Rotate, hold and hard drop never repeat.

Run these timers in the game loop and ignore `keydown` events where [`event.repeat`](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/repeat) is true, so feel does not depend on the computer's keyboard settings.

## Line-clear scoring

| Option | 1 / 2 / 3 / 4 lines | Multiplier |
|---|---|---|
| NES | 40 / 100 / 300 / 1200 | level + 1 [code: `pointsTable`] |
| Guideline | 100 / 300 / 500 / 800 | level [[wiki](https://harddrop.com/wiki/Scoring); same base values in NullpoMino's `MarathonMode`] |

Guideline drops score 1 per soft-dropped cell and 2 per hard-dropped cell. [[wiki](https://harddrop.com/wiki/Scoring)]

**Default:** `100 × lines² × level`, giving 100 / 400 / 900 / 1600 at level 1. It is easy to remember, rewards bigger clears, and is not either table above. Use the level before the clear. Keep the 1 and 2 points per dropped cell, not multiplied by level.

## What Tetris Holding v. Xio protects

**This is a plain-language reading, not legal advice.** Source: [the opinion](https://cases.justia.com/federal/district-courts/new-jersey/njdce/3:2009cv06115/235418/61/0.pdf), *Tetris Holding, LLC v. Xio Interactive, Inc.*, 863 F. Supp. 2d 394 (D.N.J. May 30, 2012). Page numbers are the opinion's own.

It is one trial court's summary judgment against a near-identical commercial clone. Later history and other rulings were not researched.

**Free to use (pp. 15–16, 25).** Game mechanics and rules. The court described the unprotected idea broadly: shapes made of square blocks fall, the player rotates and fits them, full rows vanish for points, and reaching the top ends the game.

**Treated as protected expression (pp. 27–33):**

- The pieces' style, design, shape and movement, including bright colors, separately outlined squares, and how they move and rotate.
- The exact 20 × 10 field. A tall field is not the issue. The court's examples of alternatives were a field three times as high as wide, or 15 high by 8 wide.
- The look of the ghost piece and the next-piece display. The court was not persuaded that these are rules, and said that even if they were, copying their "look and feel" infringed.
- "Garbage" lines, the color change when a piece locks, and blocks filling the screen at game over.

**Limits.** The court said the elements in the last three bullets might not infringe "standing alone"; overwhelming overall similarity mattered most (p. 31). It left Tetris Holding's other claimed features undecided (p. 34). Those appear to include starting orientation and the way rows vanish and collapse. The opinion does not discuss hold, wall kicks, 7-bag, lock delay or key repeat. Scoring features appear only in a quoted Customs decision (p. 33), which the court did not adopt in full.

**Trade dress (pp. 35–37).** The court also ruled for Tetris Holding on brightly colored four-block pieces plus the tall field, as used in advertising and packaging.

### v1 features this touches

| Feature | Concern | Suggestion |
|---|---|---|
| Seven four-cell shapes | **Highest.** Piece shape and look were central to the ruling. | Draw each as one continuous sea creature or coral, with no outlined squares and no familiar color-per-shape scheme. Changing some shapes would lower the overlap further, but that changes v1. |
| Board size | 20 × 10 was named directly. | Use 9 × 16, then adjust by playtest. |
| Ghost piece | Look was protected; the function is less clear. | Show the landing spot another way, such as a glow or shadow on the reef, not an outline of the piece. |
| Three-piece preview | Same as ghost. | Use a themed display, such as creatures waiting in a current, not a plain "next" box. |
| Rotation and movement | Movement was listed as expression. | Use our own kick order and animation, as above. |
| Lock and game-over effects | Color darkening and screen fill were named. | Use reef effects, such as settling sand and a tide washing over. |
| Row clear | Left undecided. | Use an original animation. |
| Names | Not a copyright point in the opinion. Tetris.com reportedly claims "Tetris" and "Tetriminos" as trademarks (from a search summary, not checked). | Avoid both words, and similar ones, in the game, its code names and its page. |

Personal use lowers the practical exposure but is not something this opinion rules on. If the game is ever published, get real legal advice first.

## Not verified

- The official Tetris design guideline: all its numbers here are second-hand.
- Wiki numbers were read through an automated page reader, not checked line by line.
- Any appeal, later treatment or other rulings on falling-block games.
- The recommended defaults have not been playtested. The 9 × 16 board is the most likely to need tuning.
