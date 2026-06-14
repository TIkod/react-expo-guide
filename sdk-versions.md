# Разработано организацией TICODE (https://ticode.online/)

# Expo SDK: версии и что выбрать

## Что происходит при создании проекта

```bash
npx create-expo-app@latest my-app
```

Появляется вопрос:

```
? Select an Expo SDK version:
❯ Latest (SDK 56)
  For learning with Expo Go (SDK 54) — Compatible with Expo Go on App Store and Play Store
  Other SDK version...
```

**На курсе выбираем "Latest (SDK 56)".**

---

## SDK 54 vs SDK 56 — главные отличия

### Структура проекта

**SDK 54** — код в корне:
```
app/
├── _layout.tsx
└── (tabs)/
    ├── _layout.tsx
    ├── index.tsx
    └── explore.tsx
components/
constants/
hooks/
```

**SDK 56** — код в `src/`:
```
src/
├── app/
│   ├── _layout.tsx
│   ├── index.tsx
│   └── explore.tsx
├── components/
│   └── app-tabs.tsx
├── constants/
└── hooks/
```

### Вкладки

**SDK 54** — файловые вкладки через `(tabs)/`:
```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';

export default function TabLayout() {
  return (
    <Tabs>
      <Tabs.Screen name="index" options={{ title: 'Home' }} />
      <Tabs.Screen name="explore" options={{ title: 'Explore' }} />
    </Tabs>
  );
}
```

**SDK 56** — нативные вкладки через компонент:
```tsx
// src/components/app-tabs.tsx
import { NativeTabs } from 'expo-router/unstable-native-tabs';

export default function AppTabs() {
  return (
    <NativeTabs>
      <NativeTabs.Trigger name="index">
        <NativeTabs.Trigger.Label>Home</NativeTabs.Trigger.Label>
      </NativeTabs.Trigger>
    </NativeTabs>
  );
}
```

### Технические характеристики

| | SDK 54 | SDK 56 |
|---|---|---|
| React Native | 0.81 | 0.85.2 |
| React | 18.x | 19.2.3 |
| Архитектура RN | Legacy (можно отключить New Arch) | **New Architecture всегда** |
| JS движок | Hermes (старый) | **Hermes v1** (переписан) |
| Expo Go из магазина | ✅ Работает | ❌ Не работает |
| Дата выхода | Август 2025 | Май 2026 |

### Производительность SDK 56 (Hermes v1)

- **-29%** время запуска приложения
- **-38%** потребление памяти
- **-25%** размер JS-бандла
- **-73%** паузы сборщика мусора

---

## Влияет ли SDK на то, как пишется код?

**Практически нет.** Весь материал курса работает одинаково:

- Компоненты: `View`, `Text`, `Pressable`, `FlatList` — без изменений
- Хуки: `useState`, `useEffect`, `useRef` — без изменений
- Навигация: `Link`, `useRouter`, динамические роуты — без изменений
- API: `fetch`, `AsyncStorage` — без изменений

Разница только в расположении файлов (`app/` vs `src/app/`) и в том, как организованы вкладки.

---

## Expo Go и Development Build

### Expo Go (SDK 54)
Приложение из App Store / Play Store. Сканируешь QR-код → видишь приложение.
Поддерживает только совместимую версию SDK (сейчас SDK 54).

### Почему SDK 56 не работает с Expo Go
С SDK 55 Expo перешёл на New Architecture как обязательную. Expo Go из магазина содержит старую архитектуру — несовместимо.

### Как тестировать SDK 56

**Вариант 1 — Браузер** (используем на курсе):
```bash
npx expo start
# нажми w
```
Открывается в браузере. Быстро, удобно, покрывает 90% учебных задач.

**Вариант 2 — Эмулятор**:
```bash
npx expo start
# нажми a (Android) или i (iOS, только macOS)
```

**Вариант 3 — Development Build** (для телефона):
```bash
npm install -g eas-cli
eas login
eas build --profile development --platform android
# Устанавливаешь APK один раз, потом сканируешь QR как Expo Go
```
Бесплатно (есть лимиты), занимает 10–15 минут на первую сборку.

---

## Почему курс выбирает SDK 56

1. **Актуальность** — это то, что используется в продакшне прямо сейчас
2. **Долгосрочность** — SDK 54 устареет, переписывать курс не нужно будет
3. **`src/` структура** — стандарт в современных JS проектах (Next.js, Vite)
4. **Производительность** — Hermes v1 значительно быстрее
5. **Тестирование в браузере** — компенсирует отсутствие Expo Go

---

## Если встретил код на SDK 54

Полное описание архитектуры SDK 54, структуры папок и как там устроены вкладки → [sdk54-legacy.md](./sdk54-legacy.md)

**Вернуться к курсу:** [01-intro.md](./01-intro.md)
