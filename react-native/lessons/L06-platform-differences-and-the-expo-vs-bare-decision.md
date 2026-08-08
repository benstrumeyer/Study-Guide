# Platform Differences and the Expo-vs-Bare Decision
> **Cross-platform is not one-size-fits-all**: the reader learns where iOS and Android genuinely differ, how to branch cleanly without forking the codebase, and how to make the consequential early architecture call between managed and bare workflows with eyes open.

**Tier:** Advanced  ·  **Lesson handle:** Write up a one-page decision record for a hypothetical app choosing managed vs bare — list the native capabilities it needs, map each to whether it's supported out of the box — then implement one screen that legitimately diverges in behavior between iOS and Android.

---

## Intuition

Think of React Native's cross-platform promise the way you'd think of a bilingual translator. A good translator doesn't produce identical sentences in both languages — they produce sentences that *mean* the same thing, expressed in the idiom native to each language. "Cross-platform" means your *intent* travels across the boundary, not that the pixels are byte-for-byte identical.

iOS and Android are genuinely different operating systems built by different companies for different hardware cultures, and users of each have absorbed years of platform conventions. Android users expect a hardware or gesture-driven back button and a status bar that can change color at will. iOS users expect swipe-from-left-edge navigation, a home indicator, and the notch/dynamic island eating into their screen real estate in places Android never worries about. If you write one codebase that ignores these differences, you get an app that feels subtly foreign on both platforms — the worst of both worlds.

The other major decision this lesson addresses is the *toolchain* you build on. Expo's managed workflow is like renting a fully furnished apartment: everything is set up, the landlord handles maintenance, but you can't knock down a wall. The bare workflow (and plain React Native CLI) is like owning a house: you control every nail, but you're responsible for the plumbing.

That decision isn't cosmetic. It shapes your entire build pipeline, your team's onboarding time, and which third-party native libraries you can adopt. Making it uninformed costs weeks.

---

## What's Actually Happening

### Platform branching primitives

React Native ships three mechanisms for platform-specific code, each at a different granularity:

**`Platform.OS`** is a string — `'ios'` or `'android'` (also `'web'` when running in Expo for Web). You can use it in any boolean expression:

```js
import { Platform } from 'react-native';

const isAndroid = Platform.OS === 'android';
```

**`Platform.select`** is a small utility that reads like a dictionary keyed by platform. It short-circuits to the current platform's value and returns `undefined` for anything not listed. It works with any value — numbers, strings, style objects, component references:

```js
const hitSlop = Platform.select({
  ios: { top: 10, bottom: 10, left: 10, right: 10 },
  android: { top: 6, bottom: 6, left: 6, right: 6 },
});
```

**Platform-specific file extensions** are the cleanest approach when divergence is large enough that a single file becomes unreadable. React Native's bundler (Metro) resolves files by extension priority. If you have:

```
NotificationBell.ios.tsx
NotificationBell.android.tsx
```

then any `import NotificationBell from './NotificationBell'` resolves to the right file automatically, with no runtime branching. The two files can have completely different implementations, component trees, and dependencies. Each platform only bundles what it needs.

**When to use which:**

| Situation | Tool |
|---|---|
| Single value or style differs | `Platform.select` |
| A block of logic differs | `Platform.OS` conditional |
| Entire component or screen differs | Platform file extensions |
| Shared logic, different UI | Shared hook + platform files |

### Where iOS and Android genuinely diverge

Knowing *where* to branch is as important as knowing *how*. The meaningful differences fall into a few clusters:

