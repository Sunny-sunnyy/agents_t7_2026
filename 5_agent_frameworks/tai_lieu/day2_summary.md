# 106. Day 2 - Build AI Agents with Strands Agents from AWS and Bedrock

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([strands_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/strands_worker.py), [strands_lab.ipynb](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/strands_lab.ipynb))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các tài liệu thống nhất về tính năng gọn nhẹ của framework Strands và cách cấu hình model.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu AWS Strands (tên đầy đủ là Strands Agents), một SDK mã nguồn mở siêu nhẹ (lightweight) do AWS phát hành vào tháng 7 năm 2025 theo giấy phép Apache 2.0.
- Strands hỗ trợ cả hai ngôn ngữ Python và TypeScript để phục vụ đa dạng cộng đồng nhà phát triển.
- Framework này mặc định sử dụng AWS Bedrock, nhưng cho phép hoán đổi mô hình (provider swap) cực kỳ dễ dàng qua `OpenAIModel` chỉ với một dòng code.
- Định nghĩa công cụ bằng hàm Python có kiểu dữ liệu đầy đủ và bọc bằng decorator (lớp trang trí) `@tool` tương tự như LangChain.
- Tích hợp sẵn máy chủ MCP thông qua lớp `MCPClient` giúp quản lý tự động vòng đời kết nối.
- Sử dụng phương thức `invoke_async` của lớp `Agent` để chạy vòng lặp tác tử mà không cần thiết lập đồ thị phức tạp.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu kiến trúc tinh giản của AWS Strands và khả năng hoán đổi mô hình linh hoạt.
  - Hiểu cách Strands quản lý vòng đời của MCP client tự động dưới nền.
- Practical goals - mục tiêu thực hành:
  - Cấu hình và chạy thành công một Strands Agent sử dụng mô hình OpenAI kết nối với SQLite whiteboard.
  - Triển khai MCP filesystem server trong môi trường của Strands.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt về cú pháp khai báo tool (sử dụng decorator `@tool`) của Strands so với Google ADK (không dùng decorator).
  - Ưu thế và nhược điểm khi sử dụng một framework siêu nhẹ như Strands.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 1 về Google ADK, bài học này áp dụng lại đúng quy trình 5 bước xây dựng tác tử nhưng chuyển đổi sang framework AWS Strands, kế thừa cấu trúc SQLite whiteboard từ `board.py` để làm việc.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Strands Agents
  - Meaning - nghĩa: Khung phát triển tác tử gọn nhẹ của AWS.
  - Why it matters - vì sao quan trọng: Cung cấp giải pháp tối giản để chạy vòng lặp tác tử mà không cần cấu hình plumbing phức tạp, tối ưu hóa cho môi trường AWS Bedrock.
  - Relationship - liên hệ với khái niệm khác: Tương đương với Google ADK và OpenAI Agents SDK nhưng hướng tới sự tối giản tối đa.
- Term - thuật ngữ: OpenAIModel (in Strands)
  - Meaning - nghĩa: Lớp đại diện cho mô hình OpenAI trong Strands.
  - Why it matters - vì sao quan trọng: Cho phép cắm bất kỳ mô hình tương thích OpenAI nào (OpenAI, OpenRouter, Ollama) vào tác tử chạy trên nền tảng Strands.
  - Relationship - liên hệ với khái niệm khác: Nhận tham số cấu hình client tương tự như thư viện OpenAI chính thức.
- Term - thuật ngữ: MCPClient (in Strands)
  - Meaning - nghĩa: Trình khách kết nối MCP của Strands.
  - Why it matters - vì sao quan trọng: Tự động hóa việc kết nối stdio và khởi động tiến trình con của MCP server khi tác tử chạy.
  - Relationship - liên hệ với khái niệm khác: Tương đương với `McpToolset` của Google ADK.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi tác vụ dịch thuật của Strands Agent:
1. Input: Chuỗi thông điệp khởi chạy: "Please work the pending goal on the board."
2. Processing steps:
   - Khởi tạo tác tử bằng `Agent(model=model, system_prompt=INSTRUCTIONS, tools=[...])`.
   - Gọi phương thức bất đồng bộ `await worker.invoke_async(message)`.
   - Tác tử gọi `show_todos()` lấy danh sách goal trên SQLite board.
   - Tác tử gọi `plan_steps()` phân rã mục tiêu thành các step con.
   - Tác tử sử dụng `MCPClient` gọi công cụ `read_file` để lấy nội dung `notes.txt`.
   - LLM dịch nội dung sang tiếng Tây Ban Nha.
   - Tác tử gọi công cụ `write_file` qua MCP client để ghi ra `spanish.txt`.
   - Tác tử gọi `complete_task()` để tick hoàn thành các step trên SQLite board.
