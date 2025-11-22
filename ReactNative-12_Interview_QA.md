## 1. Mục tiêu

Phần này cung cấp:

- Bộ câu hỏi gợi ý cho phỏng vấn React Native.
- Chia theo nhóm chủ đề: JavaScript, React, React Native, API, state, testing.
- Gợi ý hướng trả lời ngắn gọn (không phải script thuộc lòng).

Mục đích là để bạn luyện tập và tự phát triển cách trả lời của riêng mình.

---

## 2. JavaScript cơ bản

1. Sự khác nhau giữa `var`, `let`, `const`?
   - Gợi ý trả lời: nói về scope, hoisting, khả năng gán lại.

2. Arrow function khác gì function thường?
   - Gợi ý: `this`, `arguments`, cú pháp ngắn gọn.

3. Promise là gì? Khác gì với async/await?
   - Gợi ý: Promise mô tả một giá trị ở tương lai, async/await giúp code dễ đọc hơn.

4. Destructuring là gì?
   - Gợi ý: cú pháp rút gọn lấy giá trị từ object/array.

---

## 3. React cơ bản

1. State và props khác nhau thế nào?
   - Gợi ý: state là dữ liệu nội bộ component, props là dữ liệu truyền từ cha.

2. useEffect dùng để làm gì?
   - Gợi ý: xử lý side-effect như gọi API, subscribe, update title.

3. Controlled component là gì?
   - Gợi ý: component mà value được điều khiển bởi state.

4. Tại sao cần key khi render list?
   - Gợi ý: giúp React nhận diện từng item, tránh re-render sai.

---

## 4. React Native

1. Khác nhau giữa React và React Native?
   - Gợi ý: React chạy web, dùng DOM; React Native dùng component native, không dùng DOM.

2. Một số component cơ bản trong React Native?
   - Gợi ý: View, Text, Image, ScrollView, FlatList, TextInput.

3. Flexbox hoạt động thế nào trong React Native?
   - Gợi ý: chủ yếu trục chính (flexDirection), justifyContent, alignItems.

4. FlatList dùng khi nào? Vì sao không dùng map?
   - Gợi ý: tối ưu hiệu năng khi list dài, virtualized list.

5. Cách xử lý đa nền tảng (iOS/Android) trong React Native?
   - Gợi ý: Platform module, file `.ios.tsx`, `.android.tsx`, hoặc check platform để đổi behavior.

---

## 5. Navigation

1. Stack, Tab, Drawer navigation là gì?
   - Gợi ý: Stack theo dạng push/pop, Tab là nhiều tab đá qua lại, Drawer là menu trượt.

2. Cách truyền params giữa màn hình?
   - Gợi ý: `navigation.navigate('Profile', { userId: '123' })` và đọc bằng `route.params`.

3. Deep link là gì?
   - Gợi ý: mở màn hình trong app qua đường link bên ngoài.

---

## 6. API và data

1. Cách gọi API trong React Native?
   - Gợi ý: dùng fetch hoặc axios trong `useEffect` hoặc handler.

2. Cách xử lý loading, error, empty data?
   - Gợi ý: ba trạng thái:
     - loading: hiển thị spinner.
     - error: hiển thị thông báo, nút retry.
     - empty: hiển thị message "không có dữ liệu".

3. Pagination là gì? Cách làm đơn giản?
   - Gợi ý: gọi API với page, limit; khi scroll cuối list thì tăng page.

4. CORS có ảnh hưởng tới React Native không?
   - Gợi ý: thường ít hơn web vì request xuất phát từ thiết bị, nhưng vẫn phải quan tâm API side.

---

## 7. State management

1. Khi nào dùng state local, khi nào dùng global?
   - Gợi ý: state chỉ dùng trong 1 component thì để local; state dùng nhiều nơi thì đưa vào store.

2. So sánh Redux và Zustand?
   - Gợi ý: Redux mạnh nhưng nhiều boilerplate; Zustand nhẹ, API đơn giản.

3. Ví dụ một store Zustand đơn giản?
   - Gợi ý: code demo `count`, `increase`, `decrease`.

---

## 8. Performance và tối ưu

1. Khi nào nên dùng `React.memo`?
   - Gợi ý: khi component con nặng và props không đổi thường xuyên.

2. useCallback dùng để làm gì?
   - Gợi ý: giữ reference function ổn định, tránh re-render component con không cần thiết.

3. Một số cách tối ưu list?
   - Gợi ý: dùng FlatList, keyExtractor, limit số item render lúc đầu, dùng `getItemLayout` nếu có thể.

---

## 9. Testing và quality

1. Bạn có kinh nghiệm viết test cho React Native không?
   - Gợi ý: nếu có, nói về Jest, React Native Testing Library; nếu chưa, nói về hướng sẽ tìm hiểu.

2. Bạn kiểm tra chất lượng code thế nào?
   - Gợi ý: ESLint, Prettier, review code, manual test trên nhiều thiết bị.

---

## 10. Câu hỏi về dự án cá nhân

Thường interviewer sẽ hỏi:

1. Hãy kể về một app React Native bạn đã làm.
2. Vai trò của bạn trong dự án?
3. Một vấn đề kỹ thuật khó bạn từng gặp và cách giải quyết?

Chuẩn bị trước:

- Mô tả ngắn gọn 1–2 dự án:
  - Chức năng chính.
  - Tech stack (React Native, Zustand, React Navigation,...).
- Nêu rõ phần bạn trực tiếp làm:
  - API integration.
  - Navigation.
  - Form nhập liệu, validation,...
- Một vấn đề cụ thể:
  - Ví dụ: lỗi performance với FlatList.
  - Cách bạn debug và fix.

---

## 11. Cách luyện tập với bộ câu hỏi

Gợi ý cách dùng:

1. Đọc câu hỏi.
2. Tự trả lời bằng lời nói trong 1–2 phút.
3. Ghi âm lại, nghe lại và cải thiện:
   - Trả lời đủ ý chưa.
   - Có ví dụ cụ thể không.
4. Ghi chú lại những phần chưa rõ → quay lại docs hoặc video để bổ sung kiến thức.

Mục tiêu không phải thuộc lòng, mà là:

- Hiểu bản chất.
- Trình bày được rõ ràng, có cấu trúc.