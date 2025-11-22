# 06. Tạo màn hình mới

## 1. Mục tiêu

Phần này hướng dẫn:

- Thêm một màn hình mới vào dự án React Native.
- Kết nối với React Navigation.
- Truyền tham số giữa các màn hình.
- Tổ chức code cho màn hình dễ bảo trì.

Ví dụ dùng `@react-navigation/native` với Stack Navigator.

---

## 2. Thiết lập React Navigation (tóm tắt)

Nếu bạn chưa cài:

```bash
npm install @react-navigation/native
npm install react-native-screens react-native-safe-area-context
npm install @react-navigation/native-stack
```

App root (ví dụ `App.tsx`):

```tsx
import React from 'react'
import { NavigationContainer } from '@react-navigation/native'
import { createNativeStackNavigator } from '@react-navigation/native-stack'
import { HomeScreen } from './src/screens/HomeScreen'
import { ProfileScreen } from './src/screens/ProfileScreen'

export type RootStackParamList = {
  Home: undefined
  Profile: { userId: string }
}

const Stack = createNativeStackNavigator<RootStackParamList>()

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator initialRouteName="Home">
        <Stack.Screen name="Home" component={HomeScreen} options={{ title: 'Trang chủ' }} />
        <Stack.Screen name="Profile" component={ProfileScreen} options={{ title: 'Hồ sơ' }} />
      </Stack.Navigator>
    </NavigationContainer>
  )
}
```

---

## 3. Tạo file màn hình mới

Tạo `src/screens/ProfileScreen.tsx`:

```tsx
import React from 'react'
import { View, Text, Button, StyleSheet } from 'react-native'
import { NativeStackScreenProps } from '@react-navigation/native-stack'
import { RootStackParamList } from '../../App'

type Props = NativeStackScreenProps<RootStackParamList, 'Profile'>

export const ProfileScreen: React.FC<Props> = ({ route, navigation }) => {
  const { userId } = route.params

  const handleOpenSettings = () => {
    navigation.navigate('Home') // hoặc navigate sang màn khác
  }

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Màn hình Profile</Text>
      <Text>User ID: {userId}</Text>

      <Button title="Về Home" onPress={handleOpenSettings} />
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
    marginBottom: 12,
  },
})
```

Giải thích:

- `Props` sử dụng `NativeStackScreenProps` để có type cho `route`, `navigation`.
- `route.params.userId` đọc tham số từ màn trước.
- Dùng `StyleSheet.create` để tách style.

---

## 4. Thêm điều hướng từ màn hình khác

Ví dụ ở `HomeScreen`:

```tsx
import React from 'react'
import { View, Text, Button, StyleSheet } from 'react-native'
import { NativeStackScreenProps } from '@react-navigation/native-stack'
import { RootStackParamList } from '../../App'

type Props = NativeStackScreenProps<RootStackParamList, 'Home'>

export const HomeScreen: React.FC<Props> = ({ navigation }) => {
  const handleGoToProfile = () => {
    navigation.navigate('Profile', { userId: '123' })
  }

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Trang chủ</Text>
      <Button title="Đi tới Profile" onPress={handleGoToProfile} />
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
    marginBottom: 12,
  },
})
```

---

## 5. Quy ước khi tạo màn hình mới

Gợi ý:

- Tên file: `TênScreen.tsx` (ví dụ: `UserListScreen.tsx`).
- Tên component: trùng với tên file (để dễ tìm).
- Tách phần logic phức tạp ra hook riêng, ví dụ `useUserList`.
- Không gọi API trực tiếp trong `render`. Chỉ gọi trong `useEffect` hoặc handler.

Ví dụ tách logic:

```tsx
// src/screens/UserListScreen/useUserList.ts
import { useEffect, useState } from 'react'
import { userApi, UserProfile } from '../../api/userApi'

export const useUserList = () => {
  const [users, setUsers] = useState<UserProfile[]>([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const fetchUsers = async () => {
    try {
      setLoading(true)
      setError(null)
      const data = await userApi.getAll()
      setUsers(data)
    } catch (e: any) {
      setError('Không thể tải danh sách người dùng')
    } finally {
      setLoading(false)
    }
  }

  useEffect(() => {
    fetchUsers()
  }, [])

  return { users, loading, error, refetch: fetchUsers }
}
```

`UserListScreen.tsx`:

```tsx
import React from 'react'
import { View, Text, FlatList, ActivityIndicator } from 'react-native'
import { useUserList } from './useUserList'

export const UserListScreen = () => {
  const { users, loading, error, refetch } = useUserList()

  if (loading && users.length === 0) {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
        <ActivityIndicator />
      </View>
    )
  }

  if (error) {
    return (
      <View style={{ padding: 16 }}>
        <Text>{error}</Text>
        <Text onPress={refetch}>Thử lại</Text>
      </View>
    )
  }

  return (
    <View style={{ flex: 1 }}>
      <FlatList
        data={users}
        keyExtractor={item => item.id}
        renderItem={({ item }) => <Text>{item.name}</Text>}
      />
    </View>
  )
}
```

---

## 6. Checklist khi tạo màn hình mới

1. Đã khai báo màn hình trong `Stack.Navigator`.
2. Nếu màn hình nhận params: đã định nghĩa trong `RootStackParamList`.
3. Đã tách style sang `StyleSheet`.
4. Đã tách logic phức tạp sang hook riêng nếu cần.
5. Đã xử lý loading, error nếu màn hình gọi API.