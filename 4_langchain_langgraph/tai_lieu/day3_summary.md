# 84. Day 3 - Intro to LangChain create_agent - The Easy Way to Build AI Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Giới thiệu hàm wizard create_agent ở Layer 3 và triết lý thiết kế)
- Slide: Đã dùng (Slide W4D3 trang 1-4 recap 4 layers và định nghĩa create_agent)
- Code: Đã dùng (`3_lab3.ipynb` phần imports ban đầu)
- Summary lịch sử: Đã dùng (Liên kết bối cảnh từ day1_summary.md và day2_summary.md)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học đánh dấu bước chuyển dịch lên Layer 3 - Agent Layer trong hệ sinh thái LangChain bằng việc sử dụng hàm tiện ích `create_agent`.
- `create_agent` đóng vai trò như một "wizard" (trình cài đặt tự động), bọc toàn bộ quy trình cấu hình và biên dịch đồ thị trạng thái LangGraph phức tạp của ngày hôm trước vào một cuộc gọi hàm duy nhất.
- Trọng tâm lý thuyết làm rõ sự đánh đổi thiết kế (convenience vs control trade-off): Lập trình viên nhường quyền kiểm soát cấu trúc đồ thị chi tiết cho framework để đổi lấy sự tiện lợi tối đa, viết code ngắn gọn và dễ bảo trì hơn.
- Hàm wizard cung cấp đầy đủ các tính năng nâng cao đi kèm (batteries included) như: quản lý bộ nhớ (checkpointer), ép định dạng đầu ra (structured output), trình trung gian (middleware), và giao thức kết nối công cụ Model Context Protocol (MCP).
- Giới thiệu các công cụ phục vụ tự động hóa trình duyệt ở phần thực hành tiếp theo: Node.js và Microsoft Playwright.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Định vị vị thế của Layer 3 (Agent) so với Layer 2 (Orchestration) và Layer 1 (Building Blocks).
  - Hiểu sâu sắc nguyên lý đánh đổi giữa tính tiện lợi (convenience) và khả năng kiểm soát (control) trong thiết kế hệ thống agent.
  - Nắm được các tham số đầu vào và khả năng tích hợp của hàm `create_agent`.
- **Practical goals - mục tiêu thực hành:**
  - Nắm rõ cách chuẩn bị môi trường và cấu hình các thành phần bổ trợ cho `create_agent`.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc chuyển lên sử dụng `create_agent` lại giúp giảm thiểu lượng code đáng kể so với viết graph thủ công.

## 4. Previous Context - Liên hệ với bài trước
Ở Day 2, chúng ta đã phải tự thiết lập State, khởi tạo builder, thêm nodes, khai báo edges, cấu hình conditional edges và compile đồ thị LangGraph thủ công. Day 3 đơn giản hóa toàn bộ quy trình đó bằng một hàm duy nhất để framework tự động dựng graph ngầm phía dưới.

## 5. Core Theory - Lý thuyết cốt lõi
- **Layer 3 (Agent Layer) - Tầng tác nhân:** Tầng cung cấp sẵn các vòng lặp tác nhân tiêu chuẩn (prebuilt agent loops), lập trình viên chỉ cần cung cấp mô hình, công cụ và câu lệnh hệ thống (system prompt).
- **create_agent:** Hàm tiện ích cấp cao trong LangChain giúp đóng gói quy trình khởi tạo đồ thị LangGraph mà không cần lập trình đồ thị chi tiết.
- **Convenience vs Control trade-off - Đánh đổi giữa tiện lợi và kiểm soát:** Nguyên lý thiết kế: Tầng cao hơn mang lại sự tiện lợi, ít code, nhưng giảm khả năng can thiệp cấu trúc luồng đi; tầng thấp hơn mang lại toàn quyền kiểm soát nhưng tốn nhiều code và công cấu hình.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình biên dịch tự động của Wizard (Wizard-based compilation pipeline):
1. Nhận các tham số cấu hình: model string, danh sách tools, system prompt, checkpointer, response_format, middleware.
2. Tự động phân tích model string để nạp lớp wrapper mô hình phù hợp (ví dụ: `ChatOpenAI`).
3. Khởi tạo cấu trúc `StateGraph` với State class mặc định quản lý danh sách tin nhắn hội thoại.
4. Tự động thêm chatbot node, tools node (sử dụng `ToolNode` dựng sẵn) và nối conditional edges (sử dụng router `tools_condition`).
5. Compile đồ thị trạng thái tích hợp checkpointer (nếu có) và trả về đối tượng đồ thị sẵn sàng thực thi.

## 7. Techniques - Kỹ thuật sử dụng
Không có kỹ thuật lập trình cụ thể được giới thiệu trong transcript lý thuyết bài 84.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/3_lab3.ipynb#L16-L34)
- **Purpose:** Khai báo import hàm wizard `create_agent`.
- **Key logic & snippet:**
  ```python
  # Nạp hàm tiện ích bọc agent loop của LangChain
  from langchain.agents import create_agent
  ```
  *Ghi chú:* Hàm này là trung tâm của mọi bài thực hành trong Day 3, giúp cấu hình agent tự động chỉ trong một dòng code.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng `create_agent` (Layer 3 - Agent):**
  - *Pros (Ưu điểm):* Viết cực kỳ ít code, nhanh chóng, tự cấu hình chuẩn các nodes/edges, dễ bảo trì và đọc hiểu.
  - *Cons (Nhược điểm):* Bị bó buộc trong cấu trúc graph bọc sẵn, khó tùy biến luồng rẽ nhánh phức tạp hoặc đa agent (multi-agent).
  - *When to choose (Khi nào chọn):* Các ứng dụng chatbot có gọi tool tiêu chuẩn, cần đưa sản phẩm ra thị trường nhanh (MVP).
