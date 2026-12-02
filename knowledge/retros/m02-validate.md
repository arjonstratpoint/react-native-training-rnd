# Retro — M02 validate

## Backlog

- **Reference docx still missing.** `docs/reference/module-6-express-basics.docx` is the stated
  primary format source for every module guide but is absent from the repo (no `docs/reference/`).
  The M02 guide follows the prescribed section order and the M01 precedent instead. Add the docx so
  future guides can be checked section-for-section. Carried over from `m01-validate.md`.
- **External docs drift.** The AsyncStorage docs URL used during authoring
  (`https://react-native-async-storage.github.io/async-storage/`) returned HTTP 404. Replaced with
  the maintained repository (`https://github.com/react-native-async-storage/async-storage`). Run the
  URL check for every module guide before VALIDATE, not only when a link looks suspicious.
- **Learner-executed acceptance stays open.** The M02 checklist's Setup/Build/Verify items and the
  `module_02.md` authoring item are intentionally unticked: this repo holds the instructional
  artifacts, not a built `PersonalProfileApp`, and the authoring item is gated on the learner's build
  passing VALIDATE. They remain evidence for the next cohort's run, not for this APPLY.

## VALIDATE — 2026-12-02

- **D-004 applied.** The trainer-approved 7-column audit row is now stated in the guide (Walkthrough 6),
  the write-up checkpoint and the brief's Lab step 4. No learner-facing file asks the question.
- **Checklist item 2 substituted, not silently reworded.** "Ask your trainer for the filled-in example
  row…" became "Match your lock-in-audit rows to the trainer-approved 7-column example row (D-004)…"
  with `[x]` and a D-004 evidence note. Position, count and section order are unchanged; the
  substitution is required by the decision gate (see `knowledge/patterns/m02-audit-seams-and-checklist-items.md`).
- **Exit seam made real.** Walkthrough 5 now creates `src/storage/profileStorage.js` and the entry
  component imports it, matching the audit's exit plan and the worked write-up. Exercise 4 now
  corrupts `profile:displayName` by key instead of the removed `STORAGE_KEY` constant.
- **Reference docx still missing** — see Backlog above; structure was checked against the mandated
  order and the M01/M03/M04 precedent.
