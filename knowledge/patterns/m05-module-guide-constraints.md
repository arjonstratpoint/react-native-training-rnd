# Pattern — M05 module guide constraints

Discovered during M05 VALIDATE. Reuse when a module restructures an app built in earlier modules.

## Inherited `.gitkeep` files break `rmdir`

An earlier module may create a placeholder such as `touch src/storage/.gitkeep`. A later module that
moves the only real file out and removes the directory must delete the placeholder too:

```bash
rm -f src/storage/.DS_Store src/storage/.gitkeep
rmdir src/storage
```

Check the upstream setup commands for hidden files before teaching an `rmdir`; `bash -n` will not
catch the runtime failure. M04 creates `.gitkeep` files in `src/storage`, `src/navigation`,
`src/screens`, `src/types` and `docs/evidence`; M05 removes `src/storage` entirely.

## ESLint flat config needs `globalIgnores`

An `ignores` key inside a config object that also sets `rules` is not a global ignore. Use
`globalIgnores` from `eslint/config`, placed before the Expo config:

```js
const { defineConfig, globalIgnores } = require('eslint/config');
const expoConfig = require('eslint-config-expo/flat');

module.exports = defineConfig([
  globalIgnores(['dist/*', '.expo/*', 'android/*', 'ios/*']),
  expoConfig,
  { rules: { 'no-console': ['warn', { allow: ['warn', 'error'] }] } },
]);
```

Otherwise `eslint .` can still traverse generated native output that the guide says is ignored.

## `react-native-vector-icons` has no bundled types

`react-native-vector-icons@10.3.0` ships JavaScript only, so `strict: true` reports `TS7016` for
`import Ionicons from 'react-native-vector-icons/Ionicons'`. Install the community declarations
(`npm install --save-dev @types/react-native-vector-icons`) before the first import. The 6.x types
are older than the 10.x runtime, but they declare every icon set and type `name` as `string`, which
is enough for `React.ComponentProps<typeof Ionicons>['name']`; `skipLibCheck` in Expo's base config
keeps the rest quiet.

## Regenerated native project drops M02's hand-linked font

M02 registers `Ionicons.ttf` by editing `ios/*/Info.plist` (`UIAppFonts`) and
`android/app/build.gradle` (`fonts.gradle`). M03 then changes the app name and bundle ID in
`app.config.js`, and M04's development-client build regenerates `ios/` and `android/` (both are
gitignored). The hand edits are gone, but nothing renders an icon until M05 Walkthrough 2, so the
first crossed box looks like an M05 bug. Have the learner verify before importing the icon:

```bash
for f in ios/*/Info.plist; do /usr/libexec/PlistBuddy -c "Print :UIAppFonts" "$f"; done
grep -c "react-native-vector-icons/fonts.gradle" android/app/build.gradle
```

Then re-register and rebuild both platforms. A font is a native resource, so Fast Refresh cannot fix
it. Prefer `ios.infoPlist.UIAppFonts` in `app.config.js` so the next prebuild keeps the iOS entry;
the Android Gradle block still has to be re-applied by hand.

## Restarting Metro clears the React Native DevTools targets

Pressing `j` can print `Debug: No compatible apps connected, React Native DevTools can only be used
with Hermes` even though Hermes is enabled. The dev client registers its inspector target with the
Metro process that served its bundle; a `Ctrl+C`/restart empties `/json/list` until the app reloads.
Do not tell the learner to restart the server again — have them reload the running app from the dev
menu (`Cmd+D` in the iOS simulator, `Ctrl+M`/shake on Android), then press `j`. Verify with
`curl -s http://127.0.0.1:8081/json/list`; `[]` means nothing is attached.

## iOS simulator needs loopback on a public-range LAN

A Mac whose `en0` address is outside RFC1918 (for example `173.16.0.130` on a corporate network)
makes the iOS dev client fail with `Failed to load app from http://<mac-ip>:8081`. The manifest
`HEAD` probe is blocked by the iOS local-network gate, and `EXDevLauncherController.m` retries a
failed probe only for hosts starting with `10.`, `172.` or `192.168.`. Android is unaffected because
the emulator reaches Metro through `adb reverse tcp:8081 tcp:8081`. Teach
`npx expo start --dev-client --localhost` for the iOS simulator; reserve `--lan` for a physical
phone with Local Network permission granted.

## URLs inside single-quoted snippets

The VALIDATE URL extractor (``grep -oE 'https?://[^ )>"`]+'``) includes a trailing `'` when a URL sits
inside a single-quoted JavaScript string, which produces a false 404. Use double quotes in console
snippets, or strip a trailing quote in the checker before calling `curl`.