**Navigation conventions.** Android has a system back gesture (swipe from screen edge or a hardware button on older devices). iOS has a swipe-from-left-edge gesture handled by the navigator itself. React Navigation handles most of this, but you still need to register `BackHandler` listeners on Android for screens where the default behavior is wrong (e.g., an exit-confirmation dialog on the app's root screen). On iOS you never touch `BackHandler` — it doesn't exist in any meaningful form.

**Safe areas.** iOS has the Dynamic Island or notch at the top and a home indicator at the bottom. Android has a status bar and, increasingly, a gesture navigation bar. `react-native-safe-area-context` wraps both, but the inset *values* differ per device and platform, so you query them at runtime rather than hardcoding.

**Permissions model.** On iOS, permissions are one-shot: if the user denies a permission, you cannot re-prompt. You must send them to Settings. On Android, permissions have a "don't ask again" state but can be re-requested before that point. Code that handles only the happy path works on Android and silently breaks on iOS. Any feature gated by permissions needs explicit handling for both the denied and the permanently-denied state.

```mermaid
stateDiagram-v2
  [*] --> Undetermined
  Undetermined --> Granted: request() succeeds
  Undetermined --> Denied: Android denies once
  Undetermined --> PermanentlyDenied: iOS denies, one-shot
  Denied --> Granted: request() succeeds again
  Denied --> PermanentlyDenied: Android picks "Don't ask again"
  PermanentlyDenied --> Granted: user enables in Settings app
```

*iOS treats any denial as permanent; Android allows retries until the user picks "don't ask again."*

**Typography defaults.** iOS defaults to San Francisco; Android defaults to Roboto. Font weights behave differently too: on Android, specifying `fontWeight: '600'` on a system font may render identically to `'700'` because Roboto's weight ladder doesn't map 1:1 to iOS's. If you're shipping a custom font, this matters less; if you're relying on system fonts for a "native feel," test on both.

**Shadow / Elevation.** iOS uses `shadowColor`, `shadowOffset`, `shadowOpacity`, and `shadowRadius`. Android uses `elevation` (a single integer that maps to Material Design's shadow system). You must set both groups; each platform ignores the other's properties. `Platform.select` is the natural tool here.

**Keyboard behavior.** `KeyboardAvoidingView` behaves differently on each platform. The `behavior` prop needs to be `'padding'` on iOS and usually `'height'` on Android, or omitted entirely if you're using a library that handles it.

**Status bar.** On Android you can set the status bar background color and whether the icons are light or dark. On iOS, you can only control the icon style (light/dark) — the bar itself is transparent and shows the content behind it. `expo-status-bar` or the built-in `StatusBar` component exposes these differences.

### The Expo managed workflow

When you bootstrap with `npx create-expo-app`, you start in the managed workflow. Expo owns the native layer. You write JavaScript and TypeScript; Expo's build service (EAS Build) compiles the native project on its servers. You never open Xcode or Android Studio during normal development.

What makes this powerful is the Expo SDK: a large, curated library of modules (camera, location, sensors, secure storage, file system, etc.) that are pre-integrated into Expo Go and into the managed build. As long as your app's native needs are covered by the SDK, you ship faster, onboard new developers faster, and avoid an entire class of native configuration bugs.

**Config plugins** are how managed workflow apps configure native behavior without touching native code directly. A config plugin is a JavaScript function that transforms `app.json` / `app.config.js` into actual native project modifications during the `expo prebuild` step. Many third-party libraries ship their own config plugin, so adding them is as simple as listing them in `app.json`'s `plugins` array.

**Prebuild** is the step that *generates* the `ios/` and `android/` directories from your config. You can run `npx expo prebuild` to produce them, inspect or modify them, and then build. If you commit those directories and manage them yourself going forward, you have effectively opted into the bare workflow.

### The bare workflow

The bare workflow means you have the `ios/` and `android/` directories in your repo and you own them. You still use Expo libraries and tooling if you want — that's the key insight that many developers miss. Bare doesn't mean "no Expo." It means "Expo doesn't own the native layer anymore; you do."

You run `pod install` to resolve iOS native dependencies. You open `android/build.gradle` when a library needs a Gradle tweak. You set up signing yourself. In exchange, you can use any native library that exists, including ones that have no Expo config plugin and require manual `Info.plist` or `AndroidManifest.xml` changes.

React Native CLI (without Expo at all) is the extreme version of bare. You lose access to EAS Build by default and the Expo SDK, but you gain the smallest possible abstraction surface over the native platforms.

### Choosing between them

The decision is not "which is better" — it's "what does this app need."

Questions that push toward managed:
- Does the Expo SDK cover all the native capabilities you need today *and* the ones on your roadmap?
- Do you want to avoid checking `ios/` and `android/` into version control?
- Is your team JS-only with no native iOS/Android experience?
- Do you want to use EAS Update (over-the-air JS updates)?

Questions that push toward bare:
- Does any library you depend on require native code that has no Expo config plugin?
- Do you need a custom native module that doesn't exist as a library?
- Do you need to modify native build settings in ways config plugins don't expose?
- Are you targeting platforms or build configurations EAS Build doesn't support out of the box?

The managed workflow's escape hatch is `prebuild`: you can start managed and eject when you hit the wall. But the moment you customize the generated native directories, you're in bare territory and you own those files. Plan for that transition: it's not painful, but it's one-way.

```mermaid
flowchart TD
  A["List native capabilities the app needs"] --> B{"Covered by the Expo SDK,<br/>built-in or via config plugin?"}
  B -->|Yes, all of them| C["Start managed"]
  B -->|No, at least one gap| D{"Is that gap on the critical path?"}
  D -->|Yes| E["Start bare"]
  D -->|No| C
  C --> F{"Hit a wall later?"}
  F -->|Yes| G["Run expo prebuild, own the native dirs"]
```

*Managed is the default; only a critical-path gap in Expo SDK coverage forces bare from day one.*

---

## The Workflow (copy this)

**Phase 1: Make the architecture call**

1. List every native capability the app needs (camera, Bluetooth, background location, push notifications, biometrics, in-app purchases, custom keyboard, etc.).
2. Check the Expo SDK docs for each one. Mark it as: Supported out of the box / Supported via config plugin / No Expo support — bare required.
3. If anything in the third column is on the critical path, start bare. Otherwise, start managed and revisit at the first wall.
4. Write a one-page decision record (see the artifact below). Future teammates will ask why the choice was made.

**Phase 2: Set up platform-specific files**

5. Create a shared hook or utility for the logic that's the same on both platforms.
6. Create `ComponentName.ios.tsx` and `ComponentName.android.tsx` for any component where the UI diverges meaningfully.
7. For small divergences inside a single file, use `Platform.select` for values and `Platform.OS` conditionals for logic blocks.

**Phase 3: Handle the genuinely different behaviors**

8. Wrap your root navigator (or the layout-sensitive parts of screens) in `SafeAreaProvider` and use `useSafeAreaInsets()` to query actual insets — never hardcode pixel offsets.
9. Register an Android `BackHandler` listener on any screen where the default back behavior is wrong. Always return `true` from the handler if you're overriding the behavior (tells RN you handled it).
10. For every permission-gated feature, write explicit code for: not-determined, granted, denied, and permanently-denied states. Test the denied path on a real device.
11. Apply both the iOS shadow properties and Android `elevation` whenever you need shadows.

**Phase 4: Verify on real devices**

12. Run on a physical iOS device (or Simulator at minimum) and a physical Android device. The simulator/emulator misses safe area insets, some keyboard behaviors, and permission flows.
13. Use `Platform.OS` console logs during development to confirm which branch runs where.
14. Check font rendering on both platforms — especially weights.

---

## Produce the Artifact

### Part A: Decision Record

Below is the one-page decision record template, filled in for a hypothetical **"HealthTrack"** app — a wellness app with step counting, sleep tracking, heart rate from wearables, push notifications, a camera for food logging, and Bluetooth for connecting a glucose monitor.

---

**ADR-001: Expo Managed vs Bare Workflow**
**Date:** (fill in)
**Status:** Decided

**Context:**
HealthTrack needs the following native capabilities:

| Capability | Expo SDK Coverage | Notes |
|---|---|---|
| Camera (food logging) | Supported (`expo-camera`) | Out of the box |
| Push notifications | Supported (`expo-notifications`) | Out of the box |
| Step counting (pedometer) | Supported (`expo-sensors`) | Out of the box |
| Background location | Supported (`expo-location`) | Requires config plugin entitlement |
| Local authentication / biometrics | Supported (`expo-local-authentication`) | Out of the box |
| Bluetooth LE (glucose monitor) | **No Expo module** | Requires `react-native-ble-plx` — bare required |
| HealthKit / Google Fit integration | Partial (`expo-health`) | API surface may be insufficient for our read/write needs — verify |
| In-app purchases (premium tier) | Config plugin exists (`react-native-iap`) | Verify plugin coverage before committing |

**Decision:**
Start in the **bare workflow** because Bluetooth LE has no Expo-native module and is on the critical path (the glucose monitor is a day-one feature, not a stretch goal). Use Expo's tooling (EAS Build, EAS Update, expo-notifications, expo-camera, expo-sensors) inside bare — they work fine there.

**Consequences:**
- `ios/` and `android/` directories are committed and owned by the team.
- New engineers need Xcode and Android Studio installed.
- `pod install` runs after any native dependency change.
- We gain full access to any native library without workarounds.

**Alternatives considered:**
- Managed workflow with a custom dev client: viable but adds complexity around the dev client build cycle; not worth it given BLE is day-one.
- Starting managed and ejecting later: risky because BLE integration is the first thing QA will test.

---

### Part B: Platform-Divergent Screen

This screen shows a "Notifications" settings panel. On iOS, tapping "Enable Notifications" sends the user to the app's Settings page (because iOS cannot re-prompt after denial). On Android, it re-triggers the runtime permission request.

**Shared hook: `useNotificationPermission.ts`**

```typescript
// useNotificationPermission.ts
import { useState, useCallback } from 'react';
import * as Notifications from 'expo-notifications';
import { Platform, Linking, Alert } from 'react-native';

type PermissionStatus = 'undetermined' | 'granted' | 'denied' | 'permanently-denied';

export function useNotificationPermission() {
  const [status, setStatus] = useState<PermissionStatus>('undetermined');

  const check = useCallback(async () => {
    const { status: existing } = await Notifications.getPermissionsAsync();
    if (existing === 'granted') {
      setStatus('granted');
    } else {
      setStatus('undetermined');
    }
  }, []);

  const request = useCallback(async () => {
    const { status: result } = await Notifications.requestPermissionsAsync();
    if (result === 'granted') {
      setStatus('granted');
    } else if (Platform.OS === 'ios') {
      // iOS: denied is permanent — can only go to Settings
      setStatus('permanently-denied');
    } else {
      // Android: may still be re-requestable (library handles canAskAgain internally)
      setStatus('denied');
    }
  }, []);

  const openSettings = useCallback(() => {
    Linking.openSettings();
  }, []);

  return { status, check, request, openSettings };
}
```

**Platform file: `NotificationSettings.ios.tsx`**

```typescript
// NotificationSettings.ios.tsx
import React, { useEffect } from 'react';
import { View, Text, Switch, StyleSheet, Pressable, Alert } from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';
import { useNotificationPermission } from './useNotificationPermission';

export default function NotificationSettings() {
  const insets = useSafeAreaInsets();
  const { status, check, request, openSettings } = useNotificationPermission();

  useEffect(() => { check(); }, [check]);

  const handleToggle = async (value: boolean) => {
    if (!value) return; // Can't revoke from within the app on iOS

    if (status === 'permanently-denied') {
      Alert.alert(
        'Notifications Blocked',
        'Notifications were previously denied. Open Settings to enable them.',
        [
          { text: 'Cancel', style: 'cancel' },
          { text: 'Open Settings', onPress: openSettings },
        ]
      );
      return;
    }

    await request();
  };

  return (
    <View style={[styles.container, { paddingTop: insets.top + 16, paddingBottom: insets.bottom + 16 }]}>
      <Text style={styles.title}>Notifications</Text>

      <View style={styles.row}>
        <View style={styles.rowText}>
          <Text style={styles.label}>Push Notifications</Text>
          <Text style={styles.sublabel}>
            {status === 'permanently-denied'
              ? 'Blocked — tap to open Settings'
              : 'Get reminders and health alerts'}
          </Text>
        </View>
        <Switch
          value={status === 'granted'}
          onValueChange={handleToggle}
          // iOS-specific tint props
          trackColor={{ false: '#ccc', true: '#34C759' }}
          ios_backgroundColor="#ccc"
        />
      </View>

      {status === 'permanently-denied' && (
        <Pressable style={styles.settingsButton} onPress={openSettings}>
          <Text style={styles.settingsButtonText}>Open Notification Settings</Text>
        </Pressable>
      )}

      <Text style={styles.platformNote}>iOS: permissions cannot be re-requested in-app after denial.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F2F2F7', // iOS system grouped background
    paddingHorizontal: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: '700',
    marginBottom: 24,
    color: '#000',
  },
  row: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#fff',
    borderRadius: 10,
    padding: 16,
    justifyContent: 'space-between',
    // iOS shadow
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.08,
    shadowRadius: 4,
  },
  rowText: { flex: 1, marginRight: 12 },
  label: { fontSize: 17, color: '#000' },
  sublabel: { fontSize: 13, color: '#8E8E93', marginTop: 2 },
  settingsButton: {
    marginTop: 16,
    backgroundColor: '#007AFF',
    borderRadius: 10,
    padding: 14,
    alignItems: 'center',
  },
  settingsButtonText: { color: '#fff', fontSize: 16, fontWeight: '600' },
  platformNote: {
    marginTop: 24,
    fontSize: 12,
    color: '#8E8E93',
    textAlign: 'center',
  },
});
```

**Platform file: `NotificationSettings.android.tsx`**

```typescript
// NotificationSettings.android.tsx
import React, { useEffect } from 'react';
import {
  View,
  Text,
  Switch,
  StyleSheet,
  Pressable,
  BackHandler,
  ToastAndroid,
} from 'react-native';
import { useSafeAreaInsets } from 'react-native-safe-area-context';
import { useNotificationPermission } from './useNotificationPermission';

export default function NotificationSettings() {
  const insets = useSafeAreaInsets();
  const { status, check, request, openSettings } = useNotificationPermission();

  useEffect(() => { check(); }, [check]);

  // Android-specific: handle hardware back button
  useEffect(() => {
    const sub = BackHandler.addEventListener('hardwareBackPress', () => {
      // Let navigation handle it naturally — returning false does not prevent default
      return false;
    });
    return () => sub.remove();
  }, []);

  const handleToggle = async (value: boolean) => {
    if (!value) return;

    if (status === 'permanently-denied') {
      // On Android "permanently denied" means they checked "don't ask again"
      ToastAndroid.show(
        'Open Settings to enable notifications',
        ToastAndroid.LONG
      );
      openSettings();
      return;
    }

    await request();

    if (status === 'granted') {
      ToastAndroid.show('Notifications enabled!', ToastAndroid.SHORT);
    }
  };

  return (
    <View style={[styles.container, { paddingTop: insets.top + 16, paddingBottom: insets.bottom + 16 }]}>
      <Text style={styles.title}>Notifications</Text>

      <View style={styles.card}>
        <View style={styles.row}>
          <View style={styles.rowText}>
            <Text style={styles.label}>Push Notifications</Text>
            <Text style={styles.sublabel}>Get reminders and health alerts</Text>
          </View>
          <Switch
            value={status === 'granted'}
            onValueChange={handleToggle}
            // Android uses thumbColor / trackColor differently
            thumbColor={status === 'granted' ? '#1976D2' : '#f4f3f4'}
            trackColor={{ false: '#ccc', true: '#90CAF9' }}
          />
        </View>
      </View>

      {status === 'denied' && (
        <View style={styles.infoBox}>
          <Text style={styles.infoText}>
            Tap the toggle above to request notification permission again.
          </Text>
        </View>
      )}

      {status === 'permanently-denied' && (
        <Pressable
          style={({ pressed }) => [styles.settingsButton, pressed && styles.settingsButtonPressed]}
          onPress={openSettings}
          android_ripple={{ color: '#1565C0' }}
        >
          <Text style={styles.settingsButtonText}>Open App Settings</Text>
        </Pressable>
      )}

      <Text style={styles.platformNote}>
        Android: you can request permission again unless "Don't ask again" was selected.
      </Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#FAFAFA', // Material surface
    paddingHorizontal: 16,
  },
  title: {
    fontSize: 24,
    fontWeight: '700',
    marginBottom: 20,
    color: '#212121',
    letterSpacing: 0.15,
  },
  card: {
    backgroundColor: '#fff',
    borderRadius: 8,
    elevation: 2, // Android shadow — replaces iOS shadow* props
  },
  row: {
    flexDirection: 'row',
    alignItems: 'center',
    padding: 16,
    justifyContent: 'space-between',
  },
  rowText: { flex: 1, marginRight: 12 },
  label: { fontSize: 16, color: '#212121' },
  sublabel: { fontSize: 13, color: '#757575', marginTop: 2 },
  infoBox: {
    marginTop: 12,
    backgroundColor: '#E3F2FD',
    borderRadius: 8,
    padding: 12,
  },
  infoText: { fontSize: 13, color: '#1565C0' },
  settingsButton: {
    marginTop: 16,
    backgroundColor: '#1976D2',
    borderRadius: 8,
    padding: 14,
    alignItems: 'center',
    elevation: 2,
  },
  settingsButtonPressed: { backgroundColor: '#1565C0' },
  settingsButtonText: { color: '#fff', fontSize: 15, fontWeight: '600', letterSpacing: 0.5 },
  platformNote: {
    marginTop: 24,
    fontSize: 12,
    color: '#9E9E9E',
    textAlign: 'center',
  },
});
```

**Consuming the component (platform-transparent import):**

```typescript
// In any screen or navigator — Metro resolves .ios or .android automatically
import NotificationSettings from './NotificationSettings';
```

Notice what the two files share: the same hook, the same `useSafeAreaInsets()` call, the same overall layout concept. What diverges is real: the permission retry logic, the feedback mechanism (Alert dialog on iOS, ToastAndroid on Android), the visual style (iOS grouped-table aesthetic vs Material card), the shadow approach (`shadowColor/shadowOffset/shadowOpacity/shadowRadius` vs `elevation`), and the `BackHandler` registration. The split is justified because the components are genuinely different — not just cosmetically.

```mermaid
sequenceDiagram
  participant UI as Toggle (platform screen)
  participant Hook as useNotificationPermission
  participant OS as Platform permission system

  UI->>Hook: handleToggle(true)
  Hook->>OS: requestPermissionsAsync()
  OS-->>Hook: result
  alt granted
    Hook-->>UI: status = granted
  else denied on iOS
    Hook-->>UI: status = permanently-denied
    UI->>Hook: openSettings()
  else denied on Android
    Hook-->>UI: status = denied
    Note over UI: user can tap the toggle again
  end
```

*The same hook call fans out to a different terminal state depending on which OS answered.*

---

## Pitfalls

**Pitfall 1: Using `Platform.OS` deep inside shared components instead of separating files.**
When a single component file starts accumulating many `Platform.OS` conditionals, it becomes harder to read and test than two focused platform files. The rule of thumb: if you have more than two or three platform branches in a single file, split it.

**Fix:** Identify the shared logic, extract it to a hook or utility, then create platform files for the UI.

---

**Pitfall 2: Hardcoding status bar height or safe area insets.**
On iOS, the safe area top inset is not a fixed pixel value — it differs between device generations (notch, Dynamic Island, no notch). On Android, it varies by device, status bar presence, and whether the user has a translucent or opaque status bar.

**Fix:** Always use `useSafeAreaInsets()` from `react-native-safe-area-context`. Never hardcode `paddingTop: 44` or any other magic number.

---

**Pitfall 3: Forgetting `BackHandler` cleanup on Android.**
If you register a `BackHandler` listener and don't remove it when the component unmounts, the listener stacks — multiple handlers fire on every back press after the screen is remounted.

**Fix:** Always return the result of `BackHandler.addEventListener` and call `.remove()` in the effect's cleanup function, exactly as shown in the example above.

---

**Pitfall 4: Starting in managed workflow, then hitting a native dependency wall mid-project.**
Running `npx expo prebuild` and ejecting mid-project is not catastrophic, but it is disruptive: the generated native directories appear for the first time, CI pipelines need updating, every developer needs Xcode and Android Studio, and you now own files that were previously managed for you.

**Fix:** Do the capability audit *before* writing the first line of app code, not after you've already built three screens. Write the decision record.

---

**Pitfall 5: Applying only iOS shadow properties and shipping to Android with flat cards.**
`shadowColor`, `shadowOffset`, `shadowOpacity`, and `shadowRadius` are silently ignored on Android. Your cards will look flat and lifeless on Android while looking perfectly polished on iOS.

**Fix:** Always pair iOS shadow properties with Android `elevation`. Use `Platform.select` in a shared style object if both platforms need the same logical "raised" appearance.

---

**Pitfall 6: Treating `expo eject` as the way to go bare.**
`expo eject` is a legacy command from an older Expo architecture. The current path to owning the native directories is `npx expo prebuild`. The resulting project structure is cleaner and plays nicely with EAS Build and config plugins.

**Fix:** If documentation or a Stack Overflow answer mentions `expo eject`, treat it as a signal that the content may be outdated. Check the current Expo docs for the `prebuild` workflow.

---

**Pitfall 7: Testing only on simulators/emulators.**
The iOS Simulator does not accurately model the home indicator, some safe area insets, camera, biometrics, or real permission dialogs. The Android emulator doesn't model some keyboard behaviors or real Bluetooth interactions. Bugs that only appear on real hardware regularly ship.

**Fix:** Gate every permission-sensitive and layout-sensitive feature on a physical device test before considering it done.

---

**Pitfall 8: Conflating "bare workflow" with "no Expo."**
Developers sometimes assume that once they go bare, they lose Expo libraries. This is wrong. Expo SDK packages (`expo-camera`, `expo-notifications`, `expo-sensors`, etc.) work in bare projects. EAS Build works on bare projects. You lose only the "Expo manages the native layer" guarantee — the libraries remain available.

**Fix:** After choosing bare, still default to Expo SDK packages for anything they cover. Reach for non-Expo native libraries only when the Expo version doesn't meet your needs.

---

## Terms Used

**`Platform.OS`** — A string exported from `react-native` that evaluates to `'ios'`, `'android'`, or `'web'` at runtime, used for conditional logic.

**`Platform.select`** — A utility that accepts an object keyed by platform names and returns the value for the current platform, similar to a switch statement for style values.

**Platform file extensions** — A Metro bundler convention where files named `Component.ios.tsx` and `Component.android.tsx` are resolved automatically by platform, with no runtime branching required.

**Managed workflow** — The Expo mode in which Expo owns the `ios/` and `android/` directories; you never open Xcode or Android Studio during normal development, and native capabilities are configured via `app.json` and config plugins.

**Bare workflow** — The mode in which `ios/` and `android/` directories are committed to the repo and owned by the development team, enabling arbitrary native code and library integration.

**Config plugin** — A JavaScript function that transforms `app.json`/`app.config.js` into native project modifications during `npx expo prebuild`, allowing managed workflow apps to configure native behavior without touching native files directly.

**Prebuild** — The `npx expo prebuild` command that generates the `ios/` and `android/` directories from your Expo config. Running this command and committing the output is the modern path to entering the bare workflow.

**`BackHandler`** — A React Native API, Android-only, for registering listeners that intercept the hardware back button or back gesture. Returning `true` signals that the event was handled; returning `false` lets the default behavior proceed.

**`useSafeAreaInsets()`** — A hook from `react-native-safe-area-context` that returns the top, bottom, left, and right insets for the current device screen, accounting for notches, Dynamic Islands, home indicators, and navigation bars.

**`elevation`** — The Android-only style prop (an integer) that maps to Material Design's shadow system. iOS ignores it; Android ignores `shadowColor`, `shadowOffset`, `shadowOpacity`, and `shadowRadius`.

**EAS Build** — Expo Application Services Build: a cloud build service that compiles iOS and Android apps from managed and bare Expo projects without requiring local Xcode or Android Studio installation.

**`ToastAndroid`** — An Android-only React Native API for displaying brief, non-blocking toast messages. Has no iOS equivalent; use `Alert` or a custom notification component for cross-platform feedback.

**ADR (Architecture Decision Record)** — A short document that captures the context, decision, and consequences of a significant architectural choice, making it readable by future team members who weren't present.

---

## Going Deeper

The next rung — Gestures and Animation with Reanimated — builds directly on the platform-awareness you developed here. Reanimated's gesture system (via `react-native-gesture-handler`) has iOS- and Android-specific behaviors: on Android, gesture handlers need to wrap your navigator at the root level to intercept touch events before the native system does. If you haven't internalized platform file splitting and `Platform.OS` branching, the gesture tuning work will feel opaque. Go into it knowing that some gesture-handler configuration is legitimately platform-specific and should be branched, not homogenized.

**To go deeper on this rung specifically:**

- **Expo docs on config plugins**: the official guide walks through writing your own config plugin — a skill you'll need the moment a third-party library doesn't ship one.
- **`react-native-safe-area-context` docs**: covers `SafeAreaProvider`, `SafeAreaView`, and `useSafeAreaInsets()` with edge cases for landscape orientation and custom status bar configurations.
- **Android `BackHandler` guide** in the React Native docs: covers the event priority chain and interaction with React Navigation's own back handling.
- **EAS Build documentation**: covers the configuration file (`eas.json`), build profiles, environment variables in builds, and how bare and managed workflows differ in CI setup.
- **"Should I use Expo?" on the React Native docs site**: a maintained decision guide that the core team updates as the ecosystem evolves — more authoritative than any third-party article.
