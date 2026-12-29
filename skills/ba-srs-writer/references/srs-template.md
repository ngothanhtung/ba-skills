# Biểu mẫu SRS

> **Cách dùng:** chép phần dưới đường kẻ, thay `[...]` bằng thông tin có nguồn, bỏ phần không áp dụng và mọi lời hướng dẫn. Điều chưa biết ghi `[CHƯA XÁC ĐỊNH: CH-01]` và đặt câu hỏi ở mục 7. Mỗi quy tắc viết một nơi, chỗ khác dẫn mã. Điều kiện đạt và trạng thái theo [checklist](../checklists/quality-checklist-srs.md).

---

# SRS: [Tên hệ thống / tính năng]

- **Phiên bản:** [x.y], [ngày] | **Trạng thái:** [Draft / Review / Approved]
- **Nguồn:** [Tài liệu, phiên bản, mục; hoặc mô tả trực tiếp]
- **Phê duyệt:** [Chưa có / người, ngày, phiên bản]

## 1. Phạm vi

[1–2 câu: hệ thống làm gì, cho ai.]

- **Bao gồm:** [...]
- **Không bao gồm:** [...]
- **Thuật ngữ:** [Chỉ từ có thể hiểu khác nhau] là [định nghĩa]

## 2. Yêu cầu chức năng

Quy tắc dùng cho nhiều yêu cầu, nếu có:

- **QT-01:** [Quy tắc]

### SRS-01: [Tên yêu cầu]

[Một câu: hệ thống phải làm gì, quan sát được.]

- **Nguồn:** [FR / US / AC / UC] | **Ưu tiên:** [Theo nguồn]
- **Ai, khi nào:** [Vai trò và quyền; sự kiện kích hoạt; trạng thái trước đó]
- **Kết quả:** [Dữ liệu và trạng thái thay đổi; điều người dùng nhận được]
- **Liên quan:** [Mã giao diện, dữ liệu, NFR]

**Thứ tự kiểm tra** (dừng ở lỗi đầu tiên; khi bị từ chối, dữ liệu giữ nguyên trừ khi ghi khác):

| # | Điều phải đúng | Mã lỗi | Người dùng nhận được |
| --- | --- | --- | --- |
| 1 | [Điều kiện] | [Mã] | [Lý do và bước tiếp theo] |

**Kịch bản:**

| Kịch bản | Điều kiện | Kết quả mong đợi |
| --- | --- | --- |
| [Luồng chính, AC-01] | [...] | [...] |
| [Biên / lỗi / thiếu quyền] | [...] | [...] |

**Yêu cầu gửi lại** (chỉ khi thao tác tạo hoặc đổi dữ liệu; cùng một người bấm hai lần, mất kết nối, tải lại trang):

- **Cùng một yêu cầu là:** [Dấu hiệu nhận biết; khi nào tính là yêu cầu mới; còn nhận ra trong bao lâu; cùng dấu hiệu nhưng khác nội dung thì sao]
- **Lần đầu đã thành công:** [Trả lại kết quả lần đầu; không tạo thêm bản ghi, không lặp thông báo hay thu tiền]
- **Lần đầu đang xử lý:** [Hai yêu cầu đến đúng cùng lúc thì chỉ một được xử lý; kết quả của lần kia khi lần đầu thành công, bị từ chối, gặp lỗi kỹ thuật; hệ thống sập giữa chừng thì thoát khỏi "đang xử lý" bằng cách nào]
- **Lần đầu thất bại:** [Lần sau xử lý lại từ đầu hay trả lại lỗi cũ]
- **Không rõ lần đầu đã ghi chưa:** [Không khẳng định "chưa tạo"; người dùng xem kết quả thật bằng cách nào, kể cả sau khi tải lại trang hoặc đăng nhập lại]
- **So với kiểm tra xung đột:** [Kiểm tra gửi lại trước; nếu xung đột với chính bản ghi của người gửi thì vẫn là gửi lại. Kiểm tra xung đột và ghi dữ liệu là một thao tác không thể chen ngang]

## 3. Dữ liệu

### [Tên đối tượng]

| Mã | Thuộc tính | Kiểu, đơn vị | Bắt buộc | Ràng buộc và ý nghĩa |
| --- | --- | --- | --- | --- |
| [DL-01] | [Tên] | [Kiểu logic] | [Có / Không] | [Miền giá trị, duy nhất, ý nghĩa khi trống] |

- **Trạng thái:** [A → B khi ...; mỗi trạng thái chờ có lối ra]
- **Quyền xem và thời gian lưu giữ:** [Theo nguồn]

## 4. Yêu cầu phi chức năng và ràng buộc

| Mã | Yêu cầu và ngưỡng | Cách kiểm tra | Nguồn |
| --- | --- | --- | --- |
| [NFR-01] | [Hiệu suất / bảo mật / khả dụng: ngưỡng, điều kiện tải] | [Cách đo] | [Nguồn hoặc CH-xx] |
| [RB-01] | [Ràng buộc công nghệ, chuẩn, pháp lý đã xác nhận] | [...] | [...] |

## 5. Giao diện

### GD-01: [Tên thao tác / sự kiện]

[Một câu: bên gửi, bên nhận, mục đích.]

- **Định danh:** [HTTP method + path / tên message / định dạng file / tín hiệu; chỉ loại thực tế]
- **Quyền:** [Điều kiện được gọi]
- **Thành công:** [Kết quả trả về]
- **Lỗi:** [Dẫn mã lỗi ở "Thứ tự kiểm tra" của SRS-xx; chỉ thêm lỗi riêng của giao diện]

| Chiều | Trường | Kiểu, định dạng | Bắt buộc | Ràng buộc |
| --- | --- | --- | --- | --- |
| [Vào / Ra] | [Tên] | [...] | [Có / Không] | [Dẫn DL-xx nếu đã định nghĩa] |

## 6. Truy vết

| Nguồn | Mã trong tài liệu này | Bao phủ | Còn thiếu |
| --- | --- | --- | --- |
| [FR / AC / UC, từng luồng] | [SRS-01, NFR-01] | [Đủ / Một phần / Chưa] | [CH-xx hoặc lý do] |

## 7. Câu hỏi mở

Xếp câu ảnh hưởng lớn nhất trước.

- **CH-01:** [Câu hỏi] | Ảnh hưởng: [mã bị chặn] | Người trả lời: [vai trò]

## 8. Thay đổi (chỉ khi cập nhật bản cũ)

- **[Phiên bản]:** [Mã thêm / sửa / ngừng dùng; tác động lên giao diện, dữ liệu, test; quyết định và người xác nhận]
