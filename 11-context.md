# Разработано организацией TICODE (https://ticode.online/)

# Тема 11: Context API и управление состоянием

## Проблема: Prop Drilling

Когда данные нужно передать через много уровней компонентов:

```
App (есть user)
  └── HomeScreen
        └── Header
              └── UserAvatar (нужен user)
```

Без Context нужно передавать `user` через каждый компонент — это prop drilling.

```tsx
// Плохо — передаём user через каждый уровень:
<App user={user}>
  <HomeScreen user={user}>
    <Header user={user}>
      <UserAvatar user={user} />  // <- вот тут нужен
    </Header>
  </HomeScreen>
</App>
```

## Context API — решение

Context позволяет компоненту читать данные напрямую, минуя промежуточные уровни.

### Создание контекста

```tsx
// contexts/ThemeContext.tsx
import { createContext, useContext, useState } from 'react';

type Theme = 'light' | 'dark';

type ThemeContextType = {
  theme: Theme;
  toggleTheme: () => void;
};

// 1. Создаём контекст:
const ThemeContext = createContext<ThemeContextType | null>(null);

// 2. Создаём Provider (обёртку):
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light');

  const toggleTheme = () => setTheme(prev => prev === 'light' ? 'dark' : 'light');

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// 3. Хук для удобного использования:
export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme вне ThemeProvider');
  return ctx;
}
```

### Подключение Provider

```tsx
// src/app/_layout.tsx
import { ThemeProvider } from '@/contexts/ThemeContext';

export default function RootLayout() {
  return (
    <ThemeProvider>
      <Stack>
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      </Stack>
    </ThemeProvider>
  );
}
```

### Использование в любом компоненте

```tsx
// Где угодно в дереве:
function UserAvatar() {
  const { theme } = useTheme();  // нет prop drilling!

  return (
    <View style={{ backgroundColor: theme === 'dark' ? '#1C1C1E' : '#fff' }}>
      ...
    </View>
  );
}

function SettingsScreen() {
  const { theme, toggleTheme } = useTheme();

  return (
    <Pressable onPress={toggleTheme}>
      <Text>Тема: {theme}</Text>
    </Pressable>
  );
}
```

## Полноценный пример — AuthContext

