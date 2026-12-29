# BA Skills cho Claude Code

Bộ 8 skill tiếng Việt giúp BA, PM và PO đi từ ý tưởng đến tài liệu yêu cầu, test case và code ngay trong Claude Code.

## Cài đặt

Chạy trong Claude Code:

```text
/plugin marketplace add ngothanhtung/ba-skills
/plugin install ba-skills@ngothanhtung
```

## Các skill

| Skill                                      | Dùng để                                                               |
| ------------------------------------------ | --------------------------------------------------------------------- |
| `ba-pd-writer`                             | Khám phá và đánh giá ý tưởng, chuẩn bị 6 đầu vào cho PRD              |
| `ba-prd-writer`                            | Viết hoặc bổ sung PRD, gồm cả User Story và AC                        |
| `ba-user-story-acceptance-criteria-writer` | Viết User Story và AC khi không có PRD; bổ sung, chia nhỏ, rà soát    |
| `ba-use-case-writer`                       | Viết đặc tả Use Case theo template 13 trường                           |
| `ba-srs-writer`                            | Viết hoặc rà soát SRS                                                 |
| `ba-test-case-writer`                      | Test case cho tester chạy tay và AI viết kịch bản tự động              |
| `ba-rdbms-integrity-reviewer`              | Rà soát thiết kế CSDL quan hệ và tính toàn vẹn dữ liệu                |
| `ba-feature-delivery`                      | Đưa tính năng từ tài liệu đến code, đối chiếu code với tài liệu         |

## Cách dùng

Mô tả việc cần làm, Claude sẽ tự chọn skill phù hợp:

```text
Viết PRD cho tính năng đặt lịch khám online
```

Hoặc gọi trực tiếp:

```text
/ba-skills:ba-prd-writer tính năng đặt lịch khám online
```

Tài liệu mặc định được viết gọn. Cần bản dài hơn thì ghi rõ "bản chi tiết" trong yêu cầu.

## Trình tự: tài liệu → code → test

```text
Tính năng lớn: Ý tưởng → PRD (gồm User Story + AC) → Use Case / SRS → Test Case → Code + test tự động → Đối chiếu → Test tay
Tính năng nhỏ: User Story + AC → Code + test tự động → Đối chiếu
```

Ví dụ dưới đây làm tính năng huỷ lịch khám, mọi tài liệu nằm trong `docs/features/huy-lich/`. Ghi rõ nơi lưu trong yêu cầu để bước sau đọc được kết quả của bước trước.

### Chọn các bước cần làm

Không cần đi đủ các bước. Bắt đầu từ tài liệu đang có và chọn theo loại tính năng:

- **Đơn giản** (hiển thị, sửa nội dung, form nhỏ): bước 3 → 7 → 8.
- **Nhiều nhánh hoặc nhiều vai trò:** thêm bước 4 và 6.
- **Có tiền, đặt chỗ, tồn kho, phân quyền, dữ liệu cá nhân hoặc tích hợp:** thêm bước 5 và 6.
- **Sản phẩm hoặc tính năng lớn, còn mới:** bắt đầu từ bước 1.

### Giai đoạn 1: Làm tài liệu

**Bước 1. Làm rõ ý tưởng**, khi chưa chắc có nên làm:

```text
/ba-skills:ba-pd-writer ý tưởng cho bệnh nhân tự huỷ lịch khám, lưu vào docs/features/huy-lich/discovery.md
```

**Bước 2. Viết PRD**, chốt mục tiêu và phạm vi:

```text
/ba-skills:ba-prd-writer viết PRD từ docs/features/huy-lich/discovery.md, lưu vào prd.md cùng thư mục
```

**Bước 3. User Story và AC**, chốt thế nào là làm đúng.

*Đã có PRD:* PRD ở bước 2 đã gồm User Story, và AC cho đợt phát hành đầu, nên thường bỏ qua bước này. Chỉ gọi skill khi cần viết AC cho đợt sau, chia nhỏ story hoặc rà soát, và cập nhật ngay trong PRD:

```text
/ba-skills:ba-user-story-acceptance-criteria-writer viết AC cho các story đợt 2, cập nhật ngay trong docs/features/huy-lich/prd.md
```

*Không có PRD* (tính năng nhỏ): viết thẳng từ mô tả:

```text
/ba-skills:ba-user-story-acceptance-criteria-writer bệnh nhân tự huỷ lịch khám trước 24 giờ, lưu vào docs/features/huy-lich/user-story.md
```

Mỗi AC chỉ nằm ở một tệp. Để hai bản thì khi sửa dễ lệch nhau, và AI không biết theo bản nào.

**Bước 4. Viết Use Case**, khi có nhiều nhánh hoặc nhiều vai trò:

```text
/ba-skills:ba-use-case-writer viết Use Case huỷ lịch từ tài liệu trong docs/features/huy-lich, lưu vào use-case.md
```

**Bước 5. Viết SRS**, khi cần quy tắc chính xác cho lập trình:

```text
/ba-skills:ba-srs-writer viết SRS từ tài liệu trong docs/features/huy-lich, lưu vào srs.md
```

Nếu có thêm hoặc đổi bảng dữ liệu, rà soát thiết kế trước khi code (thay đường dẫn bằng tệp schema của bạn):

```text
/ba-skills:ba-rdbms-integrity-reviewer rà soát prisma/schema.prisma theo docs/features/huy-lich/srs.md
```

**Bước 6. Viết Test Case trước khi code**, để cả AI và tester dùng chung một thước đo:

```text
/ba-skills:ba-test-case-writer viết từ tài liệu trong docs/features/huy-lich, lưu vào test-cases.md
```

> **Trước khi code:** đọc lại tài liệu và trả lời các câu hỏi còn mở, nhất là câu về tiền, quyền và dữ liệu lưu. Ghi câu trả lời vào tài liệu, không chỉ trả lời trong chat.

### Giai đoạn 2: Code và test tự động

**Bước 7. Làm tính năng:**

```text
/ba-skills:ba-feature-delivery làm tính năng trong docs/features/huy-lich
```

Skill chia tính năng thành từng phần nhỏ, viết test trước rồi mới code. Phần nào còn câu hỏi quan trọng chưa chốt thì skill hỏi lại, không tự đoán.

Nên gọi thẳng tên skill này. Với yêu cầu ngắn, Claude có thể tự code mà không mở skill.

### Giai đoạn 3: Kiểm tra

**Bước 8. Đối chiếu code với tài liệu**, nên chạy trong phiên làm việc mới để có góc nhìn độc lập:

```text
/ba-skills:ba-feature-delivery đối chiếu code với docs/features/huy-lich
```

Mỗi yêu cầu nhận một kết quả: Đạt, Lệch, Chưa làm hoặc Chưa kiểm chứng. Bước này chỉ báo cáo, không sửa code.

**Bước 9. Test tay:** tester chạy `test-cases.md` trên bản chạy thử. Lỗi do code thì sửa code; lỗi do tài liệu thiếu hoặc sai thì sửa tài liệu trước.

### Khi yêu cầu thay đổi

Sửa theo thứ tự tài liệu → test → code:

```text
/ba-skills:ba-feature-delivery yêu cầu đổi: được huỷ trước 12 giờ thay vì 24 giờ, cập nhật docs/features/huy-lich, test và code
```

## Cập nhật

```text
/plugin marketplace update ngothanhtung
/plugin update ba-skills@ngothanhtung
```

## Giấy phép

[MIT](LICENSE).
