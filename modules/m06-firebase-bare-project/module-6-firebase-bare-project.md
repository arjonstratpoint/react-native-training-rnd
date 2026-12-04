# Module 6 — Firebase on a Bare Project

**Week 2 · Day 1 · 4 hours**

> Goal: start the Full-Stack To-Do App, connect it to your own Firebase project, build a real
> email/password sign-up, sign-in and sign-out flow, store each user's to-dos in Firestore, and
> prove — with a test that fails first — that your security rules stop one user reading or writing
> another user's data.

**Stack for this cohort:** React Native 0.88 · Expo SDK 58 · React 19.3.0 · Node.js 24 LTS ·
Xcode 26.6 (D-001) · New Architecture always on · managed workflow + Development Client (D-002) ·
React Navigation 7.x (D-005) · NativeWind · React Native Firebase 27.x (modular API, pinned in your
lockfile).

**What you start with:** the working habits from M01–M05 — a TypeScript Expo project, a development
client, `npx expo install` for SDK-aligned packages, and the M05 habit of keeping data access behind
a service. This module starts a **new** app, `FullStackTodoApp`, because the Week 2 project is the
Full-Stack To-Do App.

**What you finish with:** `FullStackTodoApp` connected to your own Firebase project through Dev,
Staging and Prod app registrations, a working email/password auth flow that survives a relaunch,
to-dos stored under `users/{uid}/todos/{todoId}`, security rules that deny cross-user access, an
emulator rules test that fails against the loose starter rule and passes against the tightened one,
and `docs/evidence/m06-checkpoint.md` recording both platforms and both test runs.

This module keeps the cohort's managed workflow. "Bare project" here means the app has a real native
Firebase SDK inside its development build — not that `ios/` and `android/` are committed by hand.
You generate those folders with `npx expo prebuild` when you need to inspect or compile them, exactly
as M03 did for the native identity proof. The Firebase config files and Gradle/Xcode wiring still
exist; you are learning where they land, then letting prebuild recreate them from `app.config.js`.

---

## Learning Goals

By the end of this module you can:

1. Explain why React Native Firebase is a native dependency rather than a JavaScript-only npm package,
   and why Expo Go cannot run it.
2. Register Dev, Staging and Prod Firebase apps, place each platform config file, and point
   `app.config.js` at the right one through `APP_ENV`.
3. Build sign-up, sign-in and sign-out screens whose navigation is driven by Firebase's auth state,
   including the initialising state and the common auth error paths.
4. Model to-dos under `users/{uid}/todos/{todoId}` and justify why ownership lives in the path rather
   than in a writable `ownerId` field.
5. Read a Firestore security rule and predict whether a given request is allowed, then tighten a
   loose starter rule so each signed-in user can read and write only their own documents.
6. Prove a rule with the Firestore emulator and `@firebase/rules-unit-testing`, showing the same test
   failing before the fix and passing after it.

---

## Concept

### Firebase is a native dependency, not just an npm package

`npm install @react-native-firebase/auth` puts JavaScript on your machine. It does not put the
Firebase SDK into your app binary. React Native Firebase wraps the **native** Firebase SDKs: the
Firebase Apple SDK on iOS and the Firebase Android SDK on Android. Those SDKs need the platform
config file, a Gradle plugin, an Xcode file reference and a compiled binary.

That is why the loop looks like this:

```text
npx expo install @react-native-firebase/*   -> JavaScript bridge + native module declaration
npx expo prebuild --clean                   -> generate ios/ and android/, copy config, wire Gradle/Xcode
npx expo run:ios / npx expo run:android     -> compile and install a development build with Firebase inside
npx expo start --dev-client                 -> serve JavaScript into that installed build
```

Expo Go cannot be the target. It is one prebuilt app with a fixed set of native modules, and the
Firebase SDK is not in that set. The JavaScript may load, but the first auth or Firestore call fails
because the native module is missing. This course already uses development builds (D-002); Firebase
is the clearest example of why.

### One Firebase project, three app registrations

A Firebase **project** is the backend container: its users, database, rules and quotas. Inside a
project you register **apps** — one per platform, per environment. The registration binds a bundle
ID (iOS) or package name (Android) to that project.

For this module, each learner creates one Firebase project and three app registrations per platform:

| Environment | EAS profile | `APP_ENV` | Name | Bundle ID / package |
| --- | --- | --- | --- | --- |
| Dev | `development` | `development` | Todo Dev | `com.example.fullstacktodo.dev` |
| Staging | `preview` | `staging` | Todo Staging | `com.example.fullstacktodo.staging` |
| Prod | `production` | `production` | Todo | `com.example.fullstacktodo` |

The split mirrors M03: `app.config.js` owns identity and config-file paths; `eas.json` owns the build
settings and injects `APP_ENV`. The M03 guide calls this "EAS build profiles are the environments".
You will see the same idea here with Firebase config files. This is a per-learner project for M06;
the team-level Firebase setup belongs to the M11 capstone, not here.

### Auth state is the source of truth for navigation

Firebase keeps the signed-in session on the device. Your app should not guess who is signed in from a
route or a stored flag. Subscribe with `onAuthStateChanged`, hold the result in context, and render a
different navigator for signed-out and signed-in users.

The important state is the **initialising** state. The listener is asynchronous and fires once the
native SDK has restored the session. Until that first event arrives, rendering the sign-in screen
would flash it for a returning user. The root navigator waits for the first event, then chooses a
stack:

```text
initialising -> spinner
user == null  -> SignIn / SignUp stack
user != null  -> Todos stack
```

`signOut()` changes the Firebase session; the listener fires; the navigator switches back to the
auth stack. No screen needs to navigate manually after sign-out.

### The document path is the permission

The to-do model is:

```text
users/{userId}/todos/{todoId}
  title: string
  completed: boolean
  createdAt: timestamp
  updatedAt: timestamp
```

There is deliberately **no writable `ownerId` field**. The owner is the `userId` path segment. A
security rule can compare that path segment with the authenticated uid:

```text
request.auth.uid == userId
```

If ownership were a field, a malicious client could write `ownerId: <someone else>` or try to change
it later. Making the path the owner removes that class of bug. It also makes every client query
naturally scoped: a user reads `users/<their uid>/todos`, not a global collection filtered by a field.

The trade-off is in the write-up: a subcollection is excellent for private per-user data, but shared
lists or admin views would need a different shape (for example a top-level collection plus membership
documents). For this app, private per-user to-dos are the requirement.

### Security rules are code, and code needs a failing test

Firestore rules are evaluated on the server for every read and write. A rule can use
`request.auth`, the document path, the existing document and the incoming data. Two properties matter
in this module:

1. **Rules are not filters.** A query is allowed or denied as a whole. If a query could return a
   document the rule forbids, the whole query fails; Firestore does not silently remove that document.
   Scoping the path to the user avoids this problem.
2. **Matching `allow` statements are OR-ed.** The specific per-user rule grants access; the final
   catch-all denies everything else. A loose catch-all can therefore re-open what a careful rule
   closed.

The starter rule many tutorials show is:

```text
match /{document=**} {
  allow read, write: if request.auth != null;
}
```

That lets **any signed-in user** read and write **every** document in the database. It is the rule
this module makes fail on purpose before tightening it.

### The free tier, and Supabase as a concept-only alternative

Spark (the no-cost Firebase plan) is enough for this course. The limits that matter here, checked
against the pricing page at the cohort freeze:

| Product | Spark no-cost allowance |
| --- | --- |
| Cloud Firestore stored data | 1 GiB total |
| Cloud Firestore document reads | 50,000 per day |
| Cloud Firestore document writes | 20,000 per day |
| Cloud Firestore document deletes | 20,000 per day |
| Authentication | Email/password sign-in; 50,000 monthly active users |
| Cloud Messaging (FCM) | No-cost |

Quotas apply at the project level, not per app, so Dev, Staging and Prod registrations share one
project's allowance. Check <https://firebase.google.com/pricing> each cohort; pricing and limits
change.

Supabase is the concept-only alternative in this course. It is a hosted Postgres database with
**Row Level Security (RLS)**: policies are SQL expressions that compare a row's columns with the
authenticated user, much as a Firestore rule compares the document path with `request.auth.uid`.
You are not building Supabase here. The useful comparison is that both systems put authorisation in
the backend, not in the client: a hidden button is not a security control.

---

## Read These

- React Native Firebase getting started, including the Expo config-plugin path:
  <https://rnfirebase.io/>
- React Native Firebase Auth, especially `onAuthStateChanged`, email/password and sign-out:
  <https://rnfirebase.io/auth/usage>
- React Native Firebase Firestore, especially collections, `getDocs`, `addDoc` and `serverTimestamp`:
  <https://rnfirebase.io/firestore/usage>
- Firestore emulator setup: <https://rnfirebase.io/firestore/emulator>
- Firebase Auth overview: <https://firebase.google.com/docs/auth>
- Firestore data model: <https://firebase.google.com/docs/firestore/data-model>
- Firestore security rules, getting started:
  <https://firebase.google.com/docs/firestore/security/get-started>
- Firestore rule conditions and `request.auth`:
  <https://firebase.google.com/docs/firestore/security/rules-conditions>
- Testing rules with the emulator:
  <https://firebase.google.com/docs/firestore/security/test-rules-emulator>
- Firebase Emulator Suite: <https://firebase.google.com/docs/emulator-suite>
- Firebase pricing (Spark limits): <https://firebase.google.com/pricing>
- Supabase Row Level Security, read for the comparison only:
  <https://supabase.com/docs/guides/database/postgres/row-level-security>
- Expo prebuild: <https://docs.expo.dev/workflow/prebuild/>
- Expo build properties (dynamic frameworks for React Native Firebase):
  <https://docs.expo.dev/versions/latest/sdk/build-properties/>
- EAS Build setup: <https://docs.expo.dev/build/setup/>
- Firebase console: <https://console.firebase.google.com/>

---

## Walkthrough

Everything below runs in a new project, `~/Projects/FullStackTodoApp`. Keep the M05 guide open for
the folder and service conventions; this module adds a backend, it does not move the Week 1 app.

### Walkthrough 1 — Scaffold the Full-Stack To-Do App

Create the project with the cohort's managed-workflow template, then add the development client, the
NativeWind baseline and React Navigation 7.x:

```bash
mkdir -p ~/Projects
cd ~/Projects
npx create-expo-app@latest FullStackTodoApp --template expo-template-blank-typescript
cd FullStackTodoApp
npx expo install expo-dev-client
npx expo install nativewind@4.2.7 react-native-reanimated react-native-worklets react-native-safe-area-context
npx expo install --dev tailwindcss@^3.4.17
npx expo install babel-preset-expo
npx expo install @react-navigation/native @react-navigation/native-stack
npx expo install react-native-screens react-native-safe-area-context
```

Create the folders this module uses. `docs/evidence` is where the checkpoint evidence will live;
`tests` is for the rules test:

```bash
cd ~/Projects/FullStackTodoApp
mkdir -p src/components src/context src/navigation src/screens src/services src/types src/utils
mkdir -p docs/evidence tests firebase/development firebase/staging firebase/production
```

Replace the template's `app.json` with a minimal file. The environment-specific identity is added
later in `app.config.js`; do **not** add `newArchEnabled`, because SDK 58 runs the New Architecture
always on, and the config schema rejects that key:

```bash
cd ~/Projects/FullStackTodoApp
cat > app.json << 'EOF'
{
  "expo": {
    "name": "FullStackTodoApp",
    "slug": "full-stack-todo-app",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "automatic",
    "ios": {
      "supportsTablet": true
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#ffffff"
      }
    },
    "web": {
      "favicon": "./assets/favicon.png"
    }
  }
}
EOF
```

Create the NativeWind configuration. The five files below are the complete minimal set for a fresh
project:

```bash
cd ~/Projects/FullStackTodoApp
cat > global.css << 'EOF'
@tailwind base;
@tailwind components;
@tailwind utilities;
EOF
cat > nativewind-env.d.ts << 'EOF'
/// <reference types="nativewind/types" />
declare module '*.css';
EOF
cat > tailwind.config.js << 'EOF'
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ['./App.tsx', './src/**/*.{js,jsx,ts,tsx}'],
  presets: [require('nativewind/preset')],
  theme: {
    extend: {
      colors: {
        primary: '#2563eb',
        danger: '#dc2626',
      },
    },
  },
  plugins: [],
};
EOF
cat > babel.config.js << 'EOF'
module.exports = function (api) {
  api.cache(true);
  return {
    presets: [
      ['babel-preset-expo', { jsxImportSource: 'nativewind' }],
      'nativewind/babel',
    ],
  };
};
EOF
cat > metro.config.js << 'EOF'
const { getDefaultConfig } = require('expo/metro-config');
const { withNativeWind } = require('nativewind/metro');

const config = getDefaultConfig(__dirname);

module.exports = withNativeWind(config, { input: './global.css' });
EOF
```

Put a temporary root in place. Walkthrough 4 overwrites it with the real auth root; this version
proves the styling pipeline later in the first native build:

```bash
cd ~/Projects/FullStackTodoApp
cat > App.tsx << 'EOF'
import './global.css';
import { Text, View } from 'react-native';

export default function App() {
  return (
    <View className="flex-1 items-center justify-center bg-slate-50">
      <Text className="text-xl font-bold text-primary">NativeWind is ready</Text>
    </View>
  );
}
EOF
```

Run the JavaScript-side checks. Do not install a development build yet; the Firebase native modules
arrive in Walkthrough 3, and a build made before them would have to be removed and rebuilt:

```bash
cd ~/Projects/FullStackTodoApp
npx tsc --noEmit
npx expo-doctor
npx expo install --check
```

**Check:** TypeScript exits 0, `expo-doctor` reports no errors, and `expo install --check` reports no
version mismatches. The temp root should compile; you will see it rendered at the end of Walkthrough
3, inside the first build that contains Firebase.

---

### Walkthrough 2 — Create the Firebase project and place the three config files

