# BÀI 2: THỰC HÀNH XÂY DỰNG THUẬT TOÁN KHUYẾN MÃI PHỨC TẠP (CHAIN-OF-THOUGHT - CoT)

# 1. Phân tích bối cảnh

Trong các hệ thống thương mại điện tử, việc tính toán tổng tiền đơn hàng không chỉ đơn thuần là cộng giá các sản phẩm mà còn phải xử lý nhiều quy tắc nghiệp vụ như giảm giá sản phẩm, mã giảm giá, chiết khấu thành viên, thuế VAT và phí vận chuyển.

Thứ tự thực hiện các phép tính là cực kỳ quan trọng vì:

- Ảnh hưởng trực tiếp đến số tiền khách hàng phải thanh toán.
- Đảm bảo tính hợp pháp trong việc tính thuế.
- Tránh thất thoát doanh thu do áp dụng sai khuyến mãi.
- Đảm bảo tính nhất quán giữa hệ thống bán hàng, kế toán và hóa đơn.

Ví dụ:

- Nếu tính VAT trước khi giảm giá sẽ làm khách hàng phải trả thuế cao hơn quy định.
- Nếu áp dụng Loyalty Discount trước Coupon có thể tạo ra kết quả khác với chính sách doanh nghiệp.
- Nếu tính miễn phí vận chuyển sai thời điểm sẽ gây tổn thất tài chính.

Do đó cần sử dụng kỹ thuật Chain-of-Thought (CoT) để buộc AI suy luận tuần tự từng bước theo đúng logic nghiệp vụ.

---

# 2. Prompt CoT tối ưu

## Vai trò (Role)

Bạn là Senior Software Architect và Financial System Analyst chuyên thiết kế hệ thống thanh toán cho các nền tảng thương mại điện tử lớn.

## Nhiệm vụ (Task)

Phân tích và xây dựng thuật toán tính tổng tiền cuối cùng của đơn hàng theo đúng thứ tự nghiệp vụ.

## Bối cảnh (Context)

Hệ thống SpeedyCart áp dụng các quy tắc:

1. Tính tổng tiền gốc.
2. Áp dụng giảm giá trực tiếp trên sản phẩm.
3. Áp dụng Coupon.
4. Áp dụng Loyalty Discount.
5. Tính VAT 10%.
6. Tính Shipping Fee.

Sai thứ tự có thể gây sai lệch doanh thu hoặc vi phạm quy định kế toán.

## Yêu cầu thực hiện (Chain-of-Thought)

Hãy suy luận từng bước và hiển thị đầy đủ:

### Bước 1

Xác định thứ tự tính toán hợp lý nhất.

Giải thích tại sao mỗi bước phải đứng trước hoặc sau bước khác.

### Bước 2

Liệt kê công thức chi tiết cho từng bước:

- Tổng tiền gốc
- Giảm giá sản phẩm
- Coupon
- Loyalty Discount
- VAT
- Shipping Fee
- Tổng tiền cuối cùng

### Bước 3

Thực hiện Dry-run bằng tay với dữ liệu:

- Sản phẩm A:
  - Giá gốc: 400.000 VND
  - Số lượng: 2
  - Giảm giá trực tiếp: 10%

- Sản phẩm B:
  - Giá gốc: 300.000 VND
  - Số lượng: 1
  - Không giảm giá

- Coupon:
  - Giảm 50.000 VND
  - Điều kiện đơn hàng tối thiểu 500.000 VND

- Thành viên Gold:
  - Giảm thêm 5%

- Khoảng cách giao hàng:
  - 12 km

Hiển thị tất cả phép tính trung gian.

### Bước 4

Sinh class Java:

OrderCalculator

Yêu cầu:

- Sử dụng BigDecimal.
- Có phương thức:

```java
public BigDecimal calculateTotal(Order order)
```

- Tách rõ từng bước tính.
- Không sử dụng kiểu double hoặc float.
- Tuân thủ Clean Code.

## Định dạng đầu ra

1. Phân tích thứ tự tính toán.
2. Công thức chi tiết.
3. Dry-run.
4. Class Java hoàn chỉnh.
5. Kết luận.

---

# 3. Minh chứng chạy thực tế

## Phân tích thứ tự tính toán

### Thứ tự đúng

1. Tính tổng tiền gốc.
2. Trừ giảm giá sản phẩm.
3. Áp dụng Coupon.
4. Áp dụng Loyalty Discount.
5. Xác định phí vận chuyển.
6. Tính VAT.
7. Tính tổng thanh toán.

### Giải thích

#### Bước 1 → 2

Giảm giá sản phẩm phải được áp dụng trước vì đây là giá bán thực tế của từng mặt hàng.

#### Bước 2 → 3

Coupon được áp dụng trên giá trị đơn hàng sau giảm giá sản phẩm.

#### Bước 3 → 4

Chiết khấu thành viên được tính trên số tiền còn lại sau coupon.

#### Bước 4 → 5

Phí vận chuyển phụ thuộc vào giá trị đơn hàng sau khi áp dụng toàn bộ khuyến mãi.

#### Bước 5 → 6

VAT phải được tính sau khi đã xác định giá trị giao dịch cuối cùng.

#### Bước 6 → 7

Cộng VAT để ra số tiền thanh toán cuối cùng.

---

# Công thức

## Tổng tiền gốc

```text
TongTienGoc = Σ(Gia * SoLuong)
```

## Giảm giá sản phẩm

```text
TongSauGiamGiaSP
= TongTienGoc - TongTienDuocGiam
```

## Coupon

```text
TongSauCoupon
= TongSauGiamGiaSP - GiaTriCoupon
```

## Loyalty Discount

