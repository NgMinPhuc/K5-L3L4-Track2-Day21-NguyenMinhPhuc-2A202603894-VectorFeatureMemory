# Báo cáo Lab 21 — Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Họ tên:** NguyenMinhPhuc · **MSSV và mã học viên:** 2A202603894

**Máy đo:** Intel Core i5-8257U, 4 lõi vật lý / 8 luồng, RAM 8 GiB, macOS 15.7.9. Docker báo 6 CPU ảo. Dùng `compose.yaml` với `compose.small.yaml`, mỗi dịch vụ được ghim 2 CPU.

## Phần A: Ngân sách SLO

**A1.** Ngân sách thiết kế giả định cho luồng duyệt thẻ:

| Bước | ms | Lý do phân bổ |
|---|---:|---|
| Mạng, tiếp nhận và xác thực | 20 | Dự phòng dao động đường truyền |
| Tra giao dịch tương tự | 25 | Giữ ngân sách cho quyết định phía sau |
| Rule engine và model | 25 | Tính đặc trưng và chấm điểm |
| Ra quyết định, ghi log và trả kết quả | 20 | Hoàn tất đường xử lý đồng bộ |
| Dự phòng | 10 | Hấp thụ biến động giữa các bước |

p99 phản ánh trải nghiệm của các giao dịch chậm mà trung bình dễ che khuất. Cần đo p99 toàn luồng riêng vì các phân vị thành phần không cộng trực tiếp.

**A2.** Exact trên 70.119 giao dịch PaySim có p50 **17,393 ms** và p99 **48,983 ms** (`results/fraud.csv`, `index=none`). Theo mô hình chi phí quét tuyến tính, giữ nguyên phần cứng và tải, ngưỡng 25 ms tương ứng khoảng **35.800 dòng**. Đây là ước lượng kiểm thử, phụ thuộc cache, chi phí cố định và khả năng lọc trước. Ở quy mô đã đo cần kiểm thử ANN hoặc cách giảm tập quét nếu muốn giữ SLO.

**A3.** Với HNSW `ef_search=40`, vùng đầu gối nằm khoảng 4–8 client. QPS tăng từ 641,6 lên 783,2 rồi giảm còn 604,4 ở 16 client, khi p99 tăng lên 70,60 ms. Ở 1/2/4 client, `L` là 0,99/2,00/4,00, khớp số client trong closed loop. p99 tốt nhất của ramp là 27,98 ms ở 4 client, nên chưa có QPS mỗi replica đạt ngưỡng để áp dụng `ceil(2000 / QPS_mỗi_replica_đạt_SLO)`. Cần đo lại ở cấu hình hoặc tải thấp hơn để xác định mẫu số. Nguồn: `results/ramp.csv`, `results/ramp.png`.

## Phần B: Index, recall và hiệu quả bắt gian lận

**B1.** Các điểm đầu tiên vượt recall 0,90 có số tải hợp lệ, QPS ở 8 client. Dung lượng PostgreSQL là kích thước index, Qdrant là dung lượng đĩa collection. Nguồn: `results/sweep.csv`, `results/pareto.png`.

| Engine | opt | Build (s) | Dung lượng (MB) | RAM (MB) | set | Recall | QPS |
| --- | --- | --- | --- | --- | --- | --- | --- |
| pg-hnsw | mặc định | 165.1 | 371.1 | 878.5 | ef_search=20 | 0.9056 | 1123.5 |
| pg-vchordrq | mặc định | 128.4 | 394.4 | 895.9 | probes=10 | 0.9045 | 584.6 |
| qd-int8 | mặc định | 231.3 | 402.0 | 320.9 | ef=32 | 0.9051 | 665.4 |

VectorChord build 128,4 s so với 165,1 s của HNSW, nhanh khoảng 1,29 lần theo tỷ số thời gian. Ở hai điểm cùng xấp xỉ recall 0,90, nó đạt 584,6 QPS so với 1.123,5 QPS của lượt HNSW đầu, với index lớn hơn trong lần đo này. `halfvec` chưa được đo. Biểu diễn float16 giảm một nửa số byte thành phần vector về lý thuyết, có thể giảm áp lực bộ nhớ, còn mức giảm index và thay đổi QPS cần đo riêng.

