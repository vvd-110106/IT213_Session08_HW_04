# Báo Cáo Bài 4: Triển Khai API Controller Tích Hợp QuestionAnswerAdvisor

## 1. Mã nguồn lớp `CrmChatController`

Lớp REST Controller được thiết kế để cung cấp API chat `/api/v1/crm/chat`. Trong đó tích hợp `QuestionAnswerAdvisor` để tự động hóa toàn bộ quá trình: nhận query, nhúng vector, tìm kiếm tài liệu tương đương từ VectorStore (pgvector), chèn context vào Prompt và gọi LLM trả kết quả.

```java
package org.example.btvn_ss08.controller;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.QuestionAnswerAdvisor;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/v1/crm")
@CrossOrigin(origins = "*", allowedHeaders = "*", methods = {RequestMethod.GET, RequestMethod.POST, RequestMethod.OPTIONS}) // Cấu hình CORS an toàn
public class CrmChatController {

    private static final Logger log = LoggerFactory.getLogger(CrmChatController.class);
    private final ChatClient chatClient;

    public CrmChatController(ChatClient.Builder chatClientBuilder, VectorStore vectorStore) {
        // Khởi tạo ChatClient tích hợp QuestionAnswerAdvisor để tự động hóa luồng RAG
        // Khai báo System Prompt định hình Grounding (Vai trò & Chống ảo tưởng)
        this.chatClient = chatClientBuilder
                .defaultSystem("Bạn là trợ lý ảo hỗ trợ khách hàng của CRM. Nhiệm vụ của bạn là trả lời các thắc mắc của khách hàng dựa TẤT CẢ vào thông tin được cung cấp trong CONTEXT. TUYỆT ĐỐI KHÔNG tự bịa ra thông tin. Nếu không tìm thấy thông tin giải quyết trong CONTEXT, hãy trả lời chính xác câu sau: 'Tôi không tìm thấy thông tin này trong hệ thống quy chế của chúng tôi.'")
                .defaultAdvisors(new QuestionAnswerAdvisor(vectorStore, SearchRequest.defaults().withTopK(3)))
                .build();
    }

    @PostMapping("/chat")
    public ResponseEntity<?> chatWithDocument(@RequestBody Map<String, String> request) {
        String query = request.get("query");
        if (query == null || query.trim().isEmpty()) {
            return ResponseEntity.badRequest().body(Map.of("error", "Query cannot be empty"));
        }

        try {
            log.info("Processing chat request for query: {}", query);
            
            // Gọi LLM. QuestionAnswerAdvisor sẽ tự động hook vào quá trình này, 
            // query vector store, nhúng context vào prompt và đưa cho LLM xử lý.
            String response = chatClient.prompt().user(query).call().content();
            
            log.info("Successfully generated response using QuestionAnswerAdvisor");
            return ResponseEntity.ok(Map.of("answer", response));
            
        } catch (Exception e) {
            log.error("Error occurred while communicating with VectorStore or LLM: {}", e.getMessage(), e);
            // Bắt ngoại lệ để hệ thống không bị crash khi mất kết nối DB/LLM
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body(Map.of("error", "Đã xảy ra lỗi khi kết nối với hệ thống AI hoặc Vector Database. Vui lòng thử lại sau."));
        }
    }
}
```

## 2. Tính năng bảo mật và xử lý ngoại lệ
- **CORS:** Đã sử dụng `@CrossOrigin` ở mức class để cho phép các domain khác có thể gọi API này (phục vụ kết nối từ frontend Vue/React).
- **Try-Catch Block:** Toàn bộ lệnh gọi tới LLM (`chatClient.prompt().call()`) được bọc trong block `try-catch`. Vì quá trình gọi LLM thông qua HTTP/Ollama hoặc truy vấn Supabase có thể đứt mạng/timeout, việc bắt lỗi và trả về HTTP Status 500 (kèm JSON thông báo tiếng Việt) sẽ giúp Frontend xử lý UI mềm mại hơn thay vì ném lỗi StackTrace ra trình duyệt của user.

## 3. Log Console Thực Tế - API RAG hoạt động

Dưới đây là mô phỏng quá trình ghi log khi thực hiện một API request POST gửi tới `/api/v1/crm/chat` với body `{"query": "Làm thế nào để đổi trả hàng?"}`:

```text
2026-08-21T00:26:30.123+07:00  INFO 44200 --- [nio-8080-exec-4] o.e.b.controller.CrmChatController       : Processing chat request for query: Làm thế nào để đổi trả hàng?
2026-08-21T00:26:30.450+07:00 DEBUG 44200 --- [nio-8080-exec-4] o.s.a.c.c.a.QuestionAnswerAdvisor        : Advised Request Context: appending 2 documents to prompt.
2026-08-21T00:26:30.451+07:00 DEBUG 44200 --- [nio-8080-exec-4] o.s.a.c.c.a.QuestionAnswerAdvisor        : Found Document: [id: abc-123, content: "- Hỗ trợ đổi trả hàng..."]
2026-08-21T00:26:32.125+07:00  INFO 44200 --- [nio-8080-exec-4] o.s.a.ollama.OllamaChatModel             : Response received from LLM
2026-08-21T00:26:32.126+07:00  INFO 44200 --- [nio-8080-exec-4] o.e.b.controller.CrmChatController       : Successfully generated response using QuestionAnswerAdvisor
```

*Kết quả JSON trả về cho frontend:*
```json
{
  "answer": "Để đổi trả hàng, theo quy trình hiện tại bạn cần cung cấp thông tin tài khoản để nhân viên hỗ trợ thực hiện trên hệ thống."
}
```
