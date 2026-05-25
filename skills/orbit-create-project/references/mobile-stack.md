# Mobile Stack — Expo + React Native + Supabase

## Goal

A running Expo (React Native) app with:

- TypeScript + `expo-router` (file-based navigation).
- NativeWind for Tailwind styling on native (shadcn-style components via `react-native-reusables` when feasible).
- Supabase as the backend/database, with **Google** sign-in via `@react-native-google-signin/google-signin` + `supabase.auth.signInWithIdToken`.
- A Hello-World screen reflecting the project's essence and showing the signed-in user (or a Sign-in-with-Google button).

**The user must end with `npx expo start` running and the app loadable in Expo Go or a simulator.**

## When to use this file

Loaded when the user picked **Mobile** in Step 2 of `SKILL.md`. If they also opted into the Convex backend (instead of Supabase), this file still owns the **frontend/Expo** parts — read [web-stack.md](web-stack.md) for the **Convex + better-auth + Resend** backend pieces.

## Why this stack

Expo is the standard for serious React Native — config-driven, EAS for builds, OTA updates, and excellent DX with AI tooling. Supabase is the simplest credible mobile backend: hosted Postgres with auth, storage, realtime, and an MCP server that lets Claude inspect schemas without leaving the editor. NativeWind brings Tailwind to native, and `react-native-reusables` provides shadcn-style components that work on RN.

## Pre-flight checks

1. Confirm essence + project name from Step 1.
2. Node 20+, a package manager.
3. **Expo CLI** is now bundled — no global install needed (`npx expo` works).
4. Ask the user upfront:
   - "Will you test on iOS simulator, Android emulator, or Expo Go on a physical device?" (Affects later instructions but doesn't block.)
   - "Do you have a Supabase project already, or do you want me to walk you through creating one?"
   - "Do you have Google OAuth credentials (Web Client ID for Supabase, iOS Client ID and/or Android Client ID with SHA-1 for the native flow)?"

Don't block yet; flag.

## Step 1 — Scaffold

Spawn `explore-docs` to confirm the current `create-expo-app` template (Expo moves fast; SDK 55+ as of early 2026):

> Using Context7 MCP, fetch current `create-expo-app` docs. I need the exact command to create a new Expo app with TypeScript, expo-router file-based routing, and the latest SDK template. Return only the final command. Under 80 words.

Typical command:

```bash
npx create-expo-app@latest <project-name> --template default
cd <project-name>
```

The `default` template ships with `expo-router`, TypeScript, and a tab navigator example. Boot once to confirm:

```bash
npx expo start
```

Then **strip the example screens** — Orbit doesn't ship "tabs(home)/explore" scaffolding by default. Keep only `app/_layout.tsx` and replace `app/index.tsx` with the Hello-World we'll write in Step 6.

## Step 2 — Clean structure

See [project-structure.md](project-structure.md). Mobile target tree:

```
<project-name>/
├── app/                       # expo-router file-routed screens
│   ├── _layout.tsx            # root layout, providers, theme
│   ├── index.tsx              # Hello World (essence-aware, gated by auth)
│   └── (auth)/
│       └── sign-in.tsx        # Google sign-in screen
├── src/
│   ├── components/ui/         # shadcn-style RN components
│   ├── lib/
│   │   ├── supabase.ts        # Supabase client
│   │   └── auth.ts            # signInWithGoogle helper
│   └── styles/global.css      # Tailwind base for NativeWind
├── assets/
├── .env.local
├── .env.example
├── app.json
├── babel.config.js
├── tailwind.config.js
├── metro.config.js
└── README.md
```

Don't add `src/features/`, `src/services/` etc. until they have real code.

## Step 3 — NativeWind + Tailwind

Spawn `explore-docs` for the **current** NativeWind v4 install steps — they have changed multiple times. Typical:

```bash
npm install nativewind react-native-reanimated react-native-safe-area-context
npm install -D tailwindcss@^3 prettier-plugin-tailwindcss
npx tailwindcss init
```

Configure `tailwind.config.js`:

```js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./app/**/*.{ts,tsx}", "./src/**/*.{ts,tsx}"],
  presets: [require("nativewind/preset")],
  theme: { extend: {} },
  plugins: [],
};
```

Create `src/styles/global.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Update `app/_layout.tsx` to import `../src/styles/global.css` and follow the **current** NativeWind babel/metro setup the docs return.

### Optional: shadcn-style components on native

If the user said "yes" to shadcn on mobile, install `react-native-reusables` and run its CLI to copy `Button`, `Card`, etc. into `src/components/ui/`. Don't promise full shadcn parity — RN has constraints.

## Step 4 — Supabase

```bash
npm install @supabase/supabase-js @react-native-async-storage/async-storage react-native-url-polyfill
```

Create `src/lib/supabase.ts`:

```ts
import "react-native-url-polyfill/auto";
import AsyncStorage from "@react-native-async-storage/async-storage";
import { createClient } from "@supabase/supabase-js";

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false, // we handle redirects natively
  },
});
```

Ask the user for their Supabase URL and anon key (Project Settings → API). Put them in `.env.local`:

```
EXPO_PUBLIC_SUPABASE_URL=https://<ref>.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=<anon-key>
```

If the user doesn't have a Supabase project yet, link them to `https://supabase.com/dashboard` and pause until they have the URL + anon key.

