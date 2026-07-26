# 89. Day 4 - Deep Agents Overview - The Agent Harness for Long-Running AI Tasks

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Giới thiệu Layer 4 - Deep Agents, khái niệm Agent Harness và so sánh với Claude Agent SDK)
- Slide: Đã dùng (Slide W4D4 trang 1-4 về vị thế Layer 4 và kiến trúc Harness)
- Code: Đã dùng (`4_lab4.ipynb` phần imports ban đầu)
- Summary lịch sử: Đã dùng (Kế thừa day3_summary.md giới thiệu Layer 3 và day2_summary.md giới thiệu LangGraph Layer 2)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học đánh dấu việc đạt tới đỉnh cao của stack công nghệ agent: Layer 4 - Deep Agents (Tác nhân sâu / Tác nhân chạy lâu).
- Deep Agents lấy nền tảng `create_agent` của ngày hôm trước và đóng gói nó trong một "Agent Harness" (Khung bọc tác nhân / Môi trường bọc tác nhân) có tính định hướng cao (opinionated) và đầy đủ tiện ích (batteries included).
- Harness cung cấp cho agent một môi trường làm việc hoàn chỉnh bao gồm: quyền truy cập độc quyền vào một thư mục sandbox trên file system local, tự động trang bị các công cụ mặc định như to-do list để tự lên kế hoạch, và khả năng khởi tạo các sub-agents (tác nhân con) để ủy quyền công việc.
- So sánh đối chiếu với các giải pháp công nghiệp khác như OpenAI Sandbox Agents và Claude Agent SDK (cho phép Claude chạy tự động hàng giờ liền). Điểm ưu việt của Deep Agents là thuộc hệ sinh thái LangChain, hỗ trợ đa mô hình (multi-LLM) thay vì bị khóa cứng vào mô hình Anthropic như Claude Agent SDK.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Định vị vị thế của Layer 4 (Deep Agents) so với các tầng dưới trong stack 4 lớp.
  - Hiểu sâu sắc khái niệm "Agent Harness" và các thành phần cấu thành môi trường của tác nhân (file system backend, default tools, sub-agents delegation).
  - Hiểu được triết lý thiết kế tác nhân chạy lâu dài (long-running loop) để giải quyết các intent phức tạp.
- **Practical goals - mục tiêu thực hành:**
  - Nắm được cách chuẩn bị môi trường và cấu hình các thành phần cho việc vận hành một Deep Agent.
- **What learner should be able to explain - người học cần giải thích được:**
  - Sự khác biệt cơ bản giữa việc gọi một agent đơn giản với việc vận hành một agent trong khung bọc Harness để giải quyết mục tiêu dài hạn.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 3. Hôm qua chúng ta sử dụng `create_agent` ở Layer 3 để tạo nhanh chatbot gọi công cụ tức thì. Hôm nay, chúng ta nâng cấp lên Layer 4 bằng cách đưa chatbot đó vào một môi trường bọc (Harness) để nó tự quản lý tệp tin, tự lên checklist to-do và tự chia việc cho các tác nhân con.

## 5. Core Theory - Lý thuyết cốt lõi
- **Layer 4 (Deep Agents Layer) - Tầng tác nhân sâu:** Tầng trừu tượng cao nhất, nơi agent hoạt động trong một khung bọc môi trường để tự lập kế hoạch và phân rã các công việc phức tạp nhiều bước.
- **Agent Harness - Khung bọc tác nhân:** Hạ tầng phần mềm bao quanh agent, cấu hình môi trường hệ thống (file system sandbox, tools mặc định, checkpointer, sub-agents) để agent tự do tương tác và lưu trữ dữ liệu lâu dài.
- **Long-running loop - Vòng lặp chạy lâu:** Chu trình tự quyết của agent kéo dài nhiều bước, tự sửa lỗi, tự cập nhật kế hoạch cho đến khi đạt được mục tiêu cuối cùng mà không cần con người can thiệp liên tục.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình vận hành của Deep Agent Harness (Deep Agent Harness Execution Flow):
1. Lập trình viên truyền mục tiêu dài hạn (intent) vào Harness.
2. Harness kích hoạt Lead Agent và tự động nạp các công cụ mặc định (file system, to-do list).
3. Lead Agent sử dụng to-do tool tự viết danh sách nhiệm vụ cần làm.
4. Lead Agent tự động rẽ nhánh: tự thực thi tools tìm kiếm/đọc viết file HOẶC gọi sub-agents qua `task` tool để ủy quyền nhiệm vụ nhỏ hơn.
5. Các sub-agents thực thi độc lập và trả kết quả về. Lead Agent ghi nhận kết quả và cập nhật checklist to-do.
6. Lặp lại chu trình cho đến khi hoàn thành checklist -> Trả về kết quả cuối cùng tại file kết xuất trên File System -> END.

## 7. Techniques - Kỹ thuật sử dụng
Không có kỹ thuật cụ thể được giới thiệu trong transcript giới thiệu tổng quan bài 89.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/4_lab4.ipynb#L50-L62)
- **Purpose:** Khai báo nạp các thư viện phục vụ cho Deep Agents.
- **Key logic & snippet:**
  ```python
  # Nạp hàm tạo deep agent và backend hệ thống tệp
  from deepagents import create_deep_agent
  from deepagents.backends import FilesystemBackend
  ```
  *Ghi chú:* Hàm `create_deep_agent` là constructor chính để tạo ra Layer 4 agent, kết hợp với `FilesystemBackend` định nghĩa thư mục sandbox làm việc.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng Deep Agents (Layer 4 - Agent Harness):**
  - *Pros (Ưu điểm):* Viết cực kỳ ít code cho các bài toán phức tạp chạy lâu, tự động có to-do list, file system sandbox và sub-agents delegation.
  - *Cons (Nhược điểm):* Tính định hướng cao (opinionated), khó can thiệp cấu trúc đồ thị chi tiết bên dưới, nặng nề đối với các chatbot một câu trả lời đơn giản.
  - *When to choose (Khi nào chọn):* Các tác vụ nghiên cứu thị trường, viết báo cáo tự động, viết mã nguồn lớn cần nhiều bước kiểm thử (multi-step work).
- **Sử dụng create_agent (Layer 3 - Agent):**
  - *Pros (Ưu điểm):* Nhẹ nhàng, tốc độ phản hồi nhanh, dễ kiểm soát tham số.
  - *Cons (Nhược điểm):* Lập trình viên phải tự viết code quản lý file, tự quản lý bộ nhớ dài hạn nếu tác vụ kéo dài nhiều bước.
  - *When to choose (Khi nào chọn):* Các trợ lý chatbot tương tác trực tiếp với người dùng, phản hồi nhanh (responsive assistants).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Sử dụng Deep Agents cho các tác vụ hỏi đáp nhanh một bước (single-turn Q&A).
