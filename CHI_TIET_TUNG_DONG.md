# Giải Thích Chi Tiết Từng Dòng Code

## 📋 Đề Bài

Phân tích dữ liệu phim từ dataset TMDB, thực hiện các tác vụ:
1. Sắp xếp phim theo ngày phát hành
2. Lọc phim đánh giá > 7.5
3. Tìm phim doanh thu cao/thấp nhất
4. Tính tổng doanh thu
5. Top 10 phim lợi nhuận cao nhất
6. Đạo diễn/Diễn viên nhiều phim nhất
7. Thống kê theo thể loại

---

## 🔍 Phân Tích Từng Dòng Code

### **Dòng 1: `#!/bin/bash`**

```bash
#!/bin/bash
```

**Giải thích:**
- `#!` được gọi là "shebang" hoặc "hashbang"
- Chỉ định shell nào sẽ chạy script này
- `/bin/bash` là đường dẫn đến bash shell

**Tại sao chọn:**
- ✅ Bash có sẵn trên Linux/macOS
- ✅ Hỗ trợ đầy đủ các tính năng cần thiết (biến, điều kiện, vòng lặp)
- ✅ Tích hợp tốt với các công cụ Unix (awk, sort, curl)

**So sánh:**
- ❌ `#!/bin/sh`: Quá cơ bản, thiếu một số tính năng
- ❌ Không có shebang: Phải chạy `bash script.sh` thay vì `./script.sh`

---

### **Dòng 7-10: Định nghĩa màu sắc**

```bash
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'
```

**Giải thích:**
- `\033[0;32m`: ANSI escape code cho màu xanh lá
- `\033[1;33m`: Màu vàng, đậm (bold)
- `\033[0m`: Reset về màu mặc định (No Color)

**Tại sao chọn:**
- ✅ Làm output dễ đọc hơn, phân biệt các phần
- ✅ ANSI codes được hỗ trợ rộng rãi trên terminal hiện đại
- ✅ Không ảnh hưởng đến logic xử lý

**So sánh:**
- ❌ Không dùng màu: Output khó đọc, không phân biệt được các phần
- ❌ Dùng `tput`: Phức tạp hơn, không cần thiết

---

### **Dòng 13-14: Định nghĩa URL và file**

```bash
DATA_URL="https://raw.githubusercontent.com/yinghaoz1/tmdb-movie-dataset-analysis/master/tmdb-movies.csv"
DATA_FILE="tmdb-movies.csv"
```

**Giải thích:**
- Lưu URL nguồn dữ liệu và tên file vào biến
- Dùng biến để dễ thay đổi sau này

