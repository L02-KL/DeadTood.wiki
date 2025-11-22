## 1. Mục tiêu

Phần này hướng dẫn:

- Khái niệm state global và vì sao dùng Zustand.
- Cài đặt Zustand.
- Tạo store đơn giản.
- Tạo store có async action (gọi API).
- Sử dụng store trong component.

---

## 2. Tổng quan Zustand

Zustand là thư viện quản lý state:

- Nhẹ, API đơn giản.
- Không cần boilerplate như Redux cũ.
- Dùng hook `useStore` để lấy state.

Phù hợp để:

- Lưu thông tin người dùng đăng nhập.
- Lưu token, setting app.
- Lưu cache data dùng chung nhiều màn hình.

---

## 3. Cài đặt

```bash
npm install zustand
# hoặc
yarn add zustand
```

---

## 4. Tạo store đơn giản

Ví dụ tạo store đếm số:

`src/store/useCounterStore.ts`:

```ts
import { create } from 'zustand'

type CounterState = {
  count: number
  increase: () => void
  decrease: () => void
  reset: () => void
}

export const useCounterStore = create<CounterState>(set => ({
  count: 0,
  increase: () => set(state => ({ count: state.count + 1 })),
  decrease: () => set(state => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}))
```

Giải thích:

- `create` nhận vào callback `set`.
- State là object có:
  - `count`: giá trị.
  - `increase`, `decrease`, `reset`: action cập nhật state.

Sử dụng trong component:

```tsx
import React from 'react'
import { View, Text, Button } from 'react-native'
import { useCounterStore } from '../store/useCounterStore'

export const CounterScreen = () => {
  const count = useCounterStore(state => state.count)
  const increase = useCounterStore(state => state.increase)
  const decrease = useCounterStore(state => state.decrease)
  const reset = useCounterStore(state => state.reset)

  return (
    <View style={{ padding: 16 }}>
      <Text>Count: {count}</Text>
      <Button title="Tăng" onPress={increase} />
      <Button title="Giảm" onPress={decrease} />
      <Button title="Reset" onPress={reset} />
    </View>
  )
}
```

---

## 5. Store cho user + async API

Ví dụ tạo store để:

- Lưu `profile` user.
- Có action `fetchProfile` gọi API.
- Có `loading`, `error`.

`src/store/useUserStore.ts`:

```ts
import { create } from 'zustand'
import { userApi, UserProfile } from '../api/userApi'

type UserState = {
  profile: UserProfile | null
  loading: boolean
  error: string | null
  fetchProfile: () => Promise<void>
  setProfile: (profile: UserProfile | null) => void
  logout: () => void
}

export const useUserStore = create<UserState>(set => ({
  profile: null,
  loading: false,
  error: null,

  setProfile: profile => set({ profile }),

  fetchProfile: async () => {
    try {
      set({ loading: true, error: null })
      const data = await userApi.getProfile()
      set({ profile: data })
    } catch (e: any) {
      set({ error: 'Không thể tải thông tin người dùng' })
    } finally {
      set({ loading: false })
    }
  },

  logout: () => {
    set({ profile: null })
    // TODO: xóa token ở AsyncStorage nếu có
  },
}))
```

Sử dụng trong màn hình:

```tsx
import React, { useEffect } from 'react'
import { View, Text, ActivityIndicator, Button } from 'react-native'
import { useUserStore } from '../store/useUserStore'

export const UserProfileScreen = () => {
  const { profile, loading, error, fetchProfile, logout } = useUserStore()

  useEffect(() => {
    fetchProfile()
  }, [fetchProfile])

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
        <Text>Chưa có thông tin user</Text>
      </View>
    )
  }

  return (
    <View style={{ padding: 16 }}>
      <Text>Xin chào, {profile.name}</Text>
      <Text>Email: {profile.email}</Text>
      <Button title="Đăng xuất" onPress={logout} />
    </View>
  )
}
```

---

## 6. Chia nhiều store theo domain

Không nên bỏ tất cả state vào một store lớn. Gợi ý:

- `useUserStore`: thông tin user, auth.
- `useThemeStore`: dark/light mode.
- `useTodoStore`: danh sách công việc.
- `useUiStore`: popup, modal, toast,...

Ví dụ `useThemeStore`:

```ts
import { create } from 'zustand'

type ThemeState = {
  mode: 'light' | 'dark'
  toggleTheme: () => void
}

export const useThemeStore = create<ThemeState>(set => ({
  mode: 'light',
  toggleTheme: () =>
    set(state => ({
      mode: state.mode === 'light' ? 'dark' : 'light',
    })),
}))
```

---

## 7. Một số lưu ý khi dùng Zustand

- Khi dùng selector: `useUserStore(state => state.profile)` sẽ giúp component chỉ re-render khi `profile` thay đổi.
- Hạn chế dùng `useUserStore()` không truyền selector vì sẽ re-render khi bất kỳ state nào đổi.
- Có thể kết hợp middleware:
  - `persist`: lưu state vào AsyncStorage.
  - `immer`: cập nhật state theo kiểu mutable.

Ví dụ sử dụng `persist`:

```ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

type AuthState = {
  token: string | null
  setToken: (token: string | null) => void
}

export const useAuthStore = create<AuthState>()(
  persist(
    set => ({
      token: null,
      setToken: token => set({ token }),
    }),
    {
      name: 'auth-storage', // key trong AsyncStorage
    },
  ),
)
```

---

## 8. Khi nào nên dùng Zustand

- Khi bạn cần state global đơn giản, không cần:
  - Middleware phức tạp.
  - Boilerplate action/reducer như Redux cũ.
- Khi muốn code ngắn, dễ đọc.
- Khi muốn tách:
  - State UI (mở menu, modal).
  - State data (user, token, list item).

Zustand phù hợp với rất nhiều app React Native ở mức vừa và nhỏ, và có thể dùng cho app lớn nếu tổ chức store tốt.