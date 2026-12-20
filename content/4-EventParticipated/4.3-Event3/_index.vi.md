---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “From Coding Agents towards the Software Factory”

### Mục Đích Của Sự Kiện

- Phân tích sự chuyển dịch của ngành phát triển phần mềm khi **AI Coding Agents** tham gia sâu vào vòng đời sản phẩm và vì sao điểm nghẽn mới đã chuyển sang **Niềm tin & Quản trị (Trust & Governance)**.
- Giới thiệu tư duy **Loop Engineering**, **Context Engineering** và cách dựng lớp **Outer Harness** giúp agent làm việc ổn định, an toàn và có thể kiểm soát.
- Làm rõ mô hình **Software Factory** (kèm 5 cổng phê duyệt G1–G5), giới hạn của tự động hóa hoàn toàn (*The Dark Factory*) và cách tổ chức **Knowledge Hub** chung trên Git.
- Rèn luyện **tư duy hệ thống (Systems Thinking)**, thực hành viết **ADR**, mô hình **C4** và **Engineering Judgement** khi kiểm định kết quả do AI tạo ra.

### Nội Dung Nổi Bật

#### 1. Điểm nghẽn mới của ngành phần mềm & 4 cấp độ AI Coding
- Hành trình dịch chuyển qua 3 giai đoạn: trước 2001 (**Waterfall** — điểm nghẽn: *Hạ tầng*), 2001–2022 (**Cloud / Agile / DevOps** — điểm nghẽn: *Nhân sự*), và từ 2023 đến nay (**AI Agents** — điểm nghẽn: *Trust & Governance* vì AI sinh code nhanh hơn tốc độ kỹ sư kịp đọc và kiểm duyệt).
- 4 cấp độ ứng dụng AI: **Code Completion** → **Code Generation** → **Agentic Coding** → **Autonomous Software Engineering**.

#### 2. Loop Engineering, Context Engineering & Outer Harness
- Chuyển từ kiểu hỏi–đáp thủ công (*“chính bạn là vòng lặp”*) sang **Loop Engineering**: `Goal → Act (sửa code) → Observe (chạy test) → Adjust → Stop (đạt tiêu chí đo lường được)`.
- **4 nhóm ngữ cảnh cốt lõi** trong **Context Engineering** (*đúng ngữ cảnh vào đúng thời điểm*, không nhồi tràn bộ nhớ): **Codebase**, **Documents**, **Business Rules**, **History** — kết hợp `Skill` nạp đúng lúc và `Compact` rút gọn lịch sử.
- **Outer Harness** quanh agent gồm 4 thành phần mở rộng + lớp quản trị:
  - **`CLAUDE.md`**: Quy ước code, luật kiến trúc và mẫu kiểm thử ở gốc repo.
  - **`Skills`**: Playbook tái sử dụng cho quy trình nhiều bước (PR review, deploy checklist, migration).
  - **`MCP Integrations`**: Kết nối công cụ quản lý công việc, Slack, database và API nội bộ.
  - **`Hooks`**: Script kiểm soát trước/sau mỗi lệnh gọi công cụ (`pre-bash guard`, `post-write lint`, `audit log`).
  - **Lớp Governance**: Danh sách công cụ được phép, phân quyền, giới hạn chi phí token/model và phạm vi nhánh Git.

#### 3. Ba bài toán đánh đổi thảo luận nhóm
- **Generation vs. Verification:** Sinh code rất nhanh nhưng kiểm chứng vẫn đắt; theo khảo sát **Qodo 2026** (500 lập trình viên Mỹ), **36%** thấy review code AI tốn thời gian tương đương trước đây nhưng *tốn sức tập trung hơn*.
- **Power vs. Safety:** Điểm cân bằng giữa *Fixed tools* và chạy code tự do là **Sandbox cô lập** (dẫn chứng **PostHog 2026**: chuyển từ tự bảo trì **44 công cụ riêng lẻ** sang để agent tự viết và chạy code trong sandbox).
- **Productivity vs. Learning & Autonomy vs. Control:** Qua tình huống giả định *agent tự đẩy tính năng liên quan bảo mật lên production lúc 3 giờ sáng khi chưa ai review*, thấy rõ vì sao phải giữ chốt kiểm duyệt con người ở các vùng hệ thống nhạy cảm.