- **Tự lập trình StateGraph thủ công (Layer 2 - Orchestration):**
  - *Pros (Ưu điểm):* Toàn quyền cấu hình State, tự do thiết lập mọi node, cạnh nối và logic định tuyến.
  - *Cons (Nhược điểm):* Code dài, tốn thời gian, dễ gặp lỗi đứt gãy luồng đi hoặc lặp vô hạn.
  - *When to choose (Khi nào chọn):* Các kiến trúc đồ thị phức tạp, đa mô hình tương tác phi tuyến tính, hoặc tích hợp kiểm duyệt an ninh chuyên sâu.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Cố gắng tùy biến các logic rẽ nhánh phức tạp phi tiêu chuẩn bằng cách hack hàm `create_agent`.
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên muốn có sự tiện lợi của Layer 3 nhưng lại đòi hỏi khả năng kiểm soát tuyệt đối của Layer 2.
- **Symptom - Dấu hiệu:** Code trở nên chắp vá, sử dụng nhiều hàm ẩn (internal/private methods) của framework và dễ đổ vỡ khi nâng cấp thư viện.
- **Fix / prevention - Cách sửa/phòng tránh:** Đánh giá kỹ yêu cầu hệ thống ngay từ đầu: nếu agent cần cấu hình luồng đi đặc thù, hãy chuyển ngay xuống viết đồ thị thủ công bằng LangGraph ở Layer 2.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Wizard Pattern in SDK Design:** Việc thiết kế các hàm "wizard" bọc các cấu trúc phức tạp bên dưới (như đồ thị LangGraph) là một mẫu thiết kế phổ biến trong các thư viện phần mềm (SDKs). Nó giúp hạ thấp rào cản gia nhập (learning curve) cho lập trình viên mới bắt đầu trước khi họ cần đi sâu xuống các tầng dưới.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `create_agent` thuộc Layer 3 (Agent) của LangChain.
2. Nó bọc một đồ thị LangGraph chuẩn bên dưới.
3. Sử dụng `create_agent` giúp giảm lượng code cần viết nhưng hạn chế khả năng tùy biến đồ thị.
4. Framework hỗ trợ sẵn (batteries included) memory, structured outputs, middleware và MCP.

### Self-check questions
1. Hàm `create_agent` giúp đơn giản hóa những bước lập trình nào của đồ thị LangGraph?
2. Hãy giải thích nguyên lý đánh đổi convenience vs control khi chuyển đổi từ Layer 2 lên Layer 3.
3. Hàm `create_agent` tự động sinh ra đồ thị loại gì bên dưới?

### Flashcards
- **Q:** Hàm wizard dùng để tự tạo agent loop trong LangChain là gì?
  **A:** `create_agent`.
- **Q:** Triết lý thiết kế của Layer 3 (create_agent) tập trung vào yếu tố nào?
  **A:** Tiện lợi (Convenience) và giảm thiểu code.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao LangChain lại phát triển Layer 3 (`create_agent`) khi đã có Layer 2 (`langgraph`) rất mạnh mẽ?
  **A:** LangChain phát triển `create_agent` nhằm tối ưu hóa trải nghiệm nhà phát triển (Developer Experience - DX). Trong phần lớn các bài toán thực tế, lập trình viên chỉ cần một vòng lặp gọi tool (tool loop) cơ bản và không muốn mất thời gian khai báo lặp đi lặp lại các node, các cạnh và cấu hình conditional edges. `create_agent` sinh ra để tự động hóa 90% các tác vụ cấu hình tiêu chuẩn này, giúp lập trình viên tập trung 100% vào logic nghiệp vụ của prompt và các công cụ bổ trợ.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 85. Day 3 - Build a Simple Agent with LangChain create_agent and Tools

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách lập trình chatbot thô, bind tools, chạy invoke/ainvoke và render đồ thị)
- Slide: Đã dùng (Slide W4D3 trang 4-5 giới thiệu các tính năng của create_agent)
- Code: Đã dùng (`3_lab3.ipynb` các phần cell Part 1 và Part 2)
- Summary lịch sử: Đã dùng (Bài 84 giới thiệu create_agent)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài thực hành hướng dẫn xây dựng tác nhân chatbot đơn giản nhất bằng hàm tiện ích `create_agent`.
- Làm rõ cú pháp khai báo mô hình qua chuỗi định dạng `"provider:model_name"` (ví dụ: `"openai:gpt-5.4-mini"`). Dấu hai chấm `:` đóng vai trò phân tách chuẩn trong LangChain.
- Giới thiệu phương thức thực thi đồng bộ `.invoke()` và async twin của nó `.ainvoke()`. Async coroutine cho phép agent hoạt động không block luồng chính khi chờ đợi các tác vụ IO chậm của bên thứ ba.
- Thực hiện tích hợp công cụ qua tham số `tools` nhận danh sách các Python functions được gán decorator `@tool` (ví dụ `get_weather`, `get_population`).
- Trực quan hóa cấu trúc đồ thị bằng phương thức `agent.get_graph().draw_mermaid_png()`. Sơ đồ Mermaid kết xuất hiển thị rõ ràng chu trình lặp chatbot-tool-router y hệt đồ thị LangGraph được thiết kế thủ công ở Day 2.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cách nạp factory wrapper tự động của `create_agent`.
  - Hiểu rõ lý do và cú pháp sử dụng async `.ainvoke()` trong lập trình agent.
  - Thấy rõ bản chất đồ thị LangGraph bọc ngầm phía sau hàm `create_agent`.
- **Practical goals - mục tiêu thực hành:**
  - Khai báo và thực thi thành công chatbot thô.
  - Liên kết được danh sách công cụ tự định nghĩa vào agent.
  - Render được sơ đồ đồ thị Mermaid của agent trong Jupyter Notebook.
- **What learner should be able to explain - người học cần giải thích được:**
  - Quy ước ký tự phân tách provider và model trong LangChain và cách vẽ sơ đồ Mermaid của agent.

## 4. Previous Context - Liên hệ với bài trước
Chuyển đổi từ code thủ công StateGraph dài dòng sang một dòng khởi tạo tinh gọn của wizard.

## 5. Core Theory - Lý thuyết cốt lõi
- **provider:model_name:** Quy ước định dạng chuỗi nạp mô hình trong LangChain `create_agent`, giúp framework tự động phát hiện và bọc đúng lớp Chat model của nhà cung cấp.
- **ainvoke - gọi bất đồng bộ:** Phiên bản async của phương thức `invoke`, trả về một coroutine cần gọi `await`, thích hợp cho các tác vụ IO-bound của agent.
- **get_graph().draw_mermaid_png():** Phương thức giúp trích xuất và vẽ trực quan đồ thị trạng thái đang vận hành ngầm của agent dưới dạng ảnh PNG thông qua Mermaid JS.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi và chạy công cụ tự động của Agent (Agent compilation & call workflow):
1. Đồ thị bắt đầu tại điểm `START` -> Chuyển trực tiếp tới node chatbot (đại diện cho mô hình LLM).
2. chatbot node gọi mô hình với lịch sử tin nhắn và các mô tả công cụ (tools schema) được gán sẵn.
3. Điểm rẽ nhánh điều kiện `tools_condition` kiểm tra kết quả:
   - Nếu có yêu cầu gọi tool (có `tool_calls`): Rẽ sang node `tools` thực thi code Python -> Quay ngược lại node chatbot.
   - Nếu hoàn thành câu trả lời (không có `tool_calls`): Rẽ sang `END` kết thúc đồ thị.

