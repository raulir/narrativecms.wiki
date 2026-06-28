# Exercise types

## E1 — letter on keyboard

**Question:** Large letter name (e.g. C, D#, Bb) as text with sharp/flat styling.

**Instruction:** Default “Play the key”.

**Answer:** Press the matching key on the interactive keyboard.

**Parameters:** `lowest`, `highest` — note range (`C4`, `E4#`, `Db4`, …); `sharp` (0|1) — allow sharps; `flat` (0|1) — allow flats.

**Example:**

```json
{
  "lowest": "C4",
  "highest": "B4",
  "sharp": 0,
  "flat": 0
}
```

With sharps and flats:

```json
{
  "lowest": "C4",
  "highest": "B4",
  "sharp": 1,
  "flat": 1
}
```

## E2 — keyboard to letter

**Question:** Read-only keyboard with one key highlighted.

**Instruction:** Default “What is the marked note?”.

**Answer:** Pick one of three text buttons (letter names).

**Parameters:** `lowest`, `highest` — note range; `sharp` (0|1) — allow sharps; `flat` (0|1) — allow flats. Pool must contain at least three distinct notes.

**Example:**

```json
{
  "lowest": "C4",
  "highest": "G4",
  "sharp": 1,
  "flat": 0
}
```

## E3 — score to keyboard

**Question:** Treble score with one note on the staff.

**Instruction:** Default “Play the key”.

**Answer:** Play that note on the keyboard (single press submits).

**Parameters:** `lowest`, `highest` — note range; `sharp` (0|1) — allow sharps; `flat` (0|1) — allow flats.

**Example:**

```json
{
  "lowest": "C4",
  "highest": "B4",
  "sharp": 0,
  "flat": 0
}
```

## E4 — step and skip in score

**Question:** Treble score with two notes.

**Instruction:** Default “Please select correct movement”.

**Answer:** Pick one of three text buttons (step up/down, skip up/down, repeat).

**Parameters:** `lowest`, `highest` — note range; `sharp` (0|1) — allow sharps; `flat` (0|1) — allow flats.

**Example:**

```json
{
  "lowest": "C4",
  "highest": "B4",
  "sharp": 0,
  "flat": 0
}
```

## E5 — play following notes

**Question:** Treble score with a note sequence (left to right).

**Instruction:** Default “Play following notes”.

**Answer:** Play every note in order on the keyboard; correct notes turn green; all must match.

**Parameters:** `lowest`, `highest` — note range; `sharp` (0|1) — allow sharps; `flat` (0|1) — allow flats; `notes` — sequence length (default 3 in E5 panel).

**Example:**

```json
{
  "lowest": "C4",
  "highest": "G4",
  "sharp": 0,
  "flat": 0,
  "notes": 4
}
```

## E6 — step and skip blank

**Question:** Treble score with one visible note and one hidden note (empty box on the staff).

**Instruction:** Default “Please play notes as {{movement}}” (movement word inserted in the description).

**Answer:** Play both notes in order on the keyboard; the hidden note is revealed when played; a wrong first note submits immediately.

**Parameters:** `lowest`, `highest` — note range; `sharp` (0|1) — allow sharps; `flat` (0|1) — allow flats; `target` (1|2, default 2) — which note is blank (1 = first, 2 = second).

**Example:**

```json
{
  "lowest": "C4",
  "highest": "B4",
  "sharp": 0,
  "flat": 0,
  "target": 2
}
```

Blank first note:

```json
{
  "lowest": "C4",
  "highest": "B4",
  "sharp": 0,
  "flat": 0,
  "target": 1
}
```

## E7 — note names

**Question:** One note on the treble G line with a duration shape (semibreve, minim, crotchet, quaver, or semiquaver).

**Instruction:** Default “What is this?”.

**Answer:** Pick one of three text buttons with duration names.

**Parameters:** `include` — array of 3–5 keys: `semibreve`, `minim`, `crotchet`, `quaver`, `semiquaver`; pool for questions; always 3 buttons per question. If fewer than 3 valid keys are given, defaults to `semibreve`, `minim`, `crotchet`.

**Example (full pool):**

```json
{
  "include": ["semibreve", "minim", "crotchet", "quaver", "semiquaver"]
}
```

**Example (minimum pool):**

```json
{
  "include": ["minim", "crotchet", "quaver"]
}
```

## E8 — note length in counts

**Question:** One note on the treble G line with a duration shape (semibreve, minim, crotchet, quaver, or semiquaver).

**Instruction:** Default “How long is this {{markup}}?” (`{{markup}}` replaced with “note”).

**Answer:** Pick one of three text buttons with count labels (e.g. “4 counts”, “1/2 a count”).

**Parameters:** `include` — array of 3–5 duration keys; pool for questions; always 3 buttons per question. Same normalisation as E7.

**Example:**

```json
{
  "include": ["semibreve", "minim", "crotchet", "quaver", "semiquaver"]
}
```

## E9 — note duration to counts

**Question:** Text only — no score. Shows the translated duration name (semibreve, minim, crotchet, quaver, or semiquaver) in a box, same layout idea as E1’s letter box.

**Instruction:** Same as E8 — default “How long is this {{markup}}?” (`{{markup}}` replaced with “note”).

**Answer:** Pick one of three text buttons with count labels (e.g. “4 counts”, “1/2 a count”), same as E8.

**Parameters:** `include` — array of 3–5 duration keys; pool for questions; always 3 buttons per question. Same normalisation as E7.

**Example:**

```json
{
  "include": ["minim", "crotchet", "quaver", "semiquaver"]
}
```

## E10 — sum counts

**Question:** `min`–`max` notes on the treble G line (default 1–5) with duration shapes from the unit `include` pool; the same duration may appear more than once.

**Instruction:** Default “How many counts are these notes together?”.

**Answer:** Pick one of three text buttons with the total count (e.g. “1 1/2 counts”, “4 counts”). Wrong options are chosen at random from a window of seven neighbouring **valid** totals on the allowed scale (1/4–8 counts with the fraction rules below; anchored to the low or high end when the correct answer is near that end).

**Generation:** Random note count in range; first notes picked freely; last note chosen so the total obeys the rules below; then note order is shuffled before rendering.

**Total rules:** Max 8 counts. Totals above 2 counts exclude 1/4 endings (e.g. no 2 1/4). Totals above 4 counts must be whole numbers (no 4 1/2, etc.).

**Parameters:** `include` — array of 3–5 duration keys, same as E7–E9; `min`, `max` — note count range (1–5, defaults 1 and 5).

**Example:**

```json
{
  "include": ["minim", "crotchet", "quaver"],
  "min": 2,
  "max": 4
}
```

Single-note questions:

```json
{
  "include": ["semibreve", "minim", "crotchet"],
  "min": 1,
  "max": 1
}
```

---

## Adding exercises to a unit

Each unit exercise row has: exercise type, number of questions, and a parameters JSON object. Use only the keys listed for that type — unused keys are ignored but add noise when editing units.

| Type | Parameters JSON keys |
|------|----------------------|
| E1–E4 | `lowest`, `highest`, `sharp`, `flat` |
| E5 | `lowest`, `highest`, `sharp`, `flat`, `notes` |
| E6 | `lowest`, `highest`, `sharp`, `flat`, `target` |
| E7–E9 | `include` |
| E10 | `include`, `min`, `max` |

Note naming system (Anglo-American, German, solfège, etc.) comes from the user’s settings panel, not from unit parameters.

## Score notation

Treble score layout and duration shapes (L1–L5) are described in [`score.md`](score.md).

## Editable text

Instruction and heading text per exercise type are edited under Content in the admin menu. E7 duration button labels are under Score note settings.

## Adding a new exercise type to this doc

1. Add the type to [`unit.json`](../definitions/unit.json) select values and extend parameters help if needed.
2. Read the panel `ensure_exercise` logic and template — what is shown and how the user answers.
3. Read the definition JSON for default instruction text and any `{{placeholders}}`.
4. Append a new `## En — …` block with **Question**, **Instruction**, **Answer**, **Parameters**, and an **Example** JSON (only keys that type reads).
5. Note any extra settings panels wired in [`config.json`](../config.json).