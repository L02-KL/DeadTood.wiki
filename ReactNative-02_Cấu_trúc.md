Dự án được xây dựng bằng Expo và sử dụng Expo Router để quản lý điều hướng bằng cơ chế file-based routing. Mọi file trong thư mục `app/` tương ứng một route của ứng dụng — tương tự Next.js.

Dự án sử dụng TypeScript và chia module theo tính chất:

- Screens (trong app/)
- UI components
- Hooks
- Theme
- Assets
- Scripts phục vụ development

## 1. Cấu trúc thư mục

Cây thư mục chính:

```
.
├── app/
│   ├── _layout.tsx
│   ├── modal.tsx
│   ├── (tabs)/
│   │   ├── index.tsx
│   │   └── explore.tsx
│
├── components/
│   └── ui/
│
├── constants/
│   └── theme.ts
│
├── assets/
│
├── hooks/
│
├── scripts/
│   └── reset-project.js
│
├── app.json
├── tsconfig.json
├── package.json
└── eslint.config.js
```

## 2. Giải thích từng phần

### `app/`
Trung tâm của toàn bộ routing. Các màn hình (screen) nằm tại đây.

### `_layout.tsx`
Layout gốc bao ngoài toàn app. Quy định header, tab bar, provider…

### `modal.tsx`
Modal tái sử dụng, được khai báo như một route độc lập.

### `(tabs)/`
Group route dạng tab. Mỗi file trong đây là một tab screen.

### `components/`
Chứa các UI component dùng chung.

### `components/ui/`
Các primitive UI nhỏ (icon, button đơn giản, badge…)

### `constants/theme.ts`
Giá trị theme chung như màu sắc, spacing, font size…

### `hooks/`
Các custom hook dùng chung trong dự án.

### `scripts/`
Script phục vụ dev, như reset project.

### `app.json`
Cấu hình của Expo cho build & runtime.

### `tsconfig.json`
Cấu hình TypeScript.

### `eslint.config.js`
Quy định linting toàn dự án.

## 3. Cài đặt & chạy dự án

```bash
npm install
npx expo start
```

Chạy trên iOS simulator:

```bash
npx expo start --ios
```

Chạy trên Android emulator:

```bash
npx expo start --android
```

Reset project:

```bash
npm run reset-project
```

## 4. Quy ước code (best practices)

### 4.1 Tách UI và logic

- UI để trong `components/`
- Logic để trong `hooks/` hoặc service riêng

### 4.2 File API — tạo axios instance

Thư mục API nên như sau:

```
api/
├── client.ts
├── auth.api.ts
├── user.api.ts
└── course.api.ts
```

Ví dụ `api/client.ts`:

```ts
import axios from "axios";

export const client = axios.create({
  baseURL: "https://api.example.com",
  timeout: 8000
});
```

### 4.3 Folder theo feature (khuyến nghị)

```
features/
├── auth/
│   ├── components/
│   ├── hooks/
│   ├── api/
│   └── screens/
└── course/
    ├── components/
    ├── hooks/
    ├── api/
    └── screens/
```

### 4.4 Naming rule

- Component: PascalCase (`HomeScreen.tsx`)
- Hooks: camelCase + prefix (`useAuth.ts`)
- File: kebab-case (`auth-header.tsx`)

--- 

[![Xem video](https://img.icons8.com/clouds/512/video-play.png)](https://drive.google.com/file/d/ID_VIDEO/view?usp=sharing)
