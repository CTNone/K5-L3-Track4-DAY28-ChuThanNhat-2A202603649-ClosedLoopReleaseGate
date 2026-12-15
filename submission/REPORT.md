# Báo cáo & Phiếu phát hành v2 · Lab Day 28 (Buổi 13)

- **MSHV:** 2A202603649
- **Họ và tên:** Chu Thân Nhất
- **Lớp (L3/L4):** L3

## 1. Dự đoán

Điền 5 dự đoán **trước khi** chạy `python run.py all` (kiểm tra bằng `python run.py check CP0`):

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Bộ nhận thức `det-v2` có độ trễ trung bình ~27 ms (nhỏ hơn ngân sách 33,3 ms ở 30 Hz). Khi phát lại theo thời gian thực trên cảnh đông người, tỷ lệ rớt khung có bằng 0 % không? | Không bằng 0 %. Trung bình 27 ms < 33,3 ms nhưng một tỷ lệ khung đông người vọt lên 38–47 ms nên vẫn rớt khung; ước lượng khoảng 10–20 % số khung vượt ngân sách. |
| 2 | Planner `EgoMLP` chỉ đọc lịch sử tốc độ 1,5 s qua của chính robot (không nhìn vật cản) sẽ xếp hạng cao hay thấp trên sai số L2 vòng hở? Và chuyện gì xảy ra khi cho tự cầm lái vòng kín? | Vòng hở xếp hạng cao nhất (ADE nhỏ nhất) vì log người lái chủ yếu giữ đà mượt đúng kiểu nó học. Nhưng khi tự cầm lái vòng kín thì hỏng: nó không nhìn vật cản nên đâm hoặc không phanh kịp, tụt hạng mạnh → đảo ngược thứ hạng. |
| 3 | Nếu giữ nguyên chuyển động đã ghi của xe bám đuôi trong log (phát lại không phản ứng), planner an toàn phanh sớm trước người đi bộ sẽ gặp hiện tượng gì? | Xe bám đuôi phát lại cứng vẫn lao tới đúng tốc độ cũ nên tông vào đuôi robot khi robot phanh sớm → xuất hiện nhiều va chạm đuôi giả, không phản ánh lỗi planner. |
| 4 | Chạy thử 30 lượt đêm mưa không xảy ra va chạm nào (`0/30`): có đủ bằng chứng kết luận xác suất va chạm dưới 1 % ở mức tin cậy 95 % không? | Không đủ. Với 0/30, cận trên 95 % theo quy tắc 3/N là ~3/30 = 9,5 % (chính xác 1 − 0,05^(1/30) ≈ 9,5 %), lớn hơn 1 % rất nhiều; dữ liệu chưa đủ để kết luận dưới 1 %. |
| 5 | Khi huấn luyện bù dữ liệu vòng kín bằng thuật toán DAgger (`PercMLP_plus`), sai số L2 vòng hở so với nhật ký người lái sẽ giảm (tốt hơn) hay tăng (kém hơn) so với `PercMLP`? | Dự đoán kém hơn (ADE vòng hở tăng) so với `PercMLP`, vì DAgger kéo phân phối sang các pha phanh gắt/cứu nguy hiếm khi xuất hiện trong log người lái êm; đổi lại nó an toàn hơn ở vòng kín. |

## 2. Phát lại nhật ký và kiểm toán lát cắt (CP1 · Chặng 1 của Phiếu phát hành)

- Trường còn thiếu trong thẻ kê khai lỗi (`incomplete_manifest`): `code_commit` — hậu quả nếu thiếu trường này: không truy vết được đúng phiên bản mã đã sinh ra log, nên không thể tái lập/đối chiếu phát lại (R1_replay_reproducible trượt), hồ sơ kiểm định mất giá trị.
- Độ trễ trung bình của `det-v2` = 26,633 ms, nhưng tỷ lệ rớt khung thời gian thực `v2_frame_drop_rate` = 0,136667 (13,67 %).
- Lát cắt bị suy giảm trên `det-v2`: `day_occluded` (mức thay đổi Recall = −0,077, tức −7,7 điểm %).

## 3. Vòng hở so với Vòng kín (CP2 · Chặng 2)

- Hạng 1 vòng hở (L2 thấp nhất): `EgoMLP` (`ADE` = 0,030726 m) · Hạng 1 vòng kín: `PercMLP_plus` (`score` = 1,000).
- Hệ số tương quan hạng Spearman `spearman_goodness_corr` = −0,20. Giải thích cơ chế shortcut của `EgoMLP` và lệch phân phối trạng thái (*covariate shift*) của `PercMLP` (đối chiếu `results/fig_cp2_open_vs_closed.png`): `EgoMLP` chỉ học quán tính tốc độ của chính robot nên khớp hoàn hảo log người lái êm (ADE 0,031 m, hạng 1 vòng hở) nhưng không nhìn vật cản; khi tự lái vòng kín nó đâm ở 13,3 % kịch bản và chỉ đạt score 0,735. `PercMLP` học bắt chước log thường ngày nơi người lái hiếm khi phanh quá 0,68 m/s², nên khi gặp ca cắt ngang sát (covariate shift so với phân phối huấn luyện) nó phanh không đủ mạnh: ADE vòng hở tệ nhất 0,945 m, vòng kín crash 20 %, score 0,64. `PercMLP_plus` (DAgger) cải thiện vòng kín lên 1,00 và hạng 1; Spearman âm cho thấy xếp hạng hai vòng ngược chiều nhau.

