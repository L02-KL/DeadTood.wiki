Tài liệu này hướng dẫn cách chạy dự án React Native (Expo) đúng chuẩn, cách tránh lỗi khi chạy trên máy khác, và cách xuất bản bản demo để giảng viên chấm điểm.

---

## 1. Chuẩn bị môi trường

### Bắt buộc cài đặt trước
- Node.js LTS (18 hoặc 20)
- Expo CLI (sử dụng local CLI từ gói `expo`)

Kiểm tra nhanh:
```bash
node -v
npm -v
```

---

## 2. Cài dependencies

Trong thư mục dự án chạy:

```bash
npm install
```

Nếu gặp lỗi dependencies:
```bash
npm install --legacy-peer-deps
```

---

## 3. Chạy app

### Cách chạy chính:
```bash
npx expo start
```

Khi terminal hiện menu:
- Nhấn **i** → mở iOS Simulator
- Nhấn **a** → mở Android Emulator
- Quét QR bằng Expo Go để mở trên điện thoại thật

---

## 4. Tránh crash khi chạy trên máy khác

Để đảm bảo thầy hoặc bất kỳ ai mở dự án đều không lỗi:

### 4.1 Đồng bộ version Node
Ghi rõ phiên bản Node trong dự án:
```
"engines": {
  "node": ">=18"
}
```

### 4.2 Không commit thư mục bị cache
Đảm bảo `.gitignore` có:
```
node_modules
.expo
.expo-shared
dist
```

### 4.3 Không dùng module native ngoài Expo
Nếu bắt buộc dùng, phải **prebuild**, nhưng để safe:
> Hãy giữ dự án 100% Expo Managed để đảm bảo chạy được trên máy giảng viên.

### 4.4 Kiểm tra lỗi trước khi gửi
Chạy:
```bash
npm run lint
npm run build
npx expo start --no-dev --minify
```
Nếu app chạy được ở chế độ production → gần như chắc chắn không crash.

---

## 5. Xuất bản bản demo để thầy thử trực tiếp

Dùng lệnh:

```bash
npx expo publish
```

Expo sẽ tạo URL dạng:
```
https://expo.dev/@username/projectName
```

Bạn gửi link này cho thầy → mở được ngay trên điện thoại hoặc simulator.

### Lưu ý
- `expo publish` **không cần build APK/AAB**
- Phù hợp cho demo tại lớp, bảo vệ, báo cáo

---

## 6. Tạo bản build APK để nộp thêm (nếu cần)

```bash
npx eas build -p android --profile preview
```

Kết quả tạo file `.apk` tải về và gửi cho thầy.

---

## 7. Checklist trước khi nộp bài

- [ ] `npm install` chạy không lỗi  
- [ ] `npx expo start` chạy ngon  
- [ ] App không dùng native module ngoài Expo Managed  
- [ ] Không có hard-coded absolute path  
- [ ] Không lỗi TypeScript  
- [ ] Có demo public URL từ Expo  
- [ ] Có file APK dự phòng  