- **Root cause - Nguyên nhân gốc rễ:** Over-engineering (quá tay trong thiết kế), lạm dụng tầng trừu tượng cao nhất cho bài toán đơn giản.
- **Symptom - Dấu hiệu:** Agent chạy rất chậm do phải khởi tạo to-do list node, nạp file system node, tốn token không cần thiết.
- **Fix / prevention - Cách sửa/phòng tránh:** Đánh giá độ phức tạp của task: nếu chỉ cần hỏi đáp nhanh có tool, hãy chọn Layer 3 `create_agent` hoặc Layer 2 `LangGraph`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Workspace-based Agents:** Triết lý bọc agent trong Harness tương tự các dự án mã nguồn mở nổi tiếng như **AutoGPT** hay **Devin** (AI Software Engineer), nơi agent được cấp một workspace (thư mục code và terminal) để tự do chạy lệnh, viết code, chạy thử và sửa lỗi cho đến khi xong việc.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Deep Agents nằm ở Layer 4 (tầng cao nhất của stack).
2. Nó hoạt động trong một khung bọc Agent Harness.
3. Harness tự trang bị to-do tool, file system tool và sub-agents delegation.
4. Thích hợp cho các công việc nghiên cứu và báo cáo phức tạp nhiều bước (multi-step work).

### Self-check questions
1. Kể tên 3 tính năng được trang bị sẵn (batteries included) trong Deep Agent Harness.
2. Deep Agents ưu việt hơn Claude Agent SDK ở điểm nào về mặt lựa chọn mô hình?
3. Khi nào lập trình viên nên chọn `create_deep_agent` thay vì `create_agent`?

### Flashcards
- **Q:** Tên hàm dùng để khởi tạo tác nhân sâu ở Layer 4 là gì?
  **A:** `create_deep_agent`.
- **Q:** Khung bọc môi trường bao quanh Deep Agent được gọi là gì?
  **A:** Agent Harness.

### Interview Q&A nếu phù hợp
- **Q:** Hãy so sánh khái niệm Agent Harness trong Deep Agents với các SDK phát triển agent thông thường.
  **A:** Các SDK thông thường (như LangChain Core, OpenAI SDK) chỉ tập trung vào việc bọc mô hình và cung cấp công cụ gọi đơn lẻ, lập trình viên phải tự thiết kế môi trường chạy. Agent Harness của Deep Agents nâng tầm lên một mức trừu tượng mới: nó không chỉ là một agent mà là một **Workspace hoàn chỉnh**, định nghĩa sẵn cách agent lưu trữ thông tin (File System sandbox), cách agent tự lên kế hoạch (To-Do tool) và cách agent phân rã công việc (Sub-agents delegation). Điều này giúp xây dựng các tác nhân tự chủ cao, chạy lâu dài mà không cần lập trình viên can thiệp vào các logic hạ tầng đó.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 90. Day 4 - Deep Agents Skills Explained - SKILL.md and Progressive Disclosure

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Giới thiệu khái niệm Skills, cấu trúc file SKILL.md, nguyên lý Progressive Disclosure và so sánh với Tools)
- Slide: Đã dùng (Slide W4D4 trang 5-8 định nghĩa và cơ chế hoạt động của Skills)
- Code: Đã dùng (file `G:\AIAgent_t7_2026\agents\4_langchain_langgraph\sandbox\skills\fleet-slide\SKILL.md`)
- Summary lịch sử: Đã dùng (Kế thừa bài 89 tổng quan Deep Agents)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học đi sâu phân tích khái niệm "Skills" (kỹ năng) - một cơ chế mạnh mẽ giúp trang bị khả năng và chỉ dẫn nghiệp vụ cho Deep Agents thông qua tệp tin tài liệu markdown có tên `SKILL.md`.
- Làm rõ cấu trúc chuẩn của tệp `SKILL.md` gồm hai phần chính: YAML Front Matter (nằm ở đầu file, chứa tên và mô tả ngắn của kỹ năng) và Markdown Body (nằm ở dưới, chứa tài liệu hướng dẫn nghiệp vụ chi tiết).
- Giải thích nguyên lý cốt lõi **Progressive Disclosure (Tiết lộ lũy tiến)**: Ban đầu, hệ thống chỉ nạp phần YAML Front Matter vào prompt của LLM. Chỉ khi LLM phát hiện tác vụ hiện tại cần đến kỹ năng này, nó mới phát lệnh gọi công cụ đọc tệp để tải toàn bộ phần hướng dẫn chi tiết. Cơ chế này tối ưu hóa dung lượng ngữ cảnh (context efficiency), tránh gây loãng prompt.
- So sánh sự khác nhau giữa Skills và Tools: Skills mềm dẻo, dễ viết bằng markdown dành cho người dùng cuối (end-users); Tools chính xác tuyệt đối nhờ ràng buộc cú pháp cứng (JSON Schema) kết hợp kỹ thuật **Constrained Decoding (Giải mã bị ràng buộc)** của LLM, thích hợp cho lập trình viên.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm vững cấu trúc hai phần của file `SKILL.md` (YAML Front Matter vs Markdown Body).
  - Hiểu rõ nguyên lý Progressive Disclosure và nguồn gốc thiết kế của nó từ Anthropic.
  - Phân biệt được ưu nhược điểm và ngữ cảnh sử dụng của Skills so với Tools.
- **Practical goals - mục tiêu thực hành:**
  - Biết cách viết một file `SKILL.md` đúng chuẩn cú pháp để nạp vào agent.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao Progressive Disclosure lại giúp tăng độ chính xác của mô hình ngôn ngữ lớn khi làm việc với nhiều kỹ năng.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 4 bài 89. Môi trường Agent Harness cung cấp các công cụ mặc định, và Skills chính là cơ chế để người dùng nạp thêm các tài liệu hướng dẫn hành vi, phong cách thiết kế slide, hoặc quy trình nghiệp vụ của riêng doanh nghiệp vào môi trường đó.

## 5. Core Theory - Lý thuyết cốt lõi
- **YAML Front Matter - Phần đầu YAML:** Khối cấu hình dạng YAML được đặt giữa hai hàng rào `---` ở đầu file Markdown, khai báo metadata (`name`, `description`) phục vụ cho việc định vị nhanh kỹ năng.
- **Progressive Disclosure - Tiết lộ lũy tiến:** Nguyên lý thiết kế hệ thống thông tin: Chỉ hiển thị các chỉ dẫn tóm tắt cấp cao ban đầu, chỉ tải/nạp các chỉ dẫn chi tiết khi đối tượng (con người hoặc LLM) chủ động yêu cầu.
- **Constrained Decoding - Giải mã bị ràng buộc:** Kỹ thuật ép buộc mô hình ngôn ngữ lớn chỉ được phép lựa chọn sinh các token tiếp theo khớp với định dạng ngữ pháp hoặc Schema định sẵn (như JSON schema của Tool), triệt tiêu lỗi sai cú pháp đầu ra.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình nạp và đọc kỹ năng tuần tự (Skill Progressive Disclosure Pipeline):
1. Agent Harness quét thư mục và nạp phần YAML Front Matter của file `SKILL.md`.
2. Hệ thống chèn metadata `name` và `description` vào prompt hệ thống ban đầu của Agent.
3. Agent nhận yêu cầu từ người dùng (ví dụ: tạo slide PowerPoint). LLM phân tích danh sách mô tả kỹ năng đang có.
4. LLM phát hiện mô tả của kỹ năng `fleet-slide` trùng khớp với nhu cầu tạo slide.
5. LLM gọi công cụ `read_file` của sandbox để đọc toàn bộ phần Markdown body nằm dưới dòng `---` của file `SKILL.md`.
6. Hướng dẫn chi tiết được tải vào ngữ cảnh hội thoại, Agent thực thi và gọi công cụ tạo slide tương ứng.