## 7. Techniques - Kỹ thuật sử dụng
- **Async await coroutine execution - Thực thi coroutine bất đồng bộ:** Sử dụng cú pháp `await agent.ainvoke()` trong các môi trường hỗ trợ async để chạy tác nhân song song mà không block tiến trình chính.
- **Mermaid graph rendering - Render đồ thị Mermaid:** Gọi lệnh `display(Image(agent.get_graph().draw_mermaid_png()))` để kiểm nghiệm cấu trúc graph tự sinh của agent.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/3_lab3.ipynb#L41-L148)
- **Purpose:** Khởi tạo agent cơ bản, chạy async, bind tools và render đồ thị.
- **Key logic & snippets:**
  - *Tác nhân tối giản chạy async:*
    ```python
    # Khai báo agent tối giản không dùng tools
    agent = create_agent(
        model="openai:gpt-5.4-mini",
        system_prompt="You are a helpful assistant who answers concisely.",
    )
    # Thực thi bất đồng bộ bằng ainvoke và await
    result = await agent.ainvoke({"messages": [{"role": "user", "content": "What is the Model Context Protocol, in two sentences?"}]})
    print(result["messages"][-1].content)
    ```
    *Ghi chú:* Định dạng mô hình sử dụng dấu hai chấm (`openai:gpt-5.4-mini`).
  - *Tác nhân tích hợp custom tools:*
    ```python
    @tool
    def get_weather(city: str) -> str:
        """Return today's weather for a city."""
        pretend = {"London": "rainy, 14 degrees", "Rome": "sunny, 27 degrees"}
        return pretend.get(city, "clear, 20 degrees")

    @tool
    def get_population(city: str) -> str:
        """Return the population of a city."""
        pretend = {"London": "8.9 million", "Rome": "2.8 million"}
        return pretend.get(city, "unknown")

    # Nạp danh sách tools vào create_agent
    agent_with_tools = create_agent(
        model="openai:gpt-5.4-mini",
        tools=[get_weather, get_population],
        system_prompt="You are a travel assistant. Use your tools to answer questions about cities.",
    )
    ```
    *Ghi chú:* Định nghĩa tool bằng `@tool` giống như Day 1. Chỉ cần truyền danh sách này vào hàm wizard, vòng lặp công cụ sẽ tự vận hành.
  - *Render đồ thị Mermaid:*
    ```python
    # Vẽ sơ đồ đồ thị tự sinh bên dưới create_agent
    display(Image(agent_with_tools.get_graph().draw_mermaid_png()))
    ```
    *Ghi chú:* Đoạn code render đồ thị LangGraph được framework biên dịch ngầm bên dưới, hiển thị rõ ràng chatbot node, tools node và conditional loop rẽ nhánh.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng chuỗi định dạng "provider:model":**
  - *Pros (Ưu điểm):* Code cực kỳ gọn gàng, sạch sẽ, không cần import các class mô hình riêng lẻ.
  - *Cons (Nhược điểm):* Giới hạn khả năng cấu hình chi tiết các tham số của mô hình (như `temperature`, `max_tokens`) trực tiếp từ chuỗi ký tự.
  - *When to choose (Khi nào chọn):* Các tác nhân chatbot tiêu chuẩn sử dụng tham số mô hình mặc định.
- **Khởi tạo đối tượng ChatOpenAI thủ công và truyền vào tham số model:**
  - *Pros (Ưu điểm):* Cho phép cấu hình chi tiết mọi hyper-parameters của LLM (như `temperature=0`, `streaming=True`, v.v.).
  - *Cons (Nhược điểm):* Code dài dòng hơn, yêu cầu thêm dòng import class.
  - *When to choose (Khi nào chọn):* Các tác nhân cần kiểm soát chặt chẽ độ sáng tạo hoặc giới hạn token đầu ra.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Sử dụng dấu gạch chéo `/` thay cho dấu hai chấm `:` khi khai báo mô hình (ví dụ `"openai/gpt-4"`).
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên quen viết cú pháp của OpenRouter, LiteLLM hoặc các thư viện ngoài.
- **Symptom - Dấu hiệu:** Chương trình crash ngay khi khởi chạy `create_agent` kèm thông báo lỗi không tìm thấy mô hình hoặc lỗi định dạng.
- **Fix / prevention - Cách sửa/phòng tránh:** Ghi nhớ quy tắc phân tách chuẩn của LangChain là dùng dấu hai chấm (ví dụ `"openai:gpt-5.4-mini"`).

## 11. Knowledge Extension - Kiến thức mở rộng
- **init_chat_model factory method:** Dưới hạ tầng của LangChain, chuỗi ký tự `"provider:model"` được phân tích thông qua một phương thức nhà máy gọi là `init_chat_model()`, nó tự động ánh xạ chuỗi provider sang class tương ứng (ví dụ `"openai"` map sang `ChatOpenAI`) giúp đơn giản hóa việc nạp mô hình đa nhà cung cấp.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Cấu hình mô hình trong `create_agent` theo định dạng `provider:model_name`.
2. `ainvoke` hoạt động bất đồng bộ, trả về coroutine cần gọi `await`.
3. Truyền trực tiếp các hàm Python `@tool` vào danh sách `tools`.
4. Gọi `agent.get_graph().draw_mermaid_png()` để xem sơ đồ đồ thị LangGraph bên dưới.

### Self-check questions
1. Ký tự phân tách provider và model trong LangChain là gì? Cho ví dụ.
2. Trình bày sự giống và khác nhau giữa `invoke` và `ainvoke`.
3. Làm thế nào để trực quan hóa đồ thị được tạo ngầm bởi `create_agent`?

### Flashcards
- **Q:** Tên hàm async để thực thi agent trong LangChain là gì?
  **A:** `ainvoke`.
- **Q:** create_agent thực chất là một lớp bọc tiện ích cho thư viện nào?
  **A:** LangGraph (`langgraph`).

