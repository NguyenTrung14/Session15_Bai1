# Phần 1 - Phân tích logic

## Code hiện tại

```java
List<Product> findByCategoryAndPriceLessThan(String category, Double maxPrice);
```

---

##  Sai sót 1: Dùng `LessThan` thay vì `LessThanEqual`

### Nghiệp vụ yêu cầu:

```
price <= maxPrice
```

### Nhưng code hiện tại:

```
price < maxPrice
```

➡ Điều này làm **mất các sản phẩm có giá đúng bằng maxPrice**

### Ví dụ test case:

| id | name        | category   |      price | stockQuantity |
| -- | ----------- | ---------- | ---------: | ------------: |
| 1  | iPhone 11   | Điện thoại |  9,000,000 |             5 |
| 2  | Samsung S22 | Điện thoại | 10,000,000 |             3 |

### Input:

```
category = "Điện thoại"
maxPrice = 10,000,000
```

### Kết quả đúng:

```
iPhone 11
Samsung S22
```

### Kết quả thực tế (code cũ):

```
iPhone 11
```

➡ `Samsung S22` bị loại sai

---

##  Sai sót 2: Thiếu điều kiện kiểm tra tồn kho

### Nghiệp vụ yêu cầu:

```
stockQuantity > 0
```

### Nhưng code hiện tại:

➡ Không có điều kiện này

➡ Dẫn đến việc hiển thị cả sản phẩm hết hàng

### Ví dụ test case:

| id | name      | category   |     price | stockQuantity |
| -- | --------- | ---------- | --------: | ------------: |
| 1  | iPhone 11 | Điện thoại | 9,000,000 |             5 |
| 2  | Oppo A95  | Điện thoại | 8,000,000 |             0 |

### Input:

```
category = "Điện thoại"
maxPrice = 10,000,000
```

### Kết quả đúng:

```
iPhone 11
```

### Kết quả thực tế (code cũ):

```
iPhone 11
Oppo A95
```

➡ `Oppo A95` bị hiển thị sai vì đã hết hàng

---

##  Kết luận

Phương thức hiện tại sai ở 2 điểm:

1. So sánh giá sai (`<` thay vì `<=`)
2. Thiếu điều kiện lọc tồn kho (`stockQuantity > 0`)

➡ Cần sửa lại Derived Query để đúng nghiệp vụ
