# 79. Day 2 - LangGraph Explained - Graphs, State, Nodes, Edges and Reducers

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Lý thuyết đồ thị trạng thái, immutable state và reducers)
- Slide: Đã dùng (Slide W4D2 trang 1-6 giới thiệu các thành phần cốt lõi của LangGraph)
- Code: Đã dùng (`2_lab2.ipynb` phần cell định nghĩa State subclass của TypedDict dùng add_messages)
- Summary lịch sử: Đã dùng (Kết nối kiến trúc từ day1_summary.md)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học giới thiệu Layer 2 - Orchestration (LangGraph), tầng điều phối đồ thị trạng thái mạnh mẽ của hệ sinh thái LangChain.
- LangGraph là một low-level orchestration framework và runtime được thiết kế riêng để xây dựng các stateful, long-running agents (các tác nhân lưu trạng thái và chạy dài hạn).
- Đồ thị phụ thuộc (dependency graph) trong LangGraph được xây dựng từ ba yếu tố cốt lõi: State (snapshot trạng thái dữ liệu), Nodes (các bước xử lý/hàm Python) và Edges (các đường nối/luồng đi).
- Quy trình biên dịch đồ thị LangGraph luôn tuân thủ 5 bước chuẩn: Định nghĩa State class -> Khởi tạo builder -> Thêm các Nodes -> Thêm các Edges -> Compile đồ thị.
- Trọng tâm lý thuyết nhấn mạnh tính bất biến của State (Immutable state): Các node không sửa trực tiếp đối tượng state truyền vào mà trả về bản cập nhật mới.
- Khái niệm Reducer được giới thiệu như cơ chế gộp trạng thái thông minh, giải quyết xung đột khi chạy nhiều node song song mà không sợ ghi đè dữ liệu của nhau (tương tự như gộp chỉnh sửa trên Google Docs).

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm vững khái niệm đồ thị phụ thuộc (dependency graph) trong kiến trúc phần mềm agent.
  - Hiểu nguyên lý bất biến của trạng thái (immutable state) và sự cần thiết của reducer trong xử lý song song.
  - Thuộc lòng 5 bước thiết lập và compile một đồ thị LangGraph.
- **Practical goals - mục tiêu thực hành:**
  - Khai báo được một State class kế thừa `TypedDict` và sử dụng `Annotated` để gán reducer `add_messages` cho trường lưu trữ hội thoại.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao State trong LangGraph bắt buộc phải là immutable và reducer giải quyết vấn đề gộp dữ liệu như thế nào.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 1 (LangChain Core) nơi lập trình viên phải tự viết vòng lặp gọi tool thủ công (manual loop) rất cồng kềnh và dễ lỗi. LangGraph xuất hiện để thay thế vòng lặp thô sơ đó bằng một đồ thị trạng thái có tổ chức, dễ mở rộng, tin cậy và có khả năng lưu trữ checkpoint tự động.

## 5. Core Theory - Lý thuyết cốt lõi
- **Dependency graph - Đồ thị phụ thuộc:** Cấu trúc biểu diễn luồng hoạt động gồm các đỉnh (nodes - đơn vị công việc) và các cạnh (edges - luồng dữ liệu/quyết định rẽ nhánh).
- **State - Trạng thái:** Snapshot dữ liệu chung của hệ thống chạy qua các node, được định nghĩa bằng Python `TypedDict`.
- **Immutable state - Trạng thái bất biến:** Nguyên tắc thiết kế của LangGraph, cấm các node chỉnh sửa trực tiếp bộ nhớ của đối tượng state đầu vào, thay vào đó phải trả về một dictionary cập nhật mới.
- **Reducer - Bộ gộp trạng thái:** Một hàm chuyên biệt xác định cách kết hợp dữ liệu cập nhật mới vào trạng thái cũ hiện tại (ví dụ: nối thêm tin nhắn thay vì ghi đè danh sách).
- **add_messages:** Reducer tích hợp sẵn trong LangGraph, chuyên dùng để tự động gộp (append) danh sách các tin nhắn mới vào lịch sử hội thoại hiện có của State.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình 5 bước xây dựng và biên dịch đồ thị LangGraph (Bottom-up 5-step graph compilation):
1. **Define the State class:** Khai báo cấu trúc dữ liệu State bọc trong `TypedDict` và gắn reducer phù hợp (ví dụ: `add_messages`) cho các trường tích lũy.
2. **Start the Graph Builder:** Khởi tạo builder bằng cú pháp `builder = StateGraph(State)`.
3. **Create Nodes:** Định nghĩa các hàm Python thô nhận State cũ và trả về dictionary cập nhật. Thêm vào builder bằng `.add_node(node_name, function_name)`.
4. **Create Edges:** Thiết lập các đường nối giữa các node bằng `.add_edge(from_node, to_node)`.
5. **Compile the Graph:** Gọi `graph = builder.compile()` để chuyển đồ thị sang trạng thái sẵn sàng thực thi thông qua phương thức `.invoke()`.

