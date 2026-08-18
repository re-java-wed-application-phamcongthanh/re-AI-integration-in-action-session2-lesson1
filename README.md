# AI Integration in Action - Session 2: Lesson 1

Repository lưu trữ bài tập **Session 2 - Lesson 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)**.

👉 **Chi tiết bài làm và phân tích:** [Xem tại session2/lesson1/README.md](session2/lesson1/README.md)

---

## 📌 TỔNG QUAN BÀI LÀM

### 1. Đề bài
Phân tích và lựa chọn phương án cấu hình tối ưu nhất cho hệ thống Hybrid AI (Local: Ollama - Qwen, Cloud: OpenRouter - Gemini) bằng Spring Profiles mà không sửa mã nguồn Java.

### 2. Kết luận
- **Phương án tối ưu:** **Phương án B** (Tách riêng `application-local.properties` và `application-cloud.properties`).
- **Lý do:** Đảm bảo tính đóng gói, tránh lỗi xung đột `NoUniqueBeanDefinitionException` giữa các bean `ChatModel`, không bị phụ thuộc vào biến môi trường `OPENROUTER_API_KEY` khi chạy ở môi trường phát triển cục bộ (Local).

---

## 📂 CẤU TRÚC THƯ MỤC
```text
.
├── README.md
└── session2/
    └── lesson1/
        ├── README.md
        └── src/
            └── main/
                └── resources/
                    ├── application.properties
                    ├── application-local.properties
                    └── application-cloud.properties
```
