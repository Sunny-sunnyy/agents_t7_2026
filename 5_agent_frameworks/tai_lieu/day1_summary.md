# 101. Day 1 - Intro to Google ADK and the Agent Development Kit

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: không có code trực tiếp cho lesson này (code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này)
- Summary lịch sử: không có (đây là bài học mở đầu tuần)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các tài liệu nguồn thống nhất cao về mục tiêu và nội dung giới thiệu tổng quan của tuần học.

## 2. Executive Summary - Tóm tắt cốt lõi
- Khởi đầu tuần học whirlwind tour (chuyến đi nhanh) qua 6.5 agent frameworks (khung phát triển tác tử).
- Tư duy cốt lõi xuyên suốt tuần: "biết một framework là biết tất cả" (know one, know them all) vì các framework đều dùng chung các trừu tượng cơ bản.
- Định nghĩa chuẩn của AI Agent (tác tử AI) từ cộng đồng: một LLM (mô hình ngôn ngữ lớn) chạy trong một loop (vòng lặp) với các tools (công cụ) để hoàn thành một goal (mục tiêu).
- Giới thiệu Google ADK (Agent Development Kit) ra mắt vào tháng 4 năm 2025 tại sự kiện Cloud Next, hiện tại ở phiên bản 2.x.
- Google ADK nổi bật với hướng tiếp cận code-first (ưu tiên mã nguồn), hỗ trợ mạnh mẽ cả Python và TypeScript.
- Tích hợp sẵn hai tiêu chuẩn quan trọng là MCP (Model Context Protocol - Giao thức ngữ cảnh mô hình) và giao thức A2A (Agent-to-Agent - tác tử đến tác tử).
- Cung cấp giao diện ADK Web chạy cục bộ giúp lập trình viên trực quan hóa luồng gọi công cụ của tác tử.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu sâu sắc định nghĩa AI Agent và lý do các agent frameworks tồn tại.
  - Nắm được các tính năng cốt lõi, ưu điểm và nhược điểm của Google ADK.
- Practical goals - mục tiêu thực hành:
  - Biết được lộ trình thực hành 5 bước sẽ được áp dụng cho toàn bộ các lab trong tuần.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao việc học một framework tốt sẽ giúp dễ dàng làm quen với bất kỳ framework nào khác.
  - Các đặc điểm nổi bật của Google ADK so với các đối thủ như OpenAI Agents SDK.

## 4. Previous Context - Liên hệ với bài trước
Bài học này là bài học mở đầu của Week 5 (Agent Frameworks) sau khi học viên đã đi qua các kiến thức nền tảng ở Week 1, OpenAI Agents SDK ở Week 2, CrewAI ở Week 3 và LangGraph ở Week 4.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: AI Agent
  - Meaning - nghĩa: Tác tử trí tuệ nhân tạo.
  - Why it matters - vì sao quan trọng: Là kiến trúc cao cấp kết hợp mô hình ngôn ngữ lớn với khả năng hành động thực tế thông qua công cụ và tính tự chủ qua vòng lặp.
  - Relationship - liên hệ với khái niệm khác: Sử dụng LLM làm não bộ quyết định, tools làm cánh tay thực thi và loop để tự sửa sai cho đến khi hoàn thành goal.
- Term - thuật ngữ: Agent Framework
  - Meaning - nghĩa: Khung phát triển tác tử.
  - Why it matters - vì sao quan trọng: Giảm thiểu công sức plumbing (hệ thống đường ống kết nối) như xử lý JSON schema, gọi hàm bất đồng bộ và duy trì vòng lặp.
  - Relationship - liên hệ với khái niệm khác: Đóng vai trò là lớp trung gian nằm giữa LLM và các ứng dụng/công cụ thực tế của nhà phát triển.
- Term - thuật ngữ: Google ADK
  - Meaning - nghĩa: Bộ phát triển tác tử của Google.
  - Why it matters - vì sao quan trọng: Một framework hướng mã nguồn, cho phép khai báo tác tử nhanh chóng và cung cấp khả năng quan sát cục bộ thông qua giao diện web.
  - Relationship - liên hệ với khái niệm khác: Cạnh tranh trực tiếp với OpenAI Agents SDK và tích hợp sâu sắc với các mô hình Gemini.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình 5 bước xây dựng agent tiêu chuẩn được áp dụng cho tất cả các framework trong tuần:
1. Input: Khai báo mô hình (model) và câu lệnh hệ thống (system prompt).
2. Processing steps:
   - Bước 1: Khởi tạo tác tử cơ bản (`Create the agent`).
   - Bước 2: Chạy thử tác tử với một câu hỏi đơn giản để nhận phản hồi dạng LLM thuần túy (`Run the agent`).
   - Bước 3: Định nghĩa các hàm Python thuần có kiểu dữ liệu đầy đủ và truyền làm công cụ (`Add tools`).
   - Bước 4: Khởi chạy và kết nối máy chủ MCP để sử dụng công cụ có sẵn từ bên thứ ba (`Add MCP`).
   - Bước 5: Đưa tác tử vào vòng lặp giải quyết mục tiêu phức tạp (`Loop with a goal`).