## 7. Techniques - Kỹ thuật sử dụng
- **State Annotation with Reducers - Chú thích trạng thái kèm bộ gộp:** Sử dụng module `Annotated` để chỉ định reducer cho một trường cụ thể trong `TypedDict` của State class: `messages: Annotated[list, add_messages]`. Kỹ thuật này giúp tự động hóa việc đồng bộ hóa dữ liệu hội thoại chạy xuyên suốt đồ thị.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/2_lab2.ipynb#L93-L94)
- **Purpose:** Khai báo State class với reducer `add_messages` để gộp tin nhắn tự động.
- **Key logic & snippet:**
  ```python
  from typing import Annotated
  from typing_extensions import TypedDict
  from langgraph.graph.message import add_messages

  # Định nghĩa State class bọc TypedDict
  class State(TypedDict):
      # Sử dụng Annotated để khai báo kiểu list và reducer add_messages
      messages: Annotated[list, add_messages]
  ```
  *Ghi chú:* Đây là cấu trúc State kinh điển cho chatbot. Trường `messages` chứa danh sách tin nhắn hội thoại. Hàm `add_messages` là reducer dựng sẵn của LangGraph, nó đảm bảo mỗi khi một node trả về một tin nhắn mới dưới dạng `{"messages": [new_msg]}`, tin nhắn này sẽ được tự động nối (append) vào cuối danh sách hiện tại của State thay vì ghi đè làm mất lịch sử hội thoại trước đó.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng Reducer mặc định (Overwrite - Ghi đè):**
  - *Pros (Ưu điểm):* Mặc định của TypedDict trong LangGraph, không cần khai báo cú pháp `Annotated` phức tạp.
  - *Cons (Nhược điểm):* Giá trị mới sẽ xóa sạch giá trị cũ của key đó trong State.
  - *When to choose (Khi nào chọn):* Sử dụng cho các biến trạng thái đơn lẻ chỉ cần lưu kết quả mới nhất (ví dụ: cờ dịch thuật `spanish: str`, cờ trạng thái `is_approved: bool`).
- **Sử dụng Reducer tùy biến (Accumulate - Tích lũy như `add_messages`):**
  - *Pros (Ưu điểm):* Giữ nguyên lịch sử, an toàn khi gộp dữ liệu từ các node chạy song song.
  - *Cons (Nhược điểm):* Cần cài đặt reducer và import các class hỗ trợ.
  - *When to choose (Khi nào chọn):* Quản lý danh sách tin nhắn hội thoại, danh sách logs, hoặc danh sách file tải lên.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Node sửa đổi trực tiếp dữ liệu trong State đầu vào (ví dụ: `state["messages"].append(new_msg)`).
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên quen viết code Python kiểu imperative (mệnh lệnh) truyền thống, mutate trực tiếp đối tượng được truyền vào.
- **Symptom - Dấu hiệu:** Đồ thị mất tính ổn định và tính lặp lại, tính năng phục hồi từ checkpoint và du hành thời gian (time travel) bị lỗi logic dữ liệu không khớp.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn tuân thủ nguyên tắc lập trình hàm (functional programming): coi state đầu vào là chỉ đọc (read-only), chỉ lấy dữ liệu ra và trả về một dictionary mới chứa cập nhật (ví dụ: `return {"messages": [new_msg]}`).

## 11. Knowledge Extension - Kiến thức mở rộng
- **Functional Programming in Agent Design:** LangGraph áp dụng sâu sắc tư duy lập trình hàm (functional programming) và cấu trúc dữ liệu bất biến (immutability). Nhờ đó, nó giải quyết triệt để vấn đề xung đột ghi đè dữ liệu (race conditions) khi chạy song song nhiều node trong hệ thống phân tán phức tạp của doanh nghiệp.

## 12. Study Pack - Gói ôn tập
### Must remember
1. LangGraph là low-level orchestration framework chạy độc lập với LLMs.
2. State đại diện cho snapshot dữ liệu của đồ thị tại một thời điểm.
3. State là immutable; các node chỉ được trả về update mới.
4. Reducer gộp state mới và state cũ, ngăn việc ghi đè mất dữ liệu.
5. `add_messages` là reducer dựng sẵn dùng cho danh sách tin nhắn hội thoại.

### Self-check questions
1. Định nghĩa thế nào là đồ thị phụ thuộc (dependency graph) trong thiết kế agent?
2. Tại sao State trong LangGraph là bất biến (immutable)?
3. Bộ gộp trạng thái (reducer) có vai trò gì trong LangGraph?
4. Trình bày 5 bước chuẩn để compile một đồ thị LangGraph.

### Flashcards
- **Q:** Bộ điều phối đồ thị trạng thái trong LangChain thuộc layer mấy?
  **A:** Layer 2 - LangGraph (`langgraph`).
- **Q:** add_messages đóng vai trò gì trong State class?
  **A:** Đóng vai trò là một Reducer dùng để nối thêm tin nhắn mới vào danh sách cũ.
- **Q:** Cú pháp Python nào được dùng để gán reducer cho một trường trong TypedDict?
  **A:** `Annotated` (từ typing).

### Interview Q&A nếu phù hợp
- **Q:** Hãy giải thích tại sao LangGraph lại áp dụng nguyên lý Immutable State và cơ chế Reducer. Cho ví dụ tương tự trong thực tế.
  **A:** LangGraph áp dụng Immutable State và Reducer để đảm bảo tính an toàn dữ liệu, tính lặp lại (determinism) và khả năng xử lý song song. Khi các node chạy song song, chúng không trực tiếp ghi đè lên cùng một biến nhớ dùng chung, tránh gây xung đột dữ liệu (race conditions). Thay vào đó, mỗi node trả về một bản cập nhật độc lập, và LangGraph dùng các reducer để hợp nhất các bản cập nhật này một cách có kiểm soát. Ví dụ tương tự trong thực tế là git và Google Docs. Khi nhiều kỹ sư cùng push code lên một repository, git sử dụng cơ chế merge (tương tự reducer) để hợp nhất các dòng code mới của từng người vào branch chính (State) mà không ghi đè mất code của người khác.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 80. Day 2 - Build Your First LangGraph Graph - Nodes, Edges and Tool Calling

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Chi tiết luồng code silly graph, chatbot graph, tool loop graph, và translator graph)
- Slide: Đã dùng (Slide W4D2 trang 6-8 về các node và conditional edges)
- Code: Đã dùng (`2_lab2.ipynb` các phần cell định nghĩa silly_node, chatbot_node, tool binding, setup StateGraph và conditional edges)
- Summary lịch sử: Đã dùng (Bài 79 bối cảnh đồ thị trạng thái)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn lập trình thực tế các loại đồ thị từ đơn giản đến phức tạp trong môi trường Cursor.
- Bắt đầu với một đồ thị ngẫu nhiên câu chữ nhảm nhí (silly graph) để người học tập trung hoàn toàn vào cơ chế vận hành nodes, edges và state của LangGraph mà không cần gọi LLM.
- Chuyển đổi sang chatbot graph thực tế bằng cách thay thế node thô bằng một node gọi LLM.invoke().
- Tích hợp công cụ vào đồ thị thông qua hai thành phần dựng sẵn mạnh mẽ của LangGraph: `ToolNode` (node chuyên chạy tool) và `tools_condition` (router chuyên rẽ nhánh). Kết hợp 2 loại công cụ: GoogleSerperRun (Search - off-the-shelf) và send_push_notification (custom @tool).
- Mở rộng đồ thị với LLM node thứ hai (translator node). State được bổ sung trường `spanish: str`. Sử dụng conditional edge mapping tùy chỉnh để rẽ nhánh luồng đi qua translator node trước khi tới điểm kết thúc (`END`).

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm được cách vận hành của `ToolNode` và router định tuyến `tools_condition`.
  - Hiểu cách hoạt động của conditional edge mapping để tùy biến đích đến của luồng rẽ nhánh.
  - Hiểu được cách tổ chức đồ thị có nhiều node LLM hoạt động tuần tự.
