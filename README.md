# U-TK-MLHUI — Khai thác Top-k tập mục lợi ích cao đa tầng trên cơ sở dữ liệu không chắc chắn

Mã nguồn đồ án *"Khai thác top-k tập mục có ích lợi cao đa tầng trên cơ sở dữ liệu không chắc chắn"*
— Khoa Công nghệ Thông tin, Trường Đại học Tôn Đức Thắng.

Repo gồm **3 cài đặt Java** (không dùng thư viện ngoài), theo đúng quan hệ kế thừa lý thuyết:

```
mlTKO ──(TK-MLHUI cải tiến hiệu năng)──► TK-MLHUI ──(mở rộng sang dữ liệu bất định)──► U-TK-MLHUI
 tái lập bài báo nền                      tái lập bài báo nền                          thuật toán đề xuất
```

| Thuật toán | Dữ liệu | Taxonomy | Vai trò trong đồ án |
|---|---|---|---|
| **mlTKO** | chắc chắn | cây, mỗi nút 1 cha, không trọng số | Tái lập + xác thực bài báo nền (Mục 5.1, 6.1) |
| **TK-MLHUI** | chắc chắn | cây, mỗi nút 1 cha, không trọng số | Tái lập + xác thực bài báo nền (Mục 5.1, 6.1) |
| **U-TK-MLHUI** | **bất định** | **DAG đa cha, có trọng số** | **Thuật toán đề xuất** (Chương 3–6) |

U-TK-MLHUI giữ nguyên kiến trúc tìm kiếm của TK-MLHUI (chiếu + gộp giao dịch, cắt tỉa
Local/Sub-tree Utility, Strategy 1–4), nhưng mọi đại lượng được tính trên **lợi ích kỳ vọng**
thay vì lợi ích thô:

- `EU(i,T) = u(i,T) × p(i,T)` — lợi ích kỳ vọng của item lá (Định nghĩa 3.3)
- `EU(g,T) = Σ EU(c,T) × weight(c→g)` với `c` là con của `g` — cộng dồn từng tầng qua DAG có trọng số (Định nghĩa 3.4)
- `EU(X) = Σ_T Σ_{i∈X} EU(i,T)` — lợi ích kỳ vọng của tập mục (Định nghĩa 3.5–3.6)

---

## Mục lục