3. Output: Tác tử thực thi tự chủ qua nhiều bước, gọi công cụ liên tục cho đến khi đạt được mục tiêu cuối cùng.
4. Control flow / data flow: Luồng điều khiển chạy lặp từ Agent -> LLM -> Tool call -> Tool execution -> Result -> LLM -> Agent.
5. Decision points: LLM quyết định dừng vòng lặp khi nhận thấy mục tiêu đã được hoàn thành đầy đủ.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Code-first tool definitions
  - Purpose - mục đích: Khai báo công cụ cho tác tử trực tiếp từ hàm Python mà không cần decorators (lớp trang trí) rườm rà.
  - When to use - dùng khi nào: Khi muốn giữ code nghiệp vụ sạch sẽ, dễ viết kiểm thử đơn vị độc lập.
  - Trade-off - đánh đổi: Đòi hỏi lập trình viên phải ghi đầy đủ type hints (gợi ý kiểu dữ liệu) và docstrings (chú thích hàm) để framework tự động trích xuất schema cho LLM đọc.
  - Common mistake - lỗi dễ gặp: Quên viết docstring hoặc mô tả tham số không rõ ràng khiến LLM gọi công cụ sai cách hoặc không thể nhận diện công cụ.

## 8. Code Walkthrough - Phân tích code nếu có
Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Google ADK
  - Pros: Tích hợp gốc rất tốt với Gemini, hỗ trợ trực quan hóa cực đẹp qua ADK Web, có sẵn A2A và MCP.
  - Cons: Stack (ngăn xếp công nghệ) tương đối nặng nề, nhiều plumbing (đường ống cấu hình) hơn các framework tối giản khác.
  - When to choose: Phù hợp nhất cho các dự án lớn viết bằng Python/TypeScript sử dụng Gemini làm lõi và cần debug luồng đi của tác tử một cách trực quan.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Nhầm lẫn giữa việc sử dụng Vertex AI và Gemini API thông thường của Google AI Studio.
  - Root cause: ADK hỗ trợ cả hai nhưng Vertex AI yêu cầu thiết lập tài khoản Google Cloud Platform phức tạp hơn.
  - Symptom: Agent báo lỗi xác thực credentials khi cố gắng kết nối.
  - Fix / prevention: Đặt biến môi trường `GOOGLE_GENAI_USE_VERTEXAI="FALSE"` trong file cấu hình `.env` để ép ADK sử dụng Google AI Studio.

## 11. Knowledge Extension - Kiến thức mở rộng
Google ADK phiên bản 2.x giới thiệu Workflow Runtime dựa trên đồ thị (graph), cho phép định nghĩa các luồng công việc phức tạp có tính kiểm soát cao (deterministic) thay vì phụ thuộc hoàn toàn vào tính tự chủ tự do của LLM trong vòng lặp.

## 12. Study Pack - Gói ôn tập
### Must remember
- Định nghĩa AI Agent của cộng đồng: LLM + Loop + Tools = Goal.
- Quy trình 5 bước xây dựng agent: Create -> Run -> Add tools -> Add MCP -> Loop with goal.
- Google ADK ra mắt tháng 4/2025, hiện tại phiên bản v2.x là chủ đạo.
- ADK Web là dashboard quan sát cục bộ chạy trên cổng 8000.
- ADK hỗ trợ Gemini natively nhưng có thể cắm các model khác qua LiteLLM.

### Self-check questions
1. Công thức định nghĩa AI Agent mà cộng đồng đã thống nhất bao gồm những thành phần nào?
2. Google ADK Web dashboard giải quyết khó khăn gì trong quá trình debug tác tử?
3. Tại sao nói "biết một agent framework là biết tất cả"?

### Flashcards
- Q: AI Agent là gì?
  A: Là một LLM nằm trong một vòng lặp (loop) với các công cụ (tools) để giải quyết một mục tiêu (goal).
- Q: Làm thế nào để đổi mô hình LLM trong Google ADK sang OpenAI hay OpenRouter?
  A: Sử dụng thư viện LiteLLM làm cầu nối trung gian được tích hợp sẵn trong ADK.

### Interview Q&A nếu phù hợp
- Q: Lợi ích của việc thiết kế "code-first" trong Google ADK là gì và lập trình viên cần lưu ý điều gì khi viết công cụ?
  A: Lợi ích là giữ code sạch, dễ viết unit test vì công cụ chỉ là các hàm Python thuầny. Lập trình viên bắt buộc phải viết đầy đủ type hints và docstrings mô tả rõ ràng nhiệm vụ của hàm cũng như các đối số, vì ADK sẽ phân tích tĩnh (static analysis) các thành phần này để tự động sinh ra JSON schema gửi cho LLM.

## 13. Missing Inputs - Còn thiếu gì
Buổi học giới thiệu tổng quan đầy đủ, không thiếu thông tin cấu hình hay tài nguyên học tập.

---

