# Разработано организацией TICODE (https://ticode.online/)

# Тема 1: Введение в React Native и Expo

## Что такое React Native?

React Native — это фреймворк от Meta для создания мобильных приложений на JavaScript/TypeScript с использованием синтаксиса React. Ключевое отличие от веба:

- В браузере React рендерит `<div>`, `<span>`, `<p>`
- В React Native рендерятся **нативные** компоненты iOS и Android (`UIView`, `android.view.View`)

Ты пишешь один JavaScript/TypeScript-код, а приложение работает на обеих платформах как настоящее нативное приложение — не WebView, не оболочка.

```
Твой JS/TS код
      ↓
  React Native JSI (JavaScript Interface)
      ↓
Нативные компоненты
iOS (Swift/ObjC)   Android (Kotlin/Java)
```

## Что такое Expo?

Expo — это платформа поверх React Native, которая:
1. Убирает необходимость настраивать Xcode / Android Studio с нуля
2. Предоставляет готовые API (камера, геолокация, уведомления и т.д.)
3. Даёт CLI для быстрого старта и запуска
4. Позволяет тестировать приложение в браузере и на телефоне

**Expo SDK 56** (июнь 2026) — актуальная версия, которую используем на курсе.

> О разнице между SDK 54 и SDK 56, и почему выбираем 56 — читай в [sdk-versions.md](./sdk-versions.md)

### Два режима Expo

| Режим | Описание | Когда использовать |
|-------|----------|-------------------|
| Managed Workflow | Expo управляет нативным кодом | Большинство приложений, Junior-уровень |
| Bare Workflow | Есть доступ к нативному коду (ios/, android/) | Когда нужны кастомные нативные модули |

На этом курсе используем **Managed Workflow**.

## Установка окружения

### Требования
- Node.js 20+ (LTS)
- npm, yarn, pnpm или bun

### Глобальная Expo CLI не нужна

Раньше нужно было ставить `expo-cli` глобально. Сейчас используй `npx` — ничего не нужно устанавливать заранее:

```bash
# НЕ нужно делать:
# npm install -g expo-cli

# Правильно — через npx:
npx create-expo-app@latest my-app
```

## Создание проекта

```bash
npx create-expo-app@latest my-app
```

При создании появится вопрос про версию SDK:

```
? Select an Expo SDK version:
❯ Latest (SDK 56)
  For learning with Expo Go (SDK 54) — Compatible with Expo Go on App Store and Play Store
  Other SDK version...
```

**Выбирай "Latest (SDK 56)"** — это актуальная версия, которую используем на курсе.

Затем:
```bash
cd my-app
npm install
```

## Структура проекта (SDK 56, Default шаблон)

```
my-app/
├── src/                      ← весь код приложения
│   ├── app/                  ← экраны (Expo Router)
│   │   ├── _layout.tsx       ← корневой layout (ThemeProvider + табы)
│   │   ├── index.tsx         ← экран Home
│   │   └── explore.tsx       ← экран Explore
│   ├── components/           ← переиспользуемые компоненты
│   │   ├── app-tabs.tsx      ← нижние вкладки (NativeTabs)
│   │   ├── themed-text.tsx   ← Text с поддержкой темы
│   │   └── themed-view.tsx   ← View с поддержкой темы
│   ├── constants/
│   │   └── theme.ts          ← цвета, отступы
│   └── hooks/                ← кастомные хуки
├── assets/                   ← картинки, иконки
├── app.json                  ← конфиг приложения
├── package.json
└── tsconfig.json
```

**Ключевые отличия от SDK 54:**
- Код лежит в `src/` — стандарт как в Next.js, Vite и других современных проектах
- Нет папки `(tabs)/` — вкладки реализованы через компонент `src/components/app-tabs.tsx`
- Табы используют `NativeTabs` — реально нативные компоненты (SwiftUI / Jetpack Compose)

## Как устроена навигация в SDK 56

В SDK 56 нет файловых вкладок через `(tabs)/`. Вместо этого:

```
src/app/_layout.tsx       ← регистрирует оба экрана и подключает app-tabs
src/app/index.tsx         ← экран / (Home)
src/app/explore.tsx       ← экран /explore
src/components/app-tabs.tsx  ← описывает нижние вкладки через NativeTabs
```

Это выглядит иначе чем в старых туториалах — там используется `app/(tabs)/`. Разница подробно разобрана в [sdk54-legacy.md](./sdk54-legacy.md).

## Запуск проекта

