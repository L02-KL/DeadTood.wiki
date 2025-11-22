# 05. Thêm API mới

## 1. Mục tiêu

Phần này hướng dẫn cách:

- Tổ chức thư mục API trong dự án React Native.
- Tạo HTTP client dùng chung (axios hoặc fetch wrapper).
- Viết hàm gọi API mới (GET, POST).
- Sử dụng API trong màn hình và xử lý loading, error.

Ví dụ dùng `axios`, nhưng nếu bạn dùng `fetch` thì chỉ cần giữ nguyên cấu trúc, thay phần implement.

---

## 2. Cấu trúc thư mục đề xuất

Giả sử cấu trúc dự án:

```txt
src/
 ├─ api/
 │   ├─ client.ts
 │   ├─ userApi.ts
 │   ├─ postApi.ts
 ├─ screens/
 │   ├─ UserProfileScreen.tsx
 ├─ store/
 └─ ...
```

Ý tưởng:

- `client.ts`: khai báo axios client (baseURL, header, interceptor).
- `userApi.ts`: chứa các hàm liên quan user.
- `postApi.ts`: chứa các hàm liên quan bài viết, comment,...

---

## 3. Tạo HTTP client dùng chung

`src/api/client.ts`:

```ts
import axios from 'axios'

export const api = axios.create({
  baseURL: 'https://example.com/api',
  timeout: 10000,
})

// Interceptor thêm token nếu có
api.interceptors.request.use(
  async config => {
    // TODO: lấy token từ AsyncStorage hoặc store
    const token = '' // ví dụ
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }
    return config
  },
  error => Promise.reject(error),
)

// Interceptor xử lý lỗi
api.interceptors.response.use(
  response => response,
  error => {
    // Có thể log ra console hoặc gửi tới service log
    console.log('API error:', error?.response?.data || error.message)
    return Promise.reject(error)
  },
)
```

Giải thích:

- `baseURL`: URL chung cho tất cả API.
- `timeout`: thời gian tối đa chờ response.
- `interceptors.request`: thêm header trước khi gửi request.
- `interceptors.response`: xử lý lỗi chung (401, 500,...).

---

## 4. Tạo file API cho từng domain

Ví dụ: lấy thông tin user và cập nhật profile.

`src/api/userApi.ts`:

```ts
import { api } from './client'

export type UserProfile = {
  id: string
  name: string
  email: string
  avatarUrl?: string
}

export const userApi = {
  async getProfile(): Promise<UserProfile> {
    const res = await api.get('/user/profile')
    return res.data
  },

  async updateProfile(payload: Partial<UserProfile>): Promise<UserProfile> {
    const res = await api.put('/user/profile', payload)
    return res.data
  },
}
```

Giải thích:

- `UserProfile`: kiểu dữ liệu cho profile, giúp code rõ ràng.
- `getProfile`: GET `/user/profile`, trả về dữ liệu đã parse.
- `updateProfile`: PUT với `payload`, chỉ gửi field thay đổi (`Partial`).

---

## 5. Gọi API trong màn hình

`src/screens/UserProfileScreen.tsx`:

```tsx
import React, { useEffect, useState } from 'react'
import { View, Text, ActivityIndicator, Button, TextInput } from 'react-native'
import { userApi, UserProfile } from '../api/userApi'

export const UserProfileScreen = () => {
  const [profile, setProfile] = useState<UserProfile | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const [name, setName] = useState('')
  const [email, setEmail] = useState('')

  const fetchProfile = async () => {
    try {
      setLoading(true)
      setError(null)
      const data = await userApi.getProfile()
      setProfile(data)
      setName(data.name)
      setEmail(data.email)
    } catch (e: any) {
      setError(e?.response?.data?.message || 'Không thể tải dữ liệu')
    } finally {
      setLoading(false)
    }
  }

  const handleSave = async () => {
    try {
      setLoading(true)
      setError(null)
      const updated = await userApi.updateProfile({ name, email })
      setProfile(updated)
    } catch (e: any) {
      setError(e?.response?.data?.message || 'Không thể lưu dữ liệu')
    } finally {
      setLoading(false)
    }
  }

  useEffect(() => {
    fetchProfile()
  }, [])

  if (loading && !profile) {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        <ActivityIndicator />
      </View>
    )
  }

  if (error && !profile) {
    return (
      <View style={{ padding: 16 }}>
        <Text>{error}</Text>
        <Button title="Thử lại" onPress={fetchProfile} />
      </View>
    )
  }

  if (!profile) {
    return (
      <View style={{ padding: 16 }}>
        <Text>Không có dữ liệu</Text>
      </View>
    )
  }

  return (
    <View style={{ padding: 16 }}>
      <Text>Thông tin cá nhân</Text>

      <Text>Tên</Text>
      <TextInput
        value={name}
        onChangeText={setName}
        style={{ borderWidth: 1, marginBottom: 12, padding: 8 }}
      />

      <Text>Email</Text>
      <TextInput
        value={email}
        onChangeText={setEmail}
        style={{ borderWidth: 1, marginBottom: 12, padding: 8 }}
      />

      {error ? <Text style={{ color: 'red' }}>{error}</Text> : null}

      <Button title="Lưu" onPress={handleSave} disabled={loading} />
    </View>
  )
}
```

Điểm chính:

- Có 3 state: `loading`, `error`, `profile`.
- `fetchProfile` gọi API khi màn hình mount.
- `handleSave` gọi API cập nhật.
- Có xử lý trường hợp:
  - Đang loading lần đầu.
  - Lỗi lần đầu (hiển thị nút Thử lại).
  - Đã có data nhưng save bị lỗi (hiển thị lỗi phía dưới).

---

## 6. Quy ước đặt tên đề xuất

- API client: `api` hoặc `httpClient`.
- File API theo domain: `userApi.ts`, `authApi.ts`, `postApi.ts`.
- Hàm API theo hành động: `getProfile`, `updateProfile`, `login`, `getPosts`,...

---

## 7. Checklist khi thêm API mới

1. Đã khai báo endpoint đúng URL.
2. Đã test trên Postman/Insomnia trước khi đưa vào app.
3. Đã xử lý lỗi chung trong interceptor (401, 500).
4. Điểm gọi API trong màn hình có:
   - Loading state.
   - Error state.
   - Clean up code nếu cần (ví dụ: hủy request khi unmount).