**B1b. IVF-PQ.** Tại `nprobe=64`, mã 96 byte đạt recall 0,6069 với xếp hạng PQ và 0,9080 với `refine=4`. Với mã 48 byte, recall PQ tại cùng điểm là 0,4660. Từ `nprobe=32` lên 64, recall của mã 96 byte chỉ tăng 0,6045 → 0,6069, cho thấy lợi ích từ việc mở thêm danh sách đã nhỏ trong vùng đo. Mức tăng khi chấm lại cùng `nprobe` cho thấy sai số xếp hạng từ PQ góp phần đáng kể. Sweep chưa quét hết 300 danh sách nên vẫn còn khả năng bỏ sót do IVF.

Index nén giảm từ 10,3 MB xuống 6,0 MB khi đổi mã 96 → 48 byte. Bộ vector gốc để chấm lại chiếm 278,3 MB ở cấu hình cuối. PQ giảm phần dữ liệu cần duyệt và chi phí tính khoảng cách ở vòng đầu. Nếu giữ vector gốc, cần tính cả vùng lưu đó vào ngân sách bộ nhớ. FAISS IVF-PQ mã hóa từng đoạn con bằng chỉ số centroid. VectorChord dùng IVF với mã RaBitQ, còn Qdrant INT8 lượng tử hóa vô hướng trên đồ thị HNSW. Faiss chạy trong tiến trình, nên QPS chỉ là cận trên và không so trực tiếp với dịch vụ qua mạng. Nguồn: `results/sweep.csv`, các dòng `faiss-ivfpq`, và `results/state.json`, mục `faiss`.

**B2.** Ba lần đo `pg-hnsw ef_search=20` đạt 1.123,5 / 1.013,1 / 938,9 QPS, cùng recall 0,9056 ở độ chính xác ghi trong CSV. Biên độ QPS là 184,6, khoảng 18% trung bình. Chênh lệch cùng cỡ biên độ này cần lặp thêm trong điều kiện giống nhau trước khi kết luận. Nguồn: `results/sweep.csv`, ba dòng cùng tham số.

**B3.** Các dòng đối chiếu chính trên PaySim, gồm cả hai lần build HNSW. Nguồn: `results/fraud.csv`, định danh bằng giờ đo và tham số.

| Giờ | Index | Build | Tham số | Recall | Fill | Catch@1% | AUC | p99 ms |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 15:46:08 | none |  | exact | 1.0 | 1.0 | 0.8915 | 0.9796 | 48.983 |
| 16:23:05 | hnsw | m=16,ef_construction=64 | hnsw.ef_search=5 | 0.4932 | 0.5006 | 0.8869 | 0.9681 | 24.813 |
| 16:23:44 | hnsw | m=16,ef_construction=64 | hnsw.ef_search=20 | 0.9849 | 1.0 | 0.8862 | 0.9789 | 4.59 |
| 16:25:22 | hnsw | m=4,ef_construction=16 | hnsw.ef_search=5 | 0.4582 | 0.5004 | 0.8575 | 0.9603 | 6.034 |
| 16:25:59 | hnsw | m=4,ef_construction=16 | hnsw.ef_search=20 | 0.8894 | 1.0 | 0.8696 | 0.9753 | 4.713 |
| 16:29:18 | hnsw | m=16,ef_construction=64 | hnsw.ef_search=5 | 0.4609 | 0.5005 | 0.8506 | 0.9611 | 12.23 |
| 16:30:00 | hnsw | m=16,ef_construction=64 | hnsw.ef_search=20 | 0.9291 | 1.0 | 0.8522 | 0.9755 | 5.5 |
| 16:32:01 | hnsw | m=4,ef_construction=16 | hnsw.ef_search=5 | 0.4541 | 0.5005 | 0.8787 | 0.9667 | 4.178 |
| 16:32:33 | hnsw | m=4,ef_construction=16 | hnsw.ef_search=20 | 0.817 | 1.0 | 0.8825 | 0.977 | 3.219 |
| 16:33:55 | ivfflat | lists=265 | ivfflat.probes=1 | 0.8774 | 0.9999 | 0.8922 | 0.9788 | 16.621 |
| 16:34:14 | ivfflat | lists=265 | ivfflat.probes=2 | 0.9784 | 1.0 | 0.892 | 0.9791 | 4.337 |
| 16:36:11 | ivfflat | lists=265 | ivfflat.probes=32 | 1.0 | 1.0 | 0.8915 | 0.9796 | 15.875 |

