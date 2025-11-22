## 1. Mục tiêu

Phần này giới thiệu:

- Cách chạy app trong môi trường phát triển.
- Build app cho Android và iOS ở chế độ release.
- Một số gợi ý hướng phát triển dự án.

---

## 2. Chạy app trong môi trường development

Câu lệnh cơ bản:

```bash
# Android
npx react-native run-android

# iOS (trên macOS có Xcode)
npx react-native run-ios
```

Lưu ý:

- Một thiết bị phải được kết nối:
  - Android: emulator hoặc điện thoại bật USB debugging.
  - iOS: simulator hoặc iPhone đã trust máy.

Nếu chỉ muốn start metro:

```bash
npx react-native start
```

---

## 3. Build Android release

### 3.1. Tạo keystore

Trong thư mục Android:

```bash
keytool -genkeypair -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

Lưu file `my-release-key.keystore` vào `android/app`.

### 3.2. Cấu hình `gradle.properties`

```properties
MYAPP_UPLOAD_STORE_FILE=my-release-key.keystore
MYAPP_UPLOAD_KEY_ALIAS=my-key-alias
MYAPP_UPLOAD_STORE_PASSWORD=your-store-password
MYAPP_UPLOAD_KEY_PASSWORD=your-key-password
```

### 3.3. Sửa `android/app/build.gradle`

Trong `android/app/build.gradle`:

```gradle
android {
    // ...
    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }

    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}
```

### 3.4. Build

```bash
cd android
./gradlew assembleRelease
```

File đầu ra:

```txt
android/app/build/outputs/apk/release/app-release.apk
```

Bạn có thể:

- Cài trực tiếp lên thiết bị để test.
- Upload lên store nếu đã cấu hình đầy đủ.

---

## 4. Build iOS release (tổng quan)

Với iOS, cần:

1. Mở `ios/YourApp.xcworkspace` bằng Xcode.
2. Chọn scheme và target thiết bị.
3. Chọn `Any iOS Device (arm64)` để build archive.
4. Vào `Product` → `Archive`.
5. Từ Organizer:
   - Export để cài nội bộ (Ad Hoc).
   - Hoặc upload lên App Store.

Cần Apple Developer Program và provisioning profile.

---

## 5. Tách môi trường dev / staging / prod

Không nên hard-code API base URL.

Cách đơn giản:

```ts
// src/config.ts
export const CONFIG = {
  API_BASE_URL: __DEV__
    ? 'https://dev.example.com/api'
    : 'https://prod.example.com/api',
}
```

Trong API client:

```ts
import axios from 'axios'
import { CONFIG } from '../config'

export const api = axios.create({
  baseURL: CONFIG.API_BASE_URL,
})
```

Khi build release (`__DEV__ === false`), app sẽ dùng URL prod.

Nếu cần nhiều môi trường hơn (staging, QA), có thể dùng:

- `react-native-config` để đọc biến môi trường từ `.env`.
- Script build riêng cho từng flavor.

---

## 6. Gợi ý hướng phát triển kỹ thuật

Một số hướng mở rộng cho dự án:

### 6.1. Theme và đa ngôn ngữ

- Áp dụng theme system (light/dark).
- Dùng `react-native-localize` + `i18next` để hỗ trợ nhiều ngôn ngữ.

### 6.2. Cải thiện trải nghiệm offline

- Cache dữ liệu dùng `AsyncStorage`, Realm, MMKV,...
- Thiết kế API offline-first:
  - Hiển thị cache trước.
  - Đồng bộ khi có mạng.

### 6.3. Tối ưu hiệu năng

- Kiểm tra danh sách dài: dùng `FlatList` và pagination.
- Tách component để tránh re-render không cần thiết.
- Dùng `React.memo`, `useCallback`, `useMemo` khi phù hợp.

### 6.4. Kiểm thử

- Viết unit test cho:
  - Logic xử lý dữ liệu.
  - Custom hooks.
- Dùng Jest, React Native Testing Library.

---

## 7. Gợi ý hướng phát triển tính năng

Tùy vào loại ứng dụng, có thể:

- Thêm chức năng push notification (Firebase Cloud Messaging).
- Thêm đăng nhập xã hội (Google, Facebook, Apple).
- Thêm upload ảnh (sử dụng `react-native-image-picker` và API upload).

---

## 8. Checklist trước khi release

1. Tắt console log không cần thiết.
2. Kiểm tra lại:
   - Loading state.
   - Error state.
   - Empty state (không có dữ liệu).
3. Test trên:
   - Android thật.
   - iOS thật nếu có điều kiện.
4. Kiểm tra quyền ứng dụng:
   - Camera.
   - Location.
   - Storage.

Mục tiêu là giảm lỗi production và cải thiện trải nghiệm người dùng khi app được phát hành.