### Interview Q&A nếu phù hợp
- **Q:** Tại sao khi lập trình agent có kết nối API ngoài hoặc gọi LLM, ta nên sử dụng các phương thức async (`ainvoke`, `await`) thay vì đồng bộ (`invoke`)?
  **A:** Các tác vụ của agent (gọi LLM, chạy tool tìm kiếm, cào web) là các tác vụ IO-bound (phụ thuộc vào tốc độ phản hồi mạng và tài nguyên bên ngoài). Nếu sử dụng phương thức đồng bộ `invoke`, luồng chạy chính của Python sẽ bị khóa cứng (blocked) cho đến khi tác vụ hoàn thành, ngăn cản việc phục vụ các yêu cầu khác. Sử dụng `ainvoke` kết hợp với `await` giải phóng luồng chạy chính của tiến trình Python trong thời gian chờ đợi phản hồi IO, giúp hệ thống chạy song song được nhiều request cùng lúc, cải thiện đáng kể hiệu năng xử lý đồng thời (concurrency).

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 86. Day 3 - Agent Memory, Structured Outputs and Middleware in LangChain

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Chi tiết cấu hình memory saver, structured outputs và custom middleware bọc tool call)
- Slide: Đã dùng (Slide W4D3 trang 5 recap các tính năng nâng cao)
- Code: Đã dùng (`3_lab3.ipynb` các phần cell Part 3, Part 4, và Part 5)
- Summary lịch sử: Đã dùng (Bài 85 bối cảnh chatbot có tools)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài thực hành hướng dẫn cấu hình ba tính năng cấp cao cho tác nhân `create_agent`: Memory (ghi nhớ), Structured Outputs (đầu ra cấu trúc), và Middleware (trình trung gian).
- Kích hoạt memory dễ dàng bằng cách truyền checkpointer `MemorySaver()` vào tham số `checkpointer`. Bản ghi snapshot State được duy trì qua các lượt invoke nhờ truyền config chứa `thread_id` cố định.
- Triển khai structured output bằng cách truyền lớp Pydantic `BaseModel` vào tham số `response_format`. Câu trả lời của agent tự động phân tích cú pháp và bọc gọn trong thuộc tính `structured_response` của kết quả trả về.
- Xây dựng custom middleware can thiệp vòng lặp agent. Sử dụng decorator `@wrap_tool_call` để bọc mã giám sát quanh các lượt gọi tool, ghi log hoặc chặn cuộc gọi trước khi cho phép chạy thực tế.
- Giới thiệu các loại middleware có sẵn: tóm tắt hội thoại (summarization), che giấu thông tin nhạy cảm (PII), thử lại (retry), giới hạn cuộc gọi (call-limit), và chờ phê duyệt thủ công (human-in-the-loop).

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm được cách thức `create_agent` quản lý checkpointer nội bộ.
  - Hiểu cách thức cấu hình và đọc kết quả Pydantic qua thuộc tính `structured_response`.
  - Hiểu sâu sắc cơ chế hoạt động của middleware bọc công cụ thông qua decorator `@wrap_tool_call`.
- **Practical goals - mục tiêu thực hành:**
  - Lập trình tác nhân lưu bộ nhớ hội thoại.
  - Ép kiểu phản hồi của tác nhân thành object Pydantic có cấu trúc cụ thể.
  - Viết custom middleware giám sát và ghi log các cuộc gọi công cụ.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao middleware cung cấp cơ chế hooks tách biệt (decoupled hooks) sạch sẽ hơn so với nhúng mã giám sát trực tiếp vào code của công cụ.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 3 bài 85. Từ một tác nhân thô sơ, ta nâng cấp tính năng thông qua các đối số bổ sung của hàm wizard mà không cần tự khai báo biến State phụ hay gán reducer thủ công.

## 5. Core Theory - Lý thuyết cốt lõi
- **response_format:** Tham số nhận class Pydantic định nghĩa sẵn cấu trúc dữ liệu để ép agent trả về thông tin dưới dạng object sạch sẽ thay vì văn bản thô.
- **Middleware - Trình trung gian:** Cơ chế cho phép chèn mã Python chạy tại các mốc cố định trong vòng lặp agent (trước/sau khi gọi LLM, quanh tool call).
- **@wrap_tool_call:** Decorator của LangChain dùng để khai báo một hàm middleware bọc quanh các tool calls. Nó nhận đối số `request` (yêu cầu gọi tool) và `handler` (hàm tiếp tục chạy).

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline thực thi của Middleware bọc Tool Call (Middleware Tool Call Wrapping Pipeline):
1. chatbot node phát hiện yêu cầu gọi tool và gửi request sang node tools.
2. Trước khi tool thực thi, luồng chạy bị chặn lại bởi middleware hook `@wrap_tool_call`.
3. Custom middleware chạy code tùy biến (ví dụ: log thông tin, kiểm tra block list, v.v.).
4. Middleware gọi `handler(request)` để chuyển tiếp yêu cầu thực thi cho tool.
5. Tool thực thi cục bộ và trả về kết quả cho chatbot node tiếp tục xử lý.

## 7. Techniques - Kỹ thuật sử dụng
- **Structured response parsing - Trích xuất phản hồi có cấu trúc:** Đọc thuộc tính `structured_response` trong dictionary kết quả trả về để lấy ra đối tượng Pydantic: `result["structured_response"]`.
- **Tool call interception - Đánh chặn cuộc gọi công cụ:** Sử dụng decorator `@wrap_tool_call` để trích xuất thông số gọi tool (tool name, arguments) phục vụ ghi log hoặc kiểm duyệt an ninh.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/3_lab3.ipynb#L147-L248)
- **Purpose:** Lập trình agent có memory, agent xuất structured output Pydantic, và viết custom middleware.
- **Key logic & snippets:**
  - *Tác nhân lưu bộ nhớ hội thoại (Memory Agent):*
    ```python
    from langgraph.checkpoint.memory import MemorySaver

    memory_agent = create_agent(
        model="openai:gpt-5.4-mini",
        tools=[get_weather],
        checkpointer=MemorySaver(), # Truyền checkpointer lưu RAM
    )
    config = {"configurable": {"thread_id": "trip-planning"}}
    # Lần invoke thứ 1 ghi nhận bối cảnh đi London
    memory_agent.invoke({"messages": [{"role": "user", "content": "I am planning a trip to London."}]}, config=config)
    # Lần invoke thứ 2 truy vấn thời tiết dựa trên bối cảnh cũ
    result = memory_agent.invoke({"messages": [{"role": "user", "content": "What is the weather like where I am going?"}]}, config=config)
    print(result["messages"][-1].content)
    ```
    *Ghi chú:* Checkpointer tự động nạp lịch sử tin nhắn của `thread_id` tương ứng vào State trước khi chạy.
  - *Tác nhân xuất phản hồi cấu trúc Pydantic (Structured Output Agent):*
    ```python
    class CityReport(BaseModel):
        city: str = Field(description="The city name")
        weather: str = Field(description="A short weather description")
        population: str = Field(description="The population")

    report_agent = create_agent(
        model="openai:gpt-5.4-mini",
        tools=[get_weather, get_population],
        response_format=CityReport, # Chỉ định class Pydantic làm khuôn mẫu
    )
    result = report_agent.invoke({"messages": [{"role": "user", "content": "Give me a report on London."}]})
    report = result["structured_response"] # Lấy đối tượng Pydantic sạch
    print(report.weather)
    ```
    *Ghi chú:* Kết quả của mô hình được tự động parse thành object `CityReport`, loại bỏ hoàn toàn các ký tự văn bản thừa của LLM.
  - *Custom Middleware bọc Tool Call:*
    ```python
    from langchain.agents.middleware import wrap_tool_call

    @wrap_tool_call
    def log_tool_calls(request, handler):
        call = request.tool_call
        # In logs thông tin tool name và đối số trước khi chạy
        print(f"  [middleware] calling {call['name']} with {call['args']}")
        return handler(request) # Gọi handler để thực thi tool thực tế

    watched_agent = create_agent(
        model="openai:gpt-5.4-mini",
        tools=[get_weather, get_population],
        middleware=[log_tool_calls], # Khai báo middleware dạng list
    )
    ```
    *Ghi chú:* Mỗi lần agent quyết định gọi tool, hàm `log_tool_calls` sẽ bị chặn lại trước, in ra logs rồi mới gọi `handler(request)` để thực thi tool thực tế.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng custom middleware bọc tool call:**
  - *Pros (Ưu điểm):* Code tập trung (tái sử dụng cho mọi tool), tách biệt rõ ràng logic kiểm duyệt với logic lõi của tool (tuân thủ nguyên tắc DRY).
  - *Cons (Nhược điểm):* Tạo thêm một lớp trung gian trong pipeline gọi tool, yêu cầu hiểu sâu về API middleware của framework.
  - *When to choose (Khi nào chọn):* Các logic chung áp dụng đồng loạt như ghi logs, giới hạn tần suất gọi (rate limit), che giấu dữ liệu nhạy cảm hoặc kiểm duyệt an ninh.