3. Output: File `spanish.txt` được tạo ra trong workspace, tất cả nhiệm vụ trên board chuyển thành `done`.
4. Control flow / data flow: Luồng bất đồng bộ (async event loop) chạy trực tiếp trong tiến trình Python thông qua `invoke_async`.
5. Decision points: Tác tử tự quyết định gọi công cụ tương tác file system dựa trên kết quả trả về của công cụ đọc board.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Strands @tool decorator
  - Purpose - mục đích: Đóng gói hàm Python thông thường thành một đối tượng công cụ tương thích với Strands.
  - When to use - dùng khi nào: Khai báo các công cụ tùy biến tự viết trong Strands.
  - Trade-off - đánh đổi: Phải sử dụng lệnh import decorator của Strands (`from strands import tool`).
  - Common mistake - lỗi dễ gặp: Quên viết đầy đủ mô tả đối số (args description) trong docstring khiến LLM gặp khó khăn khi sinh đối số JSON.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [strands_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/strands_worker.py)
- Purpose - mục đích: Thiết lập và thực thi Strands Agent chống lại SQLite board.
- Key logic - logic chính: Sử dụng decorator `@tool` và lớp `MCPClient` để cắm công cụ file system và board tools vào tác tử.
- Important lines / functions:
  - `model = OpenAIModel(client_args={"api_key": os.environ["OPENAI_API_KEY"]}, model_id=MODEL)` (L47): Khởi tạo mô hình OpenAI, mặc định dùng `gpt-5.4-mini`.
  - `@tool` decorations (L50, L56, L67): Bọc các hàm `show_todos`, `plan_steps`, `complete_task` thành công cụ chính thức.
  - `filesystem = MCPClient(...)` (L85-95): Thiết lập kết nối MCP filesystem server sử dụng `stdio_client` và `StdioServerParameters` chạy qua `npx`, ẩn log lỗi bằng `errlog=subprocess.DEVNULL`.
  - `worker = Agent(model=model, system_prompt=INSTRUCTIONS, tools=[...])` (L120-124): Khởi tạo agent với các tools được truyền dưới dạng mảng.
  - `await worker.invoke_async(message)` (L125): Kích hoạt loop tự chủ thực thi của tác tử.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: AWS Strands Agent
  - Pros: Siêu gọn nhẹ, không cần thiết lập đồ thị phức tạp, việc hoán đổi mô hình (provider swap) cực kỳ tinh giản và sạch sẽ.
  - Cons: Cộng đồng còn nhỏ, tài liệu sơ sài, thư viện thay đổi phiên bản rất nhanh (cần khóa chặt version trong môi trường sản xuất).
  - When to choose: Lựa chọn tối ưu khi muốn xây dựng tác tử đơn giản chạy trên hạ tầng AWS Bedrock hoặc cần tích hợp nhanh mà không muốn gánh thêm quá nhiều code plumbing.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Tác tử báo lỗi thiếu AWS Credentials (thông tin xác thực AWS) khi khởi chạy.
  - Root cause: Một `Agent` Strands trống không truyền tham số `model` sẽ tự động tìm kiếm cấu hình xác thực AWS Bedrock trong môi trường.
  - Symptom: Crash tiến trình ngay khi khởi tạo agent.
  - Fix / prevention: Luôn khởi tạo và truyền đối tượng `model` cụ thể (ví dụ: `OpenAIModel`) vào tham số constructor của `Agent`.

## 11. Knowledge Extension - Kiến thức mở rộng
AWS Strands hỗ trợ tích hợp sâu sắc với OpenTelemetry. Điều này cho phép xuất dữ liệu trace (dấu vết chạy của agent) trực tiếp sang các hệ thống giám sát sản xuất (observability platforms) như LangFuse hoặc AWS CloudWatch mà không cần viết thêm code trung gian.

## 12. Study Pack - Gói ôn tập
### Must remember
- Strands là framework mã nguồn mở của AWS phát hành tháng 7 năm 2025.
- Cú pháp khai báo tool của Strands yêu cầu sử dụng decorator `@tool`.
- Phương thức kích hoạt loop chạy tác tử là `invoke_async`.
- Strands mặc định chạy Bedrock nhưng dễ dàng đổi sang OpenAI thông qua `OpenAIModel`.

