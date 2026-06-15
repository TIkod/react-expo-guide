# Разработано организацией TICODE (https://ticode.online/)

# Тема 6: Навигация с Expo Router

## Что такое Expo Router?

Expo Router — это файловая навигация для React Native (как Next.js, но для мобильных). Каждый файл в папке `src/app/` становится экраном.

Используем **Expo Router v4** (идёт в комплекте с Expo SDK 56).

## Структура файлов = структура навигации

В SDK 56 Default шаблоне навигация устроена так:

```
src/app/
├── _layout.tsx       ← корневой layout: подключает ThemeProvider и app-tabs
├── index.tsx         → экран / (Home)
└── explore.tsx       → экран /explore
```

Вкладки описываются не папкой `(tabs)/`, а компонентом:

```
src/components/
└── app-tabs.tsx      ← описывает нижние вкладки через NativeTabs
```

Чтобы добавить новый экран — создай файл в `src/app/`:

```
src/app/
├── _layout.tsx
├── index.tsx         → /
├── explore.tsx       → /explore
├── about.tsx         → /about        ← новый экран
└── user/
    └── [id].tsx      → /user/123     ← динамический роут
```

> **Видишь в чужом коде папку `app/(tabs)/`?** Это архитектура SDK 54. Разница подробно разобрана в [sdk54-legacy.md](./sdk54-legacy.md).

---

## Корневой layout — src/app/_layout.tsx

В SDK 56 корневой layout регистрирует экраны и подключает компонент вкладок:

```tsx
// src/app/_layout.tsx
import { DarkTheme, DefaultTheme, ThemeProvider } from 'expo-router';
import { useColorScheme } from 'react-native';
import { AnimatedSplashOverlay } from '@/components/animated-icon';
import AppTabs from '@/components/app-tabs';

export default function RootLayout() {
  const colorScheme = useColorScheme();

  return (
    <ThemeProvider value={colorScheme === 'dark' ? DarkTheme : DefaultTheme}>
      <AnimatedSplashOverlay />
      <AppTabs />
    </ThemeProvider>
  );
}
```

Для своего приложения упрощай этот layout — убирай ненужное:

```tsx
// src/app/_layout.tsx — минимальный вариант для своего проекта
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: 'Главная' }} />
      <Stack.Screen name="about" options={{ title: 'О нас' }} />
    </Stack>
  );
}
```

## Stack навигация — экраны стопкой

Экраны накладываются стопкой, появляется кнопка "Назад".

```tsx
// src/app/_layout.tsx
import { Stack } from 'expo-router';

export default function RootLayout() {
  return (
    <Stack
      screenOptions={{
        headerStyle: { backgroundColor: '#007AFF' },
        headerTintColor: '#fff',
        headerTitleStyle: { fontWeight: 'bold' },
      }}
    >
      <Stack.Screen name="index" options={{ title: 'Лента' }} />
      <Stack.Screen name="post/[id]" options={{ title: 'Пост' }} />
      <Stack.Screen
        name="modal"
        options={{ presentation: 'modal', title: 'Настройки' }}
      />
    </Stack>
  );
}
```

## Вкладки в SDK 56 — NativeTabs

В SDK 56 вкладки делаются через `NativeTabs` из `expo-router/unstable-native-tabs` — это реально нативные компоненты (SwiftUI на iOS, Jetpack Compose на Android):

```tsx
// src/components/app-tabs.tsx
import { NativeTabs } from 'expo-router/unstable-native-tabs';

export default function AppTabs() {
  return (
    <NativeTabs>
      <NativeTabs.Trigger name="index">
        <NativeTabs.Trigger.Label>Home</NativeTabs.Trigger.Label>
        <NativeTabs.Trigger.Icon
          src={require('@/assets/images/tabIcons/home.png')}
          renderingMode="template"
        />
      </NativeTabs.Trigger>

      <NativeTabs.Trigger name="explore">
        <NativeTabs.Trigger.Label>Explore</NativeTabs.Trigger.Label>
        <NativeTabs.Trigger.Icon
          src={require('@/assets/images/tabIcons/explore.png')}
          renderingMode="template"
        />
      </NativeTabs.Trigger>
    </NativeTabs>
  );
}
```

Каждый `NativeTabs.Trigger name="index"` соответствует файлу `src/app/index.tsx`.

## Переход между экранами

### Компонент Link

```tsx
import { Link } from 'expo-router';

// Простой переход:
<Link href="/about">О нас</Link>

// Кастомный вид:
<Link href="/profile" asChild>
  <Pressable style={styles.button}>
    <Text>Открыть профиль</Text>
  </Pressable>
</Link>

// С параметрами:
<Link href="/user/42">Пользователь 42</Link>

// Типобезопасный вариант:
<Link href={{ pathname: '/user/[id]', params: { id: '42' } }}>
  Профиль
</Link>
```

### Хук useRouter — программная навигация

```tsx
import { useRouter } from 'expo-router';

function LoginScreen() {
  const router = useRouter();

  const handleLogin = async () => {
    await loginUser(email, password);
    router.replace('/');  // replace — без возможности вернуться назад
  };

  return (
    <Pressable onPress={handleLogin}><Text>Войти</Text></Pressable>
  );
}
```

| Метод | Что делает |
|-------|-----------|
| `router.push('/path')` | Добавляет экран в стэк |
| `router.replace('/path')` | Заменяет текущий экран (нет кнопки назад) |
| `router.back()` | Назад |
| `router.navigate('/path')` | Умный переход (не дублирует) |

## Динамические роуты

Файл с именем `[id].tsx` — это динамический роут. Квадратные скобки = переменный сегмент.