## 7. Techniques - Kỹ thuật sử dụng
Không có kỹ thuật cụ thể được giới thiệu trong transcript lý thuyết bài 90.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [SKILL.md](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/sandbox/skills/fleet-slide/SKILL.md#L1-L4)
- **Purpose:** Định nghĩa kỹ năng tạo slide PowerPoint theo phong cách công ty.
- **Key logic & snippet:**
  ```markdown
  ---
  name: fleet-slide
  description: House style for Voltway Research one-slide recommendation decks. Use whenever a research recommendation needs to be turned into a PowerPoint slide.
  ---
  ```
  *Ghi chú:* Đoạn metadata nằm giữa hai hàng rào `---` là phần duy nhất được nạp vào prompt ban đầu của Agent để LLM đánh giá độ liên quan trước khi quyết định đọc toàn bộ file.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Trang bị khả năng cho Agent qua Kỹ năng (Skills):**
  - *Pros (Ưu điểm):* Cực kỳ dễ tạo lập (chỉ cần viết tài liệu text markdown), tiết kiệm tài nguyên ngữ cảnh tối đa nhờ progressive disclosure, thân thiện với người dùng cuối không biết lập trình.
  - *Cons (Nhược điểm):* LLM có thể bỏ sót hoặc hiểu sai hướng dẫn viết bằng ngôn ngữ tự nhiên trong markdown (không có ràng buộc cú pháp cứng).
  - *When to choose (Khi nào chọn):* Quy định phong cách thiết kế slide/văn bản, hướng dẫn quy trình nghiệp vụ phức tạp, cung cấp kịch bản tình huống.
- **Trang bị khả năng cho Agent qua Công cụ (Tools):**
  - *Pros (Ưu điểm):* Độ tin cậy tuyệt đối nhờ ép LLM tuân thủ cú pháp đầu vào thông qua Constrained Decoding.
  - *Cons (Nhược điểm):* Phải viết mã nguồn Python, khai báo JSON Schema đầu vào chi tiết, tốn công phát triển.
  - *When to choose (Khi nào chọn):* Tác vụ ghi file, kết nối cơ sở dữ liệu, gọi API ngoài, thực hiện tính toán số học.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Đưa quá nhiều hướng dẫn chi tiết hoặc viết code kịch bản ngay trong phần `description` của YAML Front Matter.
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên muốn agent luôn luôn nắm được toàn bộ kỹ năng mà quên mất mục tiêu tiết kiệm context.
- **Symptom - Dấu hiệu:** Ngữ cảnh ban đầu của LLM bị phình to nhanh chóng, gây lãng phí token và làm loãng khả năng suy luận của tác nhân.
- **Fix / prevention - Cách sửa/phòng tránh:** Giữ trường `description` trong YAML Front Matter cực kỳ ngắn gọn (chỉ mô tả khi nào nên dùng skill này). Đẩy toàn bộ hướng dẫn nghiệp vụ chi tiết xuống phần Markdown Body bên dưới.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Jakob Nielsen UI Principle:** Progressive Disclosure ban đầu là một nguyên lý UI/UX nổi tiếng của Jakob Nielsen nhằm che giấu các tính năng nâng cao để tránh làm người dùng mới bị ngợp. Việc Anthropic áp dụng nguyên lý này vào prompt của AI Agents là một bước đi sáng tạo, chuyển dịch từ quản lý giao diện đồ họa (GUI) sang quản lý tài nguyên ngữ cảnh của mô hình ngôn ngữ lớn.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `SKILL.md` bắt đầu bằng YAML Front Matter giới hạn bởi các ký tự `---`.
2. Kỹ thuật Progressive Disclosure chỉ nạp metadata Front Matter ban đầu để tiết kiệm context.
3. LLM chủ động gọi tool đọc file để nạp phần Markdown body khi cần thiết.
4. Tools sử dụng Constrained Decoding để đảm bảo độ chính xác cú pháp tuyệt đối, còn Skills mềm dẻo hơn.

### Self-check questions
1. Trình bày cấu trúc cấu hình của file `SKILL.md` và giải thích vai trò của từng phần.
2. Tại sao progressive disclosure lại giúp tiết kiệm chi phí vận hành agent?
3. Khi nào lập trình viên nên chọn viết một Custom Tool thay vì viết một Skill?

### Flashcards
- **Q:** Nguyên lý chỉ tải thông tin chi tiết của kỹ năng khi LLM yêu cầu gọi là gì?
  **A:** Progressive Disclosure.
- **Q:** Khối metadata ở đầu file SKILL.md được viết bằng định dạng gì?
  **A:** YAML Front Matter.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao Progressive Disclosure lại cực kỳ quan trọng khi xây dựng các hệ thống agent hỗ trợ hàng trăm kỹ năng khác nhau?
  **A:** Nếu ta nạp toàn bộ hàng trăm kỹ năng (dưới dạng prompt chi tiết) vào hệ thống ngay từ đầu, context window của LLM sẽ bị quá tải nghiêm trọng (context pollution). Điều này không chỉ làm tăng chi phí token lên gấp nhiều lần mà còn khiến LLM bị "nhiễu" thông tin (lost in the middle), dẫn đến suy luận sai lệch và giảm độ chính xác. Áp dụng Progressive Disclosure giúp hệ thống chỉ nạp một danh sách các tiêu đề và mô tả siêu ngắn (metadata) của kỹ năng. LLM sẽ tự động phân tích và chỉ nạp tài liệu chi tiết của 1 hoặc 2 quy trình cần thiết tại thời điểm thực thi, giữ cho context hội thoại luôn tinh gọn, tối ưu chi phí và khả năng mở rộng không giới hạn.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 91. Day 4 - Build Your First Deep Agent with a File System and To-Do Tools

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách nạp create_deep_agent, cấu hình FilesystemBackend, nạp tools và ghi file trong sandbox)
- Slide: Đã dùng (Slide W4D4 trang 9-10 về FilesystemBackend và ảo hóa sandbox)
- Code: Đã dùng (`4_lab4.ipynb` các phần cell Part 1 và Part 2)
- Summary lịch sử: Đã dùng (Bài 89, 90 bối cảnh lý thuyết Deep Agents)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài thực hành hướng dẫn xây dựng tác nhân Deep Agent đầu tiên bằng hàm khởi tạo `create_deep_agent` trong môi trường bọc (harness) chuyên nghiệp.
- Làm rõ cấu trúc tham số `backend` thông qua lớp `FilesystemBackend` trỏ đến một thư mục sandbox cụ thể trên ổ cứng local. Tham số `virtual_mode=True` giúp cô lập an toàn agent: mọi đường dẫn thao tác file của LLM được ảo hóa (ví dụ ghi vào `/charging.md`), framework sẽ tự động ánh xạ (map) sang thư mục sandbox thực tế để tránh nguy cơ xâm phạm hệ thống tệp ngoài.
- Phân tích cấu trúc đồ thị trạng thái: Bản chất của `create_deep_agent` vẫn sinh ra một đồ thị LangGraph nhưng được chèn thêm các node đệm (scaffolding layers) bao quanh LLM.
- Nhờ cấu trúc node đệm này, agent tự động được trang bị các default tools (batteries included) như: quản lý danh sách việc cần làm (`write_to_dos`...) và thao tác tệp tin (`write_file`...).
- Thực thi chạy thử tác vụ nghiên cứu thị trường sạc xe điện EV tại Mỹ. Agent tự động lên kế hoạch to-do, tìm kiếm web qua Google Serper, và ghi kết xuất báo cáo thành công ra file `charging.md` nằm trong sandbox.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu sâu sắc cơ chế hoạt động của `create_deep_agent` và vai trò của các node đệm bọc quanh LLM.
  - Nắm vững kiến thức bảo mật về cô lập thư mục qua `FilesystemBackend` và `virtual_mode`.