Open the [Firebase console](https://console.firebase.google.com/) and do this once per learner. Use a
project name you can identify later, for example `fullstack-todo-<your-initials>`.

1. **Create the project.** Disable Google Analytics unless the cohort asks for it; it is not needed
   for this module.
2. **Enable Email/Password Auth.** Build → Authentication → Get started → Sign-in method →
   Email/Password → Enable → Save.
3. **Create the Firestore database.** Build → Firestore Database → Create database. Choose the region
   closest to you. Start in **production mode** (locked). Walkthrough 5 deploys a deliberately loose
   rule so you can see the failure before you tighten it.
4. **Register the iOS apps.** Project settings → Your apps → Add app → iOS. Register three apps with
   the bundle IDs below. Download each `GoogleService-Info.plist` as you go.
5. **Register the Android apps.** Same screen → Add app → Android. Register three apps with the same
   identifiers as package names. Download each `google-services.json` as you go.

| Environment | iOS bundle ID / Android package |
| --- | --- |
| `development` | `com.example.fullstacktodo.dev` |
| `staging` | `com.example.fullstacktodo.staging` |
| `production` | `com.example.fullstacktodo` |

If your cohort uses a different reverse-domain prefix, use it consistently in the console, in
`app.config.js` and in the bundle IDs from M03. The identifiers must match exactly or the native SDK
will refuse to start.

Move each download into the matching folder. Browsers sometimes rename a repeat download to
`GoogleService-Info (1).plist` or `google-services (1).json`; use the actual downloaded name in the
first argument.

```bash
cd ~/Projects/FullStackTodoApp
# Repeat this block once per environment, changing both the source name and the destination.
mv ~/Downloads/GoogleService-Info.plist firebase/development/GoogleService-Info.plist
mv ~/Downloads/google-services.json firebase/development/google-services.json
```

Then repeat for `staging` and `production`, for example:

```bash
cd ~/Projects/FullStackTodoApp
mv ~/Downloads/GoogleService-Info\ \(1\).plist firebase/staging/GoogleService-Info.plist
mv ~/Downloads/google-services\ \(1\).json firebase/staging/google-services.json
mv ~/Downloads/GoogleService-Info\ \(2\).plist firebase/production/GoogleService-Info.plist
mv ~/Downloads/google-services\ \(2\).json firebase/production/google-services.json
```

Write a short README so the next person knows which file belongs where:

```bash
cd ~/Projects/FullStackTodoApp
cat > firebase/README.md << 'EOF'
# Firebase config files

Each environment is a separate app registration inside the same Firebase project.

| Folder | Environment | iOS bundle ID / Android package |
| --- | --- | --- |
| `development/` | Dev | `com.example.fullstacktodo.dev` |
| `staging/` | Staging | `com.example.fullstacktodo.staging` |
| `production/` | Prod | `com.example.fullstacktodo` |

`app.config.js` reads `APP_ENV` and points `ios.googleServicesFile` and
`android.googleServicesFile` at the matching folder. Do not hand-copy these files into
`ios/` or `android/`; `npx expo prebuild` does that from the paths in `app.config.js`.

The values in these files identify the Firebase project and app. They are not a
server secret, but they are environment-specific: keep the three sets separate and
never point a production build at a development config file.
EOF
```

**Check:** `find firebase -type f | sort` lists three `.plist` files, three `.json` files and
`firebase/README.md`. In the Firebase console, each iOS app shows its bundle ID and each Android app
shows its package name.

---

### Walkthrough 3 — Install React Native Firebase, wire the config plugin, and inspect the native build

Install the app module first, then the services. The guide is written against the v27 modular API;
v26 removed the old namespaced API, so use the imports shown below, not `firebase.auth()` or
`firebase.firestore()` chaining:

```bash
cd ~/Projects/FullStackTodoApp
npx expo install @react-native-firebase/app
npx expo install @react-native-firebase/auth @react-native-firebase/firestore @react-native-firebase/messaging
npx expo install expo-build-properties
```

Record what resolved. These are the versions the rest of the module assumes:

```bash
cd ~/Projects/FullStackTodoApp
npm ls @react-native-firebase/app @react-native-firebase/auth @react-native-firebase/firestore @react-native-firebase/messaging
npx expo install --check
```

Create `app.config.js`. It reads `APP_ENV`, picks the matching identity and config files, and keeps
the rest of `app.json` intact. The two React Native Firebase plugins are the ones this module uses;
`@react-native-firebase/messaging` is installed for M10, but its push entitlements and plugin entry
belong to that module, so do not add it here yet. React Native Firebase v27 is SPM-only on iOS, which
is why `expo-build-properties` must set `useFrameworks` to `dynamic`:

```bash
cd ~/Projects/FullStackTodoApp
cat > app.config.js << 'EOF'
const base = require('./app.json');

const environments = {
  development: {
    name: 'Todo Dev',
    bundleId: 'com.example.fullstacktodo.dev',
    iosGoogleServicesFile: './firebase/development/GoogleService-Info.plist',
    androidGoogleServicesFile: './firebase/development/google-services.json',
  },
  staging: {
    name: 'Todo Staging',
    bundleId: 'com.example.fullstacktodo.staging',
    iosGoogleServicesFile: './firebase/staging/GoogleService-Info.plist',
    androidGoogleServicesFile: './firebase/staging/google-services.json',
  },
  production: {
    name: 'Todo',
    bundleId: 'com.example.fullstacktodo',
    iosGoogleServicesFile: './firebase/production/GoogleService-Info.plist',
    androidGoogleServicesFile: './firebase/production/google-services.json',
  },
};

const appEnv = process.env.APP_ENV ?? 'development';
const environment = environments[appEnv];

if (!environment) {
  throw new Error(
    `Unknown APP_ENV "${appEnv}". Use development, staging or production.`,
  );
}

module.exports = () => ({
  ...base.expo,
  name: environment.name,
  scheme: 'fullstacktodo',
  ios: {
    ...base.expo.ios,
    bundleIdentifier: environment.bundleId,
    googleServicesFile: environment.iosGoogleServicesFile,
  },
  android: {
    ...base.expo.android,
    package: environment.bundleId,
    googleServicesFile: environment.androidGoogleServicesFile,
  },
  plugins: [
    '@react-native-firebase/app',
    '@react-native-firebase/auth',
    ['expo-build-properties', { ios: { useFrameworks: 'dynamic' } }],
  ],
  extra: {
    ...(base.expo.extra ?? {}),
    appEnv,
  },
});
EOF
```

Create `eas.json` so each build profile injects the matching `APP_ENV`:

```bash
cd ~/Projects/FullStackTodoApp
cat > eas.json << 'EOF'
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "env": {
        "APP_ENV": "development"
      }
    },
    "preview": {
      "distribution": "internal",
      "env": {
        "APP_ENV": "staging"
      }
    },
    "production": {
      "autoIncrement": true,
      "env": {
        "APP_ENV": "production"
      }
    }
  },
  "submit": {
    "production": {}
  }
}
EOF
```

Generate the native projects for Dev and inspect the wiring. This is the "where do the files go"
part of the module:

```bash
cd ~/Projects/FullStackTodoApp
APP_ENV=development npx expo prebuild --clean
find ios -name GoogleService-Info.plist -print
find android -name google-services.json -print
grep -n "google-services" android/build.gradle android/app/build.gradle
grep -n "GoogleService-Info.plist" ios/*.xcodeproj/project.pbxproj
```

You should see the Dev plist under an `ios/` app folder, the Dev JSON at
`android/app/google-services.json`, a `com.google.gms.google-services` entry in both Gradle files,
and the plist referenced in the Xcode project file. The exact paths contain your app name and may
differ slightly between Expo SDK releases; what matters is that the file is inside the built app and
the Gradle plugin is applied.

Prove that the native folders are generated rather than committed:

```bash
cd ~/Projects/FullStackTodoApp
git status --short
git check-ignore -v ios android
```

`ios/` and `android/` should be ignored by the Expo template's `.gitignore`. If you edit them by hand,
the next `npx expo prebuild --clean` can overwrite the edit. The durable source of truth is
`app.config.js` plus the files under `firebase/`.

Build and install the Dev development client. If you already installed a development build before
adding React Native Firebase, uninstall it from the simulator/emulator first; otherwise it will not
contain the Firebase native modules and the app fails with `RNFBAppModule not found`.

```bash
cd ~/Projects/FullStackTodoApp
npx expo run:ios
```

```bash
cd ~/Projects/FullStackTodoApp
npx expo run:android
```

Start Metro in its own terminal and open the installed app:

```bash
cd ~/Projects/FullStackTodoApp
npx expo start --dev-client
```

**Check:** the app opens on iOS and Android and shows the blue "NativeWind is ready" text on a
light background. If it opens but the text is unstyled, the NativeWind Babel preset, Metro wrapper or
`global.css` import is missing. If the app crashes at launch with a missing `RNFBAppModule`, the binary
was built before the Firebase modules were installed; uninstall it and rebuild both platforms.

---

### Walkthrough 4 — Build the auth service, context and screens

Create the shared pieces first: an error mapper, the auth service, a context, and two small
components. The service is the only file that imports the Firebase auth module; screens go through
the service, matching the M05 boundary habit.

```bash
cd ~/Projects/FullStackTodoApp
cat > src/utils/authErrors.ts << 'EOF'
export function authErrorMessage(error: unknown): string {
  const code =
    typeof error === 'object' && error !== null && 'code' in error
      ? String((error as { code: unknown }).code)
      : '';

  switch (code) {
    case 'auth/email-already-in-use':
      return 'That email address is already registered. Sign in instead.';
    case 'auth/invalid-email':
      return 'Enter a valid email address.';
    case 'auth/weak-password':
      return 'Use at least 6 characters for the password.';
    case 'auth/invalid-credential':
    case 'auth/wrong-password':
    case 'auth/user-not-found':
      return 'Email or password is incorrect.';
    case 'auth/too-many-requests':
      return 'Too many attempts. Wait a minute and try again.';
    case 'auth/network-request-failed':
      return 'Network error. Check your connection and try again.';
    default:
      return 'Something went wrong. Try again.';
  }
}
EOF
cat > src/services/authService.ts << 'EOF'
import {
  createUserWithEmailAndPassword,
  getAuth,
  onAuthStateChanged,
  signInWithEmailAndPassword,
  signOut as firebaseSignOut,
  updateProfile,
  type User,
} from '@react-native-firebase/auth';

const auth = getAuth();

export function subscribeToAuthState(
  onChange: (user: User | null) => void,
): () => void {
  return onAuthStateChanged(auth, onChange);
}

export async function signUp(
  email: string,
  password: string,
  displayName: string,
): Promise<User> {
  const credential = await createUserWithEmailAndPassword(
    auth,
    email.trim(),
    password,
  );
  const name = displayName.trim();
  if (name) {
    await updateProfile(credential.user, { displayName: name });
  }
  return credential.user;
}

export async function signIn(email: string, password: string): Promise<User> {
  const credential = await signInWithEmailAndPassword(
    auth,
    email.trim(),
    password,
  );
  return credential.user;
}

export async function signOut(): Promise<void> {
  await firebaseSignOut(auth);
}

export function currentUserId(): string | null {
  return auth.currentUser?.uid ?? null;
}
EOF
cat > src/context/AuthContext.tsx << 'EOF'
import React, {
  createContext,
  useContext,
  useEffect,
  useMemo,
  useState,
  type ReactNode,
} from 'react';
import type { User } from '@react-native-firebase/auth';
import { subscribeToAuthState } from '../services/authService';

type AuthContextValue = {
  user: User | null;
  initializing: boolean;
};

const AuthContext = createContext<AuthContextValue | undefined>(undefined);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [initializing, setInitializing] = useState(true);

  useEffect(() => {
    const unsubscribe = subscribeToAuthState((nextUser) => {
      setUser(nextUser);
      setInitializing(false);
    });
    return unsubscribe;
  }, []);

  const value = useMemo(
    () => ({ user, initializing }),
    [user, initializing],
  );

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth(): AuthContextValue {
  const value = useContext(AuthContext);
  if (!value) {
    throw new Error('useAuth must be used inside AuthProvider');
  }
  return value;
}
EOF
cat > src/components/FormField.tsx << 'EOF'
import React from 'react';
import { Text, TextInput, View, type TextInputProps } from 'react-native';

type Props = TextInputProps & {
  label: string;
  error?: string;
};

export function FormField({ label, error, ...inputProps }: Props) {
  return (
    <View className="gap-2">
      <Text className="text-sm font-semibold text-slate-700">{label}</Text>
      <TextInput
        className="rounded-lg border border-slate-300 bg-white px-3 py-3 text-base text-slate-900"
        placeholderTextColor="#94a3b8"
        accessibilityLabel={label}
        {...inputProps}
      />
      {error ? (
        <Text accessibilityRole="alert" className="text-sm text-danger">
          {error}
        </Text>
      ) : null}
    </View>
  );
}
EOF
cat > src/components/PrimaryButton.tsx << 'EOF'
import React from 'react';
import { ActivityIndicator, Pressable, Text } from 'react-native';

type Props = {
  label: string;
  onPress: () => void;
  loading?: boolean;
  variant?: 'primary' | 'ghost';
};

export function PrimaryButton({
  label,
  onPress,
  loading = false,
  variant = 'primary',
}: Props) {
  const isGhost = variant === 'ghost';

  return (
    <Pressable
      accessibilityRole="button"
      accessibilityState={{ disabled: loading, busy: loading }}
      disabled={loading}
      onPress={onPress}
      className={
        isGhost
          ? 'items-center rounded-lg px-4 py-3'
          : 'items-center rounded-lg bg-primary px-4 py-3'
      }
      style={({ pressed }) => ({ opacity: pressed || loading ? 0.7 : 1 })}
    >
      {loading ? (
        <ActivityIndicator color={isGhost ? '#2563eb' : '#ffffff'} />
      ) : (
        <Text
          className={
            isGhost
              ? 'text-base font-semibold text-primary'
              : 'text-base font-semibold text-white'
          }
        >
          {label}
        </Text>
      )}
    </Pressable>
  );
}
EOF
```

Now the screens. Sign-in and sign-up share the same structure: local form state, a submit handler
that calls the service, an error message with `accessibilityRole="alert"`, and a keyboard-safe
layout.

```bash
cd ~/Projects/FullStackTodoApp
cat > src/screens/SignInScreen.tsx << 'EOF'
import React, { useState } from 'react';
import {
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Text,
  View,
} from 'react-native';
import type { NativeStackScreenProps } from '@react-navigation/native-stack';
import { FormField } from '../components/FormField';
import { PrimaryButton } from '../components/PrimaryButton';
import { signIn } from '../services/authService';
import { authErrorMessage } from '../utils/authErrors';
import type { RootStackParamList } from '../navigation/RootNavigator';

type Props = NativeStackScreenProps<RootStackParamList, 'SignIn'>;

export function SignInScreen({ navigation }: Props) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');
  const [submitting, setSubmitting] = useState(false);

  async function handleSubmit() {
    setError('');
    if (!email.trim() || !password) {
      setError('Enter your email and password.');
      return;
    }

    setSubmitting(true);
    try {
      await signIn(email, password);
    } catch (caught) {
      setError(authErrorMessage(caught));
    } finally {
      setSubmitting(false);
    }
  }

  return (
    <KeyboardAvoidingView
      className="flex-1 bg-slate-50"
      behavior={Platform.OS === 'ios' ? 'padding' : undefined}
    >
      <ScrollView
        contentContainerClassName="flex-grow justify-center gap-6 p-6"
        keyboardShouldPersistTaps="handled"
      >
        <View className="gap-2">
          <Text className="text-3xl font-bold text-slate-900">Welcome back</Text>
          <Text className="text-base text-slate-600">
            Sign in to see your to-dos.
          </Text>
        </View>

        <View className="gap-4">
          <FormField
            label="Email"
            value={email}
            onChangeText={setEmail}
            autoCapitalize="none"
            autoCorrect={false}
            keyboardType="email-address"
            textContentType="emailAddress"
            placeholder="you@example.com"
          />
          <FormField
            label="Password"
            value={password}
            onChangeText={setPassword}
            secureTextEntry
            textContentType="password"
            placeholder="Your password"
          />
          {error ? (
            <Text accessibilityRole="alert" className="text-sm text-danger">
              {error}
            </Text>
          ) : null}
          <PrimaryButton
            label="Sign in"
            onPress={handleSubmit}
            loading={submitting}
          />
        </View>

        <PrimaryButton
          label="Create an account"
          onPress={() => navigation.navigate('SignUp')}
          variant="ghost"
        />
      </ScrollView>
    </KeyboardAvoidingView>
  );
}
EOF
cat > src/screens/SignUpScreen.tsx << 'EOF'
import React, { useState } from 'react';
import {
  KeyboardAvoidingView,
  Platform,
  ScrollView,
  Text,
  View,
} from 'react-native';
import type { NativeStackScreenProps } from '@react-navigation/native-stack';
import { FormField } from '../components/FormField';
import { PrimaryButton } from '../components/PrimaryButton';
import { signUp } from '../services/authService';
import { authErrorMessage } from '../utils/authErrors';
import type { RootStackParamList } from '../navigation/RootNavigator';

type Props = NativeStackScreenProps<RootStackParamList, 'SignUp'>;

export function SignUpScreen({ navigation }: Props) {
  const [displayName, setDisplayName] = useState('');
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [confirmPassword, setConfirmPassword] = useState('');
  const [error, setError] = useState('');
  const [submitting, setSubmitting] = useState(false);

  async function handleSubmit() {
    setError('');
    if (!displayName.trim()) {
      setError('Enter a name so your to-dos have an owner.');
      return;
    }
    if (!email.trim()) {
      setError('Enter an email address.');
      return;
    }
    if (password.length < 6) {
      setError('Use at least 6 characters for the password.');
      return;
    }
    if (password !== confirmPassword) {
      setError('The two passwords do not match.');
      return;
    }

    setSubmitting(true);
    try {
      await signUp(email, password, displayName);
    } catch (caught) {
      setError(authErrorMessage(caught));
    } finally {
      setSubmitting(false);
    }
  }

  return (
    <KeyboardAvoidingView
      className="flex-1 bg-slate-50"
      behavior={Platform.OS === 'ios' ? 'padding' : undefined}
    >
      <ScrollView
        contentContainerClassName="flex-grow justify-center gap-6 p-6"
        keyboardShouldPersistTaps="handled"
      >
        <View className="gap-2">
          <Text className="text-3xl font-bold text-slate-900">
            Create your account
          </Text>
          <Text className="text-base text-slate-600">
            Your to-dos stay private to this account.
          </Text>
        </View>

        <View className="gap-4">
          <FormField
            label="Name"
            value={displayName}
            onChangeText={setDisplayName}
            autoCapitalize="words"
            textContentType="name"
            placeholder="Ada Lovelace"
          />
          <FormField
            label="Email"
            value={email}
            onChangeText={setEmail}
            autoCapitalize="none"
            autoCorrect={false}
            keyboardType="email-address"
            textContentType="emailAddress"
            placeholder="you@example.com"
          />
          <FormField
            label="Password"
            value={password}
            onChangeText={setPassword}
            secureTextEntry
            textContentType="newPassword"
            placeholder="At least 6 characters"
          />
          <FormField
            label="Confirm password"
            value={confirmPassword}
            onChangeText={setConfirmPassword}
            secureTextEntry
            textContentType="newPassword"
            placeholder="Repeat the password"
          />
          {error ? (
            <Text accessibilityRole="alert" className="text-sm text-danger">
              {error}
            </Text>
          ) : null}
          <PrimaryButton
            label="Create account"
            onPress={handleSubmit}
            loading={submitting}
          />
        </View>

        <PrimaryButton
          label="I already have an account"
          onPress={() => navigation.navigate('SignIn')}
          variant="ghost"
        />
      </ScrollView>
    </KeyboardAvoidingView>
  );
}
EOF
cat > src/screens/TodoListScreen.tsx << 'EOF'
import React from 'react';
import { Text, View } from 'react-native';
import { PrimaryButton } from '../components/PrimaryButton';
import { useAuth } from '../context/AuthContext';
import { signOut } from '../services/authService';

export function TodoListScreen() {
  const { user } = useAuth();

  return (
    <View className="flex-1 gap-6 bg-slate-50 p-6 pt-16">
      <View className="gap-1">
        <Text className="text-3xl font-bold text-slate-900">Your to-dos</Text>
        <Text className="text-sm text-slate-600">
          {user?.email ?? 'Signed in'}
        </Text>
      </View>
      <Text className="text-base text-slate-700">
        The to-do list lands in Walkthrough 5. For now, prove the auth session
        works: sign out, sign back in, then relaunch the app.
      </Text>
      <PrimaryButton
        label="Sign out"
        onPress={() => {
          void signOut();
        }}
        variant="ghost"
      />
    </View>
  );
}
EOF
```

The root navigator waits for the first auth event, then chooses the stack. The param list is exported
so the screens get typed navigation:

```bash
cd ~/Projects/FullStackTodoApp
cat > src/navigation/RootNavigator.tsx << 'EOF'
import React from 'react';
import { ActivityIndicator, View } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { useAuth } from '../context/AuthContext';
import { SignInScreen } from '../screens/SignInScreen';
import { SignUpScreen } from '../screens/SignUpScreen';
import { TodoListScreen } from '../screens/TodoListScreen';

export type RootStackParamList = {
  SignIn: undefined;
  SignUp: undefined;
  Todos: undefined;
};

const Stack = createNativeStackNavigator<RootStackParamList>();

export function RootNavigator() {
  const { user, initializing } = useAuth();

  if (initializing) {
    return (
      <View className="flex-1 items-center justify-center bg-slate-50">
        <ActivityIndicator size="large" color="#2563eb" />
      </View>
    );
  }

  return (
    <NavigationContainer>
      <Stack.Navigator screenOptions={{ headerShown: false }}>
        {user ? (
          <Stack.Screen name="Todos" component={TodoListScreen} />
        ) : (
          <>
            <Stack.Screen name="SignIn" component={SignInScreen} />
            <Stack.Screen name="SignUp" component={SignUpScreen} />
          </>
        )}
      </Stack.Navigator>
    </NavigationContainer>
  );
}
EOF
cat > App.tsx << 'EOF'
import './global.css';
import React from 'react';
import { AuthProvider } from './src/context/AuthContext';
import { RootNavigator } from './src/navigation/RootNavigator';

export default function App() {
  return (
    <AuthProvider>
      <RootNavigator />
    </AuthProvider>
  );
}
EOF
```

These auth screens and the navigator are JavaScript-only changes. If your installed development
build already contains the Firebase modules from Walkthrough 3, a reload is enough; `npx expo run:*`
also rebuilds and relaunches, which is the safest way to confirm a clean binary on both platforms:

```bash
cd ~/Projects/FullStackTodoApp
npx tsc --noEmit
npx expo run:ios
```

```bash
cd ~/Projects/FullStackTodoApp
npx expo run:android
```

Test the flow on both platforms:

1. Create account A (`alice+dev@example.com`, password at least 6 characters). The app should switch
   straight to the Todos screen.
2. Sign out. The app should return to the sign-in screen.
3. Sign in as A again; A's session should survive a force-quit and relaunch.
4. Create account B (`bob+dev@example.com`). Sign out and back in as each account.
5. Try a duplicate email, a short password, and a wrong password. Each should show the mapped error,
   not a red screen.
6. Open Firebase console → Authentication → Users. Both accounts should be listed with their uids.

**Check:** auth works on iOS and Android; the session persists across relaunch; the four error cases
show readable messages; the console lists both users.

---

### Walkthrough 5 — Design the Firestore model, add the to-do service, and deploy the starter rule

The data model is `users/{userId}/todos/{todoId}`. Create the type first, then the service. The
service is the only file that imports the Firestore module; the screen calls the service.

```bash
cd ~/Projects/FullStackTodoApp
cat > src/types/todo.ts << 'EOF'
export type Todo = {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date | null;
  updatedAt: Date | null;
};
EOF
cat > src/services/todoService.ts << 'EOF'
import {
  addDoc,
  collection,
  getFirestore,
  getDocs,
  orderBy,
  query,
  serverTimestamp,
} from '@react-native-firebase/firestore';
import type { Todo } from '../types/todo';

const db = getFirestore();

function toDate(value: unknown): Date | null {
  if (
    value &&
    typeof value === 'object' &&
    'toDate' in value &&
    typeof (value as { toDate: unknown }).toDate === 'function'
  ) {
    return (value as { toDate: () => Date }).toDate();
  }
  return null;
}

export function todosCollection(uid: string) {
  return collection(db, 'users', uid, 'todos');
}

export async function listTodos(uid: string): Promise<Todo[]> {
  const snapshot = await getDocs(
    query(todosCollection(uid), orderBy('createdAt', 'desc')),
  );

  return snapshot.docs.map((document) => {
    const data = document.data();
    return {
      id: document.id,
      title: String(data.title ?? ''),
      completed: Boolean(data.completed),
      createdAt: toDate(data.createdAt),
      updatedAt: toDate(data.updatedAt),
    };
  });
}

export async function createTodo(uid: string, title: string): Promise<void> {
  const trimmed = title.trim();
  if (!trimmed) {
    throw new Error('A to-do needs a title.');
  }

  await addDoc(todosCollection(uid), {
    title: trimmed,
    completed: false,
    createdAt: serverTimestamp(),
    updatedAt: serverTimestamp(),
  });
}
EOF
```

Replace the placeholder Todos screen with the real list and add form:

```bash
cd ~/Projects/FullStackTodoApp
cat > src/screens/TodoListScreen.tsx << 'EOF'
import React, { useCallback, useEffect, useState } from 'react';
import { FlatList, Text, View } from 'react-native';
import { FormField } from '../components/FormField';
import { PrimaryButton } from '../components/PrimaryButton';
import { useAuth } from '../context/AuthContext';
import { createTodo, listTodos } from '../services/todoService';
import { signOut } from '../services/authService';
import type { Todo } from '../types/todo';

export function TodoListScreen() {
  const { user } = useAuth();
  const [title, setTitle] = useState('');
  const [todos, setTodos] = useState<Todo[]>([]);
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(true);
  const [saving, setSaving] = useState(false);

  const load = useCallback(async () => {
    if (!user) {
      return;
    }
    setLoading(true);
    setError('');
    try {
      setTodos(await listTodos(user.uid));
    } catch {
      setError('Could not load your to-dos. Check your connection and rules.');
    } finally {
      setLoading(false);
    }
  }, [user]);

  useEffect(() => {
    void load();
  }, [load]);

  async function handleAdd() {
    if (!user || !title.trim()) {
      return;
    }
    setSaving(true);
    setError('');
    try {
      await createTodo(user.uid, title);
      setTitle('');
      await load();
    } catch {
      setError('Could not add the to-do. Check your connection and rules.');
    } finally {
      setSaving(false);
    }
  }

  return (
    <View className="flex-1 gap-4 bg-slate-50 p-6 pt-16">
      <View className="gap-1">
        <Text className="text-3xl font-bold text-slate-900">Your to-dos</Text>
        <Text className="text-sm text-slate-600">{user?.email ?? 'Signed in'}</Text>
      </View>

      <View className="gap-3 rounded-xl bg-white p-4">
        <FormField
          label="New to-do"
          value={title}
          onChangeText={setTitle}
          placeholder="Ship the rules test"
          returnKeyType="done"
          onSubmitEditing={handleAdd}
        />
        <PrimaryButton
          label="Add to-do"
          onPress={handleAdd}
          loading={saving}
        />
      </View>

      {error ? (
        <Text accessibilityRole="alert" className="text-sm text-danger">
          {error}
        </Text>
      ) : null}

      {loading ? (
        <Text className="text-base text-slate-600">Loading…</Text>
      ) : (
        <FlatList
          data={todos}
          keyExtractor={(item) => item.id}
          contentContainerStyle={{ gap: 8 }}
          ListEmptyComponent={
            <Text className="text-base text-slate-600">
              No to-dos yet. Add the first one above.
            </Text>
          }
          renderItem={({ item }) => (
            <View className="rounded-lg bg-white p-4">
              <Text className="text-base font-medium text-slate-900">
                {item.title}
              </Text>
              <Text className="text-sm text-slate-500">
                {item.completed ? 'Done' : 'Open'}
              </Text>
            </View>
          )}
        />
      )}

      <PrimaryButton
        label="Sign out"
        onPress={() => {
          void signOut();
        }}
        variant="ghost"
      />
    </View>
  );
}
EOF
```

Now deploy the starter rule that the brief calls out: any signed-in user may touch anything. This is
deliberately unsafe; do it only in your personal training project, and tighten it in the next
walkthrough in the same session. The next walkthrough writes a test that fails against it, then
tightens it.

```bash
cd ~/Projects/FullStackTodoApp
cat > firestore.rules << 'EOF'
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
EOF
cat > firebase.json << 'EOF'
{
  "firestore": {
    "rules": "firestore.rules"
  },
  "emulators": {
    "firestore": {
      "port": 8080
    },
    "ui": {
      "enabled": false
    }
  }
}
EOF
```

Install the Firebase CLI as a dev dependency, sign in, select the project, and deploy the rule:

```bash
cd ~/Projects/FullStackTodoApp
npm install --save-dev firebase-tools
npx firebase login
npx firebase use --add
npx firebase deploy --only firestore:rules
```

`firebase use --add` asks you to pick the project you created and to name the alias; choose
`default`. If you prefer a non-interactive command, `npx firebase use <your-project-id>` works after
login.

Rebuild the app only if the JavaScript bundle was not refreshed by Fast Refresh; the service and
screen are JavaScript changes, so a reload is usually enough. Add two to-dos as account A, sign out,
sign in as B, and add one. Then open Firestore in the console:

```text
users/<A uid>/todos/<A todo id>
users/<B uid>/todos/<B todo id>
```

**Check:** both platforms can add and list to-dos; the console shows each todo under the signed-in
user's uid, not in a shared top-level collection; the list is empty for a new account.

---

### Walkthrough 6 — Prove the rule fails, then tighten it

The rule you deployed in Walkthrough 5 is the unsafe starter rule. The proof is a test that asserts
user B cannot read or write user A's document. Against the loose rule, that assertion fails; after
the fix, it passes.

Check your tool versions first. `@firebase/rules-unit-testing@6` declares Node 24.12 or newer, so
`node -v` should print `v24.12.0` or later, and the Firestore emulator needs Java 11 or newer
(`java -version`). Then install the test dependencies. `@firebase/rules-unit-testing@6` requires the
web SDK's `firebase@13` package for its test API; keep both in `devDependencies`, not in the app
bundle:

```bash
cd ~/Projects/FullStackTodoApp
node -v
java -version
npm install --save-dev firebase@13 @firebase/rules-unit-testing@6
```

Create the test. It seeds user A's document with rules disabled (the only way to create data that the
current rule would not let B write), then makes requests as user A, user B and a signed-out user:

