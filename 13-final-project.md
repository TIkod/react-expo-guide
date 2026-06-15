# Разработано организацией TICODE (https://ticode.online/)

# Тема 13: Финальный проект — Notes App

## Описание проекта

Создай полноценное приложение для заметок с авторизацией. Это синтез всех тем курса.

**Что будет в проекте:**
- Авторизация (mock) с сохранением сессии
- CRUD для заметок (создать, читать, обновить, удалить)
- Поиск по заметкам
- Тёмная / светлая тема
- Локальное хранение данных
- Нативные функции (haptics, share)

---

## Структура проекта

```
notes-app/
├── app/
│   ├── _layout.tsx              ← корневой layout с провайдерами
│   ├── index.tsx                ← редирект на auth или app
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   └── login.tsx            ← экран входа
│   └── (app)/
│       ├── _layout.tsx          ← tabs layout
│       ├── index.tsx            ← список заметок
│       ├── note/
│       │   ├── new.tsx          ← создать заметку
│       │   └── [id].tsx         ← просмотр/редактирование
│       └── settings.tsx         ← настройки
├── components/
│   ├── NoteCard.tsx
│   ├── SearchBar.tsx
│   ├── Button.tsx
│   └── Input.tsx
├── contexts/
│   ├── AuthContext.tsx
│   ├── ThemeContext.tsx
│   └── NotesContext.tsx
├── hooks/
│   ├── useDebounce.ts
│   └── useNotes.ts
├── services/
│   └── storage.ts
├── constants/
│   └── Colors.ts
└── types/
    └── index.ts
```

---

## Шаг 1: Настройка проекта

```bash
npx create-expo-app@latest notes-app
cd notes-app
npx expo install @react-native-async-storage/async-storage expo-haptics expo-secure-store
```

---

## Шаг 2: Типы и константы

```ts
// types/index.ts
export type Note = {
  id: string;
  title: string;
  content: string;
  color: string;
  createdAt: number;
  updatedAt: number;
  isPinned: boolean;
};

export type User = {
  id: string;
  name: string;
  email: string;
};
```

```ts
// src/constants/Colors.ts
export const Colors = {
  light: {
    primary: '#007AFF',
    background: '#F2F2F7',
    surface: '#FFFFFF',
    text: '#1C1C1E',
    textSecondary: '#8E8E93',
    border: '#C6C6C8',
    error: '#FF3B30',
    success: '#34C759',
  },
  dark: {
    primary: '#0A84FF',
    background: '#000000',
    surface: '#1C1C1E',
    text: '#FFFFFF',
    textSecondary: '#8E8E93',
    border: '#38383A',
    error: '#FF453A',
    success: '#30D158',
  },
};

export const NoteColors = ['#FFE066', '#AFF5B4', '#BAE6FD', '#FCA5A5', '#E9D5FF', '#FFFFFF'];
```

---

## Шаг 3: ThemeContext

```tsx
// contexts/ThemeContext.tsx
import { createContext, useContext, useState, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { Colors } from '@/constants/Colors';

type ColorScheme = 'light' | 'dark';

type ThemeContextType = {
  scheme: ColorScheme;
  colors: typeof Colors.light;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextType | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [scheme, setScheme] = useState<ColorScheme>('light');

  useEffect(() => {
    AsyncStorage.getItem('@theme').then(saved => {
      if (saved === 'dark' || saved === 'light') setScheme(saved);
    });
  }, []);

  const toggleTheme = async () => {
    const next = scheme === 'light' ? 'dark' : 'light';
    setScheme(next);
    await AsyncStorage.setItem('@theme', next);
  };

  return (
    <ThemeContext.Provider value={{
      scheme,
      colors: Colors[scheme],
      toggleTheme,
    }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme вне ThemeProvider');
  return ctx;
}
```

---

## Шаг 4: NotesContext

