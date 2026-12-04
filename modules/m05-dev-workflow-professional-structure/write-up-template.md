# M05 Write-Up — Dev Workflow and Professional Structure

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

The M04 profile app, moved into a professional folder layout and given one storage boundary that
every screen goes through. The screens are unchanged in behaviour; the structure, the persistence
path and the quality gates are what this module added.

Worked-example links from this repo:

- Teaching guide: [`module-5-dev-workflow-professional-structure.md`](module-5-dev-workflow-professional-structure.md)
- Stage brief: [`brief.md`](brief.md) · checklist of record: [`tasks.md`](tasks.md)
- Architecture decisions: [`React Native Bare Workflow Curriculum — Solution Design.md`](../../docs/arch-docs/React%20Native%20Bare%20Workflow%20Curriculum%20—%20Solution%20Design.md)

In the learner's `PersonalProfileApp` the result is:

```text
PersonalProfileApp/
  assets/                      # stays at the project root: Expo/Metro require() target
  src/
    components/
      AppIcon.tsx              # the one place react-native-vector-icons is rendered
      LabeledValueRow.tsx      # reusable label/value row (Profile facts)
      SettingsRow.tsx          # reusable icon + label/value row (Settings)
    navigation/
      AppNavigator.tsx         # stack + tabs, unchanged from M04
      types.ts                 # typed param lists, unchanged from M04
    screens/
      ProfileScreen.tsx        # imports profileService, never AsyncStorage
      EditProfileScreen.tsx    # imports validators from utils, service from services
      SettingsScreen.tsx       # uses SettingsRow, imports profileService
    services/
      storage.ts               # the only file that imports AsyncStorage
      profileService.ts        # Profile key, parser and load/save/clear
    theme/
      ThemeContext.tsx         # unchanged from M04
      tokens.ts                # unchanged from M04
    types/
      profile.ts               # unchanged from M04
    utils/
      validation.ts            # name/email/phone validators, pure functions
```

`src/storage/` is gone: `git mv src/storage/profileStorage.ts src/services/profileService.ts` kept
the file's history, then the service was rewritten to delegate to `storage.ts`. The root `App.tsx`,
`global.css`, NativeWind config and `eas.json` are unchanged. The checkpoint evidence lives in the
learner app at `PersonalProfileApp/docs/evidence/m05-checkpoint.md` (the guide's Walkthrough 7
creates it), which is outside this repo and is therefore named as a path rather than linked.

## Why it's built this way (key decisions)

- **The storage interface is deliberately small and generic.** `src/services/storage.ts` exports
  four things:

  ```ts
  export function storageKey(name: string, version = 1): string;
  export function readJson<T>(
    key: string,
    fallback: T,
    parse: (value: unknown) => T,
  ): Promise<T>;
  export function writeJson<T>(key: string, value: T): Promise<void>;
  export function removeKey(key: string): Promise<void>;
  ```

  The caller supplies the fallback and the parser, so a missing key, invalid JSON or a shape that no
  longer matches all end in the fallback instead of a screen crash. `storageKey('m04:profile', 1)`
  keeps the version in one place. I kept the interface this narrow because every extra generic
  storage method is a method the next domain has to learn; the Profile-specific shape belongs in
  `profileService.ts`, not here. `storage.ts` is the only file that imports AsyncStorage, which is
  the boundary the checkpoint checks with grep.

- **The domain service owns the Profile contract.** `src/services/profileService.ts` defines
  `PROFILE_KEY`, `parseProfile`, `loadProfile`, `saveProfile` and `clearProfile`. The key stayed
  `m04:profile:v1` on purpose: changing it would be a data migration, not a restructure, and the
  module's goal is to move code without losing the profile a learner already saved. `parseProfile`
  coerces each field to a string and ignores unknown fields, so an old or partial value still
  produces a valid `Profile`.

- **The folder contract is five folders plus the three M04 already had.** `components`,
  `navigation`, `services`, `utils` and the root `assets/` are the brief's five. `screens`, `theme`
  and `types` stay where M04 put them because they are already coherent. I did not move `assets/`
  under `src/` because Expo/Metro resolves `require('../../assets/icon-prod.png')` from the project
  root; moving it would break the Profile image and the M03 icon proof for no structural gain. Next
  time I would add a `src/features/` folder only when a feature grows enough to own screens,
  services and components together; with three screens, the flat `screens`/`services` split is
  easier to navigate.