- **B3a.** `ef_search=5` với k=10 trả trung bình khoảng 5 hàng. Tập ứng viên quá nhỏ, truy vấn vẫn hoàn tất. Theo dõi tỷ lệ truy vấn có số kết quả dưới k cùng phân bố fill theo bộ lọc.
- **B3b.** So với exact, `m=16, ef_search=5` giảm recall 50,68–53,91 điểm phần trăm nhưng catch giảm 0,46–4,09 điểm. Với `m=4` ở cùng ef, recall giảm 54,18–54,59 điểm và catch giảm 1,28–3,40 điểm. Các khoảng catch chồng nhau giữa những lần build. Recall đếm hàng xóm khôi phục, còn điểm gian lận phụ thuộc nhãn và trọng số khoảng cách của các hàng xóm đó. Nên theo dõi cả recall và catch ở FPR cố định.
- **B3c.** HNSW `m=16, ef_search=20` đo p99 4,590–5,500 ms so với exact 48,983 ms trên PaySim. Nếu exact đạt ngân sách ở tải thấp, ANN còn có thể tạo dư địa cho tải song song hoặc tăng dữ liệu. Ở 100 triệu giao dịch, chi phí quét tăng theo số vector, còn cache và I/O có thể làm ngoại suy tuyến tính lệch đáng kể.
- **B3d.** Nếu mẫu gian lận mới khác mẫu cũ, hàng xóm lịch sử có thể kém đại diện và catch suy giảm. SLO độ tươi giới hạn thời gian hồ sơ mới vắng mặt. Cần đo catch theo cửa sổ thời gian để xác nhận độ trôi.

## Phần C: Lọc theo chi nhánh và RLS

Số liệu 300 truy vấn mỗi chế độ, một client. Nguồn: `results/branch.csv`.

| Chi nhánh | Chế độ | Fill | Recall | p99 ms | foreign | Plan |
| --- | --- | --- | --- | --- | --- | --- |
| 1 / 0.0978 | post-filter | 0.398 | 0.3703 | 9.056 | 0 | HNSW index scan |
| 1 / 0.0978 | iterative-strict | 1.0 | 0.9177 | 17.445 | 0 | HNSW index scan |
| 1 / 0.0978 | iterative-relaxed | 1.0 | 0.923 | 5.675 | 0 | HNSW index scan |
| 1 / 0.0978 | exact-btree | 1.0 | 1.0 | 27.806 | 0 | btree bitmap + sort |
| 1 / 0.0978 | rls | 0.398 | 0.3703 | 15.517 | 0 | HNSW index scan |
| 1 / 0.0978 | rls-iterative | 1.0 | 0.9177 | 22.506 | 0 | HNSW index scan |
| 1 / 0.0978 | qdrant | 1.0 | 1.0 | 9.97 | 0 | qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors |
| 18 / 0.0104 | post-filter | 0.043 | 0.0423 | 2.18 | 0 | HNSW index scan |
| 18 / 0.0104 | iterative-strict | 1.0 | 0.8983 | 15.146 | 0 | HNSW index scan |
| 18 / 0.0104 | iterative-relaxed | 1.0 | 0.9333 | 17.065 | 0 | HNSW index scan |
| 18 / 0.0104 | exact-btree | 1.0 | 1.0 | 30.717 | 0 | btree bitmap + sort |
| 18 / 0.0104 | rls | 0.043 | 0.0423 | 13.669 | 0 | HNSW index scan |
| 18 / 0.0104 | rls-iterative | 1.0 | 0.8983 | 35.566 | 0 | HNSW index scan |
| 18 / 0.0104 | qdrant | 1.0 | 1.0 | 19.572 | 0 | qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560 vectors |
| 95 / 0.002 | post-filter | 1.0 | 1.0 | 6.18 | 0 | btree bitmap + sort |
| 95 / 0.002 | iterative-strict | 1.0 | 1.0 | 6.533 | 0 | btree bitmap + sort |
| 95 / 0.002 | iterative-relaxed | 1.0 | 1.0 | 7.405 | 0 | btree bitmap + sort |
| 95 / 0.002 | exact-btree | 1.0 | 1.0 | 4.059 | 0 | btree bitmap + sort |
| 95 / 0.002 | rls | 1.0 | 1.0 | 9.893 | 0 | btree bitmap + sort |
| 95 / 0.002 | rls-iterative | 1.0 | 1.0 | 18.436 | 0 | btree bitmap + sort |
| 95 / 0.002 | qdrant | 1.0 | 1.0 | 16.131 | 0 | qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560 vectors |

