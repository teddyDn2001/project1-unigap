# Hướng Dẫn Chạy Script Phân Tích Dữ Liệu Phim

## Yêu cầu hệ thống

- Hệ điều hành: Linux hoặc macOS
- Bash shell
- Các công cụ: `curl`, `awk`, `sort`, `head`, `tail`

## Cách chạy script

### Bước 1: Vào thư mục dự án

```bash
cd "/Users/doananh/Documents/Documents - Doan's MacBook Pro/UNIGAP-DE/Project1"
```

### Bước 2: Cấp quyền thực thi (chỉ cần làm 1 lần)

```bash
chmod +x analyze_movies.sh
```

### Bước 3: Chạy script

```bash
./analyze_movies.sh
```

## Kết quả

Script sẽ tự động:
1. Tải dữ liệu phim từ internet (nếu chưa có)
2. Thực hiện 8 phân tích khác nhau
3. In kết quả trực tiếp ra terminal

**Lưu ý:** Script chỉ in kết quả ra màn hình, không tạo file output.

## Các phân tích được thực hiện

1. **Sắp xếp phim theo ngày phát hành** - Hiển thị top 5 phim mới nhất
2. **Phim đánh giá > 7.5** - Số lượng và top 5 phim đánh giá cao nhất
3. **Doanh thu cao/thấp nhất** - Phim có doanh thu cao nhất và thấp nhất
4. **Tổng doanh thu** - Tổng doanh thu của tất cả phim
5. **Top 10 lợi nhuận** - 10 phim có lợi nhuận cao nhất
6. **Đạo diễn/Diễn viên** - Người có nhiều phim nhất
7. **Thống kê thể loại** - Top 10 thể loại phim phổ biến nhất

## Xử lý lỗi

### Lỗi: "Lỗi khi tải dữ liệu"
- Kiểm tra kết nối internet
- Thử chạy lại script

### Lỗi: "Không tìm thấy cột..."
- File dữ liệu có thể bị lỗi định dạng
- Thử xóa file `tmdb-movies.csv` và chạy lại để tải lại dữ liệu

### Lỗi: "Permission denied"
- Chạy lệnh: `chmod +x analyze_movies.sh`

## Lưu ý

- Script sẽ tự động tải dữ liệu lần đầu tiên chạy
- Nếu file dữ liệu đã tồn tại, script sẽ sử dụng file đó (không tải lại)
- Tất cả kết quả được hiển thị trực tiếp trên terminal
