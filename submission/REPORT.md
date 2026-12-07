# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Cao-Cuong Do · MSSV: 2A202603612 · Mã học viên (`--team`): 2A202603612

Máy đo: CPU Apple M4, 10 lõi, RAM 24 GB, macOS 27.0.1, compose dùng: `compose.yaml` (Postgres ghim lõi 0–3, Qdrant ghim lõi 4–7, mỗi bên 3 GB RAM; kiểm bằng `docker inspect`); Docker Desktop cấp 8 CPU / 8 GB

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

Bảng Phần C (`results/branch.csv`; 180 000 dòng, 300 truy vấn, k=10, `ef_search`=40, 1 client):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9.78%) | `post-filter` | 0.39 | 0.3820 | 0.55 | 0 | HNSW index scan |
| 1 (9.78%) | `iterative-strict` | 1.00 | 0.9337 | 0.79 | 0 | HNSW index scan |
| 1 (9.78%) | `iterative-relaxed` | 1.00 | 0.9377 | 1.43 | 0 | HNSW index scan |
| 1 (9.78%) | `exact-btree` | 1.00 | 1.0000 | 9.58 | 0 | btree bitmap + sort |
| 1 (9.78%) | `rls` | 0.39 | 0.3820 | 2.01 | 0 | HNSW index scan |
| 1 (9.78%) | `rls-iterative` | 1.00 | 0.9337 | 1.74 | 0 | HNSW index scan |
| 1 (9.78%) | `qdrant` | 1.00 | 1.0000 | 1.06 | 0 | qdrant filtered HNSW |
| 18 (1.04%) | `post-filter` | 0.05 | 0.0457 | 0.47 | 0 | HNSW index scan |
| 18 (1.04%) | `iterative-strict` | 1.00 | 0.9153 | 4.73 | 0 | HNSW index scan |
| 18 (1.04%) | `iterative-relaxed` | 1.00 | 0.9487 | 3.06 | 0 | HNSW index scan |
| 18 (1.04%) | `exact-btree` | 1.00 | 1.0000 | 0.82 | 0 | btree bitmap + sort |
| 18 (1.04%) | `rls` | 0.05 | 0.0457 | 1.48 | 0 | HNSW index scan |
| 18 (1.04%) | `rls-iterative` | 1.00 | 0.9153 | 5.49 | 0 | HNSW index scan |
| 18 (1.04%) | `qdrant` | 1.00 | 1.0000 | 1.22 | 0 | qdrant payload-index scan (exact) |
| 95 (0.2%) | `post-filter` | 1.00 | 1.0000 | 0.42 | 0 | btree bitmap + sort |
| 95 (0.2%) | `iterative-strict` | 1.00 | 1.0000 | 0.58 | 0 | btree bitmap + sort |
| 95 (0.2%) | `iterative-relaxed` | 1.00 | 1.0000 | 0.44 | 0 | btree bitmap + sort |
| 95 (0.2%) | `exact-btree` | 1.00 | 1.0000 | 0.44 | 0 | btree bitmap + sort |
| 95 (0.2%) | `rls` | 1.00 | 1.0000 | 1.96 | 0 | btree bitmap + sort |
| 95 (0.2%) | `rls-iterative` | 1.00 | 1.0000 | 1.34 | 0 | btree bitmap + sort |
| 95 (0.2%) | `qdrant` | 1.00 | 1.0000 | 1.42 | 0 | qdrant payload-index scan (exact) |

