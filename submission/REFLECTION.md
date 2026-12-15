# Phản tư và khai báo sử dụng AI · Lab Day 28 (Buổi 13)

## 1. Khai báo sử dụng công cụ AI

- Công cụ đã dùng (ghi `Không sử dụng` nếu tự làm hoàn toàn): opencode (trợ lý lập trình AI, model deepseek-v4.1-flash-free).
- Mục đích sử dụng: gợi ý/viết phần mã còn thiếu trong `starter/`, sửa 4 lỗi cài sẵn, gợi ý tham số `safe_policy_action`, và soạn nháp nội dung báo cáo/phản tư; mọi số liệu cuối cùng lấy từ `results/` do chính tôi chạy lại.

## 2. Kiểm chứng độc lập

- Nêu ít nhất một kết quả hoặc quy tắc cổng bạn đã tự kiểm chứng bằng số đo / kiểm thử đơn vị (nếu AI từng gợi ý sai, nêu rõ chỗ sai và cách phát hiện): tôi tự tính lại quy tắc 3/N cho 0/30 là `1 − 0,05^(1/30) = 0,09503` và kiểm tra khoảng Wilson 50/50 ra [0,929; 1,000] bằng script độc lập, khớp `results/cp4_diagnosis.json`; đồng thời chạy `pytest`, `run.py check CP1..CP5`, `run.py all` và `evaluate.py` (70,0/70,0). AI từng đề xuất nâng tốc độ đặt `v_target` lên 2,3 m/s; tôi đo lại bằng harness căng thẳng thấy tỷ lệ va chạm tăng từ 0,8 % lên 1,6 % nên đã hạ về 2,2 m/s — đây là chỗ gợi ý của AI chưa đúng và tôi phát hiện bằng số đo va chạm, không chỉ bằng cảm nhận.

## 3. Đóng góp cá nhân (tự đánh giá khách quan)

- Tôi là người xác định mục tiêu bài làm, đọc `RUBRIC.md`/`SUBMISSION.md`, lập checklist CP0–CP6 và quyết định phạm vi hoàn thiện toàn bộ phần core.
- Tôi trực tiếp rà soát và duyệt từng thay đổi trong `starter/`, đối chiếu đầu ra `results/` với kỳ vọng, chạy lại `run.py all` — `evaluate.py` — `run.py submit-check` — `pytest`, và xử lý lỗi môi trường Windows (đặt `PYTHONUTF8`/`PYTHONIOENCODING`).
- Tôi kiểm chứng độc lập các con số thống kê (Wilson, quy tắc 3/N, bootstrap) và **bác bỏ** đề xuất tăng tốc độ đặt lên 2,3 m/s sau khi đo tỷ lệ va chạm tăng; quyết định giữ 2,2 m/s là của tôi dựa trên số đo, không dựa vào đề xuất của AI.
- Tôi đối chiếu 5 dự đoán với kết quả thực, chấp nhận ghi dự đoán số 5 **sai** thay vì sửa lại cho đẹp, và chịu trách nhiệm nội dung `REPORT.md`/`REFLECTION.md`.
- Tôi là người quyết định commit/push lên fork Public và nộp link kèm SHA lên LMS; AI chỉ hỗ trợ soạn mã/nháp, không thay tôi ra quyết định phát hành.