```bash
npx expo start
```

После запуска:
- **Браузер** — нажми `w` → откроется веб-версия (основной способ тестирования на курсе)
- **Android эмулятор** — нажми `a` (нужен Android Studio)
- **iOS симулятор** — нажми `i` (только macOS, нужен Xcode)
- **Телефон** — нужен Development Build (разбираем в [sdk-versions.md](./sdk-versions.md))

> **На курсе тестируем в браузере** (`w`). Это быстро, не требует эмуляторов и покрывает 90% учебных задач.

## Как работает Metro Bundler

```
Браузер / телефон          Твой компьютер
       ↑                        |
  localhost:8081         npx expo start
       ↑                        |
   обновление  ←──────  Metro Bundler
                         (сборщик кода)
```

Metro Bundler собирает JS-код и отдаёт его в браузер или на устройство. При изменении файла — автообновление без перезапуска.

## Разница: веб vs React Native

| Веб (HTML/CSS) | React Native |
|----------------|--------------|
| `<div>` | `<View>` |
| `<p>`, `<span>` | `<Text>` |
| `<img>` | `<Image>` |
| `<input>` | `<TextInput>` |
| `<button>` | `<Pressable>` |
| `<ul>`, `<li>` | `<FlatList>` |
| CSS файлы | StyleSheet объекты |
| Flexbox по горизонтали | Flexbox **по вертикали** (по умолчанию!) |

**Важно:** В React Native `flexDirection` по умолчанию — `'column'`. В CSS — `'row'`.

## Первый экран — что видишь в шаблоне

Открой `src/app/index.tsx`. Это главный экран (Home). Шаблон содержит много вспомогательного кода — не пугайся. Суть проста:

```tsx
// src/app/index.tsx — упрощённый вид
import { View, Text } from 'react-native';

export default function HomeScreen() {
  return (
    <View>
      <Text>Привет, мир!</Text>
    </View>
  );
}
```

Компонент — функция, возвращающая JSX с нативными элементами.

---

## Практика

### Задание 1.1 — Первый запуск

1. Установи Node.js 20 LTS если ещё не установлен
2. Создай проект: `npx create-expo-app@latest my-first-app`
3. Выбери **Latest (SDK 56)**
4. `cd my-first-app && npm install`
5. `npx expo start` → нажми `w` чтобы открыть в браузере
6. Найди текст приветствия в `src/app/index.tsx` и замени на своё имя
7. Убедись что изменение отображается в браузере сразу (без перезапуска)

### Задание 1.2 — Изучи структуру

Открой файлы и ответь на вопросы:
- Что делает `src/app/_layout.tsx`?
- Что такое `src/components/app-tabs.tsx` и зачем он нужен?
- Что находится в `app.json` — найди поле `name` и поменяй название
- Что за папка `assets/`?

---

## Дополнительно (попробуй сам)

### Команда reset-project — чистый старт

Шаблон SDK 56 содержит много демо-кода (анимации, подсказки, примеры). Когда хочешь начать свой проект с чистого листа — используй встроенную команду:

```bash
npm run reset-project
```

Она спросит:
```
Do you want to move existing files to /example instead of deleting them? (Y/n):
```

- **Y** (рекомендуется) — весь шаблонный код переедет в папку `/example`. Можешь подсматривать туда как в справочник.
- **N** — шаблонный код удалится насовсем.

После выполнения получишь минимальный проект:

```
src/
└── app/
    ├── _layout.tsx   ← Stack навигатор (чистый)
    └── index.tsx     ← пустой экран с "Edit src/app/index.tsx"
```

`src/app/index.tsx` после сброса:
```tsx
import { Text, View, StyleSheet } from 'react-native';

export default function Index() {
  return (
    <View style={styles.container}>
      <Text>Edit src/app/index.tsx to edit this screen.</Text>
    </View>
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

Это твоя точка старта для любого нового приложения на курсе.

---

## Итог темы

- React Native рендерит нативные компоненты, не HTML
- Expo упрощает разработку, SDK 56 — актуальная версия
- `npx create-expo-app@latest` → выбрать **Latest (SDK 56)**
- Структура SDK 56: код в `src/app/`, `src/components/`, `src/hooks/`
- `npm run reset-project` — убрать шаблонный код и начать чистый проект
- `npx expo start` → `w` — запуск в браузере
- Основные компоненты: `View`, `Text`, `Image`, `TextInput`, `Pressable`

**Следующая тема:** [02-components-jsx.md](./02-components-jsx.md)
