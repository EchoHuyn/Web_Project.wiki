````markdown
Welcome to the Web_Project wiki!  
Sprint --> 4 user Stories  

# 1. Giới Thiệu PHP
PHP (Hypertext Preprocessor) là một ngôn ngữ lập trình kịch bản chạy phía server, phổ biến trong phát triển web.  
- Dễ học, cú pháp gần với C/Java.  
- Tích hợp dễ dàng với hầu hết hệ quản trị CSDL.  
- Nền tảng cho nhiều framework mạnh mẽ như **Laravel**.  

---

# 2. Cú pháp của PHP
- Một file PHP thường có phần mở rộng **.php**.  
- Code PHP đặt trong cặp thẻ:
```php
<?php
    // code ở đây
?>
````

* Có thể xen lẫn với HTML:

```html
<html>
<body>
  <h1>
    <?php echo "Xin chào Laravel!"; ?>
  </h1>
</body>
</html>
```

* Kết thúc lệnh: mỗi lệnh kết thúc bằng `;`.

```php
$x = 10;
echo $x;
```

* Ghi chú (comments):

```php
// comment một dòng
# comment một dòng
/* comment nhiều dòng */
```

* Biến: bắt đầu bằng `$`, phân biệt hoa/thường.

```php
$name = "An";
$age = 20;
```

* Xuất dữ liệu:

```php
echo "Xin chào"; 
print "Hello";
```

---

# 3. Cấu trúc điều khiển (Control Structures)

## 3.1. Cấu trúc rẽ nhánh

* **if – else**

```php
if ($age >= 18) {
    echo "Người lớn";
} else {
    echo "Trẻ em";
}
```

* **if – elseif – else**

```php
if ($score >= 9) echo "Xuất sắc";
elseif ($score >= 7) echo "Khá";
else echo "Trung bình";
```

* **switch – case**

```php
switch ($day) {
    case 1: echo "Thứ hai"; break;
    case 2: echo "Thứ ba"; break;
    default: echo "Ngày khác";
}
```

## 3.2. Cấu trúc lặp (Loops)

* **for**

```php
for ($i = 1; $i <= 5; $i++) {
    echo $i;
}
```

* **while**

```php
$i = 1;
while ($i <= 3) {
    echo $i;
    $i++;
}
```

* **do...while**

```php
$i = 1;
do {
    echo $i;
    $i++;
} while ($i <= 2);
```

* **foreach**

```php
$fruits = ["Táo", "Cam", "Chuối"];
foreach ($fruits as $f) {
    echo $f;
}
```

---

# 4. Hàm (Functions)

* **Định nghĩa hàm**

```php
function greet($name) {
    return "Xin chào $name";
}
echo greet("Nam"); // Xin chào Nam
```

* **Tham số mặc định**

```php
function greet($name = "bạn") {
    echo "Xin chào $name";
}
greet();        // Xin chào bạn
greet("Lan");   // Xin chào Lan
```

* **Truyền tham chiếu**

```php
function addOne(&$num) { 
    $num++; 
}
$x = 5; 
addOne($x);
echo $x; // 6
```

* **Hàm ẩn danh (closure)**

```php
$plus = function($a, $b) {
    return $a + $b;
};
echo $plus(3, 4); // 7
```

---

# 5. Vai trò của PHP trong phát triển web

* Sinh nội dung **HTML động** theo dữ liệu hoặc yêu cầu người dùng.
* **Xử lý form**: nhận dữ liệu nhập từ người dùng, kiểm tra, lưu trữ.
* **Kết nối cơ sở dữ liệu**: MySQL, PostgreSQL, SQLite…
* **Quản lý session & cookie**: duy trì đăng nhập, giỏ hàng.
* **Xây dựng API/back-end**: làm nền cho web hoặc app di động giao tiếp (JSON, XML).
* **Tích hợp framework**: Laravel, Symfony… giúp phát triển nhanh, theo mô hình MVC.

---

```

👉 Bạn có muốn mình viết tiếp phần **Laravel (Routing – Controller – View – Migration – ORM)** vào cùng tài liệu này để thành “wiki hoàn chỉnh” cho cả PHP + Laravel không?
```