- **Expo stays, because the build path is already Expo.** The app uses the development client and
  EAS per D-002. Dropping Expo later is possible — generate the native projects with
  `npx expo prebuild`, replace the `expo-*` packages, move config into native files and replace EAS
  with your own CI — but it is a platform migration, not a refactor. Adding another Expo package is
  the cheaper direction today: `npx expo install`, rebuild the dev client, run `npx expo-doctor` and
  `npx expo install --check`. I wrote both directions into the guide's Concept section so the
  choice stays visible instead of becoming accidental lock-in.

## How to build it (teach it to the next trainee)

This is the worked example for wrapping AsyncStorage behind a clean service, in the order I would
do it again.

1. **Lock the baseline before moving anything.** Branch, run `npx tsc --noEmit`,
   `npx expo-doctor` and `npx expo install --check`, and confirm the M04 app still works on both
   platforms. Without a baseline you cannot tell a restructure break from a pre-existing failure.
2. **Prove the native boundary early.** Use an already-linked native resource — the M02
   `Ionicons.ttf` — in a real component (`AppIcon`), then open the app in Expo Go and in the
   development build. Confirm the M02 registration survived the M03/M04 prebuild first; if
   `UIAppFonts` is missing, re-register the font and rebuild before comparing. Expo Go loads the JavaScript but renders the icon as a blank or missing glyph
   because its binary does not contain `Ionicons.ttf`; the development build renders the icon. That
   single comparison explains why this course uses development builds and why a native change needs
   `npx expo run:*`.
3. **Move the file with Git, then rewrite it.** `git mv src/storage/profileStorage.ts
   src/services/profileService.ts` preserves blame and history. Update the three screen imports in
   the same pass; run `npx tsc --noEmit` to catch a stale `../storage/` path immediately.
4. **Extract pure helpers first.** Move `nameError`, `emailError` and `phoneError` to
   `src/utils/validation.ts` unchanged. They have no React or storage dependency, which makes them
   the easiest thing to move and the clearest proof that `utils/` is for pure functions.
5. **Extract presentational components next.** `LabeledValueRow` takes `label` and `value`;
   `SettingsRow` takes an icon, label and value and composes `AppIcon`. Neither knows about
   navigation or storage. Keep the accessibility labels with the component, not the screen, so the
   reusable row stays reusable.
6. **Write the generic storage service.** `readJson` wraps `getItem` and `JSON.parse` in one
   `try/catch` and returns the caller's fallback on any failure. `writeJson` serialises and
   `removeKey` removes. Do not put Profile fields in this file.
7. **Write the domain service on top.** `profileService.ts` owns the key, the parser and the three
   Profile operations. After this step the screens should import only `profileService`; run the two
   greps from the guide and confirm only `storage.ts` mentions AsyncStorage.
8. **Tighten the tools last.** Once the structure is stable, turn on `strict`,
   `noUncheckedIndexedAccess`, `noImplicitOverride` and `noFallthroughCasesInSwitch`; add Expo's
   flat ESLint config and a Prettier config with `singleQuote`, `trailingComma: "all"` and
   `printWidth: 100`. Format first, then run `tsc`, `eslint` and `prettier --check` in that order.
   Fixing types after formatting keeps the diffs readable.
9. **Re-run both platforms and write the evidence.** `npx expo run:ios` and `npx expo run:android`
   rebuild the native side against the moved code. Record the command results, the grep result and
   the six platform checks in `docs/evidence/m05-checkpoint.md`. The evidence file is the artifact
   the next trainee and the reviewer read first.

## Concepts worth explaining

**Fast Refresh versus a native rebuild.** Fast Refresh is Metro replacing a changed JavaScript
module in the running app; it is why a text change appears in under a second without losing the
screen's state. It cannot change the binary. A new native package, a newly registered font, a config
plugin or an edit to `ios/`/`android/` has to exist on the device before JavaScript runs, so it needs
`npx expo run:ios` or `npx expo run:android` (or a new EAS development build). The test I use is:
if the change has to be present before JavaScript executes, rebuild; otherwise let Fast Refresh do
it. The `Ionicons` → `MaterialIcons` experiment makes the boundary visible in one save: the JS
updates, but the glyph stays blank until the font is registered and the app is rebuilt.

**Why Expo Go stopped being a valid target once the linked icon was used.** Expo Go is a fixed
binary with a fixed set of native modules. AsyncStorage and safe-area-context happen to be in that
set, which is why the app can load in Expo Go at first and lull you into thinking the loop is fine.
The hand-registered `Ionicons.ttf` from M02 is not in Expo Go's binary, so the moment a screen
renders `AppIcon`, the JavaScript still runs but the glyph is blank or missing; a `getImageSource`
call would throw because the `RNVectorIcons` native module is absent too. A development build
contains the native code and resources the project declares, so it renders the icon. That is the
concrete reason this course uses development builds from M02 onward (D-002), not a preference for
heavier tooling.

