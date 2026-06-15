# Разработано организацией TICODE (https://ticode.online/)

# Тема 9: Работа с API и fetch

## fetch в React Native

`fetch` встроен в React Native — устанавливать ничего не нужно.

```tsx
// GET запрос:
const response = await fetch('https://api.example.com/users');
const data = await response.json();

// POST запрос:
const response = await fetch('https://api.example.com/users', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name: 'Иван', email: 'ivan@example.com' }),
});
const newUser = await response.json();
```

## Правильная обработка ошибок

```tsx
async function loadUser(id: number) {
  const response = await fetch(`https://api.example.com/users/${id}`);

  // fetch не бросает ошибку при 404/500 — нужно проверять вручную!
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }

  return response.json();
}
```

## Паттерн: сервисный слой

Не делай fetch прямо в компоненте. Вынеси в отдельный файл — `services/api.ts`.

```ts
// services/api.ts

const BASE_URL = 'https://jsonplaceholder.typicode.com';

// Базовая функция с обработкой ошибок:
async function request<T>(path: string, options?: RequestInit): Promise<T> {
  const response = await fetch(`${BASE_URL}${path}`, {
    headers: {
      'Content-Type': 'application/json',
      ...options?.headers,
    },
    ...options,
  });

  if (!response.ok) {
    throw new Error(`API Error ${response.status}`);
  }

  return response.json();
}

// Типизированные методы:
export type Post = {
  id: number;
  userId: number;
  title: string;
  body: string;
};

export type User = {
  id: number;
  name: string;
  email: string;
  username: string;
};

export const api = {
  posts: {
    getAll: () => request<Post[]>('/posts'),
    getById: (id: number) => request<Post>(`/posts/${id}`),
    getByUser: (userId: number) => request<Post[]>(`/posts?userId=${userId}`),
    create: (data: Omit<Post, 'id'>) =>
      request<Post>('/posts', { method: 'POST', body: JSON.stringify(data) }),
    update: (id: number, data: Partial<Post>) =>
      request<Post>(`/posts/${id}`, { method: 'PUT', body: JSON.stringify(data) }),
    delete: (id: number) =>
      request<void>(`/posts/${id}`, { method: 'DELETE' }),
  },

  users: {
    getAll: () => request<User[]>('/users'),
    getById: (id: number) => request<User>(`/users/${id}`),
  },
};
```

## Использование сервиса в компоненте

```tsx
// screens/PostsScreen.tsx
import { useState, useEffect } from 'react';
import { api, Post } from '@/services/api';

function PostsScreen() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    api.posts.getAll()
      .then(setPosts)
      .catch(err => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  // ...рендер
}
```

## Авторизация с токеном

```tsx
// services/api.ts — с авторизацией

let authToken: string | null = null;

export function setAuthToken(token: string | null) {
  authToken = token;
}

async function request<T>(path: string, options?: RequestInit): Promise<T> {
  const headers: HeadersInit = {
    'Content-Type': 'application/json',
  };

  if (authToken) {
    headers['Authorization'] = `Bearer ${authToken}`;
  }

  const response = await fetch(`${BASE_URL}${path}`, {
    headers: { ...headers, ...options?.headers },
    ...options,
  });

  if (response.status === 401) {
    // Токен истёк — разлогиниваем
    setAuthToken(null);
    throw new Error('Unauthorized');
  }

  if (!response.ok) {
    throw new Error(`API Error ${response.status}`);
  }

  return response.json();
}
```

## Отмена запросов — AbortController

Если компонент размонтируется пока идёт запрос — нужно его отменить:

```tsx
useEffect(() => {
  const controller = new AbortController();

  async function load() {
    try {
      const res = await fetch('/api/data', { signal: controller.signal });
      const data = await res.json();
      setData(data);
    } catch (err) {
      if (err.name === 'AbortError') return;  // запрос отменён — игнорируем
      setError(err.message);
    }
  }

  load();

  return () => controller.abort();  // отменяем при размонтировании
}, []);
```

## Кастомный хук useFetch

```tsx
// src/hooks/useFetch.ts
import { useState, useEffect, useRef } from 'react';

type State<T> = {
  data: T | null;
  loading: boolean;
  error: string | null;
};

function useFetch<T>(fetchFn: () => Promise<T>, deps: unknown[] = []) {
  const [state, setState] = useState<State<T>>({
    data: null,
    loading: true,
    error: null,
  });

  const mountedRef = useRef(true);

  useEffect(() => {
    mountedRef.current = true;
    setState(prev => ({ ...prev, loading: true, error: null }));

    fetchFn()
      .then(data => {
        if (mountedRef.current) {
          setState({ data, loading: false, error: null });
        }
      })
      .catch(err => {
        if (mountedRef.current) {
          setState({ data: null, loading: false, error: err.message });
        }
      });

    return () => { mountedRef.current = false; };
  }, deps);

  return state;
}