```bash
cd ~/Projects/FullStackTodoApp
cat > tests/firestore.rules.test.mjs << 'EOF'
import { readFileSync } from 'node:fs';
import { after, before, test } from 'node:test';
import {
  assertFails,
  assertSucceeds,
  initializeTestEnvironment,
} from '@firebase/rules-unit-testing';
import { doc, getDoc, setDoc } from 'firebase/firestore';

let testEnv;

before(async () => {
  testEnv = await initializeTestEnvironment({
    projectId: 'demo-m06-todo',
    firestore: {
      rules: readFileSync(new URL('../firestore.rules', import.meta.url), 'utf8'),
      host: '127.0.0.1',
      port: 8080,
    },
  });

  await testEnv.withSecurityRulesDisabled(async (context) => {
    await setDoc(doc(context.firestore(), 'users', 'user-a', 'todos', 'todo-a'), {
      title: 'User A private todo',
      completed: false,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
  });
});

after(async () => {
  await testEnv?.cleanup();
});

test('user B cannot read user A todo', async () => {
  const userB = testEnv.authenticatedContext('user-b').firestore();
  await assertFails(getDoc(doc(userB, 'users', 'user-a', 'todos', 'todo-a')));
});

test('user B cannot write to user A todo', async () => {
  const userB = testEnv.authenticatedContext('user-b').firestore();
  await assertFails(
    setDoc(doc(userB, 'users', 'user-a', 'todos', 'todo-hijack'), {
      title: 'User B was here',
      completed: false,
      createdAt: new Date(),
      updatedAt: new Date(),
    }),
  );
});

test('user A can read and write own todos', async () => {
  const userA = testEnv.authenticatedContext('user-a').firestore();
  await assertSucceeds(
    getDoc(doc(userA, 'users', 'user-a', 'todos', 'todo-a')),
  );
  await assertSucceeds(
    setDoc(doc(userA, 'users', 'user-a', 'todos', 'todo-b'), {
      title: 'User A second todo',
      completed: false,
      createdAt: new Date(),
      updatedAt: new Date(),
    }),
  );
});

test('signed-out user cannot read a todo', async () => {
  const anon = testEnv.unauthenticatedContext().firestore();
  await assertFails(getDoc(doc(anon, 'users', 'user-a', 'todos', 'todo-a')));
});
EOF
```

