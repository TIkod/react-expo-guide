# Разработано организацией TICODE (https://ticode.online/)

# Тема 7: Списки и FlatList

## Почему не ScrollView для списков?

`ScrollView` рендерит **все** элементы сразу, даже те что не видны на экране. При 1000 элементах — проблема.

`FlatList` рендерит только видимые элементы + небольшой буфер. Остальные монтируются по мере прокрутки. Это называется **виртуализация**.

## Базовый FlatList

```tsx
import { FlatList, Text, View } from 'react-native';

type Item = { id: string; title: string };

const data: Item[] = [
  { id: '1', title: 'Первый элемент' },
  { id: '2', title: 'Второй элемент' },
  // ...
];

function SimpleList() {
  return (
    <FlatList
      data={data}
      keyExtractor={(item) => item.id}           // уникальный ключ
      renderItem={({ item }) => (                // рендер одного элемента
        <View style={{ padding: 16, borderBottomWidth: 1, borderColor: '#eee' }}>
          <Text>{item.title}</Text>
        </View>
      )}
    />
  );
}
```

## Все важные пропсы FlatList

```tsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={({ item, index, separators }) => <ItemComponent item={item} />}

  // Разделители между элементами:
  ItemSeparatorComponent={() => <View style={{ height: 1, backgroundColor: '#eee' }} />}

  // Заголовок и подвал списка:
  ListHeaderComponent={<Text style={{ padding: 16, fontSize: 20 }}>Заголовок</Text>}
  ListFooterComponent={<Text style={{ padding: 16 }}>Конец списка</Text>}

  // Пустой список:
  ListEmptyComponent={<Text style={{ textAlign: 'center', padding: 32 }}>Список пуст</Text>}

  // Горизонтальный список:
  horizontal={true}
  showsHorizontalScrollIndicator={false}

  // Сетка (2 колонки):
  numColumns={2}

  // Обновление потягиванием вниз:
  refreshing={isRefreshing}
  onRefresh={handleRefresh}

  // Бесконечная прокрутка:
  onEndReached={loadMoreItems}
  onEndReachedThreshold={0.5}  // срабатывает когда до конца осталось 50%

  // Производительность:
  initialNumToRender={10}
  maxToRenderPerBatch={10}
  windowSize={10}
  removeClippedSubviews={true}
/>
```

## Полный пример: лента постов

```tsx
import { useState, useCallback } from 'react';
import { FlatList, View, Text, Pressable, ActivityIndicator, StyleSheet } from 'react-native';

type Post = { id: number; title: string; body: string; userId: number };

function PostFeed() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [loading, setLoading] = useState(false);
  const [refreshing, setRefreshing] = useState(false);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);

  const loadPosts = useCallback(async (pageNum: number, replace = false) => {
    if (loading) return;
    setLoading(true);

    try {
      const res = await fetch(
        `https://jsonplaceholder.typicode.com/posts?_page=${pageNum}&_limit=10`
      );
      const data: Post[] = await res.json();

      if (data.length < 10) setHasMore(false);

      setPosts(prev => replace ? data : [...prev, ...data]);
      setPage(pageNum);
    } finally {
      setLoading(false);
    }
  }, [loading]);

  // Начальная загрузка
  useState(() => { loadPosts(1); });

  const handleRefresh = async () => {
    setRefreshing(true);
    setHasMore(true);
    await loadPosts(1, true);
    setRefreshing(false);
  };

  const handleLoadMore = () => {
    if (hasMore && !loading) loadPosts(page + 1);
  };

  const renderPost = ({ item }: { item: Post }) => (
    <Pressable style={styles.card}>
      <Text style={styles.title} numberOfLines={2}>{item.title}</Text>
      <Text style={styles.body} numberOfLines={3}>{item.body}</Text>
    </Pressable>
  );

  return (
    <FlatList
      data={posts}
      keyExtractor={(item) => item.id.toString()}
      renderItem={renderPost}
      refreshing={refreshing}
      onRefresh={handleRefresh}
      onEndReached={handleLoadMore}
      onEndReachedThreshold={0.5}
      ListFooterComponent={
        loading && !refreshing
          ? <ActivityIndicator style={{ padding: 16 }} />
          : null
      }
      ListEmptyComponent={
        !loading
          ? <Text style={styles.empty}>Посты не найдены</Text>
          : null
      }
      ItemSeparatorComponent={() => <View style={styles.separator} />}
      contentContainerStyle={{ paddingVertical: 8 }}
    />
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: '#fff',
    padding: 16,
    marginHorizontal: 16,
  },
  title: {
    fontSize: 16,
    fontWeight: '600',
    marginBottom: 4,
  },
  body: {
    fontSize: 14,
    color: '#666',
    lineHeight: 20,
  },
  separator: {
    height: 8,
    backgroundColor: '#f5f5f5',
  },
  empty: {
    textAlign: 'center',
    padding: 32,
    color: '#999',
  },
});
```

## Горизонтальный список (карусель)

```tsx
function CategoryTabs({ categories, selected, onSelect }) {
  return (
    <FlatList
      data={categories}
      horizontal
      showsHorizontalScrollIndicator={false}
      keyExtractor={(item) => item.id}
      contentContainerStyle={{ paddingHorizontal: 16, gap: 8 }}
      renderItem={({ item }) => (
        <Pressable
          onPress={() => onSelect(item.id)}
          style={[
            styles.tab,
            item.id === selected && styles.tabActive,
          ]}
        >
          <Text style={[
            styles.tabText,
            item.id === selected && styles.tabTextActive,
          ]}>
            {item.name}
          </Text>
        </Pressable>
      )}
    />
  );
}
```

## Сетка через numColumns

```tsx
function PhotoGrid({ photos }) {
  const { width } = useWindowDimensions();
  const columns = 3;
  const itemSize = (width - 2) / columns;  // 2 = разделители

  return (
    <FlatList
      data={photos}
      numColumns={columns}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Image
          source={{ uri: item.url }}
          style={{ width: itemSize, height: itemSize }}
        />
      )}
      ItemSeparatorComponent={() => <View style={{ height: 1 }} />}
    />
  );
}
```

## SectionList — список с секциями

```tsx
import { SectionList } from 'react-native';