- **Practical goals - mục tiêu thực hành:**
  - Lập trình thành công đồ thị có vòng lặp chạy tool tự động (tool loop).
  - Tích hợp thành công translator node vào đồ thị và lưu kết quả dịch thuật vào trường trạng thái riêng biệt.
- **What learner should be able to explain - người học cần giải thích được:**
  - Cách `tools_condition` phân tích tin nhắn cuối cùng trong State để quyết định đi tiếp tới node `"tools"` hay đi sang `"__end__"`.

## 4. Previous Context - Liên hệ với bài trước
Hiện thực hóa lý thuyết về State và Reducer của bài 79. Thay thế vòng lặp chạy tool thủ công ở Day 1 bằng cơ chế đồ thị tự động hóa và trực quan hóa luồng chạy bằng Mermaid png.

## 5. Core Theory - Lý thuyết cốt lõi
- **ToolNode:** Một lớp node prebuilt được cung cấp bởi `langgraph.prebuilt`. Nó tự động quét các yêu cầu gọi tool trong tin nhắn cuối của State, thực thi chúng cục bộ qua Python, bọc kết quả vào các `ToolMessage` và cập nhật lại vào State.
- **tools_condition:** Một hàm router prebuilt dùng làm conditional edge. Nếu tin nhắn cuối trong State chứa yêu cầu gọi tool (`tool_calls`), nó định tuyến sang node tên `"tools"`; nếu không, nó định tuyến sang điểm kết thúc `"__end__"`.
- **Conditional edge mapping:** Một dictionary ánh xạ (ví dụ `{"tools": "tools", END: "translator"}`) truyền vào `add_conditional_edges` để tùy biến đích đến thực tế của các nhánh định tuyến do router trả về.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng hoạt động của Chatbot với Tools loop và Translator node (End-to-End Execution Flow):
1. Đồ thị bắt đầu tại điểm `START` -> Chuyển trực tiếp tới node `chatbot`.
2. Node `chatbot` thực thi `llm_with_tools.invoke(state["messages"])`, trả về một tin nhắn mới được gộp vào State.
3. Điểm rẽ nhánh điều kiện `tools_condition` kiểm tra tin nhắn vừa trả về:
   - Nếu LLM yêu cầu gọi tool (có `tool_calls`): Luồng đi rẽ sang node `tools` (`ToolNode`). Node `tools` chạy tool Python, sinh ra `ToolMessage` gộp vào State -> Quay ngược lại node `chatbot` (lặp vòng).
   - Nếu LLM hoàn thành câu trả lời (không có `tool_calls`): Luồng đi rẽ sang node `translator` (thay vì kết thúc thẳng nhờ thiết lập mapping).
4. Node `translator` lấy tin nhắn cuối của chatbot, gọi LLM dịch sang tiếng Tây Ban Nha, và ghi đè vào trường `spanish` trong State.
5. Từ node `translator` đi tiếp tới điểm kết thúc `END` -> Đồ thị hoàn thành.