```text
TongSauLoyalty
= TongSauCoupon - (TongSauCoupon * TyLeGiam)
```

## Shipping Fee

```text
Neu TongSauLoyalty > 1.000.000
=> Free Ship

Nguoc lai:

PhiShip = 30.000

Neu km > 10

PhiShip += (km - 10) * 5.000
```

## VAT

```text
VAT = (TongSauLoyalty + PhiShip) * 10%
```

## Tổng thanh toán

```text
TongCuoiCung
= TongSauLoyalty + PhiShip + VAT
```

---

# Dry-run

## Bước 1: Tổng tiền gốc

Sản phẩm A:

```text
400.000 x 2
= 800.000
```

Sản phẩm B:

```text
300.000 x 1
= 300.000
```

Tổng:

```text
800.000 + 300.000
= 1.100.000
```

---

## Bước 2: Giảm giá sản phẩm

Sản phẩm A giảm 10%

```text
800.000 x 10%
= 80.000
```

Tổng sau giảm giá sản phẩm:

```text
1.100.000 - 80.000
= 1.020.000
```

---

## Bước 3: Coupon

Đơn hàng:

```text
1.020.000 > 500.000
```

Đủ điều kiện.

Giảm:

```text
50.000
```

Tổng sau Coupon:

```text
1.020.000 - 50.000
= 970.000
```

---

## Bước 4: Loyalty Discount

Khách hàng Gold giảm:

```text
5%
```

Số tiền giảm:

```text
970.000 x 5%
= 48.500
```

Tổng sau Loyalty:

```text
970.000 - 48.500
= 921.500
```

---

## Bước 5: Shipping Fee

Khoảng cách:

```text
12 km
```

10 km đầu:

```text
30.000
```

2 km vượt mức:

```text
2 x 5.000
= 10.000
```

Phí ship:

```text
30.000 + 10.000
= 40.000
```

Không được miễn phí ship vì:

```text
921.500 < 1.000.000
```

---

## Bước 6: VAT

Giá trị tính VAT:

```text
921.500 + 40.000
= 961.500
```

VAT:

```text
961.500 x 10%
= 96.150
```

---

## Bước 7: Tổng thanh toán

```text
921.500
+ 40.000
+ 96.150
= 1.057.650
```

---

# Kết quả cuối cùng

```text
Khách hàng phải thanh toán:

1.057.650 VND
```

---

# Java OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_DISCOUNT =
            new BigDecimal("0.05");

    private static final BigDecimal PLATINUM_DISCOUNT =
            new BigDecimal("0.10");

    private static final BigDecimal FREE_SHIPPING_THRESHOLD =
            new BigDecimal("1000000");

    private static final BigDecimal BASE_SHIPPING_FEE =
            new BigDecimal("30000");

    private static final BigDecimal EXTRA_KM_FEE =
            new BigDecimal("5000");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                calculateSubtotal(order);

        BigDecimal couponDiscount =
                calculateCoupon(order, subtotal);

        subtotal =
                subtotal.subtract(couponDiscount);

        BigDecimal loyaltyDiscount =
                calculateLoyaltyDiscount(
                        order,
                        subtotal
                );

        subtotal =
                subtotal.subtract(loyaltyDiscount);

        BigDecimal shippingFee =
                calculateShippingFee(
                        subtotal,
                        order.getDistanceKm()
                );

        BigDecimal taxableAmount =
                subtotal.add(shippingFee);

        BigDecimal vat =
                taxableAmount.multiply(VAT_RATE);

        return taxableAmount
                .add(vat)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateSubtotal(Order order) {
        return order.getItems()
                .stream()
                .map(item -> item.getDiscountedPrice()
                        .multiply(
                                BigDecimal.valueOf(
                                        item.getQuantity()
                                )
                        ))
                .reduce(
                        BigDecimal.ZERO,
                        BigDecimal::add
                );
    }

    private BigDecimal calculateCoupon(
            Order order,
            BigDecimal subtotal) {

        if (order.hasCoupon()
                && subtotal.compareTo(
                new BigDecimal("500000")) >= 0) {

            return order.getCouponValue();
        }

        return BigDecimal.ZERO;
    }

    private BigDecimal calculateLoyaltyDiscount(
            Order order,
            BigDecimal subtotal) {

        if ("GOLD".equals(order.getMemberLevel())) {

            return subtotal.multiply(
                    GOLD_DISCOUNT
            );
        }

        if ("PLATINUM".equals(
                order.getMemberLevel())) {

            return subtotal.multiply(
                    PLATINUM_DISCOUNT
            );
        }

        return BigDecimal.ZERO;
    }

    private BigDecimal calculateShippingFee(
            BigDecimal subtotal,
            int distanceKm) {

        if (subtotal.compareTo(
                FREE_SHIPPING_THRESHOLD) > 0) {

            return BigDecimal.ZERO;
        }

        BigDecimal fee = BASE_SHIPPING_FEE;

        if (distanceKm > 10) {

            int extraKm =
                    distanceKm - 10;

            fee = fee.add(
                    EXTRA_KM_FEE.multiply(
                            BigDecimal.valueOf(
                                    extraKm
                            )
                    )
            );
        }

        return fee;
    }
}
```

---

# Kết luận

Giải pháp tối ưu là thực hiện theo chuỗi:

```text
Tổng tiền gốc
→ Giảm giá sản phẩm
→ Coupon
→ Loyalty Discount
→ Shipping Fee
→ VAT
→ Tổng thanh toán
```

Kết quả Dry-run cho đơn hàng mẫu:

```text
1.057.650 VND
```

Việc sử dụng BigDecimal giúp loại bỏ sai số số thực và đảm bảo độ chính xác tuyệt đối trong các nghiệp vụ tài chính.