- **Practical goals - mục tiêu thực hành:**
  - Khai báo và cấu hình thành công Deep Agent có sandbox và web search tool.
  - Thực thi tác nhân thô và truy vết thứ tự gọi các công cụ mặc định.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao agent tự động có thêm các công cụ quản lý checklist và tệp tin mặc dù lập trình viên không khai báo trong danh sách `tools`.

## 4. Previous Context - Liên hệ với bài trước
Hiện thực hóa hạ tầng môi trường của tác nhân sâu giới thiệu ở bài 89. Thiết lập workspace sandbox cục bộ để agent trực tiếp lưu trữ các ghi chú trung gian mà không cần nhồi nhét toàn bộ thông tin thô vào ngữ cảnh hội thoại.

## 5. Core Theory - Lý thuyết cốt lõi
- **create_deep_agent:** Hàm khởi dựng tác nhân sâu cấp cao ở Layer 4, tích hợp sẵn các cơ chế quản lý môi trường.
- **FilesystemBackend:** Đối tượng cấu hình hệ thống tệp tin cho Deep Agents, làm trung gian quản lý các hoạt động đọc/ghi của agent trên đĩa cứng vật lý.
- **virtual_mode:** Chế độ ảo hóa đường dẫn, ánh xạ mọi đường dẫn tương đối hoặc tuyệt đối ảo của agent (bắt đầu bằng `/`) vào bên trong thư mục sandbox gốc được định nghĩa, ngăn chặn rò rỉ hoặc phá hoại tệp tin hệ thống.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi ghi tệp tin của Deep Agent (Deep Agent File-Write Execution Pipeline):
1. Lead Agent nhận yêu cầu ghi tệp tin từ LLM (ví dụ ghi báo cáo `/charging.md`).
2. chatbot node gọi LLM phân tích, LLM phát lệnh gọi tool `write_file`.
3. Node `tools` (ToolNode) tiếp nhận yêu cầu ghi file kèm đường dẫn ảo `/charging.md`.
4. Backend `FilesystemBackend` tự động chặn cuộc gọi và ánh xạ đường dẫn ảo `/charging.md` sang đường dẫn vật lý đầy đủ trên máy (ví dụ `G:\AIAgent_t7_2026\agents\4_langchain_langgraph\sandbox\charging.md`).
5. Dữ liệu được ghi an toàn lên ổ cứng cục bộ, trả kết quả thành công về cho chatbot node tiếp tục xử lý.

## 7. Techniques - Kỹ thuật sử dụng
- **Virtual path mapping - Ánh xạ đường dẫn ảo:** Cơ chế ảo hóa hệ thống tệp tin để đảm bảo an ninh cho máy chủ vật lý khi chạy agent tự chủ.
- **Execution tool tracing - Truy vết công cụ thực thi:** Sử dụng cú pháp list comprehension duyệt qua chuỗi tin nhắn phản hồi của agent để trích xuất thứ tự gọi tool thực tế: `[tc["name"] for m in result["messages"] for tc in (getattr(m, \"tool_calls\", []) or [])]`.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/4_lab4.ipynb#L104-L120)
- **Purpose:** Khởi tạo deep agent researcher, thực thi và in danh sách tools.
- **Key logic & snippets:**
  - *Khởi tạo Deep Agent với sandbox và backend:*
    ```python
    # Khai báo đường dẫn sandbox tuyệt đối
    sandbox = os.path.abspath("sandbox")
    os.makedirs(sandbox, exist_ok=True)

    model = ChatOpenAI(model="gpt-5.4-mini")

    researcher = create_deep_agent(
        model=model,
        tools=[search], # Chỉ khai báo search tool
        system_prompt=(
            "You are a research analyst. Plan your work with your todo tool, "
            "research with the search tool, and write your findings as a tidy markdown briefing to a file."
        ),
        # Cấu hình backend cô lập an toàn
        backend=FilesystemBackend(root_dir=sandbox, virtual_mode=True),
    )
    ```
    *Ghi chú:* `FilesystemBackend` đóng vai trò là môi trường bọc cho phép agent ghi file trực tiếp lên đĩa cứng.
  - *Truy vết công cụ đã chạy:*
    ```python
    brief = "Research the US EV landscape and write a briefing to charging.md."
    result = researcher.invoke({"messages": [{"role": "user", "content": brief}]})

    # Cú pháp trích xuất list tên công cụ
    tools_used = [tc["name"] for m in result["messages"] for tc in (getattr(m, "tool_calls", []) or [])]
    print("Tools called:", tools_used)
    ```
    *Ghi chú:* Danh sách in ra sẽ chứa `write_to_dos` và `write_file`, chứng minh agent tự động sử dụng các công cụ mặc định của Harness.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Khởi chạy với `virtual_mode=True` (Khuyên dùng):**
  - *Pros (Ưu điểm):* Bảo mật tối đa, cô lập hoàn toàn agent trong sandbox, tránh nguy cơ xóa nhầm hoặc Prompt Injection ghi đè tệp tin hệ thống.
  - *Cons (Nhược điểm):* Agent không thể đọc hoặc chỉnh sửa các tệp tin quan trọng nằm ngoài sandbox.
  - *When to choose (Khi nào chọn):* Mọi tác nhân tự chủ hoạt động độc lập (autonomous execution).
- **Khởi chạy với `virtual_mode=False`:**
  - *Pros (Ưu điểm):* Agent có quyền đọc viết file toàn quyền trên toàn bộ ổ đĩa cục bộ.
  - *Cons (Nhược điểm):* Nguy cơ bảo mật cực kỳ cao, mô hình LLM có thể phá hủy dữ liệu hệ thống nếu gặp lỗi logic.
  - *When to choose (Khi nào chọn):* Tác nhân chạy nội bộ phục vụ bảo trì hệ thống và được giám sát trực tiếp bởi con người.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Agent báo lỗi ghi file hoặc crash do truyền sai định dạng đường dẫn.
