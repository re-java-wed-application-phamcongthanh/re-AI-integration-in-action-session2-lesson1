# BÀI TẬP SESSION 2 - LESSON 1: CẤU HÌNH ĐA MÔI TRƯỜNG (SPRING PROFILES TRONG SPRING AI)

## 📌 THÔNG TIN BÀI LÀM
- **Môn học:** AI Integration in Action
- **Bài học:** Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)
- **Học viên thực hiện:** Phạm Công Thành

---

## 🎯 ĐỀ BÀI & BỐI CẢNH

### 1. Bối cảnh
Hệ thống CRM của doanh nghiệp vận hành theo mô hình **Hybrid AI**:
- **Development/Testing (Local):** Sử dụng mô hình mã nguồn mở **Qwen** chạy local thông qua **Ollama** để tiết kiệm chi phí và bảo mật dữ liệu thử nghiệm.
- **Staging/Production (Cloud):** Sử dụng mô hình **Gemini của Google** thông qua **OpenRouter** (API Aggregator tương thích chuẩn OpenAI) để đảm bảo hiệu năng và chất lượng phản hồi cao.

**Yêu cầu:** Cấu hình Spring Boot sao cho có thể chuyển đổi linh hoạt giữa hai môi trường này thông qua cấu hình properties mà **không cần sửa đổi bất kỳ dòng mã nguồn Java nào**.

---

## 🏆 KẾT QUẢ ĐÁNH GIÁ VÀ LỰA CHỌN

| Phương án | Đánh giá | Trạng thái |
| :--- | :--- | :---: |
| **Phương án A** *(Gộp chung cấu hình trong application.properties)* | Gây xung đột Bean `ChatModel`, phụ thuộc biến môi trường không cần thiết | ❌ Không đạt |
| **Phương án B** *(Tách file theo Profile: `application-local.properties`, `application-cloud.properties`)* | Chuẩn hóa Spring Profiles, đóng gói tốt, tương thích tuyệt đối với Spring AI Auto-configuration |  **TỐI ƯU NHẤT** |
| **Phương án C** *(Tự đặt key cấu hình riêng trong application.properties)* | Sai chuẩn Spring AI properties, vô hiệu hóa Auto-configuration, bắt buộc phải viết mã Java | ❌ Không đạt |

---

## 📖 PHÂN TÍCH CHI TIẾT

### 1. Phân tích lý do Phương án B là TỐI ƯU NHẤT

```properties
# application.properties (Cấu hình chung & kích hoạt profile mặc định)
spring.profiles.active=local

# application-local.properties (Cấu hình môi trường Local - Ollama)
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b

# application-cloud.properties (Cấu hình môi trường Cloud/Prod - OpenRouter Gemini)
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

#### a. Cơ chế hoạt động của Spring Profiles:
- Spring Boot tự động nhận diện và nạp các file cấu hình theo quy tắc đặt tên `application-{profile}.properties`.
- Khi `spring.profiles.active=local`, Spring Boot chỉ nạp các thuộc tính trong `application.properties` và `application-local.properties`.
- Khi triển khai lên môi trường Cloud/Production, ta chỉ cần truyền biến môi trường `SPRING_PROFILES_ACTIVE=cloud` hoặc tham số dòng lệnh `--spring.profiles.active=cloud` (ví dụ trong Docker container, Kubernetes Pod, hoặc CI/CD pipeline).

#### b. Tính đóng gói (Encapsulation) & Phân tách mối quan tâm (Separation of Concerns):
- Cấu hình của môi trường nào được cô lập hoàn toàn trong file của môi trường đó.
- Khi chạy ở môi trường `local`, ứng dụng **không đòi hỏi biến môi trường `OPENROUTER_API_KEY`**, giúp lập trình viên mới tham gia dự án có thể chạy ngay mà không bị lỗi thiếu khóa API.

#### c. Tương thích hoàn hảo với Spring AI Auto-Configuration:
- Spring AI cung cấp các `AutoConfiguration` riêng biệt (`OllamaAutoConfiguration` và `OpenAiAutoConfiguration`) có điều kiện kích hoạt (`@ConditionalOnProperty`).
- Khi ở profile `local`, chỉ có `spring.ai.ollama.*` tồn tại $\rightarrow$ Spring AI chỉ tạo đúng **1 Bean `ChatModel` (Ollama)** duy nhất vào ApplicationContext.
- Khi chuyển sang profile `cloud`, chỉ có `spring.ai.openai.*` tồn tại $\rightarrow$ Spring AI chỉ tạo đúng **1 Bean `ChatModel` (OpenAI)**.
- Nhờ đó, bất kỳ Service Java nào inject `@Autowired private ChatModel chatModel;` đều hoạt động trơn tru mà không xảy ra bất kỳ xung đột nào và **không cần sửa một dòng code Java nào**.

---

### 2. Phân tích lỗi kỹ thuật và hạn chế của Phương án A

```properties
# application.properties (Gộp chung)
spring.profiles.active=local
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