- **C1.** Fill kỳ vọng = `ef_search` × tỉ lệ chi nhánh / k, vì HNSW chỉ gom 40 ứng viên của *toàn bảng* rồi mới lọc. Chi nhánh 1 (9,78%): 40 × 0,0978 = 3,9 dòng, fill kỳ vọng 0,39; đo `post-filter` và `rls` đều 0,39. Chi nhánh 18 (1,04%): 40 × 0,0104 = 0,41 dòng, fill kỳ vọng 0,04; đo 0,05 (gần khớp, lệch do mẫu 300 truy vấn). Chi nhánh 95 (0,2%): kỳ vọng 0,008, nhưng đo 1,00 vì planner đã chuyển sang `btree bitmap + sort` (xem C2), không còn đi qua HNSW. Giao dịch viên ở chi nhánh 1% sẽ thấy gần như màn hình trống: trung bình chưa tới 1 giao dịch tương tự thay vì 10, không có lỗi nào. Kiểm thử chỉ đếm "không có dòng của chi nhánh khác" vẫn báo đạt khi hệ thống hỏng, vì kết quả rỗng thì tất nhiên 0 dòng lạ. Bảng có minh chứng: `post-filter` ở chi nhánh 18 có `foreign_rows` = 0 nhưng fill chỉ 0,05 và recall 0,0457, và thử nghiệm "quên đặt chi nhánh" trong `leak` cũng cho 0 dòng lạ vì trả về 0 dòng. Kiểm thử phải khẳng định thêm số dòng thấy được bằng kỳ vọng (fill, recall).
- **C2.** Ở chi nhánh nhỏ nhất (95, 0,2%) planner chọn `btree bitmap + sort`: dùng index btree `branch_id` lấy toàn bộ ~358 dòng rồi sắp xếp theo khoảng cách, tức tính exact, nên recall = 1,0 và fill = 1,0 ở mọi chế độ (kể cả `post-filter`). Ở chi nhánh 18 (1%) planner vẫn chọn HNSW nên `post-filter` hỏng (recall 0,0457), phải dùng `iterative-*` (0,92–0,95) hoặc `exact-btree`. Chi phí exact-btree ở chi nhánh 10%: p99 9,58 ms (p50 3,10 ms) so với 0,79 ms của `iterative-strict` (cao hơn khoảng 12 lần), vẫn trong 25 ms nhưng ăn gần 40% ngân sách; ở chi nhánh 1% chỉ 0,82 ms. Luật đề xuất theo số dòng của chi nhánh: nhỏ (cỡ dưới vài nghìn dòng, ở đây ≤ ~1 900 dòng đã chỉ tốn < 1 ms) thì dùng `exact-btree`, vừa chính xác vừa rẻ; lớn (cỡ chục nghìn dòng trở lên) thì dùng `iterative-*` kèm RLS, vì exact đắt tuyến tính theo kích thước chi nhánh. Ngưỡng cụ thể phụ thuộc phần cứng và chỉ có hai điểm đo ở khoảng giữa (1 864 dòng và 17 605 dòng), nên cần đo thêm trước khi chốt.
- **C3.** `iterative-strict` và `iterative-relaxed` cùng đạt fill 1,00. Recall: strict 0,9337 / 0,9153, relaxed 0,9377 / 0,9487 (chi nhánh 1 / 18). Strict giữ đúng thứ tự khoảng cách của các dòng trả về; relaxed bỏ ràng buộc thứ tự để quét tiếp được nhiều ứng viên hơn, đổi lại dòng ra có thể lệch thứ tự nên phải sắp xếp lại bên ngoài (CTE `MATERIALIZED` rồi `ORDER BY`). Nếu quên sắp xếp lại, `LIMIT k` có thể cắt theo thứ tự sai, dòng gần nhất bị xếp sau và có thể bị loại, và điểm gian lận tính theo hàng xóm sẽ lệch mà không báo lỗi. Về p99: relaxed 1,43 ms so với 0,79 ms ở chi nhánh 1 nhưng 3,06 so với 4,73 ms ở chi nhánh 18; chênh lệch dưới 2 lần ở cả hai nên theo lưu ý của lab tôi không kết luận bên nào nhanh hơn. Recall chênh nhau nhiều nhất ở chi nhánh 18 (0,9487 so với 0,9153), cũng chỉ từ một lần chạy.
- **C4.** Kết quả `leak` (`results/leak-20261207-161819.json`), cả 8 phép thử đều ra đúng kỳ vọng của lab:

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst` + `SET LOCAL branch` | 1 864 | 0 | đường an toàn |
| `analyst`, quên đặt chi nhánh | 0 | 0 | fail-closed: không có ngữ cảnh thì 0 dòng |
| pool: request sau, quên đặt (session) | 17 605 | 17 605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | view chạy bằng quyền owner nên bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | hàm chạy bằng quyền owner nên top-k của toàn ngân hàng |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  Cách sửa và kiểm thử CI cho bốn đường lách (GUIDE mục 2.4):
  1. *Connection pool.* Sửa: chỉ dùng `SET LOCAL` / `set_config(..., true)` trong transaction (như chế độ `rls`), và `RESET`/`DISCARD ALL` khi trả connection về pool. CI: lấy một connection, chạy request với chi nhánh A, trả về pool, mượn lại và chạy request *không* đặt chi nhánh; khẳng định kết quả là 0 dòng.
  2. *View thường.* Sửa: tạo view với `security_invoker=true` (hoặc owner không phải superuser/BYPASSRLS). CI: kết nối bằng role `analyst`, đặt chi nhánh A, truy vấn mọi view trong schema; khẳng định số dòng chi nhánh khác bằng 0 và quét `pg_class.reloptions` để thấy mọi view đều có `security_invoker=true`.
  3. *Hàm `SECURITY DEFINER`.* Sửa: dùng `SECURITY INVOKER` (mặc định); nếu bắt buộc DEFINER thì lọc theo `current_setting` trong thân hàm. CI: truy vấn `pg_proc` với `prosecdef = true` và fail nếu có hàm không nằm trong danh sách ngoại lệ đã duyệt; gọi từng hàm top-k bằng `analyst` và khẳng định mọi dòng thuộc chi nhánh đã đặt.
  4. *Role `BYPASSRLS`.* Sửa: giữ danh sách role được phép, không cấp cho role ứng dụng, audit định kỳ. CI: truy vấn `pg_roles` với `rolbypassrls` hoặc `rolsuper`; khẳng định tập này đúng bằng danh sách audit và role ứng dụng (`analyst`) không nằm trong đó.
- **C5.** Với dòng `qdrant`: ở chi nhánh 18 (1 864 điểm) và 95 (358 điểm) Qdrant quét payload index và tính exact, vì số điểm khớp bé hơn `full_scan_threshold` (~2 560 vector, `QD_FULL_SCAN_KB = 100` KB trong `vlab/txstore.py`); ở chi nhánh 1 (17 605 điểm) Qdrant đi qua HNSW có nhận biết filter (filtered HNSW), là xấp xỉ, nhưng recall đo vẫn 1,0 nhờ payload index tạo liên kết lọc trong đồ thị. Đây cùng ý với luật C2: chi nhánh nhỏ thì quét exact, lớn thì đi qua đồ thị; khác ở chỗ Qdrant tự chọn theo kích thước, còn ở Postgres phải tự viết luật (planner chỉ tự chuyển đúng ở chi nhánh 0,2%). Qdrant không có RLS nên phải ép filter ở tầng ứng dụng. Đề xuất: một lớp dịch vụ/API gateway là đường duy nhất tới Qdrant, lấy `branch_id` từ claim trong JWT đã xác thực và luôn chèn vào filter (client không được tự đặt). Cái giá: lớp này là điểm duy nhất bảo vệ, một lỗi code là rò toàn bộ mà DB không còn chặn; mọi truy cập phải đi qua nó, kể cả công cụ nội bộ. Phương án thay thế là collection riêng mỗi chi nhánh: cách ly cứng hơn nhưng tốn bộ nhớ và vận hành theo số chi nhánh, và truy vấn xuyên chi nhánh (ví dụ phát hiện gian lận toàn ngân hàng) phải fan-out.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`): `2A202603612`, `qd-int8`, `ef=64` (build mặc định, `opt=""`), **6 348 QPS**, p99 6,42 ms, recall 0,9461, ghost 0, `slo_met=True`. Tệp tương ứng: `results/race-2A202603612-qd-int8-20261207-162230.json`. Chỉ dùng 1 trong 3 lượt `race`; `results/churn-qd-int8-20261207-162102.json` là lượt dượt.

