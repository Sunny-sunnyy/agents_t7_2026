# 95. Day 5 - Intro to the Sidekick - An Autonomous AI Coworker with create_agent

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Giới thiệu dự án thương mại Sidekick, triết lý stack-not-a-ladder, và kiến trúc tổng quan)
- Slide: Đã dùng (Slide W4D5 trang 1-5 recap 4 layers, giới thiệu hành trình và mục tiêu dự án)
- Code: Đã dùng (`5_lab5.ipynb` phần cell markdown giới thiệu ban đầu)
- Summary lịch sử: Đã dùng (Liên kết bối cảnh từ day4_summary.md giới thiệu Layer 4 deep agent)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học giới thiệu dự án thương mại lớn nhất tuần học: The Sidekick (Tác nhân đồng nghiệp cá nhân tự chủ) - nguyên gốc còn được gọi là "Operator Agent" bởi OpenAI.
- Làm rõ triết lý kiến trúc "stack-not-a-ladder" (ngăn xếp không phải thang leo): Thay vì bị giới hạn trong việc sử dụng cứng nhắc một tầng trừu tượng, lập trình viên tự do kết hợp các tầng khác nhau. Ở dự án này, ta chọn Layer 3 `create_agent` làm Worker cốt lõi để viết code gọn gàng, nhưng bọc nó trong một vòng lặp kiểm tra (outer loop) tự lập trình ở Layer 2 (Orchestration) để đảm bảo chất lượng.
- Phân tích cơ chế hoạt động: Worker được trang bị các middleware hệ thống (todo list, guardrails bảo mật PII, budget limit) và các công cụ thực tế (Playwright browser, Filesystem, Google Search, Wikipedia, Pushover).
- Một mô hình LLM thứ hai được thiết lập bên ngoài làm Evaluator (mô hình đánh giá) dựa trên Success Criteria (tiêu chí thành công) của người dùng để quyết định dừng hay yêu cầu agent chạy lại lượt mới.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu triết lý stack-not-a-ladder trong việc thiết kế hệ thống agent linh hoạt.
  - Nắm bắt cấu trúc hai thành phần chính của Sidekick: Worker (Layer 3 agent) và Evaluator (outer loop).
  - Hiểu vai trò của các middleware bảo vệ (PII redactor, budget cap) và to-do list trên UI.
- **Practical goals - mục tiêu thực hành:**
  - Nắm rõ lộ trình xây dựng dự án từ chatbot đơn giản, tích hợp human-in-the-loop, đến phiên bản Sidekick hoàn chỉnh có Gradio UI.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc bọc một Layer 3 agent trong một vòng lặp đánh giá Layer 2 lại tối ưu hơn việc viết đồ thị LangGraph thủ công hoàn toàn.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 4. Hôm qua, chúng ta đã hiểu cách Deep Agents hoạt động trong Harness tích hợp sẵn của Layer 4. Hôm nay, chúng ta tự thiết kế một khung bọc Harness tùy biến bao quanh Layer 3 `create_agent` để có toàn quyền kiểm soát vòng lặp Evaluator và giao diện người dùng.

## 5. Core Theory - Lý thuyết cốt lõi
- **Stack-not-a-ladder - Ngăn xếp không phải thang leo:** Triết lý thiết kế hệ thống trong đó lập trình viên có quyền lựa chọn độ cao trừu tượng phù hợp nhất cho từng phần của hệ thống (ví dụ: dùng Layer 3 cho agent loop, dùng Layer 2 cho custom loop bên ngoài, dùng Layer 1 cho tools).
- **Sidekick / Operator Agent - Tác nhân đồng nghiệp / Tác nhân vận hành:** Loại tác nhân AI tự chủ có thể tự lập kế hoạch, sử dụng trình duyệt thật, tương tác hệ thống tệp tin và giao tiếp tự động để hoàn thành các mục tiêu công việc dài hạn.
- **LLM-as-a-Judge - Mô hình ngôn ngữ làm giám khảo:** Kỹ thuật sử dụng một mô hình ngôn ngữ lớn độc lập để đánh giá chất lượng đầu ra của agent dựa trên tiêu chí định sẵn.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline kiến trúc tổng quan Sidekick (Sidekick High-Level Architecture Pipeline):
1. Người dùng gửi Nhiệm vụ (Message) + Tiêu chí thành công (Success criteria).
2. Worker (Layer 3 `create_agent` kèm 5 middleware) nhận nhiệm vụ, tự lên kế hoạch (To-Do List).
3. Worker chạy vòng lặp gọi tools (Playwright, Filesystem, Wikipedia, Search) để thực thi.
4. Nếu gặp tool nhạy cảm (Pushover) hoặc tool cần sự hỗ trợ của con người (`request_human_help`): Worker tạm dừng xin ý kiến và tiếp tục sau khi được duyệt.
5. Sau khi Worker hoàn thành câu trả lời, kết quả được gửi sang Evaluator (LLM thứ hai).
6. Evaluator đối chiếu kết quả + danh sách công cụ đã gọi với Tiêu chí thành công:
   - Nếu đạt (success) hoặc Worker cần hỏi người dùng: Kết thúc và trả kết quả -> END.
   - Nếu chưa đạt: Gửi feedback về cho Worker để chạy lại lượt mới (tối đa 3 lần).