- **Nhúng trực tiếp logic kiểm duyệt vào code của từng tool:**
  - *Pros (Ưu điểm):* Đơn giản cho các tool đơn lẻ, không cần cấu hình middleware phức tạp.
  - *Cons (Nhược điểm):* Trùng lặp code nếu nhiều tool đều cần chung logic giám sát, làm loãng mã nguồn nghiệp vụ chính của công cụ.
  - *When to choose (Khi nào chọn):* Logic kiểm duyệt chỉ áp dụng duy nhất cho một công cụ cụ thể và không thể chia sẻ.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Lập trình viên đọc nhầm trường khi sử dụng `response_format`.
- **Root cause - Nguyên nhân gốc rễ:** Quên đọc câu trả lời từ tin nhắn cuối cùng `result["messages"][-1].content` theo cách truyền thống.
- **Symptom - Dấu hiệu:** Kết quả tin nhắn cuối trống hoặc trả về JSON thô chưa parse, gây crash logic xử lý tiếp theo.
- **Fix / prevention - Cách sửa/phòng tránh:** Khi sử dụng `response_format`, phải trích xuất đối tượng Pydantic đã parse sạch sẽ qua thuộc tính `result["structured_response"]`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Chain of Responsibility Pattern:** Giao diện middleware của LangChain được thiết kế dựa trên mẫu chuỗi trách nhiệm. Lập trình viên có thể xếp chồng nhiều middleware tuần tự trong list (ví dụ: logger -> PII filter -> tool execution), mỗi middleware có quyền quyết định chuyển tiếp cuộc gọi sang middleware tiếp theo hay dừng luồng và trả về kết quả ngay.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `checkpointer=MemorySaver()` giúp duy trì bộ nhớ qua `thread_id` trong config.
2. `response_format` nhận class Pydantic và xuất kết quả tại `structured_response`.
3. Custom middleware bọc tool call khai báo qua decorator `@wrap_tool_call`.
4. Tham số `middleware` nhận danh sách các middleware tuần tự.

### Self-check questions
1. Làm thế nào để lấy ra kết quả dạng đối tượng Pydantic sau khi cấu hình structured output cho agent?
2. Hàm middleware bọc tool call nhận các tham số đầu vào nào?
3. Kể tên ba loại middleware dựng sẵn được LangChain hỗ trợ.

### Flashcards
- **Q:** Kết quả parse Pydantic của agent lưu ở key nào của dictionary trả về?
  **A:** `structured_response`.
- **Q:** Decorator nào dùng để khai báo middleware bọc tool call?
  **A:** `@wrap_tool_call`.

### Interview Q&A nếu phù hợp
- **Q:** Làm thế nào để sử dụng custom middleware làm công cụ kiểm duyệt an ninh (guardrail) chặn agent truy cập các website bị cấm?
  **A:** Khai báo một hàm middleware với decorator `@wrap_tool_call` nhận đối số `request` và `handler`. Trong hàm này, ta phân tích `request.tool_call['args']` để lấy url trang web cần truy cập. So sánh url này với danh sách đen (block list). Nếu url nằm trong danh sách đen, ta không gọi `handler(request)` (ngăn chặn thực thi tool) mà trả về trực tiếp thông báo cảnh báo `"Truy cập bị chặn do vi phạm chính sách"`. Nếu url an toàn, ta gọi và trả về `handler(request)` để tiếp tục thực thi bình thường.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 87. Day 3 - Browser Automation with Node and Playwright for AI Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách kiểm thử môi trường Node/npx, cài đặt local, và chạy thử Playwright screenshot)
- Slide: Đã dùng (Slide W4D3 trang 6 về setup Node và Playwright)
- Code: Đã dùng (`3_lab3.ipynb` phần Before Part 6: Node and Playwright)
- Summary lịch sử: Đã dùng (Kế thừa các bài trước)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn cách thiết lập và cấu hình môi trường chạy JavaScript (Node.js) và tự động hóa trình duyệt (Playwright) trên máy local để làm nền tảng chạy các MCP server.
- Node.js (bản LTS v22+) đóng vai trò là runtime bắt buộc ở phía server để chạy các gói MCP server. NPX là công cụ thực thi trực tiếp các package JavaScript từ npm registry mà không cần cài đặt vĩnh viễn (tương tự `uvx` của Python).
- Playwright là một thư viện mã nguồn mở của Microsoft, có khả năng điều khiển Chrome (hoặc Chromium) để truy cập web, tương tác giao diện và chụp ảnh màn hình.
- Phân tích bẫy cài đặt môi trường: Khi vừa cài Node.js lần đầu, Cursor/VSCode cũ sẽ không nhận diện được PATH mới. Lập trình viên bắt buộc phải tắt hoàn toàn và khởi động lại IDE thì lệnh shell npx trong Jupyter notebook mới chạy thành công.
- Thực hiện chạy thử một lệnh screenshot thô (không dùng AI) để chụp màn hình trang Hacker News và hiển thị kết quả cục bộ.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu sâu sắc sự cần thiết của Node.js và npx trong hệ sinh thái Model Context Protocol.
  - Hiểu cách thức Playwright khởi chạy và điều khiển trình duyệt thật (Chrome/Chromium) để thu thập thông tin.
- **Practical goals - mục tiêu thực hành:**
  - Kiểm tra thành công phiên bản Node/npx trên máy tính.
  - Chạy thành công lệnh chụp ảnh màn hình bằng Playwright qua NPX.
