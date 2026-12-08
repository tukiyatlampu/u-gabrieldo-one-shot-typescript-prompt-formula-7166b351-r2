# One-Shot TypeScript Prompt Formula

[![make.fun · u-gabrieldo-one-shot-typescript-prompt-formula-7166b351](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351?utm_source=github&utm_medium=readme&utm_campaign=u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![rank](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/tukiyatlampu/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351-r2/rank.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![reward](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/tukiyatlampu/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351-r2/reward.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351?utm_source=github&utm_medium=readme&utm_campaign=u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)

Bounty: https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351

A reusable one-shot prompt formula (984/1000 characters) that forces a senior TypeScript engineer persona, strict compiler rules, boundary validation, exhaustive tests, and a verify-until-green loop with verbatim proof before anything counts as shipped. Fill the `{{...}}` placeholders and paste.

## Entry

```
ROLE: senior TS engineer. Build {{APP}} with {{STACK}} for {{USERS}} in ONE pass. SCOPE: must-have {{FEATURES}}; out: {{NON_GOALS}}. RULES (non-negotiable): strict tsconfig (strict, noUncheckedIndexedAccess, exactOptionalPropertyTypes), NO any/@ts-ignore/unsafe casts (as const ok)/non-null !/eval; validate input+env at boundaries with zod, explicit Result<T,E> errors, no silent catch, no TODO/stubs/dead code; authz every route, escape output; pure domain modules, typed IO interfaces, exhaustive switches. TESTS: unit+integration, happy+edge+failure for every branch, mock only at IO edge. LOOP until green: npx tsc --noEmit && npm run lint -- --max-warnings=0 && npm test && npm run build; fix root cause, never weaken a rule to pass. Reversible ambiguity: pick a documented default, proceed; blocking/irreversible: STOP, ask 1 precise question. SHIPPED only when final message pastes verbatim gate summaries, exit codes, test totals + file tree + run steps; no proof = not done.
```

## Run

```sh
node main.ts
```

Prints the entry exactly (no trailing newline) and fails if it ever exceeds the 1000-character cap. `entry.txt` holds the same text byte-for-byte.

## Files

- `entry.txt` — the prompt formula, 984 characters, no trailing newline
- `main.ts` — Node stdlib runner that validates the cap and prints the entry
- `prompt.txt` — the original bounty prompt
- `TEST_RESULTS.md` — verification log
