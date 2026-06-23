## 1. Ý đồ thiết kế

Chia thành 3 bước:

- Bước 1: Chọn thuật toán phù hợp.
- Bước 2: Kiểm tra khi chạy nhiều server.
- Bước 3: Sinh code Spring Boot + Redis hoàn chỉnh.

---

## 2. Prompt Bước 1

```text
Bạn là System Engineer.

Tôi cần xây dựng Rate Limiter cho SafePay:
- Mỗi API Key tối đa 100 requests/phút.
- Vượt quá trả HTTP 429.

Hãy:

1. Giải thích Fixed Window và Token Bucket.
2. So sánh ưu nhược điểm.
3. Đề xuất thuật toán phù hợp nhất.
```

### Kết quả AI

| Thuật toán | Ưu điểm | Nhược điểm |
|------------|----------|------------|
| Fixed Window | Dễ làm, nhanh | Có thể burst request |
| Token Bucket | Chính xác hơn | Khó triển khai hơn |

**Kết luận:** Chọn **Fixed Window + Redis** vì đơn giản và phù hợp yêu cầu 100 requests/phút.

---

## 3. Prompt Bước 2

```text
Giả sử hệ thống chạy trên 3 server.

Nếu dùng local memory để lưu biến đếm sẽ có vấn đề gì?

Hãy đề xuất giải pháp dùng Redis làm kho lưu trữ tập trung.
```

### Kết quả AI

**Vấn đề:**

- Server 1 đếm 100 request
- Server 2 đếm 100 request
- Server 3 đếm 100 request

=> Có thể gửi tới 300 request/phút.

**Giải pháp:**

Redis lưu chung:

```text
rate_limit:{apiKey}
```

TTL:

```text
60 giây
```

Mọi server đều đọc/ghi cùng một bộ đếm.

---

## 4. Prompt Bước 3

```text
Bạn là Senior Spring Boot Developer.

Hãy:

1. Phân tích từng bước cách hoạt động của Rate Limiter.
2. Dùng Spring Data Redis.
3. Tạo RateLimiterService.
4. Nếu vượt quá 100 requests thì trả HTTP 429.
5. Nếu Redis lỗi thì ghi log bằng @Slf4j và chặn request.
6. Sinh code Java hoàn chỉnh.
```

### Kết quả AI

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class RateLimiterService {

    private final StringRedisTemplate redisTemplate;

    private static final int LIMIT = 100;

    public boolean allowRequest(String apiKey) {

        try {

            String key = "rate_limit:" + apiKey;

            Long count = redisTemplate.opsForValue().increment(key);

            if (count == 1) {
                redisTemplate.expire(key, Duration.ofMinutes(1));
            }

            return count <= LIMIT;

        } catch (Exception e) {

            log.error("Redis error", e);

            // Fail Closed
            return false;
        }
    }
}
```

```java
if (!rateLimiterService.allowRequest(apiKey)) {
    response.setStatus(429);
    return;
}
```

## Kết luận

- Thuật toán chọn: **Fixed Window**
- Lưu bộ đếm bằng **Redis**
- Hỗ trợ nhiều server
- Trả **HTTP 429** khi vượt giới hạn
- Redis lỗi => **Fail Closed** để bảo vệ hệ thống