## 7. Techniques - Kỹ thuật sử dụng
- **Conditional edge mapping override - Ghi đè ánh xạ cạnh điều kiện:** Kỹ thuật cấu hình tham số thứ ba của `add_conditional_edges(source, router, path_map)` để can thiệp và chuyển hướng luồng đi mặc định của router prebuilt (ví dụ: hướng nhánh kết thúc của `tools_condition` đi qua node translator).
- **Multi-node LLM orchestration - Điều phối nhiều node LLM:** Thiết lập các node LLM độc lập chạy tuần tự trong đồ thị. Node sau thừa hưởng toàn bộ lịch sử tin nhắn đã được node trước và các tools cập nhật đầy đủ trong State.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/2_lab2.ipynb#L225-L297)
- **Purpose:** Xây dựng cấu trúc đồ thị, cấu hình conditional edges cho tool loop và translator node.
- **Key logic & snippets:**
  - *Đồ thị chatbot kết hợp vòng lặp tool tự động (Tool Loop Graph):*
    ```python
    from langgraph.prebuilt import ToolNode, tools_condition

    # Cấu hình danh sách tools và bind vào LLM
    tools = [search, send_push_notification]
    llm_with_tools = llm.bind_tools(tools)

    def chatbot_node(state: State) -> dict:
        return {"messages": [llm_with_tools.invoke(state["messages"])]}

    builder = StateGraph(State)
    builder.add_node("chatbot", chatbot_node)
    # Thêm ToolNode prebuilt nhận danh sách tools
    builder.add_node("tools", ToolNode(tools))

    builder.add_edge(START, "chatbot")
    # Định cấu hình conditional edge từ chatbot sang router tools_condition
    builder.add_conditional_edges("chatbot", tools_condition)
    # Tạo chu trình lặp: sau khi chạy tools, quay lại chatbot
    builder.add_edge("tools", "chatbot")
    graph = builder.compile()
    ```
    *Ghi chú:* Đoạn code trên tạo ra một đồ thị tự động chạy. Lập trình viên không cần viết vòng lặp `for`/`if` thủ công nữa. `tools_condition` sẽ tự động phân tích và chuyển tiếp luồng đi.
  - *Đồ thị chatbot tích hợp Translator Node (Multi-LLM Graph):*
    ```python
    # Mở rộng State thêm trường spanish ghi đè
    class State(TypedDict):
        messages: Annotated[list, add_messages]
        spanish: str

    def translator_node(state: State) -> dict:
        last = state["messages"][-1].content
        prompt = f"Translate this into Spanish, replying with the translation only:\n\n{last}"
        return {"spanish": llm.invoke(prompt).content}

    builder = StateGraph(State)
    builder.add_node("chatbot", chatbot_node)
    builder.add_node("tools", ToolNode(tools))
    builder.add_node("translator", translator_node)

    builder.add_edge(START, "chatbot")
    # Sử dụng mapping để chuyển END của tools_condition sang translator node
    builder.add_conditional_edges("chatbot", tools_condition, {"tools": "tools", END: "translator"})
    builder.add_edge("tools", "chatbot")
    # Translator kết thúc luồng đi tới END
    builder.add_edge("translator", END)
    graph = builder.compile()
    ```
    *Ghi chú:* Bằng cách truyền `{"tools": "tools", END: "translator"}`, ta can thiệp vào router `tools_condition`. Khi chatbot hoàn thành câu trả lời (lẽ ra đi tới `END`), luồng đi sẽ được chuyển hướng sang node `"translator"` để thực hiện dịch thuật trước khi kết thúc đồ thị hẳn.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng Prebuilt components (`ToolNode`, `tools_condition`):**
  - *Pros (Ưu điểm):* Code cực kỳ ngắn, an toàn, chuẩn hóa, tự động xử lý song song các tool call đồng thời.
  - *Cons (Nhược điểm):* Bị giới hạn trong cơ chế định tuyến mặc định của thư viện LangGraph.
  - *When to choose (Khi nào chọn):* Mọi ứng dụng gọi tool thông thường không có cơ chế rẽ nhánh đặc thù.
- **Tự viết Custom Node & Custom Router:**
  - *Pros (Ưu điểm):* Tùy biến 100% logic quyết định rẽ nhánh dựa trên các biến phụ trong State.
  - *Cons (Nhược điểm):* Tốn nhiều code, dễ lỗi cú pháp khi tự bọc `ToolMessage` và quản lý `tool_call_id`.
  - *When to choose (Khi nào chọn):* Khi cần kiểm duyệt an ninh, phân quyền gọi tool, hoặc tích hợp Human-in-the-loop.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Đồ thị rơi vào vòng lặp vô hạn (infinite recursion loop) giữa chatbot và tools.
- **Root cause - Nguyên nhân gốc rễ:** Thiếu cạnh nối thoát hoặc LLM liên tục yêu cầu gọi một tool bị lỗi (ví dụ tool trả về thông báo lỗi, LLM đọc thông báo lỗi rồi lại tiếp tục quyết định gọi lại tool đó).
- **Symptom - Dấu hiệu:** Chương trình chạy rất lâu và crash kèm lỗi `RecursionError: maximum recursion depth exceeded`.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn kiểm tra đồ thị bằng hình vẽ Mermaids png (`draw_mermaid_png()`) để đảm bảo các chu trình khép kín và có lối thoát. Đặt thuộc tính giới hạn độ sâu đệ quy `recursion_limit` khi cấu hình config chạy mô hình.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Mermaid JS Rendering:** LangGraph tích hợp sâu với Mermaid JS để sinh mã vẽ sơ đồ. Cú pháp `graph.get_graph().draw_mermaid_png()` sử dụng một API online để chuyển đổi mã Mermaid thành ảnh PNG, giúp các kỹ sư nhanh chóng kiểm thử tính đúng đắn của thiết kế đồ thị trực quan trong các tài liệu thiết kế.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `ToolNode` và `tools_condition` giúp tự động hóa hoàn toàn vòng lặp gọi tool.
2. `tools_condition` kiểm tra thuộc tính `.tool_calls` của tin nhắn cuối trong State.
3. Có thể dùng mapping để chuyển hướng kết quả định tuyến của `tools_condition`.
4. Một đồ thị có thể chứa nhiều node LLM chạy độc lập hoặc tuần tự.

### Self-check questions
1. Kể tên hai thành phần dựng sẵn của LangGraph giúp xây dựng vòng lặp gọi công cụ tự động.
2. Làm thế nào để cấu hình rẽ nhánh luồng đi sang một node khác khi `tools_condition` trả về kết quả `END`?
3. Hãy giải thích tại sao node `"tools"` bắt buộc phải có cạnh nối quay ngược lại node `"chatbot"`.
4. Mục đích của thuộc tính `spanish` (kiểu `str`) trong State ở ví dụ 4 là gì?

### Flashcards
- **Q:** Node prebuilt trong LangGraph để chạy các tool Python là gì?
  **A:** `ToolNode`.
- **Q:** router prebuilt để kiểm tra xem LLM có gọi tool hay không có tên là gì?
  **A:** `tools_condition`.
- **Q:** Cú pháp để vẽ sơ đồ graph dạng Mermaid PNG trong Jupyter Notebook là gì?
  **A:** `display(Image(graph.get_graph().draw_mermaid_png()))`.

