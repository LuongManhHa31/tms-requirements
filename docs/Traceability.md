# Traceability Matrix — TMS (ICTU)

Ma trận truy vết hai chiều `NEED → FEAT → UC → SUPL` cho dự án **Hệ thống Quản lý Đào tạo (TMS)**.

| Issue | NEED | FEAT | UC | SUPL | Priority | Milestone | Status (Board) |
|---|---|---|---|---|---|---|---|
| #1 | NEED-01 | — | — | — | P0-Critical | Phase 1 — MVP | In Development |
| #2 | NEED-02 | — | — | — | P1-High | Phase 2 — Enhanced | In Analysis |
| #3 | NEED-01 | FEAT-01 | — | — | P0-Critical | Phase 1 — MVP | Specified |
| #4 | NEED-01 | FEAT-02 | — | — | P1-High | Phase 1 — MVP | In Analysis |
| #5 | NEED-02 | FEAT-03 | — | — | P1-High | Phase 2 — Enhanced | Backlog |
| #6 | NEED-01 | FEAT-01 | UC-DK-01 | — | P0-Critical | Phase 1 — MVP | Specified |
| #7 | NEED-01 | FEAT-01 | UC-DK-02 | — | P1-High | Phase 1 — MVP | In Analysis |
| #8 | NEED-01 | FEAT-01 | UC-DK-03 | — | P2-Medium | Phase 1 — MVP | Done |
| #9 | NEED-01 | FEAT-01, FEAT-02 | — | SUPL-P-01 | P0-Critical | Phase 1 — MVP | Specified |
| #10 | NEED-02 | FEAT-03 | UC-CT-01 | — | P2-Medium | Phase 2 — Enhanced | Backlog (blocked) |

## Quy ước duy trì Traceability
1. Mỗi **NEED** Epic chứa task list liên kết tới các **FEAT** con.
2. Mỗi **FEAT** Epic chứa task list liên kết tới các **UC** con.
3. Mỗi **UC** issue ghi rõ `FEAT ID: FEAT-xx (#số_issue)` trong phần `## FEAT liên quan`.
4. Mỗi **SUPL** issue ghi rõ các `FEAT` liên quan và nhãn `FURPS-*` tương ứng.
5. GitHub Actions workflow `.github/workflows/check-traceability.yml` chạy định kỳ vào 9h sáng thứ Hai hàng tuần (hoặc chạy thủ công qua `workflow_dispatch`) để phát hiện UC bị mồ côi (không liên kết FEAT) và issue chưa gắn label.
