# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _(điền)_ · MSSV: _(điền)_ · Mã học viên (`--team`): _(điền)_

Máy đo: CPU Apple M4, 10 lõi, RAM 24 GB, macOS 27.0.1, compose dùng: _(điền: Docker đang cấp 8 CPU / 8 GB; xác nhận `compose.yaml` hay thêm `compose.small.yaml`)_

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms (ước lượng, chưa đo):

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng từ POS/cổng thanh toán đến hệ thống phê duyệt, cả đi lẫn về | 20 | Hai chặng qua cổng thanh toán và mạng nội bộ, có TLS |
| Rule engine (hạn mức, danh sách đen, quy tắc quốc gia/MCC) | 10 | Quy tắc tất định, chạy trong bộ nhớ |
| Dựng feature (đọc hồ sơ khách hàng, đặc trưng tức thời) | 10 | Một lượt đọc cache/KV |
| Tra vector | ≤ 25 (p99) | Bước đang thiết kế, phần dư lớn nhất còn lại sau các bước khác |
| Model chấm điểm (GBDT/NN nhỏ) | 15 | Suy luận trên CPU |
| Ghi log/audit, đẩy sự kiện | 5 | Ghi bất đồng bộ, chỉ tính chi phí đưa vào hàng đợi |
| Dự phòng cho đuôi và jitter | 15 | Không dùng hết ngân sách cho trường hợp bình thường |
| **Tổng** | **100** | |

Các bước khác gộp lại tốn khoảng 60 ms, dự phòng 15 ms, nên bước tra vector chỉ còn tối đa khoảng 25 ms. Vì sao SLO đặt trên p99 chứ không phải trung bình: một giao dịch bị tính là chậm nếu *chính nó* vượt 100 ms, và trung bình giấu đuôi. Ở `results/ramp.csv`, conc=64 có mean 18,37 ms nhưng p99 135,63 ms, gấp 7,4 lần. Với 3 000 giao dịch/giây, p99 = 135 ms nghĩa là khoảng 30 giao dịch mỗi giây trễ quá ngân sách. Ngoài ra độ trễ của các bước nối tiếp cộng lại: đuôi của từng bước chồng lên nhau, nên mỗi bước phải có ngân sách ở phân vị cao.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`, k=10, 1 client): **p50 = 4,357 ms, p99 = 4,899 ms**, recall 1,0. Chỉ p99 đã nằm trong ngân sách 25 ms (chiếm khoảng 20%), nên ở ~70 000 dòng × 10 chiều **không cần ANN**. Ước lượng bằng cách nhân số dòng lên (chi phí kNN chính xác tăng tuyến tính theo số dòng, một client): ngưỡng p99 = 25 ms ứng với khoảng 70 000 × 25 / 4,9 ≈ 360 000 dòng, tức khoảng 5 lần quy mô hiện tại. Ở 1 triệu dòng, p99 vào khoảng 70 ms (vượt ngân sách); ở 100 triệu dòng (khoảng 1 400 lần), p50 khoảng 6 giây. Vậy ANN bắt buộc từ cỡ vài trăm nghìn dòng trở lên, nếu giữ cùng phần cứng và cùng một luồng. Đây là ngoại suy tuyến tính, không tính hiệu ứng cache hay song song hoá.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png` (`pg-hnsw`, `ef_search=40`, Cohere): thông lượng tăng gần tuyến tính đến conc=4 (2 691 QPS), rồi bắt đầu phẳng vì máy hết lõi (`server_cores` 3,64 ở conc=8 và 3,86–3,91 từ conc=16, gần trần). **Đầu gối nằm ở conc ≈ 8–16**: từ conc=8 lên 16, QPS chỉ tăng 8% (3 015 lên 3 263) trong khi p99 tăng 2,2 lần (6,46 lên 14,18 ms). Sau đó thêm client chỉ làm tăng hàng đợi: conc=32 cho p99 32,71 ms (vượt 25 ms) và conc=64 cho p99 135,63 ms mà QPS chỉ lên 3 483. Điểm vận hành tốt nhất thoả p99 ≤ 25 ms là **conc=16, 3 263 QPS, p99 14,18 ms**.

