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
#### Thực thể "Người dùng" (Users): 
- userId: id người dùng
- username: tên tài khoản
- email: địa chỉ email
- password: mật khẩu
- role: quyền hệ thống

#### Thực thể "Dự án" (Projects):
- projectId: id dự án
- name_project: tên dự án
- description: mô tả dự án

#### Thực thể "Loại kiểm thử" (TestingTypes):
- testingTypeId: id loại kiểm thử
- testingType: tên loại kiểm thử

#### Thực thể "Loại lỗi" (ErrorTypes):
- errorTypeId: id loại lỗi
- errorType: tên loại lỗi

#### Thực thể "Lỗi" (Errors):
- ErrorID: id lỗi
- ErrorName: tên lỗi
- Description: mô tả lỗi
- ResponsibleDeveloperID: người chịu trách nhiệm
- UserCreatedID: người tạo lỗi
- StepsToReproduce: các bước để tái tạo lỗi
- ExpectedResult: kết quả mong đợi
- ActualResult: kết quả thực tế
- IllustrativeImage: ảnh minh hoạ
- PriorityLevel: mức độ ưu tiên
- Status: trạng thái
- ProjectID: dự án liên quan
- ErrorTypeID: loại lỗi
- TestingTypeID: loại kiểm thử

#### Thực thể "Vai trò dự án" (roleProjects):
- roleId: id vai trò dự án
- role: tên vai trò ("DEV", "TESTER", "PM")

#### Thực thể "Người dùng trong dự án" (userProjects):
- id: id người dùng dự án
- projectId: id dự án
- userId: id người dùng
- roleProject: vai trò trong dự án
- isActive: trạng thái hoạt động

## 2. Quan hệ giữa các thực thể
- Mỗi người dùng (Users) có thể tham gia vào nhiều dự án (Projects) và mỗi dự án (Projects) có thể có nhiều người dùng (Users) với nhiều vai trò (RoleProjects) khác nhau.
- Mỗi dự án (Projects) có thể có nhiều lỗi (Errors).
- Mỗi loại lỗi (ErrorTypes) và mỗi loại kiểm thử (TestingTypes) có thể được sử dụng trong nhiều lỗi (Errors).
- Mỗi người dùng (Users) có thể tạo và chịu trách nhiệm cho nhiều lỗi (Errors).

## 3. Xác định các trường khóa của các thực thể

<table>
    <thead>
        <tr>
            <th>Thực thể</th>
            <th>Khóa chính</th>
            <th>Khóa ngoại</th>
            <th>Tham chiếu</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Users</td>
            <td>userId</td>
            <td align="center">-</td>
            <td align="center">-</td>
        </tr>
        <tr>
            <td>Projects</td>
            <td>projectId</td>
            <td align="center">-</td>
            <td align="center">-</td>
        </tr>
        <tr>
            <td>TestingTypes</td>
            <td>testingTypeId</td>
            <td align="center">-</td>
            <td align="center">-</td>
        </tr>
        <tr>
            <td>ErrorTypes</td>
            <td>errorTypeId</td>
            <td align="center">-</td>
            <td align="center">-</td>
        </tr>
        <tr>
            <td>RoleProjects</td>
            <td>roleId</td>
            <td align="center">-</td>
            <td align="center">-</td>
        </tr>
        <tr>
            <td>Errors</td>
            <td>ErrorID</td>
            <td>ProjectID <br> ErrorTypeID <br> TestingTypeID</td>
            <td>ProjectID -> Projects.projectId <br> ErrorTypeID -> ErrorTypes.errorTypeId <br> TestingTypeID -> TestingTypes.testingTypeId</td>
        </tr>
        <tr>
            <td>UserProjects</td>
            <td>id</td>
            <td>projectId <br> userId <br> roleProject</td>
            <td>projectId -> Projects.projectId <br> userId -> Users.userId <br> roleProject -> RoleProjects.roleId</td>
        </tr>
    </tbody>
</table>

## 4. Xác định các miền giá trị cho các trường
| Trường                     | Miền giá trị                                                               |
| ------------------------- | --------------------------------------------------------------------------- |
| role (Users)         | 'USER', 'ADMIN'                                                              |
| PriorityLevel (Errors)       | 'HIGH', 'MEDIUM', 'LOW'                                                   |
| Status (Errors)              | 'ERROR', 'PENDING', 'CANCEL', 'TESTED', 'CLOSED'                          |
| isActive (UserProjects) | 'YES', 'NO'                                                                  |

## 5. Chuẩn hóa CSDL, 3NF
CSDL đã chuẩn hóa đến mức thứ ba (Third Normal Form - 3NF) với các bảng riêng biệt chứa thông tin không trùng lặp và các khóa chính, khóa ngoại được sử dụng để xác định mối quan hệ giữa các bảng.

## 6. Sử dụng hệ quản lý CSDL để xây dựng thực thể, thuộc tính, liên hệ
[Link database](https://github.com/Kiren855/Group-4/blob/main/database/schema.sql)
<p align="center">
  <img src="https://github.com/Kiren855/Group-4/blob/main/Model/DatabaseModels/luoc-do-csdl.png" alt="Lược đồ cơ sở dữ liệu">
</p>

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
