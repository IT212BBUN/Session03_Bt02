# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

**Họ và tên:** Trần Võ Hữu Tài
**Mã sinh viên:** N24DTCN074

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai là một Giảng viên Java giàu kinh nghiệm chuyên giảng dạy trực quan. Dựa trên tài liệu dưới đây, hãy giúp tôi hệ thống hóa lại kiến thức về Garbage Collection (GC) để dễ dàng ghi nhớ. 

Yêu cầu định dạng đầu ra:
1. Lập một Bảng so sánh phân biệt rõ 2 vùng bộ nhớ: Young Generation và Old Generation theo 4 tiêu chí cụ thể:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC
2. Vẽ một sơ đồ ASCII đơn giản trực quan hóa vòng đời và đường đi của một đối tượng từ khi được khởi tạo bằng từ khóa `new` cho tới khi được thăng cấp (promoted) lên vùng Old Generation.

Tài liệu đầu vào:
[Dán đoạn văn bản mẫu vào đây]
```

## 2. Phản hồi từ AI (Kết quả chạy thử)

```text
Chào em, để giúp em dễ hình dung và ghi nhớ sâu cơ chế dọn rác (Garbage Collection) trong Java, thầy đã hệ thống hóa kiến thức thành bảng so sánh và sơ đồ trực quan dưới đây:

### 1. Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Eden Space, Survivor 0 (S0), Survivor 1 (S1) | Không phân chia vùng con |
| **Loại đối tượng lưu trữ** | Các đối tượng mới được tạo (`new`) | Các đối tượng sống lâu (vượt qua nhiều đợt Minor GC) |
| **Điều kiện kích hoạt GC** | Khi không gian vùng Eden Space bị đầy | Khi không gian vùng Old Generation bị đầy |
| **Tốc độ thực thi GC** | Nhanh (**Minor GC**), ít ảnh hưởng hiệu năng | Rất chậm (**Major/Full GC**), có thể gây "Stop-the-world" |

### 2. Sơ đồ ASCII vòng đời của một Đối tượng trong Heap

```ascii
[Khởi tạo Đối tượng bằng 'new'] 
             |
             v
+------------------------+      Minor GC       +------------------------+ 
|                        |   (Eden đầy) ->     |                        | 
|       Eden Space       | ------------------> |    Survivor (S0/S1)    | 
|                        |    (Sống sót)       |                        | 
+------------------------+                     +------------------------+ 
                                                           |
                                                           | Đạt ngưỡng tuổi 
                                                           | (Sau nhiều Minor GC)
                                                           v
                                               +------------------------+ 
                                               |                        | 
                                               |     Old Generation     | 
                                               |      (Thăng cấp)       | 
                                               +------------------------+ 
                                                           |
                                                           v
                                                  Major GC (Full GC)
                                                  (Khi Old Gen đầy)
```
```