### Enable Google in Supabase

Tell the user: in the Supabase dashboard → Authentication → Providers → Google, enable it and paste the **Web Client ID** + **Client Secret** from Google Cloud. Set the authorized redirect URL to `<supabase-url>/auth/v1/callback`.

## Step 5 — Google sign-in (native)

Install:

```bash
npx expo install @react-native-google-signin/google-signin
```

This is a config plugin — add it to `app.json`:

```json
{
  "expo": {
    "plugins": [
      [
        "@react-native-google-signin/google-signin",
        { "iosUrlScheme": "com.googleusercontent.apps.<reversed-ios-client-id>" }
      ]
    ]
  }
}
```

Create `src/lib/auth.ts`:

```ts
import { GoogleSignin } from "@react-native-google-signin/google-signin";
import { supabase } from "./supabase";

GoogleSignin.configure({
  webClientId: process.env.EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID!,
  iosClientId: process.env.EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID,
});

export async function signInWithGoogle() {
  await GoogleSignin.hasPlayServices();
  const response = await GoogleSignin.signIn();
  const idToken = response?.data?.idToken;
  if (!idToken) throw new Error("Google sign-in did not return an ID token");

  const { data, error } = await supabase.auth.signInWithIdToken({
    provider: "google",
    token: idToken,
  });
  if (error) throw error;
  return data.session;
}

export async function signOut() {
  await GoogleSignin.signOut();
  await supabase.auth.signOut();
}
```

Add to `.env.local`:

```
EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID=...      # from Google Cloud (used by Supabase too)
EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID=...      # for iOS native flow
```

**Pause here.** Ask the user for:

- iOS Client ID (and reversed scheme for `iosUrlScheme`).
- Android Client ID with SHA-1 fingerprint (if Android).
- Web Client ID (the one configured in Supabase).

Link them to:

- https://console.cloud.google.com/apis/credentials
- https://supabase.com/docs/guides/auth/social-login/auth-google#expo-react-native

Do not proceed with placeholder secrets.

## Step 6 — Hello World screen + auth gate

`app/_layout.tsx` (providers + global CSS import):

```tsx
import "../src/styles/global.css";
import { Stack } from "expo-router";

export default function RootLayout() {
  return <Stack screenOptions={{ headerShown: false }} />;
}
```

`app/index.tsx`:

```tsx
import { useEffect, useState } from "react";
import { View, Text } from "react-native";
import { Redirect } from "expo-router";
import { supabase } from "../src/lib/supabase";
import { signOut } from "../src/lib/auth";
import type { Session } from "@supabase/supabase-js";

export default function Home() {
  const [session, setSession] = useState<Session | null | undefined>(undefined);

  useEffect(() => {
    supabase.auth.getSession().then(({ data }) => setSession(data.session));
    const { data: sub } = supabase.auth.onAuthStateChange((_e, s) => setSession(s));
    return () => sub.subscription.unsubscribe();
  }, []);

  if (session === undefined) {
    return (
      <View className="flex-1 items-center justify-center bg-white">
        <Text className="text-gray-500">Loading…</Text>
      </View>
    );
  }
  if (!session) return <Redirect href="/(auth)/sign-in" />;

  return (
    <View className="flex-1 items-center justify-center gap-4 bg-white p-6">
      <Text className="text-2xl font-semibold">
        {/* essence-aware title written by Claude based on the user's answer */}
        Hello — your <Text className="text-blue-600">{"<essence>"}</Text> is taking off.
      </Text>
      <Text className="text-gray-700">
        Welcome, {session.user.user_metadata?.full_name ?? session.user.email}.
      </Text>
      <Text onPress={signOut} className="text-blue-600 underline">
        Sign out
      </Text>
    </View>
  );
}
```

`app/(auth)/sign-in.tsx`:

```tsx
import { GoogleSigninButton } from "@react-native-google-signin/google-signin";
import { View, Text } from "react-native";
import { router } from "expo-router";
import { signInWithGoogle } from "../../src/lib/auth";

export default function SignIn() {
  return (
    <View className="flex-1 items-center justify-center gap-6 bg-white p-6">
      <Text className="text-xl font-semibold">Sign in to continue</Text>
      <GoogleSigninButton
        size={GoogleSigninButton.Size.Wide}
        color={GoogleSigninButton.Color.Dark}
        onPress={async () => {
          await signInWithGoogle();
          router.replace("/");
        }}
      />
    </View>
  );
}
```

If the user provided a Claude design link, follow [claude-design-import.md](claude-design-import.md) first — imported visuals take precedence over the above, but the auth state machine stays.

## Step 7 — `.env.example`, README, boot

Write `.env.example` with every key.

`README.md`: essence, prereqs, run commands (`npx expo start`), how to test on simulator vs Expo Go, env setup, links to Supabase + Google Cloud.

Boot:

```bash
npx expo start
```

Confirm the app loads, you can sign in with Google, see the welcome screen, and sign out. **Do not declare done until you've watched the dev server log a successful boot.**

## Variant: Convex backend instead of Supabase

If the user picked "separate backend (Convex)":

1. Skip Steps 4–5 above.
2. Follow `web-stack.md` Steps 4–5 to provision Convex + better-auth + Resend on the deployment side, but **stop before the Frontend auth wiring** (web-stack Step 6) — RN needs different glue.
3. Install the RN client:
   ```bash
   npm install convex @convex-dev/better-auth
   ```
4. Use `better-auth`'s Expo plugin (`expo` plugin from `better-auth/plugins`) for the client + the AsyncStorage adapter for session persistence. Delegate to `explore-docs`:
   > Using Context7 MCP, fetch current docs for `better-auth` with Expo / React Native. I need: (1) creating an authClient with the expo plugin, (2) Google social provider sign-in from RN, (3) persisting the session in AsyncStorage. Return code only. Under 250 words.
5. Wire Resend exactly as in web-stack Step 8 — server-side action, no client changes.

The auth UX (Google button → session → Hello screen) stays the same as Step 6 above; only the import + sign-in call changes.

## Done

Hand off with:

- Path to project.
- Run commands.
- "Auth: Google via Supabase (or Convex+better-auth). UI: NativeWind."
- Suggested next steps: define DB tables in Supabase, add a protected screen, configure EAS Build for production.
