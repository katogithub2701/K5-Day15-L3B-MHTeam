# Reflection — Nguyễn Quốc Toàn

> Thành viên MHTeam · L3B · Track A. Cặp Y (bằng chứng + đánh giá): khảo sát, đào data, bằng chứng, chấm `pass`, video demo.

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Mình lo phần bằng chứng pain và impact. Mình đào data pre-class bằng `evidence/count.py`, viết `evidence/data-mining.md`, `evidence/summary.md` và bảng impact ở `spec.md` §1–§2 (commit `75457e7`). Mình gửi khảo sát qua Discord [L34] AI-20K (`2dbbafd`), thu được n = 22. Sau đó mình viết `evidence/survey/count_survey.py` và xuất `results.csv` ẩn danh (`248bf5c`), rồi chốt khảo sát lúc 08:00 28/11 (`6df5fe0`). Ở phần đánh giá, mình là người thứ hai chấm thử 5 output, khớp 5/5 (`fa1cee9`). Mình chấm `pass` lượt 1 (`c8c0e4c`, `9eca374` → 18/24) và đối chiếu bản chấm lượt 2 của An. Cuối cùng mình làm nháp slide 1, 2, 4, 7 và video demo dự phòng CP4 (`4afb2e8`).

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   Mình dùng Claude Code (Claude Opus 5.5) cho bốn việc: viết script đếm, nháp bằng chứng, đề xuất `pass` lượt 1 và dựng video demo. Chi tiết nằm ở `docs/ai-usage.md`. Mình phải kiểm lại output ở mấy chỗ:
   - Mình kiểm tay số M1 bằng Excel trên `chat.csv`. Lần đầu mình đếm ra 146 người vì copy cả dòng ẩn và dòng tiêu đề. Đếm lại chỉ các ô đang hiện thì ra 143, khớp với script.
   - Lượt 1, mình tự chấm lại độc lập cả 24 câu rồi mới push.
   - Lượt 2, bản Claude lệch bản An ở C20 và C23. Mình còn phát hiện bản An lỡ mất một dấu xuống dòng ở ô `output` C20, nên `score` báo khác với trace; An đã sửa ở commit `0a9bc55`.
   - Khi soạn slide, AI phát hiện kế hoạch CP4 ghi sai "C11 → 0 lần gọi model" (thật ra là 1 lần), nên slide 4 đổi sang dùng C17.
   - Với video, mình bắt quay lại vì đoạn mở đầu bị khung trắng và giọng đọc đọc sai chữ "slide".

   Còn một chỗ mình khai sót: dòng "Dùng AI" ở `spec.md` §10 và README từng ghi "không dùng AI chấm `pass`", trái với việc mình đã làm. Mình đã sửa cho khớp (`ba1e008`).

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   Lượt 1, C20 ("Opportunity Solution Tree và Jobs to be Done… phỏng vấn khám phá nên hỏi người dùng như thế nào?") trượt. `search_slides` tìm đúng trang 31 và AI trả lời đúng ý JTBD kèm trang 31. Nhưng AI bỏ hẳn ý Opportunity Solution Tree, dù ý đó nằm ngay trong cùng đoạn `N2-17`. Lượt 2 thì C20 đạt. Lý do không phải nhờ cải tiến HỎI LẠI, mà do mỗi lần chạy model sinh câu khác nhau (`eval/report.md` ghi rõ điều này). Ngay ở lượt 2, bản Claude vẫn chấm C20 trượt vì thiếu ý "lần gần nhất", còn An chấm đạt.

   Mình học được hai điều. (1) Một câu đổi từ trượt sang đạt chưa chứng minh được cải tiến có tác dụng. Phải biết vì sao nó đổi; muốn chắc thì chạy lặp nhiều lần. (2) Tiêu chí kiểu "đủ ý" dễ làm hai người chấm lệch nhau. Nếu làm lại, mình sẽ ghi rõ trong `pass_criterion` những ý bắt buộc phải có, để đọc output là biết ngay đạt hay không.
