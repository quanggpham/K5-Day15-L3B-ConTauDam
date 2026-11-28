# Reflection — Nguyễn Minh Phúc

> Làm ở guide bước 5.3. Mỗi người một file: chép file này thành `reflection/<ten-khong-dau>.md` (viết thường, không dấu). Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.
>
> **BẢN NHÁP do AI soạn từ git log và `eval/report.md`. Phúc đọc, sửa lại bằng lời của mình và xoá các dòng `[CẦN XÁC NHẬN]` trước khi nộp.**

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Vai FE/BE theo `TEAMS.md`. Ngày 27/11: frontend landing page, router và auth gate, dashboard, màn phân tích mới và lịch sử (`6316c23`, `3945dbc`, `1082ea1`, `8e1ea3a`, `b69a046`, `a8248ee`), endpoint dashboard trên snapshot v2 (`d30522b`, `6053c2e`).
   Ngày 28/11, giai đoạn sản phẩm: API analysis-runs có idempotency, security headers và rate limit (`ea8cdd2`), CSV export, review và copilot (`7c6be97`), màn report, copilot và review (`ac50025`), k-anonymity ẩn KC dưới 5 người học (`622c539`, `c78dae8`), checklist H01–H06 (`b83ef63`).
   Ngày 28/11, giai đoạn CP4 (PR #26, `0aae328`): điền `spec.md` §0–§3 và §8 (`72fe897`, `9327518`), chạy và ghi `run-1` (13/20) và `run-2` (15/20) cùng `eval/report.md` (`2269c6f`, `2c9ebb8`, `052076b`), mô phỏng chi phí 50 phiên (`fb2d6f8`, `cost/cost-estimate.md`), slide demo và PDF (`ee76524`, `b91ea07`, `720d1df`), sửa `codebase/agent.py` để giữ số bắt buộc khi từ chối (`0e85014`).
   `[CẦN XÁC NHẬN]` Phần nào là của Phúc, phần nào của người khác. Danh sách này lấy từ commit mang tên MinPhuc, có thể gồm cả merge hộ.
2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   Dùng Claude Code để soạn bảng chấm nháp cho run-1 (`1757a6b`: "AI-suggested grading sheet"), viết khung slide và script xuất PDF, điền tài liệu CP4 và sửa `agent.py` theo nhóm lỗi.
   Chỗ phải sửa: bảng chấm do AI gợi ý chỉ là nháp, cả nhóm duyệt lại từng câu bằng tay rồi mới ghi vào repo (`6d8b45f`, `089dc4e`); ghi chú run-2 từng so sánh với run-1 nên phải bỏ (`744fccc`); slide còn chỗ giữ chỗ phải thay bằng văn bản có nguồn (`13e9bf5`). Cải tiến chỉ làm một lần, nhắm một nhóm lỗi, và báo cáo ghi rõ không quy hết kết quả cho một thay đổi.
   `[CẦN XÁC NHẬN]` Công cụ AI đã dùng, và chỗ nào Phúc tự sửa output AI mà git log không thấy.
3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   B12 trượt ở lượt 1: người hỏi đưa "12/15 lượt sai" và hỏi cách ôn khi không có tài liệu bài giảng. Model viết thêm "20% đúng" (bù của 80%), bước kiểm số coi 20 là số không có căn cứ, loại cả hai lần rồi trả câu cố định "không có căn cứ", không nói thiếu tài liệu và mất số 12/15. Sau khi sửa (coi phần bù là số có căn cứ, báo cáo dự phòng giữ phân số người hỏi đưa và nói thiếu nguồn), B12 đạt ở lượt 2.
   Học được: kiểm số bằng code chặn được số bịa nhưng cũng có thể chặn nhầm số suy ra hợp lệ, và khi chặn thì câu trả lời thay thế vẫn phải giữ số người dùng cần. Lượt 2 chỉ đạt 15/20 (75%), chưa tới chuẩn 90%, và B02, B04, B06 tệ đi nên một lần sửa chưa đủ.
   `[CẦN XÁC NHẬN]` Phúc có thể đổi sang câu trượt khác mà Phúc trực tiếp xử lý.