- **C1.** Với k=10, 40 ứng viên và tỷ lệ chi nhánh 9,781% / 1,036% / 0,199%, fill theo mô hình ứng viên phân bố đều lần lượt khoảng 0,391 / 0,041 / 0,008. Post-filter và RLS đo khoảng 0,40 / 0,04 / 1,00. Ở nhánh nhỏ nhất planner chuyển sang btree và sort chính xác. Ở nhánh 1%, truy vấn trung bình chỉ trả khoảng 0,4 hàng dù foreign_rows bằng 0.
- **C2.** Nhánh 0,199% dùng btree bitmap + sort, recall 1,0000. Exact-btree ở nhánh 9,781% có p99 27,81 ms. Cân nhắc exact theo số ứng viên khớp và p99 đã đo, dùng ANN có iterative scan khi quét tập khớp quá đắt.
- **C3.** Ở nhánh 1,036%, strict và relaxed cùng đủ fill, lần lượt recall 0,8983 và 0,9333 với p99 khoảng 15,15 và 17,07 ms. Sắp xếp lại sau CTE materialized để kết quả relaxed được trả theo thứ tự khoảng cách. Chênh lệch p99 nhỏ cần đo lại trước khi chọn.
- **C4.** Cả tám phép thử khớp kỳ vọng. Nguồn: `results/leak-20261207-164434.json`.

| Phép thử | Dòng thấy | Dòng khác | Ý nghĩa |
| --- | --- | --- | --- |
| analyst + SET LOCAL branch | 1864 | 0 | đường an toàn |
| analyst, quên đặt branch | 0 | 0 | fail-closed: không có ngữ cảnh -> 0 dòng |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection |
| view của superuser (security_invoker=false) | 180000 | 178136 | view chạy bằng quyền owner -> bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | sửa: view chạy bằng quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | hàm chạy bằng quyền owner -> top-k toàn ngân hàng |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180000 | 178136 | đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit |

  CI dùng hàng mồi khác chi nhánh: tái sử dụng cùng connection và xác nhận request thiếu ngữ cảnh trả rỗng sau khi chuyển sang `SET LOCAL`; truy vấn view với `security_invoker=true` dưới role ứng dụng và kiểm foreign_rows=0; gọi hàm `SECURITY INVOKER` khi hàng mồi là hàng gần nhất và kiểm nó vắng mặt; kiểm role phục vụ và các role nó có thể nhận đều không có `BYPASSRLS`, cô lập tài khoản ETL và kiểm bằng truy vấn end-to-end.
- **C5.** Qdrant ghi HNSW lọc ở tập khớp 17.605 điểm và exact qua payload index ở 1.864/358 điểm, so với ngưỡng ghi trong plan khoảng 2.560. Gateway xác thực chi nhánh, tự chèn filter và từ chối request thiếu ngữ cảnh. Chỉ gateway có quyền gọi Qdrant. Chi phí gồm hop mạng, vận hành gateway và kiểm thử các đường truy cập.

## Phần D: Race giờ cao điểm

Lượt chính thức của `2A202603894` dùng `pg-hnsw`, build mặc định, `ef_search=20`. QPS **1.047,2**, recall **0,9057**, p99 **66,98 ms**, 0 lỗi và 0 ghost hit. `insert_lag_p99_s` **45,939**, `erasure_lag_p99_s` **46,002**, `write_ratio` **0,554**. Trượt p99, độ tươi và tỷ lệ ghi/xóa, điểm đua 0. Nguồn: `results/leaderboard.csv` và `results/race-2A202603894-pg-hnsw-20261207-175027.json`.

