# Đáp án Bài 5: Dò lỗi & Đóng gói — Cơ chế tự sửa lỗi (Error Feedback Loop)

## 1. Mã nguồn Java hoàn chỉnh — SelfHealingExtractionService

```java
import com.fasterxml.jackson.core.JsonProcessingException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class SelfHealingExtractionService {

    private static final Logger log = LoggerFactory.getLogger(SelfHealingExtractionService.class);

    private final ChatModel chatModel;

    public SelfHealingExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    /**
     * Trích xuất CandidateExtraction từ văn bản thô, có cơ chế tự sửa lỗi
     * bằng cách gửi lại thông điệp lỗi Jackson cho AI tự nhận diện và sửa.
     *
     * @param rawText    văn bản thô cần trích xuất
     * @param maxRetries số lần thử lại tối đa khi parse JSON thất bại
     * @return đối tượng trích xuất thành công, hoặc đối tượng fallback nếu vượt quá số lần thử
     */
    public CandidateExtraction extractWithRetry(String rawText, int maxRetries) {
        BeanOutputConverter<CandidateExtraction> converter =
                new BeanOutputConverter<>(CandidateExtraction.class);
        String formatInstructions = converter.getFormatInstructions();

        // Prompt gốc, dùng làm nền cho lần gọi đầu tiên và các lần retry sau
        StringBuilder promptBuilder = new StringBuilder("""
                Bạn là hệ thống trích xuất thông tin ứng viên tự động.
                Trích xuất thông tin từ văn bản dưới đây, chỉ trả về JSON thuần,
                không markdown, không lời giải thích.

                Văn bản:
                \"\"\"
                %s
                \"\"\"

                %s
                """.formatted(rawText, formatInstructions));

        String lastRawResponse = null;

        for (int attempt = 1; attempt <= maxRetries; attempt++) {
            try {
                log.info("Lần thử #{}: gửi prompt tới model", attempt);

                String rawResponse = chatModel.call(new Prompt(promptBuilder.toString()))
                        .getResult().getOutput().getText();

                lastRawResponse = rawResponse;
                String cleaned = rawResponse.replaceAll("```json|```", "").trim();

                CandidateExtraction result = converter.convert(cleaned);
                log.info("Lần thử #{}: parse JSON thành công", attempt);
                return result;

            } catch (Exception ex) {
                // Bắt rộng Exception vì BeanOutputConverter có thể ném nhiều loại lỗi runtime
                // bọc quanh JsonProcessingException, không chỉ riêng JsonProcessingException
                log.error("Lần thử #{}: parse JSON thất bại - {}", attempt, ex.getMessage());

                if (attempt == maxRetries) {
                    // Đã hết số lần thử, dừng vòng lặp, chuyển sang fallback bên dưới
                    break;
                }

                // Cộng dồn thông điệp lỗi vào prompt để AI tự nhận diện và sửa lại
                promptBuilder.append("""

                        --- LƯU Ý QUAN TRỌNG ---
                        Kết quả JSON bạn vừa trả về ở lần trước bị lỗi và KHÔNG parse được.
                        Nội dung bạn đã trả về (có lỗi):
                        \"\"\"
                        %s
                        \"\"\"

                        Thông báo lỗi kỹ thuật cụ thể: %s

                        Hãy sửa lại và CHỈ trả về đúng một chuỗi JSON hợp lệ, khắc phục lỗi trên,
                        không lặp lại lỗi cũ, không thêm markdown hay lời giải thích.
                        """.formatted(lastRawResponse, ex.getMessage()));
            }
        }

        // Vượt quá maxRetries: trả về đối tượng fallback mặc định thay vì ném lỗi ra ngoài
        log.error("Đã vượt quá {} lần thử, trả về đối tượng fallback mặc định", maxRetries);
        return buildFallbackExtraction();
    }

    /**
     * Đối tượng fallback mặc định khi AI liên tục không trả về JSON hợp lệ.
     * Đảm bảo hệ thống ETL không bị crash, có thể ghi nhận là bản ghi cần
     * nhân viên xử lý thủ công thay vì để lỗi 500 lan ra ngoài.
     */
    private CandidateExtraction buildFallbackExtraction() {
        return new CandidateExtraction(
                "",             // fullName rỗng -> đánh dấu cần xử lý thủ công
                "",
                "",
                List.of(),
                0
        );
    }
}
```

### Giải thích các điểm thiết kế chính

