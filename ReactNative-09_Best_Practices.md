## 1. Mục tiêu

Tổng hợp các best practice thường dùng khi xây dựng ứng dụng React Native:

- Cấu trúc thư mục.
- Quy ước code.
- Gọi API và xử lý lỗi.
- Quản lý state.
- Performance cơ bản.

Mục tiêu là giúp dự án dễ đọc, dễ bảo trì, dễ mở rộng.

---

## 2. Cấu trúc thư mục gợi ý

```txt
src/
 ├─ api/           # Gọi API, client axios
 ├─ components/    # Component dùng lại được
 ├─ screens/       # Các màn hình chính
 ├─ store/         # Zustand store, Redux store
 ├─ hooks/         # Custom hooks
 ├─ theme/         # Màu sắc, typography, spacing
 ├─ utils/         # Hàm tiện ích
 ├─ types/         # Kiểu dùng chung (TypeScript)
```

Lợi ích:

- Tìm file nhanh.
- Tách rõ mỗi tầng: UI, logic, data.

---

## 3. Quy ước component

- Component màn hình: `TênScreen.tsx`, ví dụ `LoginScreen.tsx`.
- Component dùng lại: `TênComponent.tsx`, ví dụ `PrimaryButton.tsx`.
- Tách phần style:

```tsx
import React from 'react'
import { Text, TouchableOpacity, StyleSheet } from 'react-native'

type Props = {
  title: string
  onPress: () => void
}

export const PrimaryButton: React.FC<Props> = ({ title, onPress }) => {
  return (
    <TouchableOpacity style={styles.container} onPress={onPress}>
      <Text style={styles.text}>{title}</Text>
    </TouchableOpacity>
  )
}

const styles = StyleSheet.create({
  container: {
    padding: 12,
    borderRadius: 8,
  },
  text: {
    textAlign: 'center',
  },
})
```

Không nên nhét style inline quá nhiều nếu component lớn, vì:

- Khó đọc.
- Khó tái sử dụng.

---

## 4. Gọi API

- Tách API ra folder riêng (`src/api`).
- Không gọi trực tiếp `fetch` trong mỗi màn hình.
- Tạo client dùng chung và từng file API theo domain.

Ví dụ:

```ts
// src/api/client.ts
import axios from 'axios'

export const api = axios.create({
  baseURL: 'https://example.com/api',
})
```

```ts
// src/api/authApi.ts
import { api } from './client'

export const authApi = {
  login: (payload: { email: string; password: string }) =>
    api.post('/auth/login', payload),
}
```

Trong màn hình:

```tsx
const handleLogin = async () => {
  try {
    setLoading(true)
    await authApi.login({ email, password })
  } catch (e) {
    setError('Đăng nhập thất bại')
  } finally {
    setLoading(false)
  }
}
```

---

## 5. Xử lý lỗi

- Không log lỗi thẳng ra UI.
- Dùng message thân thiện, log chi tiết ở console:

```ts
catch (e: any) {
  console.log('login error', e.response?.data || e.message)
  setError('Đăng nhập thất bại, vui lòng kiểm tra lại')
}
```

- Có thể tạo helper:

```ts
export const extractErrorMessage = (error: any, fallback = 'Có lỗi xảy ra') => {
  return error?.response?.data?.message || fallback
}
```

---

## 6. Quản lý state

- UI state nhỏ (form, popup) → `useState` trong component.
- State dùng chung nhiều màn hình → Zustand store (hoặc Redux).
- Không nên dùng global state cho mọi thứ. Chỉ những thứ thực sự cần dùng chung.

Ví dụ UI state nên để local:

```tsx
const [isModalVisible, setModalVisible] = useState(false)
```

---

## 7. Performance cơ bản

Một số điểm dễ làm:

- Dùng `FlatList` thay vì `.map` khi hiển thị danh sách dài.
- Thêm `keyExtractor` ổn định cho `FlatList`.
- Tránh tạo function inline liên tục trong render nếu component phức tạp:
  - Có thể dùng `useCallback` khi cần.

Ví dụ:

```tsx
const renderItem = useCallback(
  ({ item }) => <UserItem user={item} />,
  [],
)

return (
  <FlatList
    data={users}
    keyExtractor={item => item.id}
    renderItem={renderItem}
  />
)
```

- Không render component nặng nếu không cần thiết (dùng điều kiện).

---

## 8. Environment và config

- Không hard-code URL API trong nhiều file.
- Dùng file config:

```ts
// src/config.ts
export const CONFIG = {
  API_BASE_URL: 'https://example.com/api',
}
```

Hoặc dùng `.env` với `react-native-config` (nếu cần nhiều môi trường dev, staging, prod).

---

## 9. Tách logic ra hook

Khi màn hình có logic phức tạp (gọi API, xử lý nhiều state), nên tách ra hook:

```ts
// src/hooks/useUserList.ts
import { useEffect, useState } from 'react'
import { userApi } from '../api/userApi'

export const useUserList = () => {
  const [users, setUsers] = useState([])
  const [loading, setLoading] = useState(false)

  const fetchUsers = async () => {
    setLoading(true)
    const data = await userApi.getAll()
    setUsers(data)
    setLoading(false)
  }

  useEffect(() => {
    fetchUsers()
  }, [])

  return { users, loading, refetch: fetchUsers }
}
```

Màn hình:

```tsx
const { users, loading, refetch } = useUserList()
```

Lợi ích:

- Màn hình chỉ tập trung render UI.
- Logic có thể tái sử dụng.

---

## 10. Code style

Nên thống nhất:

- Dấu nháy `'` hoặc `"`.
- Dùng `;` hoặc không.
- Dấu phẩy cuối (trailing comma).
- `camelCase` cho biến, `PascalCase` cho component.

Có thể dùng:

- ESLint để check code.
- Prettier để format tự động.

---

## 11. Checklist nhanh

Khi thêm feature mới, tự hỏi:

1. UI đã tách component hợp lý chưa?
2. API đã tách vào layer riêng chưa?
3. State nào cần global, state nào chỉ local?
4. Có xử lý loading, error, empty state?
5. Tên file, tên biến có rõ nghĩa không?