1. Exact PaySim có p99 48,983 ms, nên đo ANN để thử giảm chi phí truy hồi (`fraud.csv`, exact).
2. Ramp `ef_search=40` có p99 70,60 ms ở 16 client, cho thấy cần thử mức duyệt ứng viên thấp hơn (`ramp.csv`).
3. `ef_search=20` vượt recall 0,90 và đo 938,9–1.123,5 QPS ở 8 client (`sweep.csv`).
4. PaySim ở `ef_search=20` có catch@1% từ 0,8522 đến 0,8862 qua hai build, nên recall trên Cohere cần đi kèm bằng chứng nghiệp vụ (`fraud.csv`).
5. RLS thường chỉ fill 0,04 tại nhánh 1% còn RLS iterative đạt fill 1,00, nên cấu hình khi có lọc phải kiểm riêng (`branch.csv`).

## Phần E: Memo kiến trúc cho hội đồng rủi ro

**Đề xuất thử nghiệm pgvector trên Postgres hiện có**, tận dụng RLS và quy trình vận hành. Chưa đủ bằng chứng để đưa vào đường duyệt thẻ đồng bộ. Sweep HNSW ở 8 client đạt 1.123,5 QPS, recall 0,9056 và p99 20,88 ms trong lượt đầu. Race có ghi/xóa lên 66,98 ms. Catch@1% PaySim tại cùng ef là 0,8522–0,8862. Nhánh 1% có fill 0,04 với RLS thường và 1,00 với RLS iterative. Nguồn: `results/sweep.csv`, `leaderboard.csv`, `fraud.csv`, `branch.csv` trong `results/`.

**Cô lập.** Dùng role ứng dụng quyền tối thiểu, ngữ cảnh chi nhánh theo transaction và RLS fail-closed. CI kiểm pool, view chạy quyền owner, hàm definer và BYPASSRLS. Theo dõi truy cập quản trị, các đường ngoài gateway và truy vấn thiếu kết quả.

**Xóa.** Dữ liệu giao dịch thuộc phạm vi nhạy cảm theo NĐ 356 Điều 4 khoản 1 điểm k và khoản 2. Luật 91 Điều 4 khoản 1 điểm d và Điều 14 quy định yêu cầu xóa, ngoại lệ dẫn Điều 19, biện pháp xóa an toàn và thông báo khi có lý do chính đáng không thể xóa. Xóa mọi vector theo lineage `customer_id`, kiểm ghost hit và áp lại yêu cầu xóa khi khôi phục bản sao. Race đo erasure p99 46,002 giây, còn mốc 20 ngày theo NĐ 356 Điều 5 khoản 4 áp dụng cho quy trình xử lý yêu cầu. VACUUM hoặc optimizer có thể thu hồi không gian sau xóa logic, nhưng riêng phép đo đó chưa xác nhận xóa an toàn khỏi đĩa và bản sao. Nếu có căn cứ giữ hồ sơ, tách hồ sơ khỏi index phục vụ, giới hạn truy cập và đánh giá riêng căn cứ giữ vector.

**Vận hành.** Căn cứ TT 09/2020 theo ghi chú lab, đánh giá cấp độ theo Điều 5 dựa trên yêu cầu 24/7 và quy mô khách hàng. Xử lý vector còn liên kết được với khách hàng như thông tin cá nhân, hạn chế tiếp cận và đánh giá nghĩa vụ bảo vệ khi lưu theo Điều 4 và 8. Áp dụng sao lưu, thử khôi phục, log tập trung và kiểm soát tài khoản dịch vụ theo Điều 22, 26 và 28 khi phù hợp cấp độ. Cần xác nhận phân loại chính thức và hiệu lực thông tư trước triển khai. Nếu thêm Qdrant, bổ sung phân quyền, log và sao lưu/khôi phục cho dịch vụ đó. Nguồn pháp lý: `docs/LEGAL_NOTES.md`.

**Rollback và phạm vi.** Triển khai có cờ chuyển tuyến, giữ index cũ với cùng luồng ghi/xóa, chuyển về index cũ nếu catch giảm và xác nhận bằng canary. Thời gian chuyển chưa đo, cần diễn tập. PaySim mô phỏng, Cohere chỉ đại diện độ khó, closed loop có thể đánh giá thấp đuôi độ trễ và 100K vector chưa đại diện quy mô thật.

## Ghi chú dùng AI

Codex hỗ trợ chạy phép đo theo yêu cầu, đối chiếu CSV/JSON và soạn báo cáo. Các bảng lấy từ tệp do lab sinh, các phép ngoại suy và đề xuất được ghi rõ trong nội dung. Việc học viên rà soát độc lập bản báo cáo chưa được xác nhận.