```tsx
// contexts/AuthContext.tsx
import { createContext, useContext, useState, useEffect } from 'react';
import { storage } from '@/services/storage';
import { api } from '@/services/api';

type User = {
  id: number;
  name: string;
  email: string;
};

type AuthContextType = {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => Promise<void>;
};

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [token, setToken] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  // Восстанавливаем сессию при запуске
  useEffect(() => {
    async function restoreSession() {
      try {
        const savedToken = await storage.getToken();
        if (savedToken) {
          // Можно проверить токен на сервере:
          // const userData = await api.auth.me(savedToken);
          setToken(savedToken);
          // setUser(userData);
        }
      } finally {
        setIsLoading(false);
      }
    }
    restoreSession();
  }, []);

  const login = async (email: string, password: string) => {
    // const { token, user } = await api.auth.login({ email, password });
    const fakeToken = 'fake-jwt-token';
    const fakeUser = { id: 1, name: 'Иван', email };

    await storage.setToken(fakeToken);
    setToken(fakeToken);
    setUser(fakeUser);
  };

  const logout = async () => {
    await storage.removeToken();
    setToken(null);
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{
      user,
      token,
      isLoading,
      isAuthenticated: !!token,
      login,
      logout,
    }}>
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

## Несколько контекстов

```tsx
// src/app/_layout.tsx
export default function RootLayout() {
  return (
    <AuthProvider>
      <ThemeProvider>
        <CartProvider>
          <Stack>...</Stack>
        </CartProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}
```

## CartContext — практический пример

```tsx
// contexts/CartContext.tsx
import { createContext, useContext, useState, useCallback } from 'react';

type Product = { id: number; name: string; price: number };
type CartItem = Product & { quantity: number };

type CartContextType = {
  items: CartItem[];
  totalItems: number;
  totalPrice: number;
  addItem: (product: Product) => void;
  removeItem: (id: number) => void;
  updateQuantity: (id: number, quantity: number) => void;
  clearCart: () => void;
};

const CartContext = createContext<CartContextType | null>(null);

export function CartProvider({ children }: { children: React.ReactNode }) {
  const [items, setItems] = useState<CartItem[]>([]);

  const addItem = useCallback((product: Product) => {
    setItems(prev => {
      const existing = prev.find(i => i.id === product.id);
      if (existing) {
        return prev.map(i =>
          i.id === product.id ? { ...i, quantity: i.quantity + 1 } : i
        );
      }
      return [...prev, { ...product, quantity: 1 }];
    });
  }, []);

  const removeItem = useCallback((id: number) => {
    setItems(prev => prev.filter(i => i.id !== id));
  }, []);

  const updateQuantity = useCallback((id: number, quantity: number) => {
    if (quantity <= 0) {
      setItems(prev => prev.filter(i => i.id !== id));
    } else {
      setItems(prev => prev.map(i => i.id === id ? { ...i, quantity } : i));
    }
  }, []);

  const clearCart = useCallback(() => setItems([]), []);

  const totalItems = items.reduce((sum, i) => sum + i.quantity, 0);
  const totalPrice = items.reduce((sum, i) => sum + i.price * i.quantity, 0);

  return (
    <CartContext.Provider value={{
      items, totalItems, totalPrice,
      addItem, removeItem, updateQuantity, clearCart,
    }}>
      {children}
    </CartContext.Provider>
  );
}

export function useCart() {
  const ctx = useContext(CartContext);
  if (!ctx) throw new Error('useCart вне CartProvider');
  return ctx;
}
```

## Zustand — лучше для сложных случаев

Для больших приложений Context неудобен. Zustand — простое и популярное решение:

```bash
npx expo install zustand
```

```tsx
// stores/cartStore.ts
import { create } from 'zustand';

type CartStore = {
  items: CartItem[];
  addItem: (product: Product) => void;
  removeItem: (id: number) => void;
  total: () => number;
};

export const useCartStore = create<CartStore>((set, get) => ({
  items: [],

  addItem: (product) => set(state => {
    const existing = state.items.find(i => i.id === product.id);
    if (existing) {
      return {
        items: state.items.map(i =>
          i.id === product.id ? { ...i, quantity: i.quantity + 1 } : i
        ),
      };
    }
    return { items: [...state.items, { ...product, quantity: 1 }] };
  }),

  removeItem: (id) => set(state => ({
    items: state.items.filter(i => i.id !== id),
  })),

  total: () => get().items.reduce((sum, i) => sum + i.price * i.quantity, 0),
}));

// Использование (без Provider!):
function ProductCard({ product }) {
  const addItem = useCartStore(state => state.addItem);

  return (
    <Pressable onPress={() => addItem(product)}>
      <Text>В корзину</Text>
    </Pressable>
  );
}

function CartIcon() {
  const itemCount = useCartStore(state => state.items.length);

  return <Text>{itemCount}</Text>;
}
```

**Zustand vs Context:**
- Context: встроен, хорош для небольших данных (тема, авторизация)
- Zustand: лучше для бизнес-логики (корзина, сложные состояния)

---

## Практика

### Задание 11.1 — Тема приложения

Создай светлую/тёмную тему через ThemeContext:
- Две цветовые схемы: light и dark
- Переключатель в настройках
- Сохрани выбор в AsyncStorage (перезагрузка сохраняет тему)
- Применяй тему ко всем экранам: фон, текст, кнопки

### Задание 11.2 — Корзина покупок

Создай мини-магазин с CartContext:
- Экран каталога: список товаров, кнопка "В корзину"
- Бейдж с количеством товаров на иконке корзины
- Экран корзины: список, изменение количества, удаление, итог
- Кнопка "Оформить" — Alert с суммой, очищает корзину

---

## Дополнительно (попробуй сам)

**Задача:** Добавь персистентность корзины через AsyncStorage.

В CartContext при изменении `items` — сохраняй в AsyncStorage. При загрузке приложения — восстанавливай.

Используй `useEffect` следящий за `items`.

---

## Итог темы

- Context решает prop drilling
- Паттерн: `createContext` → `Provider` → хук `use*`
- Оборачивай `null` проверкой в хуке — поймаешь ошибки использования вне Provider
- Несколько контекстов — нормально, каждый за свою область
- Zustand — для сложной бизнес-логики (проще Context для крупных состояний)

**Следующая тема:** [12-native.md](./12-native.md)
