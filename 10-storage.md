# Разработано организацией TICODE (https://ticode.online/)

# Тема 10: AsyncStorage и локальные данные

## Почему нужно локальное хранилище?

- Сохранить токен авторизации между сессиями
- Кэшировать данные для работы офлайн
- Хранить настройки пользователя
- Запомнить что пользователь уже видел

В React Native нет `localStorage` из браузера. Основной инструмент — **AsyncStorage**.

## Установка AsyncStorage

```bash
npx expo install @react-native-async-storage/async-storage
```

## Базовые операции

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

// Сохранить строку:
await AsyncStorage.setItem('username', 'Иван');

// Прочитать строку:
const username = await AsyncStorage.getItem('username');
// null если ключ не найден

// Удалить:
await AsyncStorage.removeItem('username');

// Сохранить объект (нужно JSON.stringify):
await AsyncStorage.setItem('user', JSON.stringify({ id: 1, name: 'Иван' }));

// Прочитать объект:
const raw = await AsyncStorage.getItem('user');
const user = raw ? JSON.parse(raw) : null;

// Удалить несколько ключей:
await AsyncStorage.multiRemove(['token', 'user']);

// Получить все ключи:
const keys = await AsyncStorage.getAllKeys();

// Очистить всё:
await AsyncStorage.clear();
```

## Сервис для работы с хранилищем

Не разбрасывай AsyncStorage по всему коду — сделай обёртку:

```ts
// services/storage.ts
import AsyncStorage from '@react-native-async-storage/async-storage';

const KEYS = {
  AUTH_TOKEN: '@auth_token',
  USER: '@user',
  SETTINGS: '@settings',
  ONBOARDING_DONE: '@onboarding_done',
} as const;

type Settings = {
  theme: 'light' | 'dark';
  language: string;
  notifications: boolean;
};

export const storage = {
  // Токен авторизации:
  async getToken(): Promise<string | null> {
    return AsyncStorage.getItem(KEYS.AUTH_TOKEN);
  },
  async setToken(token: string): Promise<void> {
    await AsyncStorage.setItem(KEYS.AUTH_TOKEN, token);
  },
  async removeToken(): Promise<void> {
    await AsyncStorage.removeItem(KEYS.AUTH_TOKEN);
  },

  // Настройки:
  async getSettings(): Promise<Settings | null> {
    const raw = await AsyncStorage.getItem(KEYS.SETTINGS);
    return raw ? JSON.parse(raw) : null;
  },
  async saveSettings(settings: Settings): Promise<void> {
    await AsyncStorage.setItem(KEYS.SETTINGS, JSON.stringify(settings));
  },

  // Флаги:
  async isOnboardingDone(): Promise<boolean> {
    const val = await AsyncStorage.getItem(KEYS.ONBOARDING_DONE);
    return val === 'true';
  },
  async setOnboardingDone(): Promise<void> {
    await AsyncStorage.setItem(KEYS.ONBOARDING_DONE, 'true');
  },

  // Очистка при выходе:
  async clearAll(): Promise<void> {
    await AsyncStorage.multiRemove(Object.values(KEYS));
  },
};
```

## Кастомный хук useStorage

```tsx
// src/hooks/useStorage.ts
import { useState, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';

function useStorage<T>(key: string, defaultValue: T) {
  const [value, setValue] = useState<T>(defaultValue);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    AsyncStorage.getItem(key)
      .then(raw => {
        if (raw !== null) {
          setValue(JSON.parse(raw));
        }
      })
      .finally(() => setLoading(false));
  }, [key]);

  const save = async (newValue: T) => {
    setValue(newValue);
    await AsyncStorage.setItem(key, JSON.stringify(newValue));
  };

  const remove = async () => {
    setValue(defaultValue);
    await AsyncStorage.removeItem(key);
  };

  return { value, loading, save, remove };
}

// Использование:
function SettingsScreen() {
  const { value: theme, save: setTheme } = useStorage<'light' | 'dark'>('theme', 'light');

  return (
    <Switch
      value={theme === 'dark'}
      onValueChange={(isDark) => setTheme(isDark ? 'dark' : 'light')}
    />
  );
}
```

## Авторизация с персистентным токеном

```tsx
// contexts/AuthContext.tsx
import { createContext, useContext, useState, useEffect } from 'react';
import { storage } from '@/services/storage';