- **Root cause - Nguyên nhân gốc rễ:** Agent cố gắng viết đường dẫn tuyệt đối của Windows (ví dụ `G:\sandbox\charging.md`) trong môi trường đang bật ảo hóa `virtual_mode=True`.
- **Symptom - Dấu hiệu:** Exception ném ra từ tool `write_file` thông báo đường dẫn nằm ngoài phạm vi gốc được bảo vệ.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn ghi rõ trong system prompt hướng dẫn agent chỉ đọc viết file bằng đường dẫn ảo tương đối bắt đầu với gạch chéo `/` (ví dụ `/charging.md`).

## 11. Knowledge Extension - Kiến thức mở rộng
- **Containerization triết lý:** Nguyên lý ảo hóa thư mục gốc của Deep Agents tương đồng với lệnh `chroot` trong Linux hoặc kiến trúc phân vùng của **Docker containers**, đảm bảo ứng dụng chạy độc lập và không thể phá hỏng môi trường máy chủ vật lý bên ngoài.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `create_deep_agent` tự động nạp các công cụ mặc định (to-do, write_file) thông qua các node đệm của đồ thị.
2. Cấu hình `FilesystemBackend` with `virtual_mode=True` để cô lập an toàn tệp tin.
3. Trích xuất tên công cụ đã thực hiện qua thuộc tính `tool_calls` của tin nhắn hội thoại.
4. Báo cáo của agent được ghi thực tế trong thư mục sandbox cục bộ.

### Self-check questions
1. Giải thích sự khác biệt về vai trò của tham số `tools` và tham số `backend` trong `create_deep_agent`.
2. Tại sao `virtual_mode=True` lại bảo vệ hệ thống trước mã độc hoặc Prompt Injection?
3. Viết cú pháp Python trích xuất tên các tool đã chạy từ kết quả của agent.

### Flashcards
- **Q:** Class quản lý hệ thống tệp sandbox trong Deep Agents là gì?
  **A:** `FilesystemBackend`.
- **Q:** Tham số ảo hóa đường dẫn của backend là gì?
  **A:** `virtual_mode`.

### Interview Q&A nếu phù hợp
- **Q:** Hãy giải thích tại sao Deep Agents lại thiết kế cấu trúc đồ thị trạng thái có thêm các node đệm (scaffolding nodes) bao quanh LLM chatbot node?
  **A:** Các node đệm (scaffolding nodes) được chèn vào trước và sau chatbot node nhằm đóng vai trò làm các **Trình trung gian giám sát (Interceptors/Middleware)**. Node đệm trước model kiểm duyệt an ninh tin nhắn đầu vào và nạp bối cảnh tệp tin liên quan. Node đệm sau model đánh chặn các yêu cầu gọi công cụ để tự động xử lý ảo hóa đường dẫn tệp tin, cập nhật checklist to-do nội bộ, hoặc quản lý bộ nhớ tóm tắt. Thiết kế này giúp tách biệt hoàn toàn logic lõi của mô hình LLM với logic quản lý môi trường của Harness, giúp code của agent cực kỳ gọn gàng mà vẫn sở hữu những năng lực hệ thống mạnh mẽ.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 92. Day 4 - Deep Agents Sub-Agents - Delegation and the Task Tool Explained

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Giới thiệu cơ chế ủy quyền cho sub-agent qua công cụ task, cô lập context, và phân tích các middleware trong LangSmith)
- Slide: Đã dùng (Slide W4D4 trang 11-13 giải thích delegation và cấu trúc lead/sub)
- Code: Đã dùng (`4_lab4.ipynb` phần cell Part 3: Sub-agents)
- Summary lịch sử: Đã dùng (Kế thừa bài 91 về FilesystemBackend sandbox)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học giới thiệu cơ chế "Delegation" (ủy quyền) - một tính năng nâng cao cho phép Lead Agent phân rã các công việc lớn và giao cho một hoặc nhiều Sub-agents (tác nhân con) chuyên môn hóa thực thi.
- Cơ chế ủy quyền hoạt động ở cấp độ Harness thông qua công cụ mặc định `task` tool (Task Tool). Khi Lead Agent phát hiện nhiệm vụ con cần xử lý (ví dụ: nghiên cứu một dòng xe điện đơn lẻ), nó sẽ kích hoạt công cụ `task`.
- Mỗi Sub-agent được khởi chạy trong một luồng đồ thị trạng thái con hoàn toàn độc lập (context isolation). Việc thực thi các tìm kiếm và ghi chép chi tiết của Sub-agent được thu gọn tại đây, sau đó Sub-agent trả về kết quả tóm tắt cô đọng cho Lead Agent, giữ cho State của Lead Agent luôn tinh gọn và tránh bị tràn ngữ cảnh.
- So sánh đối chiếu với: handoffs của OpenAI Agents SDK hoặc hierarchical process của CrewAI.
- Phân tích telemetry qua LangSmith Trace: Khám phá các middleware ngầm tự động nhúng như `Summarization middleware` (tóm tắt lịch sử hội thoại dài) và `Anthropic prompt caching middleware` (chèn chỉ dấu vị trí để tối ưu hóa Prompt Caching của Anthropic nhằm tiết kiệm chi phí và giảm độ trễ).
- Thực hành chạy tác vụ so sánh hai xe Tesla Model Y và Ford Mustang Mach-E, tự động gọi sub-agent hai lần và xuất ra file so sánh đề xuất `fleet.md` trong sandbox.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu triết lý thiết kế phân cấp tác nhân và cơ chế cô lập ngữ cảnh (context isolation) giữa Lead và Sub.
  - Hiểu rõ nguyên lý hoạt động của `task` tool trong việc kích hoạt sub-graph.
  - Nắm vững vai trò và sự cần thiết của các middleware hệ thống như Summarization và Prompt Caching.
- **Practical goals - mục tiêu thực hành:**
  - Định nghĩa thành công cấu hình Sub-agent dưới dạng Python dictionary.
  - Khởi tạo Lead Agent nạp danh sách sub-agents qua đối số `subagents`.
  - Phân tích các bước thực thi và telemetry của mô hình qua LangSmith trace.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc cô lập ngữ cảnh cho sub-agent lại vượt trội hơn so với việc Lead Agent tự thực hiện tất cả các công cụ tìm kiếm trong cùng một thread.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 4 bài 91. Sau khi đã vận hành được tác nhân thô sơ đọc ghi tệp tin, ta nâng cấp kiến trúc lên mô hình đa tác nhân phân cấp để giải quyết bài toán phức tạp hơn mà không làm tràn context của mô hình.