**Tại sao chọn:**
- ✅ **DRY Principle** (Don't Repeat Yourself): Không lặp lại URL nhiều lần
- ✅ Dễ bảo trì: Chỉ cần sửa một chỗ nếu URL thay đổi
- ✅ Code rõ ràng, dễ đọc

**So sánh:**
- ❌ Hard-code URL nhiều lần: Khó bảo trì, dễ sai sót

---

### **Dòng 20: Kiểm tra file tồn tại**

```bash
if [ ! -f "$DATA_FILE" ]; then
```

**Giải thích:**
- `[ ! -f "$FILE" ]`: Kiểm tra file KHÔNG tồn tại
- `-f`: Test nếu là file thông thường (regular file)

**Tại sao chọn:**
- ✅ Tránh tải lại file không cần thiết → Tiết kiệm thời gian và băng thông
- ✅ `!` = NOT operator, `-f` = file exists test
- ✅ Dùng biến `$DATA_FILE` thay vì hard-code

**So sánh:**
- ❌ Luôn tải lại: Lãng phí thời gian và băng thông
- ❌ Không kiểm tra: Có thể ghi đè file đã có

**Logic:**
```
Nếu file CHƯA có → Tải về
Nếu file ĐÃ có → Bỏ qua (dùng file cũ)
```

---

### **Dòng 21: Tải dữ liệu**

```bash
curl -k -o "$DATA_FILE" "$DATA_URL" 2>/dev/null
```

**Giải thích từng phần:**

1. **`curl`**: Command tải file từ URL
2. **`-k`**: Bỏ qua kiểm tra SSL certificate
   - Một số hệ thống có vấn đề với certificate
   - Cho phép tải từ HTTPS mà không bị lỗi
3. **`-o "$DATA_FILE"`**: Lưu output vào file (thay vì in ra màn hình)
4. **`"$DATA_URL"`**: URL cần tải
5. **`2>/dev/null`**: Chuyển hướng stderr (thông báo lỗi) vào /dev/null (ẩn đi)

**Tại sao chọn:**
- ✅ `curl` có sẵn trên hầu hết hệ thống Unix
- ✅ `-k`: Cần thiết vì một số server có certificate không hợp lệ
- ✅ `2>/dev/null`: Ẩn thông báo lỗi kỹ thuật, chỉ hiện kết quả chính

**So sánh:**
- ❌ `wget`: Không có sẵn trên macOS mặc định
- ❌ Không có `-k`: Có thể lỗi SSL trên một số hệ thống
- ❌ Không có `2>/dev/null`: Output rối với thông báo lỗi

---

### **Dòng 22: Kiểm tra exit code**

```bash
if [ $? -eq 0 ]; then
```

**Giải thích:**
- `$?`: Exit code của lệnh trước đó
- `-eq 0`: So sánh bằng 0 (thành công)
- Exit code 0 = thành công, khác 0 = lỗi

**Tại sao chọn:**
- ✅ Kiểm tra lệnh `curl` có thành công không
- ✅ Nếu lỗi → Dừng script (exit 1) thay vì tiếp tục với file lỗi
- ✅ Best practice: Luôn kiểm tra kết quả của các lệnh quan trọng

**So sánh:**
- ❌ Không kiểm tra: Script tiếp tục chạy với file lỗi → Kết quả sai

**Logic:**
```
curl tải file
↓
Nếu thành công ($? = 0) → Tiếp tục
Nếu lỗi ($? ≠ 0) → In lỗi và dừng (exit 1)
```

---

### **Dòng 32: Kiểm tra file rỗng**

```bash
if [ ! -s "$DATA_FILE" ]; then
```

**Giải thích:**
- `-s`: Test nếu file có kích thước > 0 (non-empty)
- `! -s`: File rỗng hoặc không tồn tại

**Tại sao chọn:**
- ✅ File có thể tồn tại nhưng rỗng (tải lỗi, bị cắt)
- ✅ Tránh xử lý file rỗng → Tiết kiệm thời gian và tránh lỗi
- ✅ Kiểm tra sớm → Fail fast (phát hiện lỗi sớm)

**So sánh:**
- ❌ Không kiểm tra: Script chạy với file rỗng → Kết quả sai hoặc lỗi

---

### **Dòng 38: Lấy header**

```bash
HEADER=$(head -1 "$DATA_FILE")
```

**Giải thích:**
- `head -1`: Lấy dòng đầu tiên của file
- `$(...)`: Command substitution - Lưu output vào biến

**Tại sao chọn:**
- ✅ Header chứa tên các cột → Cần để tìm vị trí cột
- ✅ `head -1` nhanh hơn đọc toàn bộ file
- ✅ Lưu vào biến để dùng nhiều lần

**So sánh:**
- ❌ Đọc toàn bộ file: Chậm, không cần thiết
- ❌ Hard-code vị trí cột: Không linh hoạt, dễ sai nếu file thay đổi

---

### **Dòng 39: Tìm vị trí cột release_date**

```bash
RELEASE_DATE_COL=$(echo "$HEADER" | awk -F',' '{for(i=1;i<=NF;i++) if($i ~ /release_date/) print i}')
```

**Phân tích từng phần:**

1. **`echo "$HEADER"`**: In header ra
2. **`|`**: Pipe - Chuyển output sang lệnh tiếp theo
3. **`awk -F','`**: 
   - `-F','`: Field separator = dấu phẩy (chia CSV thành các cột)
4. **`{for(i=1;i<=NF;i++)`**: 
   - Duyệt từ cột 1 đến cột cuối (NF = Number of Fields)
5. **`if($i ~ /release_date/)`**: 
   - `~`: Match operator (so khớp regex)
   - `/release_date/`: Pattern tìm cột có chứa "release_date"
6. **`print i`**: In số cột (1, 2, 3, ...)

**Tại sao chọn cách này:**

**Vấn đề:** File CSV có nhiều cột, vị trí có thể thay đổi. Không thể hard-code.

**Giải pháp:** Tự động tìm vị trí cột bằng cách:
- ✅ Duyệt từng cột trong header
- ✅ So khớp tên cột với pattern
- ✅ Lưu số cột vào biến

**So sánh:**

❌ **Hard-code:**
```bash
RELEASE_DATE_COL=14  # Giả sử cột 14
```
- Vấn đề: Nếu file thay đổi thứ tự cột → SAI
- Không linh hoạt

✅ **Tự động tìm (cách đã dùng):**
```bash
RELEASE_DATE_COL=$(...tìm tự động...)
```
- Linh hoạt: Tự thích ứng với mọi file có cùng cấu trúc
- Đúng: Luôn tìm đúng cột dù thứ tự thay đổi

**Ví dụ:**
```
Header: id,title,release_date,revenue,...
        ↑1   ↑2    ↑3            ↑4

→ RELEASE_DATE_COL = 3
```

---

### **Dòng 41: Tìm cột revenue với regex chính xác**

```bash
REVENUE_COL=$(echo "$HEADER" | awk -F',' '{for(i=1;i<=NF;i++) if($i ~ /^revenue$/) print i}')
```

**Khác biệt với dòng 39:**
- Dòng 39: `/release_date/` - Tìm cột có CHỨA "release_date"
- Dòng 41: `/^revenue$/` - Tìm cột có tên CHÍNH XÁC là "revenue"

**Giải thích regex:**
- `^`: Bắt đầu chuỗi
- `revenue`: Tên cột
- `$`: Kết thúc chuỗi
- `^revenue$`: Khớp chính xác "revenue", không phải "revenue_adj" hay "total_revenue"

**Tại sao chọn:**
- ✅ Tránh nhầm lẫn với các cột khác (ví dụ: "revenue_adj", "total_revenue")
- ✅ Đảm bảo tìm đúng cột cần thiết

**So sánh:**
- ❌ `/revenue/`: Có thể match "revenue_adj" → SAI
- ✅ `/^revenue$/`: Chỉ match "revenue" → ĐÚNG

---

### **Dòng 46: Tìm cột title với nhiều pattern**

```bash
TITLE_COL=$(echo "$HEADER" | awk -F',' '{for(i=1;i<=NF;i++) if($i ~ /original_title|title/) print i}')
```

**Giải thích:**
- `/original_title|title/`: Tìm cột có "original_title" HOẶC "title"
- `|`: OR operator trong regex

**Tại sao chọn:**
- ✅ Dataset có thể dùng "original_title" hoặc "title"
- ✅ Tự động thích ứng với cả hai trường hợp
- ✅ Ưu tiên "original_title" nếu có (sẽ match trước)

---

### **Dòng 50: Kiểm tra biến không rỗng**

```bash
if [ ! -z "$RELEASE_DATE_COL" ]; then
```

**Giải thích:**
- `-z "$VAR"`: Test nếu biến rỗng (zero length)
- `! -z`: NOT empty = biến có giá trị

**Tại sao chọn:**
- ✅ Tránh lỗi khi cột không tồn tại trong file
- ✅ Script vẫn chạy được dù thiếu một số cột
- ✅ Fail gracefully: In thông báo lỗi thay vì crash

**So sánh:**
- ❌ Không kiểm tra: Script lỗi khi cột không tồn tại
- ✅ Kiểm tra: Script bỏ qua phần đó, tiếp tục các phần khác

---

### **Dòng 51: Đếm số phim**

```bash
COUNT=$(tail -n +2 "$DATA_FILE" | wc -l)
```

**Giải thích:**
- `tail -n +2`: Lấy từ dòng 2 trở đi (bỏ header)
- `wc -l`: Đếm số dòng (word count - lines)

**Tại sao chọn:**
- ✅ `tail -n +2`: Nhanh, chỉ đọc phần cần thiết
- ✅ `wc -l`: Đơn giản, chính xác
- ✅ Pipeline: Kết hợp hai lệnh đơn giản

**So sánh:**
- ❌ Đọc toàn bộ file rồi trừ 1: Chậm hơn
- ❌ Dùng awk đếm: Phức tạp hơn, không cần thiết

---

### **Dòng 54: Pipeline phức tạp để sắp xếp và hiển thị**

```bash
(head -1 "$DATA_FILE"; tail -n +2 "$DATA_FILE" | sort -t',' -k${RELEASE_DATE_COL} -r) | head -6 | tail -5 | awk -F',' -v title_col="$TITLE_COL" -v date_col="$RELEASE_DATE_COL" '{printf "  - %s (%s)\n", $title_col, $date_col}'
```

**Phân tích từng bước:**

**Bước 1: `(head -1 "$DATA_FILE"; tail -n +2 "$DATA_FILE" | sort ...)`**
- `head -1`: Lấy header
- `;`: Kết thúc lệnh, chạy lệnh tiếp theo
- `tail -n +2`: Lấy data (từ dòng 2)
- `| sort -t',' -k${RELEASE_DATE_COL} -r`: 
  - `-t','`: Phân cách là dấu phẩy
  - `-k${RELEASE_DATE_COL}`: Sắp xếp theo cột số ${RELEASE_DATE_COL}
  - `-r`: Reverse (ngược lại) = từ mới đến cũ
- `()`: Nhóm lệnh, kết hợp header + data đã sort

**Bước 2: `| head -6`**
- Lấy 6 dòng đầu (1 header + 5 phim)

**Bước 3: `| tail -5`**
- Lấy 5 dòng cuối (bỏ header đi)

**Bước 4: `| awk ... '{printf "  - %s (%s)\n", $title_col, $date_col}'`**
- Định dạng output: `"  - Tên phim (Ngày)"`

**Tại sao chọn cách này:**

**Vấn đề:** Cần sắp xếp nhưng vẫn giữ header, sau đó chỉ lấy top 5.

**Giải pháp Pipeline:**
- ✅ Mỗi lệnh làm một việc nhỏ
- ✅ Kết hợp lại thành chuỗi xử lý mạnh mẽ
- ✅ Không cần file tạm

**So sánh:**

❌ **Cách 1: Dùng file tạm**
```bash
sort file > temp.txt
head -6 temp.txt > result.txt
tail -5 result.txt
```
- Chậm: Ghi file rồi đọc lại (I/O operations)
- Tốn dung lượng: Tạo file tạm

✅ **Cách 2: Pipeline (đã dùng)**
```bash
sort file | head -6 | tail -5
```
- Nhanh: Xử lý trong memory
- Không cần file tạm
- Hiệu quả hơn

**Tại sao dùng `head -6 | tail -5` thay vì `head -5`?**
- Vì cần bỏ header, nên:
  - `head -6`: Lấy 6 dòng (1 header + 5 phim)
  - `tail -5`: Bỏ header, còn 5 phim

---

### **Dòng 63: Đếm phim đánh giá > 7.5**

```bash
COUNT=$(awk -F',' -v col="$VOTE_AVG_COL" -v avg="7.5" 'NR>1 && $col > avg' "$DATA_FILE" | wc -l)
```

**Phân tích:**

1. **`awk -F','`**: Phân cách CSV bằng dấu phẩy
2. **`-v col="$VOTE_AVG_COL"`**: Truyền biến từ shell vào awk
3. **`-v avg="7.5"`**: Truyền giá trị 7.5 vào awk
4. **`NR>1`**: Number of Record > 1 (bỏ qua header)
5. **`$col > avg`**: So sánh giá trị cột với 7.5
6. **`{print}`**: In dòng nếu điều kiện đúng (mặc định)
7. **`| wc -l`**: Đếm số dòng

**Tại sao chọn AWK:**

**Vấn đề:** Cần so sánh số (7.5), không phải text.

**So sánh:**

❌ **Dùng grep:**
```bash
grep "7.5" file  # Chỉ tìm text "7.5", không so sánh số
```
- Không thể so sánh: `grep` chỉ tìm text, không hiểu số
- Không thể tìm "> 7.5"

✅ **Dùng AWK:**
```bash
awk '$col > 7.5'  # So sánh số thực
```
- Hiểu số: AWK tự động chuyển text thành số
- So sánh được: `>`, `<`, `>=`, `<=`

**Tại sao dùng `-v` để truyền biến:**
- ✅ Linh hoạt: Không hard-code số cột
- ✅ Dễ bảo trì: Chỉ cần thay biến

---

### **Dòng 66: Pipeline để tìm top 5 phim đánh giá cao**

```bash
awk -F',' -v col="$VOTE_AVG_COL" -v title_col="$TITLE_COL" 'NR>1 && $col > 0 {printf "%.2f|%s\n", $col, $title_col}' "$DATA_FILE" | sort -t'|' -k1 -rn | head -5 | awk -F'|' '{printf "  - %s (%.2f/10)\n", $2, $1}'
```

**Phân tích từng bước:**

**Bước 1: AWK - Tạo dữ liệu định dạng `điểm|tên`**
```bash
awk '... {printf "%.2f|%s\n", $col, $title_col}'
```
- `%.2f`: Định dạng số với 2 chữ số thập phân
- `|`: Separator tạm thời (không thể dùng `,` vì CSV đã dùng `,`)
- Output: `"8.50|The Shawshank Redemption"`

**Bước 2: SORT - Sắp xếp theo điểm**
```bash
sort -t'|' -k1 -rn
```
- `-t'|'`: Phân cách là `|`
- `-k1`: Sắp xếp theo cột 1 (điểm)
- `-rn`: Reverse (r) + Numeric (n) = từ cao xuống thấp

**Bước 3: HEAD - Lấy top 5**
```bash
head -5
```

**Bước 4: AWK - Định dạng output cuối**
```bash
awk -F'|' '{printf "  - %s (%.2f/10)\n", $2, $1}'
```
- `$2`: Tên phim (cột 2)
- `$1`: Điểm (cột 1)
- Output: `"  - The Shawshank Redemption (8.50/10)"`

**Tại sao dùng `|` làm separator tạm thời:**
- ✅ CSV dùng `,` → Không thể dùng `,` làm separator
- ✅ `|` ít xuất hiện trong dữ liệu → An toàn
- ✅ Dễ tách lại bằng `awk -F'|'`

**Tại sao pipeline thay vì file tạm:**
- ✅ Nhanh hơn (xử lý trong memory)
- ✅ Không tạo file rác
- ✅ Dễ đọc và debug

---

### **Dòng 75-84: Tìm phim doanh thu cao nhất**

```bash
HIGHEST=$(awk -F',' -v rev_col="$REVENUE_COL" -v title_col="$TITLE_COL" '
NR>1 && $rev_col > 0 {
    if ($rev_col > max || max == "") {
        max = $rev_col
        title = $title_col
    }
}
END {
    printf "%s|%.0f", title, max
}' "$DATA_FILE")
```

**Phân tích logic:**

**Bước 1: Duyệt từng dòng**
```bash
NR>1 && $rev_col > 0
```
- `NR>1`: Bỏ qua header
- `$rev_col > 0`: Chỉ xét doanh thu > 0 (loại bỏ dữ liệu lỗi)

**Bước 2: Tìm max**
```bash
if ($rev_col > max || max == "") {
    max = $rev_col
    title = $title_col
}
```
- `$rev_col > max`: Doanh thu hiện tại > max hiện tại
- `|| max == ""`: HOẶC max chưa có giá trị (dòng đầu tiên)
- → Cập nhật max và title

**Bước 3: END block**
```bash
END {
    printf "%s|%.0f", title, max
}
```
- Chạy SAU KHI đọc hết file
- In kết quả cuối cùng

**Tại sao dùng `|| max == ""`:**
- Dòng đầu tiên, `max` chưa có giá trị (rỗng)
- Phải gán giá trị đầu tiên để so sánh các dòng sau
- Nếu không có điều kiện này → Dòng đầu tiên sẽ bị bỏ qua

**Tại sao dùng AWK thay vì sort:**
- ✅ Chỉ cần duyệt một lần → Hiệu quả
- ✅ Sort cần đọc toàn bộ file, sắp xếp, rồi mới lấy max → Chậm hơn
- ✅ AWK tìm max trong một lần duyệt → O(n) thay vì O(n log n)

**So sánh:**

❌ **Dùng sort:**
```bash
sort -t',' -k${REVENUE_COL} -rn | head -1
```
- Chậm: Phải sắp xếp toàn bộ file
- Tốn memory: Phải load toàn bộ vào memory

✅ **Dùng AWK (đã dùng):**
```bash
awk '...tìm max trong một lần duyệt...'
```
- Nhanh: Chỉ duyệt một lần
- Tiết kiệm memory: Chỉ lưu max và title

---

### **Dòng 109: Tính tổng doanh thu**

```bash
TOTAL=$(awk -F',' -v rev_col="$REVENUE_COL" 'NR>1 {total += $rev_col} END {printf "%.0f", total}' "$DATA_FILE")
```

**Phân tích:**

1. **`NR>1`**: Bỏ qua header
2. **`{total += $rev_col}`**: Cộng dồn doanh thu vào biến `total`
3. **`END {printf "%.0f", total}`**: Sau khi đọc hết, in tổng (không có phần thập phân)

**Tại sao chọn AWK:**
- ✅ Xử lý số lớn tốt (tổng doanh thu có thể rất lớn)
- ✅ Tự động chuyển text thành số
- ✅ Đơn giản, một lệnh là xong

**So sánh:**

❌ **Dùng `bc` (calculator):**
```bash
cat file | awk '{print $col}' | paste -sd+ | bc
```
- Phức tạp: Cần nhiều lệnh
- Chậm: Nhiều I/O operations

✅ **Dùng AWK (đã dùng):**
```bash
awk '{total += $col} END {print total}'
```
- Đơn giản: Một lệnh
- Nhanh: Một lần duyệt file

---

### **Dòng 119-125: Top 10 lợi nhuận**

```bash
awk -F',' -v rev_col="$REVENUE_COL" -v budget_col="$BUDGET_COL" -v title_col="$TITLE_COL" '
NR>1 {
    profit = $rev_col - $budget_col
    if (profit > 0) {
        printf "%.0f|%s\n", profit, $title_col
    }
}' "$DATA_FILE" | sort -t'|' -k1 -rn | head -10 | awk -F'|' '{printf "  %2d. %s - $%.0f\n", NR, $2, $1}'
```

**Phân tích:**

**Bước 1: AWK - Tính lợi nhuận**
```bash
profit = $rev_col - $budget_col
if (profit > 0) {
    printf "%.0f|%s\n", profit, $title_col
}
```
- Tính: Lợi nhuận = Doanh thu - Ngân sách
- Chỉ lấy phim có lợi nhuận > 0 (loại bỏ lỗ)
- Output: `"1000000|Avatar"`

**Bước 2: SORT - Sắp xếp theo lợi nhuận**
```bash
sort -t'|' -k1 -rn
```
- Sắp xếp từ cao xuống thấp

**Bước 3: HEAD - Lấy top 10**
```bash
head -10
```

**Bước 4: AWK - Định dạng output**
```bash
awk -F'|' '{printf "  %2d. %s - $%.0f\n", NR, $2, $1}'
```
- `%2d`: Số thứ tự, 2 chữ số, căn phải
- Output: `"  1. Avatar - $1000000"`

**Tại sao tính profit trong AWK rồi mới sort:**
- ✅ AWK tính toán nhanh
- ✅ Sort chỉ sắp xếp, không tính toán
- ✅ Chia nhỏ công việc: AWK tính → Sort sắp xếp → Head lấy top

**Tại sao dùng pipeline:**
- ✅ Mỗi lệnh làm một việc
- ✅ Dễ debug: Có thể test từng bước
- ✅ Hiệu quả: Không cần file tạm

---

### **Dòng 136: Split chuỗi đạo diễn**

```bash
split($dir_col, directors, "|")
```

**Giải thích:**
- `split(string, array, separator)`: Tách chuỗi thành mảng
- `$dir_col`: Cột đạo diễn (ví dụ: `"Steven Spielberg|George Lucas"`)
- `directors`: Mảng kết quả
- `"|"`: Separator

**Ví dụ:**
```bash
Input: "A|B|C"
split(..., directors, "|")
→ directors[1] = "A"
→ directors[2] = "B"
→ directors[3] = "C"
```

**Tại sao cần split:**
- ✅ Một phim có thể có nhiều đạo diễn
- ✅ Cần tách ra để đếm từng người
- ✅ Nếu không split → Đếm sai (đếm cả chuỗi "A|B|C" như một người)

---

### **Dòng 138: Trim spaces**

```bash
gsub(/^[ \t]+|[ \t]+$/, "", directors[dir])
```

**Giải thích:**
- `gsub(pattern, replacement, string)`: Thay thế toàn bộ pattern
- `/^[ \t]+|[ \t]+$/`: 
  - `^[ \t]+`: Một hoặc nhiều space/tab ở đầu
  - `|`: HOẶC
  - `[ \t]+$`: Một hoặc nhiều space/tab ở cuối
- `""`: Thay thế bằng chuỗi rỗng (xóa đi)

**Ví dụ:**
```
Input: "  Spielberg  "
→ Output: "Spielberg"
```

**Tại sao cần trim:**
- ✅ Dữ liệu có thể có space thừa: `" Spielberg "` ≠ `"Spielberg"`
- ✅ Nếu không trim → Đếm sai (2 bản ghi khác nhau cho cùng một người)
- ✅ Đảm bảo tính nhất quán

---

### **Dòng 140: Đếm bằng mảng associative**

```bash
count[directors[dir]]++
```

**Giải thích:**
- `count[...]`: Mảng associative (hash map)
- `directors[dir]`: Tên đạo diễn (dùng làm key)
- `++`: Tăng giá trị lên 1

**Ví dụ:**
```bash
count["Spielberg"]++  # count["Spielberg"] = 1
count["Spielberg"]++  # count["Spielberg"] = 2
count["Lucas"]++      # count["Lucas"] = 1
```

**Tại sao dùng mảng associative:**
- ✅ Tự động nhóm: Cùng key → Cùng giá trị
- ✅ Không cần biết trước có bao nhiêu đạo diễn
- ✅ Hiệu quả: O(1) để truy cập và cập nhật

**So sánh:**

❌ **Dùng file tạm và sort:**
```bash
# Tách từng đạo diễn, ghi vào file
# Sort file
# Đếm bằng uniq -c
```
- Chậm: Nhiều I/O operations
- Phức tạp: Nhiều bước

✅ **Dùng mảng associative (đã dùng):**
```bash
count[name]++
```
- Nhanh: Xử lý trong memory
- Đơn giản: Một dòng code

---

### **Dòng 145-151: Tìm max trong mảng**

```bash
END {
    max = 0
    for (dir in count) {
        if (count[dir] > max) {
            max = count[dir]
            top_dir = dir
        }
    }
    printf "%s|%d", top_dir, max
}
```

**Phân tích:**

1. **`max = 0`**: Khởi tạo giá trị max
2. **`for (dir in count)`**: Duyệt tất cả key trong mảng
3. **`if (count[dir] > max)`**: So sánh với max hiện tại
4. **Cập nhật max và top_dir**: Nếu lớn hơn
5. **In kết quả**: `"Tên|Số phim"`

**Tại sao dùng END block:**
- ✅ Chạy SAU KHI đã đếm hết tất cả phim
- ✅ Đảm bảo có đầy đủ dữ liệu để tìm max

**Tại sao không dùng sort:**
- ✅ Chỉ cần tìm max, không cần sắp xếp toàn bộ
- ✅ Nhanh hơn: O(n) thay vì O(n log n)

---

### **Dòng 192: Định dạng output với căn chỉnh**

```bash
awk -F'|' '{printf "  %2d. %-20s %d phim\n", NR, $2, $1}'
```

**Phân tích format string:**

- `%2d`: Số thứ tự, 2 chữ số, căn phải
  - `1` → `" 1"`
  - `10` → `"10"`
- `%-20s`: Tên thể loại, 20 ký tự, căn trái (`-` = left align)
  - `"Action"` → `"Action            "` (thêm space bên phải)
- `%d`: Số phim, số nguyên

**Ví dụ output:**
```
   1. Action              1234 phim
   2. Drama               987 phim
```

**Tại sao căn chỉnh:**
- ✅ Dễ đọc: Các cột thẳng hàng
- ✅ Chuyên nghiệp: Output đẹp hơn

**So sánh:**

❌ **Không căn chỉnh:**
```
1. Action 1234 phim
2. Drama 987 phim
```
- Khó đọc: Không thẳng hàng

✅ **Có căn chỉnh (đã dùng):**
```
 1. Action              1234 phim
 2. Drama                987 phim
```
- Dễ đọc: Thẳng hàng

---

## 🎯 Tổng Kết: Tại Sao Chọn Các Giải Pháp

### 1. **Tự động tìm vị trí cột**
- ✅ Linh hoạt: Không phụ thuộc thứ tự cột
- ✅ Đúng: Luôn tìm đúng cột dù file thay đổi

### 2. **Pipeline thay vì file tạm**
- ✅ Nhanh: Xử lý trong memory
- ✅ Sạch: Không tạo file rác

### 3. **AWK cho tính toán**
- ✅ Hiểu số: So sánh, tính toán chính xác
- ✅ Hiệu quả: Một lần duyệt file

### 4. **Mảng associative cho đếm**
- ✅ Tự động nhóm
- ✅ Không cần biết trước số lượng

### 5. **Kiểm tra điều kiện**
- ✅ Fail gracefully: Không crash khi thiếu dữ liệu
- ✅ Robust: Script chạy được dù thiếu một số cột

### 6. **Trim spaces**
- ✅ Nhất quán: Tránh đếm trùng
- ✅ Chính xác: Dữ liệu sạch

---

## 📚 Nguyên Tắc Thiết Kế

1. **DRY (Don't Repeat Yourself)**: Dùng biến thay vì lặp lại
2. **Fail Fast**: Kiểm tra lỗi sớm, dừng ngay khi có vấn đề
3. **Pipeline**: Kết hợp các công cụ nhỏ thành hệ thống mạnh
4. **Separation of Concerns**: Mỗi lệnh làm một việc
5. **Robustness**: Script chạy được dù thiếu một số dữ liệu

---

**Kết luận:** Mỗi dòng code đều có lý do cụ thể, được chọn để giải quyết vấn đề một cách hiệu quả và linh hoạt nhất.
