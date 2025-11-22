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

| Thư mục / File         | Vai trò |
|------------------------|---------|
| `app/`                 | Trung tâm của toàn bộ routing. Chứa các screen và nested routes theo Expo Router. |
| `_layout.tsx`          | Layout gốc của toàn app: khai báo Provider, header, tab bar, global wrapper. |
| `modal.tsx`            | Một route modal tái sử dụng. Được render dưới dạng *modal screen*. |
| `(tabs)/`              | Group route dạng tab. Mỗi file bên trong là 1 tab screen (`index.tsx`, `explore.tsx`...). |
| `components/`          | Các UI component được tái sử dụng trong nhiều màn hình. |
| `components/ui/`       | Các primitive UI: icon, badge, button nhỏ… (phần được dùng lặp lại nhiều nhất). |
| `constants/theme.ts`   | Giá trị theme chung: màu sắc, spacing, font size, shadow, radius… |
| `hooks/`               | Custom hooks: logic tách khỏi UI (auth hook, theme hook, fetch hook…). |
| `scripts/`             | Script phục vụ dev (`reset-project.js`, generate asset…). |
| `app.json`             | Cấu hình Expo: name, slug, icon, splash, permissions, plugin. |
| `tsconfig.json`        | Cấu hình TypeScript: path alias, strict mode, module resolution. |
| `eslint.config.js`     | Quy định lint: rule, plugin, formatting convention. |

## 2. Cài đặt & chạy dự án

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

## 3. Quy ước code (best practices)

### 3.1 Tách UI và logic

- UI để trong `components/`
- Logic để trong `hooks/` hoặc service riêng

### 3.2 File API — tạo axios instance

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

### 3.3 Folder theo feature (khuyến nghị)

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

### 3.4 Naming rule

- Component: PascalCase (`HomeScreen.tsx`)
- Hooks: camelCase + prefix (`useAuth.ts`)
- File: kebab-case (`auth-header.tsx`)

## 4. Video demo hướng dẫn 
