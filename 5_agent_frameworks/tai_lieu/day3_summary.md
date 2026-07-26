# 109. Day 3 - Intro to the Microsoft Agent Framework, AutoGen and Semantic Kernel

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: không có code trực tiếp cho lesson này (code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này)
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các nguồn tài liệu thống nhất cao về bối cảnh lịch sử phát triển và mục tiêu của Microsoft Agent Framework.

## 2. Executive Summary - Tóm tắt cốt lõi
- Khảo sát lịch sử phát triển phức tạp của các framework tác tử của Microsoft.
- Microsoft khởi đầu bằng việc hợp tác phát triển AutoGen với cộng đồng mã nguồn mở.
- Sự chia rẽ trong cộng đồng dẫn đến việc một nhóm phát triển tách ra để xây dựng AutoGen 2 (sau đổi tên thành AG2, thực chất kế thừa cấu trúc bản v1 gốc), trong khi Microsoft viết lại AutoGen thành một phiên bản hoàn toàn khác.
- Cuối cùng, Microsoft quyết định sunsetting (ngừng phát triển) AutoGen và Semantic Kernel (framework cấp thấp tương đương LangChain) để tập trung nguồn lực vào **Microsoft Agent Framework (MAF)**.
- MAF hiện là SDK tác tử mã nguồn mở chính thức của Microsoft, hỗ trợ mạnh mẽ cả Python và .NET.
- MAF tích hợp sẵn cơ chế đồ thị bền vững (durable graph engine) hỗ trợ checkpointing (lưu điểm kiểm tra) và human-in-the-loop (con người tham gia kiểm soát) tương tự như LangGraph.
- Lưu ý về sự không ổn định ban đầu: Các đợt đổi tên lớn vào năm 2026 khiến nhiều đoạn mã nguồn cũ trong cộng đồng không còn tương thích.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ sự tiến hóa từ AutoGen và Semantic Kernel lên Microsoft Agent Framework.
  - Nắm được triết lý thiết kế và các tính năng cốt lõi của MAF.
- Practical goals - mục tiêu thực hành:
  - Nhận diện các lớp trừu tượng mới của MAF so với AutoGen cũ.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt và mối quan hệ giữa AG2 (AutoGen 2) và Microsoft Agent Framework.
  - Ưu thế của MAF khi hỗ trợ cả .NET và Python cho môi trường doanh nghiệp.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp các bài học về Google ADK (Day 1) và Strands/Pydantic AI (Day 2), bài học này khảo sát giải pháp tác tử chính thức từ một ông lớn công nghệ khác là Microsoft.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Microsoft Agent Framework (MAF)
  - Meaning - nghĩa: Khung phát triển tác tử chính thức của Microsoft.
  - Why it matters - vì sao quan trọng: Là điểm hội tụ công nghệ của AutoGen và Semantic Kernel, thiết kế cho các ứng dụng tác tử doanh nghiệp quy mô lớn.
  - Relationship - liên hệ với khái niệm khác: Tương đương với LangGraph hoặc Google ADK nhưng tích hợp chặt chẽ với hệ sinh thái của Microsoft.
