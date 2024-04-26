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
## 1. Thông tin cá nhân (Entity), gồm thuộc tính, trường gì (Fields, properties)
<details>
  <summary>Thực thể: Người dùng (User)</summary>
    <ul>
        <li>ID (Khóa chính)</li>
        <li>Tên người dùng</li>
        <li>Vai trò (Quản trị dự án, Lập trình viên, Kiểm thử viên)</li>
        <li>Địa chỉ email</li>
    </ul>
</details>

<details>
  <summary>Thực thể: Loại kiểm thử (TestingType)</summary>
    <ul>
        <li>ID (Khóa chính)</li>
        <li>Tên loại kiểm thử</li>
    </ul>
</details>

<details>
  <summary>Thực thể: Loại lỗi (ErrorType)</summary>
    <ul>
        <li>ID (Khóa chính)</li>
        <li>Tên loại lỗi</li>
    </ul>
</details>

<details>
  <summary>Thực thể: Dự án (Project)</summary>
    <ul>
        <li>ID (Khóa chính)</li>
        <li>Tên dự án</li>
        <li>ID người tham gia dự án (Tham chiếu đến thực thể Người dùng)</li>
    </ul>
</details>

<details>
  <summary>Thực thể: Lỗi (Error)</summary>
    <ul>
        <li>ID (Khóa chính)</li>
        <li>Tên lỗi</li>
        <li>Mô tả</li>
        <li>ID (Khóa chính)</li>
        <li>Tên lỗi</li>
        <li>Mô tả</li>
        <li>Lập trình viên chịu trách nhiệm (Tham chiếu đến thực thể Người dùng)</li>
        <li>Mô tả các bước để tái tạo lỗi</li>
        <li>Kết quả mong đợi</li>
        <li>Kết quả thực tế</li>
        <li>Ảnh minh họa</li>
        <li>Mức độ ưu tiên (Cao, Trung bình, Thấp)</li>
        <li>Trạng thái (Error, Cancel, Pending, Tested, Closed)</li>
        <li>Dự án (Tham chiếu đến thực thể Dự án)</li>
    </ul>
</details>

## 2. Quan hệ giữa các thực thể
* Mối quan hệ 1-nhiều giữa Dự án và Người dùng(Mỗi dự án có một hay nhiều người quản trị dự án, lập trình viên và kiểm thử viên)
* Mối quan hệ n-nhiều giữa Dự án và Lỗi (Mỗi dự án có thể có nhiều lỗi)
* Mối quan hệ 1-1 giữa Lỗi và Người dùng (Mỗi lỗi được gán cho một người dùng lập trình viên chịu trách nhiệm)

## 3. Xác định các trường khóa của các thực thể
* Người dùng: ID
* Loại kiểm thử: ID
* Loại lỗi: ID
* Dự án: ID
* Lỗi: ID

## 4. Xác định các miền giá trị cho các trường
## 5. Chuẩn hóa CSDL, 3NF
## 6. Sử dụng hệ quản lý CSDL để xây dựng thực thể, thuộc tính, liên hệ

Thực thể: User
* UserID (Primary key)
* UserName
* Role (Project Manager, Developer, Tester)
* EmailAddress

Thực thể: TestingType

* TestingTypeID (Primary key)
* TestingTypeName

Thực thể: ErrorType

* ErrorTypeID (Primary key)
* ErrorTypeName

Thực thể: Project

* ProjectID (Primary key)
* ProjectName
* ParticipantUserID (Foreign key referencing User.UserID)

Thực thể: Error

* ErrorID (Primary key)
* ErrorName
* Description
* ResponsibleDeveloperID (Foreign key referencing User.UserID)
* StepsToReproduce
* ExpectedResult
* ActualResult
* IllustrativeImage
* PriorityLevel (High, Medium, Low)
* Status (Error, Cancel, Pending, Tested, Closed)
* ProjectID (Foreign key referencing Project.ProjectID)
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
