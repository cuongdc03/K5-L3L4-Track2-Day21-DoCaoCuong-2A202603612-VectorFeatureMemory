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

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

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