type AuthContextType = {
  token: string | null;
  isLoading: boolean;
  login: (token: string) => Promise<void>;
  logout: () => Promise<void>;
};

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [token, setToken] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  // При запуске — проверяем сохранённый токен
  useEffect(() => {
    storage.getToken()
      .then(setToken)
      .finally(() => setIsLoading(false));
  }, []);

  const login = async (newToken: string) => {
    await storage.setToken(newToken);
    setToken(newToken);
  };

  const logout = async () => {
    await storage.removeToken();
    setToken(null);
  };

  return (
    <AuthContext.Provider value={{ token, isLoading, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth вне AuthProvider');
  return ctx;
}
```

## Expo SecureStore — для чувствительных данных

Токены и пароли лучше хранить в защищённом хранилище:

```bash
npx expo install expo-secure-store
```

```tsx
import * as SecureStore from 'expo-secure-store';

// Сохранить:
await SecureStore.setItemAsync('token', 'secret_jwt_token_here');

// Прочитать:
const token = await SecureStore.getItemAsync('token');

// Удалить:
await SecureStore.deleteItemAsync('token');
```

SecureStore использует Keychain (iOS) и Keystore (Android) — данные зашифрованы.

**Правило:** AsyncStorage — для несекретных данных (настройки, кэш). SecureStore — для токенов, паролей.

## MMKV — быстрая альтернатива AsyncStorage

Если производительность важна (много операций), используй MMKV:

```bash
npx expo install react-native-mmkv
```

```tsx
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV();

// Синхронный! (в отличие от AsyncStorage)
storage.set('name', 'Иван');
const name = storage.getString('name');

storage.set('age', 25);
const age = storage.getNumber('age');

storage.set('isDark', true);
const isDark = storage.getBoolean('isDark');

storage.delete('name');
```

MMKV в ~30 раз быстрее AsyncStorage и работает синхронно.

## Кэширование данных API

```tsx
// src/hooks/useCachedFetch.ts
import { useState, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';

function useCachedFetch<T>(url: string, cacheMinutes = 5) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const cacheKey = `cache_${url}`;

    async function load() {
      // Сначала проверяем кэш:
      const cached = await AsyncStorage.getItem(cacheKey);
      if (cached) {
        const { data, timestamp } = JSON.parse(cached);
        const age = (Date.now() - timestamp) / 1000 / 60;  // в минутах

        if (age < cacheMinutes) {
          setData(data);
          setLoading(false);
          return;
        }
      }

      // Кэш устарел — загружаем:
      try {
        const res = await fetch(url);
        const freshData = await res.json();
        setData(freshData);
        await AsyncStorage.setItem(cacheKey, JSON.stringify({
          data: freshData,
          timestamp: Date.now(),
        }));
      } catch (err) {
        // Если нет сети — показываем устаревший кэш:
        if (cached) {
          setData(JSON.parse(cached).data);
        }
      } finally {
        setLoading(false);
      }
    }

    load();
  }, [url]);

  return { data, loading };
}
```

---

## Практика

### Задание 10.1 — Персистентный список задач

Доработай TodoList из Темы 4:
- Сохраняй список в AsyncStorage
- При открытии приложения — восстанавливай список
- Показывай ActivityIndicator пока данные загружаются

### Задание 10.2 — Онбординг

Создай онбординг (экраны приветствия):
- 3 экрана-слайда с описанием функций
- Кнопка "Пропустить" и "Далее"
- После последнего слайда — кнопка "Начать"
- Если onboarding уже был просмотрен — сразу показывай главный экран
- Сохраняй флаг `onboarding_done` в AsyncStorage

---

## Дополнительно (попробуй сам)

**Задача:** История поиска

Добавь в экран поиска историю последних 10 запросов:
- При поиске — сохраняй запрос в AsyncStorage
- Показывай последние 5 запросов под поисковой строкой
- Кнопка "Очистить историю"

---

## Итог темы

- `AsyncStorage` — key-value хранилище, асинхронное, строки
- Объекты сохраняй через `JSON.stringify` / `JSON.parse`
- Вынеси в сервис `storage.ts` — не разбрасывай по компонентам
- `SecureStore` — для токенов и паролей (зашифровано)
- `MMKV` — если нужна скорость
- Кэшируй API ответы для работы офлайн

**Следующая тема:** [11-context.md](./11-context.md)