```tsx
// contexts/NotesContext.tsx
import { createContext, useContext, useState, useEffect, useCallback } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { Note } from '@/types';

type NotesContextType = {
  notes: Note[];
  isLoading: boolean;
  createNote: (title: string, content: string, color: string) => Promise<Note>;
  updateNote: (id: string, updates: Partial<Note>) => Promise<void>;
  deleteNote: (id: string) => Promise<void>;
  togglePin: (id: string) => Promise<void>;
};

const NotesContext = createContext<NotesContextType | null>(null);
const STORAGE_KEY = '@notes';

export function NotesProvider({ children }: { children: React.ReactNode }) {
  const [notes, setNotes] = useState<Note[]>([]);
  const [isLoading, setIsLoading] = useState(true);

  // Загрузка при старте
  useEffect(() => {
    AsyncStorage.getItem(STORAGE_KEY)
      .then(raw => {
        if (raw) setNotes(JSON.parse(raw));
      })
      .finally(() => setIsLoading(false));
  }, []);

  // Сохранение при изменении
  const save = async (newNotes: Note[]) => {
    setNotes(newNotes);
    await AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(newNotes));
  };

  const createNote = useCallback(async (title: string, content: string, color: string): Promise<Note> => {
    const note: Note = {
      id: Date.now().toString(),
      title,
      content,
      color,
      createdAt: Date.now(),
      updatedAt: Date.now(),
      isPinned: false,
    };
    await save([note, ...notes]);
    return note;
  }, [notes]);

  const updateNote = useCallback(async (id: string, updates: Partial<Note>) => {
    const updated = notes.map(n =>
      n.id === id ? { ...n, ...updates, updatedAt: Date.now() } : n
    );
    await save(updated);
  }, [notes]);

  const deleteNote = useCallback(async (id: string) => {
    await save(notes.filter(n => n.id !== id));
  }, [notes]);

  const togglePin = useCallback(async (id: string) => {
    const updated = notes.map(n =>
      n.id === id ? { ...n, isPinned: !n.isPinned } : n
    );
    // Закреплённые — сверху:
    await save([
      ...updated.filter(n => n.isPinned),
      ...updated.filter(n => !n.isPinned),
    ]);
  }, [notes]);

  return (
    <NotesContext.Provider value={{ notes, isLoading, createNote, updateNote, deleteNote, togglePin }}>
      {children}
    </NotesContext.Provider>
  );
}

export function useNotes() {
  const ctx = useContext(NotesContext);
  if (!ctx) throw new Error('useNotes вне NotesProvider');
  return ctx;
}
```

---

## Шаг 5: Корневой layout с провайдерами

```tsx
// src/app/_layout.tsx
import { Stack } from 'expo-router';
import { ThemeProvider } from '@/contexts/ThemeContext';
import { AuthProvider } from '@/contexts/AuthContext';
import { NotesProvider } from '@/contexts/NotesContext';

export default function RootLayout() {
  return (
    <ThemeProvider>
      <AuthProvider>
        <NotesProvider>
          <Stack screenOptions={{ headerShown: false }} />
        </NotesProvider>
      </AuthProvider>
    </ThemeProvider>
  );
}
```

---

## Шаг 6: Экран со списком заметок

```tsx
// app/(app)/index.tsx
import { useState, useMemo } from 'react';
import { View, FlatList, Text, Pressable, StyleSheet, Alert } from 'react-native';
import { useRouter } from 'expo-router';
import * as Haptics from 'expo-haptics';
import { useNotes } from '@/contexts/NotesContext';
import { useTheme } from '@/contexts/ThemeContext';
import { useDebounce } from '@/hooks/useDebounce';
import NoteCard from '@/components/NoteCard';
import SearchBar from '@/components/SearchBar';

export default function NotesScreen() {
  const { notes, deleteNote, isLoading } = useNotes();
  const { colors } = useTheme();
  const router = useRouter();
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  const filteredNotes = useMemo(() => {
    if (!debouncedQuery) return notes;
    return notes.filter(n =>
      n.title.toLowerCase().includes(debouncedQuery.toLowerCase()) ||
      n.content.toLowerCase().includes(debouncedQuery.toLowerCase())
    );
  }, [notes, debouncedQuery]);

  const handleDelete = (id: string, title: string) => {
    Alert.alert('Удалить заметку?', title, [
      { text: 'Отмена', style: 'cancel' },
      {
        text: 'Удалить',
        style: 'destructive',
        onPress: async () => {
          await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Warning);
          deleteNote(id);
        },
      },
    ]);
  };

  return (
    <View style={[styles.container, { backgroundColor: colors.background }]}>
      <View style={styles.header}>
        <Text style={[styles.title, { color: colors.text }]}>Заметки</Text>
        <Pressable
          onPress={() => router.push('/(app)/note/new')}
          style={[styles.addButton, { backgroundColor: colors.primary }]}
        >
          <Text style={styles.addButtonText}>+</Text>
        </Pressable>
      </View>

      <SearchBar value={query} onChangeText={setQuery} />

      <FlatList
        data={filteredNotes}
        keyExtractor={(item) => item.id}
        renderItem={({ item }) => (
          <NoteCard
            note={item}
            onPress={() => router.push(`/(app)/note/${item.id}`)}
            onLongPress={() => handleDelete(item.id, item.title)}
          />
        )}
        numColumns={2}
        columnWrapperStyle={{ gap: 12, paddingHorizontal: 16 }}
        contentContainerStyle={{ paddingVertical: 8, gap: 12 }}
        ListEmptyComponent={
          <Text style={[styles.empty, { color: colors.textSecondary }]}>
            {query ? 'Ничего не найдено' : 'Нет заметок. Создай первую!'}
          </Text>
        }
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingHorizontal: 16,
    paddingTop: 60,
    paddingBottom: 16,
  },
  title: { fontSize: 34, fontWeight: 'bold' },
  addButton: {
    width: 44,
    height: 44,
    borderRadius: 22,
    justifyContent: 'center',
    alignItems: 'center',
  },
  addButtonText: { color: '#fff', fontSize: 28, lineHeight: 32 },
  empty: { textAlign: 'center', marginTop: 80, fontSize: 16 },
});
```

