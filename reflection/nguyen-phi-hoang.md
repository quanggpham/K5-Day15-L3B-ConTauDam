# Reflection — Nguyễn Phi Hoàng

> Bản nháp có AI hỗ trợ, dựa trên hồ sơ nhóm; Hoàng cần đọc, chỉnh theo trải nghiệm thực tế và xác nhận trước khi nộp.

## 1. Vai trò và phần mình làm

Mình là đội trưởng, phụ trách PO/DevOps theo `TEAMS.md`.
Mình phụ trách prompt và thiết kế lời gọi mô hình trong `codebase/agent.py`, cùng bộ câu thử `eval/benchmark.csv`.
Mình cũng phụ trách phần đối chiếu và chấm kết quả đánh giá; phân công được ghi tại `docs/ai-usage.md`.

## 2. AI hỗ trợ mình thế nào

Mình dùng Claude và Claude Code để hỗ trợ viết prompt, kiểm số và gợi ý một số câu thử.
Claude Code lập bảng gợi ý chấm trong `eval/grading-sheet-run-1.md`; nhóm vẫn duyệt tay kết quả hai lượt.
Một chỗ cần sửa là B05: giá trị 6/10 trong câu thử được đối chiếu lại thành 4/10, theo lịch sử ở `spec.md` §10.

## 3. Một câu thử trượt và điều mình học được

Ở lượt 1, B05 yêu cầu chọn KC có tỷ lệ sai từ 30% và ít nhất 10 lượt hợp lệ.
Model lại chọn `workflow_pattern_selection` với 3/12 (25%), thay vì `multi_agent_token_cost` với 4/10 (40%); xem `eval/run-1.csv` và `eval/report.md`.
Mình rút ra rằng số được nêu đúng chưa đủ: cần kiểm cả cách áp ngưỡng và lựa chọn KC; coach vẫn phải đọc và quyết định cuối cùng.