## 5. Core Theory - Lý thuyết cốt lõi
- **Sub-agent - Tác nhân con / Tác nhân chuyên môn:** Tác nhân phụ thuộc nhận nhiệm vụ cụ thể từ tác nhân trưởng nhóm để thực thi độc lập trong một luồng hội thoại độc lập.
- **Task Tool - Công cụ tác vụ:** Cổng kết nối trung gian được Harness tự động trang bị cho Lead Agent, cho phép LLM gọi Sub-agent bằng cách truyền tên tác nhân con và chỉ dẫn thực thi.
- **Prompt Caching - Bộ nhớ đệm prompt:** Tính năng lưu trữ cache prompt tĩnh trên server của nhà cung cấp mô hình (như Anthropic) giúp giảm thiểu thời gian xử lý đầu vào và giảm chi phí API ở các lượt gọi kế tiếp.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình ủy quyền tác vụ của Lead Agent (Lead-Sub Delegation Pipeline):
1. Lead Agent nhận yêu cầu so sánh hai dòng xe điện từ người dùng.
2. Lead Agent phân tích, nhận thấy cần nghiên cứu chi tiết từng dòng xe và chọn gọi sub-agent `vehicle-researcher`.
3. Lead Agent gọi tool `task(sub_agent_name, prompt_instructions)`.
4. Harness chặn cuộc gọi `task` và khởi chạy một đồ thị con (sub-graph) độc lập cho `vehicle-researcher`.
5. Sub-agent gọi Google Serper tìm kiếm thông tin trên web -> Tổng hợp thành 3 facts -> Trả kết quả về cho Lead Agent.
6. Lead Agent gọi tiếp `task` lần thứ hai cho dòng xe thứ hai.
7. Lead Agent thu nhận kết quả từ cả hai cuộc gọi, tổng hợp so sánh và viết file `fleet.md` -> END.