- **What learner should be able to explain - người học cần giải thích được:**
  - Sự khác biệt về cách thức hoạt động giữa npx (chạy gói từ xa tạm thời) và npm (cài đặt package cố định).
  - Tại sao kernel Jupyter notebook không tự nhận diện Node.js mới cài nếu không restart hoàn toàn IDE.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 3 bài 86. Chuẩn bị môi trường máy local (Node.js, npx, Playwright) để sẵn sàng nạp các công cụ duyệt web mạnh mẽ của MCP Playwright server ở bài 88.

## 5. Core Theory - Lý thuyết cốt lõi
- **Node.js:** Môi trường runtime JavaScript chạy ở phía server, là nền tảng cốt lõi của phần lớn các MCP servers được phát triển bởi cộng đồng.
- **NPX:** Tiện ích đi kèm Node.js giúp tải nhanh và thực thi tạm thời một package JavaScript từ registry npm mà không cần cài đặt cố định global/local.
- **Playwright:** Thư viện tự động hóa trình duyệt do Microsoft phát triển, cho phép lập trình viên tự viết các script điều khiển chuột, bàn phím, điều hướng URL và render nội dung web thật.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi lệnh chụp màn hình của Playwright (Playwright screenshot command execution pipeline):
1. Chạy lệnh shell npx: `npx -y playwright@latest screenshot --channel=chrome https://news.ycombinator.com playwright_check.png`.
2. npx kết nối npm registry, tải phiên bản Playwright mới nhất về bộ nhớ tạm.
3. Playwright khởi chạy trình duyệt Chrome local ở chế độ ngầm (headless).
4. Chrome truy cập URL mục tiêu `https://news.ycombinator.com` và render toàn bộ HTML/CSS/JS.
5. Playwright thực hiện chụp màn hình và xuất file PNG cục bộ. Trình duyệt tự động đóng lại để giải phóng RAM.

