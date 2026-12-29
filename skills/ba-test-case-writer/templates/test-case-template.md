# Biểu mẫu Test Case

> **Cách dùng:** chép phần dưới đường kẻ, thay `[...]`, bỏ mục không có nội dung và mọi lời hướng dẫn. Điều chưa biết ghi `[CHƯA XÁC ĐỊNH: ...]` tại chỗ và đưa vào Risk & Gap.

---

# Test Case: [Tên tính năng]

- **Phiên bản:** [x.y], [ngày] | **Người viết:** [Tên]
- **Nguồn:** [PRD / US / AC / UC / SRS, phiên bản]
- **Trong phạm vi:** [...]
- **Ngoài phạm vi:** [...]
- **Vai trò:** [...] | **Môi trường:** [...] | **Phụ thuộc:** [...]

## 1. Dữ liệu test

Chỉ gồm dữ liệu dùng từ hai test case trở lên.

| Mã | Dữ liệu | Cách chuẩn bị |
| --- | --- | --- |
| TD-01 | [Giá trị cụ thể] | [Qua giao diện / nạp thẳng] |

## 2. Test case

Nhóm theo luồng hoặc User Story, mức P0 trước.

### TC-001: [Một hành vi được kiểm chứng]

`[AC-01]` · `[P0]` · `[Functional]`

- **Chuẩn bị:** [Trạng thái ban đầu, dữ liệu, TD-01]
- **Bước:**
  1. [Hành động]
  2. [Hành động] → [kết quả riêng của bước, nếu có]
- **Kết quả mong đợi:**
  - [Điều phải thay đổi, quan sát ở đâu]
  - [Điều phải giữ nguyên]

## 3. Độ bao phủ

| Nguồn | Kịch bản | Test case | Tình trạng |
| --- | --- | --- | --- |
| AC-01 | [Mô tả ngắn] | TC-001 | [Đủ / Một phần / Chưa] |

## 4. Risk & Gap

- **[Điều còn thiếu]:** ảnh hưởng [TC nào]; cần [ai] xác nhận [điều gì]