## 7. Techniques - Kỹ thuật sử dụng
- **Sub-agent context isolation - Cô lập ngữ cảnh tác nhân con:** Kỹ thuật tạo lập một State riêng biệt cho Sub-agent khi khởi chạy, loại bỏ toàn bộ lịch sử tin nhắn rác không cần thiết khỏi ngữ cảnh của Lead Agent.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/4_lab4.ipynb#L182-L213)
- **Purpose:** Định nghĩa cấu hình sub-agent dạng dictionary và khởi tạo lead agent.
- **Key logic & snippets:**
  - *Định nghĩa cấu hình Sub-agent:*
    ```python
    research_ev_instructions = """
    You research one electric vehicle using the search tool and return three concise facts
    that a fleet buyer would care about, such as price, range and charging.
    """

    # Cấu hình tác nhân con dưới dạng dictionary
    research_subagent = {
        "name": "vehicle-researcher", # Tên nhận diện
        "description": "Researches a single electric vehicle and returns a short list of facts about it.",
        "system_prompt": research_ev_instructions,
    }
    ```
    *Ghi chú:* Dictionary này định nghĩa đầy đủ metadata để Lead Agent nhận diện và gọi khi cần thiết.
  - *Khởi tạo Lead Agent:*
    ```python
    lead = create_deep_agent(
        model=model,
        tools=[search],
        system_prompt=overall_instructions,
        subagents=[research_subagent], # Nạp danh sách tác nhân con
        backend=FilesystemBackend(root_dir=sandbox, virtual_mode=True),
    )
    ```
    *Ghi chú:* Lead agent sẽ tự động được trang bị công cụ `task` trong danh sách tools của nó để điều hướng `research_subagent`.
  - *Gọi thực thi so sánh:*
    ```python
    mission = "Compare the Tesla Model Y and the Ford Mustang Mach-E... write to fleet.md."
    result = lead.invoke({"messages": [{"role": "user", "content": mission}]})
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng Sub-agents (Layer 4 - Deep Agents):**
  - *Pros (Ưu điểm):* Ngữ cảnh của Lead Agent cực kỳ sạch, phân chia trách nhiệm rõ ràng, dễ phát triển và bảo trì độc lập từng tác nhân chuyên môn.
  - *Cons (Nhược điểm):* Tạo thêm độ trễ (latency) và chi phí mạng do phải thực hiện các chu trình LLM con song song hoặc tuần tự.
  - *When to choose (Khi nào chọn):* Các tác vụ lớn gồm nhiều nhánh nghiên cứu độc lập (ví dụ cào và dịch 5 trang web khác nhau).
- **Tự gọi các tools tìm kiếm trong luồng chính của Lead Agent:**
  - *Pros (Ưu điểm):* Tốc độ chạy nhanh hơn (không tốn chi phí giao tiếp liên tác nhân), logic viết code đơn giản.
  - *Cons (Nhược điểm):* Ngữ cảnh của Lead Agent bị lấp đầy bởi các kết quả tìm kiếm thô sơ, tăng nguy cơ LLM bị lạc bối cảnh và nhầm lẫn.
  - *When to choose (Khi nào chọn):* Các tác vụ tìm kiếm nhanh, ít bước và bối cảnh nhỏ gọn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Agent rơi vào vòng lặp ủy quyền vô hạn (infinite delegation loop) và treo hệ thống.
- **Root cause - Nguyên nhân gốc rễ:** Prompt hệ thống của Lead Agent không định nghĩa rõ điều kiện dừng hoặc cách xử lý kết quả trả về từ Sub-agent, dẫn đến việc Lead liên tục phát lệnh gọi `task` không điểm dừng.
- **Symptom - Dấu hiệu:** Thời gian chạy kéo dài vượt mức thông thường, LangSmith ghi nhận hàng chục cuộc gọi tool `task` liên tiếp cho cùng một yêu cầu.
- **Fix / prevention - Cách sửa/phòng tránh:** Cấu hình prompt hệ thống của Lead Agent thật chặt chẽ, chỉ dẫn rõ khi nào cần gọi sub-agent và cấu trúc đầu ra cụ thể để lead agent nhận diện hoàn tất.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Prompt Caching Optimization:** Prompt Caching của Anthropic lưu cache dựa trên các khối văn bản tĩnh. Để tối ưu hóa, các middleware của Deep Agents tự động sắp xếp các dữ liệu ít thay đổi (System prompt, Skills, Schemas) lên đầu prompt và các tin nhắn hội thoại động xuống cuối, giúp giảm thiểu tối đa chi phí gọi API và tăng tốc độ xử lý của mô hình.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Sub-agents được khai báo dạng dictionary chứa `name`, `description` và `system_prompt`.
2. Lead Agent điều khiển các Sub-agents thông qua công cụ mặc định `task`.
3. Mỗi Sub-agent chạy trong một context độc lập để tránh làm tràn ngữ cảnh của Lead Agent.
4. Telemetry trong LangSmith hiển thị rõ ràng chuỗi hoạt động của Summarization và Prompt Caching middleware.

### Self-check questions
1. Giải thích sự khác biệt giữa cơ chế gọi công cụ thông thường và cơ chế gọi sub-agent qua tool `task`.
2. Tại sao ta cần cô lập ngữ cảnh hội thoại của Sub-agent khỏi Lead Agent?
3. Middleware nào trong Deep Agents giúp tối ưu hóa chi phí token khi sử dụng các mô hình của Anthropic?

### Flashcards
- **Q:** Công cụ mặc định dùng để phân phối công việc cho Sub-agent trong Deep Agents là gì?
  **A:** `task`.
- **Q:** Kỹ thuật giữ sạch State hội thoại của Lead Agent bằng cách chạy Sub-agent trong thread riêng gọi là gì?
  **A:** Cô lập ngữ cảnh (Context isolation).

### Interview Q&A nếu phù hợp
- **Q:** So sánh triết lý ủy quyền (delegation) trong Deep Agents với cơ chế phân cấp (hierarchical process) của CrewAI.
  **A:** Trong CrewAI, mô hình phân cấp được cấu hình tĩnh ở lớp Orchestration, nơi Manager Agent được framework tự động chỉ định để giám sát và phân bổ công việc cho các agent cấp dưới theo một quy trình tuần tự cứng nhắc. Ngược lại, trong Deep Agents, việc ủy quyền được xử lý năng động hơn ở mức độ công cụ (tool-level delegation). Lead Agent sở hữu công cụ `task` và tự quyết định dựa trên suy luận của mô hình: khi nào cần gọi `task` để kích hoạt Sub-agent con và truyền vào các chỉ dẫn động. Điều này giúp hệ thống linh hoạt hơn, cho phép Lead Agent tự điều chỉnh kế hoạch thực thi dựa theo phản hồi thực tế của môi trường.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 94. Day 4 - Add Skills to Deep Agents - Build a PowerPoint with SKILL.md

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách định nghĩa custom slide tool, gán skills directory cho sub-agent và chạy thử slide generator)
- Slide: Đã dùng (Slide W4D4 trang 14-16 về cấu trúc folder Skills và Skills middleware)
- Code: Đã dùng (`4_lab4.ipynb` phần cell Part 4: Slide creation và file `G:\AIAgent_t7_2026\agents\4_langchain_langgraph\sandbox\skills\fleet-slide\SKILL.md`)
- Summary lịch sử: Đã dùng (Kế thừa các bài trước của Day 4)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn cách phối hợp nhịp nhàng giữa một Custom Tool (xử lý kỹ thuật đồ họa) và một Skill (quy định phong cách nội dung) để tạo lập thành công slide PowerPoint (.pptx) có thương hiệu hoàn chỉnh (Voltway Research).
- Phân tích sự phân chia vai trò:
  - Custom tool `create_slide` (sử dụng thư viện vẽ slide PowerPoint Python bọc trong `slide_kit.py`) đảm nhận các khía cạnh mỹ thuật phức tạp (font chữ, bảng màu navy/teal, tỷ lệ khung hình, logo). Việc bọc các mã code hình học này vào Python giúp LLM không bị rối loạn thông tin và đảm bảo độ chính xác bố cục 100%.
  - Kỹ năng (file `SKILL.md` nằm trong `/skills/fleet-slide/`) quy định House style guide cho LLM (tiêu đề dưới 5 từ, đúng 3 gạch đầu dòng ngắn, 1 câu recommendation ghi rõ quyết định và tên đối thủ).
- Khai báo kỹ năng: Truyền đường dẫn thư mục skills `/skills/` vào tham số `skills` của sub-agent `slide_maker`. Framework tự động phát hiện, nạp front matter và kích hoạt `Skills middleware` để nạp toàn bộ file khi LLM phát hiện sự liên quan.
- Kết quả thực thi ghi file `fleet.pptx` thành công vào thư mục sandbox.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu triết lý phân chia nhiệm vụ giữa Tool (chạy code cứng xử lý đồ họa) và Skill (hướng dẫn phong cách ngôn ngữ tự nhiên).
  - Nắm được cách thức tổ chức cấu trúc thư mục skills trong Deep Agent Harness.
  - Hiểu vai trò của Skills middleware trong việc điều phối progressive disclosure.
- **Practical goals - mục tiêu thực hành:**
  - Định nghĩa Custom Tool bọc slide builder, cấu hình sub-agent `slide_maker` chứa tools và skills path.
  - Khởi chạy Lead Agent (`presenter`) đọc tệp tin kết quả có sẵn để tạo slide PowerPoint.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc bọc logic thiết kế mỹ thuật vào một Custom Tool lại tối ưu hơn nhiều so với việc cố viết tọa độ pixel và mã màu vào prompt hệ thống.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 4 bài 92. Từ một Lead Agent có khả năng ủy quyền cho sub-agent nghiên cứu, ta trang bị thêm sub-agent thứ hai chuyên slide thuyết trình để tự động hóa toàn bộ quy trình từ nghiên cứu thô đến đóng gói sản phẩm thuyết trình.

## 5. Core Theory - Lý thuyết cốt lõi
- **Skills Directory Structure - Cấu trúc thư mục kỹ năng:** Nguyên tắc tổ chức thư mục của Deep Agents: chỉ định thư mục cha (ví dụ `/skills/`), trong đó mỗi thư mục con đại diện cho một kỹ năng và bắt buộc phải chứa một file `SKILL.md` (hoặc `skill.md`).
- **Skills Middleware:** Trình trung gian hệ thống tự động can thiệp vòng lặp để theo dõi yêu cầu đọc file của LLM và nạp nội dung chi tiết của kỹ năng thông qua cơ chế progressive disclosure.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình tạo PowerPoint kết hợp Tool và Skill (PowerPoint Generation Pipeline):
1. Lead Agent nhận yêu cầu tạo slide từ file nghiên cứu `fleet.md` của người dùng.
2. Lead Agent gọi sub-agent `slide-maker` qua tool `task` và truyền nội dung tóm tắt.
3. Sub-agent `slide-maker` khởi chạy. LLM đọc front matter của skill `fleet-slide` và quyết định nạp toàn bộ file `SKILL.md`.
4. LLM phân tích văn bản nghiên cứu và soạn thảo nội dung theo đúng House style guide (tiêu đề dưới 5 từ, đúng 3 points, 1 câu recommendation).
5. Sub-agent gọi tool `create_slide(title, key_points, recommendation)`.
6. Tool `create_slide` gọi module `build_slide` của `slide_kit.py`, tự động áp dụng layout, màu navy/teal, chèn Voltway logo và kết xuất ra file `fleet.pptx` cục bộ.
7. Phiên chạy hoàn thành, trả kết quả slide về cho Lead Agent -> END.

## 7. Techniques - Kỹ thuật sử dụng
- **Framework decoupling - Phân tách thiết kế:** Kỹ thuật chia tách mã nguồn vẽ đồ họa (Python pptx code trong Custom Tool) ra khỏi mã nguồn quy tắc nội dung (Markdown text trong SKILL.md) để tối ưu hóa sự tập trung của LLM.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/4_lab4.ipynb#L289-L313)
- **Purpose:** Khai báo custom tool `create_slide`, cấu hình sub-agent `slide_maker` và chạy presenter.
- **Key logic & snippets:**
  - *Khai báo Custom Tool gọi slide builder:*
    ```python
    from langchain_core.tools import tool
    from slide_kit import build_slide

    @tool
    def create_slide(title: str, key_points: list[str], recommendation: str) -> str:
        """Create a one-slide PowerPoint in the Voltway Research house style, saved as fleet.pptx."""
        # Gọi hàm thiết kế và ánh xạ đường dẫn lưu trong sandbox
        build_slide(title, key_points, recommendation, os.path.join(sandbox, "fleet.pptx"))
        return "Saved the slide to /fleet.pptx"
    ```
    *Ghi chú:* Custom tool này gánh toàn bộ việc tính toán tọa độ đồ họa và thiết kế mỹ thuật.
  - *Cấu hình Sub-agent tích hợp Skills và Tools:*
    ```python
    slide_maker = {
        "name": "slide-maker",
        "description": "Turns a finished recommendation into a one-slide PowerPoint deck.",
        "system_prompt": "You turn research recommendations into slides, following your fleet-slide skill.",
        "tools": [create_slide], # Gán custom tool vẽ slide
        "skills": ["/skills/"], # Chỉ định thư mục cha chứa kỹ năng
    }
    ```
    *Ghi chú:* Đường dẫn ảo `"/skills/"` được framework tự động phân tích và trỏ tới `sandbox/skills/` cục bộ.
  - *Khởi chạy Lead Agent tạo slide:*
    ```python
    presenter = create_deep_agent(
        model=model,
        subagents=[slide_maker], # Nạp slide maker sub-agent
        system_prompt="You prepare research for presentation by delegating to your slide-maker sub-agent.",
        backend=FilesystemBackend(root_dir=sandbox, virtual_mode=True),
    )

    # Invoke lead agent thực hiện tác vụ đọc fleet.md và vẽ slide
    result = presenter.invoke({"messages": [{"role": "user", "content":
        "Read fleet.md and have a one-slide deck made of its recommendation."}]})
    print(result["messages"][-1].content)
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Phân tách nhiệm vụ giữa Custom Tool (đồ họa) và SKILL.md (nội dung):**
  - *Pros (Ưu điểm):* LLM chỉ tập trung tối đa vào kỹ năng ngôn ngữ (word smithing) để chọn từ đắt giá, còn code Python xử lý chính xác 100% việc vẽ hình học, slide sinh ra luôn đẹp mắt và chuyên nghiệp.
  - *Cons (Nhược điểm):* Yêu cầu lập trình viên mất công viết code bọc thư viện PowerPoint SDK (`python-pptx`) lúc ban đầu.
  - *When to choose (Khi nào chọn):* Mọi ứng dụng tự động thiết kế báo cáo, thuyết trình hoặc tài liệu văn bản đồng bộ theo thương hiệu cố định của doanh nghiệp.
