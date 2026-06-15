# Разработано организацией TICODE (https://ticode.online/)

# Тема 8: Формы и пользовательский ввод

## TextInput — основа форм

```tsx
import { TextInput, View, Text, StyleSheet } from 'react-native';
import { useState } from 'react';

function BasicForm() {
  const [name, setName] = useState('');

  return (
    <View>
      <TextInput
        value={name}
        onChangeText={setName}           // вызывается при каждом символе
        placeholder="Введи имя"
        style={styles.input}
      />
      <Text>Привет, {name || '...'}</Text>
    </View>
  );
}
```

## Все важные пропсы TextInput

```tsx
<TextInput
  // Значение и изменение:
  value={text}
  onChangeText={(text) => setText(text)}
  defaultValue="начальное значение"  // неуправляемый вариант

  // Вид клавиатуры:
  keyboardType="default"          // default, numeric, email-address,
                                  // phone-pad, number-pad, decimal-pad
  // Тип ввода:
  secureTextEntry={true}          // пароль (скрывает символы)
  autoCapitalize="none"           // none, sentences, words, characters
  autoCorrect={false}             // отключить автокоррекцию
  autoFocus={true}                // фокус при монтировании

  // Кнопка на клавиатуре:
  returnKeyType="done"            // done, go, next, search, send
  onSubmitEditing={handleSubmit}  // нажатие Enter

  // Многострочный:
  multiline={true}
  numberOfLines={4}
  textAlignVertical="top"         // Android: текст сверху

  // Плейсхолдер:
  placeholder="Введи текст"
  placeholderTextColor="#999"

  // Максимальная длина:
  maxLength={100}

  // События:
  onFocus={() => setFocused(true)}
  onBlur={() => setFocused(false)}
  onEndEditing={(e) => console.log(e.nativeEvent.text)}
/>
```

## Styled Input компонент

```tsx
// src/components/Input.tsx
import { TextInput, View, Text, TextInputProps, StyleSheet } from 'react-native';
import { useState } from 'react';

type InputProps = TextInputProps & {
  label?: string;
  error?: string;
};

export default function Input({ label, error, style, ...props }: InputProps) {
  const [focused, setFocused] = useState(false);

  return (
    <View style={styles.wrapper}>
      {label && <Text style={styles.label}>{label}</Text>}
      <TextInput
        style={[
          styles.input,
          focused && styles.inputFocused,
          error && styles.inputError,
          style,
        ]}
        onFocus={() => setFocused(true)}
        onBlur={() => setFocused(false)}
        {...props}
      />
      {error && <Text style={styles.error}>{error}</Text>}
    </View>
  );
}

const styles = StyleSheet.create({
  wrapper: {
    marginBottom: 16,
  },
  label: {
    fontSize: 14,
    fontWeight: '600',
    color: '#1C1C1E',
    marginBottom: 6,
  },
  input: {
    borderWidth: 1,
    borderColor: '#C6C6C8',
    borderRadius: 8,
    padding: 12,
    fontSize: 16,
    backgroundColor: '#fff',
  },
  inputFocused: {
    borderColor: '#007AFF',
  },
  inputError: {
    borderColor: '#FF3B30',
  },
  error: {
    fontSize: 12,
    color: '#FF3B30',
    marginTop: 4,
  },
});
```

## Валидация формы

```tsx
// Паттерн: объект с ошибками

type LoginForm = {
  email: string;
  password: string;
};

type FormErrors = Partial<Record<keyof LoginForm, string>>;

function LoginScreen() {
  const [form, setForm] = useState<LoginForm>({ email: '', password: '' });
  const [errors, setErrors] = useState<FormErrors>({});

  const validate = (): boolean => {
    const newErrors: FormErrors = {};

    if (!form.email.trim()) {
      newErrors.email = 'Email обязателен';
    } else if (!/\S+@\S+\.\S+/.test(form.email)) {
      newErrors.email = 'Неверный формат email';
    }

    if (!form.password) {
      newErrors.password = 'Пароль обязателен';
    } else if (form.password.length < 6) {
      newErrors.password = 'Минимум 6 символов';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = () => {
    if (validate()) {
      console.log('Форма валидна:', form);
      // Отправляем данные...
    }
  };

  return (
    <View style={styles.container}>
      <Input
        label="Email"
        value={form.email}
        onChangeText={(email) => setForm({ ...form, email })}
        error={errors.email}
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
      />

      <Input
        label="Пароль"
        value={form.password}
        onChangeText={(password) => setForm({ ...form, password })}
        error={errors.password}
        secureTextEntry
        returnKeyType="done"
        onSubmitEditing={handleSubmit}
      />

      <Pressable
        style={[styles.button, !form.email || !form.password ? styles.buttonDisabled : null]}
        onPress={handleSubmit}
        disabled={!form.email || !form.password}
      >
        <Text style={styles.buttonText}>Войти</Text>
      </Pressable>
    </View>
  );
}
```

## Фокус и навигация по полям

