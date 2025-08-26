Welcome to the Web_Project wiki!
Sprint --> 4 user Stories

# 1. Giới Thiệu PHP
# 2. Cú pháp của PHP
- Một file PHP thường có phần mở rộng .php.
- Code PHP đặt trong cặp thẻ:
 <?php
    // code ở đây
 ?>
- Có thể xen lẫn với HTML
<html>
<body>
  <h1>
    <?php echo "Xin chào Laravel!"; ?>
  </h1>
</body>
</html>
- Kết thúc lệnh: mỗi lệnh kết thúc bằng ;.
$x = 10;
echo $x;

- Ghi chú (comments):
// comment một dòng
# comment một dòng
/* comment nhiều dòng */

- Biến: bắt đầu bằng $, phân biệt hoa/thường.
$name = "An";
$age = 20;

- Xuất dữ liệu:
echo "Xin chào"; 
print "Hello";

# 3. Cấu trúc điều khiển (Control Structures)
## 3.1 Cấu trúc rẽ nhánh
- if - else 
if ($age >= 18) {
    echo "Người lớn";
} else {
    echo "Trẻ em";
}

- if – elseif – else
if ($score >= 9) echo "Xuất sắc";
elseif ($score >= 7) echo "Khá";
else echo "Trung bình";

- switch – case
switch ($day) {
    case 1: echo "Thứ hai"; break;
    case 2: echo "Thứ ba"; break;
    default: echo "Ngày khác";
}

## 3.2 Cấu trúc lặp (Loops)
- for
for ($i = 1; $i <= 5; $i++) {
    echo $i;
}

- while
$i = 1;
while ($i <= 3) {
    echo $i;
    $i++;
}

- 