### Self-check questions
1. Hãy so sánh cách cắm tool trong AWS Strands và Google ADK?
2. Bằng cách nào để hoán đổi mô hình của Strands sang sử dụng dịch vụ OpenRouter hay Ollama cục bộ?
3. Vai trò của `MCPClient` trong Strands là gì?

### Flashcards
- Q: Lớp mô hình dùng để kết nối với OpenAI trong Strands tên là gì?
  A: `OpenAIModel`.
- Q: Phương thức để khởi chạy tiến trình bất đồng bộ của Strands Agent là gì?
  A: `invoke_async`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu thông tin hay tài nguyên cấu hình.

---

# 107. Day 1 - Build AI Agents with Pydantic AI and Structured Outputs

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([pydantic_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/pydantic_worker.py), [pydantic_lab.ipynb](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/pydantic_lab.ipynb))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Mã nguồn trong file thực tế sử dụng đúng các lớp `Agent` và `MCPToolset` của thư viện `pydantic_ai`.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu Pydantic AI, khung phát triển tác tử hướng tới type safety (an toàn kiểu dữ liệu) phát triển bởi đội ngũ đứng sau thư viện Pydantic nổi tiếng.
- Đây là một trong những framework đời đầu (beta năm 2024), từng là nguồn cảm hứng thiết kế cho OpenAI Agents SDK khi ra mắt.
- Cú pháp hệ thống prompt trong Pydantic AI sử dụng tham số `instructions` (số nhiều) giống như OpenAI SDK.
- Hỗ trợ xuất structured outputs (đầu ra cấu trúc) trực tiếp thành các đối tượng Pydantic đã được xác thực tự động.
- Cung cấp khả năng tích hợp công cụ linh hoạt: hỗ trợ cắm trực tiếp hàm Python thuần (không cần decorator) tương tự Google ADK.
- Tích hợp máy chủ MCP thông qua lớp `MCPToolset` kết hợp với `StdioTransport`.
- Sử dụng giải pháp quan sát LogFire (của cùng nhà phát triển Pydantic) để giám sát dấu vết thực thi của tác tử.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu triết lý thiết kế hướng type safety của Pydantic AI và tính năng sinh structured outputs.
  - Hiểu cách thức tích hợp MCP server trong Pydantic AI thông qua transport layer.
- Practical goals - mục tiêu thực hành:
  - Cấu hình và khởi chạy thành công một Pydantic AI Agent kết nối với SQLite whiteboard.
  - Thiết lập thành công `MCPToolset` sử dụng stdio transport giới hạn trong thư mục workspace.
- What learner should be able to explain - người học cần giải thích được:
  - Sự ảnh hưởng của Pydantic AI lên thiết kế của OpenAI Agents SDK (ví dụ: tham số `instructions`).
  - Lợi ích của structured outputs trong việc xây dựng hệ thống sản xuất tin cậy.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp phần Strands của Day 2, bài học này chuyển giao sang Pydantic AI, áp dụng quy trình 5 bước xây dựng tác tử để giải quyết bài toán whiteboard và dịch thuật file hệ thống.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Pydantic AI
  - Meaning - nghĩa: Khung phát triển tác tử an toàn kiểu dữ liệu của Pydantic.
  - Why it matters - vì sao quan trọng: Đảm bảo dữ liệu đầu vào, đầu ra và dữ liệu truyền qua các công cụ của tác tử luôn được kiểm tra kiểu chặt chẽ thông qua các mô hình Pydantic.
  - Relationship - liên hệ với khái niệm khác: Tích hợp sâu sắc với LogFire để làm observability.
- Term - thuật ngữ: Structured Outputs
  - Meaning - nghĩa: Đầu ra có cấu trúc.
  - Why it matters - vì sao quan trọng: Ép LLM trả về kết quả tuân thủ chính xác một schema dữ liệu định sẵn thay vì sinh văn bản tự do, giúp hệ thống lập trình phía sau xử lý tin cậy 100%.
  - Relationship - liên hệ với khái niệm khác: Được khai báo qua thuộc tính `result_item_type` hoặc kiểu đầu ra của agent.
- Term - thuật ngữ: MCPToolset
  - Meaning - nghĩa: Bộ công cụ MCP của Pydantic AI.
  - Why it matters - vì sao quan trọng: Đối tượng dùng để kết nối và nạp các công cụ từ máy chủ MCP vào tác tử.
  - Relationship - liên hệ với khái niệm khác: Nhận tham số là một đối tượng `StdioTransport`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi tác vụ dịch thuật của Pydantic AI Agent:
1. Input: Thông điệp kích hoạt: "Please work the pending goal on the board."
2. Processing steps:
   - Khởi tạo tác tử bằng `Agent(MODEL, instructions=INSTRUCTIONS, tools=[...], toolsets=[...])`.
   - Mở block ngữ cảnh bất đồng bộ `async with worker:`.
   - Gọi `await worker.run(message)` để chạy vòng lặp tác tử.
   - Tác tử gọi `show_todos()` lấy danh sách task trên board SQLite.
   - Tác tử gọi `plan_steps()` sinh checklist steps.
   - Tác tử gọi tool `read_file` (của MCP server) đọc file `notes.txt`.
   - LLM thực hiện dịch thuật sang tiếng Tây Ban Nha.
   - Tác tử gọi tool `write_file` (của MCP server) ghi ra `spanish.txt`.
   - Tác tử gọi `complete_task()` tick hoàn thành các step trên SQLite board.
3. Output: File `spanish.txt` được tạo ra trong workspace, tất cả nhiệm vụ trên board chuyển thành `done`.
4. Control flow / data flow: Điều khiển thông qua block ngữ cảnh bất đồng bộ `async with` giúp quản lý tự động việc đóng/mở tài nguyên kết nối MCP.
5. Decision points: LLM đưa ra quyết định gọi công cụ đọc file dựa trên nội dung goal hiện tại thu thập được từ board database.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Context Management for MCP Toolsets (async with)
  - Purpose - mục đích: Đảm bảo tiến trình con của máy chủ MCP được đóng dọn dẹp sạch sẽ ngay khi tác tử hoàn thành vòng chạy hoặc gặp exception (lỗi ngoại lệ).
  - When to use - dùng khi nào: Bắt buộc khi sử dụng `toolsets` chứa MCP server kết nối qua stdio trong Pydantic AI.
  - Trade-off - đánh đổi: Phải bọc cuộc gọi `run()` bên trong block `async with agent:`.
  - Common mistake - lỗi dễ gặp: Quên sử dụng block `async with` khiến tiến trình con của MCP server bị mồ côi (zombie process) chạy ngầm gây tốn tài nguyên hệ thống sau khi agent kết thúc.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [pydantic_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/pydantic_worker.py)
- Purpose - mục đích: Thiết lập và thực thi Pydantic AI Agent giải quyết to-do board.
- Key logic - logic chính: Sử dụng `MCPToolset` kết hợp với `StdioTransport` và truyền các hàm Python thuần (không dùng decorator) làm công cụ.
- Important lines / functions:
  - `MODEL = f"openai-chat:{os.environ.get('WORKER_MODEL', 'gpt-5.4-mini')}"` (L38): Chỉ định provider tương thích OpenAI Completions.
  - Tool wrappers definition (L46-59): Các hàm `show_todos`, `plan_steps`, `complete_task` chỉ là hàm Python thông thường.
  - `filesystem = MCPToolset(StdioTransport(command="npx", args=["-y", "@modelcontextprotocol/server-filesystem", str(WORK_DIR)], cwd=str(WORK_DIR), log_file=Path(os.devnull)), init_timeout=60)` (L68-76): Khởi chạy MCP filesystem server, tắt log ghi bằng cách trỏ `log_file` vào `os.devnull`.
  - `worker = Agent(MODEL, instructions=INSTRUCTIONS, tools=[show_todos, plan_steps, complete_task], toolsets=[filesystem])` (L101-106): Khởi tạo tác tử cắm các tools và toolsets trực tiếp.
  - `async with worker: result = await worker.run(message)` (L107-108): Bọc tác tử trong block context manager và kích hoạt loop thực thi.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Pydantic AI Agent
  - Pros: Khả năng bảo vệ kiểu dữ liệu (type safety) tốt nhất, tích hợp hoàn hảo với LogFire, hỗ trợ structured outputs mạnh mẽ và an toàn nhất.
  - Cons: Không tích hợp sẵn các công cụ điều phối orchestration phức tạp (phải tự thiết kế luồng multi-agent), phiên bản v2 đang beta có thể gây drift code trong tương lai.
  - When to choose: Lựa chọn hàng đầu cho các hệ thống yêu cầu độ tin cậy cao về kiểu dữ liệu đầu ra và cần giám sát chặt chẽ luồng suy nghĩ của tác tử thông qua LogFire.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Treo tiến trình con của MCP filesystem server sau khi ứng dụng Python tắt.
  - Root cause: Không khởi chạy tác tử bên trong block ngữ cảnh `async with worker:` khi dùng `MCPToolset`.
  - Symptom: Xuất hiện nhiều tiến trình `node.exe` hoặc `npx` chạy ngầm chiếm dụng bộ nhớ trên Task Manager.
  - Fix / prevention: Luôn bọc cuộc gọi `run()` của agent trong block `async with worker:` để framework tự dọn dẹp kết nối stdio khi thoát.

