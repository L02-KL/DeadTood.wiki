# React Native – Tùy chỉnh Theme

## 1. Giới thiệu

Tùy chỉnh theme trong React Native cho phép bạn thay đổi giao diện toàn
app dựa trên màu sắc, typography, kích thước, light/dark mode…  
Việc cấu trúc hệ thống theme tốt giúp:

-   Dễ bảo trì  
-   Dễ mở rộng  
-   Đồng bộ UI toàn dự án  
-   Hỗ trợ đổi theme động theo hệ điều hành hoặc theo cài đặt của người
    dùng

------------------------------------------------------------------------

## 2. Các cách tiếp cận phổ biến

### 2.1. Tự xây dựng hệ thống theme

-   Tự tạo object theme và truyền qua React Context  
-   Kiểm soát tuyệt đối  
-   Không phụ thuộc thư viện ngoài  
-   Cần cấu trúc rõ ràng

### 2.2. Sử dụng thư viện UI hỗ trợ sẵn theme

Ví dụ: - React Native Paper  
- NativeBase  
- React Native Elements

Ưu điểm: theme system mạnh – dễ mở rộng  
Nhược: khó tùy biến sâu khi app phức tạp

------------------------------------------------------------------------

## 3. Hệ thống Theme cơ bản

### 3.1. Màu sắc (Colors)

``` js
colors: {
  primary: '#4A90E2',
  secondary: '#50E3C2',
  background: '#FFFFFF',
  surface: '#F5F5F5',
  text: '#333333',
  disabled: '#9E9E9E',
  error: '#FF5252'
}
```

### 3.2. Typography

``` js
typography: {
  body: { fontSize: 16, lineHeight: 22 },
  heading: { fontSize: 24, fontWeight: 'bold' },
  caption: { fontSize: 12, color: '#777' }
}
```

### 3.3. Spacing & Layout

``` js
spacing: {
  xs: 4,
  sm: 8,
  md: 16,
  lg: 24,
  xl: 32
}
```

### 3.4. Radius, Elevation

``` js
radius: { sm: 6, md: 10, lg: 16 }
shadow: { card: 4, modal: 8 }
```

------------------------------------------------------------------------

## 4. Light Theme & Dark Theme

### 4.1. Cấu trúc theme

``` js
const LightTheme = {
  mode: 'light',
  colors: {
    background: '#FFFFFF',
    text: '#1A1A1A',
    primary: '#007AFF'
  }
}

const DarkTheme = {
  mode: 'dark',
  colors: {
    background: '#000000',
    text: '#FFFFFF',
    primary: '#0A84FF'
  }
}
```

### 4.2. Tự động theo hệ điều hành

``` js
import { useColorScheme } from 'react-native'
const scheme = useColorScheme() // 'light' | 'dark'
```

------------------------------------------------------------------------

## 5. Theme Context – Cách triển khai chuẩn

### 5.1. Tạo ThemeContext

``` js
const ThemeContext = createContext()

export const ThemeProvider = ({ children }) => {
  const system = useColorScheme()
  const [theme, setTheme] = useState(system === 'dark' ? DarkTheme : LightTheme)

  const toggleTheme = () => {
    setTheme(prev =>
      prev.mode === 'light' ? DarkTheme : LightTheme
    )
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}
```

### 5.2. Sử dụng Theme trong component

``` js
const { theme } = useContext(ThemeContext)

return (
  <View style={{ backgroundColor: theme.colors.background }}>
    <Text style={{ color: theme.colors.text }}>
      Hello Theme!
    </Text>
  </View>
)
```

------------------------------------------------------------------------

## 6. Tùy chỉnh Component theo theme

### 6.1. Themed Button

``` js
const ThemedButton = ({ label }) => {
  const { theme } = useContext(ThemeContext)

  return (
    <TouchableOpacity
      style={{
        backgroundColor: theme.colors.primary,
        padding: theme.spacing.md,
        borderRadius: theme.radius.md
      }}>
      <Text style={{ color: theme.colors.text }}>{label}</Text>
    </TouchableOpacity>
  )
}
```

### 6.2. Themed Screen Container

``` js
const Screen = ({ children }) => {
  const { theme } = useContext(ThemeContext)

  return (
    <View style={{ flex: 1, backgroundColor: theme.colors.background }}>
      {children}
    </View>
  )
}
```

------------------------------------------------------------------------

## 7. Quản lý State cho Theme

### Cách 1: Context API

Dễ dùng, nhẹ, phù hợp cho hầu hết dự án.

### Cách 2: Redux / Zustand / Jotai

Dùng khi app lớn, nhiều component cần đồng bộ theme.

### Cách 3: Lưu theme bằng AsyncStorage

``` js
await AsyncStorage.setItem('theme', 'dark')
```

------------------------------------------------------------------------

## 8. Best Practices

-   Không hard-code màu trong component  
-   Tách theme thành folder riêng  
-   Tạo custom hook: `useTheme()`  
-   Đặt tên color theo ngữ nghĩa (primary, text…)  
-   Dùng StyleSheet để tối ưu hiệu năng  
-   Test UI ở cả light và dark mode

------------------------------------------------------------------------

## 9. Cấu trúc thư mục mẫu

    src/
     ├─ theme/
     │    ├─ LightTheme.js
     │    ├─ DarkTheme.js
     │    ├─ ThemeContext.js
     │    ├─ index.js
     └─ components/
          ├─ ThemedButton.js
          ├─ ThemedText.js

------------------------------------------------------------------------

## 10. Kết luận

Tùy chỉnh theme giúp ứng dụng React Native:

-   Trải nghiệm tốt hơn  
-   UI đồng nhất  
-   Dễ mở rộng, dễ bảo trì

Việc tách theme ra khỏi UI là cách tiếp cận hiệu quả và chuẩn để xây
dựng ứng dụng chuyên nghiệp.