## 7. Techniques - Kỹ thuật sử dụng
- **Jupyter notebook shell command - Lệnh shell trong Jupyter:** Sử dụng tiền tố `!` (ví dụ `!node --version`) để gửi lệnh thực thi trực tiếp xuống command line (PowerShell/Bash) của hệ điều hành ngay trong cell.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/3_lab3.ipynb#L254-L300)
- **Purpose:** Kiểm tra môi trường Node/npx và chụp ảnh màn hình Hacker News bằng Playwright.
- **Key logic & snippets:**
  - *Kiểm tra phiên bản hệ thống:*
    ```bash
    !node --version
    !npx --version
    ```
    *Ghi chú:* Đảm bảo phiên bản Node.js từ 22 trở lên.
  - *Chụp ảnh màn hình bằng Playwright qua npx:*
    ```bash
    # Chụp ảnh màn hình Hacker News bằng Chrome lưu thành playwright_check.png
    !npx -y playwright@latest screenshot --channel=chrome https://news.ycombinator.com playwright_check.png
    ```
    *Ghi chú:* Tham số `-y` tự động đồng ý cài đặt package tạm thời. Tham số `--channel=chrome` tận dụng trình duyệt Google Chrome thực tế đã cài trên máy người dùng.
  - *Hiển thị ảnh trong notebook:*
    ```python
    # Import class Image và hiển thị file ảnh cục bộ
    display(Image("playwright_check.png"))
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Chạy package tạm thời qua NPX:**
  - *Pros (Ưu điểm):* Tiết kiệm dung lượng đĩa cứng, luôn chạy phiên bản package mới nhất, tránh xung đột phiên bản.
  - *Cons (Nhược điểm):* Mất thời gian tải package qua internet trong lần chạy đầu tiên.
  - *When to choose (Khi nào chọn):* Thử nghiệm nhanh, môi trường phát triển local, hoặc các scripts tự động chạy một lần.
- **Cài đặt package cố định qua npm (`npm install -g package_name`):**
  - *Pros (Ưu điểm):* Khởi chạy cực nhanh vì package đã có sẵn trên máy, hoạt động ổn định ngoại tuyến (offline).
  - *Cons (Nhược điểm):* Chiếm dụng dung lượng đĩa cứng lâu dài, phải cập nhật thủ công.
  - *When to choose (Khi nào chọn):* Môi trường server production đòi hỏi tốc độ tối đa và hoạt động cách ly internet (sandbox).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Lệnh shell check Node/npx báo lỗi không tìm thấy câu lệnh (`CommandNotFound`).
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên vừa cài đặt Node.js vào máy nhưng chỉ restart kernel của notebook mà không tắt hoàn toàn Cursor/VSCode. IDE cũ không nạp lại PATH môi trường hệ thống.
- **Symptom - Dấu hiệu:** Chạy terminal ngoài máy tính nhận Node, nhưng trong Jupyter Notebook báo lỗi.
- **Fix / prevention - Cách sửa/phòng tránh:** Tắt hoàn toàn toàn bộ cửa sổ Cursor (IDE), khởi động lại ứng dụng, mở lại notebook và chạy lại. Nếu vẫn lỗi, khởi động lại hệ điều hành (restart PC) để cập nhật hoàn chỉnh các biến môi trường PATH.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Playwright Headless vs Headed:** Mặc định khi chạy lệnh tự động screenshot, Playwright khởi chạy trình duyệt Chrome ở chế độ `headless` (không hiển thị cửa sổ đồ họa) để tiết kiệm tài nguyên. Tuy nhiên, nó hỗ trợ chế độ `headed` để lập trình viên bật cửa sổ trình duyệt nổi lên nhằm quan sát và debug các hành vi nhấp chuột, cuộn trang trực quan.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Node.js LTS (v22+) là runtime bắt buộc cho các MCP servers chạy local.
2. NPX thực thi trực tiếp package JavaScript từ xa mà không cần cài đặt cố định.
3. Playwright là thư viện điều khiển trình duyệt thật Chrome của Microsoft.
4. Phải tắt hoàn toàn và khởi động lại IDE sau khi cài đặt Node.js để nạp PATH mới.

### Self-check questions
1. NPX khác gì so với NPM? Khi nào nên sử dụng NPX?
2. Tại sao một dự án AI Agent viết bằng Python lại cần cài đặt runtime JavaScript (Node.js)?
3. Trình bày cách khắc phục lỗi Jupyter Notebook không nhận diện được lệnh `node` sau khi cài đặt.

### Flashcards
- **Q:** Công cụ chạy nhanh package từ xa của Node.js là gì?
  **A:** `npx`.
- **Q:** Thư viện tự động hóa trình duyệt do Microsoft phát triển là gì?
  **A:** Playwright.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao các framework agent hiện đại lại chọn Playwright thay vì Selenium để tự động hóa duyệt web?
  **A:** Playwright mang lại nhiều ưu thế vượt trội so với Selenium: tốc độ thực thi nhanh hơn nhờ giao tiếp trực tiếp qua Chrome DevTools Protocol (CDP) thay vì qua lớp WebDriver trung gian; hỗ trợ tự động tải trình duyệt phù hợp; tích hợp sẵn các cơ chế tự động chờ phần tử render (auto-waiting) giúp giảm thiểu lỗi đứt gãy luồng chạy do mạng chậm; và hỗ trợ chụp ảnh màn hình/video tương tác chất lượng cao cực kỳ ổn định.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 88. Day 3 - Build a Web Research Agent with create_agent and Playwright MCP

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách nạp MultiServerMCPClient, sửa lỗi Windows stdio, lấy 23 tools và chạy duyệt web)
- Slide: Đã dùng (Slide W4D3 trang 5 recap tính năng MCP)
- Code: Đã dùng (`3_lab3.ipynb` phần Windows adjustment và Part 6)
- Summary lịch sử: Đã dùng (Kế thừa các bài trước)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học giới thiệu cách tích hợp Model Context Protocol (MCP) vào tác nhân `create_agent` để xây dựng một tác nhân duyệt web tự động (web research agent) sử dụng Chrome thật.
- MCP giải phóng lập trình viên khỏi việc tự viết hàng chục hàm Python bọc API trình duyệt và viết natural language descriptions. Microsoft đã đóng gói sẵn 23 công cụ điều khiển Playwright (như resize window, navigate, click, screenshot, v.v.) vào server `@playwright/mcp`. Ta chỉ cần nạp client MCP là agent có thể sử dụng ngay lập tức.
- Khắc phục lỗi tương tác (Windows Jupyter Notebook stdio hack): Khi Python khởi chạy tiến trình Node.js dưới dạng stdio client từ notebook Windows, system báo lỗi do notebook chuyển hướng errlog không chuẩn. Đoạn code ghi đè `partial(mcp_sessions.stdio_client, errlog=subprocess.DEVNULL)` giúp bypass lỗi I/O này, đảm bảo kết nối thông suốt.
- Sử dụng class `MultiServerMCPClient` của LangChain Adapter kết nối stdio để tải về 23 browser tools.
- Khởi tạo agent bằng `create_agent` và chạy async bằng `.ainvoke()` do giao thức liên kết tiến trình ngoài bắt buộc phải hoạt động bất đồng bộ.
- Phân tích quá trình hoạt động trên Langsmith: Mô hình yếu (mini) có thể bị loay hoay (ví dụ: ban đầu cố chụp ảnh màn hình, nhận thấy không đọc được nội dung liền tự động đổi sang chạy JavaScript code để trích xuất text). Điều này phản ánh rõ bản chất của một tác nhân thông minh (agent): tự thử sai và thích ứng cho đến khi hoàn thành mục tiêu.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu rõ khái niệm Model Context Protocol (MCP) và cách nó đơn giản hóa việc nạp công cụ từ xa.
  - Hiểu cách thức hoạt động của stdio transport trong giao tiếp liên tiến trình.
  - Nhận diện tính tự chủ (autonomy) và khả năng tự phục hồi lỗi của agent qua logs.
- **Practical goals - mục tiêu thực hành:**
  - Viết thành công code xử lý lỗi stdio của Windows Jupyter Notebook.
  - Khởi tạo thành công client kết nối và trích xuất danh sách công cụ từ Playwright MCP server.
  - Lập trình thành công tác nhân nghiên cứu web bất đồng bộ.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc nạp công cụ qua MCP server lại ưu việt hơn so với tự viết công cụ local.
  - Tại sao cuộc gọi MCP bắt buộc phải đi kèm cú pháp async (`ainvoke`, `await`).

## 4. Previous Context - Liên hệ với bài trước
Nâng cấp hạ tầng Node.js và Playwright của bài 87 lên cấp độ giao thức Model Context Protocol ở Layer 3 để agent trực tiếp điều khiển trình duyệt local.

## 5. Core Theory - Lý thuyết cốt lõi
- **Model Context Protocol (MCP) - Giao thức ngữ cảnh mô hình:** Tiêu chuẩn mở giúp các mô hình ngôn ngữ lớn (LLMs) kết nối an toàn với các công cụ và nguồn dữ liệu bên ngoài thông qua kiến trúc client-server chuẩn hóa.
- **Stdio transport - Vận chuyển qua luồng I/O tiêu chuẩn:** Cơ chế giao tiếp liên tiến trình (IPC) trong đó Python client gửi yêu cầu (JSON-RPC) qua `stdin` của Node.js server và nhận kết quả trả về qua `stdout`.
- **MultiServerMCPClient:** Lớp client tích hợp trong LangChain MCP Adapter dùng để quản lý các kết nối stdio/sse tới nhiều MCP servers khác nhau.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi của Playwright MCP Agent (Playwright MCP Agent Execution Flow):
1. Lập trình viên gọi `await browser_agent.ainvoke(...)` truyền câu lệnh cào web.
2. chatbot node gọi LLM phân tích ngữ cảnh, LLM chọn công cụ phù hợp từ danh sách 23 browser tools (ví dụ: `navigate`).
3. Luồng đi chuyển sang node `tools` (`ToolNode`). Python client mã hóa yêu cầu thành JSON-RPC và đẩy qua luồng `stdin` của Playwright MCP Node.js process.
4. Playwright MCP server nhận lệnh, điều khiển trình duyệt Chrome thật truy cập URL Hacker News.
5. Trình duyệt render xong, server lấy kết quả (HTML text) và đẩy ngược lại qua `stdout` về cho Python client.
6. chatbot node nhận kết quả, quyết định tiếp tục gọi tool (nhấp chuột, cuộn) hoặc đưa ra câu trả lời cuối cùng để đi tới `END`.

## 7. Techniques - Kỹ thuật sử dụng
- **Windows stdio redirection hack - Hack chuyển hướng I/O Windows:** Định cấu hình lại `stdio_client` của adapter nạp tham số `errlog=subprocess.DEVNULL` để loại bỏ xung đột I/O trong môi trường Jupyter.
- **Async MCP tool loading - Nạp công cụ MCP bất đồng bộ:** Gọi `await client.get_tools()` để nạp động các mô tả và schema của công cụ từ server ngoài vào bộ nhớ Python client.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/3_lab3.ipynb#L320-L388)
- **Purpose:** Khắc phục lỗi Windows stdio, kết nối Playwright MCP server, lấy tools và chạy duyệt web.
- **Key logic & snippets:**
  - *Sửa lỗi I/O trên Windows:*
    ```python
    import sys

    # Kiểm tra nếu đang chạy trên hệ điều hành Windows
    if sys.platform == "win32":
        import subprocess
        from functools import partial
        import langchain_mcp_adapters.sessions as mcp_sessions

        # Thay thế hàm stdio_client bằng phiên bản bypass errlog
        mcp_sessions.stdio_client = partial(mcp_sessions.stdio_client, errlog=subprocess.DEVNULL)
        print("Applied the Windows adjustment")
    ```
    *Ghi chú:* Tránh lỗi crash luồng ghi log khi chạy stdio client trong notebook Windows.
  - *Khởi tạo MCP Client và nạp tools:*
    ```python
    from langchain_mcp_adapters.client import MultiServerMCPClient

    # Cấu hình client chạy npx gọi playwright mcp server từ npm
    client = MultiServerMCPClient({
        "playwright": {
            "transport": "stdio",
            "command": "npx",
            "args": ["-y", "@playwright/mcp@latest", "--isolated"],
        }
    })

    # Lấy danh sách tools bất đồng bộ từ server
    browser_tools = await client.get_tools()
    print(f"Loaded {len(browser_tools)} browser tools:")
    ```
    *Ghi chú:* Lệnh `npx -y @playwright/mcp@latest --isolated` khởi chạy máy chủ MCP Playwright cô lập ở tiến trình nền. Client thu về 23 công cụ điều khiển trình duyệt có sẵn đầy đủ mô tả.
  - *Xây dựng Agent và chạy duyệt web thật:*
    ```python
    browser_agent = create_agent(
        model="openai:gpt-5.5", # Sử dụng model mạnh để xử lý logic tốt hơn
        tools=browser_tools,
        system_prompt="You are a web research assistant. Use the browser tools to complete the task.",
    )

    # Chạy tác vụ bất đồng bộ
    result = await browser_agent.ainvoke({
        "messages": [{
            "role": "user",
            "content": "Go to https://news.ycombinator.com and tell me the titles of the top three stories on the front page."
        }]
    })
    print(result["messages"][-1].content)
    ```
    *Ghi chú:* Vì các tool gọi qua subprocess ngoài nên chúng hoạt động bất đồng bộ; bắt buộc phải dùng `ainvoke` và `await`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Tải sẵn Playwright MCP Server qua giao thức MCP:**
  - *Pros (Ưu điểm):* Tiết kiệm 100% công sức viết code (23 công cụ được Microsoft đóng gói chuẩn), tự động hóa npx qua stdio, dễ bảo trì.
  - *Cons (Nhược điểm):* Chạy qua subprocess ngoài tạo thêm độ trễ nhẹ cho I/O, khó tùy biến sâu các tham số điều khiển Chrome ngầm.
  - *When to choose (Khi nào chọn):* Mọi ứng dụng duyệt web, cào dữ liệu hoặc tương tác biểu mẫu thông thường.
- **Tự viết các hàm Python cào web local sử dụng Selenium/Playwright Python:**
  - *Pros (Ưu điểm):* Tự do tùy biến logic click, scroll hoặc xử lý captcha đặc thù ngay trong code Python local, chạy trực tiếp trong tiến trình Python chính giúp giảm độ trễ I/O.
  - *Cons (Nhược điểm):* Phải tự viết mã natural language mô tả cho từng tool và gán `@tool` thủ công, code dễ phát sinh lỗi slop.
  - *When to choose (Khi nào chọn):* Các tác vụ cào dữ liệu cực kỳ phức tạp hoặc cào các website có tường lửa bảo vệ chuyên sâu.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Agent rơi vào vòng lặp vô hạn (infinite loop) hoặc loay hoay mở/tắt trang web liên tục mà không thu được thông tin.
- **Root cause - Nguyên nhân gốc rễ:** Sử dụng mô hình LLM yếu (mini) dẫn đến mất khả năng lập kế hoạch (planning) khi đối mặt với 23 tools phức tạp, hoặc prompt hệ thống chưa định hướng rõ ràng.
- **Symptom - Dấu hiệu:** Thời gian chạy rất lâu (quá 30 giây), logs LangSmith hiển thị hàng chục cuộc gọi API tuần tự lặp đi lặp lại.
- **Fix / prevention - Cách sửa/phòng tránh:** Sử dụng mô hình mạnh hơn (như `gpt-5.5` hoặc `gpt-4o`). Cải tiến prompt để chỉ dẫn agent ưu tiên các công cụ đọc nội dung text/HTML thay vì liên tục chụp ảnh màn hình và xử lý thị giác.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Model Context Protocol Architecture:** MCP hoạt động dựa trên kiến trúc client-server. Server MCP đóng vai trò là một dịch vụ độc lập cung cấp tài nguyên (resources), công cụ (tools) và prompt templates. Client MCP (như ứng dụng LangChain của chúng ta) kết nối với server để nạp động các tài nguyên đó, giúp phân tách hoàn toàn mã nguồn của agent với mã nguồn thực thi công cụ.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Model Context Protocol (MCP) là chuẩn giao tiếp mở kết nối agent với công cụ ngoài.
2. Playwright MCP server cung cấp sẵn 23 công cụ điều khiển trình duyệt.
3. Windows stdio hack ghi đè `stdio_client` bằng `subprocess.DEVNULL` để tránh lỗi crash notebook.
4. Mọi cuộc gọi MCP client bắt buộc phải dùng cú pháp async `ainvoke` và `await`.

### Self-check questions
1. Giao thức MCP hoạt động theo mô hình kiến trúc nào?
2. Hãy mô tả cách thức truyền tin của stdio transport trong MCP.
3. Tại sao mô hình mini thường gặp khó khăn hơn khi xử lý các tools của Playwright MCP server?

### Flashcards
- **Q:** Máy chủ cung cấp công cụ trong giao thức MCP gọi là gì?
  **A:** MCP Server.
- **Q:** Class của LangChain dùng để quản lý kết nối stdio với các MCP servers là gì?
  **A:** `MultiServerMCPClient`.

### Interview Q&A nếu phù hợp
- **Q:** Trong bài thực hành, tại sao khi sử dụng mô hình mini, agent lại thực hiện các hành động loay hoay (chụp ảnh màn hình, tự viết mã JS cào web) rồi mới ra kết quả? Điều này thể hiện tính chất gì của AI Agent?
  **A:** Hành vi này thể hiện **Tính tự chủ (Autonomy)** và **Khả năng tự sửa sai (Self-correction)** của AI Agent. Khi đối mặt với nhiệm vụ phức tạp (lấy tiêu đề tin tức trên Hacker News) và được cung cấp nhiều công cụ (23 browser tools), mô hình mini ban đầu lập kế hoạch chưa tối ưu (chụp ảnh màn hình). Tuy nhiên, khi kết quả trả về của công cụ chụp ảnh màn hình không giúp nó đọc được text thô để đưa ra câu trả lời, agent không dừng lại mà tiếp tục vòng lặp: nó tự thay đổi chiến thuật, chọn công cụ chạy mã JavaScript để trích xuất text từ HTML. Điều này chứng minh agent là một thực thể thông minh hoạt động trong một vòng lặp kín (closed loop), liên tục nhận phản hồi từ môi trường (tool outputs) để điều chỉnh hành vi cho đến khi đạt được mục tiêu cuối cùng.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.
