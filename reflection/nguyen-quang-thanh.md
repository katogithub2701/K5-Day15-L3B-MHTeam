# Reflection — Nguyễn Quang Thành

1. **Vai trò + phần mình làm (trỏ tới file / commit):**
   Thành viên cặp X (code), phụ trách công cụ tra slide và mô phỏng chi phí.
   - Công cụ `search_slides` trong `codebase/tools.py` tra `data/slides.csv`, nối vào `codebase/agent.py` (commit `10ce787`); thêm đường phụ cho câu hỏi dài (điểm ≥ 8 + ≥ 2 từ hiếm, commit `c98ab76`); bảng công cụ ở `spec.md` §4 (`db98f1f`).
   - Mô phỏng chi phí: `cost/personas.yaml` gồm 3 persona theo M8, 3 kịch bản số người dùng, giá 3 model Gemini (`a9c4df0`), cập nhật theo giá mới trong `model-prices.md` của BTC (`396bfdf`).
   - Chạy `simulate-1` (50 phiên, seed 42) và điền `cost/cost-estimate.md` (`7813748`); viết `spec.md` §8 về chi phí khi dùng thật: $0.0011 / task thành công trên `gemini-3.1-flash-lite`, so với impact (`255c1f8`).

2. **AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):**
   - Dùng Claude Code (Claude Opus 5.5) để viết `search_slides`: bỏ dấu, lọc từ chức năng, chấm điểm theo từ và cụm 2 từ, ngưỡng điểm ≥ 2 + độ phủ ≥ 50%, lọc tương đối 50% (chi tiết ở `docs/ai-usage.md`).
   - Mình tự kiểm bằng 15 câu: 10 câu có trong slide ra đúng trang (baseline → tr.17, 5 Whys → tr.24, PRD v0 → tr.54); 5 câu ngoài slide, câu tấn công và câu mơ hồ đều trả `[]`.
   - Bản AI viết lần đầu bỏ sót câu hỏi dài (C13), nên mình bổ sung đường phụ. Với C10 (F1), mình quyết định giữ nguyên làm lỗi đã biết, không chỉnh ngưỡng theo từng câu thử để tránh "giấu" bộ câu thử vào code.
   - Đọc lại code và tự giải thích được từng ngưỡng (27/11). Ở phần chi phí, mình phải sửa giá trong `personas.yaml` vì BTC tăng giá model sau khi đã có bản đầu.

3. **Một câu thử trượt của nhóm và mình học được gì từ nó:**
   - **C10** (*"lấy F1 làm chuẩn duy nhất có ổn không?"*) trượt ở cả lượt 1 và lượt 2. Slide trang 42 nói rõ không nên dùng F1 đơn lẻ, nhưng `search_slides` của mình lọc quá chặt nên trả `[]`. Agent đi vào nhánh N (`model_calls = 0`) và báo sai rằng "slide không đề cập".
   - Bài học 1: tìm theo từ khoá chỉ so mặt chữ, không hiểu từ đồng nghĩa. Ngưỡng chặt giúp chặn tốt câu ngoài slide (giữ được 3/3 `tu_choi`) nhưng phải đổi lại bằng việc bỏ sót câu có trong bài (C10, C14). Đây là đánh đổi, cần đo trên cả hai phía chứ không chỉ nhìn một câu.
   - Bài học 2: lỗi ở bước tra cứu nằm im, khó thấy. Người dùng chỉ thấy một câu từ chối lịch sự, phải đọc trace mới biết nguyên nhân nằm ở công cụ chứ không phải ở model.
   - Hướng sửa nếu có thêm thời gian: hạ `MIN_RARE_HITS` từ 2 xuống 1 (bản nháp thử đã cứu được C10, C14 mà vẫn không có dương tính giả) hoặc kết hợp tìm theo ngữ nghĩa, sau đó chạy lại cả bộ câu thử thành một lượt mới.
