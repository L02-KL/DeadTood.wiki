# 07. Form nhập liệu

## 1. Mục tiêu

Phần này hướng dẫn:

- Tạo form nhập liệu cơ bản trong React Native.
- Sử dụng state để quản lý dữ liệu form.
- Thực hiện validate đơn giản.
- Xử lý submit form.
- Một số lưu ý về UX cho form.

Ví dụ dùng `TextInput` của React Native, không dùng thư viện form phức tạp để bạn nắm được nền tảng.

---

## 2. Form đơn giản với useState

Ví dụ form đăng ký tài khoản:

```tsx
import React, { useState } from 'react'
import { View, Text, TextInput, Button, StyleSheet } from 'react-native'

export const RegisterScreen = () => {
  const [name, setName] = useState('')
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [errors, setErrors] = useState<{ [key: string]: string }>({})

  const validate = () => {
    const newErrors: { [key: string]: string } = {}

    if (!name.trim()) {
      newErrors.name = 'Vui lòng nhập tên'
    }

    if (!email.trim()) {
      newErrors.email = 'Vui lòng nhập email'
    } else if (!email.includes('@')) {
      newErrors.email = 'Email không hợp lệ'
    }

    if (password.length < 6) {
      newErrors.password = 'Mật khẩu phải có ít nhất 6 ký tự'
    }

    setErrors(newErrors)
    return Object.keys(newErrors).length === 0
  }

  const handleSubmit = () => {
    if (!validate()) return

    // TODO: gửi dữ liệu lên API
    console.log({ name, email, password })
  }

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Đăng ký</Text>

      <Text>Tên</Text>
      <TextInput
        value={name}
        onChangeText={setName}
        style={[styles.input, errors.name && styles.inputError]}
        placeholder="Nhập tên"
      />
      {errors.name ? <Text style={styles.errorText}>{errors.name}</Text> : null}

      <Text>Email</Text>
      <TextInput
        value={email}
        onChangeText={setEmail}
        style={[styles.input, errors.email && styles.inputError]}
        autoCapitalize="none"
        keyboardType="email-address"
        placeholder="example@gmail.com"
      />
      {errors.email ? <Text style={styles.errorText}>{errors.email}</Text> : null}

      <Text>Mật khẩu</Text>
      <TextInput
        value={password}
        onChangeText={setPassword}
        style={[styles.input, errors.password && styles.inputError]}
        secureTextEntry
        placeholder="••••••"
      />
      {errors.password ? <Text style={styles.errorText}>{errors.password}</Text> : null}

      <Button title="Đăng ký" onPress={handleSubmit} />
    </View>
  )
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 16,
  },
  title: {
    fontSize: 20,
    fontWeight: '600',
    marginBottom: 16,
  },
  input: {
    borderWidth: 1,
    borderRadius: 6,
    padding: 10,
    marginTop: 4,
    marginBottom: 8,
  },
  inputError: {
    borderColor: 'red',
  },
  errorText: {
    color: 'red',
    marginBottom: 4,
  },
})
```

Ý chính:

- Mỗi field là một state.
- `errors` là object chứa message lỗi theo key.
- `validate` trả về `true/false` và set error.
- Chỉ submit nếu `validate()` trả về `true`.

---

## 3. Gom form thành một object

Nếu form nhiều field, có thể gom vào một state:

```tsx
const [form, setForm] = useState({
  name: '',
  email: '',
  password: '',
})

const handleChange = (key: keyof typeof form, value: string) => {
  setForm(prev => ({ ...prev, [key]: value }))
}
```

Sử dụng:

```tsx
<TextInput
  value={form.name}
  onChangeText={text => handleChange('name', text)}
/>
```

Cách này giúp:

- Dễ thêm field mới.
- Dễ gửi toàn bộ form lên API (`form` là object sẵn).

---

## 4. ScrollView và tránh bàn phím che form

Form dài nên bọc trong `ScrollView`:

```tsx
import { ScrollView, KeyboardAvoidingView, Platform } from 'react-native'

// ...

return (
  <KeyboardAvoidingView
    style={{ flex: 1 }}
    behavior={Platform.OS === 'ios' ? 'padding' : undefined}
  >
    <ScrollView contentContainerStyle={{ padding: 16 }}>
      {/* Toàn bộ form ở đây */}
    </ScrollView>
  </KeyboardAvoidingView>
)
```

`KeyboardAvoidingView` giúp tránh trường hợp bàn phím che mất input.

---

## 5. Validate phía client và phía server

- Validate phía client:
  - Kiểm tra format (email, số điện thoại).
  - Kiểm tra required, độ dài.
  - Mục đích: feedback nhanh cho user.

- Validate phía server:
  - Kiểm tra logic nghiệp vụ (email trùng, username đã tồn tại).
  - Khi server trả về lỗi, hiển thị message lên form.

Ví dụ xử lý lỗi server:

```tsx
const handleSubmit = async () => {
  if (!validate()) return

  try {
    setSubmitting(true)
    await authApi.register(form)
    // điều hướng sang màn khác
  } catch (e: any) {
    const message = e?.response?.data?.message || 'Đăng ký thất bại'
    setErrors(prev => ({ ...prev, server: message }))
  } finally {
    setSubmitting(false)
  }
}
```

Hiển thị lỗi server:

```tsx
{errors.server ? <Text style={styles.errorText}>{errors.server}</Text> : null}
```

---

## 6. Gợi ý nâng cấp

Khi dự án lớn hơn, có thể:

- Dùng thư viện:
  - `react-hook-form` (nhẹ, dễ dùng).
  - `Formik`.
- Tách mỗi field thành component riêng:
  - `FormTextInput`.
  - `FormPasswordInput`.
- Tạo schema validate bằng:
  - `yup`.
  - `zod`.

Mục tiêu là:

- Giảm lặp lại code validate.
- Dễ tái sử dụng component form giữa nhiều màn hình.