```tsx
import { useRef } from 'react';
import { TextInput } from 'react-native';

function RegistrationForm() {
  const nameRef = useRef<TextInput>(null);
  const emailRef = useRef<TextInput>(null);
  const passwordRef = useRef<TextInput>(null);
  const confirmRef = useRef<TextInput>(null);

  return (
    <View>
      <TextInput
        ref={nameRef}
        placeholder="Имя"
        returnKeyType="next"
        onSubmitEditing={() => emailRef.current?.focus()}
      />
      <TextInput
        ref={emailRef}
        placeholder="Email"
        keyboardType="email-address"
        returnKeyType="next"
        onSubmitEditing={() => passwordRef.current?.focus()}
      />
      <TextInput
        ref={passwordRef}
        placeholder="Пароль"
        secureTextEntry
        returnKeyType="next"
        onSubmitEditing={() => confirmRef.current?.focus()}
      />
      <TextInput
        ref={confirmRef}
        placeholder="Подтверди пароль"
        secureTextEntry
        returnKeyType="done"
        onSubmitEditing={handleSubmit}
      />
    </View>
  );
}
```

## KeyboardAvoidingView — форма не перекрывается клавиатурой

```tsx
import { KeyboardAvoidingView, Platform, ScrollView } from 'react-native';

function FormScreen() {
  return (
    <KeyboardAvoidingView
      style={{ flex: 1 }}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <ScrollView
        contentContainerStyle={{ flexGrow: 1 }}
        keyboardShouldPersistTaps="handled"  // клик на кнопку не закрывает клавиатуру
      >
        <View style={{ padding: 16 }}>
          {/* Поля формы */}
          <TextInput ... />
          <TextInput ... />
          <Pressable><Text>Отправить</Text></Pressable>
        </View>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}
```

## Switch и Checkbox

```tsx
import { Switch } from 'react-native';

function SettingsScreen() {
  const [notificationsEnabled, setNotifications] = useState(true);
  const [darkMode, setDarkMode] = useState(false);

  return (
    <View>
      <View style={{ flexDirection: 'row', justifyContent: 'space-between', padding: 16 }}>
        <Text>Уведомления</Text>
        <Switch
          value={notificationsEnabled}
          onValueChange={setNotifications}
          trackColor={{ false: '#ccc', true: '#007AFF' }}
          thumbColor="#fff"
        />
      </View>

      <View style={{ flexDirection: 'row', justifyContent: 'space-between', padding: 16 }}>
        <Text>Тёмная тема</Text>
        <Switch
          value={darkMode}
          onValueChange={setDarkMode}
        />
      </View>
    </View>
  );
}
```

## Picker (выпадающий список)

Нет встроенного Picker в React Native. Используй `@react-native-picker/picker`:

```bash
npx expo install @react-native-picker/picker
```

```tsx
import { Picker } from '@react-native-picker/picker';

function CountrySelector() {
  const [country, setCountry] = useState('RU');

  return (
    <Picker selectedValue={country} onValueChange={setCountry}>
      <Picker.Item label="Россия" value="RU" />
      <Picker.Item label="США" value="US" />
      <Picker.Item label="Германия" value="DE" />
    </Picker>
  );
}
```

## Alert — диалоги

```tsx
import { Alert } from 'react-native';

// Простой алерт:
Alert.alert('Заголовок', 'Сообщение');

// С кнопками:
Alert.alert(
  'Удалить?',
  'Это действие нельзя отменить',
  [
    { text: 'Отмена', style: 'cancel' },
    {
      text: 'Удалить',
      style: 'destructive',
      onPress: () => deleteItem(),
    },
  ]
);

// Ввод текста (только iOS):
Alert.prompt('Введи имя', 'Как тебя зовут?', (name) => {
  console.log(name);
});
```

---

## Практика

### Задание 8.1 — Форма регистрации с валидацией

Создай полную форму регистрации:
- Поля: Имя (мин. 2 символа), Email (валидный), Пароль (мин. 8 символов, должна содержать цифру), Подтверждение пароля
- Валидация при нажатии кнопки
- Ошибки под каждым полем
- Вкладки переходят между полями через `returnKeyType="next"`
- `KeyboardAvoidingView` чтобы клавиатура не перекрывала форму

### Задание 8.2 — Экран настроек

Создай экран настроек профиля:
- Аватар (Pressable — заглушка "сменить фото")
- Поля: Имя, Фамилия, Биография (multiline)
- Переключатели: Push-уведомления, Email-рассылка
- Кнопки: "Сохранить", "Удалить аккаунт" (с Alert подтверждением)

---

## Дополнительно (попробуй сам)

**Задача:** Реализуй показ/скрытие пароля:

```tsx
function PasswordInput({ value, onChangeText }) {
  const [visible, setVisible] = useState(false);

  return (
    <View style={{ flexDirection: 'row', alignItems: 'center' }}>
      <TextInput
        value={value}
        onChangeText={onChangeText}
        secureTextEntry={!visible}
        style={{ flex: 1 }}
        placeholder="Пароль"
      />
      <Pressable onPress={() => setVisible(!visible)} style={{ padding: 8 }}>
        <Ionicons name={visible ? 'eye-off' : 'eye'} size={20} color="#999" />
      </Pressable>
    </View>
  );
}
```

---

## Итог темы

- `TextInput` — управляемый компонент (value + onChangeText)
- `keyboardType` — тип клавиатуры под тип данных
- `returnKeyType` + `onSubmitEditing` — навигация между полями
- `useRef` — программный фокус на поле
- `KeyboardAvoidingView` — форма не перекрывается клавиатурой
- `Alert` — диалоги подтверждения
- Валидация — объект ошибок, проверять перед отправкой

**Следующая тема:** [09-api.md](./09-api.md)
