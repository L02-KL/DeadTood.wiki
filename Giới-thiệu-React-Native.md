## 1. Kiến trúc tổng quan

React Native sử dụng kiến trúc gồm các tầng:

- JavaScript Engine (Hermes / JSC)
- JSI (JavaScript Interface)
- TurboModules + Fabric Renderer
- Native UI (iOS / Android)

<img src="https://dev-to-uploads.s3.amazonaws.com/uploads/articles/f84jfhqcto6828atg0hb.png" width="420" />


## 2. JavaScript Engine

React Native chạy toàn bộ logic trên JavaScript Engine:

- Hermes (default, tối ưu hiệu năng)
- JSC (Safari JavaScript engine)

Engine xử lý React, state, event, và gửi lệnh render tới native layer.


## 3. JSI (JavaScript Interface)

JSI thay thế Bridge cũ, giúp:

- JS ↔ Native giao tiếp trực tiếp (không JSON serialize)
- Cho phép synchronous calls
- Native binding nhanh hơn
- Là nền tảng của TurboModules và Fabric

<img src="https://dev-to-uploads.s3.amazonaws.com/uploads/articles/cyc9z7bbx5znh44enud8.png" width="420" />


## 4. Fabric Renderer

Fabric là hệ thống render mới:

- Render bằng native views
- Tương thích React 18 concurrent rendering
- Dùng Yoga layout engine (C++)
- Nhanh, mượt và ổn định hơn UIManager cũ

<img src="https://dev-to-uploads.s3.amazonaws.com/uploads/articles/ozx4oqxcnlrsd1jivhuf.png" width="420" />


## 5. Thread Model

React Native có 3 thread chính:

### JavaScript Thread
Xử lý JS, state, logic.

### Shadow Thread  
Tính layout bằng Yoga.

### UI Thread  
Vẽ UI và xử lý gesture, animation.

<img src="https://dev-to-uploads.s3.amazonaws.com/uploads/articles/emybiq6tk48hcgv8cuqv.png" width="420" />


## ⚠️ Problems with Old Architecture (Bridge)

Những hạn chế khi dùng Bridge:

- Truyền dữ liệu phải serialize → chậm  
- Dễ nghẽn khi nhiều event cùng lúc  
- Drop frame, scroll giật  
- Layout tree duplicated → tốn RAM  
- Không hỗ trợ concurrent rendering

<img src="https://dev-to-uploads.s3.amazonaws.com/uploads/articles/5zduclxyofcivugwt00f.png" width="420" />


## 6. TurboModules

TurboModules + JSI mang lại:

- Native module load theo nhu cầu (lazy load)
- Startup nhanh hơn
- Binding JS ↔ Native trực tiếp
- Dễ viết module Swift/Kotlin
- Không còn phụ thuộc Bridge


## 7. Bộ câu hỏi phỏng vấn React Native

### 1. Kiến trúc React Native
| Câu hỏi |
|--------|
| React Native hoạt động như thế nào dưới gầm máy? |
| Điểm khác nhau giữa kiến trúc cũ và kiến trúc mới (New Architecture)? |
| Bridge là gì và vì sao nó chậm? |
| JSI là gì và nó thay thế Bridge bằng cách nào? |
| Fabric Renderer giải quyết vấn đề gì? |
| TurboModules là gì và vì sao startup time tăng đáng kể? |
| Codegen đóng vai trò gì trong kiến trúc mới? |

### 2. JavaScript Engine
| Câu hỏi |
|--------|
| Hermes khác gì JSC? |
| Vì sao startup time trên Hermes nhanh hơn? |
| Bytecode trong Hermes là gì và lợi ích ra sao? |

### 3. Thread Model
| Câu hỏi |
|--------|
| React Native có bao nhiêu thread chính? |
| Chuyện gì xảy ra khi JS Thread bị block? |
| Vai trò của Shadow Thread và Yoga là gì? |
| UI Thread quản lý những gì? |

### 4. Rendering và Layout
| Câu hỏi |
|--------|
| Quy trình render từ React đến Native diễn ra như thế nào? |
| Flexbox trong React Native khác gì Flexbox trên web? |
| Vì sao Yoga được dùng thay vì CSS Engine? |

### 5. Performance
| Câu hỏi |
|--------|
| Những nguyên nhân phổ biến gây giật, lag hoặc drop FPS? |
| Cách tối ưu FlatList? |
| Khi nào nên dùng memo, useCallback, useMemo? |
| Vì sao component bị re-render nhiều? |
| Cách đo hiệu năng của ứng dụng React Native? |

### 6. Native Modules
| Câu hỏi |
|--------|
| Khi nào cần viết native module? |
| Sự khác nhau giữa Native Module cũ và TurboModule? |
| Trong kiến trúc mới, JavaScript gọi native như thế nào? |

### 7. Navigation
| Câu hỏi |
|--------|
| Khác nhau giữa StackNavigator và NativeStackNavigator? |
| Vì sao NativeStack mượt hơn Stack thường? |

### 8. State Management
| Câu hỏi |
|--------|
| So sánh Redux Toolkit, Zustand và Context API? |
| Khi nào ưu tiên Zustand thay vì Redux Toolkit? |

### 9. Networking và Async
| Câu hỏi |
|--------|
| Khác biệt giữa useEffect và useFocusEffect? |
| Vì sao API bị gọi nhiều lần? |
| Cách tránh double effect trong React 18? |

### 10. Security
| Câu hỏi |
|--------|
| AsyncStorage có an toàn không? |
| Khác nhau giữa SecureStore và Keychain/Keystore? |
| Làm sao để bảo vệ access token trong ứng dụng? |

### 11. Expo và React Native CLI
| Câu hỏi |
|--------|
| Khi nào nên dùng Expo? |
| Khi nào nên eject sang React Native CLI? |
| Những giới hạn thực tế khi dùng Expo? |

### 12. Build và Release
| Câu hỏi |
|--------|
| Quy trình build APK/AAB bằng EAS Build? |
| Vì sao app size lớn và cách tối ưu dung lượng? |

### 13. Testing
| Câu hỏi |
|--------|
| Jest phù hợp cho loại test nào? |
| Detox là gì và cách dùng để test end-to-end? |

### 14. Tình huống kỹ thuật thực tế
| Câu hỏi |
|--------|
| App bị giật khi scroll, bạn debug thế nào? |
| API gọi liên tục ba lần, bạn xử lý ra sao? |
| Màn hình load chậm, bạn đo ở đâu? |
| Navigation bị freeze, bạn kiểm tra gì đầu tiên? |
