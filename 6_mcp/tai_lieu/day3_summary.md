# Day 3 - Context Engineering & Agentic RAG with MCP

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

---

# 131. Day 3 - Context Engineering for AI Agents with MCP Servers

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 1-9)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: đã dùng (tham khảo [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day2_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide và transcript thống nhất hoàn toàn về các khái niệm cốt lõi.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu khái niệm `Context Engineering - kỹ thuật ngữ cảnh`, xu hướng mới thay thế cho `Prompt Engineering - kỹ thuật lời nhắc`. Đây là chuỗi các quyết định thiết kế nhằm đưa lượng thông tin, công cụ và tài nguyên tối ưu nhất vào ngữ cảnh đầu vào của LLM.
- Ôn tập và phân tích cấu hình thứ 4 của MCP: `Hosted MCP tools - công cụ MCP được lưu trữ (managed MCP)`. Đây là dịch vụ cho phép chạy Client và Server trực tiếp trên hạ tầng của nhà cung cấp LLM (như OpenAI) trong quá trình `inference (suy luận)`.
- Tác giả khuyến nghị nên giữ khoảng cách và hạn chế sử dụng Hosted MCP vì nó gây ra `vendor lock-in (khóa chặt nhà cung cấp)` vào hệ sinh thái của một hãng (như OpenAI), khiến hệ thống mất tính linh hoạt và không thể hoán đổi sang các mô hình khác (như Claude của Anthropic).
- Phân tích các bong bóng thành phần tạo nên Context Engineering: `instructions (lời chỉ dẫn/system prompt)`, `short-term memory (bộ nhớ ngắn hạn)`, `long-term memory (bộ nhớ dài hạn)`, `RAG (truy xuất tăng cường phát sinh)`, `tools (công cụ)` và `structured outputs (đầu ra cấu trúc)`.
- `Short-term memory - bộ nhớ ngắn hạn` thực chất là lịch sử cuộc hội thoại. Có thể tối ưu hóa bằng cách tóm tắt hoặc cắt tỉa (pruning) các tin nhắn cũ để tránh tràn cửa sổ ngữ cảnh (context window).
- `Long-term memory - bộ nhớ dài hạn` giúp Agent truy cập các nguồn cơ sở dữ liệu lớn để tra cứu thông tin nằm ngoài hội thoại hiện tại.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu bản chất của kỹ thuật ngữ cảnh (Context Engineering) và các bong bóng thành phần cấu thành.
  - Phân tích ưu/nhược điểm của Hosted MCP tools và tại sao nên tránh sử dụng trong sản xuất.
  - Hiểu cách tối ưu hóa bộ nhớ ngắn hạn và dài hạn cho Agent.
- **Practical goals - mục tiêu thực hành:**
  - Thiết kế kiến trúc ngữ cảnh đầu vào tinh gọn cho Agent để tăng tính ổn định và tiết kiệm chi phí.
- **What learner should be able to explain - người học cần giải thích được:**
  - Giải thích sự khác nhau giữa Prompt Engineering và Context Engineering.
  - Giải thích rủi ro của việc sử dụng Hosted MCP tools đối với tính di động (portability) của Agent.

## 4. Previous Context - Liên hệ với bài trước
- Nối tiếp các khái niệm về 3 cấu hình kết nối MCP ở [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day2_summary.md), bài học này bổ sung cấu hình thứ 4 (Hosted MCP) và nâng tầm tư duy thiết kế từ lập trình công cụ đơn lẻ lên quản lý toàn bộ ngữ cảnh đầu vào (Context Engineering).

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Context Engineering - kỹ thuật ngữ cảnh`
  - **Meaning - nghĩa:** Quy trình thiết kế, chọn lọc và định cấu hình các nguồn thông tin đầu vào (prompts, memories, RAG, tools) để cung cấp cho LLM ngữ cảnh tối ưu nhất giúp xử lý tác vụ chính xác.
  - **Why it matters - vì sao quan trọng:** Giúp cải thiện đáng kể hiệu năng của Agent, giảm thiểu hiện tượng ảo giác (hallucination) và tối ưu hóa chi phí token.
- **Term - thuật ngữ:** `Hosted MCP tools - công cụ MCP được lưu trữ`
  - **Meaning - nghĩa:** Mô hình chạy mà Client và Server của MCP được host và thực thi trực tiếp trên hạ tầng đám mây của nhà cung cấp mô hình (như OpenAI API).
  - **Why it matters - vì sao quan trọng:** Giúp tích hợp công cụ nhanh không cần cài đặt locally nhưng gây khóa chặt nhà cung cấp (vendor lock-in).
- **Term - thuật ngữ:** `Short-term memory - bộ nhớ ngắn hạn`
  - **Meaning - nghĩa:** Lịch sử các tin nhắn hội thoại trực tiếp đang diễn ra trong session hiện tại.
  - **Why it matters - vì sao quan trọng:** Giúp LLM duy trì tính mạch lạc của cuộc trò chuyện qua nhiều lượt tương tác.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn` do bài học này tập trung vào tư duy thiết kế kiến trúc Context Engineering.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Context window optimization - tối ưu hóa cửa sổ ngữ cảnh`
  - **Purpose - mục đích:** Ngăn chặn hiện tượng tràn bộ nhớ ngữ cảnh và giảm chi phí chạy API.
  - **When to use - dùng khi nào:** Khi Agent thực hiện các cuộc hội thoại kéo dài (nhiều lượt tương tác).
  - **Trade-off - đánh đổi:** Giúp tiết kiệm tiền và giữ Agent hoạt động ổn định, tuy nhiên việc tóm tắt hoặc cắt bớt tin nhắn cũ có thể khiến LLM quên đi các chi tiết nhỏ đã nói từ lâu.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Triển khai Local/Remote MCP Server (Tự host Client)
  - **Pros - ưu điểm:** Hoàn toàn độc lập, dễ dàng hoán đổi sang bất kỳ dòng mô hình nào (GPT, Claude, Llama), kiểm soát tối đa tài nguyên chạy.
  - **Cons - nhược điểm:** Phải tự quản lý hạ tầng chạy các tiến trình con cục bộ hoặc host server riêng.
  - **When to choose - khi nào chọn:** Lựa chọn mặc định và tốt nhất cho mọi sản phẩm Agent thương mại cần tính linh hoạt cao.
- **Option:** Sử dụng Hosted MCP Server của OpenAI
  - **Pros - ưu điểm:** Cực kỳ tiện lợi, chỉ cần gọi API của OpenAI và sử dụng, không cần quan tâm đến tiến trình con Stdio local.
  - **Cons - nhược điểm:** Khóa chặt ứng dụng vào OpenAI, không thể đổi sang dùng Claude Code hay mô hình hãng khác.
  - **When to choose - khi nào chọn:** Khi thử nghiệm nhanh ý tưởng và chắc chắn chỉ sử dụng duy nhất mô hình của OpenAI.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Agent hoạt động kém đi hoặc mất định hướng khi cuộc hội thoại kéo dài.
  - **Root cause - nguyên nhân gốc rễ:** Cửa sổ ngữ cảnh bị ô nhiễm (context pollution) bởi quá nhiều lịch sử trò chuyện thô và log phản hồi từ các tool cũ chiếm dụng hết bộ nhớ.
  - **Symptom - triệu chứng:** LLM bắt đầu bỏ qua các chỉ thị quan trọng trong system prompt hoặc đưa ra câu trả lời không liên quan.
  - **Fix / prevention - cách sửa/phòng tránh:** Sử dụng kỹ thuật tóm tắt (summarization) định kỳ lịch sử hoặc lọc bớt phản hồi của tool trước khi gửi lại cho mô hình.

## 11. Knowledge Extension - Kiến thức mở rộng
- **DeepMind Context Engineering:** Bài viết của Phil Schmidt chỉ ra rằng, đối với các dòng mô hình lớn thế hệ mới có cửa sổ ngữ cảnh siêu lớn (như Gemini với 2 triệu tokens), kỹ thuật Context Engineering không chỉ đơn thuần là cắt giảm token nữa, mà là thiết kế cấu trúc dữ liệu đầu vào (structured context) sao cho mô hình dễ dàng "tìm kim trong bể muối" (needle in a haystack) tốt nhất.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Context Engineering là quy trình chọn lọc và tối ưu hóa toàn bộ thông tin đầu vào của LLM.
2. Hosted MCP tools chạy hoàn toàn trên đám mây của OpenAI và gây khóa chặt nhà cung cấp.
3. Bộ nhớ ngắn hạn lưu lịch sử hội thoại; bộ nhớ dài hạn lưu trữ ngoài file hoặc database.
4. Agentic RAG sử dụng công cụ để thực hiện việc truy xuất ngữ nghĩa động.
5. Luôn giữ Hosted MCP ở khoảng cách an toàn khi thiết kế hệ thống Agent lâu dài.

### Self-check questions - câu hỏi tự kiểm tra
1. Context Engineering khác Prompt Engineering thế nào?
2. Tại sao Hosted MCP tools lại giới hạn khả năng chuyển đổi mô hình của Agent?
3. Hãy nêu các bong bóng thành phần cấu thành nên Context Engineering?
4. Làm thế nào để tối ưu hóa bộ nhớ ngắn hạn cho Agent?
5. Vai trò của structured outputs trong luồng hoạt động của Agent là gì?

### Flashcards
- **Q:** Hosted MCP tools thực thi Client và Server ở đâu?
  **A:** Trên máy chủ đám mây của nhà cung cấp mô hình (OpenAI API).
- **Q:** Tác hại lớn nhất của Hosted MCP là gì?
  **A:** Vendor lock-in (khóa chặt nhà cung cấp), không thể đổi sang dùng mô hình của Anthropic hay Google.
- **Q:** Định nghĩa ngắn gọn của Context Engineering?
  **A:** Kỹ thuật thiết kế và chọn lọc tối ưu các thành phần đầu vào (system prompt, tools, memory, RAG) cho LLM.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 132. Day 3 - Long-Term Memory and Web Search MCP Servers for AI Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 10-11)
- Code: đã dùng (Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/3_lab3.ipynb#L72-L210) từ Cell 1 đến Cell 9)
- Summary lịch sử: đã dùng (tham khảo [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day2_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code và transcript khớp nhau.

## 2. Executive Summary - Tóm tắt cốt lõi
- Thực hành triển khai hai nguồn ngữ cảnh quan trọng cho Agent: Bộ nhớ dài hạn (Long-term memory) và tìm kiếm web (Web search) bằng MCP Server cục bộ.
- **Triển khai bộ nhớ dài hạn:**
  - Sử dụng MCP Server bộ nhớ tham chiếu từ Anthropic (`@modelcontextprotocol/server-memory` chạy qua `npx`).
  - Lưu trữ thông tin dưới dạng một cơ sở dữ liệu đồ thị gọn nhẹ (lightweight graph database) trong tệp tin `memory/memory.json` (thực chất là định dạng JSON Lines - JSONL).
  - Cung cấp các công cụ tạo thực thể (entities), mối quan hệ (relations) và thêm quan sát (observations).
  - Giúp Agent ghi nhớ thông tin cá nhân của người dùng qua nhiều phiên chạy độc lập (ví dụ ghi nhớ Ed là kỹ sư LLM dạy khóa học Agent và MCP).
- **Triển khai tìm kiếm web:**
  - Thay vì sử dụng công cụ tìm kiếm trả phí của OpenAI hay Brave (yêu cầu thẻ tín dụng), bài học sử dụng `Tavily Search` - một công cụ tìm kiếm tối ưu cho AI và hoàn toàn miễn phí 1,000 lượt/tháng không cần thẻ.
  - Khởi chạy Tavily MCP Server thông qua lệnh `npx tavily-mcp@latest` và truyền khóa API `TAVILY_API_KEY` trong môi trường.
  - Sử dụng kỹ thuật `static tool filter - bộ lọc công cụ tĩnh` của SDK (`create_static_tool_filter`) để hạn chế Agent chỉ được dùng duy nhất công cụ `tavily_search`, tránh Context window bị ô nhiễm bởi các công cụ nâng cao khác của Tavily.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm được cách thức lưu trữ bộ nhớ dài hạn dưới dạng đồ thị (graph) với các đỉnh (nodes) và cạnh quan hệ (relations).
  - Hiểu cách thức hoạt động của công cụ tìm kiếm tối ưu cho AI (Tavily).
  - Hiểu bản chất của kỹ thuật lọc bọc công cụ (tool filtering) trong Context Engineering.
- **Practical goals - mục tiêu thực hành:**
  - Khởi chạy thành công Memory MCP server và kiểm tra tệp tin `memory.json`.
  - Thiết lập API key cho Tavily và chạy thành công Agent tìm kiếm thông tin cổ phiếu Amazon.
  - Áp dụng thành công `create_static_tool_filter` trên code.
- **What learner should be able to explain - người học cần giải thích được:**
  - Sự khác biệt về mặt cấu trúc dữ liệu giữa bộ nhớ phiên (session memory) và bộ nhớ đồ thị dài hạn.
  - Tại sao cần lọc bớt công cụ khi tích hợp một MCP server đa năng.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này hiện thực hóa lý thuyết về tối ưu hóa bộ nhớ và tích hợp công cụ ngoài đã giới thiệu ở bài 131.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Long-term memory - bộ nhớ dài hạn`
  - **Meaning - nghĩa:** Khả năng ghi nhớ thông tin vượt ngoài phạm vi một cuộc hội thoại đơn lẻ bằng cách lưu dữ liệu xuống đĩa cứng hoặc cơ sở dữ liệu.
  - **Why it matters - vì sao quan trọng:** Giúp Agent cá nhân hóa sâu sắc trải nghiệm người dùng qua nhiều ngày hoặc tuần làm việc.
- **Term - thuật ngữ:** `Graph database memory - bộ nhớ cơ sở dữ liệu đồ thị`
  - **Meaning - nghĩa:** Cách thức lưu trữ thông tin bằng các đối tượng (entity) liên kết với nhau bằng các mối quan hệ (relation), tương tự mạng lưới neuron.
  - **Why it matters - vì sao quan trọng:** Giúp LLM truy vấn thông tin bắc cầu hoặc liên đới ngữ nghĩa cực kỳ tự nhiên.
- **Term - thuật ngữ:** `Static tool filter - bộ lọc công cụ tĩnh`
  - **Meaning - nghĩa:** Kỹ thuật bọc ngoài Client nhằm khống chế và chỉ cho phép LLM nhìn thấy và gọi một vài công cụ chỉ định trong tổng số công cụ Server cung cấp.
  - **Why it matters - vì sao quan trọng:** Giúp giảm thiểu số lượng mô tả công cụ trong ngữ cảnh đầu vào, tiết kiệm token và tăng độ chính xác của LLM.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Agent học và ghi nhớ thông tin dài hạn:
1. **Input:** Câu hội thoại của người dùng: "Tên tôi là Ed, tôi là kỹ sư LLM dạy khóa học Agent".
2. **Processing steps:**
   - Agent nhận chỉ thị hệ thống yêu cầu sử dụng công cụ bộ nhớ.
   - Agent phân tích câu nói, quyết định gọi tool `create_entities` để tạo node "Ed" (kiểu Person) và node "AI Agents Course" (kiểu Course).
   - Agent gọi tool `create_relations` để nối cạnh "Ed -> teaches -> AI Agents Course".
   - Tiến trình server ghi dữ liệu này vào tệp `memory.json` cục bộ.
3. **Output:** Trả về xác nhận đã ghi nhớ thông tin dài hạn.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Tool filtering - lọc công cụ`
  - **Purpose - mục đích:** Tinh lọc danh sách công cụ Agent được tiếp cận.
  - **When to use - dùng khi nào:** Khi tích hợp các MCP server bên thứ ba cung cấp quá nhiều tính năng phụ trợ không dùng đến.
  - **Trade-off - đánh đổi:** Giúp Agent chạy tập trung hơn và tiết kiệm token, tuy nhiên nếu lọc quá chặt sẽ làm mất đi các khả năng tự trị đa nhiệm của Agent khi cần.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/3_lab3.ipynb) (Cell 1-9)
- **Purpose - mục đích:** Khởi chạy và thử nghiệm Memory server và Tavily Search server cục bộ.
- **Key logic - logic chính:**
  - Dùng `MCPServerStdio` với lệnh npx khởi động `@modelcontextprotocol/server-memory`.
  - Chạy Agent ghi nhớ và Agent truy vấn bộ nhớ để kiểm chứng.
  - Khởi động `tavily-mcp` với bộ lọc chỉ cho phép hàm `tavily_search` hoạt động.
- **Important lines / functions:**
  - `create_static_tool_filter(allowed_tool_names=[...])`: Hàm tạo bộ lọc công cụ của SDK.
  - `MEMORY_FILE_PATH`: Biến môi trường truyền cho server chỉ định vị trí file ghi.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 82-94:** Khởi chạy Memory MCP Server:
    ```python
    # Định nghĩa đường dẫn file lưu đồ thị memory cục bộ
    memory_path = os.path.abspath("memory/memory.json")

    # Cấu hình tham số chạy qua npx, truyền file path qua biến môi trường env
    memory_params = {
        "command": "npx", 
        "args": ["-y", "@modelcontextprotocol/server-memory"], 
        "env": {"MEMORY_FILE_PATH": memory_path}
    }

    async with MCPServerStdio(params=memory_params, client_session_timeout_seconds=60) as server:
        memory_tools = await server.list_tools() # Lấy danh sách tool (create_entities,...)
    ```
  - **Dòng 162-173:** Khởi chạy Tavily Search với bộ lọc công cụ tĩnh:
    ```python
    # Truyền API Key của Tavily lấy từ biến môi trường
    tavily_params = {
        "command": "npx", 
        "args": ["-y", "tavily-mcp@latest"], 
        "env": {"TAVILY_API_KEY": os.getenv("TAVILY_API_KEY")}
    }

    # Lấy danh sách công cụ
    async with MCPServerStdio(params=tavily_params, client_session_timeout_seconds=60) as server:
        tavily_tools = await server.list_tools()
    ```
  - **Dòng 183-192:** Thiết lập bộ lọc tĩnh để ép Agent chỉ dùng duy nhất công cụ tìm kiếm:
    ```python
    # Tạo đối tượng lọc chỉ cho phép "tavily_search"
    search_only = create_static_tool_filter(allowed_tool_names=["tavily_search"])

    # Truyền search_only vào đối số tool_filter của MCPServerStdio
    async with MCPServerStdio(params=tavily_params, client_session_timeout_seconds=60, tool_filter=search_only) as mcp_server:
        # Khởi tạo agent sử dụng server đã lọc
        agent = Agent(name="agent", instructions=instructions, model=model, mcp_servers=[mcp_server])
        # Chạy agent với task tìm giá cổ phiếu Amazon
        result = await Runner.run(agent, request)
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Sử dụng đồ thị thực thể (Entities/Relations Graph) làm bộ nhớ dài hạn
  - **Pros - ưu điểm:** Trực quan, dễ truy vết logic bắc cầu, thông tin lưu trữ có cấu trúc rõ ràng trong tệp JSON.
  - **Cons - nhược điểm:** Đòi hỏi LLM phải thực hiện nhiều lượt gọi công cụ nhỏ để xây dựng và tra cứu đồ thị, làm tăng độ trễ cuộc hội thoại.
  - **When to choose - khi nào chọn:** Khi cần lưu các dữ liệu hồ sơ người dùng (user profile) có tính liên kết logic chặt chẽ.
- **Option:** Sử dụng lưu trữ file văn bản thô (flat text files) hoặc vector database làm bộ nhớ
  - **Pros - ưu điểm:** Lưu nhanh, không cần LLM phân tích cấu trúc đỉnh cạnh khi lưu.
  - **Cons - nhược điểm:** Khó truy vấn chính xác các mối quan hệ bắc cầu phức tạp.
  - **When to choose - khi nào chọn:** Lưu các đoạn chat thô dài hoặc tài liệu phi cấu trúc.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** File `memory.json` bị lỗi định dạng khi cố mở bằng các trình đọc JSON thông thường.
  - **Root cause - nguyên nhân gốc rễ:** Server ghi file dưới định dạng JSON Lines (mỗi dòng là một JSON object độc lập) để tối ưu hóa việc append dữ liệu mà không cần đọc lại toàn bộ file. Trình đọc JSON chuẩn sẽ báo lỗi thiếu dấu ngoặc bao quanh toàn file.
  - **Symptom - triệu chứng:** File hiển thị cảnh báo đỏ lòm trong Cursor/VS Code.
  - **Fix / prevention - cách sửa/phòng tránh:** Có thể yên tâm bỏ qua cảnh báo này hoặc đổi đuôi tệp tin cấu hình sang `.jsonl` nếu Host và Server hỗ trợ cấu hình.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Semantic Search vs Graph Retrieval:** Đồ thị tri thức (Knowledge Graph) đang là xu hướng kết hợp cực kỳ mạnh với RAG (gọi là GraphRAG). Việc kết hợp mối quan hệ thực thể của đồ thị giúp khắc phục nhược điểm mất ngữ cảnh toàn cục của RAG vector truyền thống khi chỉ tìm kiếm các mảnh văn bản tương đồng cục bộ.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. `@modelcontextprotocol/server-memory` lưu bộ nhớ dài hạn dạng đồ thị đỉnh và cạnh.
2. File đồ thị bộ nhớ được ghi dưới dạng tệp JSON Lines cục bộ.
3. Tavily cung cấp API tìm kiếm tối ưu cho AI và miễn phí 1000 lượt không cần thẻ tín dụng.
4. `create_static_tool_filter` giúp cô lập chỉ cho phép Agent sử dụng công cụ được chỉ định.
5. Việc giới hạn bớt công cụ dư thừa là một kỹ thuật Context Engineering quan trọng.

### Self-check questions - câu hỏi tự kiểm tra
1. Giải thích hoạt động của công cụ `create_entities` và `create_relations`?
2. Tại sao file `memory.json` lại báo lỗi cú pháp đỏ trong IDE?
3. Hãy nêu ưu điểm của Tavily Search so với Brave Search đối với học viên học Agent?
4. Làm thế nào để lọc bỏ các công cụ crawl và map của Tavily MCP server khi khởi tạo?
5. Điểm khác biệt lớn nhất giữa bộ nhớ ngắn hạn và bộ nhớ dài hạn của Agent là gì?

### Flashcards
- **Q:** Cấu trúc dữ liệu của Memory MCP server lưu thông tin dưới dạng nào?
  **A:** Đồ thị thực thể (Knowledge Graph) gồm các entity (đỉnh) và relation (cạnh).
- **Q:** Bộ lọc công cụ tĩnh (Static tool filter) giải quyết vấn đề gì?
  **A:** Giới hạn danh sách công cụ Agent được nhìn thấy, giúp tinh gọn context và tăng độ chính xác khi LLM chọn công cụ.
- **Q:** Làm thế nào để truyền API Key cho Tavily MCP server cục bộ?
  **A:** Khai báo biến `TAVILY_API_KEY` trong dictionary `env` của cấu hình tham số.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 134. Day 3 - Agentic RAG with the Qdrant MCP Server for AI Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 13)
- Code: đã dùng (Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/3_lab3.ipynb#L211-L292) từ Cell 10 đến Cell 12)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code và transcript khớp nhau.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu khái niệm `Agentic RAG - RAG tự trị`: Khác với RAG truyền thống (nơi tài liệu được lập chỉ mục vector sẵn từ trước), trong Agentic RAG, Agent tự mình nghiên cứu thông tin (ví dụ duyệt web), tự quyết định thông tin nào giá trị để ghi vào cơ sở dữ liệu vector thông qua công cụ.
- Sử dụng Qdrant MCP Server cục bộ (`mcp-server-qdrant` chạy qua `uvx`), một vector database mã nguồn mở cực kỳ mạnh mẽ.
- Qdrant MCP Server chạy hoàn toàn offline cục bộ trên máy tính của người dùng, tự động tải và chạy mô hình nhúng (embedding model) cục bộ siêu nhẹ của HuggingFace là `all-MiniLM-L6-v2` để vector hóa văn bản. Không cần API key hay đăng ký trực tuyến.
- Server cung cấp hai công cụ cơ bản:
  1. `qdrant_store`: Ghi một đoạn văn bản kèm siêu dữ liệu (metadata) vào vector store.
  2. `qdrant_find`: Thực hiện tìm kiếm ngữ nghĩa (semantic search) lấy ra các đoạn văn bản tương đồng nhất.
- Triển khai kịch bản kiểm thử:
  - Agent 1 (Researcher có quyền dùng Tavily + Qdrant): Duyệt web tìm tin tức mới về Nvidia và tự gọi `qdrant_store` lưu vào collection `knowledge`.
  - Agent 2 (Retriever chỉ có quyền dùng Qdrant, không có internet): Trả lời chính xác câu hỏi về tình hình mới của Nvidia nhờ gọi `qdrant_find` lục tìm trong cơ sở dữ liệu vector vừa được Agent 1 xây dựng.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Phân biệt rõ sự khác nhau giữa RAG truyền thống và Agentic RAG.
  - Hiểu cách thức hoạt động của cơ sở dữ liệu vector cục bộ và mô hình nhúng cục bộ.
  - Nắm được quy trình hoạt động hai chiều: Store (lưu) và Find (truy vấn) của Agentic RAG.
- **Practical goals - mục tiêu thực hành:**
  - Cấu hình tham số chạy Qdrant MCP server chỉ định thư mục lưu trữ cục bộ.
  - Chạy thành công quy trình Agentic RAG lưu thông tin Nvidia và truy vấn lại offline.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao lần chạy đầu tiên của Qdrant server lại bị treo hoặc chậm một lát.
  - Ưu thế vượt trội của Qdrant MCP server trong việc đơn giản hóa triển khai RAG.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này mở rộng kỹ thuật tìm kiếm web bằng Tavily ở bài 132 bằng cách thêm một kho chứa vector Qdrant để lưu trữ lại thành quả tìm kiếm, tạo nên quy trình RAG khép kín.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Agentic RAG - RAG tự trị`
  - **Meaning - nghĩa:** Quy trình RAG trong đó việc lập chỉ mục (indexing) và truy xuất (retrieval) thông tin được giao phó hoàn toàn cho Agent quyết định thông qua việc gọi các công cụ tương ứng.
  - **Why it matters - vì sao quan trọng:** Tạo ra Agent có khả năng tự tích lũy kiến thức động và nghiên cứu sâu rộng một cách tự động.
- **Term - thuật ngữ:** `Embedding model - mô hình nhúng`
  - **Meaning - nghĩa:** Mô hình AI chịu trách nhiệm chuyển đổi các đoạn văn bản ngôn ngữ tự nhiên thành các vector số học đại diện cho ý nghĩa của chúng.
  - **Why it matters - vì sao quan trọng:** Là nền tảng để thực hiện tìm kiếm tương đồng ngữ nghĩa (semantic search) thay vì khớp từ khóa thô.
- **Term - thuật ngữ:** `all-MiniLM-L6-v2`
  - **Meaning - nghĩa:** Mô hình nhúng cục bộ cực kỳ gọn nhẹ và phổ biến của HuggingFace, thường được dùng cho các tác vụ RAG offline nhỏ.
  - **Why it matters - vì sao quan trọng:** Giúp chạy hoàn toàn free và offline trên CPU máy tính cá nhân mà không tốn tiền gọi API nhúng của OpenAI hay Cohere.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Agentic RAG hai giai đoạn:
### Giai đoạn 1: Nghiên cứu và Lưu trữ (Researcher Agent)
1. **Input:** Lệnh "Nghiên cứu tình hình Nvidia và lưu lại".
2. **Processing steps:**
   - Agent gọi tool `tavily_search` lấy dữ liệu mới từ internet.
   - Agent phân tích và chắt lọc các ý chính.
   - Agent gọi tool `qdrant_store` truyền văn bản và metadata.
   - Qdrant Server gọi mô hình nhúng cục bộ chuyển văn bản thành vector và ghi vào đĩa cứng tại thư mục `memory/qdrant`.
3. **Output:** Dữ liệu vector được lập chỉ mục thành công cục bộ.

### Giai đoạn 2: Truy vấn và Trả lời (Retriever Agent - Offline)
1. **Input:** Câu hỏi "Nvidia dạo này thế nào?".
2. **Processing steps:**
   - Agent (không có internet) gọi tool `qdrant_find` truyền câu hỏi.
   - Qdrant Server vector hóa câu hỏi, thực hiện so khớp cosine similarity trong DB.
   - Server trả về các đoạn văn bản tương đồng nhất.
   - Agent đọc ngữ cảnh trả về và tổng hợp câu trả lời.
3. **Output:** Câu trả lời chuẩn xác dựa trên dữ liệu đã lưu.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Local embedding execution - thực thi mô hình nhúng cục bộ`
  - **Purpose - mục đích:** Chạy RAG hoàn toàn miễn phí và bảo mật tuyệt đối không gửi dữ liệu ra ngoài.
  - **When to use - dùng khi nào:** Triển khai Qdrant MCP Server cục bộ.
  - **Trade-off - đánh đổi:** Không tốn tiền mua token nhúng, tuy nhiên lần đầu chạy sẽ mất thời gian tải model (~90MB) từ HuggingFace về máy và tốc độ nhúng phụ thuộc vào phần cứng cục bộ.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/3_lab3.ipynb) (Cell 10-12)
- **Purpose - mục đích:** Thiết lập Qdrant vector store và vận hành luồng Agentic RAG.
- **Key logic - logic chính:**
  - Khởi chạy `mcp-server-qdrant` qua `uvx` chỉ định đường dẫn lưu trữ.
  - Agent 1 chạy lồng 2 server (Tavily + Qdrant) để cào dữ liệu ghi vào DB.
  - Agent 2 chạy duy nhất Qdrant server để đọc dữ liệu trả lời offline.
- **Important lines / functions:**
  - `QDRANT_LOCAL_PATH`: Biến môi trường chỉ định thư mục ghi DB cục bộ.
  - `COLLECTION_NAME`: Biến môi trường chỉ định tên bảng/collection trong vector DB.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 228-242:** Khởi chạy Qdrant MCP Server:
    ```python
    vectordb_path = Path("memory/qdrant")

    # Cấu hình tham số uvx chạy mcp-server-qdrant
    vectorstore_params = {
        "command": "uvx",
        "args": ["mcp-server-qdrant"],
        "env": {
            "QDRANT_LOCAL_PATH": str(vectordb_path), # Chỉ định đường dẫn thư mục DB
            "COLLECTION_NAME": "knowledge",          # Chỉ định tên bảng lưu trữ
        },
    }

    # Đặt timeout lớn (120 giây) vì lần chạy đầu tiên server sẽ tải mô hình nhúng all-MiniLM về máy
    async with MCPServerStdio(params=vectorstore_params, client_session_timeout_seconds=120) as server:
        vectorstore_tools = await server.list_tools() # Lấy danh sách tool (qdrant_store, qdrant_find)
    ```
  - **Dòng 256-262:** Giai đoạn 1: Agent nghiên cứu internet và tự động gọi ghi vào Qdrant:
    ```python
    # Mở song song Tavily Search và Qdrant Vector Store
    async with MCPServerStdio(params=tavily_params, client_session_timeout_seconds=60, tool_filter=search_only) as search_server:
        async with MCPServerStdio(params=vectorstore_params, client_session_timeout_seconds=120) as vector_server:
            # Khởi tạo agent researcher được trang bị cả 2 server công cụ
            agent = Agent(name="researcher", instructions=INSTRUCTIONS, model=model, mcp_servers=[search_server, vector_server])
            with trace("research and store"):
                # Gọi agent thực thi task cào tin Nvidia và ghi vào DB
                result = await Runner.run(agent, "Research the latest news on Nvidia and store the key facts in your knowledge base.", max_turns=20)
    ```
  - **Dòng 277-282:** Giai đoạn 2: Agent offline truy vấn Qdrant để trả lời câu hỏi:
    ```python
    # Chỉ mở duy nhất Qdrant Vector Store, hoàn toàn không có internet (không có Tavily)
    async with MCPServerStdio(params=vectorstore_params, client_session_timeout_seconds=120) as vector_server:
        # Agent chỉ có công cụ đọc ghi vector database
        agent = Agent(name="researcher", instructions=INSTRUCTIONS, model=model, mcp_servers=[vector_server])
        with trace("retrieve"):
            # Agent tự gọi qdrant_find để tìm thông tin Nvidia và trả lời người dùng
            result = await Runner.run(agent, "Based on your knowledge base, what's the latest on Nvidia?")
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Client báo lỗi timeout 60 giây khi bắt đầu gọi ghi/tìm kiếm đầu tiên trên Qdrant.
  - **Root cause - nguyên nhân gốc rễ:** Lần đầu tiên Qdrant Server nhận lệnh gọi liên quan đến vector, nó bắt buộc phải tải mô hình nhúng `all-MiniLM-L6-v2` (~90MB) từ HuggingFace về máy cục bộ. Nếu mạng yếu, thời gian tải vượt quá 60s gây crash Client.
  - **Symptom - triệu chứng:** Session kết nối bị treo cứng một lúc lâu rồi báo lỗi gãy kết nối Stdio.
  - **Fix / prevention - cách sửa/phòng tránh:** Đặt `client_session_timeout_seconds=120` (hoặc lớn hơn) khi khởi chạy Qdrant server lần đầu, đảm bảo đủ thời gian tải model.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Qdrant Vector Database:** Qdrant được viết bằng Rust, giúp nó có tốc độ tìm kiếm và lập chỉ mục vector cực kỳ nhanh và tiêu tốn rất ít bộ nhớ so với các giải pháp viết bằng Python hay Java. Lớp lưu trữ cục bộ (local storage) ghi trực tiếp dữ liệu nhị phân xuống đĩa, giúp bảo toàn dữ liệu qua các lần khởi động lại tiến trình.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Agentic RAG giao quyền tự động lập chỉ mục và truy xuất dữ liệu vector cho Agent.
2. Qdrant MCP Server chạy hoàn toàn offline và không cần API key.
3. Server tự chạy mô hình nhúng cục bộ `all-MiniLM-L6-v2` để vector hóa văn bản.
4. Hai công cụ chính của Qdrant server là `qdrant_store` và `qdrant_find`.
5. Cần đặt timeout tối thiểu 120 giây cho Qdrant server trong lần chạy đầu tiên.

### Self-check questions - câu hỏi tự kiểm tra
1. Hãy trình bày điểm khác biệt lớn nhất giữa RAG truyền thống và Agentic RAG?
2. Tại sao Qdrant MCP server có thể chạy offline mà không cần API key của OpenAI Embeddings?
3. Thư mục lưu trữ vector cục bộ của Qdrant trong lab được đặt ở đâu?
4. Điều gì xảy ra ở lần đầu tiên Agent gọi công cụ `qdrant_store`?
5. Làm thế nào để Agent offline trả lời được câu hỏi về Nvidia mà không dùng công cụ duyệt web?

### Flashcards
- **Q:** Cơ chế tìm kiếm của công cụ `qdrant_find` là gì?
  **A:** Tìm kiếm ngữ nghĩa (semantic search) dựa trên tính toán khoảng cách vector tương đồng.
- **Q:** Tên mô hình nhúng mặc định được Qdrant MCP Server tải về chạy cục bộ là gì?
  **A:** `all-MiniLM-L6-v2` của HuggingFace.
- **Q:** Tại sao gọi RAG kết hợp công cụ là "Agentic RAG"?
  **A:** Vì quy trình lấy dữ liệu và lưu dữ liệu được đóng gói thành các tool để Agent tự trị quyết định gọi khi cần thiết.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 135. Day 3 - Market Data MCP Server and Progressive Disclosure of Tools

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 13)
- Code: đã dùng (Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/3_lab3.ipynb#L297-L355) từ Cell 13 đến Cell 14; Python file: [market_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/market_server.py))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code khớp hoàn toàn với kịch bản chạy mô phỏng. Sách hướng dẫn và code ghi rõ cách thức fallback tự động về Simulated Market Server nếu không có Massive API Key.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu `Massive` (trước đây tên là `Polygon.io`), một nền tảng cung cấp dữ liệu thị trường và giá cổ phiếu thời gian thực rất nổi tiếng.
- Khởi chạy Massive MCP Server trực tiếp từ kho lưu trữ GitHub chính thức thông qua công cụ `uvx` bằng câu lệnh đặc biệt:
  - `uvx --from git+https://github.com/massive-com/mcp_massive@v0.10.0 mcp_massive`
- Thiết lập cơ chế `fallback (dự phòng tự động)`: Nếu người dùng không cấu hình khóa `MASSIVE_API_KEY` trong file `.env`, hệ thống sẽ tự động chuyển sang khởi chạy máy chủ mô phỏng [market_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/market_server.py) cục bộ (chứa công cụ `lookup_share_price` trả về giá cổ phiếu giả lập tự biến động).
- Phân tích kỹ thuật thiết kế `Progressive Disclosure of Tools - tiết lộ công cụ tăng tiến`. Thay vì phơi bày toàn bộ 10-20 API endpoint chi tiết của Massive (gây quá tải context và khiến LLM rối loạn lựa chọn), Massive MCP Server thế hệ mới chỉ cung cấp các "meta-tools" cho phép Agent tự tìm kiếm tài liệu của API, tự khám phá endpoint phù hợp rồi thực hiện cuộc gọi.
- Kỹ thuật này giúp giữ ngữ cảnh đầu vào tinh gọn, tăng tính mạch lạc (coherence) của Agent và nâng cao tỷ lệ ra quyết định chính xác.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu triết lý thiết kế "Progressive Disclosure of Tools" và tại sao nó tối ưu hơn việc phơi bày hàng loạt công cụ thô.
  - Hiểu cách thức cài đặt trực tiếp một MCP Server từ đường link Git repository thông qua `uvx`.
  - Hiểu cơ chế hoạt động của các meta-tools (công cụ tìm kiếm công cụ khác).
- **Practical goals - mục tiêu thực hành:**
  - Thiết lập thành công cơ chế fallback trong Python để chạy Simulated Market Server.
  - Đọc trace phân tích cách Agent tự mò mẫm tài liệu endpoint và gọi chính xác API `last_trade` của Apple.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao Massive lại thu gọn hệ thống công cụ của họ từ hàng chục xuống còn vài meta-tools.
  - Khái niệm "progressive disclosure" hoạt động thế nào trong ngữ cảnh AI.

## 4. Previous Context - Liên hệ với bài trước
- Đây là mảnh ghép tích hợp dịch vụ trực tiếp cuối cùng của Day 3, hoàn tất bộ tứ nguồn ngữ cảnh (Memory, Search, RAG, Integration) phục vụ cho Capstone Project ở Day 4.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Progressive Disclosure of Tools - tiết lộ công cụ tăng tiến`
  - **Meaning - nghĩa:** Kỹ thuật thiết kế hệ thống Agent trong đó ban đầu chỉ cung cấp các công cụ khám phá ở mức cao. Thông tin chi tiết về các công cụ con chỉ được tiết lộ động khi Agent chủ động yêu cầu tra cứu tài liệu.
  - **Why it matters - vì sao quan trọng:** Tránh làm tràn cửa sổ ngữ cảnh của LLM bằng các đặc tả API không cần thiết, giúp mô hình hoạt động tập trung và chính xác hơn.
- **Term - thuật ngữ:** `Meta-tools - siêu công cụ`
  - **Meaning - nghĩa:** Các công cụ có chức năng tìm kiếm, đọc hiểu tài liệu hoặc thực thi các API con khác (ví dụ công cụ khám phá endpoint của Massive).
  - **Why it matters - vì sao quan trọng:** Cho phép Agent tự tương tác khám phá các tính năng mới của hệ thống một cách tự động.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Agent tự trị khám phá và gọi API giá cổ phiếu của Massive:
1. **Input:** Lệnh "Xem giá giao dịch gần nhất của Apple (AAPL)".
2. **Processing steps:**
   - Host kết nối với Massive MCP Server. Server chỉ phơi bày vài meta-tools (như khám phá endpoint).
   - Agent gọi công cụ `search_endpoints` truyền vào từ khóa "last trade" hoặc "stock price".
   - Server trả về tài liệu mô tả của endpoint `last_trade` (các đối số yêu cầu, định dạng trả về).
   - Agent đọc hiểu tài liệu, sinh ra tham số gọi chính xác endpoint `last_trade` cho mã cổ phiếu "AAPL".
   - Server thực thi gọi API thật của Massive/Polygon.io ra ngoài internet, thu về dữ liệu giao dịch sau giờ (after-hours price).
3. **Output:** Trả về kết quả giá cổ phiếu Apple chính xác (ví dụ 297.23).

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `API git repository spawning - khởi chạy tiến trình trực tiếp từ Git`
  - **Purpose - mục đích:** Khởi động nhanh các MCP server chưa được phát hành chính thức lên registries toàn cầu (PyPy/npm) nhưng có sẵn trên GitHub.
  - **When to use - dùng khi nào:** Sử dụng tham số chạy `--from git+https://github.com/...` trong uvx.
  - **Trade-off - đánh đổi:** Tiếp cận được các công cụ mới nhất của nhà phát triển, tuy nhiên quá trình tải và cài đặt trực tiếp từ Git sẽ lâu hơn nhiều so với registries thông thường và dễ bị lỗi nếu repo thay đổi cấu trúc.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/3_lab3.ipynb) (Cell 13-14) và [market_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/market_server.py).