# 102. Day 1 - Build Your First Google ADK Agent and Add Tools

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([board.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/board.py), [lab.ipynb](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/lab.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Code trong file `board.py` và notebook `lab.ipynb` khớp hoàn toàn với mô tả cách thức hoạt động của SQLite board trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Xây dựng agent đầu tiên sử dụng lớp `LlmAgent` trong ADK với mô hình mặc định là `gemini-3.1-flash-lite`.
- Tham số cấu hình system prompt trong ADK sử dụng tên là `instruction` (số ít), khác biệt với `instructions` của OpenAI SDK.
- Thực thi agent thông qua `InMemoryRunner` với phương thức `run_debug` để nhận phản hồi đơn giản (chưa chạy loop thực sự).
- Thiết lập một whiteboard (bảng chia sẻ) to-do list sử dụng cơ sở dữ liệu SQLite làm substrate (nền tảng chia sẻ trạng thái) lâu dài giữa các agent.
- Định nghĩa các công cụ Python thuần túy để agent tương tác với SQLite whiteboard mà không cần decorator, chỉ dựa trên type hints và docstring.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách khởi tạo và cấu hình một `LlmAgent` cơ bản.
  - Hiểu kiến trúc SQLite whiteboard làm substrate chia sẻ công việc cho multi-agent.
- Practical goals - mục tiêu thực hành:
  - Viết được các hàm Python tương tác với SQLite và bọc thành công cụ cung cấp cho tác tử.
  - Chạy thử tác tử trong môi trường notebook qua `InMemoryRunner`.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác nhau giữa một `LlmAgent` tĩnh (chỉ gọi LLM) và một tác tử AI thực sự có loop.
  - Cách SQLite whiteboard đồng bộ hóa các step của công việc dưới một goal chung.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp bài giới thiệu tổng quan 101, bài học này trực tiếp thực hiện các bước 1, 2 và 3 của quy trình 5 bước: Khởi tạo agent, chạy thử và thêm các công cụ Python tự viết.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: LlmAgent
  - Meaning - nghĩa: Lớp tác tử ngôn ngữ lớn của ADK.
  - Why it matters - vì sao quan trọng: Là abstraction (sự trừu tượng) cơ bản đại diện cho tác tử, nhận cấu hình mô hình, system prompt và các công cụ được phép sử dụng.
  - Relationship - liên hệ với khái niệm khác: Được đưa vào `InMemoryRunner` để thực thi.
- Term - thuật ngữ: SQLite Whiteboard
  - Meaning - nghĩa: Bảng công việc lưu trữ bằng SQLite.
  - Why it matters - vì sao quan trọng: Đóng vai trò là substrate (nền tảng) chia sẻ trạng thái công việc. Mỗi goal lớn chứa nhiều step nhỏ, giúp các agent điều phối chéo nhau.
  - Relationship - liên hệ với khái niệm khác: Trạng thái của whiteboard được đọc ghi liên tục thông qua các công cụ của agent như `show_todos` hay `complete_task`.
- Term - thuật ngữ: instruction
  - Meaning - nghĩa: Lệnh hệ thống (system prompt) trong ADK.
  - Why it matters - vì sao quan trọng: Cú pháp bắt buộc của ADK để cấu hình hành vi cốt lõi của mô hình.
  - Relationship - liên hệ với khái niệm khác: Tương đương với tham số `instructions` trong OpenAI Agents SDK.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình tương tác với SQLite whiteboard của tác tử:
1. Input: Goal (mục tiêu) lớn được đưa vào bảng thông qua hàm `add_goal("task text")`.
2. Processing steps:
   - Tác tử gọi công cụ `show_todos()` để xem danh sách nhiệm vụ hiện tại trên board.
   - Tác tử phân tích goal và gọi công cụ `plan_steps()` để thêm các step con (checklist) liên quan vào bảng dưới goal_id tương ứng.
   - Tác tử thực hiện công việc và gọi công cụ `complete_task()` cho từng step_id sau khi hoàn thành.
3. Output: Trạng thái các nhiệm vụ trong database được cập nhật từ `pending` sang `in_progress` rồi `done`.
4. Control flow / data flow: Dữ liệu di chuyển từ database SQLite vật lý thông qua module Python `board.py` lên các wrapper tools và truyền vào agent.
5. Decision points: Tác tử quyết định hoàn thành step nào tiếp theo dựa trên danh sách pending steps trả về từ database.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: WAL Mode in SQLite
  - Purpose - mục đích: Ghi nhật ký ghi trước (Write-Ahead Logging) giúp cho phép nhiều agent đọc và ghi đồng thời vào file database mà không gây xung đột khóa.
  - When to use - dùng khi nào: Cấu hình bắt buộc khi xây dựng whiteboard dùng chung cho môi trường multi-agent chạy cục bộ.
  - Trade-off - đánh đổi: Tạo ra thêm hai file tạm thời bên cạnh file `.sqlite` chính là `.sqlite-wal` và `.sqlite-shm`.
  - Common mistake - lỗi dễ gặp: Không kích hoạt WAL khiến SQLite ném lỗi lock tranh chấp khi nhiều tác tử gọi công cụ ghi đồng thời.
- Technique - kỹ thuật: SQLite busy_timeout
  - Purpose - mục đích: Thiết lập thời gian chờ (timeout) cho các kết nối ghi để đợi tiến trình khác hoàn thành thay vì báo lỗi ngay lập tức.
  - When to use - dùng khi nào: Cấu hình kèm theo WAL mode khi khởi tạo kết nối database.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [board.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/board.py)
- Purpose - mục đích: Thiết lập và quản lý SQLite to-do board dùng chung cho các agent.
- Key logic - logic chính: Sử dụng WAL mode và busy timeout để xử lý concurrency (tính đồng thời) khi chạy multi-agent.
- Important lines / functions:
  - `_connect()` (L23-28): Mở kết nối SQLite, Row factory trả về dạng dict, thực thi `PRAGMA journal_mode=WAL` và `PRAGMA busy_timeout=5000`.
  - `reset_board()` (L31-43): Xóa bảng cũ và tạo lại bảng `todos` với các trường `id`, `parent_id` (trỏ đến goal cha), `task`, `status`, `result`.
  - `add_goal()` (L46-50) & `add_step()` (L53-59): Các hàm chèn dữ liệu goal và step con tương ứng.
  - `complete_todo()` (L77-83): Cập nhật trạng thái thành `done` kèm theo tóm tắt kết quả vào trường `result`.

### File: [task_worker/agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/task_worker/agent.py) (L35-50)
- Purpose - mục đích: Bọc các hàm SQLite thành công cụ cho tác tử ADK.
- Key logic - logic chính: Định nghĩa các hàm Python thuần có kiểu dữ liệu tường minh và docstrings mô tả rõ ràng để framework tự sinh JSON schema.
- Important lines / functions:
  - `show_todos() -> list[dict]` (L35-37): Trả về danh sách todos hiện tại trên board qua `board.list_todos()`.
  - `plan_steps(goal_id: int, steps: list[str]) -> dict` (L40-43): Thêm danh sách checklist steps con dưới một `goal_id`.
  - `complete_task(task_id: int, result: str) -> dict` (L46-49): Gọi hàm `board.complete_todo()` để cập nhật hoàn thành công việc.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Decorator-free Tools (Định nghĩa công cụ không dùng decorator của ADK)
  - Pros: Code sạch sẽ, các hàm Python hoạt động hoàn toàn độc lập, rất dễ dàng viết unit test mà không cần import framework.
  - Cons: Bắt buộc lập trình viên phải ghi chính xác kiểu dữ liệu (type hints) và viết docstring rõ ràng, nếu không framework sẽ sinh schema bị thiếu hoặc lỗi khiến LLM không gọi được.
  - When to choose: Lựa chọn mặc định và duy nhất khi viết các công cụ Python cho Google ADK.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: SQLite ném lỗi `sqlite3.OperationalError: database is locked`.
  - Root cause: Không cấu hình chế độ ghi trước WAL hoặc đặt busy timeout quá thấp trong khi các tác tử chạy bất đồng bộ cùng lúc cập nhật trạng thái board.
  - Symptom: Tiến trình của agent bị crash khi đang cố gắng cập nhật trạng thái hoàn thành nhiệm vụ.
  - Fix / prevention: Luôn đảm bảo hàm kết nối database gọi `PRAGMA journal_mode=WAL` và `PRAGMA busy_timeout=5000` ngay sau khi mở connection.

## 11. Knowledge Extension - Kiến thức mở rộng
Whiteboard pattern (mẫu thiết kế bảng chia sẻ) là một kiến trúc kinh điển trong lập trình hệ thống phân tán và multi-agent. Thay vì các tác tử giao tiếp trực tiếp với nhau (tốn băng thông và khó kiểm soát trạng thái), chúng giao tiếp gián tiếp bằng cách thay đổi trạng thái của một bảng thông tin chung.

## 12. Study Pack - Gói ôn tập
### Must remember
- Khai báo system prompt trong `LlmAgent` thông qua thuộc tính `instruction` (số ít).
- SQLite WAL mode và busy timeout là chìa khóa để điều phối đa tác tử đồng thời trên máy cục bộ.
- ADK tự động sinh JSON schema cho tool dựa vào Python type hints và docstrings của hàm.

### Self-check questions
1. Sự khác biệt cú pháp cấu hình system prompt giữa OpenAI Agents SDK và Google ADK là gì?
2. Bằng cách nào Google ADK hiểu được tham số truyền vào của một tool mà không cần khai báo decorator?
3. Trình bày ý tưởng của mô hình Whiteboard trong điều phối đa tác tử?

### Flashcards
- Q: Thuộc tính truyền system prompt cho `LlmAgent` của ADK tên là gì?
  A: `instruction`.
- Q: Lỗi "database is locked" trong SQLite whiteboard được phòng ngừa bằng cách nào?
  A: Kích hoạt chế độ ghi WAL (`PRAGMA journal_mode=WAL`) và cài đặt `PRAGMA busy_timeout=5000`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên hay ngữ cảnh cấu hình cho bài học này.

---

# 103. Day 1 - ADK Agent Loop with MCP Tools and the ADK Web Dashboard

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([task_worker/agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/task_worker/agent.py), [worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/worker.py), [lab.ipynb](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/lab.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các tệp tin cấu hình máy chủ MCP filesystem và mã thực thi trong `worker.py` hoạt động ăn khớp với kịch bản chạy thử nghiệm trên terminal được mô tả trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Tích hợp tiêu chuẩn MCP (Model Context Protocol) để cắm máy chủ file system cục bộ (`@modelcontextprotocol/server-filesystem` chạy qua `npx`).
- Giới hạn quyền truy cập của tác tử (sandbox) chỉ trong thư mục `workspace` của dự án để đảm bảo an toàn hệ thống.
- Chạy tác tử trong vòng lặp tự chủ thực sự (`async loop`) thông qua `InMemoryRunner` và `session`.
- Tác tử tự động đọc file `notes.txt`, lập kế hoạch checklist các bước con, thực hiện dịch nội dung sang tiếng Tây Ban Nha và ghi vào `spanish.txt`, cuối cùng cập nhật hoàn thành tác vụ trên SQLite board.
- Sử dụng giao diện `adk web` chạy cục bộ trên cổng 8000 để theo dõi đồ thị tương tác (trace graph visualization) của tác tử thời gian thực.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách thức hoạt động của tiêu chuẩn kết nối MCP (Model Context Protocol).
  - Nắm được cơ chế hoạt động của một tác tử tự chủ thực sự chạy trong loop với goal xác định.
- Practical goals - mục tiêu thực hành:
  - Cấu hình thành công `McpToolset` kết nối với filesystem server qua stdio.
  - Khởi chạy tác tử thông qua script CLI `worker.py` và theo dõi trên `adk web` dashboard.
- What learner should be able to explain - người học cần giải thích được:
  - Lợi ích của việc sử dụng MCP server để tái sử dụng công cụ thay vì tự viết mã tương tác file hệ thống.
  - Cách thức cấu hình hạn chế thư mục làm việc (sandbox) của tác tử.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Bài 102, nâng cấp tác tử từ việc gọi các công cụ Python thuần tự viết sang tích hợp công cụ hệ thống file của bên thứ ba qua giao thức MCP, và nâng cấp từ việc chạy thử đơn giản (`run_debug` tĩnh) lên vòng lặp thực thi bất đồng bộ hoàn chỉnh (`run_async` trong loop).

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Model Context Protocol (MCP)
  - Meaning - nghĩa: Giao thức ngữ cảnh mô hình.
  - Why it matters - vì sao quan trọng: Một tiêu chuẩn mở giúp các ứng dụng AI kết nối một cách an toàn và nhất quán tới các nguồn dữ liệu và công cụ có sẵn mà không cần lập trình lại từ đầu.
  - Relationship - liên hệ với khái niệm khác: MCP Server cung cấp danh sách công cụ; MCP Client (tác tử ADK) kết nối tiêu thụ các công cụ đó.
- Term - thuật ngữ: McpToolset
  - Meaning - nghĩa: Bộ công cụ MCP trong ADK.
  - Why it matters - vì sao quan trọng: Khớp nối của ADK dùng để khai báo và duy trì kết nối đầu vào/đầu ra tiêu chuẩn (`stdio`) tới một máy chủ MCP bên ngoài.
  - Relationship - liên hệ với khái niệm khác: Được khai báo trong danh sách `tools` của `LlmAgent`.
- Term - thuật ngữ: InMemoryRunner
  - Meaning - nghĩa: Bộ thực thi tác tử trong bộ nhớ.
  - Why it matters - vì sao quan trọng: Đối tượng quản lý vòng lặp chạy tác tử, gửi nhận các sự kiện (events) bất đồng bộ trong suốt phiên làm việc.
  - Relationship - liên hệ với khái niệm khác: Kết hợp với `session` để lưu trữ bối cảnh chạy của tác tử.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng chạy tự chủ đầu-cuối của Agent Loop dịch thuật:
1. Input: Goal được seed vào SQLite board: "Read notes.txt, translate its contents into natural Spanish, and write the Spanish to spanish.txt."
2. Processing steps:
   - Khởi chạy tiến trình bất đồng bộ bằng lệnh `uv run worker.py`.
   - Tác tử gọi công cụ `show_todos()` để lấy mục tiêu lớn.
   - Tác tử gọi công cụ `plan_steps()` để sinh checklist 3 bước con trên SQLite board.
   - Tác tử gọi tool `read_file` (cung cấp bởi MCP filesystem server) để đọc file `notes.txt`.
   - LLM tự dịch nội dung file sang tiếng Tây Ban Nha.
   - Tác tử gọi tool `write_file` (cung cấp bởi MCP filesystem server) để ghi bản dịch ra `spanish.txt`.
   - Tác tử gọi công cụ `complete_task()` để tick hoàn thành các bước và hoàn tất mục tiêu.
3. Output: File `spanish.txt` chứa bản dịch chính xác xuất hiện trong thư mục workspace, SQLite board hiển thị tất cả các task đã hoàn thành (`done`).
4. Control flow / data flow: Chạy bất đồng bộ qua `asyncio.run()` trong script Python.
5. Decision points: Agent tự chọn gọi công cụ file system của MCP khi cần đọc/ghi file dựa trên chỉ dẫn của system prompt.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Redirecting Stderr to DEVNULL in MCP Connection
  - Purpose - mục đích: Tắt các log khởi động rác của npx và giải quyết lỗi thiếu file descriptor (bộ mô tả file) thực tế trên hệ điều hành Windows khi chạy notebook Jupyter.
  - When to use - dùng khi nào: Khai báo kết nối `StdioConnectionParams` tới MCP server chạy qua Node.js/npx trên máy Windows.
  - Trade-off - đánh đổi: Lập trình viên sẽ không nhìn thấy thông báo lỗi nếu máy chủ MCP gặp sự cố khởi chạy thất bại dưới nền.
  - Common mistake - lỗi dễ gặp: Quên đặt `errlog=subprocess.DEVNULL` trên Windows Jupyter Notebook dẫn đến tình trạng kernel bị treo cứng khi cố gắng spawn tiến trình con của MCP.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [task_worker/agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/task_worker/agent.py) (L52-82)
- Purpose - mục đích: Định nghĩa tác tử worker chính tích hợp công cụ SQLite board và MCP filesystem.
- Key logic - logic chính: Sử dụng `McpToolset` để khởi chạy một tiến trình Node.js chạy filesystem server scoped trong thư mục workspace.
- Important lines / functions:
  - `StdioServerParameters(command="npx", args=["-y", "@modelcontextprotocol/server-filesystem", str(WORKSPACE)], cwd=str(WORKSPACE))` (L57-61): Khởi chạy máy chủ file system và cấu hình thư mục làm việc hiện tại (`cwd`) trỏ về workspace để cô lập tầm vực tác tử.
  - `errlog=subprocess.DEVNULL` (L67): Tắt log lỗi stderr của MCP server để tránh treo tiến trình.
  - `tools=[show_todos, plan_steps, complete_task, filesystem]` (L81): Tích hợp đồng thời cả công cụ Python tự viết và công cụ hệ thống của MCP.

### File: [worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/worker.py)
- Purpose - mục đích: Script khởi chạy CLI và seed dữ liệu cho tác tử hoạt động.
- Key logic - logic chính: Đóng gói luồng thực thi bất đồng bộ của tác tử bằng `InMemoryRunner` giúp dễ dàng khởi chạy từ terminal.
- Important lines / functions:
  - `seed()` (L28-33): Reset SQLite board, dọn dẹp file dịch cũ và ghi goal mới.
  - `run()` (L36-38): Khởi chạy vòng lặp tác tử bất đồng bộ qua `runner.run_debug()` với log verbose chi tiết.
  - `board.claim_todo(goal_id)` (L56): Đánh dấu tác tử bắt đầu nhận nhiệm vụ trước khi khởi chạy runner.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: MCP Tool integration (Tích hợp công cụ qua MCP)
  - Pros: Tái sử dụng được hàng trăm công cụ hệ thống được tối ưu hóa sẵn từ cộng đồng (file system, database, browser), không cần tự viết mã và thiết kế prompt cho tool.
  - Cons: Phụ thuộc vào môi trường runtime bên ngoài (Node.js/npm/npx), tốn thêm tài nguyên khởi chạy tiến trình phụ.
  - When to choose: Lựa chọn tối ưu khi ứng dụng cần các thao tác chuẩn với hệ thống file, cơ sở dữ liệu hoặc dịch vụ bên thứ ba đã có sẵn tiêu chuẩn MCP hỗ trợ.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Tác tử can thiệp ghi đè hoặc đọc trộm các file nhạy cảm bên ngoài thư mục làm việc của dự án.
  - Root cause: Cấu hình thư mục root của máy chủ MCP filesystem quá rộng (ví dụ trỏ vào ổ `G:\` hoặc ổ `C:\`).
  - Symptom: Tác tử vô tình sửa đổi mã nguồn hoặc các file cấu hình cấu trúc của framework.
  - Fix / prevention: Luôn truyền đường dẫn tuyệt đối đến thư mục `workspace` chuyên dụng và đặt `cwd` của server parameters tại đó để cô lập hoàn toàn quyền hạn của tác tử.

## 11. Knowledge Extension - Kiến thức mở rộng
Giao diện trực quan `adk web` của Google ADK khởi chạy một máy chủ Starlette cục bộ, quét toàn bộ thư mục hiện tại để tìm các định nghĩa tác tử và hiển thị luồng suy nghĩ dưới dạng đồ thị Node-Edge. Mỗi công cụ được gọi sẽ hiện lên như một node trung gian giúp lập trình viên kiểm tra trực quan thứ tự gọi tool của tác tử một cách dễ dàng.

## 12. Study Pack - Gói ôn tập
### Must remember
- Giao thức MCP giúp kết nối nhanh chóng tác tử với các bộ công cụ viết sẵn.
- Node.js là bắt buộc để chạy lệnh `npx` khởi động filesystem server của Anthropic.
- Để chạy visual dashboard của ADK cục bộ, sử dụng lệnh `uv run adk web`.
- Hạn chế tầm vực ghi file của tác tử bằng cách truyền thư mục workspace cô lập vào MCP server.

### Self-check questions
1. MCP (Model Context Protocol) giải quyết vấn đề gì trong phát triển ứng dụng AI?
2. Hãy nêu cách thức cấu hình tắt stderr của MCP server trên môi trường Windows để tránh crash kernel Jupyter?
3. Mô tả cách thức hoạt động của công cụ visual dashboard `adk web`?

### Flashcards
- Q: Lệnh terminal để khởi chạy máy chủ quan sát cục bộ của ADK là gì?
  A: `uv run adk web`.
- Q: Lớp nào trong ADK dùng để cấu hình kết nối stdio với máy chủ MCP?
  A: `McpToolset`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên hay ngữ cảnh cấu hình cho bài thực hành này.

---

# 105. Day 1 - The A2A Protocol - Agent Cards and a Live Agent2Agent Demo

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([a2a_demo/server.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/a2a_demo/server.py), [a2a_demo/spanish_concierge/agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/a2a_demo/spanish_concierge/agent.py))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các file cấu hình server A2A dịch thuật và client concierge chạy chính xác theo kịch bản kết nối local port 8001 được mô tả trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu giao thức Agent-to-Agent (A2A) do Google phát triển và chuyển giao lại cho Linux Foundation để tiêu chuẩn hóa cách thức các tác tử tìm kiếm và cộng tác từ xa.
- Khái niệm `agent card` (thẻ thông tin tác tử) là một tệp JSON được phục vụ tại endpoint cố định `/.well-known/agentcard.json` đóng vai trò làm "danh thiếp" mô tả năng lực của tác tử.
- Đưa ra góc nhìn skepticism (sự hoài nghi) của giảng viên về mức độ nhận nuôi (adoption) hiện tại của A2A: Ngành công nghiệp vẫn đang chật vật khâu nối (stitching) các LLM call nội bộ chứ chưa sẵn sàng cho việc cộng tác từ xa; MCP hoàn toàn có thể bọc agent làm tool khiến A2A bị chồng chéo.
- Thực hành demo A2A: `Spanish Concierge` (client agent) nhận câu hỏi của user, nhận biết yêu cầu dịch thuật và ủy quyền (delegate) cuộc gọi A2A đến `Translator Agent` chạy trên cổng 8001 để lấy bản dịch tiếng Tây Ban Nha.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu giao thức A2A và cấu trúc của một `Agent Card` metadata JSON.
  - Hiểu sự chồng chéo và bổ trợ giữa hai tiêu chuẩn MCP và A2A.
- Practical goals - mục tiêu thực hành:
  - Khởi chạy được Starlette app phục vụ dịch vụ A2A thông qua `to_a2a()`.
  - Cấu hình được client agent kết nối từ xa bằng `RemoteA2aAgent`.
- What learner should be able to explain - người học cần giải thích được:
  - Sự hoài nghi về mức độ phổ biến thực tế của A2A ở thời điểm hiện tại.
  - Cách A2A giúp tác tử tự động đọc thông tin năng lực của một tác tử khác tại URL cố định.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Bài 103, giới thiệu giao thức A2A như một cơ chế thay thế giúp các tác tử giao tiếp trực tiếp với nhau thông qua mạng HTTP thay vì tương tác gián tiếp qua SQLite whiteboard hay file system của MCP.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: A2A Protocol
  - Meaning - nghĩa: Giao thức giao tiếp giữa tác tử với tác tử.
  - Why it matters - vì sao quan trọng: Tiêu chuẩn hóa cách các agent mô tả năng lực và định dạng payload gọi API để các hệ thống AI khác nhau có thể cộng tác tự động.
  - Relationship - liên hệ với khái niệm khác: Thường được đặt cạnh MCP như hai tiêu chuẩn bổ trợ (MCP kết nối agent-tool, A2A kết nối agent-agent).
- Term - thuật ngữ: Agent Card
  - Meaning - nghĩa: Thẻ năng lực tác tử.
  - Why it matters - vì sao quan trọng: Tệp metadata JSON chứa thông tin tên, mô tả nhiệm vụ và danh sách các endpoint gọi API của tác tử để client tự động parse và hiểu được.
  - Relationship - liên hệ với khái niệm khác: Phục vụ cố định tại endpoint `.well-known/agentcard.json`.
- Term - thuật ngữ: RemoteA2aAgent
  - Meaning - nghĩa: Tác tử A2A từ xa.
  - Why it matters - vì sao quan trọng: Một lớp trong ADK đại diện cho tác tử chạy ở máy chủ khác, được ánh xạ cục bộ thông qua URL của Agent Card.
  - Relationship - liên hệ với khái niệm khác: Được đưa vào danh sách `sub_agents` của một agent chính để làm nhiệm vụ ủy quyền.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình giao tiếp A2A trong Lab Demo:
1. Input: User gửi câu tiếng Anh cần dịch tới tác tử `Spanish Concierge`.
2. Processing steps:
   - Tác tử `Spanish Concierge` (chạy visual trên `adk web` cổng 8000) nhận tin nhắn của User.
   - LLM nhận diện yêu cầu dịch và kiểm tra danh sách `sub_agents` thấy `translator_agent` có khả năng dịch tiếng Tây Ban Nha (đọc từ Agent Card).
   - Tác tử gửi một HTTP POST request qua giao thức A2A tới máy chủ `Translator Agent` chạy trên cổng 8001.
   - Máy chủ `Translator Agent` thực thi dịch bằng Gemini cục bộ của nó và trả về kết quả dịch dạng text.
3. Output: User nhận được bản dịch tiếng Tây Ban Nha chính xác từ `Spanish Concierge`.
4. Control flow / data flow: Giao tiếp qua HTTP REST client-server giữa hai cổng 8000 và 8001.
5. Decision points: Tác tử gốc tự động đưa ra quyết định ủy quyền dựa trên mô tả năng lực ghi trên danh thiếp Agent Card của tác tử phụ.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Exposing Agent as Starlette Service via to_a2a
  - Purpose - mục đích: Đóng gói một ADK agent thông thường thành một ASGI web application tuân thủ chuẩn A2A của Linux Foundation.
  - When to use - dùng khi nào: Khi muốn chia sẻ tác tử của mình cho các nhà phát triển khác truy cập trực tiếp qua HTTP.
  - Trade-off - đánh đổi: Phải duy trì máy chủ web chạy liên tục và quản lý xung đột cổng (port management).

## 8. Code Walkthrough - Phân tích code nếu có
### File: [a2a_demo/server.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/a2a_demo/server.py)
- Purpose - mục đích: Xuất bản tác tử dịch thuật thành dịch vụ web A2A.
- Key logic - logic chính: Sử dụng hàm utility `to_a2a` của ADK để bọc tác tử Gemini thông thường thành Starlette ASGI app.
- Important lines / functions:
  - `to_a2a(root_agent, port=8001)` (L38): Khởi tạo ASGI app và chỉ định cổng quảng cáo trong Agent Card JSON.

### File: [a2a_demo/spanish_concierge/agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/1_google_adk_a2a/a2a_demo/spanish_concierge/agent.py)
- Purpose - mục đích: Khởi tạo concierge agent kết nối tới translator agent từ xa.
- Key logic - logic chính: Khai báo `RemoteA2aAgent` chỉ định đường dẫn tuyệt đối đến card JSON của remote agent, sau đó truyền vào danh sách `sub_agents` của LlmAgent.
- Important lines / functions:
  - `agent_card=f"http://localhost:8001{AGENT_CARD_WELL_KNOWN_PATH}"` (L31): Sử dụng hằng số fixed endpoint cố định của A2A để bắt tay.
  - `sub_agents=[translator]` (L43): Đăng ký remote agent làm tác tử phụ hỗ trợ cho tác tử chính.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Giao tiếp qua giao thức A2A
  - Pros: Tạo ra một chuẩn giao tiếp mở, phi tập trung giúp các agent tự động bắt tay, tìm kiếm năng lực của nhau qua Agent Card.
  - Cons: Mức độ nhận nuôi (adoption) trong ngành cực kỳ thấp; có thể dễ dàng bị thay thế bằng cách dùng MCP để bọc agent làm tool.
  - When to choose: Chỉ dùng khi muốn thử nghiệm các tính năng điều phối multi-agent liên mạng của Google ADK.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: `RemoteA2aAgent` báo lỗi kết nối hoặc không tìm thấy endpoint.
  - Root cause: Khởi tạo URL của `agent_card` sai định dạng (ví dụ chỉ truyền IP và cổng mà thiếu đường dẫn Well-known JSON).
  - Symptom: Client agent báo lỗi HTTP 404 khi cố gắng đọc metadata của server agent.
  - Fix / prevention: Luôn nối chuỗi hostname của server với hằng số `AGENT_CARD_WELL_KNOWN_PATH` của thư viện ADK.

## 11. Knowledge Extension - Kiến thức mở rộng
File Agent Card JSON chuẩn A2A chứa cấu trúc bao gồm các trường:
- `schema_version`: Phiên bản của chuẩn A2A.
- `name` & `description`: Tên và mô tả năng lực của tác tử.
- `endpoints`: Danh sách endpoint HTTP nhận request của tác tử để client agent biết chính xác nơi gửi tin nhắn.

## 12. Study Pack - Gói ôn tập
### Must remember
- A2A là viết tắt của Agent-to-Agent protocol, được quản lý bởi Linux Foundation.
- Well-known endpoint cố định của A2A Card là `/.well-known/agentcard.json`.
- Hàm `to_a2a` bọc tác tử ADK thành một Starlette app.
- Remote agent được đăng ký vào danh sách `sub_agents` của tác tử gốc để thực hiện ủy quyền tự động.

### Self-check questions
1. Giải thích lý do tại sao giảng viên hoài nghi về độ phổ biến của tiêu chuẩn A2A ở thời điểm hiện tại?
2. Điểm khác biệt cốt lộ giữa RemoteA2aAgent và một tool thông thường là gì?
3. Trình bày cấu trúc cơ bản của một Agent Card JSON?

### Flashcards
- Q: File metadata mô tả năng lực của A2A agent được gọi là gì?
  A: `agent card`.
- Q: Starlette app bọc agent phục vụ giao thức A2A được chạy bằng công cụ CLI nào của Python?
  A: `uvicorn`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên hay ngữ cảnh cấu hình cho bài học này.
