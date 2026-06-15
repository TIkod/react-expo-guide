# Разработано организацией TICODE (https://ticode.online/)

# Тема 12: Нативные возможности Expo

## Expo SDK — что это

Expo предоставляет готовые модули для доступа к нативным функциям устройства. Устанавливаются через `npx expo install` (не `npm install` — важно для совместимости версий).

## Камера и медиа

### expo-image-picker — выбор фото

```bash
npx expo install expo-image-picker
```

```tsx
import * as ImagePicker from 'expo-image-picker';
import { useState } from 'react';
import { Image, Pressable, Text, View } from 'react-native';

function AvatarPicker() {
  const [image, setImage] = useState<string | null>(null);

  const pickImage = async () => {
    // Запрашиваем разрешение:
    const { status } = await ImagePicker.requestMediaLibraryPermissionsAsync();
    if (status !== 'granted') {
      alert('Нужен доступ к фотогалерее');
      return;
    }

    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ImagePicker.MediaTypeOptions.Images,
      allowsEditing: true,
      aspect: [1, 1],   // квадратный кроп
      quality: 0.8,      // 80% качество
    });

    if (!result.canceled) {
      setImage(result.assets[0].uri);
    }
  };

  const takePhoto = async () => {
    const { status } = await ImagePicker.requestCameraPermissionsAsync();
    if (status !== 'granted') return;

    const result = await ImagePicker.launchCameraAsync({
      allowsEditing: true,
      aspect: [1, 1],
      quality: 0.8,
    });

    if (!result.canceled) {
      setImage(result.assets[0].uri);
    }
  };

  return (
    <View style={{ alignItems: 'center' }}>
      <Pressable onPress={pickImage}>
        {image
          ? <Image source={{ uri: image }} style={{ width: 100, height: 100, borderRadius: 50 }} />
          : <View style={{ width: 100, height: 100, borderRadius: 50, backgroundColor: '#ccc' }} />
        }
      </Pressable>
      <Pressable onPress={takePhoto} style={{ marginTop: 8 }}>
        <Text>Сделать фото</Text>
      </Pressable>
    </View>
  );
}
```

## Геолокация

```bash
npx expo install expo-location
```

```tsx
import * as Location from 'expo-location';
import { useState } from 'react';

function LocationScreen() {
  const [location, setLocation] = useState<Location.LocationObject | null>(null);
  const [address, setAddress] = useState<string | null>(null);

  const getLocation = async () => {
    const { status } = await Location.requestForegroundPermissionsAsync();
    if (status !== 'granted') {
      alert('Нужен доступ к геолокации');
      return;
    }

    const loc = await Location.getCurrentPositionAsync({
      accuracy: Location.Accuracy.High,
    });
    setLocation(loc);

    // Обратное геокодирование (координаты → адрес):
    const [geocode] = await Location.reverseGeocodeAsync({
      latitude: loc.coords.latitude,
      longitude: loc.coords.longitude,
    });
    setAddress(`${geocode.city}, ${geocode.street} ${geocode.streetNumber}`);
  };

  return (
    <View style={{ padding: 16 }}>
      <Pressable onPress={getLocation} style={styles.button}>
        <Text style={{ color: '#fff' }}>Определить местоположение</Text>
      </Pressable>
      {location && (
        <Text>
          Координаты: {location.coords.latitude.toFixed(4)}, {location.coords.longitude.toFixed(4)}
        </Text>
      )}
      {address && <Text>Адрес: {address}</Text>}
    </View>
  );
}
```

## Уведомления

```bash
npx expo install expo-notifications
```

```tsx
import * as Notifications from 'expo-notifications';
import { useEffect } from 'react';

// Настраиваем как показывать уведомления когда приложение открыто:
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: false,
  }),
});

function NotificationsSetup() {
  useEffect(() => {
    registerForPushNotifications();

    // Слушаем уведомления:
    const subscription = Notifications.addNotificationReceivedListener(notification => {
      console.log('Получено уведомление:', notification);
    });

    return () => subscription.remove();
  }, []);

  return null;
}

async function registerForPushNotifications() {
  const { status } = await Notifications.requestPermissionsAsync();
  if (status !== 'granted') return;

  const token = await Notifications.getExpoPushTokenAsync();
  console.log('Push token:', token.data);
  // Отправь этот токен на свой сервер
}

// Локальное уведомление (без сервера):
async function scheduleLocalNotification() {
  await Notifications.scheduleNotificationAsync({
    content: {
      title: 'Напоминание',
      body: 'Не забудь выпить воды!',
      data: { screen: 'home' },
    },
    trigger: {
      seconds: 60,  // через минуту
    },
  });
}
```

## Хранение данных устройства

### Буфер обмена

```bash
npx expo install expo-clipboard
```

```tsx
import * as Clipboard from 'expo-clipboard';

// Скопировать:
await Clipboard.setStringAsync('Текст для копирования');

// Вставить:
const text = await Clipboard.getStringAsync();
```

## Шрифты

```bash
npx expo install expo-font @expo-google-fonts/inter
```

```tsx
// src/app/_layout.tsx
import { useFonts, Inter_400Regular, Inter_700Bold } from '@expo-google-fonts/inter';
import * as SplashScreen from 'expo-splash-screen';

SplashScreen.preventAutoHideAsync();

export default function RootLayout() {
  const [fontsLoaded] = useFonts({
    Inter_400Regular,
    Inter_700Bold,
  });

  if (!fontsLoaded) return null;

  // Показываем приложение только после загрузки шрифтов:
  SplashScreen.hideAsync();

  return <Stack />;
}

// Использование:
<Text style={{ fontFamily: 'Inter_700Bold', fontSize: 20 }}>
  Жирный Inter
</Text>
```

