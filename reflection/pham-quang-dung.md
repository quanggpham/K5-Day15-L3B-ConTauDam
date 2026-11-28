# Reflection — Phạm Quang Dũng

> Làm ở guide bước 5.3. Mỗi người một file: chép file này thành `reflection/<ten-khong-dau>.md` (viết thường, không dấu). Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Vai FE/BE theo `TEAMS.md`. Ngày 27/11: khởi tạo repo và khung thư mục frontend/backend (`cef1060`, `dab45db`), vẽ sơ đồ kiến trúc AI (`4a57f14`: `docs/architecture.md`, `docs/ai-flow.png`), viết tài liệu thiết kế gộp (`b521ffc`), điền data card cho dữ liệu pre-class và bằng chứng đầu tiên ở canvas (`6ac76c1`, `c243e94`), script kiểm migration B1 và đề xuất hiệu chuẩn JEV B7 (`4404feb`).
   Ngày 28/11: nối CLI với model: `answer()` tìm mọi bài được nhắc trong câu, gọi Liquid với số liệu tổng hợp và kiểm từng con số bằng code (`71783a0`, `f918eda`, `c158454`, `5dd06fc`); sửa lỗi gõ B05 6/10 → 4/10 sau khi đếm lại (`a5e2856`); script đếm lại bằng chứng `evidence/count.py` (`aa1b015`); điền `spec.md` §4–§6, nháp §9, changelog §10 (`2109e1a`, `bf12ef2`, `b76d5e0`); slide demo `demo-slides.pdf` (`1877bd7`, `b3e6828`).
2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   Dùng Claude Code để viết phần lớn code CLI, test và tài liệu theo kế hoạch , và để kiểm thử tay web production theo checklist H01–H06.
   Chỗ phải sửa: chính kế hoạch do AI soạn có test sai cú pháp (`not` thiếu `in`) và số kỳ vọng sai (chênh 4/15 − 1/10 là 16,67 điểm %, không phải 20); cách gom căn cứ ban đầu sẽ làm hỏng B06, B10, B16; bản nháp `docs/ai-usage.md` ghi một công cụ không có nguồn trong repo nên phải bỏ. Lỗi B05 chỉ lộ ra khi đếm lại trên DuckDB, không phải khi đọc output AI.
3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   B10 trượt ở lượt 1 (`run-1@20261128-130814`): model trả "không có giá trị chat_lines cho Day01" vì công cụ `dataset_extra` trả `{}`. Nguyên nhân nằm trong phần mình làm: số đếm chat được ghi vào `data/extra_counts.json`, file này bị ignore và chỉ được tạo khi chạy lại lệnh export, nên máy chạy eval không có nó. Trên máy mình test qua vì file có sẵn.
   Học được: phần nào bản chạy thử cần để trả lời đúng thì phải được kiểm ngay trong lệnh chạy (báo lỗi rõ khi thiếu file), không được âm thầm trả rỗng; và "test qua trên máy mình" chưa đủ, phải chạy lại từ một bản clone sạch. Lượt 2 có 376 nhưng B10 vẫn trượt vì model suy ra KC hiểu sai từ số lượt chat, cho thấy kiểm số bằng code chặn được số bịa nhưng không chặn được kết luận sai.