## 4. Kịch bản và Tác nhân phản ứng (CP3 · Chặng 4–5)

- Số va chạm đuôi giả được loại bỏ khi chuyển từ `replay` sang `reactive`: 57 lượt (replay có 57 va chạm đuôi, reactive còn 0).
- Độ bao phủ miền vận hành của 90 đoạn log tự nhiên: 9 / 20 ô (`coverage_ratio` = 0,45).
- Tỷ lệ ô va chạm trên lưới cắt ngang 30 biến thể: `PercMLP` = 1,00 (100 %) so với `PercMLP_plus` = 0,00 (0 %) (`results/fig_cp3_cutin_grid.png`).

## 5. Thống kê Wilson, Oracle Substitution và Cổng phát hành (CP4–CP5 · Chặng 3, 6 và 7)

- Khoảng tin cậy Wilson 95 % trên 60 kịch bản ghép cặp: `v1` = [0,7389; 0,9190], `v2_monolith` = [0,3617; 0,6069], `v2_staged_patch` = [0,9114; 0,9971]; khoảng **Scene-Cluster Bootstrap 95 %** của `v2_staged_patch` = [0,95; 1,00]; số cặp bất đồng (`discordant_pairs`) = 10.
- Cận trên xác suất va chạm khi 0/30 lượt lỗi (`rule_of_three_upper_bound`) = 0,095034 (9,50 %).
- Kết quả **Oracle Substitution** trên dữ liệu MSHV của bạn: nút thắt số 1 là khối nhận thức (`perception`) (mức tăng thành công +0,3333).
- Tham số **lá chắn an toàn (`tune_safety_shield`)** bọc `PercMLP`: `shield_ttc_s` = 1,1 s, `shield_brake` = 1,6 m/s² → tỷ lệ va chạm trên 36 kịch bản kiểm tra tách riêng (*held-out*) giảm xuống 0,00 (điểm vòng kín = 1,00).
- **Quyết định cuối cùng của Cổng phát hành 6 quy tắc (`results/release_sheet.json`):**
  - `v2_monolith`: quyết định = ROLLBACK, các quy tắc bị chặn = R2_realtime_latency, R3_slice_non_regression, R4_closed_loop_wilson, R5_scenario_grid_safety, R6_latency_robustness.
  - `v2_dagger_only`: quyết định = HOLD, các quy tắc bị chặn = R2_realtime_latency, R3_slice_non_regression, R4_closed_loop_wilson, R6_latency_robustness.
  - `v2_staged_patch`: quyết định = PROMOTE, các quy tắc bị chặn = không có (đạt cả 6).
  - Phương án được chọn triển khai `selected_candidate` = `v2_staged_patch` (`action` = PROMOTE).
- Đường cong `latency_stress_curve` trong `results/cp5_release_gate.json` (thành công của `v1`, `v2` chưa vá và `v2` đã vá ở `0 / 100 / 200 ms`) bạn đo được là: `v1` = [0,85; 0,85; 0,85], `v2_unpatched_det` = [0,60; 0,60; 0,60], `v2_patched` = [0,9833; 0,9833; 0,9833]; mức tụt 0→200 ms của `v2` chưa vá = 0,00. Đường cong phẳng (không tụt) vì 200 ms vẫn nằm trong biên an toàn của planner; thất bại chủ yếu đến từ bỏ sót vật cản/độ trễ nhận diện chứ không phải độ trễ truyền lệnh. Quy tắc `R6` đạt **không** đủ để kết luận hệ thống chịu được độ trễ lớn hơn: chỉ chứng minh 0–200 ms, cần thử 300–400 ms mới thấy điểm gãy.
- Bốn lỗi cài sẵn `B1`, `B2`, `B3`, `B4` đã sửa ở đâu và nếu để sót sẽ làm sai lệch phiếu phát hành thế nào? `B1` sửa `realtime_drop_rate` trong `starter/replay.py` (đếm rớt khung theo từng khung, không theo giây) — nếu sai sẽ báo drop rate sai, đánh trượt/đạt nhầm R2. `B2` sửa `closed_loop_score` trong `starter/open_vs_closed.py` (va chạm phải trả 0,0) — nếu sai sẽ thổi phồng score của planner đâm, làm hỏng xếp hạng. `B3` sửa `rule_of_three_upper_bound` trong `starter/diagnosis.py` (dùng 3/n chứ không phải 1/n) — nếu sai sẽ kết luận an toàn quá sớm từ 0/30. `B4` sửa `stress_degradation_drop` trong `starter/scenarios.py` (lấy 0 ms trừ 200 ms) — nếu sai sẽ báo đường cong độ trễ không tụt hoặc tụt sai chiều, làm sai R6 và quyết định phát hành.