#### 4. Software Factory & Giới hạn của “The Dark Factory”
- **3 trụ cột của Software Factory**: (1) công việc vào từ hàng đợi (**Queue**: Issues, Alerts, Slack), (2) môi trường cô lập dùng xong hủy (**Disposable workspaces**) chạy song song nhiều agent, và (3) lớp kiểm chứng tự động (**Automated Verification**).
- So sánh mô hình **StrongDM** với quy trình **5 cổng phê duyệt G1–G5** của **DurrowJones**, qua đó thấy tự động hóa mạnh nhất khi yêu cầu rõ và có tiêu chí kiểm thử cụ thể, nhưng dễ gãy khi bài toán mơ hồ hoặc nhiều phụ thuộc liên hệ thống.

#### 5. Knowledge Hub, C4 Model, ADR & Engineering Judgement
- Tổ chức **Knowledge Hub** chung trên Git cho cả người và agent: `CLAUDE.md`, `.claude/`, `00-Overview/` (thuật ngữ, nhật ký quyết định), `01-Analysis/` (feature intakes, ACs), `02-Design/` (ADRs & sơ đồ **C4**), `03-Code/`, `04-Test/`, `05-Deployment/` (runbooks).
- Đi qua bài toán thực tế **Hoàn tiền (Refund)** gồm 5 bước (`Feature Intake → ADR → Agent Build → Validation Report → As-built + Runbook`): **4/5 bước là công việc kỹ thuật phần mềm**, chỉ duy nhất **1 bước là sinh code**.
- **Bài tập thực hành ADR (3 phút):** Xử lý tình huống cổng thanh toán không hỗ trợ hoàn một phần giao dịch `$60` cho món hàng `$20` (giữ nguyên tắc sổ cái: *“Hoàn tiền là bản ghi mới, không sửa đè bản ghi cũ”*).
- **Bài tập Engineering Judgement:** Agent báo `Code + 12 tests — All green ✓`, nhưng báo cáo kiểm định vẫn **BLOCKED** (chỉ đạt 2/4 AC) do đơn hàng có mã giảm giá 10% (khách trả `$54`) chỉ nên hoàn `$18` nhưng code lại hoàn `$20`, vi phạm `AC-04` (*tiền hoàn phải khớp số tiền khách thực trả*).

### Những Gì Học Được

#### Tư Duy Thiết Kế
- **Systems thinking vượt khỏi việc gõ code**: Trọng tâm của kỹ sư chuyển sang đặc tả rõ ràng, xác định tiêu chí nghiệm thu (**Acceptance Criteria**), quản trị rủi ro và chịu trách nhiệm cuối cùng với hệ thống.
- **Context beats raw prompts**: Chất lượng đầu ra của AI phụ thuộc trực tiếp vào độ chuẩn xác và sạch sẽ của tài liệu kiến trúc, quy tắc nghiệp vụ và lịch sử quyết định.

#### Kiến Trúc Kỹ Thuật
- Biết cách dựng lớp kiểm soát **Outer Harness** (`CLAUDE.md` / `AGENTS.md`, Skills, MCP, Hooks) cùng môi trường **sandbox** cô lập để cân bằng giữa sức mạnh và an toàn.
- Nắm cách trực quan hóa kiến trúc bằng **C4 Model** (`Context → Containers → Components → Code`) và lưu lại lý do quyết định kỹ thuật qua **ADR**.

#### Chiến Lược Làm Chủ Hệ Thống
- **Test xanh chưa chắc nghiệp vụ đúng**: Luôn đối chiếu trực tiếp với ACs và trường hợp biên trước khi merge/deploy.
- **Đồng bộ tri thức hai chiều**: Bắt đầu phiên làm việc từ kho tri thức chung và cập nhật lại mọi quyết định mới khi kết thúc — *“Code do agent tạo ra, còn tri thức hệ thống là do con người kiến tạo.”*

### Ứng Dụng Vào Công Việc

- **Chuẩn hóa tài liệu & quy tắc dự án**: Duy trì `AGENTS.md`, tài liệu kiến trúc `aws-backend/template.yaml`, `README.md` và báo cáo song ngữ Hugo rõ ràng giống tư duy **Knowledge Hub**.
- **Kiểm định nhiều lớp thay vì tin tuyệt đối kết quả sinh ra**: Kết hợp `npm run check`, `sam validate`, kiểm tra thực tế trên Play Mode Unity & WebGL (đã phát hiện sớm lỗi HP kẻ địch về 0 trên WebGL, kẹt đạn Shotgun, hoán đổi màn 2–3 và `ManagedLoginVersion: 2`).
- **Tư duy chốt kiểm duyệt & bảo mật**: Giữ **least-privilege IAM** cho 11 Lambda, kiểm tra kỹ luồng thanh toán/thưởng phía server (`MatchFunction` + TTL 1 giờ) và cảnh báo chủ động với CloudWatch Alarms + AWS Budgets ($5/tháng).

