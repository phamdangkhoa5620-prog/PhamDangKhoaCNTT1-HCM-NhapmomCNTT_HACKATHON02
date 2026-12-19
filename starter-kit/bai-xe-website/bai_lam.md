# BÀI LÀM – HACKATHON 02

- **Mã đề:** 02
- **Họ tên:Phạm Đăng Khoa
- **Lớp:CNTT1
- **Link repository:**
- **Hệ điều hành (Windows/macOS):Window

## 4.2. Thao tác máy tính cơ bản bằng CLI

### Các lệnh đã chạy

```shell
# Ghi lần lượt các lệnh đã chạy, mỗi lệnh một dòng
 pwd
 ls -force
  mv .\huong_dan_van_hanh.txt .\docs\
mkdir backup\
 cp .\data\luot_gui_xe_he_thong_2.xlsx .\backup\
 rm *.tmp
  ls .\logs\ -force
> get-childitem -recurse -force

```

### Kết quả liệt kê toàn bộ dự án (Windows: Get-ChildItem -Recurse -Force; macOS: ls -aR)

```text
(Dán kết quả vào đây – xoá dòng này)

    Directory: C:\Users\HP\Downloads\starter-kit (4)\starter-kit\bai-xe-website


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        12/19/2026   9:17 AM                backup
d-----        12/19/2026   9:07 AM                data
d-----        12/19/2026   9:15 AM                docs
d-----        12/19/2026   9:05 AM                evidence
d-----        12/19/2026   9:07 AM                logs
d-----         11/3/2026   7:06 AM                web
-a----         11/3/2026   7:06 AM             73 .env
-a----        12/19/2026   9:20 AM           2583 bai_lam.md


    Directory: C:\Users\HP\Downloads\starter-kit (4)\starter-kit\bai-xe-website\backup


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           6132 luot_gui_xe_he_thong_2.xlsx


    Directory: C:\Users\HP\Downloads\starter-kit (4)\starter-kit\bai-xe-website\data


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           6132 luot_gui_xe_he_thong_2.xlsx


    Directory: C:\Users\HP\Downloads\starter-kit (4)\starter-kit\bai-xe-website\docs


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM            155 huong_dan_van_hanh.txt


    Directory: C:\Users\HP\Downloads\starter-kit (4)\starter-kit\bai-xe-website\logs


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM            977 gate.log


    Directory: C:\Users\HP\Downloads\starter-kit (4)\starter-kit\bai-xe-website\web


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         11/3/2026   7:06 AM                images
-a----         11/3/2026   7:06 AM            600 app.js
-a----         11/3/2026   7:06 AM            533 index.html
-a----         11/3/2026   7:06 AM            460 style.css


    Directory: C:\Users\HP\Downloads\starter-kit (4)\starter-kit\bai-xe-website\web\images


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----         11/3/2026   7:06 AM           3089 logo-parkeasy.png

```

## 4.3. Lọc log truy cập website

### a) Lệnh lọc các dòng status=500

```shell
# Ghi lệnh vào đây (xoá dòng này)
 select-string "status =500" .\logs\gate.log > .\logs\loi_500.txt
```

### 2 dòng đầu tiên trong logs/loi_500.txt

```text
(Dán kết quả vào đây – xoá dòng này)
logs\gate.log:3:2026-02-28 08:08:39 POST /api/cho-trong status=500
logs\gate.log:7:2026-02-28 08:23:23 POST /api/cho-trong status=500
```

### b) Lệnh đếm số dòng status=404 và kết quả

```shell
# Ghi lệnh vào đây (xoá dòng này)
 select-string "status=404" .\logs\gate.log | get-content | measure-object
```

```text
(Dán kết quả đếm vào đây – xoá dòng này)
Count    : 4
```

## 4.4. Chạy script tong_hop (.ps1 hoặc .sh)

### Lệnh chạy (Windows: nếu dùng Phụ lục 2 thì ghi cả 2 lệnh)

```shell
# Ghi lệnh vào đây (xoá dòng này)

```

### Nội dung file logs/tong_hop.txt

```text
(Dán nội dung file vào đây – xoá dòng này)

```

## 4.5. README.md và bảo vệ thông tin bí mật

> README.md, .gitignore và .env.example được chấm trực tiếp trên file ở gốc dự án. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] README.md: Heading 1, mô tả có **in đậm** và *in nghiêng*, bảng, code block, task list, blockquote
- [x] .gitignore có dòng `.env` (tên file đúng, không có đuôi .txt)
- [x] .env.example có đủ tên biến, giá trị để trống (tên file đúng, không có đuôi .txt)

## 4.6. Kiểm tra trang web bằng DevTools (F12) và báo cáo lỗi

### Bảng lỗi

| STT | Tab DevTools phát hiện lỗi | Tên file hoặc thông báo lỗi | Cách khắc phục |
| --- | --- | --- | --- |
| 1 |  |  |  |
| 2 |  |  |  |

> Ảnh chụp màn hình lưu trong thư mục `evidence/` (network.png, console.png).
![evidence/netwok.png](image.png)
![evidence/console.png](image-1.png)

### Báo cáo lỗi gửi trưởng nhóm

- **Context:** đang ở tab console thì bị lỗi
- **Expected:** 
- **Actual:** 
- **Log:** ERR_FILE_NOT_FOUND

### Câu tìm kiếm Google

```text
(Ghi câu tìm kiếm vào đây – xoá dòng này)
site:stackoverfow.com "ERR_FILE_NOT_FOUND"
```

## 4.7. Excel

> Phần Excel được chấm trực tiếp trên file `data/luot_gui_xe_thang_2.xlsx`, không cần ghi vào đây.
