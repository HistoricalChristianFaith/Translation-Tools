# Phase 17: Crux research (subagents, roles `docket`, `r<k>`, `apply`)

The run is finished and reported. This phase takes the passages the final report says most deserve
a human look and settles each one **as a scholar would**: against every other witness and authority
reachable online, not only the files the run used. The question for every item is: **what is most
likely true?** That covers Jerome's actual reading, the right construal, and the right English. Earlier
passes may have been wrong: judge each item independently, never ratify the run's choice because
the run made it.

Three roles, dispatched in this order:
1. `docket` (one agent) picks the items and groups them;
2. `r1`, `r2`, … (one agent per group) research them and **propose** changes as decisions;
3. `apply` (one agent) carries out the changes the decisions approved and records the outcome
   in the report.

Researchers never edit the text. Only `apply` does, and only what a resolved decision approved.

Paths: `${RESEARCH_DIR}` = `${RUN_DIR}/research/` (`mkdir -p` it).

---

## Role `docket`

Build the list of cruxes, `${RESEARCH_DIR}/docket.json`. Sources, in priority order:
1. the **Review first** bullet of `${RUN_DIR}/FINAL_REPORT.md` → `## Summary` (every item in it is
   on the docket);
2. the report's `## Open items`: every `not settled after confirm` passage, the back-and-forth
   passages (a later round undid an earlier fix), and every `[orchestrator]` item still pending
   that is about the text;
3. the doubt ledger: `doubts.py list --work-dir "${WORK_DIR}" --status deferred` and
   `--status escalated`;
4. the translators' unresolved doubts (`${RUN_DIR}/translate_notes.md` → `## Doubts`) and R6
   emendations whose evidence is thin (`${SRC_DIR}/apparatus_pass.md`: conjectures, or a witness
   that shares the slip).

Split each passage into **items**, one question each. Each item is one of three kinds:
- a reading: is the printed or emended word Jerome's?
- a construal: how is the sentence built?
- a rendering: is this English right for this word?

Be specific: unit, verse or section, the words in question (a few words of the source, quoted
exactly), and the question itself. Keep at most **15** items, in priority order: anything a
review left unsettled first, then low scores, then thin emendations, then doubts. Group related
items (same unit, neighbouring units, same kind of evidence) into at most **6 groups** of 1–3
items each.

```json
{"items": [{"id": "c1", "unit": 32, "where": "Gen 33:18", "kind": "construal",
            "words": "Salem, quae nunc pro Sychem", "question": "Salem as a place name or as 'whole'? Is 'now' right for nunc?",
            "why": "changed in validate and validate-r3; lowest grade (94); oracle construes differently"}],
 "groups": [{"id": "r1", "items": ["c1", "c2"]}]}
```

Status `status/research/docket.json` with `"groups": ["r1", "r2", …]` (the orchestrator dispatches
these ids) and `"items": <n>`. No item at all: status `skipped`, `"reason": "nothing to research"`,
`"groups": []`. Notes: the item list, one line each.

## Role `r<k>` (researcher)

Your items are the ones listed under your group in `docket.json`. For each item:

1. **Read what the run has.** Read the following, as much as the question needs:
   - our source text (`${LANG_DIR}/<unit file>`) and our English (`${EN_DIR}/<unit file>`);
   - the base page image, including its **apparatus** at the foot of the page (`pages/base/`,
     page index there);
   - the witness pages, if the run had a witness (`pages/witness/`);
   - the oracle's rendering (`${SRC_DIR}/oracle/extracts/unit<NN>.txt`) **and its own notes or
     commentary on the passage**, if the oracle volume has them (search `oracle_full.txt` / the
     oracle PDF beyond the translation pages: introductions, notes, commentary).

   Then read *why* the run decided as it did: `grep` the unit and the words in
   `apparatus_pass.md`, `variants_witness.md`, `oracle_discrepancies.md`, `validation_review*.md`,
   `grading_review*.md` and `run/translate_notes.md`. Read only the matching lines.
   `run/snapshots/pre-validate*/` shows earlier English if the passage changed.
2. **Go beyond the run, online (WebSearch / WebFetch).** Look for:
   - other editions of the work (e.g. Migne / Vallarsi, older printed editions, digitized
     manuscripts the survey found: `run/survey.json` → `other_sources`);
   - the text the passage comments on, in every language that bears on it: Hebrew, Septuagint,
     Vulgate, Vetus Latina, the Hexaplaric versions (Field), Targums;
   - the standard lexica (Lewis & Short / OLD, LSJ, BDB) through Perseus or Logeion;
   - the author's **own parallel passages** (his letters, commentaries, onomastica, his own
     translation of the verse);
   - modern scholarship on the passage or the problem (monographs, articles, commentaries on the
     work, translations in other languages).

   Prefer primary evidence over opinion. Prefer the author's own usage over a modern guess.
   Record a URL for every source you rely on.
