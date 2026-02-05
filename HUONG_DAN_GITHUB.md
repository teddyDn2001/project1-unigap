# Hướng Dẫn Upload Project Lên GitHub

## Bước 1: Kiểm tra Git đã cài chưa

Mở Terminal và chạy:
```bash
git --version
```

Nếu chưa có, cài đặt Git:
- macOS: `brew install git` hoặc tải từ https://git-scm.com

---

## Bước 2: Vào thư mục project

```bash
cd "/Users/doananh/Documents/Documents - Doan's MacBook Pro/UNIGAP-DE/Project1"
```

---

## Bước 3: Khởi tạo Git repository

```bash
git init
```

---

## Bước 4: Thêm các file vào Git

```bash
# Thêm tất cả file (trừ những file trong .gitignore)
git add .

# Kiểm tra xem file nào sẽ được commit
git status
```

**Lưu ý:** File `tmdb-movies.csv` sẽ KHÔNG được thêm vào vì đã có trong `.gitignore` (file quá lớn).

---

## Bước 5: Commit lần đầu

```bash
git commit -m "Initial commit: Phân tích dữ liệu phim TMDB"
```

---

## Bước 6: Tạo repository trên GitHub

1. Đăng nhập vào GitHub: https://github.com
2. Click nút **"+"** ở góc trên bên phải → Chọn **"New repository"**
3. Điền thông tin:
   - **Repository name:** `tmdb-movies-analysis` (hoặc tên bạn muốn)
   - **Description:** `Phân tích dữ liệu phim từ dataset TMDB sử dụng bash script`
   - **Visibility:** Chọn **Public** hoặc **Private**
   - **KHÔNG** tích vào "Initialize this repository with a README" (vì đã có file rồi)
4. Click **"Create repository"**

---

## Bước 7: Kết nối với GitHub và Push code

Sau khi tạo repository, GitHub sẽ hiển thị hướng dẫn. Chạy các lệnh sau:

```bash
# Thêm remote repository (thay YOUR_USERNAME và REPO_NAME bằng thông tin của bạn)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# Đổi tên branch chính thành main (nếu cần)
git branch -M main

# Push code lên GitHub
git push -u origin main
```

**Ví dụ:**
```bash
git remote add origin https://github.com/doananh/tmdb-movies-analysis.git
git branch -M main
git push -u origin main
```

---

## Bước 8: Xác thực (nếu cần)

Nếu GitHub yêu cầu xác thực:
- **Personal Access Token:** Tạo token tại https://github.com/settings/tokens
- Hoặc dùng **GitHub CLI** (`gh auth login`)

---

## Các lệnh hữu ích khác

### Xem trạng thái
```bash
git status
```

### Xem lịch sử commit
```bash
git log
```

### Thêm file mới sau này
```bash
git add ten_file_moi.sh
git commit -m "Thêm file mới"
git push
```

### Cập nhật code đã thay đổi
```bash
git add .
git commit -m "Cập nhật script"
git push
```

---

## Lưu ý

1. **File `.gitignore`** đã được tạo để bỏ qua:
   - `tmdb-movies.csv` (file quá lớn)
   - Các file output cũ (`.txt`, `movies_*.csv`)

2. **Các file sẽ được upload:**
   - `analyze_movies.sh` (script chính)
   - `README.md`
   - `HUONG_DAN.md`
   - `CHI_TIET_TUNG_DONG.md`
   - `GIAI_THICH.md` (nếu có)
   - `.gitignore`

3. **File CSV không upload:**
   - File `tmdb-movies.csv` quá lớn (6.6MB)
   - Script sẽ tự động tải khi chạy
   - Không cần commit vào GitHub

---

## Troubleshooting

### Lỗi: "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
```

### Lỗi: "failed to push some refs"
```bash
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### Lỗi: Authentication failed
- Tạo Personal Access Token tại: https://github.com/settings/tokens
- Dùng token thay vì password khi push

---

## Hoàn thành!

Sau khi push thành công, bạn có thể:
- Xem code trên GitHub
- Chia sẻ link repository
- Clone về máy khác: `git clone https://github.com/YOUR_USERNAME/REPO_NAME.git`
