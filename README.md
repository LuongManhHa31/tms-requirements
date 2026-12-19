# TMS - Hệ thống Quản lý Đào tạo (ICTU)

> Repository quản lý yêu cầu (Requirements Management) cho dự án **Hệ thống Quản lý Đào tạo (TMS) — ICTU**, thực hành theo **Chương 5 (Section 5.3): Quản lý yêu cầu với GitHub Issues & Projects**.

## Thông tin dự án
- **Môn học:** Phân tích và Quản lý Yêu cầu (AMS331)
- **Thời gian:** 12 tháng
- **Team:** 12 người (3 BA, 5 Dev, 2 QA, 1 PO, 1 RE Lead)
- **Mô hình:** Hybrid (upfront planning + Agile/Scrum)

## Cấu trúc quản lý yêu cầu

### Phân cấp yêu cầu
- **NEED** → Epic issue cấp cao + Label `NEED-xx` + Milestone
- **FEAT** → Epic issue dùng template Feature Request + Label `feature`
- **UC** → Issue dùng template User Story + Label `use-case`
- **SUPL** → Issue với Label `non-functional` + Label nhóm `FURPS-*`
- **CR** → Issue dùng template Change Request + Label `change-request`

### Trạng thái yêu cầu
| Cột Projects | Ý nghĩa |
|---|---|
| Backlog | Chưa được ưu tiên cho sprint hiện tại |
| In Analysis | BA đang phân tích |
| Specified | Đã có acceptance criteria (Ready for Dev) |
| In Development | Developer đang code |
| In Review | QA đang test |
| Done | Đã hoàn thành, đã merge |

### Cấu trúc thư mục repository
```text
tms-requirements/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── feature-request.md
│   │   ├── user-story.md
│   │   ├── bug-report.md
│   │   ├── change-request.md
│   │   └── config.yml
│   └── workflows/
│       ├── label-issue.yml
│       ├── auto-close-issue.yml
│       └── check-traceability.yml
├── docs/
│   ├── Traceability.md
│   └── TU-KIEM-TRA-5.3.md
└── README.md
```

### Traceability
- Mỗi NEED Epic chứa task list liên kết đến các FEAT con.
- Mỗi FEAT Epic chứa task list liên kết đến các UC con.
- Mỗi UC issue ghi rõ `FEAT ID: FEAT-xx (#số_issue)` và liên kết ngược về FEAT cha.
- Mỗi SUPL issue ghi rõ các FEAT/UC liên quan.
- Mỗi Pull Request (PR) phải mention ít nhất 1 issue (ví dụ: `Closes #6`).

### Liên kết nhanh
- [Kanban Board — TMS Requirement Tracker](https://github.com/LuongManhHa31/tms-requirements/projects)
- [Issue Templates](https://github.com/LuongManhHa31/tms-requirements/issues/new/choose)
- [Traceability Matrix](https://github.com/LuongManhHa31/tms-requirements/blob/main/docs/Traceability.md)
- [Wiki Traceability](https://github.com/LuongManhHa31/tms-requirements/wiki/Traceability)
- [Trả lời Tự kiểm tra 5.3](https://github.com/LuongManhHa31/tms-requirements/blob/main/docs/TU-KIEM-TRA-5.3.md)
