# 🐱 Phần mềm quản lý cửa hàng mèo MeoMeo Store
Bài tập lớn: Lập trình nâng cao với C (Học kì 1 - Năm 2 - Học viện Ngân hàng)

## Mục lục
* [Thông tin cơ bản](#thông-tin-cơ-bản)
* [Techstack](#techstack)
* [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)

## Thông tin cơ bản
Phần mềm quản lý cửa hàng mèo - MeoMeo Store với các tính năng chính:
- Đăng ký, đăng nhập tài khoản
- Quản lý thông tin nhân viên cửa hàng
- Quản lý thông tin mèo
- Quản lý thông tin vật dụng cho mèo (thức ăn, đồ chơi,...)
- Tìm kiếm nhân viên, mèo, vật dụng theo ID

**Lưu ý**
- Phần mềm chỉ chạy trên Windows
- Dữ liệu được lưu trữ dưới dạng file nhị phân tại `C:/KittyCat/`

**Nhóm tác giả**
- [Nguyễn Hoàng Tâm](https://github.com/nghtamm)
- [Nguyễn Huy Phước](https://github.com/DurkYerunz)
- [Lương Ngọc Tuấn](https://github.com/TuanChill)

## Techstack
- Ngôn ngữ lập trình C, ứng dụng console (CLI)
- Lưu trữ dữ liệu bằng file nhị phân

## Hướng dẫn sử dụng
Yêu cầu: Windows, GCC (MinGW-w64)

Build và chạy:
```bat
gcc main.cpp -o app.exe
app.exe
```

Sử dụng dữ liệu mẫu, đăng nhập bằng `admin` / `admin`:
```bat
xcopy sample-data C:\KittyCat\ /E /I
```