## 7. Techniques - Kỹ thuật sử dụng
Không có kỹ thuật lập trình cụ thể được giới thiệu trong transcript lý thuyết bài 95.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [5_lab5.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/5_lab5.ipynb#L1-L12)
- **Purpose:** Khai báo và giới thiệu triết lý stack-not-a-ladder của dự án.
- **Key logic & snippet:**
  *Ghi chú:* File notebook giới thiệu rõ: "The Sidekick's worker is a single `create_agent` from Layer 3, but we wrap it in our own loop... You pick the altitude that suits each part of the job."

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Kiến thức kiến trúc Sidekick (Layer 3 Worker + Layer 2 custom loop):**
  - *Pros (Ưu điểm):* Viết code cực kỳ tinh gọn và sạch sẽ nhờ các middleware đóng gói sẵn ở Layer 3, trong khi vẫn giữ được khả năng kiểm duyệt chất lượng đầu ra chặt chẽ qua vòng lặp ngoài.
  - *Cons (Nhược điểm):* Phải tự viết thêm code điều phối (plumbing/scaffolding) bên ngoài để liên kết các thành phần.
  - *When to choose (Khi nào chọn):* Các ứng dụng agent thương mại cần đảm bảo tính bảo mật, chi phí tối ưu và chất lượng đầu ra chính xác.
- **Tự lập trình toàn bộ đồ thị bằng LangGraph thô (Layer 2):**
  - *Pros (Ưu điểm):* Toàn quyền cấu hình State, tự do thiết lập mọi node, cạnh nối và logic định tuyến.
  - *Cons (Nhược điểm):* Code cực kỳ dài dòng, tốn thời gian lập trình lại các logic middleware (như todo list, PII, budget limit) từ đầu.
  - *When to choose (Khi nào chọn):* Các tác vụ đa tác nhân tương tác phi tuyến tính phức tạp không theo vòng lặp tiêu chuẩn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Agent rơi vào vòng lặp vô hạn và làm cạn kiệt tài khoản API khi gặp lỗi tool hoặc lỗi logic.
- **Root cause - Nguyên nhân gốc rễ:** Thiếu các chốt chặn giới hạn số lần gọi LLM (budget cap) hoặc giới hạn số lượt chạy lại của vòng lặp đánh giá.
- **Symptom - Dấu hiệu:** Thời gian chạy kéo dài hàng phút, LangSmith ghi nhận hàng chục cuộc gọi API liên tục.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn tích hợp `ModelCallLimitMiddleware` cho Worker và cấu hình số lượt thử lại tối đa cho Evaluator (ví dụ `MAX_ATTEMPTS = 3`).

## 11. Knowledge Extension - Kiến thức mở rộng
- **OpenAI Operator Agent:** Operator Agent là xu hướng phát triển mới nhất của các hãng AI lớn (như OpenAI, Anthropic), hướng tới việc cung cấp các trợ lý tự chủ có khả năng điều khiển trực tiếp máy tính qua giao diện (Computer Use) để giải quyết các tác vụ phức tạp của con người thay vì chỉ trả lời văn bản.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Triết lý stack-not-a-ladder cho phép tự do chọn lựa các tầng trừu tượng phù hợp.
2. Sidekick kết hợp Layer 3 `create_agent` làm Worker và Layer 2 làm Evaluator loop.
3. Middleware cung cấp sẵn to-do list, PII redaction, và budget limit.
4. Trình duyệt Playwright và file system chạy qua persistent MCP sessions.

### Self-check questions
1. Giải thích triết lý stack-not-a-ladder trong ngữ cảnh của dự án Sidekick.
2. Nêu 4 loại middleware được tích hợp trong Worker của Sidekick.
3. Vai trò của Evaluator trong kiến trúc Sidekick là gì?

### Flashcards
- **Q:** Triết lý thiết kế cho phép tự do chọn lựa các tầng trừu tượng trong LangChain gọi là gì?
  **A:** Stack-not-a-ladder (Ngăn xếp không phải thang leo).
- **Q:** Operator Agent do OpenAI khởi xướng còn có tên gọi khác trong dự án tuần này là gì?
  **A:** Sidekick.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao khi xây dựng Sidekick, tác giả lại chọn "bước lùi" xuống Layer 3 `create_agent` thay vì sử dụng toàn bộ bằng Layer 4 Deep Agents?
  **A:** Việc chọn Layer 3 `create_agent` thay vì Layer 4 Deep Agents nhằm tối ưu hóa sự linh hoạt trong việc tự lập trình **Scaffolding (Khung phụ trợ)** bên ngoài. Layer 4 `create_deep_agent` bọc sẵn trong một Harness cố định của framework (giao diện terminal, to-do list ngầm, tự động kết nối sandbox), điều này rất tiện lợi nhưng hạn chế khả năng tùy biến khi lập trình viên muốn đưa agent lên giao diện Web UI (như Gradio) hoặc muốn tự viết một vòng lặp Evaluator ngoài (LLM-as-a-Judge) đối chiếu với Success Criteria. Bằng cách sử dụng Layer 3, ta vẫn có được sức mạnh của các middleware đóng gói sẵn (PII, to-do, budget), nhưng lại tự do thiết kế vòng lặp Evaluator ở Layer 2 và đồng bộ hóa trạng thái to-do list trực tiếp lên giao diện Gradio UI theo thời gian thực.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 96. Day 5 - Sidekick Setup - Tools, Middleware and Evaluator with create_agent

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách tổ chức code module, cấu hình McpSessions quản lý browser persistent, và nạp các tools/libraries)
- Slide: Đã dùng (Slide W4D5 trang 4 recap thiết lập các thành phần Worker)
- Code: Đã dùng (file `sidekick_tools.py` định nghĩa get_all_tools và class McpSessions, và `5_lab5.ipynb` phần imports)
- Summary lịch sử: Đã dùng (Kế thừa bài 95 bối cảnh dự án Sidekick)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn chi tiết cách tổ chức mã nguồn và thiết lập hạ tầng công cụ cho dự án Sidekick.
- Phân tách cấu trúc dự án chuyên nghiệp: To toàn bộ tools được tách biệt vào module [sidekick_tools.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/sidekick_tools.py) nhằm giữ cho file logic chính sạch sẽ.
- Xây dựng lớp quản lý phiên persistent [McpSessions](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/sidekick_tools.py#L61-L97): Sử dụng `AsyncExitStack` chạy trong một asyncio background task duy nhất để duy trì kết nối stdio với Playwright browser và Filesystem servers. Điều này giải quyết một vấn đề kỹ thuật lớn: ngăn trình duyệt Chrome bật lên tắt xuống liên tục sau mỗi lần gọi tool, giữ nguyên trạng thái duyệt web (session cookies/history) của agent.
- Tích hợp các thư viện API bên thứ ba: `GoogleSerperRun` và `WikipediaQueryRun`. Xử lý lỗi chặn User-Agent bằng cách định danh rõ ràng thông tin kết nối lên Wikimedia API.
- Phân tích aliases của checkpointer: làm rõ sự đồng nhất giữa lớp `InMemorySaver` (tên mới chuẩn hóa trong LangGraph) và `MemorySaver` (alias cũ được giữ để tương thích ngược).

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cơ chế duy trì phiên kết nối persistent của MCP stdio client sử dụng `AsyncExitStack`.
  - Hiểu cách nạp và cấu hình các wrapper API của LangChain Community (`GoogleSerperAPIWrapper`, `WikipediaAPIWrapper`).
  - Nắm được sự tương đương giữa `MemorySaver` và `InMemorySaver` trong thiết lập checkpointer.
- **Practical goals - mục tiêu thực hành:**
  - Viết thành công module [sidekick_tools.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/sidekick_tools.py).
  - Khai báo thành công class `McpSessions` kết nối đồng thời nhiều MCP servers.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc chạy stdio client trong cùng một background task lại là điều kiện bắt buộc để trình duyệt không bị crash hoặc reset trạng thái.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 5 bài 95. Từ ý tưởng thiết kế kiến trúc, ta xây dựng lớp nền tảng quản lý phiên kết nối và chuẩn bị sẵn 41 tools để làm bệ phóng cho Worker chạy ở các bài thực hành tiếp theo.

## 5. Core Theory - Lý thuyết cốt lõi
- **InMemorySaver:** Lớp lưu trữ checkpoint hội thoại trực tiếp trên RAM của máy chạy, là tên gọi mới chính thức thay thế cho alias cũ `MemorySaver` trong LangGraph.
- **AsyncExitStack:** Lớp tiện ích quản lý context động bất đồng bộ trong Python (`contextlib`), cho phép lập trình mở và giải phóng hàng loạt tài nguyên (như nhiều sessions của MCP servers) một cách an toàn và đồng bộ.
- **WikipediaAPIWrapper:** Thư viện tiện ích của LangChain Community bọc API của Wikipedia để phục vụ tìm kiếm bách khoa toàn thư.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline khởi động và duy trì phiên MCP của Sidekick (MCP Sessions Persistent Lifecycle Pipeline):
1. Tiến trình chính gọi `await sessions.start()`.
2. Lớp `McpSessions` tạo một task chạy ngầm `asyncio.create_task(self._run())`.
3. Task ngầm khởi tạo `MultiServerMCPClient` và mở block `async with AsyncExitStack() as stack:`.
4. Lần lượt mở phiên kết nối stdio tới Playwright browser và Filesystem.
5. Gọi `load_mcp_tools` để nạp động các tools từ xa vào danh sách.
6. Gọi `self._ready.set()` để báo hiệu cho tiến trình chính biết đã nạp xong tools.
7. Task ngầm đứng đợi bằng lệnh `await self._stop.wait()`.
8. Khi tắt ứng dụng, tiến trình chính gọi `sessions.stop()` -> giải phóng `AsyncExitStack` -> Đóng trình duyệt sạch sẽ -> END.

## 7. Techniques - Kỹ thuật sử dụng
- **User-Agent customization - Tùy biến trình định danh:** Thực hiện gọi `wikipedia.set_user_agent(...)` để gán thông tin định danh ứng dụng rõ ràng, tránh bị Wikimedia API từ chối kết nối (HTTP 403).
- **Persistent task scoping - Khởi tạo luồng ngầm:** Chạy stdio client trên cùng một asyncio task nền duy nhất để bảo đảm các luồng ghi/đọc (stdin/stdout) của tiến trình không bị xung đột hoặc đứt quãng.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [sidekick_tools.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/sidekick_tools.py#L61-L97)
- **Purpose:** Định nghĩa class quản lý phiên persistent MCP sessions.
- **Key logic & snippets:**
  - *Khởi chạy persistent sessions:*
    ```python
    class McpSessions:
        def __init__(self, connections: dict):
            self.connections = connections
            self.tools = []
            self._ready = asyncio.Event()
            self._stop = asyncio.Event()
            self._task = None

        async def _run(self):
            client = MultiServerMCPClient(self.connections)
            async with AsyncExitStack() as stack:
                for name in self.connections:
                    session = await stack.enter_async_context(client.session(name))
                    # Tải các tools từ MCP server về client
                    self.tools += await load_mcp_tools(session, server_name=name)
                self._ready.set()
                await self._stop.wait() # Treo luồng ngầm để giữ kết nối
    ```
    *Ghi chú:* Lệnh `stack.enter_async_context` đảm bảo tất cả các session mở ra sẽ tự động đóng lại khi thoát khỏi block `async with`.
  - *Tùy biến User-Agent cho Wikipedia:*
    ```python
    # Bắt buộc phải thiết lập để tránh lỗi HTTP 403
    wikipedia.set_user_agent("agentic-track-course (https://edwarddonner.com)")
    wikipedia_lookup = WikipediaQueryRun(api_wrapper=WikipediaAPIWrapper())
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Duy trì persistent MCP sessions qua AsyncExitStack (Khuyên dùng):**
  - *Pros (Ưu điểm):* Giữ nguyên cookie hội thoại, lịch sử duyệt web và trạng thái đăng nhập của Chrome qua nhiều lần gọi tool liên tiếp; tắt trình duyệt sạch sẽ khi dọn dẹp tài nguyên.
  - *Cons (Nhược điểm):* Code phức tạp hơn nhiều, yêu cầu hiểu sâu về coroutine và lập trình async Python.
  - *When to choose (Khi nào chọn):* Mọi tác nhân cần duyệt web thật qua nhiều bước phức tạp (giỏ hàng, đăng nhập tài khoản).
- **Mở và đóng session MCP mới hoàn toàn ở mỗi lượt gọi tool:**
  - *Pros (Ưu điểm):* Code cực kỳ đơn giản, không cần class quản lý luồng ngầm.
  - *Cons (Nhược điểm):* Chrome sẽ liên tục bật lên và tắt đi sau mỗi click chuột hoặc cuộn trang, làm mất hoàn toàn session/cookie và tiêu tốn CPU/RAM cực kỳ khủng khiếp.
  - *When to choose (Khi nào chọn):* Các tác nhân chỉ sử dụng các MCP server không lưu trạng thái (như đọc ghi file system cục bộ).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Thư viện Wikipedia ném lỗi crash chương trình khi agent cố gọi công cụ tìm kiếm.
- **Root cause - Nguyên nhân gốc rễ:** Wikipedia API chặn các yêu cầu có Header User-Agent trống hoặc không xác định để ngăn chặn spam bot.
- **Symptom - Dấu hiệu:** Báo lỗi HTTP 403 Forbidden hoặc Connection Refused trong trace log của Python.
- **Fix / prevention - Cách sửa/phòng tránh:** Bắt buộc phải gọi `wikipedia.set_user_agent("tên_app (email_liên_hệ)")` ngay đầu file code Python trước khi khởi tạo API wrapper.

## 11. Knowledge Extension - Kiến thức mở rộng
- **MemorySaver vs InMemorySaver:** Trong các phiên bản đầu tiên của LangGraph, class quản lý bộ nhớ đệm RAM được đặt tên là `MemorySaver`. Để chuẩn hóa tên gọi phản ánh đúng bản chất lưu trữ trong bộ nhớ đệm tiến trình Python, LangGraph đã đổi tên lớp chính thức thành `InMemorySaver`. Tuy nhiên, để bảo vệ khả năng tương thích ngược (backward compatibility) cho các dự án cũ, framework vẫn giữ nguyên `MemorySaver` làm alias trỏ thẳng tới `InMemorySaver` mà không ném lỗi cảnh báo deprecated.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `InMemorySaver` là tên gọi mới chính thức của checkpointer lưu RAM.
2. Wikipedia API bắt buộc phải cấu hình custom User-Agent rõ ràng.
3. `McpSessions` sử dụng `AsyncExitStack` trong background task để giữ browser chạy ngầm persistent.
4. Phương thức `sessions.stop()` giải phóng stack và đóng Chrome sạch sẽ.

### Self-check questions
1. Tại sao cần chạy stdio MCP client trong cùng một background task cố định?
2. Hãy nêu cách cấu hình User-Agent cho Wikipedia API wrapper.
3. Sự khác biệt giữa `MemorySaver` và `InMemorySaver` trong LangGraph là gì?

### Flashcards
- **Q:** Lớp quản lý context động bất đồng bộ dùng để gom nhóm các phiên MCP trong Python là gì?
  **A:** `AsyncExitStack`.
- **Q:** Lệnh dùng để set user-agent cho thư viện wikipedia trong Python là gì?
  **A:** `wikipedia.set_user_agent(...)`.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao việc giữ cho session của Playwright MCP server persistent (duy trì liên tục) lại cực kỳ quan trọng đối với các tác vụ duyệt web thực tế của agent?
  **A:** Trong các tác vụ duyệt web thực tế, agent thường phải thực hiện một chuỗi hành động kéo dài nhiều bước: điều hướng đến trang -> điền form -> đăng nhập -> xác thực OTP -> tìm kiếm -> click link -> đọc thông tin. Nếu mỗi lượt gọi tool, hệ thống lại tắt và mở một session Playwright mới, trình duyệt Chrome sẽ bị khởi động lại từ đầu, làm mất toàn bộ cookies, session đăng nhập và lịch sử duyệt. Điều này khiến agent bị kẹt trong vòng lặp đăng nhập vô hạn hoặc không thể truy cập các trang nằm sau lớp bảo mật. Duy trì session persistent qua `McpSessions` giúp Chrome giữ nguyên trạng thái RAM/Cookies y hệt như con người đang duyệt web liên tục trên một tab duy nhất, đảm bảo tính thông suốt cho tiến trình của agent.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 97. Day 5 - Human in the Loop with LangChain create_agent - Approve and Reject

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách nạp simple worker, cấu hình approval agent với book meeting tool và cách gửi Command resume)
- Slide: Đã dùng (Slide W4D5 trang 4 về hành trình Human-in-the-loop)
- Code: Đã dùng (`5_lab5.ipynb` phần Step 1 và Step 2 về simple worker và approval agent)
- Summary lịch sử: Đã dùng (Kế thừa bài 96 bối cảnh Sidekick tools)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn tích hợp cơ chế Human-in-the-loop (con người kiểm duyệt hành động) vào tác nhân `create_agent` thông qua `HumanInTheLoopMiddleware`.
- Phân tích cơ chế đánh chặn: Bằng cách khai báo đối số `interrupt_on` (ví dụ `interrupt_on={"book_meeting": True}`), middleware sẽ tự động tạm dừng thực thi ngay trước khi node tools chạy mã nguồn Python của công cụ được chỉ định.
- Khi tạm dừng, agent trả về một snapshot trạng thái chứa thuộc tính `__interrupt__` cung cấp thông số cuộc gọi công cụ (arguments và mô tả) để hiển thị lên UI.
- Hướng dẫn 3 loại quyết định resume (lệnh tiếp tục chạy):
  - `approve`: Phê duyệt chạy tool thô y hệt mô hình đề xuất.
  - `edit`: Chỉnh sửa các đối số (arguments) của tool trước khi chạy.
  - `reject`: Từ chối chạy tool, bỏ qua bước thực thi và trả một tin nhắn lỗi về cho mô hình để nó tự tìm hướng giải quyết khác (ví dụ: tự đặt ngày họp khác khi ngày thứ Sáu bị từ chối).
- Cách gửi tín hiệu đánh thức: Truyền đối tượng `Command(resume={"decisions": [...]})` vào phương thức `.ainvoke()`, đánh thức đồ thị tiếp tục chạy từ đúng mốc tạm dừng.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu sâu sắc cơ chế hoạt động của `HumanInTheLoopMiddleware` trong vòng lặp agent.
  - Nắm vững cấu trúc của 3 loại quyết định resume: `approve`, `edit`, và `reject`.
  - Hiểu cách thức duy trì State snapshot bằng checkpointer để phục vụ resume.
- **Practical goals - mục tiêu thực hành:**
  - Lập trình thành công scheduling agent tích hợp `HumanInTheLoopMiddleware`.
  - Gửi thành công lệnh resume bằng `Command(resume=...)` cho cả hai trường hợp phê duyệt (approve) và từ chối (reject).
- **What learner should be able to explain - người học cần giải thích được:**
  - Sự khác biệt về mặt logic giữa việc phê duyệt trực tiếp và việc từ chối gửi feedback ngược về cho LLM tự sửa sai.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 5 bài 96. Sau khi đã chuẩn bị xong các tools cơ bản, bài học này kiểm thử thực tế khả năng can thiệp của con người vào việc ra quyết định của agent trước khi đóng gói nó vào dự án Sidekick thương mại.

## 5. Core Theory - Lý thuyết cốt lõi
- **Human-in-the-loop (HITL) - Con người tham gia kiểm duyệt:** Mô hình vận hành hệ thống AI trong đó các hành động quan trọng hoặc nhạy cảm của agent bắt buộc phải được con người phê duyệt hoặc chỉnh sửa trước khi thực thi thực tế.
- **Command(resume=...):** Đối tượng điều khiển của LangGraph dùng để gửi tín hiệu đánh thức đồ thị trạng thái đang bị tạm dừng, truyền kèm các quyết định can thiệp của người dùng.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline Phê duyệt và Từ chối họp của Human-in-the-loop (Human-in-the-Loop Approval & Rejection Flow):
1. Người dùng yêu cầu agent: "Đặt lịch họp với Sam vào thứ Sáu".
2. chatbot node gọi LLM đề xuất tool call `book_meeting(person="Sam", day="Friday")`.
3. `HumanInTheLoopMiddleware` phát hiện điều kiện chặn `interrupt_on={"book_meeting": True}`.
4. Đồ thị trạng thái tạm ngắt, trả về State snapshot chứa thông tin ngắt `__interrupt__`.
5. Người dùng gửi lệnh Resume:
   - **Trường hợp Approve (Phê duyệt)**: Gửi `Command(resume={"decisions": [{"type": "approve"}]})` -> Node tools thực thi tool -> Đồ thị chạy tiếp -> END.
   - **Trường hợp Reject (Từ chối)**: Gửi `Command(resume={"decisions": [{"type": "reject", "message": "No meetings on Fridays"}]})` -> Node tools bỏ qua thực thi, gửi tin nhắn lỗi ngược về cho LLM. LLM nhận lỗi, tự động đề xuất ngày khác (ví dụ thứ Hai) -> END.

## 7. Techniques - Kỹ thuật sử dụng
- **Action Interception - Đánh chặn hành động:** Khai báo danh sách các tools cần phê duyệt trong đối số `interrupt_on` khi khởi tạo middleware.
- **Decision Resume Routing - Định tuyến quyết định:** Sử dụng cấu trúc JSON `decisions` với 3 loại hành động can thiệp (`approve`, `edit`, `reject`) để thay đổi luồng đi bất đồng bộ của đồ thị.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [5_lab5.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/5_lab5.ipynb#L208-L224)
- **Purpose:** Khởi tạo scheduling agent có middleware chặn cuộc gọi.
- **Key logic & snippets:**
  - *Khởi tạo Agent:*
    ```python
    approval_agent = create_agent(
        model="openai:gpt-5.4-mini",
        tools=[book_meeting],
        system_prompt="You are a scheduling assistant. Use the book_meeting tool.",
        # Kích hoạt chặn khi book_meeting được gọi
        middleware=[HumanInTheLoopMiddleware(interrupt_on={"book_meeting": True})],
        checkpointer=InMemorySaver(),
    )
    ```
    *Ghi chú:* Agent sẽ tự động tạm dừng khi LLM đề xuất gọi tool `book_meeting`.
  - *Gửi lệnh Resume Phê duyệt (Approve):*
    ```python
    # Gửi lệnh Command approve kèm cấu hình config chứa thread_id cũ
    resumed = await approval_agent.ainvoke(
        Command(resume={"decisions": [{"type": "approve"}]}), 
        config
    )
    print(resumed["messages"][-1].content)
    ```
  - *Gửi lệnh Resume Từ chối (Reject):*
    ```python
    # Gửi lệnh Command reject kèm tin nhắn phản hồi lỗi giải thích lý do
    resumed = await approval_agent.ainvoke(
        Command(resume={"decisions": [
            {"type": "reject", "message": "Rejected - no meetings on Fridays"}
        ]}), 
        config
    )
    print(resumed["messages"][-1].content)
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng HumanInTheLoopMiddleware (Khuyên dùng):**
  - *Pros (Ưu điểm):* Bảo toàn 100% State hội thoại, code gọn gàng đồng bộ qua đối tượng `Command(resume=...)`, hỗ trợ đầy đủ các hình thức approve/edit/reject.
  - *Cons (Nhược điểm):* Đòi hỏi hệ thống phải cấu hình checkpointer ổn định để ghi nhớ mốc tạm dừng.
  - *When to choose (Khi nào chọn):* Các tác vụ nhạy cảm như gửi email khách hàng, giao dịch tài chính, hoặc tương tác hệ thống tệp tin quan trọng.
- **Tự ngắt thủ công bằng nhiều lượt gọi độc lập:**
  - *Pros (Ưu điểm):* Không cần nạp middleware hoặc checkpointer phức tạp.
  - *Cons (Nhược điểm):* Code phía client rất rườm rà, cực kỳ khó quản lý nếu có nhiều tool calls đồng thời hoặc muốn sửa đổi đối số.
  - *When to choose (Khi nào chọn):* Các ứng dụng chatbot đơn giản không yêu cầu tính tự chủ cao.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Lệnh resume không hoạt động hoặc khiến agent khởi chạy lại từ đầu.
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên quên không truyền đối số `config` chứa `thread_id` tương ứng khi gọi `.ainvoke()` lần thứ hai.
- **Symptom - Dấu hiệu:** Trình chạy báo lỗi không tìm thấy trạng thái ngắt hoặc agent bắt đầu một phiên chat mới tinh.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn khai báo và truyền chính xác đối tượng cấu hình `config = {"configurable": {"thread_id": "..."}}` qua tất cả các lượt gọi liên tiếp của cùng một phiên làm việc.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Allowed Decisions Configuration:** Ngoài việc bật tắt chặn thô, `HumanInTheLoopMiddleware` hỗ trợ giới hạn quyền của người dùng bằng cách truyền cấu hình: `interrupt_on={"book_meeting": {"allowed_decisions": ["approve", "reject"]}}`. Cấu hình này sẽ chặn không cho phép người dùng chỉnh sửa đối số (edit), đảm bảo an toàn nghiệp vụ cao hơn.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `HumanInTheLoopMiddleware` chặn đứng việc gọi tool thông qua đối số `interrupt_on`.
2. Resume sử dụng đối tượng `Command(resume={"decisions": [...]})`.
3. Có 3 loại quyết định resume: `approve`, `edit`, và `reject`.
4. `reject` bỏ qua tool và trả tin nhắn lỗi ngược về cho LLM.

### Self-check questions
1. Hãy so sánh sự khác nhau về mặt luồng đi của agent giữa quyết định `approve` và `reject`.
2. Đối số nào trong `Command` dùng để đánh thức đồ thị trạng thái đang ngắt?
3. Tại sao checkpointer lại là thành phần bắt buộc khi sử dụng Human-in-the-loop?

### Flashcards
- **Q:** Tên đối tượng dùng để gửi tín hiệu resume và truyền decisions cho agent là gì?
  **A:** `Command`.
- **Q:** Quyết định skip tool và trả feedback lỗi về cho LLM gọi là gì?
  **A:** `reject`.

### Interview Q&A nếu phù hợp
- **Q:** Trong bài thực hành, tại sao khi ta gửi quyết định `reject` kèm tin nhắn `"No meetings on Fridays"`, agent không bị crash mà lại tự động trả lời: `"I couldn't book that because meetings aren't allowed on Fridays. If you want I can try another day..."`?
  **A:** Đây là nhờ cơ chế **Feedback Loop (Vòng lặp phản hồi)** của `reject` decision. Khi ta chọn `reject` kèm một tin nhắn mô tả, `HumanInTheLoopMiddleware` sẽ bỏ qua việc chạy tool `book_meeting`, đồng thời tự động đóng gói tin nhắn mô tả lỗi của ta thành kết quả đầu ra của tool và gửi ngược lại cho chatbot node. LLM khi nhận được State cập nhật sẽ thấy cuộc gọi tool thất bại kèm lý do `"No meetings on Fridays"`. Do hoạt động trong một vòng lặp tự phục hồi lỗi, mô hình sẽ tự động suy luận ra giải pháp thay thế phù hợp (đề xuất đặt cuộc họp vào một ngày khác không phải thứ Sáu) và tiếp tục hội thoại với người dùng.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 98. Day 5 - Inside the Sidekick Module - create_agent, Middleware and Evaluator

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Chi tiết cấu hình trong module sidekick.py, viết custom TolerateToolErrors, và lập trình Evaluator loop)
- Slide: Đã dùng (Slide W4D5 trang 4 về cấu trúc Sidekick Worker & Evaluator)
- Code: Đã dùng (`sidekick.py` định nghĩa các Pydantic class, prompt và các phương thức setup/evaluate)
- Summary lịch sử: Đã dùng (Kế thừa bài 97 bối cảnh Human-in-the-loop)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học đi sâu phân tích cấu trúc mã nguồn bên trong module [sidekick.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/sidekick.py) - trung tâm vận hành chính của dự án.
- Phân tích Pydantic model `EvaluatorOutput` dùng để định cấu hình dữ liệu đầu ra cho Evaluator, chứa 3 trường dữ liệu: `feedback` (nhận xét chi tiết), `success_criteria_met` (booleam xác nhận đạt tiêu chí thành công hay chưa), và `user_input_needed` (boolean báo hiệu agent bị kẹt hoặc cần hỏi người dùng).
- Khám phá `WORKER_PROMPT`: Prompt hệ thống của Worker chứa các chỉ dẫn nghiệp vụ thực tế cực kỳ đắt giá (cách dùng Google Flights qua URL query thô, cách chụp ảnh nhanh màn hình thay vì click bừa bãi, cách gọi `request_human_help` để bypass captchas).
- Xây dựng custom middleware `TolerateToolErrors`: Kế thừa `AgentMiddleware` và ghi đè `awrap_tool_call` bất đồng bộ để bọc cuộc gọi tool trong try-except, trả lỗi về dưới dạng `ToolMessage` thay vì làm crash toàn bộ đồ thị.
- Phương thức `setup` của class `Sidekick` khởi tạo đồng thời Worker (sử dụng `create_agent` với 5 middleware bao gồm custom TolerateToolErrors) và Evaluator (sử dụng `ChatOpenAI().with_structured_output(...)`).
- Phương thức `evaluate`: Sử dụng kỹ thuật prompt đặc thù đưa toàn bộ bối cảnh (request, success criteria, danh sách công cụ đã gọi làm bằng chứng thực thi, câu trả lời cuối cùng) để LLM đánh giá khách quan.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu sâu sắc thiết kế Pydantic `EvaluatorOutput` trong việc kiểm định tự động.
  - Nắm vững cách thức bọc tool exception qua custom middleware.
  - Hiểu cơ chế prompt của Evaluator đánh giá dựa trên evidence (bằng chứng thực thi).
- **Practical goals - mục tiêu thực hành:**
  - Lập trình thành công class `Sidekick` chứa constructor, phương thức `setup` khởi tạo agent, phương thức `evaluate` chấm điểm.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc sử dụng danh sách các tools đã gọi làm evidence trong prompt của Evaluator lại giúp tăng độ tin cậy của việc chấm điểm, tránh bị agent nói dối (hallucination).

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 5 bài 97. Sau khi hiểu được cơ chế HITL cô lập, ta tiến hành lập trình cấu trúc module chính thức của Sidekick, kết hợp tất cả các middleware và Evaluator để tạo thành một hệ thống khép kín.

## 5. Core Theory - Lý thuyết cốt lõi
- **TolerateToolErrors:** Custom middleware của Sidekick kế thừa `AgentMiddleware`, bắt lỗi I/O của tools ngoài và phản hồi về cho LLM dưới dạng tin nhắn của tool để agent tự phục hồi.
- **Evaluator / LLM Judge - Mô hình đánh giá / Giám khảo LLM:** Mô hình được cấu hình structured output có nhiệm vụ kiểm chứng độc lập kết quả làm việc của agent dựa trên tiêu chí định sẵn.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline Đánh giá của Evaluator (Evaluator Evaluation Pipeline):
1. Worker hoàn thành tác vụ và đưa ra câu trả lời cuối cùng.
2. Phương thức `evaluate` thu thập: yêu cầu gốc, tiêu chí thành công, danh sách các công cụ đã được gọi thực tế (evidence), và câu trả lời của worker.
3. `evaluate` định dạng prompt và gọi `self.evaluator.ainvoke(prompt)`.
4. Evaluator (LLM) phân tích bằng chứng (ví dụ: đã gọi tool browser và tool ghi file) để đối chiếu với tiêu chí.
5. Evaluator trả về object `EvaluatorOutput` (câu trả lời Pydantic sạch) cho luồng chính điều phối -> END.

## 7. Techniques - Kỹ thuật sử dụng
- **Tool call error tolerance - Dung thứ lỗi công cụ:** Chuyển đổi exception hệ thống thành `ToolMessage(content="Try another approach")` để trao cơ hội cho LLM tự chuyển hướng suy luận thay vì crash chương trình.
- **Evidence-based evaluation - Đánh giá dựa trên bằng chứng:** Sử dụng lịch sử tool calls thực tế làm thước đo kiểm chứng hành động của agent, ngăn chặn việc agent lười biếng hoặc nói dối đã làm việc.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [sidekick.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/sidekick.py#L38-L107)
- **Purpose:** Khai báo Pydantic model, custom middleware, và phương thức setup + evaluate.
- **Key logic & snippets:**
  - *Định nghĩa Evaluator Output:*
    ```python
    class EvaluatorOutput(BaseModel):
        feedback: str = Field(description="Feedback on the assistant's response")
        success_criteria_met: bool = Field(description="Whether the success criteria have been met")
        user_input_needed: bool = Field(
            description="True if the assistant has a question, needs clarification, or is stuck and needs the user"
        )
    ```
  - *Custom Tolerate Tool Errors Middleware:*
    ```python
    class TolerateToolErrors(AgentMiddleware):
        async def awrap_tool_call(self, request, handler):
            try:
                return await handler(request)
            except Exception as error:
                # Trả lỗi về cho mô hình như một tin nhắn công cụ
                return ToolMessage(
                    content=f"That tool call failed: {error}. Try another approach.",
                    tool_call_id=request.tool_call["id"],
                )
    ```
  - *Khởi tạo Worker và Evaluator trong setup:*
    ```python
    self.worker = create_agent(
        model="openai:gpt-5.4-mini",
        tools=self.tools,
        system_prompt=f"{WORKER_PROMPT}\nToday is {datetime.now():%A %d %B %Y}.",
        middleware=[
            TolerateToolErrors(),
            TodoListMiddleware(),
            PIIMiddleware("email"),
            PIIMiddleware("credit_card", apply_to_tool_results=True),
            ModelCallLimitMiddleware(run_limit=30),
            HumanInTheLoopMiddleware(
                interrupt_on={"send_push_notification": True, "request_human_help": True}
            ),
        ],
        checkpointer=self.memory,
    )
    self.evaluator = ChatOpenAI(model="gpt-5.4-mini").with_structured_output(EvaluatorOutput)
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng cấu trúc Evaluator độc lập với Structured Output (Khuyên dùng):**
  - *Pros (Ưu điểm):* Đảm bảo tính khách quan tuyệt đối (LLM làm giám khảo không nằm trong luồng suy luận chính), kết quả đánh giá được parse sạch sẽ vào object Pydantic dễ xử lý trên UI.
  - *Cons (Nhược điểm):* Tốn thêm một cuộc gọi LLM ở mỗi cuối lượt chạy, làm tăng nhẹ chi phí và độ trễ.
  - *When to choose (Khi nào chọn):* Các hệ thống agent tự chủ dài hạn phục vụ sản xuất thương mại.
- **Để chính Worker tự đánh giá kết quả của mình:**
  - *Pros (Ưu điểm):* Tiết kiệm chi phí, giảm bớt một cuộc gọi LLM ngoài.
  - *Cons (Nhược điểm):* Agent dễ bị ảo tưởng (hallucination), tự nhận là đã hoàn thành công việc dù thực tế tool bị lỗi hoặc chưa chạy.
  - *When to choose (Khi nào chọn):* Các tác vụ cực kỳ đơn giản, không quan trọng tính đúng đắn tuyệt đối.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Evaluator chấm điểm sai hoặc luôn phê duyệt dù agent chưa thực tế làm gì.
- **Root cause - Nguyên nhân gốc rễ:** Prompt đánh giá quá lỏng lẻo, hoặc chỉ dựa trên câu trả lời văn bản cuối cùng của agent mà không xem xét danh sách tool calls thực tế.
- **Symptom - Dấu hiệu:** Agent báo cáo miệng "Đã tìm thấy chuyến bay" (nhưng không gọi browser tool), và Evaluator vẫn chấm đạt.
- **Fix / prevention - Cách sửa/phòng tránh:** Bắt buộc phải đưa danh sách các công cụ đã được gọi thực tế (`tools_used`) vào prompt làm bằng chứng bắt buộc (evidence) để Evaluator đối chiếu trước khi ra Verdict.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Prompt Caching on Date Prompting:** Khi nhúng ngày hiện tại `Today is...` vào prompt hệ thống, nếu ta đặt nó ở đầu prompt, mỗi ngày chạy prompt cache của Anthropic/OpenAI sẽ bị hỏng hoàn toàn. Thiết kế Sidekick đặt nó ở cuối prompt hệ thống để đảm bảo phần thân prompt cố định ở trên luôn được cache tối đa, giảm chi phí API đáng kể.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `EvaluatorOutput` quản lý feedback, success, và user_input_needed.
2. `TolerateToolErrors` bọc cuộc gọi tool để tránh crash đồ thị LangGraph.
3. Evaluator sử dụng `with_structured_output` ép kiểu sang `EvaluatorOutput`.
4. Prompt đánh giá dựa trên bằng chứng (`tools_used`) kết hợp câu trả lời (`reply`).

### Self-check questions
1. Tại sao cần viết custom middleware `TolerateToolErrors` khi agent làm việc với trình duyệt?
2. Trình bày cấu trúc của Pydantic class `EvaluatorOutput`.
3. Giải thích tại sao việc truyền danh sách `tools_used` lại quan trọng cho Evaluator.

### Flashcards
- **Q:** Class middleware bọc lỗi công cụ trong Sidekick là gì?
  **A:** `TolerateToolErrors`.
- **Q:** Class Pydantic dùng để lưu đầu ra có cấu trúc của Evaluator là gì?
  **A:** `EvaluatorOutput`.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao việc kết hợp Custom Tool và SKILL.md lại giải quyết được bài toán tự động hóa tài liệu doanh nghiệp mà chỉ dùng prompt đơn thuần không làm được?
  **A:** Việc tự động hóa tài liệu doanh nghiệp đòi hỏi hai yếu tố: **Độ chính xác thẩm mỹ (Visual accuracy)** và **Độ phù hợp nội dung (Content relevance)**. Chỉ sử dụng prompt/skill đơn thuần, ta bắt LLM phải gánh vác cả hai việc: suy luận nội dung và tự tính toán pixel/mã màu. Do bản chất của LLM là mô hình xác suất, nó rất dễ sinh ra các giá trị tọa độ pixel hoặc màu sắc lệch chuẩn, gây vỡ bố cục slide. Kết hợp Custom Tool và SKILL.md giúp tách biệt hai yếu tố này: Custom Tool đóng vai trò là một **Mẫu thiết kế cứng (Layout Template Engine)** bằng code Python chính xác tuyệt đối; SKILL.md đóng vai trò là **Bộ hướng dẫn nội dung (Content Guideline)** để LLM chắt lọc từ ngữ. LLM chỉ cần tập trung làm tốt nhất việc biên tập từ ngữ và đẩy vào các tham số của mẫu thiết kế cứng, đảm bảo slide PowerPoint sinh ra luôn đẹp mắt, đúng chuẩn thương hiệu 100%.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 99. Day 5 - Run the Sidekick - An Autonomous AI Agent on Real-World Tasks

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách in 41 tools, sửa lỗi render đồ thị Mermaid bằng thay ký tự, test Hacker News và flight search)
- Slide: Đã dùng (Slide W4D5 trang 5 về kết quả vận hành của Sidekick)
- Code: Đã dùng (`5_lab5.ipynb` phần Step 3: the full Sidekick, chạy Hacker News, chạy Flight search và in plans/todos)
- Summary lịch sử: Đã dùng (Kế thừa bài 98 bối cảnh Sidekick module)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn chạy thực nghiệm kiểm tra các tính năng của Sidekick trên môi trường local.
- Tổng hợp tài nguyên: Sidekick được trang bị tổng cộng 41 tools bao gồm các công cụ cục bộ (Serper search, Wikipedia, Pushover, HITL helper) và danh sách tools nạp động từ Playwright browser và Filesystem MCP servers.
- Khắc phục lỗi render đồ thị: Mermaid bị lỗi (glitch) khi tên các middleware sinh ra chứa ký tự ngoặc vuông `[` và `]`. Khắc phục bằng cách viết code Python thay thế hai ký tự này thành khoảng trắng trước khi render ảnh `graph.png`.
- Thực nghiệm tác vụ 1: Đọc tiêu đề tin đầu tiên của Hacker News. Trình duyệt Chrome tự khởi động và điều hướng đến `news.ycombinator.com`, đọc dữ liệu và được Evaluator xác thực thành công.
- Thực nghiệm tác vụ 2: Tìm chuyến bay khứ hồi New York đến London. Agent tự lập kế hoạch qua to-do list, duyệt Google Flights trực tiếp bằng NLP query tối ưu hóa trên URL, chọn top 3 (Iceland Air $748), ghi báo cáo `/flights.md` trong sandbox và gửi Pushover sau khi nhận phê duyệt từ người dùng.
- Phân tích telemetry: Trong LangSmith, tiến trình được chia thành 3 traces riêng biệt: lượt chạy đầu tiên (original run), lệnh resume phê duyệt (approval resume), và cuộc gọi chấm điểm của Evaluator.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu lỗi cú pháp Mermaid khi render đồ thị chứa ngoặc vuông.
  - Hiểu cách thức hoạt động của to-do list theo dõi tiến độ qua `sidekick.todos`.
  - Hiểu cấu trúc trace đa phân đoạn của LangSmith khi có HITL và Evaluator chạy ngoài.
- **Practical goals - mục tiêu thực hành:**
  - Chạy thành công Sidekick setup, in danh sách 41 tools và render đồ thị Mermaid.
  - Thực thi thành công các tác vụ duyệt web và tìm chuyến bay, kiểm tra file kết xuất `/flights.md`.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao LangSmith lại tách tiến trình của Sidekick thành 3 traces riêng biệt thay vì gom chung thành một trace duy nhất.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 5 bài 98. Sau khi hoàn thành lập trình module `sidekick.py`, ta tiến hành thực nghiệm để kiểm chứng toàn bộ stack công nghệ hoạt động ổn định trên các tác vụ thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- **Mermaid Glitch - Lỗi render đồ thị:** Lỗi đứt gãy cú pháp render ảnh của Mermaid JS khi chuỗi khai báo tên node chứa ký tự đóng mở ngoặc vuông.
- **Multi-trace Telemetry - Truy vết đa phân đoạn:** Cách thức LangSmith ghi nhận nhật ký cuộc gọi API, trong đó mỗi lần gọi `.invoke()` hoặc `.ainvoke()` độc lập tạo ra một cây trace log riêng lẻ, ngay cả khi chúng chia sẻ chung một `thread_id` trong checkpointer.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline Tìm vé máy bay của Sidekick (Sidekick Flight Search Execution Pipeline):
1. Tiến trình chính gọi `await sidekick.run_turn(flight_task, flight_criteria)`.
2. Worker khởi chạy, tự tạo 4 nhiệm vụ trong kế hoạch (To-Do List).
3. Worker mở Chrome, truy cập thẳng Google Flights bằng URL query NLP: `https://www.google.com/travel/flights?q=...`
4. Trình duyệt tự tắt các popup/cookies quảng cáo, cào dữ liệu chuyến bay của các hãng.
5. So sánh, chọn top 3 chuyến bay tối ưu nhất và ghi file `/flights.md` trong sandbox.
6. Gặp công cụ `send_push_notification` -> Đồ thị tạm dừng, chuyển trạng thái sang `self.paused = True`, lưu State.
7. Con người gọi `await sidekick.resume()`.
8. Lệnh approve được gửi đi -> Đồ thị tiếp tục chạy node tools gửi Pushover về điện thoại.
9. Kết thúc Worker. Vòng lặp chuyển sang Evaluator đánh giá file `/flights.md` đối chiếu criteria -> Success -> END.

## 7. Techniques - Kỹ thuật sử dụng
- **Mermaid string replacement - Sửa chuỗi Mermaid:** Thay thế `.replace("[", " ").replace("]", " ")` trên mã đồ thị Mermaid trước khi gọi hàm vẽ.
- **Natural language URL query - Truy vấn URL bằng ngôn ngữ tự nhiên:** Thiết lập URL Google Flights truyền query trực tiếp theo tham số `q` để bỏ qua các bước click chuột chọn lịch và địa điểm phức tạp, tăng tốc độ chạy và giảm thiểu khả năng bị chặn robot.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [5_lab5.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/5_lab5.ipynb#L356-L360)
- **Purpose:** Khắc phục lỗi render đồ thị Mermaid và in kế hoạch của Sidekick.
- **Key logic & snippets:**
  - *Sửa lỗi vẽ đồ thị:*
    ```python
    from langchain_core.runnables.graph_mermaid import draw_mermaid_png
    from IPython.display import Image

    # Lấy chuỗi Mermaid và thay thế ký tự gây lỗi
    mm = sidekick.worker.get_graph().draw_mermaid().replace("[", " ").replace("]", " ")
    Image(draw_mermaid_png(mm, output_file_path="graph.png"))
    ```
    *Ghi chú:* Đoạn code giúp xuất thành công sơ đồ đồ thị Worker ra file `graph.png`.
  - *In tiến trình to-do list:*
    ```python
    for todo in sidekick.todos:
        print(f"[{todo['status']}] {todo['content']}")
    ```
    *Ghi chú:* Dữ liệu to-do được cập nhật động từ `TodoListMiddleware` sang thuộc tính của Sidekick.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Duyệt Google Flights qua URL query NLP (Khuyên dùng):**
  - *Pros (Ưu điểm):* Giảm thiểu 90% số lần click chuột và tương tác UI, tốc độ chạy cực kỳ nhanh, giảm thiểu nguy cơ bị Google chặn robot.
  - *Cons (Nhược điểm):* Phụ thuộc hoàn toàn vào giải thuật parse ngôn ngữ tự nhiên của Google Flights trên URL (có thể thay đổi cấu trúc URL trong tương lai).
  - *When to choose (Khi nào chọn):* Các ứng dụng du lịch tự động cần cào nhanh giá vé.
- **Để agent tự click chuột chọn điểm đi, điểm đến và lịch trên giao diện:**
  - *Pros (Ưu điểm):* Hoạt động độc lập không phụ thuộc vào cấu trúc URL query.
  - *Cons (Nhược điểm):* Agent rất dễ click nhầm phần tử hoặc bị kẹt ở ô chọn lịch, và dễ bị Google phát hiện bot chặn IP (captcha).
  - *When to choose (Khi nào chọn):* Các trang web du lịch khác không hỗ trợ parse tham số qua URL query.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Hàm render đồ thị `draw_mermaid_png` crash và báo lỗi cú pháp.
- **Root cause - Nguyên nhân gốc rễ:** Chuỗi sinh ra từ `.draw_mermaid()` chứa các ký tự `[` và `]` (được framework tự động sinh cho tên các middleware).
- **Symptom - Dấu hiệu:** Lỗi cú pháp ném ra từ Mermaid JS compiler.
- **Fix / prevention - Cách sửa/phòng tránh:** Bắt buộc phải replace hai ký tự này thành khoảng trắng trước khi truyền vào hàm vẽ.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Google Flights NLP Parsing URL:** URL của Google Flights hỗ trợ truyền query trực tiếp theo tham số `q` (ví dụ `https://www.google.com/travel/flights?q=flights from NYC to LON...`). Đây là một ví dụ tuyệt vời về **API-less integration (Tích hợp không dùng API)**, nơi lập trình viên tận dụng các tính năng sẵn có của web thay vì phải mua khóa API du lịch đắt đỏ.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Sửa lỗi render graph bằng cách loại bỏ ngoặc vuông.
2. Google Flights URL query NLP tối ưu hóa tiến trình duyệt web.
3. To-do list theo dõi trực tiếp qua thuộc tính `sidekick.todos`.
4. LangSmith chia telemetry thành 3 traces do ngắt HITL và Evaluator chạy ngoài.

### Self-check questions
1. Trình bày cách khắc phục lỗi render đồ thị Mermaid của Sidekick Worker.
2. Tại sao việc đưa NLP query vào URL Google Flights lại giúp ích cho agent?
3. LangSmith ghi nhận bao nhiêu traces khi chạy hoàn thành tác vụ flight search? Kể tên.

### Flashcards
- **Q:** Tên file kết quả tìm kiếm chuyến bay lưu trong sandbox là gì?
  **A:** `flights.md`.
- **Q:** Ký tự gây lỗi render đồ thị Mermaid của LangGraph trong Sidekick là gì?
  **A:** Ngoặc vuông `[` và `]`.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao LangSmith lại ghi nhận tiến trình chạy của Sidekick thành 3 traces riêng biệt thay vì 1 trace duy nhất, mặc dù chúng chạy chung thread_id?
  **A:** Đây là do thiết kế **Multi-turn invocation (Gọi nhiều lượt)** của hệ thống. Trong LangSmith, một trace mới được khởi tạo mỗi khi phương thức `.invoke()` hoặc `.ainvoke()` được gọi trên agent. Khi Sidekick chạy:
  1. Lượt đầu tiên: Lập trình viên gọi `.ainvoke()` truyền câu hỏi -> Sinh ra **Trace 1**. Khi gặp HITL, agent tạm dừng và thoát luồng, Trace 1 kết thúc ở trạng thái paused.
  2. Lượt thứ hai: Con người click approve, tiến trình gọi tiếp `.ainvoke()` truyền đối tượng `Command(resume=...)` -> Sinh ra **Trace 2**. Trace 2 tiếp tục thực thi các node tools còn lại và kết thúc.
  3. Lượt Evaluator: Sau khi worker xong, luồng chính gọi tiếp Evaluator LLM đánh giá -> Sinh ra **Trace 3** độc lập.
  Mặc dù dùng chung `thread_id` để chia sẻ bộ nhớ State trong checkpointer, nhưng về mặt hạ tầng mạng, đây là các request API riêng lẻ nên LangSmith ghi nhận thành 3 traces khác nhau.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 100. Day 5 - Build a Gradio UI for the Sidekick AI Agent and Finish the Project

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách xây dựng Gradio app, cấu hình styles, timer cập nhật plan, và thử nghiệm web chat UI)
- Slide: Đã dùng (Slide W4D5 trang 6 về thách thức cuối tuần)
- Code: Đã dùng (`app.py`, `styles.py` định nghĩa theme, css, js và cấu trúc Blocks, và notebook `5_lab5.ipynb` phần Gradio)
- Summary lịch sử: Đã dùng (Kế thừa bài 99 bối cảnh test Sidekick)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn bọc toàn bộ logic chạy của Sidekick vào giao diện Web UI chuyên nghiệp và trực quan sử dụng thư viện Gradio 6.
- Phân tích thay đổi trong Gradio 6: Tất cả các tham số mỹ thuật gồm `theme`, `css`, và `js` (được định nghĩa tập trung trong [styles.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/styles.py)) bắt buộc phải truyền trực tiếp vào phương thức kích hoạt `ui.launch()`, thay vì gán trong hàm khởi dựng `gr.Blocks()` như ở các phiên bản trước.
- Giải pháp cập nhật kế hoạch To-Do List theo thời gian thực (real-time): Sử dụng thành phần `gr.Timer(1)` để định kỳ thăm dò (poll) thuộc tính `sidekick.todos` mỗi 1 giây và render lại mã HTML. Thiết kế này giúp giải phóng (decouple) luồng hiển thị của panel kế hoạch, tránh hiện tượng giao diện bị khóa cứng (locked) ở trạng thái chờ (pending) trong suốt quá trình agent thực thi các tác vụ duyệt web/tìm kiếm dài.
- Cơ chế quản lý tài nguyên an toàn: Sử dụng `gr.State` kết hợp callback `delete_callback` để tự động dọn dẹp và đóng sạch sẽ các MCP sessions (bao gồm Chrome trình duyệt thật) khi người dùng đóng tab hoặc reset ứng dụng.
- Thách thức cuối tuần (End of week challenge): Tự tùy biến Sidekick thành tác nhân cá nhân (ví dụ: tự động hóa đăng nhập Expedia thông qua `request_human_help` để vượt qua captchas, và tự gán thêm các công cụ doanh nghiệp).

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu quy tắc truyền styles và JS của Gradio 6 để tránh hiện tượng nhấp nháy giao diện tối (dark flash) lúc khởi động.
  - Hiểu cách thức `gr.State` và callback giải phóng tài nguyên hoạt động trong quản lý vòng đời ứng dụng.
  - Hiểu lý do tại sao cập nhật giao diện thông qua `gr.Timer` lại ngăn chặn block thread.
- **Practical goals - mục tiêu thực hành:**
  - Lập trình thành công file [app.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/app.py) và [styles.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/styles.py).
  - Khởi chạy thành công web UI cục bộ bằng lệnh `uv run app.py` và tương tác duyệt web thật qua UI.
- **What learner should be able to explain - người học cần giải thích được:**
  - Cơ chế tự động dọn dẹp tài nguyên của `gr.State` khi phiên kết nối của người dùng bị ngắt.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 5 bài 99. Sau khi đã chạy thử nghiệm thành công Sidekick bằng các cell code trong notebook, bài học này là bước cuối cùng để đóng gói và xuất bản sản phẩm dưới dạng một ứng dụng Web UI thương mại hoàn chỉnh.

## 5. Core Theory - Lý thuyết cốt lõi
- **Gradio 6 Style Lifecycle - Vòng đời mỹ thuật Gradio 6:** Quy tắc gán giao diện mỹ thuật trong Gradio 6, yêu cầu truyền trực tiếp styles vào hàm `launch()`. Served via `head=JS` để đoạn script thực thi trước khi ứng dụng mount, triệt tiêu lỗi dark flash.
- **Asynchronous State Management - Quản lý trạng thái bất đồng bộ:** Cơ chế lưu trữ thông tin phiên của từng user trong đối tượng `gr.State`, đảm bảo các phiên duyệt web và MCP connections của nhiều người dùng khác nhau không bị lẫn lộn.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline Vận hành giao diện Gradio Sidekick (Gradio Sidekick UI Event Pipeline):
1. Người dùng mở trình duyệt -> Giao diện kích hoạt sự kiện `ui.load()` chạy hàm `setup` async.
2. Hàm `setup` khởi chạy MCP servers nền và trả về đối tượng `sidekick`, nút "Go!" chuyển sang trạng thái kích hoạt (interactive=True).
3. Người dùng nhập Request + Success criteria -> Click Go.
4. Chatbot node thực thi và Chrome trình duyệt thật bật lên. Giao diện timer `timer.tick()` mỗi 1 giây gọi `watch_todos` đọc `sidekick.todos` -> Render HTML trạng thái list lên bảng kế hoạch.
5. Gặp hành động nhạy cảm (gửi Pushover) -> Agent tạm dừng, UI hiển thị nút "Approve and continue".
6. Người dùng click Approve -> Gọi `sidekick.resume()` -> Ẩn nút Approve, agent tiếp tục chạy.
7. Agent kết thúc -> Chạy Evaluator chấm điểm -> In Verdict cuối cùng vào Chatbot -> END.

## 7. Techniques - Kỹ thuật sử dụng
- **Timer polling - Thăm dò qua Timer:** Cấu hình sự kiện `timer.tick` để cập nhật HTML giao diện to-do list độc lập với tiến trình của Chatbot, giữ cho UI luôn phản hồi nhanh.
- **Force light theme - Ép chế độ sáng:** Nhúng thẻ `<script>` trong `styles.py` để ghi đè tham số url theme của trình duyệt, cưỡng chế ứng dụng luôn chạy ở light mode nhằm đồng bộ màu sắc thương hiệu.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [app.py](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/app.py#L70-L104)
- **Purpose:** Xây dựng cấu trúc Blocks UI và liên kết các sự kiện tương tác.
- **Key logic & snippets:**
  - *Cấu hình Blocks và State:*
    ```python
    with gr.Blocks(title="Sidekick") as ui:
        gr.HTML(HEADER)
        # Khai báo State và callback tự động dọn dẹp
        sidekick = gr.State(delete_callback=free_resources)

        with gr.Row():
            chatbot = gr.Chatbot(label="Sidekick", height=320, scale=3, elem_id="chat")
            with gr.Column(scale=1):
                todos_panel = gr.HTML(render_todos([]), elem_id="plan-panel")
    ```
    *Ghi chú:* `delete_callback=free_resources` đảm bảo khi user đóng tab, hàm `free_resources` sẽ gọi `sidekick.cleanup()` để tắt Chrome và MCP servers.
  - *Cấu hình Timer và Trigger click:*
    ```python
        timer = gr.Timer(1)

        # Chạy setup khi ứng dụng load
        ui.load(setup, [], [sidekick, go_button])
        # Poll to-do list mỗi 1 giây
        timer.tick(watch_todos, [sidekick], [todos_panel], show_progress="hidden")
        # Gọi xử lý tin nhắn
        go_button.click(process_message, [sidekick, message, success_criteria, chatbot],
                        [chatbot, approve_button, sidekick])
    ```
    *Ghi chú:* Tách biệt luồng update `todos_panel` giúp tránh lỗi khóa cứng panel khi Chatbot đang xử lý tác vụ IO chậm.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Cập nhật kế hoạch live qua gr.Timer (Khuyên dùng):**
  - *Pros (Ưu điểm):* DX (Developer Experience) tuyệt vời, người dùng quan sát được chính xác agent đang làm gì (đang search, đang so sánh, đang ghi file) theo thời gian thực; tránh bị block luồng UI.
  - *Cons (Nhược điểm):* Tạo thêm các cuộc gọi poll nhẹ định kỳ mỗi giây xuống backend.
  - *When to choose (Khi nào chọn):* Các tác nhân có thời gian thực thi dài (long-running) và cần hiển thị tiến độ rõ ràng.
- **Trả về danh sách kế hoạch sau khi agent đã hoàn tất toàn bộ lượt chạy:**
  - *Pros (Ưu điểm):* Code cực kỳ đơn giản, không cần cấu hình timer hoặc hàm poll phụ.
  - *Cons (Nhược điểm):* Người dùng phải chờ đợi trong im lặng (black box), không biết agent đang chạy hay đã bị treo.
  - *When to choose (Khi nào chọn):* Các agent thực thi nhanh dưới 5 giây.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** To-do list không tự động cập nhật trong lúc agent đang chạy và giao diện bị đơ.
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên cấu hình `todos_panel` làm output trực tiếp của sự kiện click nút Go, khiến Gradio khóa cứng toàn bộ panel này cho đến khi hàm xử lý click hoàn thành và trả kết quả cuối cùng.
- **Symptom - Dấu hiệu:** Bảng kế hoạch hoàn toàn trống trơn trong lúc agent chạy, và chỉ hiển thị đầy đủ sau khi agent đã xong việc.
- **Fix / prevention - Cách sửa/phòng tránh:** Loại bỏ hoàn toàn `todos_panel` khỏi danh sách outputs của sự kiện click Go. Chỉ cho phép cập nhật panel này thông qua hàm `watch_todos` của sự kiện `timer.tick()`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Gradio 6 State Cleanup Callbacks:** Trong Gradio 6, class `gr.State` giới thiệu tham số `delete_callback`. Đây là một cải tiến quan trọng giúp giải quyết triệt để lỗi tràn tài nguyên hệ thống (resource leak) của các ứng dụng AI. Khi người dùng đóng tab trình duyệt, Gradio tự động kích hoạt callback này ở backend để lập trình viên tắt các tiến trình con (như Node.js stdio servers) đang chạy ngầm.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Gradio 6 yêu cầu truyền `theme`, `css`, `js` vào phương thức `launch()`.
2. `gr.Timer` cập nhật to-do list độc lập để tránh bị treo giao diện.
3. `gr.State` tự động gọi callback dọn dẹp MCP session nền.
4. Thách thức cuối tuần: tùy biến Sidekick thành trợ lý cá nhân bằng cách viết prompt và tools riêng.

### Self-check questions
1. Tại sao cấu hình styles trong Gradio 6 lại khác biệt so với phiên bản cũ?
2. Nêu vai trò của `gr.State(delete_callback=...)` trong ứng dụng Sidekick.
3. Giải thích tác dụng của đoạn mã JS gán trong `styles.py`.

### Flashcards
- **Q:** Hàm dùng để khởi động ứng dụng Gradio web UI là gì?
  **A:** `ui.launch()`.
- **Q:** Thành phần dùng để kích hoạt cập nhật định kỳ mỗi giây trong Gradio là gì?
  **A:** `gr.Timer(1)`.

### Interview Q&A nếu phù hợp
- **Q:** Hãy giải thích cách thức phối hợp giữa `gr.State` và `delete_callback` để dọn dẹp trình duyệt Chrome chạy ngầm khi người dùng tắt trình duyệt Web UI.
  **A:** Trong Sidekick, trình duyệt Chrome headed và Filesystem được khởi chạy dưới dạng các tiến trình Node.js stdio độc lập (stdio subprocesses) và được quản lý bởi class `McpSessions`. Khi người dùng truy cập giao diện web, một đối tượng `Sidekick` mới được tạo và lưu trữ trong `gr.State(delete_callback=free_resources)`. Đối tượng State này liên kết chặt chẽ với phiên làm việc (session) của trình duyệt người dùng. Khi người dùng đóng tab hoặc tải lại trang, phiên kết nối Web Socket giữa UI và Gradio server bị ngắt. Gradio phát hiện sự kiện này và tự động gọi hàm callback `free_resources(sidekick)` được cấu hình sẵn. Hàm này sẽ kích hoạt `sidekick.cleanup()`, từ đó gọi `sessions.stop()` để phát sự kiện dừng tiến trình nền, giải phóng stack kết nối và tắt Chrome trình duyệt thật một cách an toàn, ngăn chặn hoàn toàn lỗi tràn RAM và tiến trình mồ côi (zombie processes) trên máy chủ.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.
