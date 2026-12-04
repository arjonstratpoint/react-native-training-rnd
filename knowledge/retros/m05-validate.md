# Retro — M05 validate

## Backlog

- **Reference docx still missing.** `docs/reference/module-6-express-basics.docx` remains the stated
  primary format source but is absent from the repo (no `docs/reference/`). The M05 guide follows
  the prescribed section order and the M01–M04 precedent. Carried over from `m01-validate.md`
  through `m04-validate.md`.
- **Checklist filename drift.** `tasks.md` names the teaching artifact `module_05.md` while the
  artifact rule mandates `module-5-dev-workflow-professional-structure.md`. The item was left
  word-for-word intact, ticked at VALIDATE (as in M03/M04), and its evidence note records the
  mandated path. Reconcile the baseline wording in the next planner pass.
- **Learner-executed acceptance stays open.** The Setup/Build/Verify items and the brief's three
  Definition-of-done checks describe work in the separate `PersonalProfileApp`. They remain unticked
  in this repo, which holds the instructional artifacts only (M02 precedent).
- **External docs drift.** All 15 unique URLs in the M05 guide returned 200 in this run. The
  upstream AsyncStorage README still shows the `createAsyncStorage` factory while the course pins
  the SDK 58 default-export API; M04 notes the difference and M05 keeps the same API. Re-run the
  URL check every cohort.
- **Evidence file is written after the format check.** Walkthrough 7 runs `prettier --check .` and
  then creates `docs/evidence/m05-checkpoint.md`. A later formatting pass could reformat that
  Markdown. The guide already tells the learner to run `prettier --write .`; a future revision could
  move the evidence write before the final check or add a second `format:check`.
- **Graph freshness.** The blast-radius query touched the expected M05 document nodes and no code
  symbols; `graphify-out/graph.json` is rebuilt from an earlier commit, so re-run the graph after
  the next committed change.

## Fixed during VALIDATE

- **Inherited `.gitkeep` blocked `rmdir`.** M04 creates `src/storage/.gitkeep`; Walkthrough 4 now
  removes it alongside `.DS_Store` before removing the directory. Captured in
  `knowledge/patterns/m05-module-guide-constraints.md`.
- **ESLint flat-config ignores were scoped to one config object.** The guide now uses
  `globalIgnores([...])` from `eslint/config`, matching Expo's current flat-config example, so
  `eslint .` does not traverse generated `android/`, `ios/`, `dist/` or `.expo/` output.
- **A single-quoted console URL produced a false 404.** The GitHub API URL in the DevTools snippet is
  now double-quoted, so the VALIDATE extractor captures the URL without the quote.