`insert_lag_p99_s`: 0,101 s (giới hạn 2 s) · `erasure_lag_p99_s`: 0,092 s · `write_ratio`: 0,996 (2 995/3 000 insert, 239/240 khách bị xoá, 656 dòng)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. **Chọn `qd-int8` `ef=64`, không chọn điểm sát ngưỡng.** Ở `results/sweep.csv`, `ef=32` đã đạt recall 0,9022 nhưng chỉ cách ngưỡng 0,90 một chút; `ef=64` cho recall 0,9469 (B1) và lượt đua cho 0,9461, dư khoảng 0,046. Lab cảnh báo cấu hình sát ngưỡng có thể trượt khi chạy lại trên máy khác.
2. **Vị trí so với đầu gối (A3).** Trên `pg-hnsw`, đầu gối ở conc ≈ 8–16 và p99 đã 14,18 ms ở conc=16 (`results/ramp.csv`). Với Qdrant, sweep ở 8 client chỉ dùng 2,25 lõi và p99 1,79 ms; khi đua ở 16 client, p99 là 6,42 ms (`server_cores` 3,23), còn dư khoảng 4 lần so với giới hạn 25 ms, tức vẫn trước đầu gối. Tôi chưa chạy `ramp` riêng cho `qd-int8`, nên "trước đầu gối" dựa trên biên p99 chứ chưa tự đo đường cong.
3. **So với các cấu hình Postgres ở cùng mức recall (B1).** Ở recall 0,90–0,95 (8 client), `qd-int8` đạt 7 814 QPS ở `ef=64` (recall 0,9469), `pg-hnsw` 3 484 QPS ở recall 0,9538, `pg-vchordrq` 2 340 QPS ở recall 0,9556. Đây là so sánh trong sweep; tôi **không** đua `pg-hnsw` hay `pg-vchordrq` nên chưa có số so sánh dưới tải ghi và xoá.
4. **Độ tươi và xoá (D).** Insert lag p99 0,101 s so với giới hạn 2 s, erasure lag p99 0,092 s, ghost hit 0, ghi kịp 99,6%, nên cả luật độ tươi lẫn quyền xoá đều có dư địa. Cần lưu ý: sau lượt đua `indexed` là 97 083 trên 97 339 dòng sống, tức vài trăm dòng mới chưa vào đồ thị HNSW ngay; đĩa tăng từ 418 lên 768 MB, rồi được dọn sau lượt race.
5. **Phần C và giới hạn.** Qdrant lọc chi nhánh đúng ở cả ba chi nhánh (recall 1,0, p99 ≤ 1,42 ms trong `results/branch.csv`), nhưng Qdrant không có RLS, nên cấu hình này chỉ an toàn khi có lớp gateway ép `branch_id` (C5); lượt đua không đo rò chi nhánh. Giới hạn: một lượt race, QPS trên máy khác dao động (B2: lệch tới khoảng 13% giữa các lần chạy), nhưng các biên của recall (+0,046) và p99 (4 lần) đủ lớn cho mức dao động đó.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Lựa chọn: pgvector trong Postgres sẵn có** (HNSW, `iterative_scan`, RLS; chi nhánh nhỏ dùng `exact-btree`). Cấu hình đua `qd-int8` (6 348 QPS) chỉ tối đa hoá điểm QPS, không phải khuyến nghị vận hành.