---

## Шаг 7: Компонент NoteCard

```tsx
// src/components/NoteCard.tsx
import { Pressable, Text, View, StyleSheet } from 'react-native';
import { Note } from '@/types';
import { useTheme } from '@/contexts/ThemeContext';

type Props = {
  note: Note;
  onPress: () => void;
  onLongPress: () => void;
};

export default function NoteCard({ note, onPress, onLongPress }: Props) {
  const { colors } = useTheme();

  const formatDate = (ts: number) => {
    return new Date(ts).toLocaleDateString('ru-RU', { day: 'numeric', month: 'short' });
  };

  return (
    <Pressable
      style={[styles.card, { backgroundColor: note.color, flex: 1 }]}
      onPress={onPress}
      onLongPress={onLongPress}
    >
      {note.isPinned && <Text style={styles.pin}>📌</Text>}
      <Text style={[styles.title, { color: '#1C1C1E' }]} numberOfLines={2}>
        {note.title || 'Без заголовка'}
      </Text>
      <Text style={[styles.content, { color: '#3C3C43' }]} numberOfLines={5}>
        {note.content}
      </Text>
      <Text style={[styles.date, { color: '#6C6C70' }]}>
        {formatDate(note.updatedAt)}
      </Text>
    </Pressable>
  );
}

const styles = StyleSheet.create({
  card: {
    borderRadius: 12,
    padding: 14,
    minHeight: 120,
  },
  pin: { fontSize: 12, marginBottom: 4 },
  title: { fontSize: 15, fontWeight: '600', marginBottom: 6 },
  content: { fontSize: 13, lineHeight: 18, flex: 1 },
  date: { fontSize: 11, marginTop: 8 },
});
```

---

## Шаг 8: Экран создания/редактирования

