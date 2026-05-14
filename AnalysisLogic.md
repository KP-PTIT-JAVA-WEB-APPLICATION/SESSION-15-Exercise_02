# [Bài tập] Hủy Đơn Hàng Gấp

# Phần 1 - Phân tích logic

## Code hiện tại

```java id="a4n9zx"
@Query("UPDATE Order o SET o.status = 'CANCELLED' WHERE o.id = :orderId")
void cancelFraudulentOrder(@Param("orderId") Long orderId);
```

---

# Vì sao câu lệnh UPDATE không tác động vào Database?

Trong Spring Data JPA:

```text
@Query
```

mặc định được hiểu là câu lệnh SELECT.

Trong khi đó, đoạn code hiện tại lại là:

```text
UPDATE
```

nên Spring Data JPA cần annotation:

```java
@Modifying
```

để biết đây là câu lệnh thay đổi dữ liệu.

Ngoài ra:

- UPDATE cần chạy trong Transaction
- Nhưng code hiện tại chưa có:

```java
@Transactional
```

Do đó:

- Query không được commit xuống Database
- Không có lỗi biên dịch
- Hệ thống vẫn hiển thị "Hủy thành công"
- Nhưng dữ liệu thực tế không thay đổi

---

# Edge case cần xử lý

## 1. orderId là số âm

Ví dụ:

```text
orderId = -1
```

Đây là dữ liệu không hợp lệ.

Hệ thống nên phản hồi:

```text
Mã đơn hàng không hợp lệ
```

---

## 2. Đơn hàng đã DELIVERED

Ví dụ:

```text
status = DELIVERED
```

Đơn hàng đã giao thành công thì không được phép hủy.

Hệ thống nên phản hồi:

```text
Không thể hủy đơn hàng đã giao thành công
```

---

# Kết luận

Để UPDATE hoạt động đúng cần:

- @Modifying
- @Transactional

Đồng thời cần validate dữ liệu đầu vào để tránh cập nhật sai trạng thái đơn hàng.