- **Purpose - mục đích:** Tích hợp dữ liệu thị trường Massive (hoặc simulated market server) vào Agent.
- **Key logic - logic chính:**
  - Kiểm tra sự tồn tại của `MASSIVE_API_KEY` để chọn tham số `market_params` tương ứng (Massive server thực tế vs local market server).
  - Khởi chạy server và Agent để lấy thông tin giá cổ phiếu Apple.
- **Important lines / functions:**
  - `lookup_share_price`: Hàm nghiệp vụ duy nhất trong server giả lập.
  - `--from git+https...`: Cú pháp uvx tải server từ Git.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 318-333 (Jupyter Notebook):** Triển khai cơ chế dự phòng tự động (fallback):
    ```python
    massive_api_key = os.getenv("MASSIVE_API_KEY")

    # Nếu có API Key của Massive, kết nối tới server thật từ GitHub
    if massive_api_key:
        market_params = {
            "command": "uvx",
            # Chỉ định uvx tải trực tiếp mã nguồn mcp_massive từ Git repo chính thức của Massive
            "args": ["--from", "git+https://github.com/massive-com/mcp_massive@v0.10.0", "mcp_massive"],
            "env": {"MASSIVE_API_KEY": massive_api_key},
        }
    # Ngược lại, nếu không có Key, tự động chuyển hướng gọi server giả lập cục bộ
    else:
        market_params = {"command": "uv", "args": ["run", "-m", "backend.market_server"]}

    # Khởi chạy ngữ cảnh Stdio với timeout 120s để chờ tải thư viện từ Git
    async with MCPServerStdio(params=market_params, client_session_timeout_seconds=120) as server:
        market_tools = await server.list_tools() # Lấy danh sách tool
    ```
  - **Dòng 6-13 (market_server.py):** Viết server giả lập dự phòng:
    ```python
    mcp = FastMCP("market_server")

    # Server giả lập chỉ phơi bày duy nhất 1 công cụ đơn giản
    @mcp.tool()
    async def lookup_share_price(symbol: str) -> float:
        """This tool provides the current price of the given stock symbol.

        Args:
            symbol: the symbol of the stock
        """
        return get_share_price(symbol) # Trả về giá cổ phiếu giả lập biến động tự nhiên
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Phơi bày toàn bộ danh sách API cụ thể dưới dạng Tool độc lập
  - **Pros - ưu điểm:** Agent gọi trực tiếp không qua bước tra cứu trung gian, giảm số lượt tương tác (turns) của Agent xuống tối thiểu.
  - **Cons - nhược điểm:** Context window bị ô nhiễm nghiêm trọng nếu hệ thống có hàng trăm API; LLM dễ bị nhầm lẫn giữa các API tương đồng.
  - **When to choose - khi nào chọn:** Khi số lượng API rất ít (dưới 5-10 công cụ).
- **Option:** Áp dụng Tiết lộ công cụ tăng tiến (Progressive Disclosure) qua Meta-tools
  - **Pros - ưu điểm:** Context luôn sạch sẽ, Agent tự động thích ứng tốt với các thay đổi/bổ sung endpoint của server mà không cần sửa code Host.
  - **Cons - nhược điểm:** Tốn thêm lượt chạy (turns) để Agent thực hiện việc tra cứu tài liệu trước khi gọi API thật, tăng chi phí token và thời gian chạy.
  - **When to choose - khi nào chọn:** Khi xây dựng các hệ sinh thái API khổng lồ của doanh nghiệp (hàng chục đến hàng trăm endpoint).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Agent bị lạc lối hoặc gọi nhầm endpoint do thông tin tài liệu trả về từ siêu công cụ quá sơ sài.
  - **Root cause - nguyên nhân gốc rễ:** Tài liệu hướng dẫn sử dụng API trên server không được viết chi tiết, thiếu ví dụ truyền tham số cụ thể.
  - **Symptom - triệu chứng:** Agent liên tục gọi sai tham số hoặc báo lỗi 400 Bad Request từ server.
  - **Fix / prevention - cách sửa/phòng tránh:** Đảm bảo viết tài liệu hướng dẫn (docstring/docs) của các API con cực kỳ chuẩn chỉ và tường tận để LLM tự học đúng.

## 11. Knowledge Extension - Kiến thức mở rộng
- **API Spec Exploration:** Kỹ thuật tiết lộ tăng tiến này thực chất tương tự như việc cung cấp cho Agent một công cụ đọc tệp OpenAPI/Swagger spec của hệ thống. Agent sẽ tự động parse file spec này để tìm ra cấu hình request thích hợp, tạo nên sự tự trị tối đa cho AI khi tương tác với các hệ thống phần mềm kế thừa (legacy software).

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Massive (Polygon.io) cung cấp dữ liệu giá cổ phiếu thời gian thực.
2. Simulated Market Server cục bộ dùng làm dự phòng (fallback) nếu thiếu API Key.
3. Kỹ thuật Progressive Disclosure giúp giảm tải context bằng cách chỉ tiết lộ thông tin khi cần.
4. Siêu công cụ (Meta-tools) cho phép Agent tự khám phá và gọi các API con.
5. Cú pháp `uvx --from git+URL` dùng để chạy server trực tiếp từ mã nguồn GitHub.

### Self-check questions - câu hỏi tự kiểm tra
1. Tại sao nói Progressive Disclosure giúp Agent hoạt động mạch lạc (coherent) hơn?
2. Hãy mô tả hoạt động của cơ chế dự phòng fallback được cài đặt trong lab?
3. Siêu công cụ của Massive MCP Server giúp Agent giải quyết bài toán gì?
4. Trình bày cú pháp cài đặt server trực tiếp từ Git bằng `uvx`?
5. Điểm đánh đổi lớn nhất khi áp dụng Progressive Disclosure là gì?

### Flashcards
- **Q:** Progressive Disclosure of Tools là gì?
  **A:** Kỹ thuật ẩn bớt các công cụ con, chỉ cung cấp công cụ tìm kiếm tài liệu để Agent tự khám phá cấu trúc API động khi cần, giúp tránh ô nhiễm context.
- **Q:** Làm cách nào để chạy MCP Server từ GitHub mà không cần cài qua pip?
  **A:** Sử dụng lệnh `uvx --from git+https://github.com/[user]/[repo]@[tag] [package_name]`.
- **Q:** Simulated Market Server trả về công cụ tên là gì?
  **A:** `lookup_share_price`.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.
