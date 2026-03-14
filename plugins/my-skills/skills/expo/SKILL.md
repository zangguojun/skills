---
name: expo
description: Patterns and best practices for Expo and React Native development with Expo Router, EAS Build, and native modules
version: 1.0.0
license: MIT
---

Use Expo Router for all navigation. Default to managed workflow unless custom native code is required.

## Project Structure

```
app/
├── (tabs)/
│   ├── _layout.tsx       → tab navigator
│   ├── index.tsx         → first tab
│   └── explore.tsx       → second tab
├── _layout.tsx           → root layout (fonts, theme, etc.)
├── +not-found.tsx        → 404
└── modal.tsx             → modal screen
components/
constants/
hooks/
```

## Expo Router Navigation

```tsx
import { Link, router } from 'expo-router'

// Declarative
<Link href="/profile">Go to Profile</Link>
<Link href={{ pathname: '/user/[id]', params: { id: '123' } }}>User</Link>

// Imperative
router.push('/profile')
router.replace('/login')
router.back()
```

## Layouts

```tsx
// app/_layout.tsx — root layout
import { Stack } from 'expo-router'

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen name="modal" options={{ presentation: 'modal' }} />
    </Stack>
  )
}

// Tab layout
import { Tabs } from 'expo-router'
export default function TabLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="explore" options={{ title: 'Explore' }} />
    </Tabs>
  )
}
```

## Styling

Prefer StyleSheet for performance:

```tsx
import { StyleSheet, View, Text } from 'react-native'

export function Card() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Hello</Text>
    </View>
  )
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, backgroundColor: '#fff' },
  title: { fontSize: 18, fontWeight: '600' },
})
```

## EAS Build

`eas.json` minimal config:

```json
{
  "cli": { "version": ">= 16.0.0" },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
  }
}
```

Build commands:
```bash
eas build --profile development --platform ios
eas build --profile production --platform all
eas submit --platform ios
```

## When to Use Dev Client vs Expo Go

Use Expo Go for standard apps. Create a dev client only when using:
- Custom native modules
- Apple extensions (widgets, app clips)
- Third-party native SDKs not in Expo Go

## Environment Variables

```bash
# .env
EXPO_PUBLIC_API_URL=https://api.example.com  # exposed to client
API_SECRET=secret                             # server-only (EAS Build)
```

Access in code:
```tsx
const url = process.env.EXPO_PUBLIC_API_URL
```

## References

- [EAS Build reference](references/eas-build.md)
