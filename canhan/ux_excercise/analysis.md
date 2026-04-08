# UX exercise — MoMo Moni AI

## Sản phẩm: MoMo — Moni AI Assistant (phân loại giao dịch)

---

## 4 paths

### 1. AI đúng (confidence cao)
- User thanh toán 50k tại Circle K → Moni tag "Ăn uống"
- AI tự tin cao → hiển thị 1 nhãn duy nhất
- User thấy đúng, không cần thao tác thêm
- UI: hiển thị category + icon, không hỏi confirm

---

### 2. AI không chắc (confidence thấp)
- User chuyển khoản 200k với nội dung mơ hồ (vd: “đi ăn đê”)
- AI không chắc → trả 2–3 gợi ý:
  - Ăn uống (55%)
  - Giải trí (25%)
  - Khác (20%)
- User chọn nhanh category phù hợp
- UI: hiển thị multiple options + % confidence

---

### 3. AI sai
- User mua sách trên Shopee → Moni tag "Mua sắm" thay vì "Học tập"
- User phát hiện khi xem giao dịch
- User sửa lại category trực tiếp trên transaction
- Vấn đề: không rõ AI có học từ correction này không, thiếu feedback rõ ràng

---

### 4. User mất niềm tin
- AI sai nhiều lần hoặc không chắc nhưng vẫn đoán
- User phải sửa nhiều → tăng ma sát
- User không còn tin vào auto-tag và chuyển sang quản lý thủ công
- Vấn đề: thiếu transparency và feedback loop rõ ràng

---

## Marketing vs thực tế

- Marketing: “Moni là trợ lý AI thông minh giúp quản lý chi tiêu tự động”
- Thực tế:
  - Dữ liệu giao dịch thường mơ hồ
  - AI không luôn chắc chắn khi phân loại
- Gap lớn nhất:
  - Marketing thể hiện AI như luôn đúng
  - Nhưng thực tế AI cần user hỗ trợ trong nhiều trường hợp

---

## Sketch

### As-is
- Giao dịch → AI auto-tag → hiển thị 1 kết quả  
- Nếu sai → user phải tự sửa  
- Không biết AI có học hay không  

---

### To-be
- Giao dịch → AI phân loại + tính confidence  

- Nếu confidence cao:
  → hiển thị 1 nhãn  

- Nếu confidence thấp:
  → hiển thị 2–3 gợi ý + %  
  → user chọn nhanh  

- Nếu user sửa:
  → hệ thống ghi nhận  
  → hiển thị feedback: “Đã học từ lựa chọn của bạn”