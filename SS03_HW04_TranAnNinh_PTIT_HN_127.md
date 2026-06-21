# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

# Đáp án: **C**

Phương án **C** là đáp án chính xác vì thể hiện đúng quy trình **Iterative Prompting (Prompt lặp và tối ưu)**. Thay vì bỏ cuộc hoặc bắt đầu lại từ đầu, người dùng tận dụng kết quả mà AI đã sinh ra để tiếp tục phản hồi, chỉ rõ điểm chưa tối ưu và bổ sung yêu cầu nhằm giúp AI cải thiện kết quả ở các lượt trò chuyện tiếp theo.

---

# Phân tích theo quy trình Iterative Prompting

Iterative Prompting là quá trình làm việc với AI theo nhiều vòng lặp, mỗi vòng đều dựa trên kết quả của vòng trước để cải thiện chất lượng đầu ra.

Quy trình gồm 3 bước:

## 1. Đánh giá kết quả (Evaluate)

Sau khi AI sinh đoạn code đầu tiên, người dùng đánh giá chất lượng của kết quả.

Ví dụ:

- Code chạy đúng.
- Thuật toán kiểm tra số nguyên tố vẫn chính xác.
- Tuy nhiên hiệu năng chưa tốt vì duyệt từ `2` đến `n - 1`.

Đây là bước xác định xem kết quả đã đáp ứng yêu cầu hay chưa.

---

## 2. Nhận diện lỗi hoặc điểm chưa tối ưu (Identify Issues)

Người dùng chỉ rõ vấn đề còn tồn tại.

Trong trường hợp này:

- Vòng lặp chạy đến `n - 1`.
- Độ phức tạp thuật toán là **O(n)**.
- Khi kiểm tra các số nguyên tố rất lớn sẽ chạy chậm.

Việc chỉ rõ nguyên nhân giúp AI hiểu chính xác điều gì cần cải thiện thay vì phải suy đoán.

---

## 3. Tinh chỉnh Prompt (Refine Prompt)

Sau khi xác định vấn đề, người dùng tiếp tục phản hồi ngay trong cùng phiên chat:

> "Vòng lặp hiện tại đang duyệt từ 2 đến n-1 nên hiệu năng chưa tối ưu đối với số lớn. Hãy sửa thuật toán để chỉ kiểm tra các ước từ 2 đến căn bậc hai của n (`Math.sqrt(n)`), nhằm giảm độ phức tạp từ **O(n)** xuống **O(√n)**."

AI sẽ sử dụng toàn bộ ngữ cảnh của cuộc hội thoại để sửa lại đoạn code mà không cần giải thích lại từ đầu.

Đây chính là bản chất của **Iterative Prompting**.

---

# Tại sao phương án C là đúng?

Phương án C đáp ứng đầy đủ quy trình:

- **Đánh giá:** Xác định code chạy đúng nhưng chưa tối ưu.
- **Nhận diện lỗi:** Chỉ rõ vòng lặp chạy đến `n - 1`.
- **Tinh chỉnh:** Yêu cầu AI sửa thuật toán bằng cách duyệt đến `Math.sqrt(n)` để giảm độ phức tạp từ **O(n)** xuống **O(√n)**.

Việc giữ nguyên phiên chat giúp AI tận dụng toàn bộ ngữ cảnh trước đó, từ đó cải thiện kết quả nhanh và chính xác hơn.

---

# Phân tích phương án A

## Nội dung

> Bỏ cuộc và tự mình viết lại code tối ưu bằng tay vì AI không thông minh như quảng cáo.

## Vì sao chưa đúng?

Phương án này không áp dụng Iterative Prompting vì:

- Không tận dụng kết quả AI đã tạo.
- Không phản hồi để AI sửa lỗi.
- Không có quá trình đánh giá và tinh chỉnh.

### Hệ quả

- Mất lợi ích của AI trong việc hỗ trợ lập trình.
- Tốn nhiều thời gian viết lại từ đầu.
- Không khai thác được khả năng cải thiện câu trả lời qua nhiều lượt hội thoại.

---

# Phân tích phương án B

## Nội dung

> Mở một phiên chat mới rồi dán lại prompt ban đầu nhưng đổi chữ viết hoa, hy vọng AI sẽ tự hiểu.

## Vì sao chưa đúng?

Phương án này cũng không phải Iterative Prompting vì:

- Xóa toàn bộ ngữ cảnh của cuộc trò chuyện trước.
- Không chỉ rõ điểm chưa tối ưu.
- Không cung cấp yêu cầu bổ sung.

Việc chỉ thay đổi cách viết hoa không giúp AI hiểu rõ cần cải thiện điều gì.

### Hệ quả

AI rất có thể sẽ:

- Sinh lại đúng đoạn code cũ.
- Tiếp tục dùng thuật toán **O(n)**.
- Không tối ưu hiệu năng như mong muốn.

---

# So sánh các phương án

| Phương án | Có áp dụng Iterative Prompting | Nhận xét |
|-----------|-------------------------------|----------|
| **A** | ❌ | Bỏ cuộc, không tận dụng AI. |
| **B** | ❌ | Mở chat mới, mất toàn bộ ngữ cảnh và không chỉ rõ lỗi cần sửa. |
| **C** | ✅ | Giữ nguyên cuộc hội thoại, chỉ rõ điểm chưa tối ưu và yêu cầu AI cải thiện thuật toán. |

---

# Kết luận

## **Đáp án đúng: C**

Phương án **C** thể hiện đúng tư duy của **Iterative Prompting** vì:

1. **Đánh giá (Evaluate):** Xem xét kết quả AI trả về và nhận thấy thuật toán đúng nhưng chưa tối ưu.
2. **Nhận diện lỗi (Identify Issues):** Chỉ rõ vòng lặp duyệt đến `n - 1` khiến độ phức tạp là **O(n)**.
3. **Tinh chỉnh (Refine Prompt):** Yêu cầu AI sửa thuật toán để chỉ duyệt đến `Math.sqrt(n)`, giảm độ phức tạp xuống **O(√n)**.

Nhờ giữ nguyên phiên chat và cung cấp phản hồi cụ thể, AI có thể sử dụng ngữ cảnh trước đó để cải thiện kết quả một cách nhanh chóng và chính xác. Đây chính là quy trình chuẩn của kỹ thuật **Iterative Prompting** trong Prompt Engineering.