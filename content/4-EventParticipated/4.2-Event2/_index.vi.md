---
title: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “Building and Operating AI Agents”

### Mục Đích Của Sự Kiện

- Chia sẻ góc nhìn thực tế về khoảng cách giữa bản thử nghiệm AI (**prototype**) và hệ thống vận hành thực tế (**production**) trên cloud.
- Giới thiệu các thách thức khi triển khai AI trong doanh nghiệp và nền tảng **Amazon Bedrock AgentCore**.
- Hướng dẫn thiết kế kiến trúc điều phối nhiều AI Agent có kiểm soát (**controlled agent orchestration**) với **Strands Agents SDK**.
- Củng cố tư duy bảo mật (**least privilege**, guardrails), giám sát (**observability**) và kiểm soát chi phí cho hệ thống AI/Cloud.

### Danh Sách Diễn Giả

- **Khang Dương** - FCAJ Member (*From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud*)
- **Nguyễn Lâm Anh** - AI Engineer, FCAJ (*AI in Enterprise: Enterprise Challenges and Amazon Bedrock AgentCore – Part 2*)
- **Nghị** - FCAJ Member (*Strands: Controlled Agent Orchestration*)

### Nội Dung Nổi Bật

#### Khoảng cách giữa Prototype và Production
- Bản demo chạy tốt trên máy cá nhân vẫn dễ sụp đổ khi gặp người dùng thật, lưu lượng đồng thời hoặc dữ liệu bất thường.
- Thiếu phân quyền rõ ràng → Rủi ro rò rỉ dữ liệu hoặc agent gọi API ngoài phạm vi.
- Thiếu log, timeout và retry có kiểm soát → Khó khoanh vùng lỗi và dễ phát sinh chi phí đột biến.

#### Ba trụ cột Enterprise AI trên Cloud (*Khang Dương*)
Chuyển từ prototype lên production đòi hỏi tuân thủ đồng thời 3 trụ cột:

- **Secure**: Bảo mật định danh, IAM phân quyền tối thiểu, cô lập dữ liệu và guardrails đầu vào/đầu ra.
- **Reliable**: Kiểm soát lỗi, timeout, retry có giới hạn và theo dõi chi tiết từng bước xử lý.
- **Scalable**: Kiến trúc tách biệt, dễ mở rộng theo lưu lượng thực tế mà vẫn tối ưu chi phí.

#### Thách thức AI trong doanh nghiệp & Amazon Bedrock AgentCore (*Nguyễn Lâm Anh*)
- **Enterprise Challenges**: Tích hợp dữ liệu nội bộ an toàn, kiểm soát quyền theo người dùng, quản lý bộ nhớ ngữ cảnh (memory), truy vết hành vi agent và ngăn vượt ngân sách.
- **Amazon Bedrock AgentCore**: Chuẩn hóa hạ tầng runtime, gateway, identity và observability cho AI Agent, giúp đội kỹ thuật tập trung vào logic nghiệp vụ thay vì tự dựng lại toàn bộ nền tảng.
- **Defense-in-depth**: Kiểm thử đầu-cuối và đặt ranh giới quyền hạn rõ ràng trước khi trao quyền gọi công cụ cho agent.

#### Strands: Controlled Agent Orchestration (*Nghị*)
- **Kiến trúc thực tế**: `User → FastAPI → Strands Router → (qa_agent với search_policy / FAISS | ticket_agent) → API Response`.
- **Tách vai trò chuyên biệt**: `Strands Router` phân loại ý định để giao việc cho `qa_agent` (tra cứu chính sách nội bộ bằng **FAISS**) hoặc `ticket_agent` (xử lý tác vụ nghiệp vụ).
- **Lợi ích**: Giảm ảo giác (hallucination), kiểm soát chặt phạm vi công cụ, dễ gỡ lỗi từng nhánh và dễ mở rộng.

#### An toàn, Guardrails & Observability
- **Least privilege cho tool/API**: Mỗi agent hoặc dịch vụ chỉ được gọi đúng những API nằm trong phạm vi cho phép.
- **Human oversight**: Giữ bước xác nhận hoặc giám sát của con người cho các hành động rủi ro cao.
- **Tracing & Cost Guardrails**: Ghi log có cấu trúc, đặt cảnh báo lỗi và giới hạn ngân sách ngay từ đầu.

### Những Gì Học Được

#### Tư Duy Thiết Kế
- **Production-first mindset**: Một hệ thống AI tốt không chỉ nằm ở prompt hay model, mà nằm ở kỷ luật kỹ thuật bao quanh nó.
- **Single responsibility**: Chia nhỏ nhiệm vụ cho từng agent/dịch vụ chuyên biệt thay vì dồn hết vào một luồng duy nhất.
- **Bounded scope**: Luôn xác định rõ phạm vi hành động, số bước lặp và quyền truy cập dữ liệu.

#### Kiến Trúc Kỹ Thuật
- **Controlled orchestration**: Hiểu cách dùng `Router + Sub-Agents` (**Strands Agents**) để điều phối luồng xử lý rõ ràng, có thể dự đoán.
- **RAG & semantic retrieval**: Kết hợp **FAISS** cho công cụ `search_policy` giúp câu trả lời bám sát dữ liệu gốc.
- **Observability spectrum**: Kết hợp structured logging, tracing, metric và cảnh báo tự động để giải thích được từng quyết định của hệ thống.