1. **Số đo.** `pg-hnsw` đạt 4 760 QPS ở recall 0,9013 (`ef_search=20`, `results/sweep.csv`); p99 14,18 ms ở 16 client (`results/ramp.csv`), trong ngân sách 25 ms. Một bản sao chịu ~3 263 QPS, đủ cho 2 000 TPS (A3). Catch@1% = 0,886 so với 0,892 của exact (`results/fraud.csv`). Ở chi nhánh 1%: `post-filter`/`rls` fill 0,05; `iterative-*` fill 1,00, recall 0,92–0,95; `exact-btree` p99 0,82 ms (`results/branch.csv`).
2. **Cô lập chi nhánh.** RLS với role `analyst` (NOBYPASSRLS), `set_config(..., true)` theo transaction, fail-closed. Đã kiểm 8 phép thử `leak` (pool, view, `SECURITY DEFINER`, `BYPASSRLS`; `results/leak-20261207-161819.json`). Rủi ro còn lại: kiểm thử đếm dòng lạ không bắt được fill thấp; cần kiểm CI cho `prosecdef`, `security_invoker`, `rolbypassrls`; role ETL phải nằm trong danh sách audit.
3. **Dữ liệu nhạy cảm và quyền xoá** (theo `docs/LEGAL_NOTES.md`, chưa đối chiếu bản gốc). Dữ liệu thẻ và giao dịch là nhạy cảm (NĐ 356/2025, Điều 4 khoản 1 điểm k). Quyền xoá: Luật 91/2025, Điều 4 khoản 1 điểm d, Điều 14 khoản 1; xoá phải an toàn (Điều 14 khoản 3); thực hiện trong 20 ngày (NĐ 356, Điều 5 khoản 4). Xoá theo `customer_id` qua bảng lineage, một câu lệnh. `erasure_lag_p99_s` = 0,092 s, ghost 0 (`results/race-2A202603612-qd-int8-20261207-162230.json`), nên nút thắt là quy trình, không phải kỹ thuật. Hết kết quả truy vấn không có nghĩa hết trên đĩa: Postgres cần `VACUUM`, Qdrant cần optimizer (đĩa 768 MB sau đua so với 418 MB trước), bản sao lưu vẫn còn dữ liệu; tôi đề xuất `VACUUM` định kỳ và giới hạn vòng đời sao lưu. Giữ hồ sơ: Điều 14 khoản 2 và Điều 19 khoản 1 điểm b (phòng, chống vi phạm pháp luật), phải thông báo chủ thể (khoản 5). Thời hạn lưu theo luật chuyên ngành, lab không đọc nên tôi không kết luận. Vector coi là dữ liệu cá nhân (Điều 12 khoản 1); hồ sơ giữ lại nằm trong kho riêng, hạn chế truy cập.
4. **Vận hành theo TT 09/2020** (chưa kiểm văn bản sửa đổi). Luồng phê duyệt thẻ 24/7 nên tối thiểu cấp độ 3 (Điều 5 khoản 4 điểm c), cấp 4 nếu từ 10 triệu khách. Vector là thông tin cá nhân (Điều 4 khoản 3); đề xuất mã hoá khi lưu (Điều 8). Sao lưu tự động 24 giờ, thử khôi phục hằng năm (Điều 22); log 3 tháng trực tuyến, 1 năm sao lưu (Điều 26); tài khoản dịch vụ có người chịu trách nhiệm (Điều 28, 30). Thêm Qdrant là thêm một hệ thống phải đạt cùng cấp độ, có phân quyền, sao lưu, log riêng và gateway ép `branch_id` (C5).
5. **Rollback.** Giữ index cũ song song, chuyển bằng cờ cấu hình, canary theo catch@1% trên mẫu có nhãn. Nếu đã xoá, dựng lại `pg-hnsw` mất ~45 s trên 95 000 vector (`results/sweep.csv`), chưa ngoại suy được cho dữ liệu thật.
6. **Giới hạn.** PaySim là mô phỏng; Cohere chỉ là proxy; vòng kín đánh giá thấp đuôi độ trễ; 100K vector nằm gọn trong RAM; chưa đua `pg-hnsw` dưới tải ghi/xoá; catch@1% chưa đo trên Qdrant; QPS dao động tới ~13% giữa các lần chạy.

## Ghi chú dùng AI

Claude Code (Sonnet 5.5) được dùng để chạy các lệnh lab, tổng hợp số từ `results/`, soạn nháp câu trả lời và memo. Mọi con số được lấy từ tệp trong `results/`. Phần pháp lý lấy từ `docs/LEGAL_NOTES.md`, chưa đối chiếu với văn bản gốc; phần suy luận (luật chọn đường theo kích thước chi nhánh, đề xuất kiến trúc, giải thích cơ chế) là nháp của AI, người nộp phải tự đọc và kiểm lại trước khi nộp.
