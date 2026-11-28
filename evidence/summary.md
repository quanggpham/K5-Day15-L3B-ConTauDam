# Tổng hợp bằng chứng pain

> Điền ở guide bước 1.2, xong trước **CP3 10:00 Thứ Bảy 28/11**. Chấm ở rubric R1.
> Ba nguồn ngang nhau — tối thiểu **≥1 nguồn đạt ngưỡng**. Mạnh nhất: đào data ra insight → hỏi người dùng để kiểm lại (hoặc ngược lại).

## 1. Nguồn đã dùng

| Nguồn | Đạt ngưỡng? | File |
|---|---|---|
| Đào data (x/N, %, cách đếm chạy lại được, ≥5 ví dụ) | ☒ | `evidence/data-mining.md` |
| Phỏng vấn (≥3 người ngoài nhóm, đúng người dùng) | ☒ — 3 Lab Coach chọn ngẫu nhiên, ngoài nhóm, khoảng 20:00 27/11 (sau số liệu đầu tiên 19:28) | `evidence/interviews/P1.md`, `P2.md`, `P3.md` |
| Khảo sát (≥20 người ngoài nhóm, đúng người dùng) | ☐ | `evidence/survey/` |

## 2. Số chính

- Đào data: 424/2.478 lượt lần đầu sai (17,11%); 90/160 KC đủ mẫu ≥ 10 lượt chấm (56,25%) · cách đếm: `evidence/count.py`
- Phỏng vấn: 3/3 Lab Coach từng chuẩn bị ôn một phần rồi lên lớp thấy học viên vướng chỗ khác; 2/3 gặp pain ở bước tổng hợp, 1/3 một phần. Thời gian chuẩn bị 15–40 phút/lần, 8–18 lần/tháng.
- Nguồn đạt ngưỡng dùng trong bản nộp này: đào data và phỏng vấn (bảng §1).

Phỏng vấn nhiều vai thì đếm theo từng vai, không cộng chung.

| | Vai | Gặp pain? | Số lần / 1 tháng qua | Lần gần nhất mất | Đang xoay xở bằng |
|---|---|---|---|---|---|
| P1 | Lab Coach (nền kỹ thuật) | Có — tốn thời gian đọc câu hỏi Discord rải rác, tách "không hiểu kiến thức" với "lỗi kỹ thuật" | 12–15 | 25–30 phút | Discord, LMS, GitHub, đôi khi AI; làm tay vì dữ liệu nằm nhiều chỗ |
| P2 | Lab Coach (lớp nền không đồng đều) | Có — khó tách vấn đề nhiều học viên cùng gặp với vấn đề cá nhân | 15–18 | 30–40 phút | Discord, ghi chú cá nhân, hỏi coach khác, LMS; lịch dày nên chưa thử công cụ mới |
| P3 | Lab Coach (xử lý ngay trong Lab) | Một phần — có ôn lệch, nhưng vướng ở môi trường/API key/dependency, không phải kiến thức | 8–10 | 15–20 phút | GitHub, Discord, tài liệu Lab, Claude Code; thấy cách hiện tại ổn |

Cả 3 cùng một vai (Lab Coach) nên đếm chung được.

## 3. ≥5 trích dẫn hoặc ví dụ nguyên văn (có nguồn, bỏ tên)

Năm ví dụ dưới đây là số đếm từ data, chép nguyên văn từ `evidence/data-mining.md` §4 (lượt trả lời lần đầu đã chấm, đếm bằng `evidence/count.py`):

1. Day05 `ai_product_canvas`: 12/15 sai (80%). — `evidence/data-mining.md` §4, ví dụ 1
2. Day07 `tool_definition_context_cost`: 6/10 sai (60%). — §4, ví dụ 2
3. Day03 `react_reasoning_acting_pattern`: 9/18 sai (50%). — §4, ví dụ 3
4. Day08 `multi_agent_token_cost`: 4/10 sai (40%). — §4, ví dụ 4
5. Day09 `paired_bootstrap_interpretation`: 3/3 sai (100%) nhưng dưới ngưỡng 10 lượt, không kết luận được. — §4, ví dụ 5

