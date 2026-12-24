# Coding standards

The rules for this repo, for humans and agents alike. Keep this file short: a
rule belongs here only if breaking it has cost us something, or would.

## Structure

- **Game rules live in `src/game/`**, as plain functions that take a state and
  return a new one. Never mutate a state in place.
- **No React, DOM, storage, sound, timers, clock or `Math.random` in there.**
  Pass in elapsed time and the random source. Lint catches most breaches; don't
  work around it.
- Everything else only renders the state, plays sounds and passes in input. An
  `if` about game rules belongs in `src/game/`.
- Code outside `src/game/` imports only from `src/game/index.ts`.

## Originality

- Names, art, sounds and piece colours are our own. Nothing copied from, or
  made to resemble, an existing game or show.
- Don't use "Tetris", "Tetrimino" or similar names anywhere, including in code.
- Don't import art or audio files made elsewhere.

## Saved data

- Missing, corrupt or older saved data must never crash the game. Load what is
  valid and use a default for the rest. Test each case.
- **A high score saved by an older version must still load.**

## Tests

- **Every behaviour you add needs a test that fails when that behaviour is
  removed.** Guards and edge cases count. If you can delete a line of your
  change and every test still passes, a test is missing.
- Put tests next to the code, in `*.test.ts` or `*.test.tsx`.
- Test timing by passing in elapsed time. Never wait on a real timer.

## UI

- Everything works by keyboard.
- Every control has an accessible name.
- Animations respect the system's reduced-motion setting.

## Dependencies

- Don't add a runtime dependency for something a few lines of code can do. Any
  new dependency needs a sentence in the PR saying why.
- No game engines or CSS frameworks unless Doug approves.

## Checks

- `npm run check` and `npm run build` must pass. Don't bypass the pre-commit hook.