Run the test against the loose rule. `emulators:exec` starts Firestore, runs the test, and shuts the
emulator down again. The `demo-` project id is a local-only id; it does not need to exist in Firebase:

```bash
cd ~/Projects/FullStackTodoApp
npx firebase emulators:exec --only firestore --project demo-m06-todo "node --test tests/firestore.rules.test.mjs"
```

Expect the two cross-user tests to **fail** because the loose rule allows any signed-in user to read
and write anything. The own-data and signed-out tests should pass. Save the output; it is the "before"
half of the checkpoint evidence.

Now replace the rule with the locked-down version. The auth check is explicit, and the catch-all
denies anything that does not match the per-user path:

```bash
cd ~/Projects/FullStackTodoApp
cat > firestore.rules << 'EOF'
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/todos/{todoId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    match /{document=**} {
      allow read, write: if false;
    }
  }
}
EOF
npx firebase deploy --only firestore:rules
```

Re-run the same test command:

```bash
cd ~/Projects/FullStackTodoApp
npx firebase emulators:exec --only firestore --project demo-m06-todo "node --test tests/firestore.rules.test.mjs"
```

**Check:** all four tests pass. The two cross-user tests now fail closed; user A still reads and
writes their own documents; a signed-out user is denied.

If you want the manual two-account proof as well, use the console's Rules Playground:

1. Firebase console → Firestore Database → Rules → Rules Playground.
2. Simulate an authenticated user with uid `user-b`; location `/users/user-a/todos/todo-a`;
   operation `get`; Run. It should be denied after the fix (and allowed before it).
3. Simulate no authentication and repeat. It should be denied.
4. Simulate uid `user-a` and repeat. It should be allowed.

The playground is a quick confirmation; the emulator test is the reproducible artifact because it
lives in the repo and runs the same way every time.

---

### Walkthrough 7 — Prove the environments and capture the checkpoint

Confirm that `APP_ENV` changes the identity and the config-file path without building all three
native apps. `expo config --type public` prints the resolved config:

```bash
cd ~/Projects/FullStackTodoApp
APP_ENV=development npx expo config --type public | grep -E "name|bundleIdentifier|package|googleServicesFile"
APP_ENV=staging npx expo config --type public | grep -E "name|bundleIdentifier|package|googleServicesFile"
APP_ENV=production npx expo config --type public | grep -E "name|bundleIdentifier|package|googleServicesFile"
```

Each run should show a different name, bundle ID/package and `firebase/<env>/...` path. The Dev
prebuild from Walkthrough 3 is the one you inspect locally; Staging and Prod are produced by EAS with
the matching profile:

```bash
cd ~/Projects/FullStackTodoApp
npx eas-cli login
npx eas-cli init
npx eas-cli build --profile development --platform ios
npx eas-cli build --profile preview --platform android
npx eas-cli build --profile production --platform all
```