### Interview Q&A nếu phù hợp
- **Q:** Trong một đồ thị LangGraph có chatbot node và translator node, translator node chạy sau chatbot node. Tại sao translator node không bị rơi vào vòng lặp gọi tool của chatbot?
  **A:** Bởi vì translator node được định nghĩa là một node độc lập, nằm ngoài chu trình lặp (loop) của chatbot. Chatbot node được kết nối với conditional edge `tools_condition` để lặp lại với `tools` node. Chỉ khi chatbot hoàn tất câu trả lời (không còn yêu cầu gọi tool), luồng đi mới rẽ sang node translator. translator node thực hiện một cuộc gọi LLM thông thường (không bind tools) và kết nối cạnh thẳng tới `END` mà không quay lại chatbot. Sự phân rã rõ ràng các node và cạnh này giúp phân tách hoàn toàn trách nhiệm và chu trình chạy của từng LLM trong đồ thị.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 81. Day 2 - LangSmith, Supersteps and Checkpointers for LangGraph Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Chi tiết luồng hoạt động và thiết lập LangSmith, cơ chế super-step)
- Slide: Đã dùng (Slide W4D2 trang 9-10 về observability và super-steps)
- Code: Đã dùng (`2_lab2.ipynb` phần cell nạp biến môi trường LangSmith từ file .env)
- Summary lịch sử: Đã dùng (Bài 79 và 80 làm bối cảnh)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học giới thiệu và hướng dẫn tích hợp LangSmith, nền tảng quan sát (observability platform) chuyên dụng của hệ sinh thái LangChain.
- Thiết lập LangSmith cực kỳ đơn giản qua việc đăng ký tài khoản smith.langchain.com và dán 4 biến môi trường vào file `.env`. SDK sẽ tự động ghi vết (trace) mọi model calls, tool calls, độ trễ và token mà không làm thay đổi bất kỳ dòng code logic nào.
- Làm rõ khái niệm **Super-step (Siêu bước):** Một chu kỳ thực thi các node song song trên đồ thị. Các node chạy song song nằm chung một super-step; các node chạy tuần tự nằm ở các super-step khác nhau.
- Phân biệt cuộc gọi `graph.invoke()` (một turn chạy hoàn chỉnh của ứng dụng, giống như `runner.run()`) có thể chứa nhiều super-steps chạy tuần tự liên tục.
- Phân rã cơ chế quản lý trạng thái: Reducers gộp cập nhật State trong phạm vi một super-step (within a run), còn Checkpointers lưu snapshot State giữa các super-steps (between runs) để khôi phục bộ nhớ.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cơ chế ghi vết telemetry tự động qua các biến môi trường của LangSmith.
  - Định nghĩa chính xác khái niệm super-step và cách LangGraph gom các node song song.
  - Phân biệt rõ ràng vai trò quản lý State của bộ gộp (reducer) và bộ lưu điểm kiểm soát (checkpointer).
- **Practical goals - mục tiêu thực hành:**
  - Khai báo đúng các biến cấu hình LangSmith trong file `.env` của dự án.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao một cuộc gọi chatbot và thực thi tool liên kết tương ứng lại thuộc hai super-steps riêng biệt.

## 4. Previous Context - Liên hệ với bài trước
Bổ sung công cụ quan sát trực quan LangSmith cho chatbot graph có công cụ ở bài 80, giúp nhà phát triển theo dõi dòng chảy thông tin của đồ thị phức tạp trong thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- **LangSmith:** Nền tảng SaaS thu thập telemetry, debug prompt và theo dõi latency/chi phí token của ứng dụng LLM/Agent.
- **Super-step - Siêu bước:** Đơn vị lặp cơ bản trên đồ thị. Khi graph chạy, tại mỗi bước, tất cả các node đang sẵn sàng thực thi sẽ chạy song song tạo thành một super-step.
- **Checkpointer - Bộ lưu điểm kiểm soát:** Module ghi lại toàn bộ trạng thái State của đồ thị vào một snapshot bền vững sau mỗi super-step, là chìa khóa để khôi phục trạng thái và du hành thời gian.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline thực thi của Super-steps và Checkpointing (Super-step Execution Pipeline):
1. Đồ thị nhận input -> Khởi động Run.
2. Bắt đầu Super-step N: Thực thi các node đang kích hoạt trong layer (chạy song song nếu có nhiều node).
3. Reducers gộp các output của các node vào State hiện tại.
4. Super-step N hoàn thành -> Checkpointer chụp ảnh snapshot State và lưu lại dưới mã checkpoint cụ thể.
5. Chuyển sang Super-step N+1 (nếu có node tiếp theo được chỉ định bởi edges) và lặp lại bước 2.
6. Hết node hoạt động -> Run kết thúc.

## 7. Techniques - Kỹ thuật sử dụng
- **Automatic runtime tracing - Ghi vết runtime tự động:** Sử dụng cấu hình biến môi trường hệ thống để SDK tự động gửi dữ liệu trace qua HTTP về server LangSmith mà không cần bọc hàm hay viết code decorator giám sát thủ công.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/2_lab2.ipynb#L342-L344)
- **Purpose:** Khai báo cấu hình biến môi trường cho LangSmith.
- **Key logic & snippet:**
  - *Cấu hình file `.env`:*
    ```bash
    LANGSMITH_TRACING=true
    LANGSMITH_ENDPOINT=https://api.smith.langchain.com
    LANGSMITH_API_KEY=lsv2_pt_...
    LANGSMITH_PROJECT=agentic-track
    ```
  - *Python loading variables:*
    ```python
    # Nạp lại file .env để các biến môi trường LangSmith có hiệu lực
    load_dotenv(override=True)
    ```
    *Ghi chú:* Sau khi các biến môi trường này được nạp vào system environment, SDK của LangChain Core và LangGraph sẽ tự động phát hiện và gửi telemetry traces lên server của LangSmith một cách bất đồng bộ.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng LangSmith (Cloud Platform):**
  - *Pros (Ưu điểm):* Cài đặt siêu nhanh, giao diện tối ưu chuyên sâu cho hệ sinh thái LangChain, có sẵn playground để debug trực quan.
  - *Cons (Nhược điểm):* Giới hạn 5k traces/tháng đối với gói developer miễn phí, dữ liệu đẩy lên máy chủ bên thứ ba.
  - *When to choose (Khi nào chọn):* Dự án start-up, doanh nghiệp đã sử dụng LangChain và không bị giới hạn nghiêm ngặt về vị trí lưu trữ dữ liệu hội thoại.
