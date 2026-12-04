# Module 5 — Dev Workflow and Professional Structure

**Week 1 · Day 5 · 2 hours**

> Goal: turn the working M04 profile app into a project a second engineer could join without a
> tour — pick the right debug and build loop for each change, move the code into a standard folder
> layout, put every AsyncStorage call behind one storage service, and get TypeScript, ESLint and
> Prettier passing while the app still runs on both platforms.

**Stack for this cohort:** React Native 0.88 · Expo SDK 58 · React 19.3.0 · Node.js 24 LTS ·
Xcode 26.6 (D-001) · New Architecture always on · managed workflow + Development Client (D-002) ·
React Navigation 7.x (D-005) · NativeWind. Install SDK-aligned packages with `npx expo install` so
Expo, not you, chooses the version.

**What you start with:** the M04 `PersonalProfileApp` — three navigable screens, a validated edit
form, profile data persisted in `src/storage/profileStorage.ts`, NativeWind styling, and a running
development build on iOS and Android.

**What you finish with:** the same app in `src/components`, `src/navigation`, `src/services`,
`src/utils` (with `assets/` kept at the project root), a generic storage service plus a profile
service that owns every persistence call, and `npx tsc --noEmit`, `npx eslint .` and
`npx prettier --check .` all passing after a full re-run on both platforms.

---

## Learning Goals

By the end of this module you can:

1. Choose between a development build and Expo Go for a given change, and explain what Expo Go's
   fixed set of native modules does and does not include.
2. Predict whether a change is picked up by Fast Refresh or needs a native rebuild, and name the
   command that rebuilds it.
3. Use React Native DevTools to pause code, inspect state and read requests in the network
   inspector.
4. Organize a React Native project so screens, navigation, services and pure helpers have obvious
   homes, and explain where a new file belongs.
5. Wrap AsyncStorage behind one typed storage service, keep a domain service on top of it, and
   prove no screen imports AsyncStorage directly.
6. Tighten TypeScript, ESLint and Prettier so each tool catches the class of mistake it is good at,
   and describe what dropping Expo later or adding another Expo package would take.

---

## Concept

### Development builds and Expo Go are two different contracts

Expo Go is a single prebuilt app that carries a fixed set of native modules. If your code only uses
modules inside that set, Expo Go can load your JavaScript without a native build. The moment your
app depends on native code or a resource outside that set — a community module, a hand-registered
font, a config plugin that changes `Info.plist` or `AndroidManifest.xml` — Expo Go is no longer your
app, even if the JavaScript still loads.

This course uses **development builds** throughout (D-002). A development build is your own app
binary with `expo-dev-client` inside it: it contains the native modules and resources your project
actually declares, and it connects to Metro for JavaScript. That is why the loop is:

```text
npx expo run:ios / npx expo run:android   -> compile and install your native app
npx expo start --dev-client               -> serve JavaScript into that installed app
```

A useful mental model:

| | Expo Go | Development build |
| --- | --- | --- |
| Native code | Fixed set shipped by Expo | Whatever your project declares |
| Hand-registered fonts / config plugins | Not present | Present |
| Rebuild needed after a native change | Impossible — the binary is not yours | Yes: `npx expo run:*` |
| Good for | A quick JS-only preview | This course, from M02 onward |

The trap is that Expo Go often works *until* a screen touches the native surface. This module makes
that visible instead of leaving it as a surprise in a later stage.

### Fast Refresh is for JavaScript; native changes need a rebuild

Metro watches your files. When you save a `.ts`/`.tsx` change, Fast Refresh replaces the changed
module in the running app and keeps state where it can. That is the fast loop, and it is the one
you should use for screens, styles, validation, services and navigation code.

Fast Refresh cannot change the native binary. These changes need a rebuild (`npx expo run:ios` or
`npx expo run:android`, or a new EAS development build):

- adding or removing a package that contains native code;
- registering a new font, permission, URL scheme, plugin or other native resource;
- changing app identity or native configuration that is baked into the built app;
- changing `ios/` or `android/` project files directly.

A reliable test is to ask: *does this change have to exist on the device before JavaScript runs?*
If yes, rebuild. If it is only TypeScript/JavaScript that Metro can serve, Fast Refresh is enough.

### React Native DevTools is the debugger, and its network inspector is part of it

React Native DevTools replaces Flipper as the current debugger for React Native. It is a DevTools
front end connected to the app's Hermes runtime, and Metro opens it for you when you press `j` in
the terminal that is running `npx expo start --dev-client`. The panels you will use this module:

- **Sources** — find a module with `Cmd+P` / `Ctrl+P`, set a breakpoint, inspect locals and step.
- **Console** — evaluate expressions against the running app.
- **Network** — record `fetch`/XHR requests with status, timing, headers and response bodies.
- **Profiler / Memory** — available when you need them; M09 goes deeper on performance.

The network inspector records traffic from the app, not from your terminal. Running a `fetch` in
the DevTools console is the quickest way to prove the panel is wired up without adding product code.

### The folder contract

A folder layout is useful only if a new file's home is obvious. This module uses:

| Folder | Put here | Keep out |
| --- | --- | --- |
| `src/components/` | Reusable presentational pieces (`AppIcon`, `LabeledValueRow`, `SettingsRow`) | Screens, navigators, storage calls |
| `src/navigation/` | Navigators, param lists, screen-prop types | Screen UI and data access |
| `src/services/` | Storage, network and domain services; the only place a native API is imported | React components |
| `src/utils/` | Pure functions with no side effects (`validation.ts`) | AsyncStorage, `fetch`, React hooks |
| `assets/` (project root) | Icons, fonts and images loaded with `require` | TypeScript modules |

Two details prevent confusion:

1. **`assets/` stays at the project root.** Expo and Metro resolve `require('../../assets/…')`
   from the project root, and M03/M04 already put `icon-prod.png` there. Moving that folder under
   `src/` would break the image imports for no benefit.
2. **`src/screens/`, `src/theme/` and `src/types/` stay where M04 put them.** The brief's five
   folders are the ones this module adds or reorganizes, not a replacement for the three that are
   already doing their job.

The rule that makes the layout real: a screen may import components, navigation types, services
and utils; it may not import `@react-native-async-storage/async-storage`. A storage change should
never require opening a screen file.

### The storage service boundary

M04 had one file, `src/storage/profileStorage.ts`, that imported AsyncStorage and happened to be
about profiles. That was a good start, but it mixed two responsibilities: *how to talk to the
storage engine* and *what a profile looks like*. This module splits them:

```text
src/services/storage.ts        generic JSON storage: key building, read, write, remove
        ^
        | used by
src/services/profileService.ts  the Profile domain: parse/validate shape, load/save/clear
        ^
        | used by
src/screens/*.tsx              screens never import AsyncStorage or storage.ts directly
```

The generic service is the only file that imports AsyncStorage. It takes a key, a fallback and a
parser, so a corrupt value becomes the fallback instead of a crash. The domain service owns the
Profile key and the Profile parser. When M07 adds server data, or M09 adds a cache, they get their
own service on top of the same storage layer without copying AsyncStorage code.

### TypeScript, ESLint and Prettier catch different failures

These tools overlap less than they look:

| Tool | Catches | Does not catch |
| --- | --- | --- |
| TypeScript (`tsc --noEmit`) | Wrong types, missing props, renamed routes, `null`/`undefined` paths | Style, unused variables by default, unsafe `any` at runtime |
| ESLint (`eslint .`) | Unused imports, `console` use, hook-rule violations, RN-specific mistakes | Type errors, formatting |
| Prettier (`prettier --check .`) | Inconsistent formatting | Anything semantic |

Run all three. "Prettier passes" is not "the types are right"; "TypeScript passes" is not "the
hooks are used correctly". In a team, these three are the cheap checks that keep review focused on
design instead of syntax.

### Migration is a direction, not a one-way door

The hybrid approach is a choice you can revisit. Two directions:

| Direction | What it takes | What you gain | What you pay |
| --- | --- | --- | --- |
| **Drop Expo later** | Generate and own the native projects (`npx expo prebuild`), replace `expo-*` packages with community equivalents, move app config into native files, replace EAS with your own CI/fastlane path, re-test updates and notifications | Full control of every native file and build step; no Expo SDK upgrade cadence | You own Xcode/Gradle upgrades, signing, native debugging and the release pipeline |
| **Add more Expo packages later** | `npx expo install expo-<name>`, add any config plugin, rebuild the development build, run `npx expo-doctor` and `npx expo install --check` | Fast access to maintained modules and config plugins | More Expo SDK surface to upgrade; check the lock-in audit before adding a core dependency |

Neither direction is free. The point of the audit from M02 is that you know which dependencies are
load-bearing before you need to move.

---

## Read These

