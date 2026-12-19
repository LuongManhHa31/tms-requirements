# Trả lời câu hỏi Tự kiểm tra — Section 5.3

## Câu 1: Đọc Kanban board của dự án
*(Cập nhật số liệu thực tế sau khi chụp màn hình Kanban board `TMS — Requirement Tracker`)*
- **(a) Số issue trong mỗi cột (thiết kế chuẩn 10 issue mẫu):**
  - `Backlog`: 2 (`#5` FEAT-03, `#10` UC-CT-01)
  - `In Analysis`: 3 (`#2` NEED-02, `#4` FEAT-02, `#7` UC-DK-02)
  - `Specified`: 3 (`#3` FEAT-01, `#6` UC-DK-01, `#9` SUPL-P-01)
  - `In Development`: 1 (`#1` NEED-01)
  - `In Review`: 0
  - `Done`: 1 (`#8` UC-DK-03 — closed)
- **(b) Issue đang bị blocked:** `#10` (`[UC] UC-CT-01: Tra cứu chương trình đào tạo`) gắn label `blocked` (chờ đặc tả dữ liệu chuẩn chương trình đào tạo từ Phòng Đào tạo / FEAT-03).
- **(c) Cách biết issue nào đã sẵn sàng cho developer:** Lọc theo cột `Specified` trên Kanban board **hoặc** lọc Issues theo label `ready-for-dev`, đồng thời đảm bảo issue đã có đầy đủ Acceptance Criteria, `FEAT ID`, và không gắn nhãn `blocked`.

## Câu 2: So sánh Issue Template và GitHub Actions
- **Issue Template** giải quyết vấn đề **chuẩn hóa đầu vào** (phòng ngừa): bắt buộc/hướng dẫn người viết điền đúng cấu trúc (`NEED ID`, `FEAT ID`, `Acceptance Criteria`, `Main Flow`, `Exception Flows`...) và tự động gợi ý label, title prefix khi tạo issue mới.
- **GitHub Actions** giải quyết vấn đề **kiểm tra, thực thi và tự động hóa sau khi sự kiện xảy ra** (phát hiện & xử lý): tự động gán label cho issue thiếu label, đóng issue khi PR merge, rà soát định kỳ các UC không có liên kết `FEAT ID:` hoặc issue bị thiếu nhãn.
- **Có thể dùng một trong hai không?** Về kỹ thuật thì có, nhưng **không nên** chỉ dùng một:
  - Chỉ có Template: người dùng vẫn có thể xóa bớt mục, bỏ trống `FEAT ID`, hoặc quên gắn nhãn.
  - Chỉ có Actions: issue ban đầu viết lộn xộn, thiếu cấu trúc chuẩn, BA/Dev phải sửa lại nhiều lần gây lãng phí công sức.
  - Kết hợp cả hai (phòng ngừa + kiểm tra tự động) mới duy trì được chất lượng yêu cầu bền vững.

## Câu 3: Phát hiện đồng nghiệp tạo UC mới nhưng quên liên kết FEAT cha và không gán label
Hệ thống kết hợp 3 lớp phòng thủ:
1. **Phòng ngừa ngay từ bước tạo:** Cấu hình `blank_issues_enabled: false` trong `.github/ISSUE_TEMPLATE/config.yml` để buộc chọn template `User Story (UC)`, tự động gán label `use-case`, `needs-analysis` và chèn sẵn mục `## FEAT liên quan`.
2. **Built-in Automation & GitHub Actions:**
   - Workflow `.github/workflows/label-issue.yml` tự động gán nhãn `needs-analysis` cho issue mới mở (trừ bug).
   - Workflow `.github/workflows/check-traceability.yml` chạy hàng tuần (hoặc thủ công) liệt kê cả: (i) UC có nhãn `use-case` nhưng nội dung không khớp `FEAT ID: FEAT-\d+`, và (ii) issue đang mở có `labels` rỗng (`length == 0`).
   - Built-in Automation của Projects tự động đưa issue có label `use-case` vào cột `Backlog`.