- **Cộng dồn lỗi vào prompt (error feedback)**: mỗi lần retry, `promptBuilder` được nối thêm đoạn mô tả rõ nội dung JSON lỗi trước đó và thông điệp lỗi kỹ thuật (`ex.getMessage()`) từ Jackson — kỹ thuật này giúp AI "nhìn thấy" chính xác nó đã sai ở đâu (ví dụ thiếu dấu ngoặc, sai kiểu dữ liệu) thay vì chỉ được yêu cầu "thử lại" một cách mơ hồ.
- **Bắt `Exception` thay vì chỉ `JsonProcessingException`**: `BeanOutputConverter.convert()` của Spring AI thường bọc lỗi Jackson bên trong các runtime exception khác (ví dụ liên quan tới việc parse cấu trúc không khớp record), nên bắt rộng hơn để đảm bảo không bỏ sót trường hợp lỗi.
- **Vòng lặp `for` với điều kiện dừng rõ ràng**: dừng đúng khi `attempt == maxRetries`, tránh vòng lặp vô hạn hoặc gọi API quá số lần cho phép.
- **Fallback an toàn thay vì ném lỗi**: trả về một `CandidateExtraction` rỗng có thể nhận diện được (ví dụ `fullName` rỗng) để tầng Service/Controller phía trên có thể kiểm tra và đánh dấu bản ghi này là "cần xử lý thủ công", thay vì để lỗi 500 lan ra tới client.

## 2. Phân tích trade-off của cơ chế Self-Healing

### Về chi phí token

- Mỗi lần retry đều phải gửi lại **toàn bộ prompt gốc cộng dồn thêm phần lỗi** của các lần trước, khiến độ dài prompt tăng dần theo từng lần thử — lần retry thứ 2 sẽ tốn nhiều token hơn lần đầu, lần thứ 3 tốn nhiều hơn nữa.
- Với `maxRetries` lớn (ví dụ 5), trường hợp xấu nhất chi phí token có thể tăng gấp nhiều lần so với một lần gọi thành công duy nhất — cần cân nhắc giới hạn `maxRetries` ở mức hợp lý (thường 2-3 là đủ) để tránh chi phí tăng phi tuyến không kiểm soát.
- Có thể tối ưu bằng cách chỉ gửi lại phần tóm tắt lỗi thay vì toàn bộ văn bản gốc + toàn bộ lịch sử lỗi ở mỗi lần retry, nếu văn bản gốc dài.

### Về Latency (độ trễ phản hồi)

- Mỗi lần retry là một lượt gọi API tuần tự (đồng bộ), nên tổng thời gian phản hồi cho client sẽ là **tổng thời gian của tất cả các lần gọi cộng lại**, không phải chỉ một lần. Nếu mỗi lượt gọi model mất 3-5 giây, 3 lần retry có thể khiến tổng thời gian xử lý lên tới 10-15 giây.
- Với các API đồng bộ (blocking) như trong REST Controller thông thường, latency tăng cao ảnh hưởng trực tiếp đến trải nghiệm người dùng (client phải chờ lâu hơn nhiều so với dự kiến ban đầu) và tăng nguy cơ timeout ở tầng gateway/reverse proxy nếu không cấu hình timeout đủ dài.
- Có thể cải thiện bằng cách chạy các bước validate/retry ở chế độ bất đồng bộ (async) hoặc dùng WebFlux/`Mono` để không chặn thread trong lúc chờ retry.

### Về độ tin cậy hệ thống (Reliability)

- **Ưu điểm rõ rệt**: cơ chế self-healing giúp hệ thống tự phục hồi khỏi các lỗi tạm thời hoặc lỗi định dạng nhỏ của model (ví dụ model quên đóng ngoặc, thừa dấu phẩy) mà không cần con người can thiệp — tăng đáng kể tỷ lệ request thành công so với việc chỉ gọi 1 lần rồi bỏ cuộc.
- **Có giới hạn**: self-healing chỉ hiệu quả với các lỗi **định dạng/cú pháp JSON**, không giải quyết được các lỗi **ngữ nghĩa** (ví dụ model hiểu sai hoàn toàn yêu cầu nghiệp vụ, hoặc bịa đặt dữ liệu không có trong văn bản gốc — vì JSON vẫn hợp lệ về cú pháp nên converter không hề báo lỗi).
- **Fallback là lớp bảo vệ cuối cùng, không phải giải pháp**: khi trả về đối tượng fallback rỗng, hệ thống tránh được crash nhưng bản chất vẫn là "xử lý thất bại" — cần có cơ chế giám sát/log riêng (ví dụ đếm số lượng bản ghi rơi vào fallback mỗi ngày) để phát hiện sớm nếu tỷ lệ lỗi tăng bất thường, thay vì để fallback âm thầm che giấu vấn đề thực sự của hệ thống (ví dụ model bị lỗi cấu hình, hoặc prompt không còn phù hợp).
- **Kết luận cân bằng**: self-healing là kỹ thuật hợp lý để tăng độ tin cậy cho hệ thống production, nhưng phải đánh đổi bằng chi phí token và latency tăng thêm — nên giới hạn số lần retry ở mức vừa đủ (2-3 lần) và luôn có cơ chế giám sát tỷ lệ fallback để không biến "tự sửa lỗi" thành "che giấu lỗi".
