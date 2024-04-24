
Thuộc tính:
ID (Khóa chính)
Tên người dùng
Vai trò (Quản trị dự án, Lập trình viên, Kiểm thử viên)
Địa chỉ email
# Nhóm 4: Nội dung: Xây dựng website quản lý lỗi
# Introduction:

Why ?
What ?
How ?

# UML project
1. Sơ đồ cấu trúc (Structural Diagram)

2. Sơ đồ chi tiết (Behavioral Diagram)
(sequence diagram, activity diagram...)

# Database:
## Các bước thiết kế
(1) Xác định tập thực thể E{e1, e2, ...,en}

(2) Xác định mối quan hệ R{E}

(3) Xác định thuộc tính và gắn thuộc tính cho tập thực thể và mối quan hệ E{K, P} 

(4) Quyết định miền giá trị cho thuộc tính 

(5) Quyết định thuộc tính khóa E{K}

(6) Quyết định (min, max) cho mối quan hệ

## Các mức chuẩn hóa trong thiết kế CSDL
NF1: các thuộc tính phải có giá trị và không chứa các giá trị lặp lại

NF2: các thuộc tính không khóa phải phụ thuộc trực tiếp hoặc gián tiếp vào khóa chính 

NF3: các thuộc tính không khóa phải phụ thuộc trực tiếp vào khóa chính

# Analysis
1. Thông tin cá nhân (Entity), gồm thuộc tính, trường gì (Fields, properties)
<details>
  <summary>Thực thể: Người dùng (User)</summary>
    <ul>
        <h3### 
        Thuộc tính:
        <li>ID (Khóa chính)</li>
        <li>Tên người dùng</li>
        <li>Vai trò (Quản trị dự án, Lập trình viên, Kiểm thử viên)</li>
        <li>Địa chỉ email</li>
    </ul>mail</p>
  <p>Bạn có thể thêm bất kỳ nội dung nào khác ở đây.</p>
</details>



Thực thể: Loại kiểm thử (TestingType)

Thuộc tính:
ID (Khóa chính)
Tên loại kiểm thử
Thực thể: Loại lỗi (ErrorType)

Thuộc tính:
ID (Khóa chính)
Tên loại lỗi
Thực thể: Dự án (Project)

Thuộc tính:
ID (Khóa chính)
Tên dự án
Người quản trị dự án (Tham chiếu đến thực thể Người dùng)
Lập trình viên (Tham chiếu đến thực thể Người dùng)
Kiểm thử viên (Tham chiếu đến thực thể Người dùng)
Thực thể: Lỗi (Error)

Thuộc tính:
ID (Khóa chính)
Tên lỗi
Mô tả
Lập trình viên chịu trách nhiệm (Tham chiếu đến thực thể Người dùng)
Mô tả các bước để tái tạo lỗi
Kết quả mong đợi
Kết quả thực tế
Ảnh minh họa
Mức độ ưu tiên (Cao, Trung bình, Thấp)
Trạng thái (Error, Cancel, Pending, Tested, Closed)
Dự án (Tham chiếu đến thực thể Dự án)
2. Quan hệ giữa các thực thể
3. Xác định các trường khóa của các thực thể
4. Xác định các miền giá trị cho các trường
5. Chuẩn hóa CSDL, 3NF
6. Sử dụng hệ quản lý CSDL để xây dựng thực thể, thuộc tính, liên hệ

# Web Developments:
1. Technologies
Front end:
Back end:
Database:
2. Chức năng chính
2.1 What ? Why ? How ?
+ Tải file
+ Hiện thị file
+ Registration
+ CRUD môn học và tài liệu
+ Satistics 

# Web Deployment:
+ Deploy web on Heroku
+ Link (URL) project on Heroku

Note: Nộp bài tập lớn:
+ Báo cáo (Report, deployment link)
+ Slides
+ Source codes (before deployment)