Trích nguyên văn từ phỏng vấn (bỏ tên):

6. "Mất thời gian nhất là đọc các câu hỏi rải rác và xác định xem các bạn không hiểu kiến thức hay chỉ đang gặp lỗi kỹ thuật." — P1, Lab Coach
7. "Nhiều bạn chưa phân biệt được system message với user message, nên cứ sửa prompt mà không giải quyết được vấn đề." — P1, Lab Coach
8. "Khó nhất là xác định vấn đề nào nhiều học viên cùng gặp và vấn đề nào chỉ thuộc về một vài cá nhân." — P2, Lab Coach
9. "Chị muốn biết 12 lượt sai đó đến từ 12 người khác nhau hay chỉ từ vài người làm lại nhiều lần." — P2, Lab Coach
10. "Anh không nghĩ cứ nhiều người trả lời sai là cần ôn lại phần đó. Có thể câu hỏi khó, đề bài không rõ hoặc kiến thức đó không quan trọng đối với buổi Lab sắp tới." — P3, Lab Coach

## 4. Các nguồn có khớp nhau không

Thứ tự: đào data trước (19:28 27/11), rồi hỏi Lab Coach để kiểm lại (khoảng 20:00 27/11); câu 8 đưa số thật từ data ("12/15 lượt sai") cho coach phản hồi.

- **Khớp:** data nói lỗ hổng tập trung ở một số KC (sai chung 424/2.478 = 17,11%, nhưng Day05 `ai_product_canvas` 12/15 = 80%). Phỏng vấn xác nhận coach đang chọn nội dung ôn mà không có căn cứ gom sẵn: 3/3 từng ôn lệch trọng tâm, P1 và P2 nói bước tốn thời gian nhất chính là tổng hợp tín hiệu rải rác. P1, P2 sẽ dùng số kiểu "12/15 lượt sai"; P3 "có thể xem nếu nó được tổng hợp sẵn".
- **Bổ sung — điều kiện để coach tin số:** P1 cần xem câu hỏi gốc dẫn tới con số; P2 cần biết số lượt sai đến từ bao nhiêu người khác nhau (số hiện tại đếm theo lượt); P2 cảnh báo quiz đúng chưa chắc là hiểu vì học viên dùng AI.
- **Không khớp:** P3 vướng ở môi trường, API key, dependency — data pre-class không ghi nhận. P3 cho rằng tỷ lệ sai cao có thể do câu hỏi khó hoặc đề không rõ, và chưa chắc dùng dashboard phải vào hằng ngày.

## 5. Kết luận

Giả thuyết ở `evidence/hypothesis.md`: **đúng một phần** — data xác nhận vế "xác định được kiến thức học viên chưa hiểu": tỷ lệ sai theo KC chênh lệch rõ (80% so với mức chung 17,11%) ở 90/160 KC đủ mẫu. Phỏng vấn xác nhận vế "Lab Coach gặp khó khi tổng hợp" với 2/3 coach (25–40 phút/lần, 12–18 lần/tháng), và 3/3 từng ôn lệch trọng tâm. Phần chưa đúng: một coach (P3) thấy cách hiện tại ổn và vướng chủ yếu ở lỗi môi trường chứ không phải kiến thức. Điều vẫn chưa biết: số người sai khác nhau trên mỗi KC (chưa đếm), và coach có thực sự đổi nội dung ôn khi được đưa số kèm câu hỏi gốc không.

## Lịch hẹn (dùng cho CP2 — chỉ ghi vai và giờ, không tên)

| Vai | Giờ hẹn | Đã xong? |
|---|---|---|
| Lab Coach (P1) | khoảng 20:00 27/11, call / nhắn tin | ☒ |
| Lab Coach (P2) | khoảng 20:00 27/11, call / nhắn tin | ☒ |
| Lab Coach (P3) | khoảng 20:00 27/11, call / nhắn tin | ☒ |