1. [Cấu trúc thư mục](#1-cấu-trúc-thư-mục)
2. [Bắt đầu nhanh](#2-bắt-đầu-nhanh)
3. [Bộ dữ liệu](#3-bộ-dữ-liệu)
4. [Định dạng input](#4-định-dạng-input)
5. [Cách chạy từng thuật toán](#5-cách-chạy-từng-thuật-toán)
6. [Output](#6-output)
7. [Lưu ý khi chạy](#7-lưu-ý-khi-chạy)
8. [Tài liệu tham khảo](#8-tài-liệu-tham-khảo)

---

## 1. Cấu trúc thư mục

```
.
├── src/
│   ├── mltko/        # mlTKO        — MlTKOAlgorithm.java, Main.java, ...
│   ├── tkmlhui/      # TK-MLHUI     — TKMLHUIAlgo.java, Taxonomy.java, Main.java, ...
│   └── utkmlhui/     # U-TK-MLHUI   — UTKMLHUIAlgo.java, Taxonomy.java, Main.java, ...
├── input/            # các bộ dữ liệu (xem Mục 3)
├── output/           # kết quả chạy mẫu
└── Khai thác Top-k Đa Tầng trên Dữ liệu Không Chắc Chắn (1).pptx   # slide bảo vệ
```

Các file chính của U-TK-MLHUI:

| File | Nội dung |
|---|---|
| `UTKMLHUIAlgo.java` | Thuật toán chính: Strategy 1–4, cận Elu/Esu, hàm `search()` (Bổ đề A mở rộng, Property 4′–8′) |
| `Taxonomy.java` | DAG đa cha có trọng số; `computeTransactionEU()` cộng dồn EU từng tầng (Định nghĩa 3.1–3.4) |
| `Main.java` | Đọc tham số dòng lệnh, nạp dữ liệu, ghi output |
| `Item.java`, `Transaction.java` | Cấu trúc dữ liệu |
| `MemoryLogger.java` | Đo bộ nhớ đỉnh |

---

## 2. Bắt đầu nhanh

Yêu cầu: **JDK 8 trở lên** (đã kiểm tra với OpenJDK 21).

Chạy các lệnh sau từ **thư mục gốc của repo**:

```bash
# 1. Biên dịch cả 3 thuật toán vào thư mục out/
javac -encoding UTF-8 -d out src/mltko/*.java src/tkmlhui/*.java src/utkmlhui/*.java

# 2. Chạy thử TK-MLHUI trên chess (vài giây)
java -cp out tkmlhui.Main input/chess output 10 full

# 3. Chạy U-TK-MLHUI trên dữ liệu ngôn ngữ Anh–Việt 128k, top-10
java -Xmx6g -cp out utkmlhui.Main "input/128k_data_lấy 2 lemma của left" output 10 full
```

Kết quả nằm trong `output/`. Ví dụ top-5 của lệnh thứ 3:

```
Rank  Expected Utility (EU)  Pattern (id:name)
1     98610.077171           {18547:thought* [lemma], 18795:think* [lemma]}
2     91886.062723           {9440:thought, 9465:think}
3     76976.003311           {18731:life* [lemma], 18786:live* [lemma]}
4     75611.344055           {19001:lot* [lemma], 18679:many* [lemma], 18540:much* [lemma], 18451:more* [lemma]}
5     75610.701179           {9650:lot, 9318:many, 9176:much, 9090:more}
```

> Trên Linux/macOS, nếu gặp lỗi `InvalidPathException` với tên thư mục tiếng Việt, xem [Mục 7](#7-lưu-ý-khi-chạy).

---

## 3. Bộ dữ liệu

### Dữ liệu chắc chắn — dùng cho mlTKO và TK-MLHUI

| Thư mục | Số giao dịch | `k.txt` | Ghi chú |
|---|---:|---:|---|
| `input/chess` | 3.196 | 100 | benchmark chuẩn |
| `input/fruithut` | 181.970 | 1000 | benchmark chuẩn |
| `input/accidents` | 340.183 | 1000 | benchmark chuẩn, không có `name.txt` |

### Dữ liệu bất định — dùng cho U-TK-MLHUI

Đây là dữ liệu ngôn ngữ song ngữ Anh–Việt, taxonomy 3 tầng:

```
lemma tiếng Anh  (vd: think* [lemma])
      ▲  weight
biến thể hình thái tiếng Anh  (vd: thought, thinking)
      ▲  weight = xác suất dịch từ word alignment
từ tiếng Việt  (item lá, vd: suy_nghĩ)
```

Mỗi giao dịch là một câu tiếng Việt. Item lá là các từ tiếng Việt đã tách từ. Sự không chắc chắn
nằm ở **trọng số cạnh** của taxonomy, tức là xác suất một từ Việt được dịch sang một biến thể tiếng Anh.

| Thư mục | Số giao dịch | `k.txt` | Ghi chú |
|---|---:|---:|---|
| `input/128k_data_lấy 2 lemma của left` | 125.830 | 10 | 9.024 lá · 9.363 biến thể · 8.004 lemma |
| `input/150k_mtet_lấy 2 lemma của left` | 107.887 | 10 | từ corpus mtet |
| `input/250k_mtet_lấy 2 lemma của left` | 181.605 | 10 | từ corpus mtet |
| `input/150k_mtet_lấy 2_fix` | 112.248 | 10 | bản đã sửa lỗi tiền xử lý (*) |
| `input/fix_2` | 112.248 | 10 | bản đã sửa lỗi tiền xử lý (*) |

(*) Bản `fix` sửa hai lỗi ở notebook tiền xử lý: dấu câu dính cuối từ tiếng Anh chưa được tách,
và cạnh thừa khi biến thể trùng chữ với chính lemma của nó.

Trong mỗi thư mục dữ liệu ngôn ngữ còn có:

- `*.ipynb`: notebook (Colab) sinh ra bộ dữ liệu đó từ corpus song ngữ.
- `thông số.txt`: thống kê của bộ dữ liệu.
- `uncertain_dataset_output (1).zip`: bản nén toàn bộ output của notebook.

---

## 4. Định dạng input

Mỗi bộ dữ liệu là một thư mục chứa các file sau:

| File | Định dạng | Dùng bởi |
|---|---|---|
| `name.txt` | `@ITEM=id=ten_item` | cả 3 (tuỳ chọn, chỉ để hiển thị tên) |
| `k.txt` | một số nguyên | cả 3 (tuỳ chọn, mặc định k = 10) |
| `taxonomy.txt` | `child_id,parent_id` | mlTKO, TK-MLHUI |
| `taxonomy.txt` | `child_id,parent_id,weight` | U-TK-MLHUI |
| `utility.txt` | `items : TU : utilities` | mlTKO, TK-MLHUI |
| `utility_probability.txt` | `items : TWU : utilities : probabilities` | U-TK-MLHUI |

**Ví dụ**

```
# name.txt
@ITEM=1=khoa_học
@ITEM=18391=headline* [lemma]

# taxonomy.txt (U-TK-MLHUI) — item 1 có 2 cha, mỗi dòng là 1 cạnh
1,9025,0.586758
1,9032,0.177249

# utility_probability.txt — chỉ liệt kê item lá
1 2 3 4 : 410.7261 : 83.0175 101.5926 100.796 125.32 : 1.0 1.0 1.0 1.0
```

**Riêng với U-TK-MLHUI:**

- Taxonomy là **DAG đa cha** (Định nghĩa 3.1): một `child_id` có thể xuất hiện trên nhiều dòng.
  Đây là thiết kế có chủ đích, không phải dữ liệu trùng.
- `weight` phải nằm trong `(0, 1]`, nếu không chương trình dừng ngay và báo lỗi.
  Dòng chỉ có 2 cột vẫn được chấp nhận, khi đó weight mặc định là 1.0.
- Với dữ liệu ngôn ngữ hiện tại, cột `probabilities` luôn bằng 1.0, vì sự bất định đã chuyển
  sang trọng số taxonomy (Định nghĩa 3.2). Xác suất phải nằm trong `(0, 1]`.
- Cột `TWU` chỉ mang tính tham khảo. Thuật toán luôn tự tính lại EGTWU từ EU.
- **Định dạng cũ** (vẫn hỗ trợ khi không có `utility_probability.txt`): dùng cặp `utility.txt`
  (`items : TWU : utilities`) và `probability.txt` (`items : probabilities`). Hai file phải
  có cùng số dòng, cùng thứ tự item trên từng dòng.

---

## 5. Cách chạy từng thuật toán

Mọi lệnh đều chạy từ thư mục gốc, sau khi đã biên dịch như ở [Mục 2](#2-bắt-đầu-nhanh).

### 5.1. U-TK-MLHUI

```bash
java -cp out utkmlhui.Main <dataset_dir> [output_dir] [k] [variant] [--debug] [--min-size N] [prob_file.txt]
```

| Tham số | Ý nghĩa | Mặc định |
|---|---|---|
| `dataset_dir` | thư mục dữ liệu | `input/sample` |
| `output_dir` | thư mục ghi kết quả (tự tạo nếu chưa có) | `output` |
| `k` | số mẫu top-k | đọc `k.txt`, nếu không có thì 10 |
| `variant` | `full` \| `wo-elu` \| `wo-esu` \| `wo-merge` \| `wo-threshold-raising` \| `all` | `full` |
| `--debug` | ghi thêm file trace chi tiết từng bước | tắt |
| `--min-size N` | kích thước tập mục tối thiểu được đưa vào top-k | **2** |
| `prob_file.txt` | (định dạng cũ) tên file xác suất khác `probability.txt` | `probability.txt` |

`dataset_dir`, `output_dir`, `k` là tham số theo vị trí. `variant` và các cờ có thể đặt ở bất kỳ đâu.
Tên biến thể không phân biệt hoa thường, `-` và `_` dùng thay cho nhau được.

**Các biến thể ablation (Mục 5.3 báo cáo):**

| Biến thể | Tắt thành phần nào so với bản đầy đủ | Ghi chú |
|---|---|---|
| `full` (A) | — | bản đầy đủ |
| `wo-elu` (B) | cận Elu (cắt tỉa Sec) | |
| `wo-esu` (C) | cận Esu (cắt tỉa Pri) | |
| `wo-merge` (D) | Strategy 4: gộp giao dịch trước khi khai thác | |
| `wo-threshold-raising` (E) | Strategy 1&2 (minU khởi tạo cao) và Strategy 3 (nâng minU động) | có trong code, **không dùng** trên dữ liệu thật vì quá chậm |
| `all` | — | chạy lần lượt cả 5 biến thể trong một lệnh |

Tắt một thành phần cắt tỉa chỉ làm thay đổi hiệu năng, **không được** làm thay đổi tập top-k cuối cùng.

**Vì sao mặc định `--min-size 2`:** với dữ liệu ngôn ngữ, tập mục 1 phần tử chỉ là một từ đơn lẻ,
không thể hiện sự đồng xuất hiện nên bị loại khỏi top-k. Việc lọc diễn ra ngay trong quá trình
tìm kiếm (ảnh hưởng cả cách tính `minU` khởi tạo), không phải lọc lại ở output. Dùng `--min-size 1`
để quay về hành vi gốc, ví dụ khi đối chiếu với brute-force trên dữ liệu nhỏ.

**Ví dụ:**

```bash
java -Xmx6g -cp out utkmlhui.Main "input/128k_data_lấy 2 lemma của left" output 10 full
java -Xmx6g -cp out utkmlhui.Main "input/128k_data_lấy 2 lemma của left" output 50 wo-elu
java -Xmx6g -cp out utkmlhui.Main input/fix_2 output 10 --debug wo-merge
java -Xmx6g -cp out utkmlhui.Main input/fix_2 output 10 full --min-size 1
```

### 5.2. TK-MLHUI

```bash
java -cp out tkmlhui.Main <dataset_dir> [output_dir] [k] [variant] [--debug]
```

| Tham số | Ý nghĩa | Mặc định |
|---|---|---|
| `dataset_dir` | thư mục dữ liệu | `input/sample` |
| `output_dir` | thư mục ghi kết quả | `output` |
| `k` | số mẫu top-k | đọc `k.txt`, nếu không có thì 10 |
| `variant` | `full` \| `wo-merge` \| `wo-all` \| `all` | `full` |
| `--debug` | ghi thêm file trace chi tiết | tắt |

| Biến thể | Tắt thành phần nào so với bản đầy đủ | Ghi chú |
|---|---|---|
| `full` | — | Strategy 1–4 đều bật |
| `wo-merge` | Strategy 4 (gộp giao dịch) | **có dùng** trong đồ án |
| `wo-all` | Strategy 2, 3, 4, chỉ giữ Strategy 1 | có trong code, **không dùng** trong đồ án |

```bash
java -cp out tkmlhui.Main input/fruithut output 100 all
java -cp out tkmlhui.Main input/chess output 10 --debug wo-merge
```

### 5.3. mlTKO

```bash
java -cp out mltko.Main [data_folder] [k_file] [output_dir] [variant]
```

Cả 4 tham số đều theo vị trí. Nếu bỏ trống `data_folder`, chương trình sẽ hỏi lại khi chạy.

| Tham số | Ý nghĩa | Mặc định |
|---|---|---|
| `data_folder` | thư mục dữ liệu | hỏi khi chạy |
| `k_file` | file chứa k; tìm theo thứ tự: đường dẫn đã cho → `<data_folder>/k.txt` → k = 10 | `k.txt` |
| `output_dir` | thư mục ghi kết quả | `output` |
| `variant` | `mltko` \| `mltko-nop` \| `mltko-wo-merge` \| `all` | `all` |

| Biến thể | EUCP | Merge | Ghi chú |
|---|---|---|---|
| `mltko` | bật | bật | bản đầy đủ của bài báo |
| `mltko-nop` | **tắt** | bật | ablation gốc trong bài báo mlTKO |
| `mltko-wo-merge` | bật | **tắt** | biến thể bổ sung, không có trong bài báo gốc |

Khi chạy từ 2 biến thể trở lên, `output_ablation_summary.txt` tự kiểm tra các biến thể có cho
cùng một tập top-k hay không.

```bash
java -cp out mltko.Main input/fruithut k.txt output all
java -cp out mltko.Main input/chess k.txt output mltko-nop
```

---

## 6. Output

Tất cả được ghi vào `output_dir`. Trong tên file, `<variant>` viết thường và dùng dấu `_`,
ví dụ `output_topk_patterns_utkmlhui_wo_merge.txt`.

| File | Thuật toán | Khi nào được ghi |
|---|---|---|
| `output_topk_patterns_utkmlhui_<variant>.txt` | U-TK-MLHUI | mỗi biến thể |
| `output_topk_patterns_tkmlhui_<variant>.txt` | TK-MLHUI | mỗi biến thể |
| `output_topk_patterns_<variant>.txt` | mlTKO | mỗi biến thể |
| `output_mu_threshold_log_utkmlhui.txt` | U-TK-MLHUI | chỉ khi chạy `full` |
| `output_mu_threshold_log_tkmlhui.txt` | TK-MLHUI | chỉ khi chạy `full` |
| `output_mu_threshold_log_<variant>.txt` | mlTKO | mỗi biến thể |
| `output_debug_trace_<variant>.txt` | U-TK-MLHUI, TK-MLHUI | chỉ khi có `--debug` |
| `output_ablation_summary.txt`, `output_level_debug.txt` | mlTKO | mỗi lần chạy |
| `output_performance.txt` | **cả 3** | mỗi lần chạy |

**`output_performance.txt`** được cả 3 thuật toán dùng chung. Mỗi lần chạy **nối thêm** một dòng,
không ghi đè, nên chạy cả 3 thuật toán xong chỉ cần mở file này là so sánh được:

```
Variant              | k      | Dataset                        | Execution Time | Peak Memory | Candidates | Scanned Lists
TK-MLHUI             | 10     | chess                          | 338 ms         | 58.61 MB    | 542        | 3990
mltko                | 100    | chess                          | 8770 ms        | 312.19 MB   | 139722     | 139613
U-TK-MLHUI           | 10     | 128k_data_lấy 2 lemma của left | 400125 ms      | 743.56 MB   | 10999      | 1551880
```

Muốn bảng sạch cho một đợt thí nghiệm mới thì xoá file này hoặc chọn `output_dir` khác.

Trong file top-k của U-TK-MLHUI, tên item có hậu tố `* [lemma]` là item tầng lemma.
Tên không có hậu tố là biến thể hoặc từ tiếng Việt.

---

## 7. Lưu ý khi chạy

- **Tên thư mục tiếng Việt (Linux/macOS):** nếu gặp `java.nio.file.InvalidPathException`,
  locale của máy chưa phải UTF-8. Chạy `export LC_ALL=C.UTF-8` trước lệnh `java`, hoặc đổi tên
  thư mục dữ liệu sang không dấu.
- **Bộ nhớ:** dữ liệu ngôn ngữ cần heap lớn, nên dùng `-Xmx6g` trở lên.
- **Thời gian:** U-TK-MLHUI trên bộ 128k với k = 10 mất khoảng 6–7 phút trên một CPU. Bộ 250k và k lớn
  sẽ lâu hơn đáng kể. Biến thể `wo-threshold-raising` chậm hơn rất nhiều, không nên chạy trên dữ liệu thật.
- **`all`:** mỗi biến thể được nạp lại dữ liệu từ đầu, nên không có trạng thái nào (heap, minU, log)
  bị chia sẻ giữa các lần chạy.
- **Mặc định `input/sample`:** thư mục này không có sẵn trong repo, nên luôn truyền `dataset_dir`.

---

## 8. Tài liệu tham khảo

- Nguyen, Tung, Vo. *Mining top-k multi-level high utility itemsets.*
  Knowledge-Based Systems, Vol. 316, 2025. — **TK-MLHUI**
- Le, Nguyen, Nguyen, Kozierkiewicz, Tung. *Extracting Top-k High Utility Patterns from
  Multi-level Transaction Databases.* ACIIDS 2023. — **mlTKO**
- V. S. Tseng, C.-W. Wu, P. Fournier-Viger, P. S. Yu. *Efficient Algorithms for Mining
  Top-K High Utility Itemsets.* IEEE TKDE, 2016. — TKO, chiến lược nâng ngưỡng
- P. Fournier-Viger et al. *FHM: Faster High-Utility Itemset Mining using Estimated Utility
  Co-occurrence Pruning.* ISMIS 2014. — EUCS / EUCP
- M. Liu, J. Qu. *Mining High Utility Itemsets without Candidate Generation.* CIKM 2012. — utility-list

---

**Nhóm thực hiện:** Phạm Văn Minh Khang · Lê Ngọc Huy
**Giảng viên hướng dẫn:** TS. Nguyễn Chí Thiện
Khoa Công nghệ Thông tin — Trường Đại học Tôn Đức Thắng