Kiểm `L=X*R` so với `conc`: cột `littles_L` khớp `conc` ở mọi hàng (1,0; 2,0; 4,01; 7,99; 15,99; 32,01; 63,97). Ví dụ conc=16: 3 263,1 QPS × 4,90 ms = 15,99. Khớp cả sau đầu gối vì đây là vòng kín (mỗi client chỉ gửi truy vấn tiếp theo sau khi nhận kết quả), nên L bằng `conc` theo cấu trúc. Phép kiểm này xác nhận số đo nhất quán (không mất truy vấn, `errors`=0, không có `throttled_pct`), chứ không tự chỉ ra đầu gối. Đầu gối thể hiện ở `server_cores` chạm trần và p99 vọt lên.

Số replica cho 2 000 giao dịch/giây giờ cao điểm: một bản sao giữ p99 ≤ 25 ms tối đa khoảng 3 263 QPS (conc=16). Nếu chạy ở 70% công suất để chừa chỗ cho đột biến (≈ 2 280 QPS), 2 000 QPS vẫn nằm trong đó, nên cần **1 bản sao về mặt tải**: 2 000 / 3 263 = 0,61. Với tính sẵn sàng cao nên cấu hình **2 bản sao** (N+1), mỗi bản chịu khoảng 1 000 QPS (30% công suất), và khi mất một bản thì bản còn lại gánh 2 000 QPS (61%), vẫn dưới đầu gối. Lưu ý: đo trên một máy, một bộ dữ liệu Cohere, tải đồng nhất chỉ gồm đọc, không có ghi và không tính mạng giữa các dịch vụ.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, đo ở 8 client; điểm rẻ nhất đạt recall ≥ 0,90). Biểu đồ: `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` (HNSW float32) | mặc định | 44,6 | 371,1 | 932,1 | `ef_search=20` | 0,9013 | 4 760 |
| `pg-vchordrq` (IVF + RaBitQ, không phải HNSW) | mặc định | 8,1 | 394,3 | 946,3 | `probes=10` | 0,9059 | 3 366 |
| `qd-int8` (Qdrant, nén int8) | mặc định | 4,0 | 1 706,0 (đĩa) | 1 084,4 | `ef=32` | 0,9022 | 8 262 |

VectorChord so với HNSW: build 8,1 s so với 44,6 s, nhanh khoảng 5,5 lần. Đổi lại, tại recall ≈ 0,90 QPS chỉ đạt 3 366 so với 4 760 (thấp hơn khoảng 29%), và index không nhỏ hơn (394 MB so với 371 MB). Lợi ích của VectorChord ở đây là thời gian build, không phải dung lượng. Nhận xét thêm: ở recall ≥ 0,95 thì `pg-vchordrq` (`probes=20`: 2 340 QPS, 0,9556) vẫn kém `pg-hnsw` (`ef_search=40`: 3 484 QPS, 0,9538). Dung lượng Qdrant đo bằng đĩa nên gồm cả vector gốc dùng để chấm lại, không so ngang với `index_mb` của Postgres. `halfvec` tôi chưa đo nên không có số để trả lời phần này.

**B2.** Ba lần chạy lại cùng một điểm (`pg-vchordrq`, `probes=10`; kèm lần đầu trong sweep là 4 lần): QPS 3 366 (lần sweep), 2 935, 2 932, 2 979. Recall giữ nguyên 0,9059 ở cả bốn lần. Ba lần chạy lại chỉ lệch nhau khoảng 1,6%, nhưng lần sweep đầu cao hơn khoảng 13%, có thể do máy chưa ổn định nhiệt/tải ngay sau khi build. Vì vậy chênh lệch QPS dưới khoảng 15% giữa hai cấu hình thì tôi không coi là đáng tin. Recall là số tất định ở lần chạy lặp, nhưng giữa các lần *build* HNSW thì khác (xem B3b).

**B3.** Bảng PaySim (`results/fraud.csv`, lần build đầu; exact là mốc):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | | 1,0000 | 1,000 | 0,8915 | 0,9796 | 4,899 |
| hnsw | m=16, ef_construction=64, ef_search=5 | 0,4865 | **0,5006** | 0,8714 | 0,9664 | 0,331 |
| hnsw | m=16, ef_construction=64, ef_search=40 | 0,9737 | 1,000 | 0,8862 | 0,9786 | 0,681 |
| hnsw | m=4, ef_construction=16, ef_search=40 | 0,8834 | 1,000 | 0,8716 | 0,9718 | 0,640 |
| ivfflat | lists=265, probes=1 | 0,8796 | 0,999 | 0,8893 | 0,9767 | 0,590 |
| ivfflat | lists=265, probes=4 | 0,9990 | 1,000 | 0,8915 | 0,9796 | 0,765 |