```tsx
// app/(app)/note/[id].tsx (также new.tsx с похожей логикой)
import { useState, useEffect } from 'react';
import { View, TextInput, ScrollView, Pressable, Text, Share, StyleSheet } from 'react-native';
import { useLocalSearchParams, useRouter } from 'expo-router';
import * as Haptics from 'expo-haptics';
import { useNotes } from '@/contexts/NotesContext';
import { useTheme } from '@/contexts/ThemeContext';
import { NoteColors } from '@/constants/Colors';

export default function NoteScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const { notes, createNote, updateNote } = useNotes();
  const { colors } = useTheme();
  const router = useRouter();

  const existingNote = notes.find(n => n.id === id);

  const [title, setTitle] = useState(existingNote?.title ?? '');
  const [content, setContent] = useState(existingNote?.content ?? '');
  const [color, setColor] = useState(existingNote?.color ?? NoteColors[0]);

  const handleSave = async () => {
    if (!title.trim() && !content.trim()) {
      router.back();
      return;
    }

    await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);

    if (existingNote) {
      await updateNote(existingNote.id, { title, content, color });
    } else {
      await createNote(title, content, color);
    }
    router.back();
  };

  const handleShare = async () => {
    await Share.share({
      title,
      message: `${title}\n\n${content}`,
    });
  };

  return (
    <View style={[styles.container, { backgroundColor: color }]}>
      <View style={styles.header}>
        <Pressable onPress={() => router.back()}>
          <Text style={styles.back}>←</Text>
        </Pressable>
        <View style={{ flexDirection: 'row', gap: 16 }}>
          <Pressable onPress={handleShare}>
            <Text style={styles.action}>Поделиться</Text>
          </Pressable>
          <Pressable onPress={handleSave}>
            <Text style={[styles.action, { fontWeight: 'bold' }]}>Сохранить</Text>
          </Pressable>
        </View>
      </View>

      {/* Выбор цвета */}
      <View style={styles.colorPicker}>
        {NoteColors.map(c => (
          <Pressable
            key={c}
            style={[styles.colorDot, { backgroundColor: c }, color === c && styles.colorDotSelected]}
            onPress={() => setColor(c)}
          />
        ))}
      </View>

      <ScrollView style={styles.editor} keyboardDismissMode="interactive">
        <TextInput
          value={title}
          onChangeText={setTitle}
          placeholder="Заголовок"
          placeholderTextColor="#999"
          style={styles.titleInput}
          multiline
        />
        <TextInput
          value={content}
          onChangeText={setContent}
          placeholder="Начни писать..."
          placeholderTextColor="#999"
          style={styles.contentInput}
          multiline
          textAlignVertical="top"
          autoFocus={!existingNote}
        />
      </ScrollView>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1 },
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingTop: 60,
    paddingHorizontal: 16,
    paddingBottom: 8,
  },
  back: { fontSize: 24 },
  action: { fontSize: 16, color: '#007AFF' },
  colorPicker: {
    flexDirection: 'row',
    paddingHorizontal: 16,
    gap: 10,
    paddingVertical: 8,
  },
  colorDot: { width: 26, height: 26, borderRadius: 13 },
  colorDotSelected: { borderWidth: 3, borderColor: '#007AFF' },
  editor: { flex: 1, paddingHorizontal: 16 },
  titleInput: { fontSize: 26, fontWeight: 'bold', marginBottom: 12, color: '#1C1C1E' },
  contentInput: { fontSize: 16, lineHeight: 24, color: '#1C1C1E', minHeight: 400 },
});
```

---

## Чеклист завершения проекта

### Обязательно:
- [ ] Авторизация (mock) с сохранением токена в SecureStore
- [ ] Список заметок с FlatList (сетка 2 колонки)
- [ ] Создание заметки с заголовком, текстом, выбором цвета
- [ ] Редактирование заметки
- [ ] Удаление с подтверждением Alert
- [ ] Поиск по заметкам (с debounce)
- [ ] Закрепление заметок (isPinned)
- [ ] Тёмная/светлая тема с сохранением
- [ ] Haptics при сохранении и удалении

### Дополнительно (для портфолио):
- [ ] Сортировка (по дате, по названию)
- [ ] Категории/теги
- [ ] Экспорт в файл
- [ ] Поиск с выделением найденного текста
- [ ] Анимации переходов (Reanimated)
- [ ] Виджет с последними заметками

---

## Итог курса

Ты прошёл путь от нуля до уровня Junior-разработчика React Native Expo 2026.

### Что ты знаешь:

| Тема | Навык |
|------|-------|
| Компоненты | View, Text, Image, Pressable, ScrollView |
| Стили | StyleSheet, Flexbox, адаптивность |
| State & Props | Данные, поднятие состояния |
| Хуки | useState, useEffect, useRef, useMemo, useCallback |
| Навигация | Expo Router: Stack, Tabs, динамические роуты |
| Списки | FlatList, SectionList, виртуализация |
| Формы | TextInput, валидация, KeyboardAvoidingView |
| API | fetch, сервисный слой, обработка ошибок |
| Хранение | AsyncStorage, SecureStore |
| Состояние | Context API, Zustand |
| Нативное | Камера, геолокация, haptics, уведомления |

### Что дальше (после Junior):

1. **TypeScript** — углублённо: generics, utility types
2. **TanStack Query** — профессиональная работа с API
3. **Testing** — Jest + React Native Testing Library
4. **Performance** — профилирование, оптимизация рендеров
5. **CI/CD** — EAS Build, Expo Updates
6. **Zustand / Redux Toolkit** — управление состоянием в крупных проектах
7. **Native Modules** — написание собственных нативных модулей

**Удачи в развитии! 🚀**