#### Chiến Lược Vận Hành Production
- **Defense-in-depth**: Kết hợp IAM least privilege, guardrails, throttling và kiểm tra dữ liệu đầu vào/đầu ra ở mọi lớp.
- **Cost awareness**: Kiểm soát timeout, retry và đặt budget alert để tránh chi phí ngoài dự kiến.
- **Iterative rollout**: Thử nghiệm từng phần nhỏ, đo lường lỗi/độ trễ trước khi mở rộng quy mô.

### Ứng Dụng Vào Công Việc

- **Tách biệt IAM theo miền nghiệp vụ**: Duy trì 11 hàm Lambda tách riêng IAM role trong `aws-backend/template.yaml` của dự án **Zombie Slayer**, bảo vệ Confused Deputy với `aws:SourceArn` và `aws:SourceAccount`.
- **Tăng độ tin cậy & quan sát hệ thống**: Vận hành `ZombieSlayer-Ops-Dashboard`, 6 CloudWatch Alarms, `AnalyticsQueue` + `AnalyticsDLQ` (`ReportBatchItemFailures`) và `MonthlyFreeTierBudget` ($5/tháng).
- **Bảo mật API đầu vào**: Áp dụng throttling (`40` burst / `20` req/s), xác thực JWT và khóa các API tự sửa phần thưởng từ client.
- **Định hướng mở rộng AI Agent**: Thử nghiệm mô hình `Router + Sub-Agents` (**Strands Agents**) để xây dựng trợ lý AI truy vấn số liệu **Amazon Athena** (`game_events`) và hỗ trợ người chơi theo ngữ cảnh game.

### Trải nghiệm trong event

Tham gia buổi workshop trực tiếp **“Building and Operating AI Agents”** sáng thứ Bảy ngày **14/11/2026** tại **Tầng 26, tòa nhà Bitexco Financial Tower** là một trải nghiệm rất bổ ích, giúp tôi có cái nhìn rõ ràng về cách thiết kế và vận hành AI Agent an toàn trên AWS. Một số trải nghiệm nổi bật:

#### Học hỏi từ các diễn giả có chuyên môn cao
- Ba phần trình bày của **Khang Dương**, **Nguyễn Lâm Anh** và **Nghị** được sắp xếp mạch lạc từ tư duy tổng thể (*Prototype → Production*), nền tảng doanh nghiệp (*Amazon Bedrock AgentCore*) đến điều phối thực chiến (*Strands Agents*).
- Qua các ví dụ thực tế, tôi hiểu rõ vì sao một hệ thống AI cần kết hợp chặt chẽ giữa kiến trúc cloud, bảo mật và giám sát trước khi chạy production.

#### Trải nghiệm kỹ thuật thực tế
- Được theo dõi trực tiếp sơ đồ luồng `User → FastAPI → Strands Router → qa_agent / ticket_agent → API Response` và cách định tuyến có kiểm soát thay vì để agent chạy tự do.
- Hiểu rõ vai trò của **FAISS** trong tra cứu chính sách nội bộ (`search_policy`) để giảm thiểu sai lệch thông tin.
- Nắm vững 3 trụ cột **Secure – Reliable – Scalable** khi đánh giá bất kỳ hệ thống cloud nào, không chỉ riêng AI.

#### Ứng dụng công cụ hiện đại
- Trực tiếp tìm hiểu **Amazon Bedrock AgentCore** và **Strands Agents SDK** phục vụ xây dựng và điều phối AI Agent chuẩn doanh nghiệp.
- Thấy rõ cách kết nối các công cụ AI hiện đại với những nguyên tắc AWS cốt lõi như IAM least privilege, logging và budget alerts.

#### Kết nối và trao đổi
- Buổi workshop tạo cơ hội trao đổi Q&A trực tiếp với các diễn giả, mentor và bạn bè trong cộng đồng **FCAJ** ngay tại không gian AWS Việt Nam.
- Qua phần thảo luận, tôi kết nối được các bài học về bảo mật, độ tin cậy và kiểm soát chi phí vào chính dự án serverless **Zombie Slayer** đang thực hiện.

#### Bài học rút ra
- Muốn đưa AI hoặc bất kỳ hệ thống cloud nào từ **prototype** lên **production**, kỷ luật về **bảo mật, độ tin cậy và khả năng mở rộng** quan trọng không kém phần tính năng.
- Mô hình **Router + Specialized Sub-Agents** (**Strands Agents**) giúp giảm độ phức tạp, hạn chế ảo giác và kiểm soát chặt quyền gọi công cụ.
- Các nền tảng như **Amazon Bedrock AgentCore** giúp rút ngắn đáng kể thời gian dựng hạ tầng vận hành nếu được tích hợp đúng với tư duy **least privilege** và **observability**.

#### Một số hình ảnh khi tham gia sự kiện

![Khang Dương - From Prototype to Production](/images/4-EventParticipated/event2-khang-duong.jpg)

![Nguyễn Lâm Anh - AI in Enterprise & Amazon Bedrock AgentCore](/images/4-EventParticipated/event2-nguyen-lam-anh.jpg)

![Nghị - Strands: Controlled Agent Orchestration](/images/4-EventParticipated/event2-nghi-strands.jpg)

Tổng thể, sự kiện không chỉ cung cấp kiến thức kỹ thuật mới về AI Agent trên AWS mà còn giúp tôi thay đổi cách tư duy khi thiết kế hệ thống cloud an toàn, dễ kiểm soát và sẵn sàng vận hành thực tế.