- **Đưa toàn bộ thông số tọa độ pixel và mã màu RGB slide vào SKILL.md/Prompt:**
  - *Pros (Ưu điểm):* Không cần viết sẵn code Python vẽ slide thô, để LLM tự do quyết định bố cục.
  - *Cons (Nhược điểm):* LLM tính toán tọa độ hình học rất kém, slide sinh ra dễ bị méo bố cục, đè chữ và mất logo.
  - *When to choose (Khi nào chọn):* Các thử nghiệm vẽ hình nghệ thuật tự do không đòi hỏi tính đồng bộ thương hiệu.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Sub-agent không nạp được kỹ năng và bỏ qua các quy tắc House style.
- **Root cause - Nguyên nhân gốc rễ:** Cấu hình sai đường dẫn trong tham số `"skills"` (ví dụ truyền trực tiếp tên file `SKILL.md` thay vì truyền thư mục cha, hoặc sử dụng đường dẫn tuyệt đối của hệ điều hành ngoài sandbox).
- **Symptom - Dấu hiệu:** Agent chạy thành công nhưng slide sinh ra có tiêu đề quá dài hoặc sai số gạch đầu dòng, LangSmith không ghi nhận Skills middleware hoạt động.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn chỉ định danh sách các thư mục cha chứa các kỹ năng dưới dạng đường dẫn ảo của sandbox (ví dụ `["/skills/"]`). Đảm bảo file được lưu với tên chính xác `SKILL.md` hoặc `skill.md` bên trong thư mục con tương ứng (ví dụ `/skills/fleet-slide/SKILL.md`).

## 11. Knowledge Extension - Kiến thức mở rộng
- **python-pptx library:** Module thiết kế slide `slide_kit.py` sử dụng thư viện python-pptx để tương tác và ghi đè trực tiếp lên cấu trúc tệp OpenXML (.pptx), cho phép chèn shape, thiết lập textbox, gán font chữ, và chèn ảnh logo thương hiệu ở mức độ hệ thống tập tin mà không cần khởi chạy ứng dụng PowerPoint.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Phân cấp thiết kế: Tool quản lý đồ họa kỹ thuật, Skill quản lý phong cách nội dung.
2. Khai báo `"skills": ["/skills/"]` chỉ định thư mục cha của các kỹ năng.
3. Slide PowerPoint được tạo thực tế tại `/fleet.pptx` trong sandbox.
4. Skills middleware điều phối việc progressive disclosure của `SKILL.md` trong LangSmith.

### Self-check questions
1. Tại sao việc tách biệt mã nguồn vẽ đồ họa ra khỏi prompt/skill của LLM lại là kiến trúc thiết kế tốt?
2. Mô tả cấu trúc phân cấp thư mục skills trong Deep Agents sandbox.
3. Làm cách nào để cấu hình nạp kỹ năng cho một sub-agent cụ thể?

### Flashcards
- **Q:** Thư viện Python dùng để tạo file PowerPoint trực tiếp từ code là gì?
  **A:** `python-pptx`.
- **Q:** Middleware tự động nạp hướng dẫn kỹ năng chi tiết khi LLM yêu cầu gọi là gì?
  **A:** Skills middleware.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao việc kết hợp Custom Tool và SKILL.md lại giải quyết được bài toán tự động hóa tài liệu doanh nghiệp mà chỉ dùng prompt đơn thuần không làm được?
  **A:** Việc tự động hóa tài liệu doanh nghiệp đòi hỏi hai yếu tố: **Độ chính xác thẩm mỹ (Visual accuracy)** và **Độ phù hợp nội dung (Content relevance)**. Chỉ sử dụng prompt/skill đơn thuần, ta bắt LLM phải gánh vác cả hai việc: suy luận nội dung và tự tính toán pixel/mã màu. Do bản chất của LLM là mô hình xác suất, nó rất dễ sinh ra các giá trị tọa độ pixel hoặc màu sắc lệch chuẩn, gây vỡ bố cục slide. Kết hợp Custom Tool và SKILL.md giúp tách biệt hai yếu tố này: Custom Tool đóng vai trò là một **Mẫu thiết kế cứng (Layout Template Engine)** bằng code Python chính xác tuyệt đối; SKILL.md đóng vai trò là **Bộ hướng dẫn nội dung (Content Guideline)** để LLM chắt lọc từ ngữ. LLM chỉ cần tập trung làm tốt nhất việc biên tập từ ngữ và đẩy vào các tham số của mẫu thiết kế cứng, đảm bảo slide PowerPoint sinh ra luôn đẹp mắt, đúng chuẩn thương hiệu 100%.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.
