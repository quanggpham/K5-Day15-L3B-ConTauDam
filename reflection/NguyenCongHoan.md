# Reflection — Nguyễn Công Hoàn

> Làm ở guide bước 5.3. Mỗi người một file: chép file này thành `reflection/<ten-khong-dau>.md` (viết thường, không dấu). Hạn: **23:59 Thứ Bảy 28/11**. Mỗi câu 3–6 dòng.

1. Vai trò + phần mình làm (trỏ tới file / commit):

   Phụ trách BA và kiểm thử cho LearningPulse. Mình chuyển quyết định của Lab Coach “buổi ôn này nên dành thời gian cho kiến thức nào?” thành câu thử có đáp án, nguồn số liệu và điều kiện đạt.  
   Mình xây dựng bộ 15 câu ở CP2 rồi bổ sung 5 câu cho CP3, trong đó có trường hợp đủ đúng 10 lượt và trường hợp chưa có lượt nào được chấm. [Benchmark](../eval/benchmark.csv) · commit `e49965a`, `07ff83a`  
   Mình viết tiêu chí để hai người có thể chấm cùng một câu, kể cả khi hệ thống tính đúng tỷ lệ nhưng lại khuyên Coach chọn sai nội dung ôn. [Metric spec](../eval/metric_spec.yaml) · commit `a8b2cac`

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):

   Claude Code hỗ trợ viết script đếm lượt trả lời. Mình chạy lại và đối chiếu với Data Card để kiểm tra cả tử số lẫn mẫu số: 424 lượt sai trên 2.478 lượt lần đầu được chấm. [Script đếm](../evidence/count.py)  
   Khi mình dùng Codex soạn Data Card, bản đầu đã đổi bố cục nên khó đối chiếu với mẫu nộp của BTC.  
   Mình yêu cầu sửa lại theo từng dataset, đưa nguồn, cách lọc và số dòng về đúng hàng trong bảng. Nhờ vậy, người đọc có thể lần lại vì sao 1.280 lượt chưa chấm được loại khỏi mẫu số. [Data Card](../data/DATA_CARD.md)

3. Một câu thử trượt của nhóm và mình học được gì từ nó:

   Ở B08, cả hai kiến thức của Day07 đều có 3/10 lượt sai. Trong lượt 1, hệ thống tính đúng 30% và nhận ra hai mục đồng hạng, nhưng cuối câu lại khuyên ôn mục xuất hiện trước. [Kết quả lượt 1](../eval/run-1.csv)  
   Thứ tự liệt kê không cho Coach căn cứ để chọn bài. Sang lượt 2, câu này vẫn trượt vì hệ thống còn nói 10 lượt là chưa đạt ngưỡng tối thiểu 10 lượt. [Kết quả lượt 2](../eval/run-2.csv)  
   Từ câu này, khi chấm mình sẽ kiểm cả lời khuyên cuối cùng. Với hai mục đồng hạng, câu trả lời mình mong đợi là giữ nguyên thứ hạng và hỏi Coach có mục tiêu buổi ôn hoặc căn cứ chuyên môn nào để chọn trước.
