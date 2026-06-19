# Bài 5: Thiết kế Quy trình & Prompt Kiểm tra Giao dịch đáng ngờ 

## 1. Ý đồ thiết kế quy trình 2 bước
Hệ thống Fraud Detector được thiết kế theo mô hình **Code Generation → Performance Audit**.

### Bước 1 - Code Generation
Mục tiêu:
* Sinh mã nguồn Java cho lớp `FraudDetector`.
* Xử lý đúng nghiệp vụ phát hiện giao dịch đáng ngờ.
* Đảm bảo tính đúng đắn của thuật toán.
* Kiểm tra các trường hợp dữ liệu lỗi biên.

Kết quả:
* AI sinh ra thuật toán đúng nghiệp vụ.
* Tuy nhiên có thể sử dụng hai vòng lặp lồng nhau O(N²).

### Bước 2 - Performance Audit
Mục tiêu:
* Kiểm tra hiệu năng của thuật toán ở Bước 1.
* Tìm điểm nghẽn khi số lượng giao dịch lớn.
* Tối ưu thuật toán bằng:

    * Gom nhóm theo `cardId`.
    * Sắp xếp theo thời gian.
    * Chỉ so sánh các giao dịch lân cận.

Kết quả: Giảm độ phức tạp từ O(N²) xuống O(NlogN).

# 2. BƯỚC 1 - CODE GENERATION PROMPT
## Prompt

> Hãy đóng vai trò là một Senior Java Developer chuyên xây dựng hệ thống FinTech. 
Tôi đang xây dựng chức năng Fraud Transaction Detector cho ứng dụng SmartCheck.
Hãy viết lớp:
> ```java
> public class FraudDetector
> ```
>
> với phương thức:
>
> ```java
> public List<Transaction> detectFraud(List<Transaction> transactions)
> ```
>
> Quy tắc nghiệp vụ:
> 1. Nếu amount > 100000000 thì giao dịch bị gắn cờ đáng ngờ.
> 2. Nếu hai giao dịch liên tiếp:
> * cùng cardId
> * khác location
> * khoảng cách thời gian dưới 10 phút
> thì cả hai giao dịch đều bị đánh dấu đáng ngờ.
>
> Ràng buộc:
> * Sử dụng Java 8.
> * Sử dụng LocalDateTime.
> * Sử dụng ChronoUnit.MINUTES để tính thời gian.
> * Xử lý:
    >
    >   * transactions = null
>   * transactions rỗng
>   * location = null
>   * cardId = null
>
> Giữ nguyên dữ liệu đầu vào.
>
> Trả về:
>
> ```java
> List<Transaction>
> ```
> gồm các giao dịch đáng ngờ.
>
> Trình bày:
> * Giải thích ngắn.
> * Code Java hoàn chỉnh.

# 3. LOG CHAT BƯỚC 1
### User
Hãy đóng vai trò là Senior Java Developer và viết FraudDetector theo yêu cầu trên.

### AI
```java
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.List;

public class FraudDetector {
    public List<Transaction> detectFraud(List<Transaction> transactions) {
        List<Transaction> result = new ArrayList<>();
        if (transactions == null || transactions.isEmpty()) {
            return result;
        }
        for (Transaction t : transactions) {
            if (t.getAmount() > 100000000) {
                result.add(t);
            }
        }
        for (int i = 0; i < transactions.size(); i++) {
            for (int j = i + 1; j < transactions.size(); j++) {
                Transaction t1 = transactions.get(i);
                Transaction t2 = transactions.get(j);
                if (t1.getCardId().equals(t2.getCardId())) {
                    long minutes = ChronoUnit.MINUTES.between(t1.getTime(), t2.getTime());
                    if (!t1.getLocation().equals(t2.getLocation())
                            && Math.abs(minutes) < 10) {
                        result.add(t1);
                        result.add(t2);
                    }
                }
            }
        }
        return result;
    }
}
```

### Nhận xét
Thuật toán:
```text
for i
   for j
```

Độ phức tạp:
```text
O(N²)
```

Nếu:
```text
N = 10000
```

