# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## 1. Nội dung Prompt sau khi tối ưu

**Prompt tối ưu:**

> Hãy đóng vai là một **Giảng viên Java giàu kinh nghiệm**, có phong cách giảng dạy trực quan, dễ hiểu và phù hợp với người mới học lập trình.
>
> Dựa trên đoạn tài liệu về **Java Garbage Collection (GC)** dưới đây, hãy thực hiện các yêu cầu sau:
>
> 1. Tóm tắt nội dung thành **bảng so sánh** giữa **Young Generation** và **Old Generation**.
> 2. Bảng phải có đầy đủ các tiêu chí:
     >    - Các vùng con bên trong
>    - Loại đối tượng lưu trữ
>    - Điều kiện kích hoạt Garbage Collection (GC)
>    - Tốc độ thực thi của GC
> 3. Sau bảng, hãy tạo một **sơ đồ ASCII** đơn giản mô tả đường đi của một đối tượng kể từ khi được tạo bằng từ khóa `new`, đi qua **Eden Space**, **Survivor**, rồi được **Promote sang Old Generation**.
> 4. Giải thích ngắn gọn từng bước trong sơ đồ để người mới học dễ hiểu.
>
> **Yêu cầu định dạng đầu ra:**
>
> - Sử dụng Markdown.
> - Có tiêu đề rõ ràng.
> - Trình bày bảng dễ đọc.
> - Sơ đồ ASCII căn chỉnh đẹp.
> - Không thêm kiến thức ngoài tài liệu đã cung cấp.

---

# 2. Phản hồi từ AI sau khi chạy Prompt tối ưu

````markdown
# Tóm tắt Java Garbage Collection (GC)

## Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|----------|------------------|----------------|
| **Các vùng con bên trong** | Eden Space, Survivor S0, Survivor S1 | Không chia nhỏ trong tài liệu |
| **Loại đối tượng lưu trữ** | Đối tượng mới tạo và đối tượng có thời gian sống ngắn | Đối tượng tồn tại lâu sau nhiều lần GC |
| **Điều kiện kích hoạt GC** | Eden Space đầy → Minor GC | Old Generation đầy → Major GC hoặc Full GC |
| **Tốc độ thực thi của GC** | Nhanh, xử lý vùng nhớ nhỏ | Chậm hơn nhiều vì quét toàn bộ Heap và có thể Stop-the-world |

---

## Sơ đồ ASCII quá trình di chuyển của đối tượng

```text
        new
         │
         ▼
+----------------+
|   Eden Space   |
+----------------+
         │
   Eden đầy
   Minor GC
         │
         ▼
+----------------+
| Survivor (S0)  |
+----------------+
         │
   Sống sót
         │
         ▼
+----------------+
| Survivor (S1)  |
+----------------+
         │
 Nhiều lần sống sót
 (Đủ tuổi)
         │
         ▼
+----------------+
| Old Generation |
+----------------+
         │
 Old đầy
 Major/Full GC
```

### Giải thích

- Đối tượng mới được tạo bằng từ khóa `new` sẽ nằm trong **Eden Space**.
- Khi **Eden Space đầy**, hệ thống kích hoạt **Minor GC**.
- Các đối tượng còn sống sẽ được chuyển sang vùng **Survivor**.
- Sau nhiều lần sống sót qua các đợt Minor GC, đối tượng sẽ được **Promote** sang **Old Generation**.
- Khi **Old Generation đầy**, hệ thống sẽ thực hiện **Major GC hoặc Full GC**, quá trình này chậm hơn và có thể làm dừng toàn bộ ứng dụng (**Stop-the-world**).