```tsx
// src/app/user/[id].tsx
import { useLocalSearchParams } from 'expo-router';
import { useEffect, useState } from 'react';
import { View, Text } from 'react-native';

export default function UserScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`https://jsonplaceholder.typicode.com/users/${id}`)
      .then(r => r.json())
      .then(setUser);
  }, [id]);

  return (
    <View>
      <Text>Пользователь ID: {id}</Text>
      {user && <Text>{user.name}</Text>}
    </View>
  );
}
```

## Передача параметров

```tsx
// Откуда переходим:
router.push({ pathname: '/product/[id]', params: { id: '123', color: 'red' } });

// Или через Link:
<Link href={{ pathname: '/product/[id]', params: { id: '123', color: 'red' } }}>
  Товар
</Link>

// На экране продукта:
const { id, color } = useLocalSearchParams<{ id: string; color: string }>();
```

## Структура типичного приложения (SDK 56)

```
src/app/
├── _layout.tsx              ← корневой layout
├── index.tsx                ← главный экран
├── login.tsx                ← экран входа
├── register.tsx             ← регистрация
└── user/
    └── [id].tsx             ← профиль пользователя

src/components/
└── app-tabs.tsx             ← вкладки (если нужны)
```

## Полезные хуки

```tsx
import { usePathname, useSegments } from 'expo-router';

function MyComponent() {
  const pathname = usePathname();   // '/profile'
  const segments = useSegments();   // ['profile']
}
```

## Защита роутов (auth guard)

```tsx
// src/app/_layout.tsx
import { useEffect } from 'react';
import { useRouter, useSegments } from 'expo-router';

function AuthGuard({ children }: { children: React.ReactNode }) {
  const { isLoggedIn } = useAuth();
  const segments = useSegments();
  const router = useRouter();

  useEffect(() => {
    const inAuth = segments[0] === 'login' || segments[0] === 'register';

    if (!isLoggedIn && !inAuth) {
      router.replace('/login');
    } else if (isLoggedIn && inAuth) {
      router.replace('/');
    }
  }, [isLoggedIn, segments]);

  return children;
}
```

---

> ## SDK 54 — как это выглядело раньше
>
> Если ты видишь в чужом коде или старых туториалах папку `app/(tabs)/` — это архитектура **SDK 54**.
>
> В SDK 54 вкладки делались через файловую систему:
> ```
> app/                        ← без src/
> ├── _layout.tsx             ← Stack + ThemeProvider
> └── (tabs)/                 ← папка-группа для вкладок
>     ├── _layout.tsx         ← Tabs навигатор (файл!)
>     ├── index.tsx           ← вкладка Home
>     └── explore.tsx         ← вкладка Explore
> ```
>
> Вместо `NativeTabs` использовался JS-компонент `Tabs` из `expo-router`:
> ```tsx
> // app/(tabs)/_layout.tsx  — SDK 54
> import { Tabs } from 'expo-router';
>
> export default function TabLayout() {
>   return (
>     <Tabs>
>       <Tabs.Screen name="index" options={{ title: 'Home' }} />
>       <Tabs.Screen name="explore" options={{ title: 'Explore' }} />
>     </Tabs>
>   );
> }
> ```
>
> Подробное сравнение и полное описание SDK 54 → [sdk54-legacy.md](./sdk54-legacy.md)

---

## Практика

### Задание 6.1 — Два экрана со Stack

Создай приложение:
1. Главный экран `src/app/index.tsx` — список из 5 постов (хардкод)
2. Экран поста `src/app/post/[id].tsx` — показывает заголовок и текст
3. По нажатию на пост — переход на экран поста с передачей данных через params
4. В `src/app/_layout.tsx` — Stack с заголовками

### Задание 6.2 — Кнопка в шапке

Добавь кнопку в шапку экрана через `useNavigation` или `<Stack.Screen>` внутри экрана:

```tsx
// src/app/index.tsx
import { Stack } from 'expo-router';

export default function HomeScreen() {
  return (
    <>
      <Stack.Screen
        options={{
          title: 'Лента',
          headerRight: () => (
            <Pressable onPress={() => alert('Настройки')}>
              <Text style={{ color: '#007AFF' }}>⚙️</Text>
            </Pressable>
          ),
        }}
      />
      {/* контент */}
    </>
  );
}
```

---

## Дополнительно (попробуй сам)

Реализуй экран-сплэш перед основным контентом:

```tsx
// src/app/index.tsx
import { useRouter } from 'expo-router';
import { useEffect } from 'react';
import { View, Text, ActivityIndicator } from 'react-native';

export default function SplashScreen() {
  const router = useRouter();

  useEffect(() => {
    setTimeout(() => {
      const isLoggedIn = false;
      router.replace(isLoggedIn ? '/home' : '/login');
    }, 2000);
  }, []);

  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text style={{ fontSize: 48 }}>🚀</Text>
      <ActivityIndicator style={{ marginTop: 24 }} />
    </View>
  );
}
```

---

## Итог темы

- Expo Router — файловая навигация: файл в `src/app/` = экран
- `src/app/_layout.tsx` — определяет тип навигации (Stack / ThemeProvider)
- `src/components/app-tabs.tsx` — вкладки через `NativeTabs` (SDK 56)
- `Stack` — экраны стопкой с кнопкой назад
- `Link` — переход по ссылке, `useRouter()` — программная навигация
- `[id].tsx` — динамический роут, `useLocalSearchParams()` — читать параметры
- В SDK 54 вкладки были через папку `(tabs)/` — см. [sdk54-legacy.md](./sdk54-legacy.md)

**Следующая тема:** [07-lists.md](./07-lists.md)