- Term - thuật ngữ: Semantic Kernel
  - Meaning - nghĩa: Nhân ngữ nghĩa.
  - Why it matters - vì sao quan trọng: SDK cấp thấp giúp kết nối mô hình ngôn ngữ với các ngôn ngữ lập trình truyền thống (C#, Python, Java).
  - Relationship - liên hệ với khái niệm khác: Đã được Microsoft tích hợp một phần kỷ luật thiết kế vào MAF.
- Term - thuật ngữ: Durable Workflows
  - Meaning - nghĩa: Quy trình công việc bền vững.
  - Why it matters - vì sao quan trọng: Cho phép lưu lại trạng thái thực thi (state checkpointing) của tác tử để khôi phục khi gặp sự cố hoặc chờ sự phê duyệt của con người.
  - Relationship - liên hệ với khái niệm khác: Tương đương với tính năng persistence (lưu trạng thái) trong LangGraph.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình hội tụ công nghệ của Microsoft:
1. Input: AutoGen (mô hình điều phối đa tác tử) + Semantic Kernel (lớp kết nối mô hình cấp thấp).
2. Processing steps:
   - Microsoft nhận diện sự phân mảnh và phức tạp khi duy trì hai sản phẩm song song.
   - Ngừng phát triển các tính năng mới trên AutoGen cũ.
   - Thiết kế một SDK thống nhất tích hợp cả tính năng điều phối đồ thị của AutoGen và tính kỷ luật kiểu dữ liệu của Semantic Kernel.
   - Phát hành Microsoft Agent Framework làm SDK chính thức.
3. Output: Một framework duy nhất hỗ trợ cả Python và .NET, đáp ứng các tiêu chuẩn doanh nghiệp.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: State checkpointing in workflows
  - Purpose - mục đích: Lưu trạng thái của cuộc hội thoại hoặc tiến trình chạy vào một bộ lưu trữ bền vững tại mỗi bước chuyển đổi đồ thị.
  - When to use - dùng khi nào: Khi chạy các tác vụ dài (long-running tasks) hoặc quy trình cần có sự chấp thuận của con người (human approval) trước khi đi tiếp.
  - Trade-off - đánh đổi: Tăng thêm độ trễ hệ thống do phải thực hiện thao tác ghi đĩa/database tại mỗi bước.

## 8. Code Walkthrough - Phân tích code nếu có
Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Microsoft Agent Framework (MAF)
  - Pros: Hỗ trợ C#/.NET tuyệt vời, có cơ chế đồ thị mạnh mẽ hỗ trợ human-in-the-loop, tích hợp sẵn OpenTelemetry.
  - Cons: Thư viện còn rất mới, chịu nhiều đợt đổi tên lớn làm trôi tài liệu hướng dẫn trong cộng đồng.
  - When to choose: Lựa chọn bắt buộc cho các dự án phát triển trên hạ tầng .NET của doanh nghiệp hoặc các ứng dụng yêu cầu quy trình duyệt thủ công chặt chẽ.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi biên dịch hoặc import thất bại khi sao chép code mẫu từ các blog cũ.
  - Root cause: Các đợt đổi tên lớn vào năm 2026 của Microsoft Agent Framework làm thay đổi hoàn toàn các import paths.
  - Symptom: Python ném lỗi `ModuleNotFoundError` khi import các class của AutoGen cũ.
  - Fix / prevention: Luôn tham chiếu đến tài liệu chính thức mới nhất của MAF và sử dụng các class name thế hệ mới (`agent_framework`).

## 11. Knowledge Extension - Kiến thức mở rộng
Microsoft Agent Framework được thiết kế để tích hợp tự nhiên với Azure OpenAI Service và Azure AI Foundry, giúp lập trình viên doanh nghiệp triển khai tác tử lên đám mây Azure một cách an toàn và tuân thủ các chính sách bảo mật nội bộ.

## 12. Study Pack - Gói ôn tập
### Must remember
- MAF là viết tắt của Microsoft Agent Framework, sự hợp nhất của AutoGen và Semantic Kernel.
- MAF hỗ trợ song song hai phiên bản Python và .NET (C#).
- Autogen cũ đang bị Microsoft sunsetting (ngừng phát triển thêm).
- AG2 (AutoGen 2) là một nhánh tách biệt do cộng đồng phát triển, không thuộc quản lý của Microsoft.

### Self-check questions
1. Trình bày bối cảnh ra đời của Microsoft Agent Framework?
2. Sự khác biệt giữa AG2 và Microsoft Agent Framework là gì?
3. Tại sao MAF lại được ưa chuộng trong môi trường doanh nghiệp sử dụng .NET?

### Flashcards
- Q: Framework tiền thân nào của Microsoft tập trung vào mô hình đa tác tử?
  A: AutoGen.
- Q: MAF hỗ trợ những ngôn ngữ lập trình nào?
  A: Python và .NET (C#).

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình.

---

# 110. Day 3 - Build an AI Agent with the Microsoft Agent Framework Lab

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([maf_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/3_maf_agno/maf_worker.py), [maf_lab.ipynb](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/3_maf_agno/maf_lab.ipynb))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Mã nguồn trong file `maf_worker.py` khớp hoàn toàn với kịch bản tích hợp MCP StdTool và chạy loop bất đồng bộ được mô tả.

## 2. Executive Summary - Tóm tắt cốt lõi
- Thiết lập kết nối mô hình OpenAI trong MAF thông qua lớp `OpenAIChatClient`, mặc định sử dụng `gpt-5.4-mini`.
- Khởi tạo tác tử bằng lớp `Agent` của MAF. Tương tự như OpenAI SDK, MAF sử dụng tham số system prompt là `instructions` (số nhiều).
- Khởi chạy tác tử đơn giản bằng cách gọi phương thức `await agent.run(message)`.
- Sử dụng các hàm Python thuần để bọc SQLite whiteboard tools mà không cần sử dụng bất kỳ decorator nào.
- Kết nối MCP filesystem server thông qua lớp `MCPStdioTool` của MAF.
- Sử dụng block ngữ cảnh bất đồng bộ `async with` để quản lý vòng đời khởi chạy và tắt máy chủ MCP filesystem an toàn.
- Chạy thử nghiệm thành công vòng lặp tác tử dịch thuật notes.txt sang tiếng Tây Ban Nha.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách khởi tạo `OpenAIChatClient` và `Agent` trong MAF.
  - Hiểu cơ chế hoạt động của `MCPStdioTool` và sự cần thiết của context manager.
- Practical goals - mục tiêu thực hành:
  - Viết và chạy thành công một MAF Agent kết nối SQLite board và MCP filesystem server.
  - Đóng gói tác tử thành một module Python chạy độc lập `maf_worker.py`.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao cú pháp khai báo tool của MAF không cần decorator.
  - Cách thiết lập an toàn cho việc dọn dẹp tiến trình con của MCP server trong MAF.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Bài 109, bài học này đưa lý thuyết của Microsoft Agent Framework vào thực hành qua quy trình 5 bước để xây dựng và chạy tác tử trên SQLite whiteboard.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: OpenAIChatClient
  - Meaning - nghĩa: Trình khách hội thoại OpenAI trong MAF.
  - Why it matters - vì sao quan trọng: Là lớp trừu tượng dùng để cấu hình kết nối API tới OpenAI hoặc các endpoint tương thích.
  - Relationship - liên hệ với khái niệm khác: Được truyền vào tham số `client` khi khởi tạo `Agent`.
- Term - thuật ngữ: MCPStdioTool
  - Meaning - nghĩa: Công cụ MCP stdio của MAF.
  - Why it matters - vì sao quan trọng: Class chuyên dụng của MAF dùng để quản lý việc kết nối và gọi các công cụ từ một MCP server chạy qua stdio.
  - Relationship - liên hệ với khái niệm khác: Tương đương với `MCPClient` trong Strands và `McpToolset` trong ADK.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình chạy tác tử dịch thuật trong MAF:
1. Input: Thông điệp kích hoạt từ console: "Please work the pending goal on the board."
2. Processing steps:
   - Khởi động tiến trình con của MCP filesystem server bằng cách mở block `async with filesystem:`.
   - Khởi tạo `Agent` tích hợp `client`, `instructions` và danh sách `tools=[show_todos, plan_steps, complete_task, filesystem]`.
   - Thực thi loop bằng `await worker.run(message)`.
   - Tác tử gọi `show_todos()` để lấy goal hiện tại trên SQLite board.
   - Tác tử gọi `plan_steps()` để vạch checklist steps trên board.
   - Tác tử gọi tool đọc file của MCP filesystem server để lấy nội dung `notes.txt`.
   - LLM thực hiện dịch sang tiếng Tây Ban Nha.
   - Tác tử gọi tool ghi file của MCP server để xuất ra `spanish.txt`.
   - Tác tử gọi `complete_task()` hoàn thành checklist và goal lớn.
3. Output: File `spanish.txt` chứa bản dịch chính xác, SQLite board ghi nhận tất cả task là `done`.
4. Control flow / data flow: Luồng chạy bất đồng bộ được quản lý trong phạm vi block `async with` của `MCPStdioTool`.
5. Decision points: LLM tự động quyết định gọi tool ghi file sau khi nhận thấy bản dịch đã hoàn tất và sẵn sàng lưu trữ.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: MAF Stdio Tool Context Manager (async with)
  - Purpose - mục đích: Quản lý vòng đời khởi động và chấm dứt tiến trình máy chủ MCP stdio một cách an toàn.
  - When to use - dùng khi nào: Khai báo và sử dụng `MCPStdioTool` trong MAF.
  - Trade-off - đánh đổi: Bắt buộc cấu trúc code phải lồng trong khối lệnh `async with`.
  - Common mistake - lỗi dễ gặp: Khởi tạo agent trước hoặc ngoài block `async with filesystem` dẫn đến việc agent cố gọi tool khi server chưa được kết nối hoặc đã bị đóng.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [maf_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/3_maf_agno/maf_worker.py)
- Purpose - mục đích: Thiết lập và thực thi MAF Agent hoàn thành mục tiêu dịch thuật.
- Key logic - logic chính: Sử dụng `OpenAIChatClient` kết nối gpt-5.4-mini, bọc MCP qua `MCPStdioTool` và chạy async run.
- Important lines / functions:
  - `client = OpenAIChatClient(model=MODEL)` (L47): Khởi tạo chat client của Microsoft Agent Framework.
  - `filesystem = MCPStdioTool(name="filesystem", command="npx", args=["-y", "@modelcontextprotocol/server-filesystem", str(WORK_DIR)], cwd=str(WORK_DIR))` (L95-100): Định nghĩa công cụ MCP filesystem, giới hạn phạm vi làm việc trong thư mục `WORK_DIR`.
  - `async with filesystem:` (L101): Mở block context manager quản lý kết nối stdio của MCP server.
  - `worker = Agent(client=client, instructions=INSTRUCTIONS, tools=[..., filesystem])` (L102-106): Khởi tạo tác tử MAF cắm các công cụ.
  - `await worker.run(message)` (L107): Khởi chạy vòng lặp tác tử tự chủ.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: MCPStdioTool (MAF style)
  - Pros: Tích hợp rất sạch sẽ, tự động quản lý đóng/mở tiến trình con qua context manager.
  - Cons: Đòi hỏi cấu trúc code lồng trong `async with` khiến việc thiết kế các hàm khởi tạo động trở nên phức tạp hơn một chút.
  - When to choose: Lựa chọn mặc định khi tích hợp MCP server chạy stdio với Microsoft Agent Framework.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Treo kernel Jupyter Notebook trên Windows khi chạy thử nghiệm MCP.
  - Root cause: Trong môi trường Jupyter Notebook trên Windows, tiến trình con stdio của MCP server gặp lỗi chuyển hướng stderr.
  - Symptom: Notebook chạy mãi không phản hồi và bị treo cứng (hang).
  - Fix / prevention: Trong file script thực tế `maf_worker.py` chạy bằng terminal, lỗi này không xảy ra. Đối với notebook, cần subclass (kế thừa) hoặc bọc lại `MCPStdioTool` để chuyển hướng stderr sang `os.devnull` (như ghi chú janky hack trong transcript).

## 11. Knowledge Extension - Kiến thức mở rộng
Lớp `Agent` của MAF được thiết kế theo mô hình hướng sự kiện (event-driven). Nhà phát triển có thể đăng ký các hàm callback lắng nghe các sự kiện như `on_tool_call` hoặc `on_message` để xây dựng giao diện người dùng theo dõi trạng thái chạy của tác tử.

## 12. Study Pack - Gói ôn tập
### Must remember
- Tham số system prompt trong MAF Agent là `instructions` (số nhiều).
- Định nghĩa tool trong MAF là các hàm Python thuần có kiểu dữ liệu, không cần decorator.
- Phải khởi chạy `MCPStdioTool` trong block ngữ cảnh `async with`.
- Chạy tác tử bằng phương thức `await agent.run()`.

### Self-check questions
1. Trình bày cách khởi tạo và truyền công cụ MCP vào MAF Agent?
2. Tại sao MAF lại sử dụng tham số `instructions` thay vì `instruction`?
3. Cách phòng tránh lỗi treo tiến trình MCP server trên Windows khi chạy MAF?

### Flashcards
- Q: Class dùng để cấu hình chat client OpenAI trong MAF tên là gì?
  A: `OpenAIChatClient`.
- Q: Phương thức để thực thi vòng lặp tác tử trong MAF là gì?
  A: `run()`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình.

---

# 111. Day 3 - Intro to Agno - The Fast, Lightweight AI Agent Framework

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: không có code trực tiếp cho lesson này
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các thông tin giới thiệu về Agno và AgentOS khớp hoàn toàn giữa slide và transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu Agno, khung phát triển tác tử Python mã nguồn mở cực kỳ nhanh và gọn nhẹ, tiền thân là dự án **Phidata**.
- Điểm nổi bật nhất của Agno là hiệu năng khởi tạo siêu tốc (blazing startup): Chỉ mất khoảng 3 micro giây để tạo mới một đối tượng tác tử (`Agent` object) và chỉ chiếm khoảng 6.6 KiB bộ nhớ.
- Triết lý thiết kế: Tác tử trong Agno chỉ đơn thuần là một data object (đối tượng chứa dữ liệu) gọn nhẹ, giảm thiểu tối đa overheads (chi phí vận hành hệ thống).
- Agno đi kèm với sản phẩm đồng hành có trả phí là **AgentOS**, cung cấp runtime chuyên dụng để triển khai, vận hành và mở rộng quy mô (scale) tác tử lên các môi trường FastAPI sản xuất chỉ với vài dòng code.
- Hỗ trợ đổi mô hình linh hoạt thông qua `OpenAIChat` và tích hợp MCP/A2A tự nhiên.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu triết lý thiết kế tác tử dưới dạng data object gọn nhẹ của Agno.
  - Hiểu vai trò của runtime AgentOS trong việc triển khai tác tử thực tế.
- Practical goals - mục tiêu thực hành:
  - Nhận diện các ưu thế cạnh tranh về mặt tốc độ và dung lượng bộ nhớ của Agno.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao Agno lại đổi tên từ Phidata và chiến lược thương mại hóa thông qua AgentOS.
  - Lợi ích của việc khởi tạo tác tử nhanh đối với các hệ thống multi-agent quy mô lớn.

## 4. Previous Context - Liên hệ với bài trước
Bài học này là bài giới thiệu lý thuyết về Agno, khép lại chuỗi các framework tác tử viết bằng Python trong khóa học trước khi chuyển sang TypeScript và dự án thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Agno
  - Meaning - nghĩa: Khung phát triển tác tử nhanh và nhẹ (trước đây là Phidata).
  - Why it matters - vì sao quan trọng: Cực kỳ phù hợp cho các hệ thống yêu cầu spawn (khởi tạo) hàng ngàn tác tử liên tục nhờ chi phí bộ nhớ và thời gian khởi tạo siêu nhỏ.
  - Relationship - liên hệ với khái niệm khác: Cung cấp thư viện mã nguồn mở miễn phí, kết hợp với AgentOS làm nền tảng triển khai sản xuất.
- Term - thuật ngữ: AgentOS
  - Meaning - nghĩa: Hệ điều hành / nền tảng triển khai tác tử.
  - Why it matters - vì sao quan trọng: Giúp đóng gói tác tử Agno thành các API runtime chạy FastAPI ổn định, có khả năng scale tự động trên production.
  - Relationship - liên hệ với khái niệm khác: Là giải pháp monetization (kiếm tiền) thương mại của đội ngũ phát triển Agno.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình triển khai tác tử từ phát triển đến sản xuất của Agno:
1. Input: Agent viết bằng mã nguồn mở Agno trên máy cục bộ.
2. Processing steps:
   - Viết code khai báo tác tử tinh giản dạng data object.
   - Thử nghiệm cục bộ chạy vòng lặp tác tử.
   - Sử dụng AgentOS CLI để đóng gói tác tử thành một dịch vụ web FastAPI.
   - Triển khai dịch vụ lên hạ tầng AgentOS để tự động quản lý tải và mở rộng quy mô.
3. Output: Hệ thống tác tử hoạt động ổn định ở quy mô sản xuất với thời gian phản hồi cực thấp.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Lightweight Agent Instantiation
  - Purpose - mục đích: Giữ cho cấu trúc lớp `Agent` thuần túy là lưu trữ dữ liệu bối cảnh và cấu hình, không tải trước các thư viện hay kết nối nặng nề khi khởi tạo.
  - When to use - dùng khi nào: Khi thiết kế hệ thống multi-agent động (dynamic multi-agent systems), nơi các tác tử được tạo ra và tiêu hủy liên tục theo nhu cầu người dùng.

## 8. Code Walkthrough - Phân tích code nếu có
Buổi học giới thiệu lý thuyết tổng quan, không có code trực tiếp liên quan.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Agno Agent Framework
  - Pros: Khởi động siêu tốc (3 microseconds), tiêu tốn cực ít RAM (6.6 KiB), cú pháp gọn gàng nhất trong nhóm Python frameworks, có sẵn AgentOS để deploy sản xuất.
  - Cons: Gặp feedback tiêu cực do churn rename từ Phidata sang Agno, có xu hướng hướng người dùng mua dịch vụ AgentOS trả phí.
  - When to choose: Lựa chọn tối ưu cho các hệ thống multi-agent phức tạp đòi hỏi tạo mới hàng loạt tác tử đồng thời trên máy chủ có tài nguyên giới hạn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Không chạy được code mẫu cũ tìm thấy trên mạng.
  - Root cause: Quá trình tái cấu trúc đổi tên từ Phidata sang Agno V2 làm thay đổi các import paths.
  - Symptom: Lỗi import module fail khi chạy code mẫu cũ.
  - Fix / prevention: Đổi toàn bộ các lệnh import từ `phidata` sang `agno` và tham khảo tài liệu migration guide (hướng dẫn chuyển đổi) trên trang chủ Agno.

## 11. Knowledge Extension - Kiến thức mở rộng
Mức độ tiêu thụ bộ nhớ của Agno được tối ưu hóa bằng cách trì hoãn (lazy load) việc kết nối các model client và chỉ thực hiện kết nối thực tế khi phương thức `run()` hoặc `arun()` được gọi. Điều này giúp giữ cho agent object ban đầu cực kỳ nhẹ.

## 12. Study Pack - Gói ôn tập
### Must remember
- Agno là tên mới của framework Phidata nổi tiếng.
- Thời gian tạo một agent object chỉ mất khoảng 3 micro giây, bộ nhớ tiêu tốn khoảng 6.6 KiB.
- AgentOS là sản phẩm đồng hành hỗ trợ deploy tác tử lên FastAPI runtime sản xuất.
- Agno là tác tử dạng data object tối giản.

### Self-check questions
1. Tại sao Agno lại đạt được tốc độ khởi tạo nhanh vượt trội so với các framework khác?
2. Mối quan hệ giữa Agno và AgentOS là gì?
3. Tên cũ của Agno là gì và nó đã trải qua những biến động nào?

### Flashcards
- Q: Tên cũ của framework Agno là gì?
  A: Phidata.
- Q: Bộ nhớ tiêu hao cho một agent object của Agno là khoảng bao nhiêu?
  A: Khoảng 6.6 KiB.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình.

---

# 113. Day 3 - Build an AI Agent with Agno - Tools, MCP and the Agent Loop

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([agno_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/3_maf_agno/agno_worker.py), [agno_lab.ipynb](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/3_maf_agno/agno_lab.ipynb))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Code trong tệp `agno_worker.py` thể hiện chính xác việc sửa lỗi stdio client và chạy loop qua `arun` bất đồng bộ của Agno.

## 2. Executive Summary - Tóm tắt cốt lõi
- Sử dụng mô hình OpenAI trong Agno bằng cách khai báo lớp `OpenAIChat` với tham số `id`.
- Sử dụng lớp `OpenAILike` cho các endpoint tương thích OpenAI bên ngoài (như OpenRouter hoặc Ollama).
- Khởi tạo tác tử bằng `Agent`. Tương tự như MAF và OpenAI SDK, Agno sử dụng tham số system prompt là `instructions` (số nhiều).
- Gọi chạy tác tử bất đồng bộ thông qua phương thức `arun` (asynchronous run).
- Định nghĩa công cụ bằng hàm Python thuần không sử dụng decorator.
- Kết nối máy chủ MCP filesystem server thông qua lớp `MCPTools` của Agno.
- Triển khai kỹ thuật monkey patch (sửa mã động) đối với thư viện `agno.tools.mcp.mcp` để chuyển hướng stderr của MCP server sang `subprocess.DEVNULL`, giải quyết lỗi treo tiến trình trên Windows Jupyter Notebook.
- Chạy thành công loop tác tử và đóng gói thành module Python `agno_worker.py` chạy qua CLI.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách khởi tạo model (`OpenAIChat`, `OpenAILike`) và cắm công cụ trong Agno.
  - Hiểu cơ chế quản lý tài nguyên MCP bất đồng bộ của Agno.
- Practical goals - mục tiêu thực hành:
  - Áp dụng thành công monkey patch khắc phục lỗi stderr trên Windows Jupyter.
  - Khởi chạy và kiểm tra kết quả dịch thuật của Agno Agent qua terminal.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao Agno không yêu cầu decorator khi định nghĩa tool.
  - Cách hoán đổi mô hình của Agno sang các endpoint bên thứ ba sử dụng `OpenAILike`.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp lý thuyết Bài 111, bài học này thực hành quy trình 5 bước xây dựng tác tử với Agno, khép lại toàn bộ các lab thực hành tác tử viết bằng Python trong Week 5.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: OpenAIChat (in Agno)
  - Meaning - nghĩa: Đối tượng mô hình hội thoại OpenAI của Agno.
  - Why it matters - vì sao quan trọng: Trực tiếp bọc thư viện OpenAI để gửi nhận request hội thoại.
  - Relationship - liên hệ với khái niệm khác: Được truyền vào tham số `model` của `Agent`.
- Term - thuật ngữ: OpenAILike (in Agno)
  - Meaning - nghĩa: Đối tượng mô hình tương thích OpenAI.
  - Why it matters - vì sao quan trọng: Cho phép cắm các API bên thứ ba (như OpenRouter, Ollama) dễ dàng bằng cách cấu hình thêm `base_url` và `api_key`.
- Term - thuật ngữ: MCPTools (in Agno)
  - Meaning - nghĩa: Đối tượng tích hợp công cụ MCP của Agno.
  - Why it matters - vì sao quan trọng: Lớp của Agno đóng vai trò là context manager quản lý việc đóng mở tiến trình MCP server qua stdio.
  - Relationship - liên hệ với khái niệm khác: Tương đương với `MCPStdioTool` trong MAF.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi của Agno Agent Loop:
1. Input: Tin nhắn kích hoạt: "Please work the pending goal on the board."
2. Processing steps:
   - Sửa lỗi stderr thông qua monkey patch `agno_mcp.stdio_client = functools.partial(agno_mcp.stdio_client, errlog=subprocess.DEVNULL)`.
   - Cấu hình parameters cho filesystem server qua `StdioServerParameters`.
   - Sử dụng khối lệnh `async with MCPTools(...) as filesystem:` để mở kết nối.
   - Khởi tạo `Agent` nhận model, instructions, tools Python thuần, và MCP toolset.
   - Gọi phương thức chạy bất đồng bộ `await worker.arun(input=message)`.
   - Tác tử đọc trạng thái board SQLite, vạch checklist steps.
   - Tác tử gọi tool của MCP filesystem server đọc file `notes.txt`.
   - Thực hiện dịch thuật sang tiếng Tây Ban Nha qua LLM.
   - Tác tử gọi tool của MCP filesystem server ghi kết quả vào `spanish.txt`.
   - Tác tử cập nhật trạng thái hoàn thành tất cả steps trên SQLite board.
3. Output: File `spanish.txt` chứa bản dịch chính xác, SQLite board hiển thị các task là `done`.
4. Control flow / data flow: Luồng chạy bất đồng bộ dựa trên loop quản lý tài nguyên của `MCPTools` context manager.
5. Decision points: LLM tự động đưa ra quyết định lưu file dịch dựa trên kết quả phản hồi của tác vụ dịch thuật trước đó.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Monkey Patching Stderr in Agno MCP
  - Purpose - mục đích: Ép phương thức kết nối stdio client của Agno phải chuyển hướng stderr sang `DEVNULL` mà không cần thay đổi trực tiếp mã nguồn đóng gói của thư viện Agno.
  - When to use - dùng khi nào: Khi chạy Agno Agent tích hợp MCP stdio trên môi trường Windows Jupyter Notebook.
  - Trade-off - đánh đổi: Làm thay đổi hành vi mặc định của hàm trong toàn bộ runtime Python hiện tại.
  - Common mistake - lỗi dễ gặp: Quên import đúng module chứa hàm kết nối stdio (`agno.tools.mcp.mcp`) dẫn đến monkey patch không có tác dụng.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [agno_worker.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/3_maf_agno/agno_worker.py)
- Purpose - mục đích: Thiết lập và chạy Agno Agent hoàn thành mục tiêu dịch thuật.
- Key logic - logic chính: Sử dụng monkey patch tắt stderr của MCP, khởi chạy `MCPTools` context manager và thực thi loop bất đồng bộ qua `arun`.
- Important lines / functions:
  - `agno_mcp.stdio_client = functools.partial(agno_mcp.stdio_client, errlog=subprocess.DEVNULL)` (L42): Kỹ thuật monkey patch sử dụng `functools.partial` ghi đè tham số `errlog` mặc định của stdio client trong thư viện Agno.
  - `model = OpenAIChat(id=MODEL)` (L55): Khởi tạo OpenAI model client của Agno.
  - `async with MCPTools(server_params=server, timeout_seconds=60) as filesystem:` (L108): Mở kết nối MCP filesystem server bất đồng bộ.
  - `worker = Agent(model=model, instructions=INSTRUCTIONS, tools=[..., filesystem])` (L109-113): Khởi tạo tác tử Agno cắm các tools.
  - `await worker.arun(input=message)` (L114): Chạy loop tác tử tự chủ qua phương thức `arun`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: OpenAILike model integration (Dùng OpenAILike của Agno)
  - Pros: Tách biệt rõ ràng các mô hình OpenAI chính thức và các mô hình OpenAI-compatible từ bên thứ ba (như OpenRouter), giúp code dễ đọc và bảo trì hơn.
  - Cons: Phải import thêm class mới (`OpenAILike`).
  - When to choose: Lựa chọn khuyến nghị khi muốn kết nối Agno Agent với các mô hình local (như Ollama) hoặc trung gian (như OpenRouter).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi treo kernel Jupyter Notebook trên Windows khi chạy Agno MCP tools.
  - Root cause: Agno MCP client mặc định không cho phép cấu hình `errlog` của stdio client, dẫn đến việc Windows Jupyter kernel bị kẹt khi nhận stderr khởi động của npx.
  - Symptom: Tiến trình notebook quay mãi không dừng và không tạo ra tệp tin output.
  - Fix / prevention: Thực thi kỹ thuật monkey patch hàm `stdio_client` bằng `functools.partial` để ép tham số `errlog=subprocess.DEVNULL` trước khi gọi `MCPTools` (xem chi tiết tại dòng 42 của `agno_worker.py`).

## 11. Knowledge Extension - Kiến thức mở rộng
Agno cho phép xuất kết quả trực tiếp ra định dạng markdown rất đẹp trên terminal bằng cách đặt thuộc tính `markdown=True` khi khởi tạo `Agent`. Điều này giúp tăng trải nghiệm hiển thị khi chạy debug tác tử trực tiếp từ CLI dòng lệnh.

## 12. Study Pack - Gói ôn tập
### Must remember
- Tham số system prompt của Agno Agent là `instructions` (số nhiều).
- Agno Agent sử dụng phương thức `arun` để chạy bất đồng bộ.
- Monkey patch `agno_mcp.stdio_client` là cần thiết để chạy Agno MCP mượt mà trên môi trường Windows Jupyter.
- `OpenAILike` là class chuyên dụng của Agno cho các API tương thích OpenAI.

### Self-check questions
1. Trình bày chi tiết cách thực hiện monkey patch để tắt log stderr của Agno MCP stdio client trên Windows?
2. Sự khác biệt giữa `OpenAIChat` và `OpenAILike` trong Agno là gì?
3. Phương thức khởi chạy tác tử bất đồng bộ trong Agno là gì và nó trả về kết quả qua thuộc tính nào?

### Flashcards
- Q: Phương thức chạy tác tử bất đồng bộ của Agno tên là gì?
  A: `arun()`.
- Q: Tệp thư viện nào của Agno cần được monkey patch để thay đổi tham số stderr của stdio client?
  A: `agno.tools.mcp.mcp`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình cho bài học này.