3. **Quy trình thủ công (Review / Triage):** Trong buổi Grooming/Triage hàng tuần, BA/RE Lead kiểm tra mục `Backlog`, lọc `no:label`, review các issue mới và yêu cầu tác giả bổ sung liên kết `FEAT` trước khi chuyển sang `In Analysis` hoặc `Specified`.

## Câu 4: GitHub Actions workflow tự động gán `needs-analysis` trừ issue `bug`
Đã cài đặt sẵn trong file [`.github/workflows/label-issue.yml`](../.github/workflows/label-issue.yml):

```yaml
name: Auto-label new issues

on:
  issues:
    types: [opened]

permissions:
  issues: write

jobs:
  auto-label:
    runs-on: ubuntu-latest
    steps:
      - name: Add needs-analysis label unless issue is a bug
        uses: actions/github-script@v7
        with:
          script: |
            const issue = context.payload.issue;
            const labelNames = (issue.labels || []).map(l => l.name.toLowerCase());
            const isBug = labelNames.includes('bug') || (issue.title || '').startsWith('[BUG]');

            if (isBug) {
              console.log(`Issue #${issue.number} là bug — bỏ qua gán nhãn needs-analysis.`);
              return;
            }

            if (labelNames.includes('needs-analysis')) {
              console.log(`Issue #${issue.number} đã có nhãn needs-analysis.`);
              return;
            }

            await github.rest.issues.addLabels({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: issue.number,
              labels: ['needs-analysis']
            });
            console.log(`Đã gán nhãn needs-analysis cho issue #${issue.number}.`);
```

## Câu 5: Đánh giá GitHub Issues & Projects với quy mô 12 người, 80 UC
- **Đáp ứng được không?** **Có, ở mức cơ bản đến khá**, đặc biệt phù hợp vì TMS có 12 người, mô hình Hybrid và chi phí bằng 0. Tuy nhiên khi lên tới 80+ UC và nhiều sprint song song, sẽ xuất hiện các **hạn chế rõ rệt**:
  1. **Thiếu Custom Fields thực thụ ở cấp Issue:** Phải mô phỏng `Priority`, `NEED ID`, `FURPS+`, `Status` bằng rất nhiều labels (dễ loạn hoặc gán thiếu/mâu thuẫn).
  2. **Không có Workflow Validators:** Ai có quyền write cũng kéo thẻ từ `In Analysis` thẳng sang `In Development` dù chưa có Acceptance Criteria hay `FEAT ID`.
  3. **Traceability thủ công / bán tự động:** Task list và cross-reference không xuất tự động thành ma trận truy vết (Impact Analysis khó khi một FEAT thay đổi).
  4. **Báo cáo & Biểu đồ hạn chế:** Không có sẵn Velocity, Cumulative Flow, Created vs Resolved hay báo cáo Filter Subscription như Jira.
- **Cách khắc phục:**
  1. Tận dụng **Custom Fields của GitHub Projects v2** (như `Priority`, `Phase`, `Kano`, `Estimate`) để giảm gánh nặng cho Labels.
  2. Dùng **GitHub Issue Forms (`.yml`)** thay cho Markdown template thuần để bắt buộc điền các trường `FEAT ID`, `Acceptance Criteria` (`validations: required: true`).
  3. Dùng **GitHub Actions** để kiểm tra traceability tự động, tạo comment cảnh báo ngay khi mở/sửa issue thiếu trường và tự động cập nhật file `docs/Traceability.md`.
  4. Dùng **Branch protection + PR review rules** và định nghĩa rõ checklist Definition of Ready (DoR) / Definition of Done (DoD) trong PR template.
  5. Khi số yêu cầu vượt 150–200 UC hoặc cần kiểm toán/báo cáo quản trị sâu hơn, cân nhắc tích hợp thêm Jira/Linear hoặc xuất dữ liệu qua GitHub GraphQL API lên dashboard (Looker Studio / Power BI / Notion).