## 11. Knowledge Extension - Kiến thức mở rộng
Pydantic AI giới thiệu cơ chế Dependency Injection (tiêm phụ thuộc) thông qua lớp `RunContext`. Cơ chế này cho phép truyền các đối tượng động (như kết nối cơ sở dữ liệu hoạt động, HTTP client) vào trong các tool của tác tử một cách an toàn và sạch sẽ mà không cần dùng biến toàn cục.

## 12. Study Pack - Gói ôn tập
### Must remember
- Pydantic AI cung cấp khả năng xác thực kiểu dữ liệu đầu ra (structured outputs) cực mạnh nhờ mô hình Pydantic.
- Cú pháp system prompt trong Pydantic AI sử dụng tham số `instructions` (số nhiều).
- Phải dùng block `async with` để quản lý vòng đời (lifecycle) của MCP toolsets một cách an toàn.
- Cấu hình model của Pydantic AI sử dụng định dạng chuỗi: `provider:model_name` (ví dụ: `openai-chat:gpt-5.4-mini`).

### Self-check questions
1. Tại sao nói Pydantic AI mang lại độ tin cậy cao hơn cho các ứng dụng agentic trong sản xuất?
2. Hãy nêu cách cấu hình MCP filesystem server trong Pydantic AI và cách tắt log ghi của nó?
3. Điểm giống nhau về cú pháp tham số system prompt giữa Pydantic AI và OpenAI Agents SDK là gì?

### Flashcards
- Q: Lớp dùng để định nghĩa máy chủ MCP trong Pydantic AI tên là gì?
  A: `MCPToolset`.
- Q: Giải pháp observability (khả năng quan sát) được phát triển cùng nhà với Pydantic AI tên là gì?
  A: `LogFire`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu thông tin hay tài nguyên cấu hình.

---

# 108. Day 2 - Run a Pydantic AI Agent in Python and Wrap Up Strands

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([pydantic_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/pydantic_worker.py), [strands_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/strands_worker.py))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Việc chạy thực tế hai module thông qua CLI `uv run` khớp hoàn toàn với mô tả trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Đóng gói và khởi chạy thành công cả hai tác tử Strands và Pydantic AI dưới dạng các Python module độc lập thông qua công cụ quản lý gói `uv run`.
- Nhấn mạnh thông điệp cốt lõi của Week 5: Bản chất các framework (ADK, OpenAI SDK, LangGraph, Strands, Pydantic AI) đều giống nhau ở triết lý LLM + Loop + Tools = Goal. Sự khác biệt chỉ nằm ở cú pháp lập trình và cách xử lý công cụ.
- Đánh giá trade-offs tổng quan của Day 2:
  - AWS Strands: Siêu nhẹ, hoán đổi mô hình cực kỳ gọn gàng.
  - Pydantic AI: Type safety an toàn nhất, tích hợp LogFire mạnh mẽ và cung cấp cơ chế tiêm phụ thuộc linh hoạt.
- Chuẩn bị bối cảnh cho Day 3 với Microsoft Agent Framework (MAF) và Agno.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách thức đóng gói mã nguồn của tác tử từ file notebook sang module Python chạy độc lập.
  - Nắm được các điểm chung cốt lõi giữa 5 frameworks đã được giới thiệu.
- Practical goals - mục tiêu thực hành:
  - Thực thi thành công tác tử từ dòng lệnh terminal bằng `uv run strands_worker.py` và `uv run pydantic_worker.py`.
- What learner should be able to explain - người học cần giải thích được:
  - Lý do tại sao việc hiểu rõ triết lý cốt lõi của tác tử AI quan trọng hơn việc chạy theo cú pháp của từng framework cụ thể.

