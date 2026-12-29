# BA Skills cho Claude Code

Bộ 8 skill tiếng Việt giúp BA, PM và PO đi từ ý tưởng đến tài liệu yêu cầu và test case ngay trong Claude Code.

## Cài đặt

Chạy trong Claude Code:

```text
/plugin marketplace add ngothanhtung/ba-skills
/plugin install ba-skills@ngothanhtung
```

## Các skill

| Skill | Dùng để |
| --- | --- |
| `cc-pd-writer` | Khám phá và đánh giá ý tưởng, chuẩn bị 6 đầu vào cho PRD |
| `cc-prd-writer` | Viết hoặc bổ sung PRD |
| `cc-user-story-acceptance-criteria-writer` | Viết, rà soát, chia nhỏ User Story và Acceptance Criteria |
| `cc-use-case-writer` | Viết đặc tả Use Case theo template 13 trường (kết quả bằng tiếng Anh) |
| `cc-srs-writer` | Viết hoặc rà soát SRS |
| `cc-test-case-writer` | Sinh test case chức năng và ma trận bao phủ |
| `cc-landing-page-generator` | Tạo landing page từ mô tả sản phẩm |
| `rdbms-integrity-reviewer` | Rà soát thiết kế CSDL quan hệ và tính toàn vẹn dữ liệu |

## Cách dùng

Mô tả việc cần làm, Claude sẽ tự chọn skill phù hợp:

```text
Viết PRD cho tính năng đặt lịch khám online
```

Hoặc gọi trực tiếp:

```text
/ba-skills:cc-prd-writer tính năng đặt lịch khám online
```

Quy trình gợi ý:

```text
Discovery → PRD → User Story + AC → Use Case / SRS → Test Case
```

Không bắt buộc đi đủ các bước. Bạn có thể bắt đầu từ tài liệu đang có.

## Giấy phép

[MIT](LICENSE). Tài liệu của bên thứ ba: xem [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