#### ❌ Các lỗi kỹ thuật nghiêm trọng:
1. **Lỗi xung đột Bean (`NoUniqueBeanDefinitionException`):**
   - Cả hai nhóm cấu hình `spring.ai.ollama.*` và `spring.ai.openai.*` đều được kích hoạt đồng thời trong cùng một context.
   - Spring AI sẽ cố gắng khởi tạo cả `OllamaChatModel` lẫn `OpenAiChatModel`.
   - Cả hai class này đều implement chung interface `org.springframework.ai.chat.model.ChatModel`.
   - Khi inject `ChatModel` vào service, ứng dụng sẽ sập ngay lúc khởi động (Application startup failure) do lỗi `NoUniqueBeanDefinitionException: expected single matching bean but found 2: ollamaChatModel, openAiChatModel`.
2. **Lỗi thiếu biến môi trường khi khởi động Local:**
   - Dòng `spring.ai.openai.api-key=${OPENROUTER_API_KEY}` nằm trực tiếp trong `application.properties`.
   - Nếu developer chạy local mà không cấu hình biến môi trường `OPENROUTER_API_KEY`, Spring Boot sẽ báo lỗi:
     `Could not resolve placeholder 'OPENROUTER_API_KEY' in value "${OPENROUTER_API_KEY}"`.
3. **Mất tác dụng của Profiles:**
   - Mặc dù khai báo `spring.profiles.active=local`, nhưng việc dồn tất cả properties vào cùng một file khiến profile trở nên vô nghĩa.

---

### 3. Phân tích lỗi kỹ thuật và hạn chế của Phương án C

```properties
# application.properties (Tự thiết lập key cấu hình riêng)
spring.ai.active-model-type=ollama
spring.ai.ollama.url=http://localhost:11434
spring.ai.openai.url=https://openrouter.ai/api/v1
```

#### ❌ Các lỗi kỹ thuật nghiêm trọng:
1. **Sai quy chuẩn đặt tên thuộc tính của Spring AI (Non-standard Properties):**
   - Thuộc tính chuẩn của Spring AI cho URL là `spring.ai.ollama.base-url` và `spring.ai.openai.base-url` (chứ không phải `.url`).
   - Thuộc tính `spring.ai.active-model-type` là một thuộc tính tùy biến cá nhân, không nằm trong quy chuẩn của Spring AI framework.
2. **Vô hiệu hóa cơ chế Auto-Configuration:**
   - Do tên thuộc tính không khớp với `@ConfigurationProperties` của Spring AI, các Auto-Configuration classes sẽ không đọc được thông số kết nối.
   - Kết quả: Không có Bean `ChatModel` nào được tự động tạo sẵn.
3. **Bắt buộc phải can thiệp và viết mã Java thủ công (Vi phạm yêu cầu đề bài):**
   - Để sử dụng được các thuộc tính tự chế này, lập trình viên buộc phải viết thêm các class Java cấu hình (`@Configuration`, `@Bean`) tự parse chuỗi `spring.ai.active-model-type` và khởi tạo client bằng tay. Điều này vi phạm trực tiếp yêu cầu cốt lõi của đề bài: *"không cần sửa đổi bất kỳ dòng mã nguồn Java nào"*.
4. **Thiếu các thông số vận hành quan trọng:**
   - Thiếu cấu hình tên mô hình (`chat.options.model`) và API Key (`api-key`).

---

## 🛠️ CẤU TRÚC THỰC HIỆN TRONG PROJECT

```text
re-AI-integration-in-action-session2-lesson1/
├── README.md
└── session2/
    └── lesson1/
        ├── README.md
        ├── src/
        │   └── main/
        │       └── resources/
        │           ├── application.properties
        │           ├── application-local.properties
        │           └── application-cloud.properties
```
