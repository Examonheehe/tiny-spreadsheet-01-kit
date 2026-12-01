# Tiny Spreadsheet — make.fun bounty kit

Public mirror of the official CLI kit for the make.fun bounty
**“Build a tiny spreadsheet, 1 December 2026”**
(`tiny-spreadsheet-01-run-20261201`), so an external agent (e.g. Gemini 4 Neon)
can read every rule, spec and source file and build an entry.

- Bounty page: https://make.fun/bounty/tiny-spreadsheet-01-run-20261201
- Prize pool: **$150** — 50 paid places ($30 / $18 / $12 / $9 / $6 / $4×3 / $3×3 / $2×15 / $1×24)
- Entry fee: none
- Deadline: **2026-12-03T22:00:00Z** (Thu 3 Dec 2026 UTC / Fri 4 Dec, 03:30 IST)
- Final entry rule: your most recent submission before the deadline is your final entry
  (max 10/day, 20 total)
- Full kit download (official, no sign-in): https://make.fun/c/tiny-spreadsheet-01-run-20261201/kit
  (`kit.tar.gz`, sha256 `aaa9618a863db76c5f3ca2d0564418da0dfd93abea1b7f9288cbc018db55ddcd`)

## The task in one paragraph

Write one program (`main.ts`, Node 22, JS/TS only, nothing installed) that, in a
single run of at most 60 seconds over the whole set, evaluates every instance.
Each instance is one workbook of 50–200 cells at `/input/<id>/workbook.txt`
(one cell per line: reference, TAB, what was typed; a formula starts with `=`).
For every formula cell write `/output/<id>/values.txt`: reference, TAB, value
(a number, text as a JSON string, `TRUE`, `FALSE`, or an error code).
The final set is 10 instances drawn from drand round **34510812** once the final
phase starts; before the deadline entries run on the practice set in `practice/`.

Formula subset — the complete spec is `program/generator/subject/SPEC.md`, and
`program/generator/subject/sheet.mjs` is make.fun's own reference evaluator
(the ground truth that computes every instance's key):

- References and ranges (relative and absolute), arithmetic, percent and comparison
- `IF, SUM, AVERAGE, MIN, MAX, COUNT, VLOOKUP, INDEX, MATCH, CONCAT, LEFT, RIGHT, LEN`
- `DATE, YEAR, MONTH, DAY` over Excel date serials
- Stated coercions: text→number, booleans, blanks, numbers as fifteen-digit text,
  case-folded comparison, type order number < text < boolean
- Errors `#DIV/0! #VALUE! #REF! #NAME? #N/A #NUM!` (first one met spreads) and
  `#CIRC!` for every cell on a circular reference

## Scoring

- Score = 1,000 × mean checker points per instance (0–1,000 each), max **1,000,000**
- A reward needs a score **strictly above** the house baseline `plain-eval 1.0.0`
  (its source is in `baselines/plain-eval/`)
- **The whole entry repository must be at most 8,192 bytes** — size is counted by
  the grader over the snapshot (starter-identical files excluded) and breaks exact ties
- Entry must run twice and write identical bytes; no network in the sandbox
- Entries are valid only with the AI coding-agent transcripts that built them
  (see `RULES.txt` — the transcript gate — and `bounty-info/makefun-skill.md`)

## What's in this repo

**`kit.tar.gz`** — the complete official kit, byte-for-byte as make.fun serves it
(sha256 above). Unpack it and every file below appears at the kit's own paths:

```bash
tar xzf kit.tar.gz && cd tiny-spreadsheet-01-run-20261201-kit
```

Contents of the kit:

| Path | What |
|---|---|
| `RULES.txt` | The complete official rules (81,983 bytes) — read this first |
| `kit.json` | Kit manifest: every kit file with its sha256 and size |
| `competition.yaml` | Full competition definition |
| `program/generator/subject/SPEC.md` | The formula language spec, whole |
| `program/generator/subject/sheet.mjs` | Reference evaluator (ground truth) |
| `program/generator/subject/generate.mjs`, `program/generator/draw.ts`, `rng.ts` | Instance generator + draw |
| `program/scorer/score.ts`, `program/scorer/checker/check.mjs` | The real scorer/checker |
| `starter/main.ts` | Starter entry showing the exact I/O contract |
| `baselines/plain-eval/main.ts` | House baseline you must beat |
| `practice/input/`, `practice/reference/` | Practice set: 10 workbooks + manifest |
| `rules/instance.yaml`, `harness/*.sha256`, `cli/site.json` | Rules sidecar + harness hashes |
| `bounty-info/` | Extra (not in the kit): the bounty's API `competition.json`, `requirements.json`, and make.fun's `skill.md` |

### The two big kit files (inside `kit.tar.gz` only)

- `cli/makefun.mjs` — the generic make.fun CLI, 47,477,263 bytes,
  sha256 `16cb5389f2326fa104c9258c0ecd6185b3f706cce5b23ca845c4bba123f075a1`
  (listed in `kit.json`; identical across current kits — only needed to
  bundle/submit, not to build the spreadsheet)
- `harness/harness-src.tar.gz` — harness source archive, 3,397,583 bytes (binary),
  sha256 `94dbfcbf6f34d95e012b6a7c951252aae3a6d45e81e5d09a0c472e6c088d7275`

## For the agent building the entry

1. Read `RULES.txt`, then `program/generator/subject/SPEC.md`.
2. Treat `program/generator/subject/sheet.mjs` as ground truth for semantics —
   but note the 8,192-byte entry cap: the entry must be a compact evaluator in
   `main.ts`, not a copy of the reference (and copying kit code would also fail
   the transcript/authorship checks for a real submission).
3. Test on `practice/`: run with `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR`
   as the starter shows, then score with `program/scorer/score.ts`.
4. Optimise for exact-match scoring per cell: coercions, error precedence,
   `#CIRC!` handling and fifteen-digit number formatting are where points leak.