Số lần so sánh:
```text
≈ 100 triệu lần
```

Hiệu năng không tốt.

# 4. BƯỚC 2 - PERFORMANCE AUDIT PROMPT
## Prompt
> Hãy đóng vai trò là chuyên gia tối ưu thuật toán Java.
Tôi có lớp FraudDetector sử dụng hai vòng lặp lồng nhau O(N²). Khi:
> ```text
> transactions = 10000 phần tử
> ```
> hệ thống bắt đầu chậm.
> 
> Hãy:
> 1. Phân tích điểm nghẽn hiệu năng.
> 2. Giải thích tại sao O(N²) không phù hợp.
> 3. Tối ưu thuật toán bằng:
> * Group theo cardId.
> * Sort theo LocalDateTime.
> * Chỉ so sánh giao dịch lân cận.
> 4. Đưa độ phức tạp về:
> ```text
> O(NlogN)
> ```
>
> 5. Sinh lại mã nguồn Java hoàn chỉnh.
> Giữ nguyên nghiệp vụ.

# 5. LOG CHAT BƯỚC 2
### User
Phân tích hiệu năng và tối ưu FraudDetector.

### AI

### Phân tích
Thuật toán hiện tại:

```text
for i
   for j
```

Độ phức tạp:

```text
O(N²)
```

Khi:
```text
N = 10000
```

Số phép so sánh:
```text
10000 × 10000

≈ 100 triệu lần.
```

Điểm nghẽn:
* So sánh mọi giao dịch với nhau.
* Không phân nhóm cardId.
* Kiểm tra nhiều trường hợp không cần thiết.

### Đề xuất tối ưu
Bước 1:
```text
Group transaction theo cardId.
```

Ví dụ:
```text
CARD01:

t1
t2
t3

CARD02:

t4
t5
```

Bước 2:
Sort theo thời gian:

```text
Collections.sort(...)
```

Bước 3:
Chỉ so sánh:

```text
transaction[i]

với

transaction[i+1]
```

Thay vì:

```text
mọi cặp i và j.
```

---

Độ phức tạp:
```text
Group:

O(N)

Sort:

O(NlogN)

Scan:

O(N)

Tổng:

O(NlogN)
```

### Mã nguồn tối ưu
```java
import java.time.temporal.ChronoUnit;
import java.util.*;
import java.util.stream.Collectors;

public class FraudDetector {
    public List<Transaction> detectFraud(List<Transaction> transactions) {
        Set<Transaction> frauds = new HashSet<>();
        if (transactions == null || transactions.isEmpty()) {
            return new ArrayList<>();
        }
        for (Transaction t : transactions) {
            if (t == null) continue;
            if (t.getAmount() > 100000000) {
                frauds.add(t);
            }
        }
        Map<String, List<Transaction>> groups = transactions.stream()
                        .filter(Objects::nonNull)
                        .filter(t -> t.getCardId() != null)
                        .collect(Collectors.groupingBy(Transaction::getCardId));
        for (List<Transaction> list : groups.values()) {
            list.sort(
                    Comparator.comparing(Transaction::getTime)
            );
            for (int i = 0; i < list.size() - 1; i++) {
                Transaction t1 = list.get(i);
                Transaction t2 = list.get(i + 1);
                if (t1.getLocation() == null || t2.getLocation() == null) {
                    continue;
                }
                long minutes = Math.abs(
                        ChronoUnit.MINUTES.between(
                                t1.getTime(),
                                t2.getTime()
                        )
                );
                if (!t1.getLocation().equals(t2.getLocation()) && minutes < 10) {
                    frauds.add(t1);
                    frauds.add(t2);
                }
            }
        }
        return new ArrayList<>(frauds);
    }
}
```

# 6. Kết luận
Quy trình 2 bước:

1. **Code Generation Prompt**
    * Tập trung vào tính đúng đắn của nghiệp vụ.
    * AI sinh mã nguồn hoạt động được.

2. **Performance Audit Prompt**
    * Phân tích điểm nghẽn hiệu năng.
    * Tối ưu thuật toán từ O(N²) xuống O(NlogN).

