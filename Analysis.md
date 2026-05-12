# BT2 - Fix lỗi Hibernate Entity và Identifier

# Phần 1 - Phân tích lỗi

## 1. Vì sao Hibernate báo lỗi:

```text
No identifier specified for entity
```

Hibernate là ORM Framework.

Để quản lý một Entity, Hibernate bắt buộc phải biết:

* Khóa chính của bảng.
* Cách định danh duy nhất từng object.
* Cách mapping object ↔ row trong Database.

Nếu Entity không có:

```java
@Id
```

thì Hibernate không thể:

* Xác định bản ghi.
* Update dữ liệu.
* Delete dữ liệu.
* Tracking object state.
* Generate SQL.

Vì vậy Hibernate sẽ throw exception:

```text
No identifier specified for entity
```

---

# 2. Vì sao cần @Id?

Annotation:

```java
@Id
```

đánh dấu thuộc tính là:

* Primary Key.
* Định danh duy nhất của Entity.

Ví dụ:

```java
@Id
private Long id;
```

Hibernate sẽ dùng `id` để:

* Mapping với khóa chính DB.
* Theo dõi trạng thái Persistent.
* Sinh câu lệnh SQL.

---

# 3. Vì sao cần @GeneratedValue?

Annotation:

```java
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

cho phép Database:

* Tự tăng ID.
* Auto Increment.

Ví dụ MySQL:

```sql
id bigint auto_increment primary key
```

Hibernate sẽ không cần tự generate ID thủ công.

---

# 4. Vì sao tên bảng mặc định bị sai?

Nếu chỉ dùng:

```java
@Entity
public class Medicine {
}
```

Hibernate mặc định sẽ tạo bảng:

```text
Medicine
```

Theo tên class Java.

Nhưng yêu cầu hệ thống:

```text
medicines
```

Do đó cần dùng:

```java
@Table(name = "medicines")
```

để cấu hình tên bảng trong Database.

---

# 5. Annotation @Table dùng để làm gì?

Annotation:

```java
@Table(name = "medicines")
```

cho phép:

* Đổi tên bảng.
* Mapping class Java với bảng DB.
* Tuân thủ naming convention.

Ví dụ:

| Java Class   | Database Table |
| ------------ | -------------- |
| Medicine     | medicines      |
| Prescription | prescriptions  |
| UserAccount  | user_accounts  |

---

# Phần 2 - Thực thi sửa Entity đúng chuẩn ORM

# 1. File Medicine.java hoàn chỉnh

```java
package com.rk.bt1.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "medicines")
public class Medicine {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false)
    private String unit;

    public Medicine() {
    }

    public Medicine(String name, String unit) {
        this.name = name;
        this.unit = unit;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getUnit() {
        return unit;
    }

    public void setUnit(String unit) {
        this.unit = unit;
    }
}
```

---

# 2. Giải thích các annotation trong Entity

## @Entity

```java
@Entity
```

Đánh dấu class là Entity để Hibernate quản lý.

---

## @Table

```java
@Table(name = "medicines")
```

Ánh xạ class → bảng DB.

---

## @Id

```java
@Id
```

Đánh dấu khóa chính.

---

## @GeneratedValue

```java
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

Auto Increment cho MySQL.

---

## @Column

```java
@Column(nullable = false)
```

Cấu hình cột trong DB.

Ví dụ:

* NOT NULL
* UNIQUE
* LENGTH
* DEFAULT

---

# 3. SQL Hibernate sẽ generate

Hibernate sẽ tạo bảng:

```sql
create table medicines (
    id bigint not null auto_increment,
    name varchar(255) not null,
    unit varchar(255) not null,
    primary key (id)
)
```

---

# 4. Kết quả sau khi sửa

Sau khi chạy project:

* Không còn lỗi:

```text
No identifier specified for entity
```

* Hibernate nhận diện được Entity.
* Tự tạo bảng `medicines`.
* ID tự tăng.
* Mapping ORM hoạt động đúng.

---

# 5. Kiểm tra Database

Mở MySQL:

```sql
USE bt1_db;

SHOW TABLES;
```

Kết quả:

```text
medicines
```

Kiểm tra cấu trúc:

```sql
DESC medicines;
```

---

# 6. Best Practice trong Hibernate ORM

## Luôn có:

```java
@Id
```

cho mọi Entity.

---

## Luôn dùng:

```java
@Table(name = "...")
```

để tránh:

* Sai naming convention.
* Conflict keyword.
* Khác biệt giữa Java và DB.

---

## Nên dùng:

```java
GenerationType.IDENTITY
```

với MySQL.

---

## Entity nên có:

* Constructor rỗng.
* Getter/Setter.
* Không business logic phức tạp.

---

# 7. Nguyên nhân gốc của bài lỗi

Mã ban đầu:

```java
@Entity
public class Medicine {
    private Long id;
    private String name;
    private String unit;
}
```

Thiếu:

```java
@Id
@GeneratedValue
@Table
```

Nên Hibernate:

* Không xác định được Primary Key.
* Không mapping được bảng.
* Không thể quản lý Persistent State.
* Throw exception khi startup.