- Expo development builds: [introduction](https://docs.expo.dev/develop/development-builds/introduction/)
  and [create a build](https://docs.expo.dev/develop/development-builds/create-a-build/).
- Expo Go and the environment setup: <https://docs.expo.dev/get-started/set-up-your-environment/>.
  Read the section on which libraries Expo Go includes.
- Fast Refresh: <https://reactnative.dev/docs/fast-refresh>.
- React Native DevTools: <https://reactnative.dev/docs/react-native-devtools> and the broader
  [debugging guide](https://reactnative.dev/docs/debugging).
- AsyncStorage: <https://github.com/react-native-async-storage/async-storage> and the Expo SDK page
  <https://docs.expo.dev/versions/latest/sdk/async-storage/>.
- TypeScript in React Native: <https://reactnative.dev/docs/typescript>.
- Expo's ESLint guide: <https://docs.expo.dev/guides/using-eslint/>.
- Prettier: <https://prettier.io/docs/>.
- `expo prebuild` and customizing native projects:
  <https://docs.expo.dev/workflow/prebuild/> and
  <https://docs.expo.dev/workflow/customizing/>.
- The bare / "Expo-less" overview: <https://docs.expo.dev/bare/overview/>.

---

## Walkthrough

Everything below runs in `~/Projects/PersonalProfileApp`, the M04 app. Keep the M04 guide open in a
second tab; this module edits the files it created rather than starting over.

### Walkthrough 1 — Lock the baseline and confirm the development build

Create a branch first, so the restructure is reviewable and reversible:

```bash
cd ~/Projects/PersonalProfileApp
git status --short
git switch -c m05-professional-structure
```

Run the checks that must still pass at the end. Save the output; it is your baseline:

```bash
cd ~/Projects/PersonalProfileApp
npx tsc --noEmit
npx expo-doctor
npx expo install --check
```

Now start the development build. `npx expo start --dev-client` is a long-running server, so it gets
its own terminal:

```bash
cd ~/Projects/PersonalProfileApp
npx expo start --dev-client
```

If the iOS simulator opens with **Failed to load app from http://<your-mac-ip>:8081**, the app is
trying to reach Metro over your Mac's LAN address and iOS is blocking the connection until the app
has Local Network permission. On a Mac whose address is outside the private ranges (for example
`173.16.x.x`), the dev client does not retry automatically. Bind the server to loopback instead:

```bash
cd ~/Projects/PersonalProfileApp
npx expo start --dev-client --localhost
```

Android is unaffected: the emulator reaches the same server through `adb reverse`. Use `--lan` only
when a physical phone has to connect, and allow **Local Network** for the app in iOS Settings when
it asks.

In a second terminal, build and install each platform if the dev client is not already on the
simulator/emulator:

```bash
cd ~/Projects/PersonalProfileApp
npx expo run:ios
```

```bash
cd ~/Projects/PersonalProfileApp
npx expo run:android
```

**Check:** the app launches on both platforms, Profile → Edit Profile → Save → Profile works, the
Settings theme toggle changes the screens, and a saved profile survives a force-quit and relaunch.
If `npx expo start --dev-client` says no development build is installed, run the `run:*` command
for that platform first. Record the baseline `tsc`/`expo-doctor` output in your notes.

---

### Walkthrough 2 — See the Expo Go limit, then the Fast Refresh boundary

The current screens happen not to use the vector-icon font that M02 registered by hand, so Expo Go
may still render them. That is exactly the trap: Expo Go works until a screen touches the native
surface. Add one real use of the linked icon first, so the difference is visible.

The screens so far never render that font, so nothing has proved it is still registered. It often
is not: M03 renamed the app and M04 rebuilt the development client, and `expo prebuild` regenerated
`ios/` and `android/` from `app.config.js`, replacing the files M02 edited by hand. Check before you
go further:

```bash
cd ~/Projects/PersonalProfileApp
for f in ios/*/Info.plist; do echo "[$f]"; /usr/libexec/PlistBuddy -c "Print :UIAppFonts" "$f" 2>&1; done
grep -c "react-native-vector-icons/fonts.gradle" android/app/build.gradle
```

The first command must print `Ionicons.ttf`; the second must print `1` or more. If either is
missing, re-register the font — a crossed box in the app is the same symptom:

```bash
cd ~/Projects/PersonalProfileApp
python3 - << 'PY'
import glob
import plistlib

for plist_path in glob.glob("ios/*/Info.plist"):
    with open(plist_path, "rb") as fh:
        plist = plistlib.load(fh)
    fonts = plist.setdefault("UIAppFonts", [])
    if "Ionicons.ttf" not in fonts:
        fonts.append("Ionicons.ttf")
    with open(plist_path, "wb") as fh:
        plistlib.dump(plist, fh)
    print(plist_path, plist["UIAppFonts"])
PY
grep -q "react-native-vector-icons/fonts.gradle" android/app/build.gradle || cat >> android/app/build.gradle << 'EOF'

project.ext.vectoricons = [
    iconFontNames: ['Ionicons.ttf']
]
apply from: file("../../node_modules/react-native-vector-icons/fonts.gradle")
EOF
```

That is a native change, so rebuild each platform once before testing Fast Refresh:

```bash
cd ~/Projects/PersonalProfileApp
npx expo run:ios
```

```bash
cd ~/Projects/PersonalProfileApp
npx expo run:android
```

> Have the iOS entry survive the next prebuild by copying the same list into `ios.infoPlist` in
> `app.config.js`. Android has no config field for the Gradle font copy; re-apply the block after a
> prebuild.

`react-native-vector-icons` ships JavaScript without type declarations. Add the community types
before importing it, so `AppIcon` stays typed once you tighten the compiler later in this module:

```bash
cd ~/Projects/PersonalProfileApp
npm install --save-dev @types/react-native-vector-icons
```

Create the first shared component:

```bash
cd ~/Projects/PersonalProfileApp
mkdir -p src/components
cat > src/components/AppIcon.tsx << 'EOF'
import React from 'react';
import Ionicons from 'react-native-vector-icons/Ionicons';
import { useTheme } from '../theme/ThemeContext';

type AppIconProps = {
  name: React.ComponentProps<typeof Ionicons>['name'];
  size?: number;
  color?: string;
};

export function AppIcon({ name, size = 18, color }: AppIconProps) {
  const { palette } = useTheme();
  return <Ionicons name={name} size={size} color={color ?? palette.textMuted} />;
}
EOF
```

Use it in the Settings version row:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/screens/SettingsScreen.tsx << 'EOF'
import React from 'react';
import { Alert, Pressable, ScrollView, Text, View } from 'react-native';
import Constants from 'expo-constants';
import type { MainTabScreenProps } from '../navigation/types';
import { useTheme, type ThemeMode } from '../theme/ThemeContext';
import { clearProfile } from '../storage/profileStorage';
import { AppIcon } from '../components/AppIcon';

const modes: { label: string; value: ThemeMode }[] = [
  { label: 'System', value: 'system' },
  { label: 'Light', value: 'light' },
  { label: 'Dark', value: 'dark' },
];

export function SettingsScreen({}: MainTabScreenProps<'SettingsTab'>) {
  const { mode, setMode } = useTheme();
  const version = Constants.expoConfig?.version ?? 'unknown';

  function confirmClear() {
    Alert.alert('Clear all data?', 'This removes the saved profile from this device.', [
      { text: 'Cancel', style: 'cancel' },
      {
        text: 'Clear',
        style: 'destructive',
        onPress: async () => {
          await clearProfile();
          Alert.alert('Cleared', 'The saved profile has been removed.');
        },
      },
    ]);
  }

  return (
    <ScrollView contentContainerClassName="px-4 pt-safe-offset-4 pb-safe-offset-6 bg-background">
      <Text accessibilityRole="header" className="mb-4 text-[22px] font-bold text-text">
        Settings
      </Text>

      <Text className="mb-2 text-base font-semibold text-text">Theme</Text>
      <View accessibilityRole="radiogroup" accessibilityLabel="Theme" className="flex-row gap-2">
        {modes.map((item) => {
          const selected = item.value === mode;
          return (
            <Pressable
              key={item.value}
              onPress={() => setMode(item.value)}
              accessibilityRole="radio"
              accessibilityLabel={`${item.label} theme`}
              accessibilityState={{ checked: selected }}
              className={`flex-1 items-center rounded-[10px] py-3 ${
                selected ? 'bg-primary' : 'bg-surface'
              }`}
            >
              <Text className={selected ? 'text-white' : 'text-text'}>{item.label}</Text>
            </Pressable>
          );
        })}
      </View>

      <View className="flex-row items-center justify-between border-b border-border py-4">
        <View className="flex-row items-center gap-2">
          <AppIcon name="information-circle-outline" />
          <Text className="text-muted">App version</Text>
        </View>
        <Text accessibilityLabel={`App version ${version}`} className="text-text">
          {version}
        </Text>
      </View>

      <Pressable
        onPress={confirmClear}
        accessibilityRole="button"
        accessibilityLabel="Clear all data"
        accessibilityHint="Removes the saved profile after confirmation"
        className="mt-6 items-center rounded-xl border border-danger py-3.5"
        style={({ pressed }) => [{ opacity: pressed ? 0.85 : 1 }]}
      >
        <Text className="font-semibold text-danger">Clear all data</Text>
      </Pressable>
    </ScrollView>
  );
}
EOF
npx tsc --noEmit
```

**Check:** `npx tsc --noEmit` passes and the Settings screen shows an information icon beside
"App version" in the development build.

Now try the same code in Expo Go. Stop the dev-client server and start Metro in Expo Go mode:

```bash
cd ~/Projects/PersonalProfileApp
npx expo start
```

Press `s` if the CLI starts in development-build mode, then `i` or `a` to open Expo Go. Expect the
JavaScript to load but the icon to render as a blank box or missing glyph, because `Ionicons.ttf` is
not in Expo Go's binary. If the code calls `getImageSource`, it throws instead, because Expo Go also
lacks the `RNVectorIcons` native module. Either way the lesson is the same: Expo Go does not contain
the native resource you linked in M02.

Record what you saw, then return to the development build:

```bash
cd ~/Projects/PersonalProfileApp
npx expo start --dev-client
```

Now the Fast Refresh boundary. With the dev-client server running, change the icon name in
`src/screens/SettingsScreen.tsx` from `information-circle-outline` to `information-circle` and
save. The icon changes immediately and the app keeps its state — JavaScript-only change.

Next, make the change native. In `src/components/AppIcon.tsx`, temporarily swap the import for the
`MaterialIcons` set and change the Settings icon name to `settings`:

```text
Temporary experiment — do not commit this:
  AppIcon.tsx:  import MaterialIcons from 'react-native-vector-icons/MaterialIcons';
                type name: React.ComponentProps<typeof MaterialIcons>['name'];
                return <MaterialIcons ... />;
  SettingsScreen.tsx:  name="settings"
```

Save. Fast Refresh runs, but the glyph does not appear: `MaterialIcons.ttf` is not in the iOS
`UIAppFonts` list and is not copied by the Android Gradle script that M02 configured. That is a
native resource change. You would register the font and rebuild with `npx expo run:ios` /
`npx expo run:android`. Revert both edits so you are back on `Ionicons` and
`information-circle-outline`.

**Check:** you can state, for each of these, whether Fast Refresh or a rebuild applies — a changed
`Text` string, a new validation rule, a new icon set, a new native package, a changed
`app.json` plugin. You should have five answers and one sentence explaining each.

---

### Walkthrough 3 — Debug with React Native DevTools

Keep the dev-client server from Walkthrough 1 running and press `j` in that terminal. React Native
DevTools opens.

If you see **Debug: No compatible apps connected, React Native DevTools can only be used with
Hermes**, the app is still attached to an earlier Metro process. Restarting `npx expo start` does
not reconnect a running app, so the inspector list stays empty until the bundle reloads. Open the
in-app dev menu (`Cmd+D` in the iOS simulator, `Ctrl+M` or shake on Android), tap **Reload**, then
press `j` again. Confirm the connection first if you prefer:

```bash
curl -s http://127.0.0.1:8081/json/list
```

An empty `[]` means no app is attached; a JSON entry naming the app and device means `j` will work.

Set a breakpoint in the pre-restructure storage file:

1. In DevTools, open **Sources** and press `Cmd+P` (macOS) or `Ctrl+P` (Windows/Linux).
2. Type `profileStorage.ts` and open `src/storage/profileStorage.ts`.
3. Click the gutter beside the `const raw = await AsyncStorage.getItem(PROFILE_KEY);` line.
4. In the app, switch to the Profile tab. The debugger pauses on the line.
5. Inspect `PROFILE_KEY` in the **Scope** pane, then press the resume button (or `F8`).

Now prove the network inspector without adding product code. Open **Console**, paste this, and press
Enter:

```js
fetch("https://api.github.com/repos/facebook/react-native")
  .then((response) => response.json())
  .then((data) => console.log(data.full_name, data.stargazers_count));
```

Open **Network**, run the snippet again, and click the request to inspect status, headers and the
response body.

**Check:** the breakpoint pauses the app on the storage read, the Scope pane shows the key, and the
GitHub request appears in the Network panel with a 200 status. If the source map opens a bundled
file instead of `profileStorage.ts`, enable source maps in the DevTools settings and reload once.

---

### Walkthrough 4 — Restructure into the standard folders

Create the destinations and move the existing storage file with Git so its history follows it:

```bash
cd ~/Projects/PersonalProfileApp
mkdir -p src/services src/utils
git mv src/storage/profileStorage.ts src/services/profileService.ts
rm -f src/storage/.DS_Store src/storage/.gitkeep
rmdir src/storage
```

`src/components` already exists from Walkthrough 2. Now move the pure validators out of the screen:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/utils/validation.ts << 'EOF'
export function nameError(value: string): string | null {
  const trimmed = value.trim();
  if (trimmed.length < 2) return 'Name must be at least 2 characters.';
  if (trimmed.length > 40) return 'Name must be at most 40 characters.';
  return null;
}

export function emailError(value: string): string | null {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value.trim())
    ? null
    : 'Enter an email like name@example.com.';
}

export function phoneError(value: string): string | null {
  const digits = value.replace(/\D/g, '');
  return digits.length >= 7 && digits.length <= 15
    ? null
    : 'Use 7 to 15 digits. Spaces, +, - and parentheses are fine.';
}
EOF
```

Add the two presentational components. `LabeledValueRow` replaces the inline fact row in Profile;
`SettingsRow` wraps `AppIcon` and replaces the inline version row in Settings:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/components/LabeledValueRow.tsx << 'EOF'
import React from 'react';
import { Text, View } from 'react-native';

type LabeledValueRowProps = {
  label: string;
  value: string;
};

export function LabeledValueRow({ label, value }: LabeledValueRowProps) {
  return (
    <View className="flex-row justify-between border-b border-border py-3">
      <Text className="text-muted">{label}</Text>
      <Text className="text-text">{value}</Text>
    </View>
  );
}
EOF
cat > src/components/SettingsRow.tsx << 'EOF'
import React from 'react';
import { Text, View } from 'react-native';
import { AppIcon } from './AppIcon';

type SettingsRowProps = {
  icon: React.ComponentProps<typeof AppIcon>['name'];
  label: string;
  value: string;
  accessibilityLabel?: string;
};

export function SettingsRow({ icon, label, value, accessibilityLabel }: SettingsRowProps) {
  return (
    <View className="flex-row items-center justify-between border-b border-border py-4">
      <View className="flex-row items-center gap-2">
        <AppIcon name={icon} />
        <Text className="text-muted">{label}</Text>
      </View>
      <Text accessibilityLabel={accessibilityLabel ?? `${label} ${value}`} className="text-text">
        {value}
      </Text>
    </View>
  );
}
EOF
```

Now update the three screens to import from their new homes. Profile first:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/screens/ProfileScreen.tsx << 'EOF'
import React, { useCallback, useState } from 'react';
import { FlatList, Image, Pressable, ScrollView, Text } from 'react-native';
import { useFocusEffect } from '@react-navigation/native';
import type { MainTabScreenProps } from '../navigation/types';
import { LabeledValueRow } from '../components/LabeledValueRow';
import { loadProfile } from '../services/profileService';
import { emptyProfile, type Profile } from '../types/profile';

const facts = [
  { id: 'framework', label: 'Framework', value: 'React Native 0.88' },
  { id: 'navigation', label: 'Navigation', value: 'Typed stack + tabs' },
  { id: 'storage', label: 'Storage', value: 'AsyncStorage behind a service' },
];

export function ProfileScreen({ navigation }: MainTabScreenProps<'ProfileTab'>) {
  const [profile, setProfile] = useState<Profile>(emptyProfile);

  useFocusEffect(
    useCallback(() => {
      let active = true;
      loadProfile().then((loaded) => {
        if (active) setProfile(loaded);
      });
      return () => {
        active = false;
      };
    }, []),
  );

  return (
    <ScrollView
      className="flex-1"
      contentContainerClassName="px-4 pt-safe-offset-4 pb-safe-offset-6 gap-2 bg-background"
      keyboardShouldPersistTaps="handled"
    >
      <Image
        source={require('../../assets/icon-prod.png')}
        className="h-[88px] w-[88px] rounded-[44px] self-center"
        accessibilityRole="image"
        accessibilityLabel="Profile avatar"
      />
      <Text accessibilityRole="header" className="mt-3 text-2xl font-bold text-text">
        {profile.name || 'Your name'}
      </Text>
      <Text className="text-base text-muted">
        {profile.email || 'Add an email in Edit profile'}
      </Text>
      <Text className="text-base text-muted">
        {profile.phone || 'Add a phone number in Edit profile'}
      </Text>

      <Pressable
        onPress={() => navigation.navigate('EditProfile')}
        accessibilityRole="button"
        accessibilityLabel="Edit profile"
        accessibilityHint="Opens the edit profile form"
        className="mt-4 items-center rounded-xl bg-primary px-4 py-3.5"
        style={({ pressed }) => [{ opacity: pressed ? 0.85 : 1 }]}
      >
        <Text className="text-base font-semibold text-white">Edit profile</Text>
      </Pressable>

      <FlatList
        data={facts}
        keyExtractor={(item) => item.id}
        scrollEnabled={false}
        renderItem={({ item }) => <LabeledValueRow label={item.label} value={item.value} />}
      />
    </ScrollView>
  );
}
EOF
```

Edit Profile next. The validators move out and the storage import changes; the form itself is
unchanged:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/screens/EditProfileScreen.tsx << 'EOF'
import React, { useRef, useState } from 'react';
import {
  Keyboard,
  KeyboardAvoidingView,
  Platform,
  Pressable,
  ScrollView,
  Text,
  TextInput,
} from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';
import type { RootStackScreenProps } from '../navigation/types';
import { loadProfile, saveProfile } from '../services/profileService';
import type { Profile } from '../types/profile';
import { emailError, nameError, phoneError } from '../utils/validation';

export function EditProfileScreen({ navigation }: RootStackScreenProps<'EditProfile'>) {
  const insets = useSafeAreaInsets();
  const [profile, setProfile] = useState<Profile>({
    name: '',
    email: '',
    phone: '',
    bio: '',
  });
  const [errors, setErrors] = useState<Record<string, string | null>>({});

  // Strict TypeScript API: typed refs via ComponentRef, never deep imports.
  const nameRef = useRef<React.ComponentRef<typeof TextInput>>(null);
  const emailRef = useRef<React.ComponentRef<typeof TextInput>>(null);
  const phoneRef = useRef<React.ComponentRef<typeof TextInput>>(null);
  const bioRef = useRef<React.ComponentRef<typeof TextInput>>(null);

  React.useEffect(() => {
    loadProfile().then(setProfile);
  }, []);

  function update(field: keyof Profile, value: string) {
    setProfile((current) => ({ ...current, [field]: value }));
  }

  async function handleSave() {
    Keyboard.dismiss();
    const next = {
      name: nameError(profile.name),
      email: emailError(profile.email),
      phone: phoneError(profile.phone),
    };
    setErrors(next);
    if (next.name || next.email || next.phone) return;
    await saveProfile({
      ...profile,
      name: profile.name.trim(),
      email: profile.email.trim(),
    });
    navigation.goBack();
  }

  return (
    <KeyboardAvoidingView
      className="flex-1"
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
      keyboardVerticalOffset={insets.top}
    >
      <ScrollView
        className="flex-1"
        contentContainerClassName="px-4 pt-safe-offset-4 pb-safe-offset-6 bg-background"
        keyboardShouldPersistTaps="handled"
      >
        <Text accessibilityRole="header" className="mb-4 text-[22px] font-bold text-text">
          Edit profile
        </Text>

        <Text className="mb-1 mt-3 text-base font-semibold text-text">Name</Text>
        <TextInput
          ref={nameRef}
          value={profile.name}
          onChangeText={(value) => update('name', value)}
          returnKeyType="next"
          blurOnSubmit={false}
          onSubmitEditing={() => emailRef.current?.focus()}
          accessibilityLabel="Name"
          accessibilityHint="Between 2 and 40 characters"
          className="rounded-[10px] border border-border bg-surface p-3 text-base text-text"
        />
        {errors.name ? (
          <Text accessibilityRole="alert" className="mt-1 text-sm text-danger">
            {errors.name}
          </Text>
        ) : null}

        <Text className="mb-1 mt-3 text-base font-semibold text-text">Email</Text>
        <TextInput
          ref={emailRef}
          value={profile.email}
          onChangeText={(value) => update('email', value)}
          inputMode="email"
          autoCapitalize="none"
          keyboardType="email-address"
          returnKeyType="next"
          blurOnSubmit={false}
          onSubmitEditing={() => phoneRef.current?.focus()}
          accessibilityLabel="Email"
          className="rounded-[10px] border border-border bg-surface p-3 text-base text-text"
        />
        {errors.email ? (
          <Text accessibilityRole="alert" className="mt-1 text-sm text-danger">
            {errors.email}
          </Text>
        ) : null}

        <Text className="mb-1 mt-3 text-base font-semibold text-text">Phone</Text>
        <TextInput
          ref={phoneRef}
          value={profile.phone}
          onChangeText={(value) => update('phone', value)}
          inputMode="tel"
          keyboardType="phone-pad"
          returnKeyType="next"
          blurOnSubmit={false}
          onSubmitEditing={() => bioRef.current?.focus()}
          accessibilityLabel="Phone"
          className="rounded-[10px] border border-border bg-surface p-3 text-base text-text"
        />
        {errors.phone ? (
          <Text accessibilityRole="alert" className="mt-1 text-sm text-danger">
            {errors.phone}
          </Text>
        ) : null}

        <Text className="mb-1 mt-3 text-base font-semibold text-text">Bio</Text>
        <TextInput
          ref={bioRef}
          value={profile.bio}
          onChangeText={(value) => update('bio', value)}
          multiline
          maxFontSizeMultiplier={1.5}
          accessibilityLabel="Bio"
          className="min-h-[88px] rounded-[10px] border border-border bg-surface p-3 text-base text-text"
          style={{ textAlignVertical: 'top' }}
        />

        <Pressable
          onPress={handleSave}
          accessibilityRole="button"
          accessibilityLabel="Save profile"
          accessibilityHint="Validates the form, saves it, and returns to the profile"
          className="mt-6 items-center rounded-xl bg-primary px-4 py-3.5"
          style={({ pressed }) => [{ opacity: pressed ? 0.85 : 1 }]}
        >
          <Text className="text-base font-semibold text-white">Save profile</Text>
        </Pressable>

        <Pressable
          onPress={() => Keyboard.dismiss()}
          accessibilityRole="button"
          accessibilityLabel="Dismiss keyboard"
          className="items-center py-3"
        >
          <Text className="text-muted">Done with keyboard</Text>
        </Pressable>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}
EOF
```

Settings now uses the shared row. The storage import moves to the service:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/screens/SettingsScreen.tsx << 'EOF'
import React from 'react';
import { Alert, Pressable, ScrollView, Text, View } from 'react-native';
import Constants from 'expo-constants';
import type { MainTabScreenProps } from '../navigation/types';
import { useTheme, type ThemeMode } from '../theme/ThemeContext';
import { clearProfile } from '../services/profileService';
import { SettingsRow } from '../components/SettingsRow';

const modes: { label: string; value: ThemeMode }[] = [
  { label: 'System', value: 'system' },
  { label: 'Light', value: 'light' },
  { label: 'Dark', value: 'dark' },
];

export function SettingsScreen({}: MainTabScreenProps<'SettingsTab'>) {
  const { mode, setMode } = useTheme();
  const version = Constants.expoConfig?.version ?? 'unknown';

  function confirmClear() {
    Alert.alert('Clear all data?', 'This removes the saved profile from this device.', [
      { text: 'Cancel', style: 'cancel' },
      {
        text: 'Clear',
        style: 'destructive',
        onPress: async () => {
          await clearProfile();
          Alert.alert('Cleared', 'The saved profile has been removed.');
        },
      },
    ]);
  }

  return (
    <ScrollView contentContainerClassName="px-4 pt-safe-offset-4 pb-safe-offset-6 bg-background">
      <Text accessibilityRole="header" className="mb-4 text-[22px] font-bold text-text">
        Settings
      </Text>

      <Text className="mb-2 text-base font-semibold text-text">Theme</Text>
      <View accessibilityRole="radiogroup" accessibilityLabel="Theme" className="flex-row gap-2">
        {modes.map((item) => {
          const selected = item.value === mode;
          return (
            <Pressable
              key={item.value}
              onPress={() => setMode(item.value)}
              accessibilityRole="radio"
              accessibilityLabel={`${item.label} theme`}
              accessibilityState={{ checked: selected }}
              className={`flex-1 items-center rounded-[10px] py-3 ${
                selected ? 'bg-primary' : 'bg-surface'
              }`}
            >
              <Text className={selected ? 'text-white' : 'text-text'}>{item.label}</Text>
            </Pressable>
          );
        })}
      </View>

      <SettingsRow icon="information-circle-outline" label="App version" value={version} />

      <Pressable
        onPress={confirmClear}
        accessibilityRole="button"
        accessibilityLabel="Clear all data"
        accessibilityHint="Removes the saved profile after confirmation"
        className="mt-6 items-center rounded-xl border border-danger py-3.5"
        style={({ pressed }) => [{ opacity: pressed ? 0.85 : 1 }]}
      >
        <Text className="font-semibold text-danger">Clear all data</Text>
      </Pressable>
    </ScrollView>
  );
}
EOF
npx tsc --noEmit
```

**Check:** `npx tsc --noEmit` passes; `src/storage` no longer exists; `ls src` shows
`components`, `navigation`, `screens`, `services`, `theme`, `types`, `utils`; the app still shows
the same three screens. If `tsc` reports a stale `../storage/` import, search for it:

```bash
cd ~/Projects/PersonalProfileApp
grep -rn "storage/profileStorage" src App.tsx || true
```

---

### Walkthrough 5 — Build the storage service and route every write through it

First, the generic service. It is the only file allowed to import AsyncStorage:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/services/storage.ts << 'EOF'
import AsyncStorage from '@react-native-async-storage/async-storage';

export type JsonParser<T> = (value: unknown) => T;

export function storageKey(name: string, version = 1): string {
  return `${name}:v${version}`;
}

export async function readJson<T>(key: string, fallback: T, parse: JsonParser<T>): Promise<T> {
  try {
    const raw = await AsyncStorage.getItem(key);
    if (raw === null) return fallback;
    return parse(JSON.parse(raw) as unknown);
  } catch {
    return fallback;
  }
}

export async function writeJson<T>(key: string, value: T): Promise<void> {
  await AsyncStorage.setItem(key, JSON.stringify(value));
}

export async function removeKey(key: string): Promise<void> {
  await AsyncStorage.removeItem(key);
}
EOF
```

Now the domain service. The key stays `m04:profile:v1` on purpose so the profile saved in M04 is
still there after the move; changing a key is a data migration, not a refactor:

```bash
cd ~/Projects/PersonalProfileApp
cat > src/services/profileService.ts << 'EOF'
import { emptyProfile, type Profile } from '../types/profile';
import { readJson, removeKey, storageKey, writeJson } from './storage';

// Deliberately unchanged from M04 so existing profile data still loads.
export const PROFILE_KEY = storageKey('m04:profile', 1);

function asString(value: unknown): string {
  return typeof value === 'string' ? value : '';
}

function parseProfile(value: unknown): Profile {
  if (typeof value !== 'object' || value === null) return emptyProfile;
  const record = value as Record<string, unknown>;
  return {
    name: asString(record.name),
    email: asString(record.email),
    phone: asString(record.phone),
    bio: asString(record.bio),
  };
}

export async function loadProfile(): Promise<Profile> {
  return readJson<Profile>(PROFILE_KEY, emptyProfile, parseProfile);
}

export async function saveProfile(profile: Profile): Promise<void> {
  await writeJson(PROFILE_KEY, profile);
}

export async function clearProfile(): Promise<void> {
  await removeKey(PROFILE_KEY);
}
EOF
npx tsc --noEmit
```

Now prove the boundary. These commands should show exactly one match, and no matches in the UI
folders:

```bash
cd ~/Projects/PersonalProfileApp
grep -rn "async-storage" src
grep -rn "AsyncStorage" src/screens src/components src/navigation src/utils || true
```

**Check:** the first command prints only `src/services/storage.ts`; the second prints nothing.
Open Edit Profile, save a valid profile, force-quit, relaunch: the data is still on Profile. Then
corrupt the value on purpose to prove the parser is real. Add this temporary import at the top of
`SettingsScreen.tsx` and this effect inside the component, run it once, and remove both:

```ts
import AsyncStorage from '@react-native-async-storage/async-storage';

// Temporary: writes invalid JSON so loadProfile must fall back to emptyProfile.
React.useEffect(() => {
  void AsyncStorage.setItem('m04:profile:v1', 'not-json');
}, []);
```

Relaunch and confirm the Profile screen falls back to `Your name` instead of crashing. Remove the
temporary import and effect, then run `npx tsc --noEmit` again. (Exercise 2 turns this into a
repeatable check.)

---

### Walkthrough 6 — Tighten TypeScript, ESLint and Prettier

Install the tooling as dev dependencies and add scripts, so every check is one command:

```bash
cd ~/Projects/PersonalProfileApp
npx expo install --dev typescript @types/react eslint eslint-config-expo prettier
node - << 'NODE'
const fs = require('fs');
const pkg = JSON.parse(fs.readFileSync('package.json', 'utf8'));
pkg.scripts = {
  ...pkg.scripts,
  typecheck: 'tsc --noEmit',
  lint: 'eslint .',
  format: 'prettier --write .',
  'format:check': 'prettier --check .',
};
fs.writeFileSync('package.json', `${JSON.stringify(pkg, null, 2)}\n`);
NODE
```

Tighten TypeScript. Keep Expo's base config and add the flags that catch the mistakes this module
cares about:

```bash
cd ~/Projects/PersonalProfileApp
cat > tsconfig.json << 'EOF'
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["**/*.ts", "**/*.tsx", ".expo/types/**/*.ts", "expo-env.d.ts", "nativewind-env.d.ts"]
}
EOF
```

ESLint uses Expo's flat config. The `ignores` keeps generated native folders out of the lint run:

```bash
cd ~/Projects/PersonalProfileApp
cat > eslint.config.js << 'EOF'
const { defineConfig, globalIgnores } = require('eslint/config');
const expoConfig = require('eslint-config-expo/flat');

module.exports = defineConfig([
  globalIgnores([
    'dist/*',
    '.expo/*',
    'node_modules/*',
    'android/*',
    'ios/*',
    'eslint.config.js',
  ]),
  expoConfig,
  {
    rules: {
      'no-console': ['warn', { allow: ['warn', 'error'] }],
    },
  },
]);
EOF
```

Prettier owns formatting only:

```bash
cd ~/Projects/PersonalProfileApp
cat > .prettierrc << 'EOF'
{
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100
}
EOF
cat > .prettierignore << 'EOF'
node_modules
.expo
dist
ios
android
package-lock.json
EOF
```

Run the three checks. Format first so `--check` is meaningful:

```bash
cd ~/Projects/PersonalProfileApp
npx prettier --write .
npx tsc --noEmit
npx eslint .
npx prettier --check .
```

**Check:** all three commands exit 0. If `tsc` surfaces a possible-`undefined` access from
`noUncheckedIndexedAccess`, fix the access with a guard or a fallback rather than turning the flag
off. If ESLint flags an unused import, remove it. Re-run all three after every fix; a passing
`prettier --check` is not a substitute for the other two.

---

### Walkthrough 7 — Re-run both platforms and capture the checkpoint

Stop Metro from the previous walkthrough, then rebuild each platform so the native side matches the
restructured code:

```bash
cd ~/Projects/PersonalProfileApp
npx expo run:ios
```

```bash
cd ~/Projects/PersonalProfileApp
npx expo run:android
```

Run the final commands and save the evidence file:

```bash
cd ~/Projects/PersonalProfileApp
npx tsc --noEmit
npx eslint .
npx prettier --check .
npx expo-doctor
npx expo install --check
grep -rn "async-storage" src
mkdir -p docs/evidence
cat > docs/evidence/m05-checkpoint.md << 'EOF'
# M05 — Dev workflow and professional structure checkpoint

Date: <date> · Platforms: iOS simulator / Android emulator · Build: development client

## Commands

| Command | Result |
| --- | --- |
| `npx tsc --noEmit` | PASS |
| `npx eslint .` | PASS |
| `npx prettier --check .` | PASS |
| `npx expo-doctor` | PASS |
| `npx expo install --check` | PASS |
| `grep -rn "async-storage" src` | only `src/services/storage.ts` |

## Both platforms after the move

| Check | iOS | Android |
| --- | --- | --- |
| App launches from the development build | | |
| Profile → Edit Profile → Save → Profile | | |
| Profile ↔ Settings tabs | | |
| Save, force-quit, relaunch: data still there | | |
| Theme toggle changes screens and native bars | | |
| Settings version row icon renders | | |

## Findings

- <what broke during the move, and the fix>
EOF
```

**Check:** `tsc`, ESLint, Prettier, `expo-doctor` and `expo install --check` all pass; the grep
prints only `src/services/storage.ts`; every row in `docs/evidence/m05-checkpoint.md` has a real
result. Keep the file — it is the checkpoint evidence the next module and the write-up refer to.

> **Take-home bonus, not scheduled and not graded:** rebuild the same app with `react-native init`,
> copy `src/` across unchanged, and compare the two setups. Note what Expo's tooling did for you
> (config, native project generation, EAS build) and what it added (SDK upgrade coupling, config
> plugins). This is optional; the checkpoint does not depend on it.

---

## What This Walkthrough Showed You

- How to choose between a development build and Expo Go, and why a linked font is enough to make
  Expo Go the wrong target even when the JavaScript loads.
- How Fast Refresh keeps the inner loop fast for JavaScript, and how to recognize the native changes
  that require `npx expo run:ios` / `npx expo run:android`.
- How to open React Native DevTools from Metro, pause a storage read, inspect the scope, and record
  a request in the network inspector.
- How the five-folder contract gives every new file an obvious home, and why `assets/` stays at the
  project root.
- How one generic storage service plus one domain service keeps AsyncStorage out of every screen,
  with corrupt values falling back instead of crashing.
- How TypeScript, ESLint and Prettier divide the quality work, and what each one does not catch.
- How to re-run the app on both platforms after a restructure and capture evidence that the move
  did not break the M04 behaviour.

---

## EXERCISEs

1. **Break the storage boundary on purpose.** Add
   `import AsyncStorage from '@react-native-async-storage/async-storage';` to
   `src/screens/ProfileScreen.tsx`, call `AsyncStorage.getItem('m04:profile:v1')` in a scratch
   effect, and run the two grep commands from Walkthrough 5. They now report the screen. Remove the
   import and the effect, then confirm the grep is clean again. Explain in one sentence why the
   build still succeeded even though the boundary was broken.
2. **Make the corrupt-value fallback repeatable.** Instead of the temporary Settings effect, add a
   small `docs/evidence/m05-storage-failure.md` note that records: the exact invalid value you
   wrote, the screen state before and after relaunch, and why `readJson` returned the fallback
   rather than throwing. Then write a tiny unit-testable parser check by calling `parseProfile`
   from a scratch Node/ts-node file, or explain why you kept it manual. Remove any temporary app
   code when you are done.
3. **Add one rule of your own to `validation.ts`.** Reject a bio longer than 280 characters and
   render the error with `accessibilityRole="alert"`. Prove it with a 281-character input, then run
   `npx tsc --noEmit`, `npx eslint .` and `npx prettier --check .`. Which of the three caught a
   real problem, and which only confirmed formatting?
4. **Make ESLint earn its place.** Add an unused import and a `console.log` to a screen, run
   `npx eslint .`, and record the two messages. Remove the unused import and either remove the log
   or replace it with `console.warn`. Explain why `no-console` is a warning for this project rather
   than an error.
5. **Set a second breakpoint.** In DevTools, pause inside `profileService.saveProfile`, inspect the
   `profile` argument after submitting the Edit Profile form, and step over the `writeJson` call.
   Record the value and the storage key. Then set a breakpoint in `loadProfile` and compare the
   parsed object on the way back in.
6. **Compare the two migration directions.** Write a short table for this app: what dropping Expo
   would take (native projects, packages, CI, updates) and what adding `expo-secure-store` later
   would take (install, plugin if any, rebuild, audit). Put the table in your write-up's "Why it's
   built this way" section or in `docs/evidence/`.

---

## Self-Check

Answer these in your own words before checking the Appendix.

1. What does Expo Go actually contain, and why can an app load in Expo Go and still fail as soon as
   it touches a linked native module or font? What does a development build contain instead?
2. Classify each change as Fast Refresh or native rebuild, and explain the rule you used: a changed
   `Text` string, a new validation function, switching from `Ionicons` to `MaterialIcons`, adding a
   new native package, adding a config plugin to `app.json`.
3. Why does the folder contract put `assets/` at the project root, and what is the difference
   between `src/services/storage.ts` and `src/services/profileService.ts`? Which one may import
   AsyncStorage?
4. What does each of `tsc --noEmit`, `eslint .` and `prettier --check .` catch, and why is passing
   one of them not evidence that the other two would pass?
5. What would dropping Expo later require, and what would adding another Expo package require?
   Which direction is cheaper for this app right now, and why?

### Understanding Checklist

- [ ] I can explain the Expo Go / development-build difference with the linked-font example and name
      what a development build contains that Expo Go does not.
- [ ] I can classify five changes as Fast Refresh or native rebuild and state the rule in one
      sentence.
- [ ] I can draw the folder tree from memory, say why `assets/` stays at the root, and explain the
      split between the generic storage service and the profile service.
- [ ] I can say what TypeScript, ESLint and Prettier each catch, with one real example from this
      module.
- [ ] I can outline both migration directions and name the costs of each.

---

## Module Deliverable

The `PersonalProfileApp` is reorganized into `src/components`, `src/navigation`, `src/services`,
`src/utils` and the project-root `assets/`, with `src/screens`, `src/theme` and `src/types` kept
where they already belong. `src/services/storage.ts` is the only file that imports AsyncStorage;
`src/services/profileService.ts` owns the Profile key and parser; every screen goes through the
profile service. TypeScript, ESLint and Prettier all pass, the development build still runs on iOS
and Android after the move, and `docs/evidence/m05-checkpoint.md` records both platforms and the
command results.

---

## Appendix — Self-Check Answers

1. **Expo Go vs development build.** Expo Go is one prebuilt app with a fixed set of native modules,
   so it can run JavaScript that stays inside that set. AsyncStorage and safe-area-context happen to
   be inside it; the `react-native-vector-icons` font registered by hand in M02 is not, and neither
   is any config plugin or native package outside Expo Go's set. The JavaScript can therefore load,
   but rendering the icon produces a blank or missing glyph because `Ionicons.ttf` is not in Expo
   Go's binary; anything that calls `getImageSource` throws because the `RNVectorIcons` native
   module is absent too. A development build is
   your own binary: it contains the native modules, fonts and config your project declares, and
   Metro only serves the JavaScript into it. That is why native changes require `npx expo run:*`,
   while JavaScript changes use Fast Refresh.
2. **Fast Refresh vs rebuild.** A changed `Text` string and a new validation function are
   JavaScript-only: Metro serves them and Fast Refresh applies them. Switching from `Ionicons` to
   `MaterialIcons`, adding a native package, and adding a config plugin to `app.json` change what
   must exist in the binary before JavaScript runs, so each needs a rebuild (and the font/plugin may
   need registration first). The rule: if the change has to be present on the device before
   JavaScript executes, rebuild; otherwise Fast Refresh is enough.
3. **Root `assets/` and the two services.** Expo/Metro resolves `require('../../assets/…')` from the
   project root, and M03/M04 already placed `icon-prod.png` there, so moving it under `src/` would
   break those imports for no gain. `src/services/storage.ts` is the generic JSON layer: it builds
   versioned keys, reads and parses with a fallback, writes, and removes. It is the only file that
   imports AsyncStorage. `src/services/profileService.ts` is the Profile domain: it owns
   `PROFILE_KEY`, defines `parseProfile`, and exposes `loadProfile`/`saveProfile`/`clearProfile`.
   Screens import the domain service, never AsyncStorage or the generic layer directly.
4. **Three different checks.** `tsc --noEmit` checks the type graph: wrong props, renamed routes,
   possible `undefined`/`null` paths. `eslint .` checks code-quality and hook rules: unused imports,
   `console` use, missing dependencies, React Native pitfalls. `prettier --check .` checks
   formatting only. Passing Prettier says nothing about types; passing TypeScript says nothing about
   hook correctness; passing ESLint does not prove the app's types line up. You need all three
   because each catches a different class of failure.
5. **Two migration directions.** Dropping Expo means generating and owning the native projects
   (`npx expo prebuild`), replacing `expo-*` packages with community equivalents, moving app config
   into native files, replacing EAS with your own CI/fastlane path, and re-testing updates and
   notifications; you gain full native control and lose Expo's upgrade cadence and build service.
   Adding an Expo package means `npx expo install expo-<name>`, adding any config plugin, rebuilding
   the development build, and running `npx expo-doctor` plus `npx expo install --check`; you gain a
   maintained module and take on more Expo SDK surface. For this app, adding a package is cheaper
   today because the Expo toolchain is already the build path (D-002); dropping it would be a
   deliberate platform migration, not a refactor.
