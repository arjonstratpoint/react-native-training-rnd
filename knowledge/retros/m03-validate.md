# Retro — M03 validate

## Backlog

- **Cross-module workflow conflict.** The M02 guide and the solution design describe committed
  native folders, while D-002 and the M01 guide use the managed workflow (native folders generated
  on demand). M03 was aligned to D-002 in this pass; reconcile M02 and the arch doc in a future
  planner pass so learners do not get opposite instructions in consecutive modules.
- **M02 stale Xcode pin.** The M02 guide still says `Xcode 26.4 or newer`; update it to D-001's
  `Xcode 26.6` when M02 is next revised (outside this M03 pass).
- **Checklist prompt reworded.** The "Concepts worth explaining" item in `tasks.md` asked why native
  folders "still need to be committed," which D-002 makes false. It was reworded to ask why EAS can
  generate the folders from the config when it builds. Headings, item counts (22; 14 open / 8
  ticked) and every other item are unchanged. Reconcile the baseline wording in the next planner
  pass if the checklist must remain byte-identical.

- **Reference docx still missing.** `docs/reference/module-6-express-basics.docx` remains the stated
  primary format source but is absent from the repo (no `docs/reference/`). The M03 guide follows
  the prescribed section order and the M01/M02 precedent. Carried over from `m01-validate.md` and
  `m02-validate.md`.
- **Checklist filename drift.** `tasks.md` names the teaching artifact `module_03.md`; the artifact
  rule mandates `module-3-ios-android-project-internals.md`. The item was left word-for-word intact
  and its evidence note records the mandated path. Reconcile the baseline in the next planner pass
  if the checklist wording should change.
- **Authoring item gate.** The "Author `module_03.md`" item was left unticked in APPLY because its
  text gates on VALIDATE passing; it was ticked during VALIDATE once the artifact checks passed.
  Later stages should decide whether APPLY or VALIDATE owns that tick.
- **External URLs now present and checked.** An earlier pass noted the guide named the Expo, EAS and
  Android docs without links. This pass added eight canonical URLs and verified all eight return
  HTTP 200 on 2026-12-03; no action remains.
