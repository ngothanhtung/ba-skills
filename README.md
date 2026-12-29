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
| `ba-prd-writer`                            | Viết hoặc bổ sung PRD                                                 |
| `ba-user-story-acceptance-criteria-writer` | Viết, rà soát, chia nhỏ User Story và Acceptance Criteria             |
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

Quy trình gợi ý:

```text
Discovery → PRD → User Story + AC → Use Case / SRS → Test Case → Code + đối chiếu
```

Không bắt buộc đi đủ các bước. Bạn có thể bắt đầu từ tài liệu đang có.

## Cập nhật

```text
/plugin marketplace update ngothanhtung
/plugin update ba-skills@ngothanhtung
```

## Từ tài liệu đến code

Gọi thẳng tên skill để chắc chắn quy trình được dùng, vì với yêu cầu nhỏ Claude có thể tự làm mà không mở skill:

```text
/ba-skills:ba-feature-delivery làm tính năng trong docs/features/huy-lich
/ba-skills:ba-feature-delivery đối chiếu code với docs/features/huy-lich
```

## Giấy phép

[MIT](LICENSE).
