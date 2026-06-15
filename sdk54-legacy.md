# Разработано организацией TICODE (https://ticode.online/)

# SDK 54 — Архитектура и структура (Legacy)

Этот файл описывает архитектуру **Expo SDK 54**, которую ты можешь встретить в:
- Рабочих проектах, созданных до середины 2026 года
- Старых туториалах и курсах на YouTube
- Open Source проектах и шаблонах на GitHub
- Документации Expo версий до SDK 55

На курсе мы используем **SDK 56**. Этот документ — справочник для понимания чужого кода.

---

## Главные отличия от SDK 56

| | SDK 54 | SDK 56 |
|---|---|---|
| Расположение кода | `app/`, `components/` (корень) | `src/app/`, `src/components/` |
| Вкладки | Папка `(tabs)/` + файл `_layout.tsx` | Компонент `app-tabs.tsx` + `NativeTabs` |
| Компонент табов | `Tabs` из `expo-router` (JS) | `NativeTabs` (SwiftUI / Jetpack Compose) |
| Архитектура RN | Legacy Arch (Old) | New Architecture (всегда) |
| Expo Go | Работает из магазина | Не работает, нужен Development Build |

---

## Структура проекта SDK 54

```
my-app/
├── app/                      ← код приложения в корне (без src/)
│   ├── _layout.tsx           ← Stack + ThemeProvider
│   ├── modal.tsx             ← пример модального экрана
│   └── (tabs)/               ← группа вкладок
│       ├── _layout.tsx       ← Tabs навигатор
│       ├── index.tsx         ← вкладка Home
│       └── explore.tsx       ← вкладка Explore
├── components/               ← без src/
│   ├── haptic-tab.tsx
│   ├── themed-text.tsx
│   └── ui/
│       └── icon-symbol.tsx
├── constants/
│   └── theme.ts
├── hooks/
│   └── use-color-scheme.ts
├── assets/
├── app.json
└── tsconfig.json
```

---

## Как устроен корневой layout (SDK 54)

```tsx
// app/_layout.tsx  — SDK 54
import { DarkTheme, DefaultTheme, ThemeProvider } from '@react-navigation/native';
import { Stack } from 'expo-router';
import { StatusBar } from 'expo-status-bar';
import { useColorScheme } from '@/hooks/use-color-scheme';

export default function RootLayout() {
  const colorScheme = useColorScheme();

  return (
    <ThemeProvider value={colorScheme === 'dark' ? DarkTheme : DefaultTheme}>
      <Stack>
        {/* (tabs) — это вся группа вкладок, как один экран */}
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
        <Stack.Screen name="modal" options={{ presentation: 'modal' }} />
      </Stack>
      <StatusBar style="auto" />
    </ThemeProvider>
  );
}
```

---

## Как устроены вкладки (SDK 54)

В SDK 54 вкладки — это **файл** `app/(tabs)/_layout.tsx`. Не компонент, не конфиг — именно файл в папке `(tabs)/`.

```tsx
// app/(tabs)/_layout.tsx  — SDK 54
import { Tabs } from 'expo-router';
import { HapticTab } from '@/components/haptic-tab';
import { IconSymbol } from '@/components/ui/icon-symbol';
import { Colors } from '@/constants/theme';
import { useColorScheme } from '@/hooks/use-color-scheme';

export default function TabLayout() {
  const colorScheme = useColorScheme();

  return (
    <Tabs
      screenOptions={{
        tabBarActiveTintColor: Colors[colorScheme ?? 'light'].tint,
        headerShown: false,
        tabBarButton: HapticTab,  // тактильный отклик при нажатии
      }}
    >
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color }) => (
            <IconSymbol name="house.fill" size={28} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="explore"
        options={{
          title: 'Explore',
          tabBarIcon: ({ color }) => (
            <IconSymbol name="paperplane.fill" size={28} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

Каждый `<Tabs.Screen name="index" />` соответствует файлу `app/(tabs)/index.tsx`.

---

## Главный экран (SDK 54)

```tsx
// app/(tabs)/index.tsx  — SDK 54
import { StyleSheet } from 'react-native';
import { ThemedText } from '@/components/themed-text';
import { ThemedView } from '@/components/themed-view';

export default function HomeScreen() {
  return (
    <ThemedView style={styles.container}>
      <ThemedText type="title">Welcome!</ThemedText>
    </ThemedView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: 'center',
    justifyContent: 'center',
  },
});
```

---

## Как добавить новый экран (SDK 54)

### Обычный экран (не вкладка):
Создай файл в `app/` (не в `(tabs)/`):
```
app/profile.tsx   →   /profile
app/settings.tsx  →   /settings
```

### Новую вкладку:
1. Создай файл в `app/(tabs)/`:
```
app/(tabs)/profile.tsx
```
2. Зарегистрируй в `app/(tabs)/_layout.tsx`:
```tsx
<Tabs.Screen
  name="profile"
  options={{
    title: 'Профиль',
    tabBarIcon: ({ color }) => (
      <IconSymbol name="person.fill" size={28} color={color} />
    ),
  }}
/>
```

В SDK 56 добавление вкладки — это добавить `NativeTabs.Trigger` в `src/components/app-tabs.tsx`.

---

## Импорты и алиасы (SDK 54)

В SDK 54 алиас `@/` указывает на корень проекта (где лежит `app/`):

```tsx
import { ThemedText } from '@/components/themed-text';  // → components/themed-text.tsx
import { Colors } from '@/constants/theme';              // → constants/theme.ts
import { useColorScheme } from '@/hooks/use-color-scheme'; // → hooks/use-color-scheme.ts
```

В SDK 56 `@/` указывает на `src/`:

```tsx
import { ThemedText } from '@/components/themed-text';  // → src/components/themed-text.tsx
```

Синтаксис одинаковый, но физические пути разные — важно когда копируешь код между проектами.

---

## Группы в скобках — что это

В Expo Router папки в скобках `(name)` — это **группы маршрутов**. Они не влияют на URL:

```
app/(tabs)/index.tsx    →  URL: /      (не /tabs/)
app/(tabs)/explore.tsx  →  URL: /explore
app/(auth)/login.tsx    →  URL: /login
```

Группы нужны только для организации файлов и чтобы задать общий `_layout.tsx` для группы экранов.

В SDK 56 этот паттерн тоже работает — можно создать `src/app/(auth)/login.tsx`. Просто в стандартном шаблоне группы не используются.

---

## Быстрое сравнение кода

### Добавить экран-список (SDK 54 vs SDK 56)

**SDK 54:**
```
app/(tabs)/feed.tsx        ← создать файл
app/(tabs)/_layout.tsx     ← добавить Tabs.Screen
```

**SDK 56:**
```
src/app/feed.tsx                ← создать файл
src/components/app-tabs.tsx     ← добавить NativeTabs.Trigger
```

### Переход на экран (одинаково в обоих SDK)

```tsx
import { useRouter, Link } from 'expo-router';

// Через хук:
const router = useRouter();
router.push('/profile');

// Через компонент:
<Link href="/profile">Профиль</Link>
```

---

## Итог

- SDK 54: код в корне (`app/`, `components/`), вкладки через папку `(tabs)/` и JS-компонент `Tabs`
- SDK 56: код в `src/` (`src/app/`, `src/components/`), вкладки через `NativeTabs` в компоненте
- Логика приложения (хуки, API, стили, state) — идентична в обоих SDK
- Expo Router, `Link`, `useRouter`, динамические роуты — работают одинаково

**Вернуться к основному курсу:** [06-navigation.md](./06-navigation.md)