- **Sử dụng Open Source Observability (ví dụ Phoenix, Langfuse):**
  - *Pros (Ưu điểm):* Tự lưu trữ (self-hosted), bảo mật dữ liệu tuyệt đối trong hạ tầng của doanh nghiệp, không giới hạn traces.
  - *Cons (Nhược điểm):* Tốn chi phí vận hành server riêng, mất công viết code kết nối SDK ngoài.
  - *When to choose (Khi nào chọn):* Dự án trong ngành tài chính, y tế có quy định bảo mật cao (HIPAA, GDPR).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Dashboard LangSmith trống trơn không nhận được dữ liệu.
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên điền thiếu một trong các biến môi trường (như quên đặt `LANGSMITH_TRACING=true`) hoặc không gọi `load_dotenv(override=True)` để nạp cấu hình mới.
- **Symptom - Dấu hiệu:** Chạy mã invoke không xuất hiện logs lỗi gì ở local nhưng server smith.langchain.com không có traces.
- **Fix / prevention - Cách sửa/phòng tránh:** Đảm bảo gọi nạp lại file `.env` và kiểm tra giá trị biến trong terminal bằng lệnh echo hoặc `os.getenv()`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Telemetry Cost & Latency:** Telemetry của Langsmith được gửi đi bất đồng bộ (asynchronously) thông qua các thread nền để đảm bảo việc ghi vết giám sát không làm tăng độ trễ (latency) của luồng xử lý chính trong ứng dụng agent của bạn.

## 12. Study Pack - Gói ôn tập
### Must remember
1. LangSmith trace tự động qua 4 dòng cấu hình biến môi trường trong file `.env`.
2. Một super-step là một bước lặp thực thi các node song song trên đồ thị.
3. `graph.invoke()` là một run hoàn chỉnh chứa một chuỗi các super-steps.
4. Reducer gộp state trong một run; Checkpointer chụp ảnh snapshot State lưu trữ giữa các super-steps.

### Self-check questions
1. Làm thế nào để kích hoạt tính năng tự động ghi vết của LangSmith trong code Python?
2. Định nghĩa khái niệm "super-step" trong LangGraph.
3. Khi nào hai node trong đồ thị thuộc về cùng một super-step?
4. Trình bày sự khác nhau giữa reducers và checkpointers.

### Flashcards
- **Q:** LangSmith trace tự động qua cơ chế nào mà không cần đổi code?
  **A:** Web UI thông qua biến môi trường hệ thống.
- **Q:** Các node chạy song song (parallel) nằm ở cùng một hay khác super-step?
  **A:** Nằm ở cùng một super-step.
- **Q:** Tần suất checkpointer chụp ảnh lưu trạng thái State là bao lâu một lần?
  **A:** Chụp lưu snapshot sau mỗi super-step.

### Interview Q&A nếu phù hợp
- **Q:** Hãy phân biệt rõ ràng vai trò và phạm vi hoạt động của Reducers và Checkpointers trong việc quản lý trạng thái của LangGraph.
  **A:** Reducers và Checkpointers quản lý trạng thái ở hai phạm vi khác nhau:
  1. **Reducers (Phạm vi trong một Run):** Hoạt động trong từng super-step của một lượt chạy. Khi các node hoàn thành công việc và trả về cập nhật, reducer chịu trách nhiệm gộp các thay đổi đó vào State hiện tại của bước chạy đó.
  2. **Checkpointers (Phạm vi giữa các Run/Steps):** Hoạt động ở ranh giới giữa các super-step và giữa các cuộc gọi `invoke` khác nhau. Sau mỗi super-step, checkpointer lưu lại một bản chụp (snapshot) đầy đủ của State tại thời điểm đó vào bộ nhớ (MemorySaver hoặc SQLite). Khi cuộc gọi `invoke` mới được kích hoạt với cùng một `thread_id`, checkpointer sẽ tải snapshot gần nhất lên để làm trạng thái xuất phát, giúp duy trì bộ nhớ hội thoại bền vững cho người dùng.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 83. Day 2 - LangGraph Memory and Time Travel - MemorySaver, SQLite and Replay

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cách nạp checkpointer lưu RAM, lưu database SQLite, inspect history và Time Travel Replay)
- Slide: Đã dùng (Slide W4D2 trang 11-13 về memory, checkpointers và thread ID)
- Code: Đã dùng (`2_lab2.ipynb` các phần cell MemorySaver, SqliteSaver, get_state, get_state_history, và time travel replay)
- Summary lịch sử: Đã dùng (Kế thừa từ bài 76, 77, 78, 79, 80, 81)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn cách lập trình tính năng ghi nhớ (memory) và lưu trữ bền vững (persistence) cho agent bằng LangGraph.
- Giải thích cơ chế: Mặc định mỗi cuộc gọi `invoke` là một turn chạy độc lập. Để lưu bộ nhớ qua các lượt gọi khác nhau, ta cung cấp một bộ lưu điểm kiểm soát (checkpointer) khi compile graph.
- Thực hành 2 loại checkpointers: `MemorySaver` (lưu checkpoint trong RAM, mất khi restart ứng dụng) và `SqliteSaver` (lưu checkpoint bền vững vào một file SQLite database `memory.db`, tồn tại lâu dài).
- Quản lý cuộc trò chuyện theo từng luồng: Sử dụng `thread_id` trong tham số `config` của hàm `invoke` để lưu trữ và tải lại đúng lịch sử của từng người dùng.
- Khám phá tính năng **Time Travel (Du hành thời gian)**: Vì checkpointer lưu snapshot sau từng super-step, ta có thể dùng `.get_state_history()` để xem lịch sử checkpoints và chỉ định `checkpoint_id` trong `config` để chạy lại mô hình từ một thời điểm chính xác trong quá khứ.
- Tích hợp giao diện Chatbot bằng Gradio UI đơn giản.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cơ chế checkpointing để duy trì bộ nhớ agent, phân biệt sự khác biệt về độ bền vững của `MemorySaver` và `SqliteSaver`, nắm được cấu trúc cấu hình `thread_id` và cơ chế time travel.
  - Practical goals: Cấu hình compile graph với checkpointer, kiểm tra trạng thái snapshot qua `.get_state()`, du hành thời gian bằng cách replay một `checkpoint_id` cụ thể, dựng UI Gradio cho chatbot.
  - What learner should be able to explain: Tại sao checkpointer giúp ta có bộ nhớ agent mà không cần chỉnh sửa bất kỳ dòng code logic nào trong các nodes hay LLM calls.