// Использование:
function UserScreen({ userId }: { userId: number }) {
  const { data: user, loading, error } = useFetch(
    () => api.users.getById(userId),
    [userId]
  );

  if (loading) return <ActivityIndicator />;
  if (error) return <Text style={{ color: 'red' }}>{error}</Text>;
  if (!user) return null;

  return <Text>{user.name}</Text>;
}
```

## Мутации — создание, обновление, удаление

```tsx
function CreatePostScreen() {
  const [title, setTitle] = useState('');
  const [body, setBody] = useState('');
  const [submitting, setSubmitting] = useState(false);
  const router = useRouter();

  const handleCreate = async () => {
    if (!title.trim() || !body.trim()) return;

    setSubmitting(true);
    try {
      const post = await api.posts.create({ title, body, userId: 1 });
      Alert.alert('Успех', `Пост #${post.id} создан!`);
      router.back();
    } catch (err) {
      Alert.alert('Ошибка', 'Не удалось создать пост');
    } finally {
      setSubmitting(false);
    }
  };

  return (
    <View style={{ padding: 16 }}>
      <TextInput value={title} onChangeText={setTitle} placeholder="Заголовок" />
      <TextInput value={body} onChangeText={setBody} placeholder="Текст" multiline />
      <Pressable onPress={handleCreate} disabled={submitting}>
        {submitting
          ? <ActivityIndicator color="#fff" />
          : <Text style={{ color: '#fff' }}>Создать</Text>
        }
      </Pressable>
    </View>
  );
}
```

## Работа с изображениями / файлами

Для загрузки файлов нужно использовать `FormData`:

```tsx
const uploadAvatar = async (imageUri: string) => {
  const formData = new FormData();

  formData.append('avatar', {
    uri: imageUri,
    name: 'avatar.jpg',
    type: 'image/jpeg',
  } as any);

  const response = await fetch('https://api.example.com/upload', {
    method: 'POST',
    headers: {
      'Content-Type': 'multipart/form-data',
    },
    body: formData,
  });

  return response.json();
};
```

## Рекомендуемые библиотеки

Для серьёзных проектов используй:

**TanStack Query (React Query)** — лучший инструмент для работы с API:
```bash
npx expo install @tanstack/react-query
```

```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

// Загрузка:
const { data: posts, isLoading, error } = useQuery({
  queryKey: ['posts'],
  queryFn: api.posts.getAll,
});

// Мутация:
const queryClient = useQueryClient();
const mutation = useMutation({
  mutationFn: api.posts.create,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['posts'] });
  },
});
```

TanStack Query даёт кэширование, повторные попытки, фоновое обновление и многое другое автоматически.

---

## Практика

### Задание 9.1 — Список пользователей с постами

Создай приложение:
1. Экран: список пользователей (`/users`)
2. По нажатию: экран пользователя с его постами (`/users/[id]`)
3. По нажатию на пост: экран поста с телом и комментариями (`/posts/[id]`)
4. Используй `https://jsonplaceholder.typicode.com`

### Задание 9.2 — CRUD для постов

Создай экран для управления постами:
- Список постов с кнопкой "Создать"
- Форма создания (title + body)
- Кнопка "Удалить" у каждого поста (с Alert подтверждением)
- Кнопка "Редактировать" — открывает форму с текущими данными

---

## Дополнительно (попробуй сам)

**Задача:** Добавь retry-логику к `request()`:

```ts
async function request<T>(
  path: string,
  options?: RequestInit,
  retries = 3
): Promise<T> {
  try {
    const res = await fetch(`${BASE_URL}${path}`, options);
    if (!res.ok) throw new Error(`${res.status}`);
    return res.json();
  } catch (err) {
    if (retries > 0) {
      await new Promise(r => setTimeout(r, 1000));  // ждём секунду
      return request(path, options, retries - 1);
    }
    throw err;
  }
}
```

---

## Итог темы

- `fetch` встроен, не нужно устанавливать
- Проверяй `response.ok` — fetch не кидает ошибку при 4xx/5xx
- Выноси API вызовы в сервисный слой `services/api.ts`
- `AbortController` — отменяй запросы при размонтировании
- Кастомный хук `useFetch` — переиспользуемая логика загрузки
- Для production — используй TanStack Query

**Следующая тема:** [10-storage.md](./10-storage.md)