## Вибрация и тактильный отклик

```bash
npx expo install expo-haptics
```

```tsx
import * as Haptics from 'expo-haptics';

// Лёгкий тап:
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);

// Средний:
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);

// Сильный:
await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Heavy);

// Успех/ошибка/предупреждение:
await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error);

// Используй при нажатии кнопок для лучшего UX:
<Pressable onPress={async () => {
  await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
  doSomething();
}}>
```

## Ссылки — открыть URL, телефон, email

```tsx
import { Linking } from 'react-native';

// Открыть в браузере:
await Linking.openURL('https://expo.dev');

// Позвонить:
await Linking.openURL('tel:+79001234567');

// Email:
await Linking.openURL('mailto:support@example.com?subject=Помощь&body=Привет!');

// Карты:
await Linking.openURL('maps://0,0?q=Москва,Красная+площадь');  // iOS
await Linking.openURL('geo:55.7558,37.6173?q=Красная+площадь'); // Android
```

## expo-image — улучшенный Image

```bash
npx expo install expo-image
```

```tsx
import { Image } from 'expo-image';

<Image
  source="https://example.com/photo.jpg"
  style={{ width: 200, height: 200 }}
  placeholder={{ blurhash: 'LKN]Rv%2Tw=w]~RBVZRi};RPxuwH' }}
  contentFit="cover"
  transition={300}  // плавное появление
/>
```

`expo-image` значительно лучше встроенного `Image`: кэширование, blurhash, анимации.

## Animated API — базовые анимации

```tsx
import { Animated, Pressable } from 'react-native';
import { useRef } from 'react';

function AnimatedButton({ onPress, children }) {
  const scaleAnim = useRef(new Animated.Value(1)).current;

  const handlePressIn = () => {
    Animated.spring(scaleAnim, {
      toValue: 0.95,
      useNativeDriver: true,
    }).start();
  };

  const handlePressOut = () => {
    Animated.spring(scaleAnim, {
      toValue: 1,
      useNativeDriver: true,
    }).start();
  };

  return (
    <Pressable onPressIn={handlePressIn} onPressOut={handlePressOut} onPress={onPress}>
      <Animated.View style={{ transform: [{ scale: scaleAnim }] }}>
        {children}
      </Animated.View>
    </Pressable>
  );
}
```

## Reanimated — современные анимации

```bash
npx expo install react-native-reanimated
```

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
  withTiming,
} from 'react-native-reanimated';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';

function SwipeCard() {
  const translateX = useSharedValue(0);

  const gesture = Gesture.Pan()
    .onUpdate((e) => {
      translateX.value = e.translationX;
    })
    .onEnd(() => {
      translateX.value = withSpring(0);  // возврат на место
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: translateX.value }],
  }));

  return (
    <GestureDetector gesture={gesture}>
      <Animated.View style={[styles.card, animatedStyle]}>
        <Text>Свайпни меня!</Text>
      </Animated.View>
    </GestureDetector>
  );
}
```

## Разрешения — общий паттерн

```tsx
import * as Permissions from 'expo-modules-core';

async function requestPermission(
  requestFn: () => Promise<{ status: string }>,
  featureName: string
): Promise<boolean> {
  const { status } = await requestFn();

  if (status === 'granted') return true;

  if (status === 'denied') {
    Alert.alert(
      'Нет разрешения',
      `Для работы функции "${featureName}" нужно разрешение. Откройте настройки приложения.`,
      [
        { text: 'Отмена', style: 'cancel' },
        { text: 'Настройки', onPress: () => Linking.openSettings() },
      ]
    );
    return false;
  }

  return false;
}
```

---

## Практика

### Задание 12.1 — Профиль с фото

Создай экран профиля:
- Аватар: нажатие открывает ActionSheet с вариантами "Галерея" / "Камера"
- После выбора — показывает выбранное фото
- Имя и биография редактируются
- Кнопка "Поделиться профилем" — копирует текст в буфер обмена

### Задание 12.2 — Экран "Рядом"

Создай экран с геолокацией:
- Кнопка "Определить местоположение"
- Показывает координаты и адрес
- Кнопка "Открыть в картах" — открывает координаты в Google Maps / Apple Maps
- Показывай время последнего обновления

---

## Дополнительно (попробуй сам)

**Задача:** Добавь тактильную обратную связь ко всем кнопкам в приложении.

Создай компонент `HapticButton` который при нажатии вызывает `Haptics.impactAsync(Light)`, а при успешном действии — `Haptics.notificationAsync(Success)`:

```tsx
type HapticButtonProps = Pressable['props'] & {
  title: string;
  onSuccess?: () => void;
};

function HapticButton({ title, onPress, onSuccess, ...props }: HapticButtonProps) {
  const handlePress = async () => {
    await Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
    onPress?.();
    if (onSuccess) {
      await Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
      onSuccess();
    }
  };
  // ...
}
```

---

## Итог темы

- `expo install` — всегда для Expo-модулей (а не npm)
- `expo-image-picker` — камера и галерея с запросом разрешений
- `expo-location` — GPS координаты и адрес
- `expo-notifications` — push и локальные уведомления
- `expo-haptics` — вибрация / тактильный отклик
- `expo-image` — лучший Image с кэшированием
- `Linking` — открытие URL, телефона, email, карт
- Animated API — базовые анимации
- Reanimated — сложные анимации с жестами

**Следующая тема:** [13-final-project.md](./13-final-project.md)