## What tripped me up

- **Expo Go loaded the app before the restructure.** The current M04 screens do not use the linked
  vector-icon font, so Expo Go had nothing to fail on. That is the real trap: Expo Go works until it
  does not. Adding `AppIcon` in Walkthrough 2 made the mismatch observable instead of theoretical.
- **The M02 font registration did not survive the native rebuild.** M03 renamed the app and M04
  regenerated `ios/` and `android/`, so `UIAppFonts` and the Gradle font block were gone; the first
  `AppIcon` rendered a crossed box even in the development build. I re-registered `Ionicons.ttf`,
  moved the iOS entry into `ios.infoPlist` in `app.config.js` so prebuild keeps it, and rebuilt both
  platforms. A crossed box is a missing native resource, not a JavaScript problem.
- **`j` said no compatible apps were connected.** I had restarted Metro after the app was already
  running, so the inspector targets were gone even though Hermes was enabled. Reloading the app from
  the dev menu re-registered it; `curl http://127.0.0.1:8081/json/list` showed the device before `j`
  worked.
- **A stale `../storage/profileStorage` import survived the move.** `git mv` updated the file, not
  its importers. `npx tsc --noEmit` caught it immediately; the grep in Walkthrough 4 is there so a
  learner who skips the type check still finds it.
- **`noUncheckedIndexedAccess` made record lookups possibly `undefined`.** The form's
  `Record<string, string | null>` error map and the parsed profile record both needed a guard or a
  fallback before use. I fixed the accesses rather than turning the flag off; the parser already
  coerces each field with `asString`, so the runtime behaviour did not change.
- **Prettier churned the long JSX strings.** After the restructure the first `prettier --check .`
  failed on reflowed `className` strings. Running `prettier --write .` once fixed it; the content
  did not change.
- **The ESLint flat config is not the old `.eslintrc`.** `eslint-config-expo/flat` and
  `defineConfig` from `eslint/config` are the current shape. The old `.eslintrc.json` tutorials are
  a distraction on SDK 58; I ignored them.
- **The storage key is intentionally old.** `PROFILE_KEY` is still `m04:profile:v1`. Renaming it to
  `m05:profile:v1` would have silently dropped the profile a learner saved in M04. That is a data
  migration, and it is out of scope for a restructure; I left the key and wrote down why.

## Checkpoint evidence

- **TypeScript:** `npx tsc --noEmit` exits 0 after the move, with `strict`,
  `noUncheckedIndexedAccess`, `noImplicitOverride` and `noFallthroughCasesInSwitch` on.
- **Lint:** `npx eslint .` exits 0 with Expo's flat config and the `no-console` warning rule.
- **Formatting:** `npx prettier --check .` exits 0 after one `npx prettier --write .` pass.
- **Dependency health:** `npx expo-doctor` and `npx expo install --check` both pass; no version
  mismatches were introduced by the restructure.
- **Storage boundary:** `grep -rn "async-storage" src` prints only
  `src/services/storage.ts`; `grep -rn "AsyncStorage" src/screens src/components src/navigation
  src/utils` prints nothing.
- **Both platforms after the move:** Profile → Edit Profile → Save → Profile works on an iOS
  simulator and an Android emulator; Profile ↔ Settings tabs work; a saved profile survives a
  force-quit and relaunch; the theme toggle changes the screens and the native bars; the Settings
  version-row icon renders in the development build.
- **Recorded artifact:** `PersonalProfileApp/docs/evidence/m05-checkpoint.md` (created by the
  guide's Walkthrough 7) holds the command table and the per-platform matrix with real results.

## What I'd do differently

If I started this module over, I would add the `AppIcon` component and the Expo Go comparison on
Day 1, before touching the folder layout, because it makes the development-build decision concrete
for the rest of the week. I would also write the two grep checks into the guide earlier — they are
the fastest way to know whether a refactor actually moved the boundary or only moved the file. I
would keep the storage key change out of the refactor and, if the cohort needs it, do it as a
separate migration with a read-old-key/write-new-key step and a test for the old value. Finally, I
would run `npx prettier --write .` before the first `tsc` run so formatting noise never hides a real
type error in the diff.

I did the optional take-home comparison against `react-native init`. It confirmed the trade this
module describes: the hand-built project gives you the native folders and build scripts directly,
while Expo generates and maintains them for you but adds an SDK upgrade cadence and a config-plugin
layer. Copying `src/` across unchanged worked, which is the useful proof: the application code was
already portable; the tooling was the part that differed.