If the cohort is short on build minutes, build one platform per profile and record which ones you
actually ran. Do not claim a profile you did not build.

Create the checkpoint evidence file with the real results. Replace the angle-bracket placeholders; do
not leave them in your submission:

```bash
cd ~/Projects/FullStackTodoApp
cat > docs/evidence/m06-checkpoint.md << 'EOF'
# M06 — Firebase checkpoint evidence

- Date: <YYYY-MM-DD>
- Firebase project: <project id>
- App registrations: Dev / Staging / Prod
- React Native Firebase version: <version from npm ls>
- Firestore rules file: `firestore.rules`

## Auth matrix

| Check | iOS | Android |
| --- | --- | --- |
| Sign up as account A | <pass/fail + note> | <pass/fail + note> |
| Sign out returns to auth stack | <pass/fail> | <pass/fail> |
| Sign in as account A | <pass/fail> | <pass/fail> |
| Session survives force-quit and relaunch | <pass/fail> | <pass/fail> |
| Sign up / sign in as account B | <pass/fail> | <pass/fail> |
| Duplicate email shows mapped error | <pass/fail> | <pass/fail> |
| Short password shows mapped error | <pass/fail> | <pass/fail> |
| Wrong password shows mapped error | <pass/fail> | <pass/fail> |

## Native config verification

- `find ios -name GoogleService-Info.plist`:
  <paste the Dev path>
- `find android -name google-services.json`:
  <paste the Dev path>
- `grep -n "google-services" android/build.gradle android/app/build.gradle`:
  <paste the two matching lines>
- `git check-ignore -v ios android`:
  <paste the two ignore rules>

## Environment wiring

- `APP_ENV=development`: <name / bundle id / config path>
- `APP_ENV=staging`: <name / bundle id / config path>
- `APP_ENV=production`: <name / bundle id / config path>

## Rules test — before the fix

Command:
`npx firebase emulators:exec --only firestore --project demo-m06-todo "node --test tests/firestore.rules.test.mjs"`

Result: <paste the failing summary; the two cross-user tests must be the failures>

## Rules test — after the fix

Result: <paste the passing summary; all four tests pass>

## Manual playground check (optional)

- uid `user-b`, `get /users/user-a/todos/todo-a`: <denied>
- unauthenticated, `get /users/user-a/todos/todo-a`: <denied>
- uid `user-a`, `get /users/user-a/todos/todo-a`: <allowed>

## Quality gates

- `npx tsc --noEmit`: <pass/fail>
- `npx expo-doctor`: <pass/fail>
- `npx expo install --check`: <pass/fail>
EOF
```