const sections = [
  {
    title: 'Фрукты',
    data: ['Яблоко', 'Банан', 'Вишня'],
  },
  {
    title: 'Овощи',
    data: ['Морковь', 'Капуста'],
  },
];

<SectionList
  sections={sections}
  keyExtractor={(item, index) => item + index}
  renderItem={({ item }) => (
    <Text style={{ padding: 12 }}>{item}</Text>
  )}
  renderSectionHeader={({ section: { title } }) => (
    <Text style={{ padding: 12, fontWeight: 'bold', backgroundColor: '#f5f5f5' }}>
      {title}
    </Text>
  )}
  stickySectionHeadersEnabled={true}  // заголовок остаётся при прокрутке
/>
```

## Оптимизация FlatList

**1. Стабильный keyExtractor — всегда уникальный ID**
```tsx
// Плохо:
keyExtractor={(item, index) => index.toString()}

// Хорошо:
keyExtractor={(item) => item.id.toString()}
```

**2. Стабильный renderItem через useCallback**
```tsx
const renderItem = useCallback(({ item }) => (
  <PostCard post={item} />
), []);

<FlatList renderItem={renderItem} ... />
```

**3. Оборачивай элементы в React.memo**
```tsx
const PostCard = React.memo(function PostCard({ post }) {
  return (
    <View>
      <Text>{post.title}</Text>
    </View>
  );
});
```

---

## Практика

### Задание 7.1 — Список контактов

Создай экран с алфавитным списком контактов:
- Данные: массив `{ id, name, phone, avatar }` (хардкод, минимум 20 элементов)
- Используй `SectionList` — группировка по первой букве имени
- Каждый контакт: аватар (круглый), имя, телефон
- По нажатию — `Alert` с именем и телефоном

### Задание 7.2 — Лента с бесконечной прокруткой

Реализуй загрузку постов с `jsonplaceholder.typicode.com`:
- Начальная загрузка 10 постов
- При достижении конца — загружай ещё 10
- Pull-to-refresh
- Индикатор загрузки внизу списка

---

## Дополнительно (попробуй сам)

**Задача:** Горизонтальный свайпер (Stories как в Instagram)

```tsx
// Создай горизонтальный FlatList с pagingEnabled:
<FlatList
  data={stories}
  horizontal
  pagingEnabled               // прокрутка по одному элементу
  showsHorizontalScrollIndicator={false}
  snapToAlignment="start"
  renderItem={({ item }) => (
    <View style={{ width: screenWidth, height: 300 }}>
      <Image source={{ uri: item.imageUrl }} style={{ flex: 1 }} />
      <Text>{item.username}</Text>
    </View>
  )}
/>
```

---

## Итог темы

- `FlatList` — виртуализированный список, всегда предпочтительнее `ScrollView` для длинных данных
- `keyExtractor` — обязателен, должен быть уникальным
- `renderItem` — рендер одного элемента
- `onEndReached` — бесконечная прокрутка
- `onRefresh` + `refreshing` — pull-to-refresh
- `numColumns` — сетка
- `horizontal` — горизонтальный список
- `SectionList` — список с секциями
- `React.memo` + `useCallback` — оптимизация

**Следующая тема:** [08-forms.md](./08-forms.md)
