# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

## Đáp án: **B**

Phương án **B** là lựa chọn tối ưu nhất vì đáp ứng đầy đủ **5 thành phần cốt lõi của Prompt** (Role – Goal – Context – Constraint – Format), giúp AI hiểu rõ vai trò, mục tiêu, bối cảnh, các ràng buộc nghiệp vụ và định dạng đầu ra ngay từ đầu. Điều này giúp AI sinh mã nguồn chính xác ngay lần đầu và hạn chế tối đa việc phải chỉnh sửa thủ công.

---

# Phân tích theo 5 thành phần cốt lõi

| Thành phần | Có trong phương án B | Vai trò |
|------------|----------------------|----------|
| **Role (Vai trò)** | ✅ "Hãy đóng vai trò là một Java Developer chuyên nghiệp." | Định hướng AI trả lời như một lập trình viên có kinh nghiệm, tạo ra mã nguồn theo chuẩn thực tế. |
| **Goal (Mục tiêu)** | ✅ "Viết class UserService xử lý đăng ký tài khoản (registerUser)." | Xác định rõ AI cần tạo gì (một lớp Service và hàm `registerUser`). |
| **Context (Bối cảnh)** | ✅ "Dự án sử dụng Spring Boot 3.x và Java 17." | Giúp AI sử dụng đúng cú pháp, annotation và API tương thích với Java 17 và Spring Boot 3.x. |
| **Constraint (Ràng buộc)** | ✅ Kiểm tra email bằng `userRepository.existsByEmail()`, nếu trùng ném `DuplicateEmailException`; mật khẩu phải được mã hóa bằng `PasswordEncoder`. | Đảm bảo mã nguồn đúng nghiệp vụ và đúng yêu cầu đề bài. |
| **Format (Định dạng đầu ra)** | ✅ Trình bày dưới dạng mã nguồn Java kèm chú thích tiếng Việt ở từng bước. | Quy định rõ cách AI xuất kết quả, giúp người đọc dễ hiểu và dễ sử dụng. |

---

# Vì sao phương án B tối ưu nhất?

Phương án B mô tả đầy đủ và chi tiết:

- Có **Role** nên AI hiểu cần tư duy như một lập trình viên Java chuyên nghiệp.
- Có **Goal** rõ ràng: viết `UserService` với hàm `registerUser`.
- Có **Context** về phiên bản Java và Spring Boot nên tránh sinh code không tương thích.
- Có **Constraint** đầy đủ:
    - Kiểm tra email bằng `userRepository.existsByEmail()`.
    - Mã hóa mật khẩu bằng `PasswordEncoder`.
    - Ném `DuplicateEmailException`.
- Có **Format** yêu cầu code Java sạch, chuẩn OOP và có chú thích tiếng Việt.

➡️ Đây là một prompt hoàn chỉnh, giảm tối đa khả năng AI hiểu sai yêu cầu.

---

# Phân tích phương án A

## Đánh giá theo 5 thành phần

| Thành phần | Có/Không | Nhận xét |
|------------|----------|----------|
| **Role** | ❌ | Không xác định AI đóng vai trò gì. |
| **Goal** | ✅ | Có yêu cầu viết chức năng đăng ký tài khoản. |
| **Context** | ❌ | Không nêu Java 17 hay Spring Boot 3.x. |
| **Constraint** | ⚠️ | Chỉ nói kiểm tra email và mã hóa mật khẩu, nhưng không chỉ rõ dùng `existsByEmail()` hay ném `DuplicateEmailException`. |
| **Format** | ❌ | Không yêu cầu cấu trúc code hoặc chú thích tiếng Việt. |

### Hệ quả

AI có thể:

- Tự tạo cách kiểm tra email khác.
- Không dùng `userRepository.existsByEmail()`.
- Không ném `DuplicateEmailException`.
- Không sinh class `UserService`.
- Không có chú thích tiếng Việt.
- Có thể sử dụng API của Spring Boot phiên bản cũ.

➡️ Prompt khá ngắn nên chất lượng đầu ra không ổn định.

---

# Phân tích phương án C

## Đánh giá theo 5 thành phần

| Thành phần | Có/Không | Nhận xét |
|------------|----------|----------|
| **Role** | ❌ | Không có vai trò. |
| **Goal** | ✅ | Có mục tiêu tạo hàm đăng ký. |
| **Context** | ⚠️ | Chỉ nói Spring Boot, không nêu Java 17 hoặc Spring Boot 3.x. |
| **Constraint** | ⚠️ | Có kiểm tra email và ném exception nhưng thiếu yêu cầu dùng `existsByEmail()` và thiếu mã hóa mật khẩu bằng `PasswordEncoder`. |
| **Format** | ⚠️ | Chỉ yêu cầu code Java, không yêu cầu chú thích hoặc chuẩn OOP. |

### Hệ quả

AI có thể:

- Không mã hóa mật khẩu.
- Tự viết cách kiểm tra email khác.
- Không tạo `UserService`.
- Không đúng chuẩn OOP.
- Không có chú thích tiếng Việt.

➡️ Chỉ đáp ứng một phần yêu cầu nghiệp vụ.

---

# So sánh tổng hợp

| Thành phần | A | B | C |
|------------|---|---|---|
| **Role** | ❌ | ✅ | ❌ |
| **Goal** | ✅ | ✅ | ✅ |
| **Context** | ❌ | ✅ | ⚠️ |
| **Constraint** | ⚠️ | ✅ | ⚠️ |
| **Format** | ❌ | ✅ | ⚠️ |

**Chú thích:**

- ✅ Đầy đủ
- ⚠️ Có nhưng chưa đầy đủ
- ❌ Thiếu

---

# Kết luận

## **Đáp án đúng: B**

Phương án **B** đáp ứng đầy đủ **5 thành phần cốt lõi của Prompt Engineering**:

1. **Role** – Đóng vai Java Developer chuyên nghiệp.
2. **Goal** – Viết `UserService` với hàm `registerUser`.
3. **Context** – Dự án sử dụng Java 17 và Spring Boot 3.x.
4. **Constraint** – Kiểm tra email bằng `userRepository.existsByEmail()`, mã hóa mật khẩu bằng `PasswordEncoder`, ném `DuplicateEmailException`.
5. **Format** – Xuất mã nguồn Java sạch, chuẩn OOP và có chú thích tiếng Việt.

Nhờ đầy đủ các thành phần trên, phương án **B** giúp AI tạo ra mã nguồn chính xác, đúng nghiệp vụ, đúng công nghệ và đúng định dạng ngay từ lần sinh đầu tiên, hạn chế tối đa việc chỉnh sửa thủ công.