## 4. Previous Context - Liên hệ với bài trước
Tiếp nối lý thuyết super-step và checkpointer giới thiệu ở bài 81 để triển khai thực tế vào code Python.

## 5. Core Theory - Lý thuyết cốt lõi
- **MemorySaver:** Lớp checkpointer lưu trữ snapshot trong RAM của tiến trình, phù hợp cho môi trường phát triển (development) hoặc test nhanh.
- **SqliteSaver:** Lớp checkpointer lưu trữ snapshot bền vững vào cơ sở dữ liệu SQLite dưới dạng file vật lý.
- **thread_id:** Mã nhận diện duy nhất cho một luồng hội thoại cụ thể, giúp phân tách bộ nhớ của các phiên chat khác nhau.
- **Time travel - du hành thời gian:** Khả năng quay ngược trạng thái của đồ thị về một checkpoint trong quá khứ và tiếp tục hội thoại hoặc phân nhánh (branching) từ thời điểm đó.
- **get_state:** Hàm kiểm tra trạng thái snapshot hiện tại của đồ thị dựa trên `thread_id`.
- **get_state_history:** Hàm trả về toàn bộ danh sách các checkpoint snapshot trước đó của luồng hội thoại.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Sơ đồ Pipeline du hành thời gian (Time Travel Replay Flow):
1. Lấy lịch sử checkpoints bằng `graph.get_state_history(config)`.
2. Chọn một checkpoint cũ mong muốn, trích xuất `checkpoint_id` và danh sách tin nhắn tại thời điểm đó.
3. Tạo `replay_config` chứa cả `thread_id` và `checkpoint_id` mục tiêu.
4. Gọi `graph.invoke(None, replay_config)` (truyền `None` cho input để kích hoạt khôi phục luồng chạy cũ từ checkpoint).
5. Đồ thị được khôi phục tại đúng thời điểm đó, tiếp tục nhận input mới của người dùng và phát triển thành một nhánh hội thoại mới.

## 7. Techniques - Kỹ thuật sử dụng
- **Durable persistence context manager - Quản lý ngữ cảnh lưu trữ bền vững:** Sử dụng context manager `with SqliteSaver.from_conn_string("memory.db") as sql_memory:` khi compile graph để đảm bảo file database SQLite được đóng/mở tài nguyên an toàn.
- **Interactive chat session management - Quản lý phiên chat tương tác:** Cấu hình Gradio UI truyền `thread_id` tĩnh hoặc động tương ứng với phiên chat của người dùng để lưu giữ bộ nhớ hội thoại.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/4_langchain_langgraph/2_lab2.ipynb#L360-L502)
- **Purpose:** Lập trình checkpointer lưu RAM, lưu file SQLite, inspect lịch sử checkpoints, replay time travel, và dựng UI Gradio.
- **Key logic & snippets:**
  - *Cấu hình checkpointer MemorySaver:*
    ```python
    from langgraph.checkpoint.memory import MemorySaver

    memory = MemorySaver()
    # Compile graph kèm checkpointer lưu RAM
    graph = builder.compile(checkpointer=memory)

    # Định cấu hình thread_id cho phiên hội thoại
    config = {"configurable": {"thread_id": "conversation-1"}}
    graph.invoke({"messages": [{"role": "user", "content": "Hi, my name is Ed."}]}, config)
    # Lần invoke thứ 2 sẽ nhớ được tên Ed nhờ checkpointer nạp lại snapshot của thread_id
    second = graph.invoke({"messages": [{"role": "user", "content": "What is my name?"}]}, config)
    print(second["messages"][-1].content)
    ```
    *Ghi chú:* Nhờ `config` truyền `thread_id`, checkpointer tự nạp trạng thái cũ lên trước khi chạy, giúp mô hình nhớ tên "Ed" mà các node không cần code quản lý lịch sử trò chuyện.
  - *Cấu hình checkpointer SqliteSaver (Durable Persistence):*
    ```python
    from langgraph.checkpoint.sqlite import SqliteSaver

    # Sử dụng context manager để kết nối database SQLite vật lý
    with SqliteSaver.from_conn_string("memory.db") as sql_memory:
        durable_graph = builder.compile(checkpointer=sql_memory)
        sql_config = {"configurable": {"thread_id": "conversation-2"}}
        durable_graph.invoke({"messages": [{"role": "user", "content": "Remember that my favorite color is orange."}]}, sql_config)
        reply = durable_graph.invoke({"messages": [{"role": "user", "content": "What is my favorite color?"}]}, sql_config)
        print(reply["messages"][-1].content)
    ```
    *Ghi chú:* File SQLite `memory.db` được tạo ra trong thư mục dự án. Dữ liệu hội thoại sẽ tồn tại lâu dài ngay cả khi tiến trình Python bị tắt và khởi động lại.
  - *Inspect State và State History:*
    ```python
    # Lấy snapshot trạng thái hiện tại
    snapshot = graph.get_state(config)
    print("Messages stored so far:", len(snapshot.values["messages"]))

    # Lấy toàn bộ lịch sử các checkpoint snapshot của thread_id
    history = list(graph.get_state_history(config))
    print("Number of saved checkpoints:", len(history))
    ```
    *Ghi chú:* Mỗi super-step trôi qua sẽ tạo ra một checkpoint mới lưu trữ trong `history`.
  - *Du hành thời gian (Time Travel Replay):*
    ```python
    # Lấy một checkpoint cũ từ giữa lịch sử
    earlier = history[len(history) // 2]
    # Tạo config trỏ tới checkpoint_id của checkpoint cũ đó
    replay_config = {
        "configurable": {
            "thread_id": "conversation-1",
            "checkpoint_id": earlier.config["configurable"]["checkpoint_id"]
        }
    }
    # Gọi invoke(None) để khôi phục trạng thái đồ thị từ checkpoint_id đó
    resumed = graph.invoke(None, replay_config)
    ```
    *Ghi chú:* Bằng cách truyền `checkpoint_id`, đồ thị quay ngược thời gian về đúng thời điểm đó. Khi ta tiếp tục chat, cuộc hội thoại sẽ phát triển rẽ nhánh từ quá khứ.
  - *Gradio UI Chatbot:*
    ```python
    import gradio as gr

    def chat(user_input: str, history):
        config = {"configurable": {"thread_id": "gradio-session4"}}
        # Mỗi tin nhắn gửi lên kích hoạt graph.invoke với thread_id cố định
        result = graph.invoke({"messages": [{"role": "user", "content": user_input}]}, config)
        # Trả về câu trả lời của chatbot và dịch thuật tiếng Tây Ban Nha dạng in nghiêng
        return f"{result['messages'][-1].content}\n\n*{result['spanish']}*"

    gr.ChatInterface(chat).launch()
    ```
    *Ghi chú:* Gradio UI bọc hàm `chat` gọi `graph.invoke()` với `thread_id` cố định để duy trì bộ nhớ phiên chat của người dùng.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng SQLite Checkpointer (SqliteSaver):**
  - *Pros (Ưu điểm):* Lưu trữ bền vững thực sự, an toàn khi mất điện hoặc tắt app, dễ quản lý database file.
  - *Cons (Nhược điểm):* Tốc độ đọc/ghi đĩa chậm hơn so với RAM, cần dọn dẹp file SQLite thủ công khi database lớn.
  - *When to choose (Khi nào chọn):* Ứng dụng thực tế cần persistence bền bỉ.