## 4. Previous Context - Liên hệ với bài trước
Bài học này khép lại Day 2, hoàn thiện việc so sánh và chạy thử hai tác tử Strands và Pydantic AI độc lập để chuẩn bị tích hợp chúng vào hệ thống multi-agent ở Day 5.

## 5. Core Theory - Lý thuyết cốt lõi
Không có khái niệm lý thuyết mới được giới thiệu trong bài học này, tập trung vào so sánh, tổng hợp và đóng gói mã nguồn.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình chạy tác tử từ CLI terminal:
1. Input: Lệnh dòng lệnh `uv run pydantic_worker.py`.
2. Processing steps:
   - Python khởi chạy module, tự động seed goal vào SQLite board.
   - Khởi động tác tử bất đồng bộ kết nối với MCP filesystem server.
   - Tác tử tự hoàn thành công việc và hiển thị kết quả dịch thuật trực tiếp ra stdout của terminal.
3. Output: Toàn bộ checklist trên board SQLite được cập nhật trạng thái thành `done`, nội dung dịch ghi nhận vào `spanish.txt`.
4. Control flow / data flow: Luồng I/O chạy trực tiếp trên luồng tiêu chuẩn của console terminal.
5. Decision points: Trình thực thi Python thoát tiến trình với mã trạng thái 0 sau khi agent đóng loop thành công.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Module packaging from Notebooks
  - Purpose - mục đích: Chuyển đổi mã nguồn thử nghiệm từ Jupyter Notebook sang tệp Python chạy sản xuất độc lập.
  - When to use - dùng khi nào: Khi hoàn thành giai đoạn thử nghiệm (experimentation) trong notebook và cần đóng gói tác tử để chạy tự động hoặc nhúng vào hệ thống lớn hơn.
  - Trade-off - đánh đổi: Mất đi tính tương tác trực quan của các cell notebook.

## 8. Code Walkthrough - Phân tích code nếu có
Mã nguồn đã được phân tích chi tiết trong các bài học 106 và 107. Bài học này chỉ thực thi trực tiếp các tệp tin [strands_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/strands_worker.py) và [pydantic_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/2_strands_pydantic/pydantic_worker.py) trên terminal.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: CLI Module Execution via uv run
  - Pros: Thực thi nhanh, sạch sẽ, tự động quản lý dependencies và môi trường ảo cục bộ cực tốt.
  - Cons: Không có giao diện GUI để theo dõi trực quan như ADK Web.
  - When to choose: Lựa chọn chuẩn cho các tiến trình chạy ngầm, cron jobs hoặc chạy tích hợp CI/CD.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Chạy module CLI báo lỗi thiếu biến môi trường hoặc thiếu tệp tin.
  - Root cause: Chạy lệnh `uv run` ở sai thư mục làm việc (working directory) dẫn đến việc resolve đường dẫn tương đối bị sai lệch.
  - Symptom: Crash chương trình do lỗi `FileNotFoundError` khi cố gắng tìm file `notes.txt`.
  - Fix / prevention: Luôn đảm bảo cd đúng vào thư mục `G:\AIAgent_t7_2026\agents\5_agent_frameworks\2_strands_pydantic` trước khi thực thi lệnh chạy worker.

## 11. Knowledge Extension - Kiến thức mở rộng
Công cụ `uv` do Astro phát triển chạy bằng ngôn ngữ Rust, giúp tăng tốc độ đồng bộ hóa và quản lý gói Python nhanh hơn gấp 10-100 lần so với `pip` và `virtualenv` truyền thống. Đây là tiêu chuẩn hiện tại của cộng đồng Python cho các dự án AI hiện đại.

## 12. Study Pack - Gói ôn tập
### Must remember
- Bản chất các framework đều phục vụ cho mô hình LLM + Loop + Tools = Goal.
- `uv run` là phương thức chuẩn để chạy các tệp Python độc lập trong workspace này.
- Strands và Pydantic AI đều đã được đóng gói thành công thành các worker chạy CLI phục vụ cho việc điều phối đa tác tử ở Day 5.

### Self-check questions
1. Tại sao nên đóng gói tác tử từ file notebook thành tệp Python chạy độc lập?
2. Điểm chung lớn nhất của cả 5 framework học viên đã được tiếp cận là gì?

### Flashcards
- Q: Lệnh dùng để chạy strands worker trong terminal là gì?
  A: `uv run strands_worker.py`.
- Q: Lệnh dùng để chạy pydantic worker trong terminal là gì?
  A: `uv run pydantic_worker.py`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên hay ngữ cảnh cấu hình.