Run the final checks:

```bash
cd ~/Projects/FullStackTodoApp
npx tsc --noEmit
npx expo-doctor
npx expo install --check
```

**Check:** all checks pass; the evidence file contains real output, not placeholders; the rules test
output shows the failing run before the fix and the passing run after it; auth works on both
platforms.

---

## What This Walkthrough Showed You

- Why React Native Firebase needs a native build, and why the config files and Gradle/Xcode wiring are
  part of the installation rather than an optional extra.
- How one Firebase project holds three app registrations, and how `APP_ENV` plus `eas.json` selects
  the matching identity and `firebase/<env>/` config files.
- How `onAuthStateChanged` and an initialising state drive the signed-out/signed-in navigator without
  a manual navigation call after sign-out.
- How `users/{uid}/todos/{todoId}` makes the user the owner in the path, so a writable `ownerId`
  cannot be spoofed.
- Why the starter rule (`request.auth != null`) is unsafe: it lets any signed-in user read and write
  every document.
- How the emulator and `@firebase/rules-unit-testing` turn a rule into a failing-then-passing test,
  including the own-data and signed-out cases.
- How to capture both platforms, the native config paths, the environment branch and the two rules
  runs in one evidence file.

---

## EXERCISEs

1. **Show the catch-all is not harmless.** Temporarily add a second `match /{document=**}` block after
   the per-user rule with `allow read: if request.auth != null;`. Re-run the rules test. Which
   assertion changes, and why does Firestore allow the request even though the per-user rule is
   stricter? Remove the block and confirm the test passes again.
2. **Prove the path owns the data.** Add a temporary `ownerId` field to a to-do from user A, then try
   to write a document at `users/user-b/todos/todo-a` as user A. The path rule should deny it even
   though the data says user A. Record the error code and explain why the field did not help.
3. **Break the environment wiring on purpose.** Point `APP_ENV=staging` at the development
   `GoogleService-Info.plist`, run `APP_ENV=staging npx expo config --type public`, and compare the
   bundle ID with the plist's `BUNDLE_ID`. Then restore the correct path. What would the native SDK do
   if the bundle ID and config file disagreed?
4. **Test a query, not just a document.** As user B, attempt to read the collection
   `users/user-a/todos`. The rule should deny the whole query. Explain why a rules failure is not the
   same as an empty result, and why the app's own query is safe because it always uses the signed-in
   uid.
5. **Add a validation rule to the tighten step.** Require `request.resource.data.title` to be a string
   of at most 200 characters on create and update. Add a test that writes a 201-character title and
   expects `assertFails`. Re-run the suite. Which existing test, if any, needed a change?
6. **Compare the two models.** Write a short table comparing `users/{uid}/todos/{todoId}` with a
   top-level `todos/{todoId}` that stores `ownerId`. Cover rule complexity, query shape, sharing a
   list with another user, and what happens when a user is deleted. Put the table in your write-up's
   "Why it's built this way" section or in `docs/evidence/`.

---

## Self-Check

Answer these in your own words before checking the Appendix.

1. Why can the same React Native JavaScript run in Expo Go and fail the moment it calls Firebase, and
   what has to be inside a development build that Expo Go does not have?
2. Walk through what happens from `signOut()` to the sign-in screen appearing. Which function fires,
   which state changes, and why is the initialising state necessary on a cold start?
3. Why does `users/{uid}/todos/{todoId}` make the security rule simpler than a top-level `todos`
   collection with an `ownerId` field? What does the subcollection make harder later?
4. A signed-in user is allowed by one `match` block and denied by the catch-all's condition. How do
   Firestore rules combine those statements, and why does the loose starter rule let user B read user
   A's document?
5. What is the difference between a rule and a query filter? Why does a denied query fail instead of
   returning only the documents the user is allowed to see?

### Understanding Checklist

- [ ] I can explain the native dependency in one paragraph and name the file or plugin that puts
      Firebase into each platform.
- [ ] I can trace sign-out from the button press through the auth listener to the navigator switch,
      and explain the initialising state.
- [ ] I can justify the subcollection model and name one future requirement it would make harder.
- [ ] I can explain how matching `allow` statements combine and why the loose starter rule let user
      B read user A's document.
- [ ] I can explain why a denied query fails rather than returning only the allowed documents, and
      why the app scopes its query to the signed-in uid.

---

## Module Deliverable

The `FullStackTodoApp` is connected to your own Firebase project through Dev, Staging and Prod app
registrations. Email/password sign-up, sign-in and sign-out work on both iOS and Android, the session
survives a relaunch, and to-dos are stored under `users/{uid}/todos/{todoId}`. `firestore.rules`
allows each signed-in user to read and write only their own to-dos and denies everything else. The
rules test in `tests/firestore.rules.test.mjs` fails against the loose starter rule and passes
against the tightened rule, and `docs/evidence/m06-checkpoint.md` records the auth matrix, the native
config paths, the environment branch and both test runs.

---

## Appendix — Self-Check Answers

1. **Expo Go vs a Firebase build.** Expo Go is a fixed binary with a fixed set of native modules.
   Firebase's native iOS and Android SDKs are not in that set, so the JavaScript can load but the
   first `getAuth()` or Firestore call fails because the native module is missing. A development
   build contains the native modules, the platform config file and the Gradle/Xcode wiring declared
   by your project; Metro only serves JavaScript into it. That is why adding React Native Firebase
   requires `npx expo prebuild` and `npx expo run:*`, not just an npm install.
2. **Sign-out to sign-in.** Pressing Sign out calls `signOut(getAuth())`. The native SDK clears the
   persisted session, then `onAuthStateChanged` fires with `null`. `AuthContext` stores `null`, and
   `RootNavigator` renders the signed-out stack. On a cold start the listener has not fired yet, so
   `initializing` is `true` and the app shows a spinner; without it, a returning user would briefly
   see the sign-in screen before the restored session arrives.
3. **Path vs field.** The per-user path gives the rule a path variable (`userId`) to compare with
   `request.auth.uid`; there is no writable owner field to spoof or change. A top-level collection
   with `ownerId` needs the rule to inspect data, and a client can try to write a different owner.
   The subcollection makes sharing harder: a shared list would need a separate membership document
   or a different top-level model, because the path is private by construction. Deleting the user
   document also does not delete the subcollection automatically; that is a cleanup job.
4. **Rule combination.** Multiple matching `allow` statements are OR-ed; a request is allowed if any
   matching statement allows it. The starter rule's catch-all `allow read, write: if request.auth !=
   null` matches every path and allows every signed-in request, including user B reading
   `/users/user-a/todos/todo-a`. Tightening replaces that catch-all with `if false`, so the specific
   per-user rule is the only way in.
5. **Rules vs filters.** A rule is an authorisation decision on the request; a query filter narrows
   the result set in the database. Firestore evaluates the rule against the query and denies the
   whole query if it could return a document the rule forbids; it does not silently drop that
   document. That is why the app queries `users/<signed-in uid>/todos` rather than a global
   `todos` collection filtered by an owner field.