- **Sử dụng Memory Checkpointer (MemorySaver):**
  - *Pros (Ưu điểm):* Tốc độ cực nhanh (in-memory), không sinh file rác trên đĩa cứng.
  - *Cons (Nhược điểm):* Thất thoát toàn bộ dữ liệu hội thoại khi tiến trình Python kết thúc.
  - *When to choose (Khi nào chọn):* Test nhanh, lập trình thử nghiệm, chạy unit tests.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Gọi invoke mà không truyền config chứa thread_id.
- **Root cause - Nguyên nhân gốc rễ:** Quên truyền `config` hoặc truyền một dictionary trống rỗng.
- **Symptom - Dấu hiệu:** Graph chạy bình thường nhưng không nhớ bất kỳ thông tin nào của tin nhắn trước, checkpointer không ghi nhận lịch sử.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn khởi tạo và truyền config có dạng `{"configurable": {"thread_id": "unique-id"}}` ở mọi cuộc gọi `.invoke()`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Mối liên hệ giữa Pydantic và JSON Schema:** Trong môi trường sản xuất thực tế (production), LangGraph hỗ trợ kết nối với cơ sở dữ liệu lớn như PostgreSQL thông qua `PostgresSaver` để quản lý hàng triệu `thread_id` song song một cách bền vững và bảo mật, thay thế cho SQLite (chỉ dùng cho local/single process).

## 12. Study Pack - Gói ôn tập
### Must remember
1. Checkpointer nạp trạng thái cũ của State dựa trên `thread_id` truyền trong config.
2. `MemorySaver` lưu RAM; `SqliteSaver` lưu file đĩa SQLite.
3. `get_state_history` trả về danh sách lịch sử checkpoint (mới nhất xếp trước).
4. Du hành thời gian (Time Travel) bằng cách truyền `checkpoint_id` và gọi `invoke(None)`.

### Self-check questions
1. Làm thế nào để duy trì bộ nhớ cho agent qua các cuộc gọi `invoke` khác nhau?
2. Nêu sự khác nhau giữa `MemorySaver` và `SqliteSaver`.
3. Tại sao khi du hành thời gian ta lại truyền tham số input là `None` cho hàm `invoke`?
4. Làm thế nào để lấy lịch sử toàn bộ các checkpoints của một cuộc hội thoại?

### Flashcards
- **Q:** File SQLite được sinh ra trong Lab 2 để lưu checkpoints có tên mặc định là gì?
  **A:** `memory.db`.
- **Q:** Trường config cấu hình bắt buộc dùng để định danh phiên hội thoại trong checkpointer là gì?
  **A:** `thread_id`.
- **Q:** Làm thế nào để lấy snapshot trạng thái hiện tại của đồ thị?
  **A:** Gọi `graph.get_state(config)`.

### Interview Q&A nếu phù hợp
- **Q:** Tại sao trong tính năng du hành thời gian (Time Travel Replay), khi khôi phục lại đồ thị từ một checkpoint trong quá khứ, ta lại gọi phương thức `graph.invoke(None, replay_config)` với input là `None`?
  **A:** Khi ta truyền input là `None` cùng với cấu hình `replay_config` chứa một `checkpoint_id` cụ thể, LangGraph hiểu rằng ta không muốn đẩy thêm thông tin mới vào đồ thị. Thay vào đó, LangGraph sẽ khôi phục chính xác trạng thái State tại thời điểm checkpoint đó được chụp, chạy lại các tác vụ còn dang dở của super-step đó (nếu có), và kết xuất ra kết quả của đồ thị tại điểm đó. Điều này giúp ta lấy lại snapshot sạch của quá khứ trước khi chèn tin nhắn mới để phát triển thành một nhánh hội thoại mới.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.