### Trải nghiệm trong event

Tham dự buổi workshop **“From Coding Agents towards the Software Factory”** sáng thứ Bảy ngày **19/12/2026** (`09:00 – 12:00`) tại **AWS Event Hall (Tầng 26, tòa nhà Bitexco Financial Tower, TP.HCM)** là một dấu kết đầy giá trị cho chuỗi sự kiện cuối kỳ thực tập của tôi. Một số trải nghiệm nổi bật:

#### Học hỏi từ các diễn giả có chuyên môn cao
- Đội ngũ chuyên gia **DurrowJones** và ban tổ chức **AWS Việt Nam / FCAJ** mang đến góc nhìn rất thực tế về cách các đội kỹ thuật hiện đại vận hành AI Coding Agents thay vì chỉ nói lý thuyết chung chung.
- Những số liệu và case study cụ thể (như **Qodo 2026**, **PostHog 2026**, so sánh **StrongDM** với cổng phê duyệt **G1–G5**) giúp tôi nhìn thấy rõ các đánh đổi thật trong doanh nghiệp.

#### Trải nghiệm kỹ thuật thực tế
- Hai bài tập tại chỗ — viết **ADR 3 phút** cho luồng hoàn tiền và soi lỗi `AC-04` dù `12 tests` đều xanh — khiến tôi thực sự nhớ sâu rằng **kiểm định nghiệp vụ** quan trọng không kém việc viết code.
- Trải nghiệm các phiên thảo luận ngắn 5 phút giúp phân tích nhanh 3 đánh đổi lớn: *Generation vs. Verification*, *Power vs. Safety*, và *Productivity vs. Learning*.

#### Ứng dụng công cụ hiện đại
- Hiểu rõ bức tranh hoàn chỉnh về **Loop Engineering**, **Context Engineering**, **Outer Harness** (`CLAUDE.md`, `Skills`, `MCP`, `Hooks`) và cách tổ chức kho Git **Knowledge Hub** kết hợp sơ đồ **C4**.
- Biết cách tận dụng AI tăng tốc phát triển mà vẫn giữ vững quyền kiểm soát, bảo mật và chất lượng hệ thống.

#### Kết nối và trao đổi
- Thảo luận nhóm trực tiếp cùng các bạn sinh viên và kỹ sư trong cộng đồng **FCAJ** giúp chia sẻ thêm nhiều tình huống thực tế khi áp dụng AI vào đồ án và công việc.
- Câu hỏi tình huống *agent tự đẩy tính năng bảo mật lúc 3 giờ sáng* tạo ra rất nhiều góc nhìn thú vị về ranh giới giữa tự động hóa và trách nhiệm của kỹ sư.

#### Bài học rút ra
- Tốc độ sinh code của AI chỉ thật sự có giá trị khi đi kèm **ngữ cảnh chuẩn hóa, môi trường sandbox an toàn và chốt kiểm chứng chặt chẽ**.
- **Unit test xanh hết vẫn chưa đủ** — kỹ sư vẫn phải nắm chắc Acceptance Criteria, trường hợp biên và tư duy hệ thống để không đánh mất năng lực đánh giá (*Engineering Judgement*).
- Dù công cụ AI ngày càng mạnh, giá trị cốt lõi vẫn nằm ở con người: *“Code do agent tạo ra, còn tri thức hệ thống là do con người kiến tạo.”*

#### Một số hình ảnh khi tham gia sự kiện

![Phiên mở đầu workshop From Coding Agents towards the Software Factory tại văn phòng AWS](/images/4-EventParticipated/event3-software-factory-stage.jpg)

![Lịch trình Agenda Today của buổi workshop ngày 19/12/2026](/images/4-EventParticipated/event3-workshop-agenda.jpg)

Tổng thể, sự kiện không chỉ giúp tôi hiểu sâu cách chuyển từ lập trình hỗ trợ AI sang mô hình **Software Factory**, mà còn giúp định hình rõ hơn vai trò và trách nhiệm của một kỹ sư Cloud/Software trong kỷ nguyên AI.