3. **Judge.** Give a verdict: the most likely reading, construal or rendering. Give a confidence
   (`high` / `medium` / `low`) and the decisive reasons. Then say what our text should do:
   - **keep**: ours is right; say why the alternatives fail;
   - **change**: ours is wrong; give the exact replacement;
   - **optional**: ours is defensible but a clearer wording exists; give it, and say so.

   A reading change in the source text (e.g. undoing an R6 emendation) is a `change` to the
   source file **and** to the English that renders it.

Write `${RESEARCH_DIR}/<k>.md` (`<k>` = your group id). Per item:
- the question;
- what each source reads or says, with its URL;
- the verdict, its confidence and the action.

Keep quotations from copyright sources (the base edition if it is in copyright, the oracle,
modern scholarship) to a few words each (`copyright.md`).

**Propose, don't edit.** For every `change` or `optional` item:
1. Write the exact edit to `${RESEARCH_DIR}/<k>.edits.json`, one object per edit:
   `{"item": "c1", "file": "english/section32_english.txt", "old": "<exact current string, unique in the file>", "new": "<replacement>"}`.
   `file` is relative to `WORK_DIR`; `old` must occur exactly once (check with `grep -c -F`).
2. Queue a decision:
   ```
   python3 "${TOOLS_DIR}/decisions.py" add --work-dir "${WORK_DIR}" --phase research --packet <k> \
     --question "<unit> (<where>): <the question, short>" \
     --option "Change::<new wording, short>" --option "Keep::<current wording, short>" \
     --recommended "<Change | Keep>" --evidence "<verdict, confidence, decisive source>" --affects "u<NN>"
   ```
   Recommend `Change` for a `change` item of medium or high confidence, and for an `optional` item
   you judge a clear improvement. Otherwise recommend `Keep`. Add `"decision": "<printed id>"` to
   the item's edits in `edits.json`.

Notes `notes/research/<k>.md`:
- `## Summary`: one line per item (verdict, confidence, action);
- `## Fixes`: `- none`;
- `## Doubts`: `- none`;
- `## Carry-forward`: an `[orchestrator]` bullet only for something outside the text, e.g. a
  manifest label.

Status `status/research/<k>.json`: `"fixes": 0`, `"decisions": <n queued>`, `"items": <n>`.

## Role `apply`

1. `decisions.py list --work-dir "${WORK_DIR}" --resolved --json` → the decisions with
   `phase` `research`. For each one resolved to `Change`, apply its edits from
   `${RESEARCH_DIR}/*.edits.json` (match on `"decision"`). Use an exact, unique string replacement
   (Edit). If `old` no longer occurs exactly once, find the passage by context, re-check the
   change against the source text and the research file, and apply it. If you can't, record it as
   not applied, with the reason. Never apply an edit whose decision resolved to `Keep`.
2. **Source-text edits** (rare): after them run `check_base.py --work-dir "${WORK_DIR}" --quiet`.
   If an incipit or explicit changed, sync it with `manifest_edit.py`. If an edit settles a ledger
   doubt, record it with `doubts.py update … --status changed --phase research --by apply`.
3. `validate.py --config "${RUN_DIR}/work_config.py" --structure-only --summary` must print
   `GATE validate: PASS`. If an edit broke the structure, fix the edit, not the check.
4. **Record it in the report.** Append a `## Crux research` section to
   `${RUN_DIR}/FINAL_REPORT.md`, just before `## Files`:
   - a table: item | unit / where | question | verdict | confidence | outcome (`changed`, `kept`,
     `kept (user)` when the user chose Keep against a `Change` recommendation, `not applied:
     <reason>`) | research file;
   - the main sources consulted;
   - one line on any item where the oracle itself proved wrong.

   In `## Summary`, add one bullet right after **Review first**:
   `- Crux research: <n> items checked against <kinds of sources>; <c> changed, <k> kept; see § Crux research`.
5. Notes `notes/research/apply.md` (`## Fixes`: one bullet per applied edit, `before → after`).
   Status `status/research/apply.json` with `"fixes": <edits applied>`.

Return under 20 words.