## 6. Đối chiếu dự đoán, giải thích và lộ trình khắc phục

- Đối chiếu 5 dự đoán ở mục 1 với kết quả sau khi chạy `python run.py all` (dự đoán nào đúng, nào lệch, và vì sao, dựa trên số đo từ dữ liệu `MSHV` của bạn): (1) Đúng — drop rate 13,67 % nằm trong khoảng 10–20 % đã đoán, do đuôi trễ vượt 33,3 ms. (2) Đúng — `EgoMLP` hạng 1 vòng hở (ADE 0,031 m) nhưng tụt vòng kín (score 0,735, crash 13,3 %), `PercMLP_plus` vô địch vòng kín (1,00) và Spearman = −0,20. (3) Đúng — 57 va chạm đuôi giả biến mất khi chuyển sang reactive. (4) Đúng — cận trên quy tắc 3/N = 0,095034 ≈ 9,5 %, lớn hơn 1 % rất nhiều. (5) Lệch — dự đoán `PercMLP_plus` có ADE vòng hở kém hơn, nhưng thực đo `PercMLP_plus` = 0,6555 m < `PercMLP` = 0,9446 m. Lý do: trên log MSHV này `PercMLP` phản ứng theo `obs_gap` và bị chặn phanh −0,68 m/s² nên lệch khỏi quỹ đạo người lái ngay cả khi vòng hở; dữ liệu DAgger của `PercMLP_plus` lại có mục tiêu khoảng cách mượt hơn nên khớp log tốt hơn, tức DAgger không hy sinh vòng hở như lo ngại.
- Giải thích vì sao phát lại cứng (`replay`) có thể loại nhầm cả planner an toàn, và giới hạn lực phanh của `PercMLP` ảnh hưởng thế nào đến kết quả: khi phát lại, xe bám đuôi giữ nguyên vận tốc ghi trong log, không phản ứng; nếu robot an toàn phanh sớm trước người đi bộ, xe bám đuôi cứ lao tới và tông vào đuôi robot, tạo 57 va chạm đuôi giả bị quy oan cho planner. Về `PercMLP`, trần phanh −0,68 m/s² không đủ giảm tốc khi khoảng cách cắt ngang còn 1,4–2,4 m, nên trên lưới 30 biến thể nó đâm 100 %, trong khi `PercMLP_plus` (phanh mạnh hơn theo khoảng cách yêu cầu) đâm 0 %.
- Giải thích vì sao 90 đoạn log tự nhiên chỉ phủ chưa tới nửa miền vận hành, và ý nghĩa của số cặp bất đồng (`discordant_pairs`): log tự nhiên tập trung ở khoảng cách 3,45–7,85 m và tốc độ 0,55–1,95 m/s, gần như không có ô khoảng cách sát (<3,4 m) hay tốc độ cao, nên chỉ phủ 9/20 ô (0,45) và bỏ trống đúng vùng nguy hiểm nhất. `discordant_pairs` = 10 (1 cặp chỉ `v1` đạt, 9 cặp chỉ `v2` đạt) là các cặp mà hai phiên bản cho kết quả khác nhau; đây là nơi tập trung rủi ro và là bằng chứng định lượng cho mức cải thiện thực (+13,3 % net gain), không phải nhiễu.
- Lộ trình khắc phục đề xuất trước lần phát hành tiếp theo (cần thu thêm dữ liệu lát cắt nào, chạy thử song song ở chế độ bóng *shadow mode* ra sao, và khi nào mới cần lo về độ trễ truyền lệnh): thu thêm log `day_occluded`, `night_rain`, đường ướt và các ca cắt ngang sát 1,4–2,4 m ở tốc độ cao để lấp các ô trống; bổ sung nhãn ca phanh gắt/người đi bộ dừng đột ngột cho DAgger. Chạy `v2_staged_patch` song song `v1` ở *shadow mode* trên cùng đội xe 2–4 tuần, ghi can thiệp của tài xế, near-miss và crash, rồi so Wilson/bootstrap trước khi mở rộng. Chỉ cần lo về độ trễ truyền lệnh khi tổng trễ vượt ~300–400 ms hoặc khi đường cong latency bắt đầu tụt; ở 200 ms hiện tại đường cong còn phẳng nên ưu tiên xử lý bỏ sót nhận diện trước.