- **B3a.** `fill` < 1 xuất hiện ở HNSW `ef_search=5` (fill 0,5006) và nhẹ ở IVFFlat `probes=1` (0,999). Với k=10, `ef_search=5` nhỏ hơn k nên danh sách ứng viên chỉ chứa khoảng 5 phần tử, index trả về ít dòng hơn `LIMIT 10` mà không báo lỗi. IVFFlat `probes=1` chỉ quét một danh sách, đôi khi danh sách đó có ít hơn k dòng. Không có exception nào, kết quả vẫn là một câu trả lời hợp lệ nhưng thiếu. Trong production phát hiện bằng metric số dòng trả về trên mỗi truy vấn (phân phối fill, cảnh báo khi < 1) và so recall với mẫu exact chạy định kỳ.
- **B3b.** (i) m=16 với `ef_search` nhỏ nhất (5): recall giảm từ 0,9737 xuống 0,4865 (giảm một nửa), catch@1% giảm từ 0,8862 xuống 0,8714 (giảm 0,015). (ii) m=4 (`ef_search=40`): recall giảm xuống 0,8834 (giảm 0,09), catch xuống 0,8716 (giảm 0,015). Hai cách làm recall giảm khác nhau rất nhiều mà catch giảm gần như bằng nhau và đều nhỏ. Tuy nhiên cần cẩn thận: tôi build lại mỗi cấu hình 3 lần. Ở m=16, `ef_search=40`: catch 0,8862, 0,8853, 0,8710, recall 0,9737, 0,9739, 0,9386. Ở m=4, `ef_search=40`: catch 0,8716, 0,8851, 0,8847, recall 0,8834, 0,8531, 0,8998. Chênh lệch catch giữa hai cấu hình (≤ 0,015) cùng cỡ với chênh lệch giữa các lần build (đến 0,015), nên **tôi không kết luận được m=4 làm catch giảm hơn m=16**. Recall thì có xu hướng giảm rõ hơn khi m nhỏ, nhưng cũng dao động giữa các lần build (0,9386–0,9739 ở m=16). Cơ chế phù hợp với số đo: điểm gian lận dựa vào tỉ lệ gian lận của hàng xóm, và các ca gian lận tập trung thành cụm, nên bỏ sót vài hàng xóm gần đúng nhất vẫn còn các hàng xóm khác cùng cụm cho cùng điểm. Đây là giả thuyết, tôi chưa kiểm tra riêng phân bố của cụm gian lận. Kết luận cho hội đồng: nên đặt SLO trên cả hai. Recall là chỉ số kỹ thuật phát hiện sớm hỏng index (như fill, B3a), còn catch@FPR là chỉ số nghiệp vụ quyết định có bắt được gian lận hay không, và nó có thể vẫn tốt khi recall tụt, hoặc ngược lại tụt khi recall còn ổn.
- **B3c.** Exact có p99 4,9 ms, đã trong ngân sách 25 ms. HNSW cho p99 0,33–0,68 ms (nhanh khoảng 7–15 lần) với catch gần như bằng exact (0,886 so với 0,892), và IVFFlat `probes=4` cho catch bằng exact (0,8915) với p99 0,77 ms. Ở quy mô PaySim ANN mua thêm dư địa độ trễ chứ không cần thiết. Ở 100 triệu giao dịch (khoảng 1 400 lần), exact tuyến tính sẽ tốn cỡ vài giây (xem A2), vượt hẳn ngân sách, nên ANN mới là điều kiện bắt buộc; lúc đó catch@FPR là thứ phải theo dõi.
- **B3d.** Bộ nhớ chỉ chứa giao dịch tới phân vị 70 của thời gian, còn tỉ lệ gian lận tăng ở các tuần sau, nên các kiểu gian lận mới hầu như không có hàng xóm tương tự trong bộ nhớ. Dự đoán là catch giảm theo thời gian dù recall ANN vẫn cao (recall chỉ so với exact trên cùng bộ nhớ cũ). Tôi chưa đo điều này trên dữ liệu. Liên hệ luật độ tươi ở Phần D: phải ghi các giao dịch mới (và gian lận đã gắn nhãn) vào bộ nhớ đủ nhanh, nếu không catch sẽ trôi.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
