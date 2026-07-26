# 76. Day 1 - LangChain Ecosystem Explained - The Four Layers for Building AI Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Hiểu bối cảnh khóa học và phân rã 4 layers)
- Slide: Đã dùng (Trang 1-6 về lịch sử và mô hình phân lớp)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: Không có (Đây là bài đầu tiên của Week 4)

## 2. Executive Summary - Tóm tắt cốt lõi
- Ed mở đầu Week 4 bằng việc mở rộng phạm vi học tập: Không chỉ học về LangGraph mà bao quát toàn bộ hệ sinh thái Agentic của LangChain (bao gồm LangChain Core, LangGraph, create_agent, và Deep Agents).
- Thuật ngữ "LangChain" dễ gây nhầm lẫn vì nó có thể đại diện cho: Công ty LangChain, framework mã nguồn mở, thư viện cụ thể `langchain-core`, hoặc toàn bộ hệ sinh thái sản phẩm (LangChain, LangGraph, LangSmith).
- Lịch sử phát triển: Bắt đầu từ dự án mã nguồn mở cuối năm 2022 của Harrison Chase, bùng nổ trong năm 2023 như một thư viện trừu tượng hóa LLM phổ biến nhất, ra mắt cú pháp LCEL (tháng 8/2023), phát hành LangGraph & LangSmith (đầu năm 2024), và có đợt nâng cấp lớn 1.0 (tháng 10/2025) định giá công ty ở mức 1.25 tỷ USD.
- Sự thay đổi vị thế: LangChain từng bị chỉ trích là quá cồng kềnh (heavyweight) so với các thư viện tối giản mới (ví dụ: `LightLLM`). Để giữ vững thị phần doanh nghiệp, LangChain đã chuyển dịch trọng tâm toàn diện sang Agentic AI.
- Hệ sinh thái LangChain gồm: Thư viện mã nguồn mở (LangChain, LangGraph), nền tảng giám sát (LangSmith - miễn phí hạn mức cơ bản), và hạ tầng triển khai managed (LangSmith Deployment - tên cũ là LangGraph Platform).
- Giới thiệu 4 lớp trừu tượng (4 abstraction layers) xây dựng agent: 
  1. **Layer 1 (LangChain Core):** Khối xây dựng thô (models, messages, tools).
  2. **Layer 2 (LangGraph):** Điều phối đồ thị trạng thái phụ thuộc (graphs, state, persistence).
  3. **Layer 3 (create_agent):** Agent loop đóng gói sẵn, giao diện dễ dùng.
  4. **Layer 4 (Deep Agents):** Agent harness cấp cao tự trị ("batteries-included").

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm được sơ đồ cấu trúc của hệ sinh thái LangChain và các dịch vụ đi kèm (LangSmith, LangSmith Deployment).
  - Phân biệt rõ ràng 4 lớp trừu tượng (abstraction layers) để xây dựng agent trong hệ sinh thái này.
  - Hiểu rõ ranh giới giữa kiểm soát chi tiết (control) ở các tầng thấp và sự tiện lợi (convenience) ở các tầng cao.
- **Practical goals - mục tiêu thực hành:**
  - Đánh giá và chọn lựa đúng lớp trừu tượng (Layer 1 đến Layer 4) phù hợp cho các dự án agent khác nhau.
- **What learner should be able to explain - người học cần giải thích được:**
  - Bốn lớp kiến trúc của LangChain agent hoạt động chồng lên nhau như thế nào.
  - Tại sao create_agent (Layer 3) thực chất lại tạo ra một graph của LangGraph (Layer 2) ở phía sau.

## 4. Previous Context - Liên hệ với bài trước
Bài học này bắt đầu một tuần học mới (Week 4: LangGraph & LangChain), nối tiếp các nền tảng tự xây dựng agent thủ công ở Week 1, sử dụng OpenAI Agents SDK ở Week 2, và điều phối tổ đội CrewAI ở Week 3. Đây là bước đệm lý thuyết quan trọng để định hình bối cảnh trước khi chuyển sang thực hành code.

## 5. Core Theory - Lý thuyết cốt lõi
- **LangChain Core:** Thư viện chứa các khối cơ bản như `ChatOpenAI`, messages, `@tool` decorator, và structured outputs. Đây là tầng cơ bản nhất (Layer 1), giúp bọc các cuộc gọi API đến LLM.
- **LangGraph:** Framework điều phối luồng làm việc dưới dạng đồ thị trạng thái phụ thuộc (StateGraph, nodes, edges, checkpointers). Hỗ trợ quản lý state và memory một cách bền vững (persistence).
- **create_agent:** Một hàm tiện ích nằm trong thư viện `langchain` (Layer 3), giúp lập trình viên tạo nhanh một agent loop truyền thống (LLM + tools + prompt) mà không cần tự cấu hình graph thủ công. Thực chất, nó sinh ra một đồ thị LangGraph được dựng sẵn.
- **Deep Agents:** Thư viện cấp cao nhất (Layer 4) giúp chạy các agent tự trị dài hạn (hỗ trợ sub-agents, tích hợp sẵn file system và danh sách to-do list), tập trung vào mục tiêu cuối (goal) thay vì luồng đi chi tiết.
- **LangSmith:** Nền tảng quan sát (observability), theo dõi dấu vết (traces), đánh giá (evals) và giám sát agent trong môi trường sản xuất (production).
- **LangSmith Deployment:** Dịch vụ cloud được quản lý (managed infrastructure) của LangChain để chạy các agent tự trị dài hạn (trước đây gọi là LangGraph Platform).

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Không có pipeline vận hành code trong bài lý thuyết này. Tuy nhiên, luồng tư duy phân tầng kiến trúc đi từ dưới lên (Bottom-up Abstraction Flow) như sau:
1. **Layer 1: Building Blocks (`langchain-core`):** Người dùng trực tiếp định nghĩa model, tin nhắn, tool và kiểm soát thủ công vòng lặp chạy tool bằng code của mình.
2. **Layer 2: Orchestration (`langgraph`):** Tổ chức các cuộc gọi LLM và xử lý tool thành các node và edge trên đồ thị trạng thái, tự động chuyển trạng thái.
3. **Layer 3: Agent Loop (`langchain`):** Đóng gói đồ thị ở Layer 2 thành một hàm khởi tạo đơn giản `create_agent` giúp lập trình viên chỉ cần truyền model, tools và prompt.
4. **Layer 4: Autonomous Harness (`deepagents`):** Chạy lặp agent tự trị cấp cao, trang bị sẵn hộp cát (sandbox) môi trường và khả năng ủy quyền cho sub-agents.

## 7. Techniques - Kỹ thuật sử dụng
- **Bottom-up abstraction selection - Lựa chọn lớp trừu tượng từ dưới lên:** Kỹ thuật đánh giá dự án để lựa chọn công cụ. Nếu cần kiểm soát hoàn toàn từng bước đi của tin nhắn và logic rẽ nhánh phức tạp, hãy chọn Layer 2 (LangGraph). Nếu chỉ cần một chatbot gọi tool đơn giản, chọn Layer 3 (`create_agent`) để tăng tốc độ phát triển.

## 8. Code Walkthrough - Phân tích code nếu có
Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Lựa chọn Layer 1 (LangChain Core):**
  - *Pros (Ưu điểm):* Kiểm soát tuyệt đối mọi thứ, không phụ thuộc vào tư duy thiết kế của framework bên thứ ba.
  - *Cons (Nhược điểm):* Tốn nhiều code để viết đi viết lại vòng lặp gọi tool và quản lý lịch sử trò chuyện.
  - *When to choose (Khi nào chọn):* Khi xây dựng các chức năng siêu nhỏ, hoặc tự phát triển framework agent của riêng mình.
- **Lựa chọn Layer 2 (LangGraph):**
  - *Pros (Ưu điểm):* Khả năng kiểm soát luồng cực kỳ chi tiết, hỗ trợ lưu checkpoint tự động và tính năng quay ngược thời gian (time travel).
  - *Cons (Nhược điểm):* Phức tạp, tốn thời gian thiết kế cấu trúc đồ thị (nodes, edges, state).
  - *When to choose (Khi nào chọn):* Khi agent có các logic rẽ nhánh, lặp vòng phức tạp và cần tính tin cậy tuyệt đối trong doanh nghiệp.
- **Lựa chọn Layer 3 (create_agent):**
  - *Pros (Ưu điểm):* Cực kỳ nhanh, cú pháp tối giản, dễ tiếp cận giống OpenAI SDK.
  - *Cons (Nhược điểm):* Bị bó buộc trong cấu trúc agent loop mặc định, khó tùy biến sâu luồng rẽ nhánh đặc thù.
  - *When to choose (Khi nào chọn):* Xây dựng nhanh các agent hỗ trợ (assistant) đơn giản trong thời gian ngắn.
- **Lựa chọn Layer 4 (Deep Agents):**
  - *Pros (Ưu điểm):* "Batteries-included", lập trình viên chỉ cần cung cấp ý định (intent), agent tự quản lý file system và phân việc cho sub-agents.
  - *Cons (Nhược điểm):* Ít kiểm soát nhất đối với luồng suy nghĩ chi tiết của model.
  - *When to choose (Khi nào chọn):* Xây dựng các tác vụ tự trị phức tạp cần truy cập hệ thống file và giải quyết bài toán dài hạn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Nhầm lẫn và import sai thư viện do cấu trúc tên gọi chồng chéo của LangChain.
- **Root cause - Nguyên nhân gốc rễ:** Hệ sinh thái phát triển quá nhanh, phiên bản v1.0 đại tu cấu trúc thư viện dẫn đến các tài liệu cũ (v0.x) trên mạng bị lỗi cú pháp khi áp dụng vào phiên bản mới.
- **Symptom - Dấu hiệu:** Lỗi `ImportError` hoặc không tìm thấy module khi cố gắng import các class từ package `langchain` thay vì `langchain-core` hoặc các package provider chuyên biệt (ví dụ: `langchain-openai`).
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn cập nhật tài liệu chính thức của bản 1.x, phân biệt rõ các package: `langchain-core` (nhẹ, chứa các giao diện cơ bản), các package tích hợp như `langchain-openai`, và framework điều phối `langgraph`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Sự trỗi dậy của các Lightweight Framework - Khung làm việc gọn nhẹ:** Trong giai đoạn 2024-2025, các nhà phát triển có xu hướng rời bỏ LangChain do cấu trúc cồng kềnh để chuyển sang dùng các thư viện nhẹ như `LightLLM` hoặc gọi API trực tiếp. Việc LangChain ra mắt LangGraph và Deep Agents là phản ứng chiến lược để giữ chân lập trình viên bằng cách cung cấp các công cụ thiết kế agent chất lượng cao mà các thư viện nhẹ không có sẵn.
- **Đại tu v1.0:** Bản cập nhật 1.0 chia nhỏ dự án lớn LangChain thành nhiều repo nhỏ hơn nhằm giúp các ứng dụng không cần dùng agent nâng cao chỉ cần import `langchain-core` để giảm dung lượng dependency (giảm slop).

## 12. Study Pack - Gói ôn tập
### Must remember
1. Hệ sinh thái LangChain bao gồm các framework mã nguồn mở (LangChain, LangGraph) và các nền tảng cloud (LangSmith, LangSmith Deployment).
2. LangChain Core (Layer 1) là nền tảng cơ bản nhất, bọc các lệnh gọi LLM thô.
3. LangGraph (Layer 2) là một framework điều phối độc lập (agnostic) dạng đồ thị phụ thuộc.
4. `create_agent` (Layer 3) là công cụ đóng gói sẵn chạy trên nền LangGraph.
5. Deep Agents (Layer 4) là agent tự trị dài hạn được trang bị sẵn môi trường làm việc (file system, to-do list).

### Self-check questions
1. Bốn lớp trừu tượng để xây dựng agent trong hệ sinh thái LangChain là gì?
2. Tại sao LangChain lại quyết định tái định vị thương hiệu thành một "Agent Engineering Platform"?
3. Điểm khác biệt cốt lõi giữa `LangChain Core` và `LangGraph` là gì?
4. Khi nào bạn nên chọn `create_agent` thay vì tự thiết kế một đồ thị `LangGraph` thủ công?
5. LangSmith Deployment (tên cũ là LangGraph Platform) được dùng cho mục đích gì?

### Flashcards
- **Q:** Lớp nào trong hệ sinh thái LangChain đóng vai trò là "dependency graph orchestration"?
  **A:** Layer 2 - LangGraph (`langgraph`).
- **Q:** Tên nền tảng quan sát, theo dõi traces và đánh giá agent của LangChain là gì?
  **A:** LangSmith.
- **Q:** create_agent thuộc lớp mấy và nó vận hành như thế nào ở phía sau?
  **A:** Thuộc Layer 3 (Agent). Phía sau nó tự động sinh ra và chạy một graph LangGraph (Layer 2).

### Interview Q&A nếu phù hợp
- **Q:** Nếu doanh nghiệp yêu cầu bạn xây dựng một agent có luồng xử lý rất nghiêm ngặt, ví dụ: bắt buộc phải qua bước duyệt thông tin của quản trị viên trước khi gọi tool thanh toán, bạn sẽ sử dụng công cụ nào trong hệ sinh thái LangChain?
  **A:** Tôi sẽ chọn Layer 2 (LangGraph). LangGraph cho phép định nghĩa các node (các bước xử lý) và edge (đường đi) một cách rõ ràng. Chúng ta có thể dễ dàng thiết kế một node "chờ duyệt" và tích hợp tính năng Human-in-the-loop (con người can thiệp) bằng cách sử dụng cơ chế `interrupt_before` của LangGraph, điều mà các layer cao hơn như create_agent khó tùy biến được.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể trong bài học lý thuyết này.

---

# 77. Day 1 - LangChain Core Basics - ChatOpenAI, Invoke, Stream and the Tool Decorator

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Chi tiết cách khởi tạo ChatOpenAI, invoke, stream và decorator `@tool`)
- Slide: Đã dùng (Slide W4D1 trang 7-8 về các core components)
- Code: Đã dùng (`1_lab1.ipynb` các phần cell imports, model call, streaming, custom provider, typed messages, tool definition)
- Summary lịch sử: Đã dùng (Bài 76 làm bối cảnh phân lớp)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học đi sâu vào thực hành các khối xây dựng cơ bản của Layer 1 (LangChain Core) bằng Python.
- Class `ChatOpenAI` đóng vai trò là adapter chuẩn để kết nối tới mô hình OpenAI hoặc bất kỳ API tương thích OpenAI nào (như OpenRouter).
- Phương thức `invoke` là giao diện tiêu chuẩn cho mọi thao tác thực thi đồng bộ (Runnable) trong LangChain để lấy kết quả hoàn chỉnh.
- Phương thức `stream` trả về generator phát ra các chunk nhỏ văn bản theo thời gian thực (streaming), cải thiện phản hồi giao diện.
- Giới thiệu các lớp tin nhắn có kiểu mạnh (typed messages) bao gồm `SystemMessage` và `HumanMessage` nhằm thay thế danh sách dictionary thô (`list` của `dict`), tăng tính an toàn và kỹ nghệ phần mềm.
- Decorator `@tool` cung cấp cách thức hiện đại, tường minh để định nghĩa công cụ (tool) từ hàm Python, tự sinh JSON schema từ docstring và type hints của hàm.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu giao diện Runnable và cơ chế thực thi thống nhất qua phương thức `invoke` và `stream`.
  - Nắm được lợi ích của typed messages so với dictionaries thô trong việc phát hiện lỗi tĩnh.
  - Hiểu cách decorator `@tool` biên dịch code Python thành metadata mô tả công cụ cho LLM.
- **Practical goals - mục tiêu thực hành:**
  - Khởi tạo và gọi thành công mô hình `ChatOpenAI` bằng cả `invoke` và `stream`.
  - Tạo một custom tool bằng decorator `@tool` và kiểm tra các thuộc tính metadata (`name`, `description`, `args`).
- **What learner should be able to explain - người học cần giải thích được:**
  - Cơ chế decorator `@tool` tự động chuyển đổi type hints và docstring của hàm Python thành JSON schema.

## 4. Previous Context - Liên hệ với bài trước
Bài học hiện thực hóa các khái niệm của Layer 1 (LangChain Core) đã giới thiệu ở bài 76. Đây là bước chuẩn bị code cơ sở để bài 78 tiếp theo tích hợp công cụ vào mô hình nhằm tạo ra agent hoàn chỉnh đầu tiên.

## 5. Core Theory - Lý thuyết cốt lõi
- **ChatOpenAI:** Class tích hợp trong package `langchain-openai` dùng để cấu hình và gọi các mô hình ngôn ngữ lớn tương thích chuẩn OpenAI.
- **Runnable Interface:** Giao diện chuẩn trong LangChain định nghĩa các phương thức thực thi thống nhất như `invoke`, `stream`, `batch`, `ainvoke`.
- **SystemMessage & HumanMessage:** Các lớp biểu diễn tin nhắn hệ thống và tin nhắn người dùng, giúp cấu trúc hội thoại đầu vào rõ ràng và có kiểu.
- **@tool decorator:** Bộ trang trí hàm Python biến hàm đó thành một đối tượng Runnable Tool trong LangChain Core. Nó tự động đọc docstring của hàm làm trường description, type hints của tham số làm trường args (JSON Schema).

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Thought flow thiết lập và tương tác cơ bản với LangChain Core:
1. **Khởi tạo:** Nạp API key từ môi trường -> Khởi tạo `llm = ChatOpenAI(model="...")`.
2. **Đầu vào:** Tạo danh sách tin nhắn dùng các class `SystemMessage` và `HumanMessage`.
3. **Thực thi:**
   - Hoặc gọi `llm.invoke(messages)` để nhận đối tượng tin nhắn đầu ra, nội dung nằm ở thuộc tính `.content`.
   - Hoặc lặp qua generator `llm.stream(prompt)` để in từng đoạn text nhỏ ngay khi nhận được.
4. **Khai báo Tool:** Định nghĩa hàm Python đi kèm type hints đầu vào/đầu ra và docstring chi tiết -> Gắn decorator `@tool` lên đầu hàm.

## 7. Techniques - Kỹ thuật sử dụng
- **Real-time token streaming - Stream token thời gian thực:** Sử dụng vòng lặp `for chunk in llm.stream(...)` và in nội dung với `end=""` và `flush=True` để tối ưu hóa trải nghiệm người dùng, tạo cảm giác phản hồi tức thì.
- **Self-documenting tool creation - Tạo công cụ tự tài liệu hóa:** Kỹ thuật tận dụng chính tài liệu docstring và type hints của hàm làm tài nguyên mô tả công cụ cho LLM. Yêu cầu docstring phải mô tả thật rõ ràng và type hints phải cụ thể để mô hình không gọi sai tham số.

## 8. Code Walkthrough - Phân tích code nếu có
### File: `1_lab1.ipynb`
- **Purpose:** Khởi tạo mô hình, gọi mô hình (invoke và stream), truyền tin nhắn có kiểu, và định nghĩa tool.
- **Key logic & snippet:**
  - *Khởi tạo và invoke cơ bản:*
    ```python
    from langchain_openai import ChatOpenAI
    # Khởi tạo instance ChatOpenAI bọc mô hình
    llm = ChatOpenAI(model="gpt-5.4-mini")
    message = "In 1 sentence, what does it mean for an AI Agent to be autonomous"
    # Gọi invoke đồng bộ
    reply = llm.invoke(message)
    print(reply.content)
    ```
    *Ghi chú:* Phương thức `invoke` gửi message tới LLM và trả về đối tượng tin nhắn đầu ra, nội dung nằm ở thuộc tính `.content`.
  - *Streaming kết quả:*
    ```python
    # Sử dụng stream thay vì invoke và lặp qua các chunk
    for chunk in llm.stream("Tell me a two line poem about autonomous agents"):
        print(chunk.content, end="", flush=True)
    ```
    *Ghi chú:* Tiết kiệm thời gian chờ đợi bằng cách in nội dung chunk ngay khi LLM trả về.
  - *Khởi tạo API OpenRouter:*
    ```python
    import os
    openrouter_llm = ChatOpenAI(
        model="anthropic/claude-haiku-4.5",
        base_url="https://openrouter.ai/api/v1",
        api_key=os.getenv("OPENROUTER_API_KEY"),
    )
    ```
    *Ghi chú:* Chứng minh tính linh hoạt của `ChatOpenAI` when cấu hình `base_url` để gọi mô hình của Anthropic qua OpenRouter.
  - *Sử dụng tin nhắn có kiểu (Typed Messages):*
    ```python
    from langchain_core.messages import HumanMessage, SystemMessage
    # Khai báo hội thoại có cấu trúc bằng danh sách các đối tượng message
    messages = [
        SystemMessage("You are a terse assistant who answers in exactly five words."),
        HumanMessage("What is the capital of France?"),
    ]
    print(llm.invoke(messages).content)
    ```
    *Ghi chú:* Tránh lỗi chính tả so với plain dicts nhờ cơ chế gợi ý code của IDE trên các lớp `SystemMessage` và `HumanMessage`.
  - *Định nghĩa Tool:*
    ```python
    from langchain_core.tools import tool

    @tool
    def get_share_price(symbol: str) -> float:
        """Return the current share price for a given ticker symbol."""
        fake_prices = {"AAPL": 241.5, "GOOG": 168.2, "AMZN": 198.0}
        return fake_prices.get(symbol.upper(), 0.0)

    print("name:", get_share_price.name)
    print("description:", get_share_price.description) # Lấy từ docstring
    print("args:", get_share_price.args)               # Sinh ra từ symbol: str
    ```
    *Ghi chú:* Decorator `@tool` biến hàm thành đối tượng tool. JSON schema lưu ở thuộc tính `.args` tự động lấy thông tin type hints của đối số `symbol`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Sử dụng Typed Message Objects (`SystemMessage`, `HumanMessage`):**
  - *Pros (Ưu điểm):* Code chuẩn mực kỹ nghệ, hạn chế gõ sai tên khóa tin nhắn, được IDE hỗ trợ nhắc mã tốt.
  - *Cons (Nhược điểm):* Phải viết nhiều import, code trông dài dòng hơn một chút.
  - *When to choose (Khi nào chọn):* Khi viết mã nguồn dự án production, cần kiểm thử tĩnh (static analysis) chặt chẽ.
- **Sử dụng Plain Dictionaries (`{"role": "user", ...}`):**
  - *Pros (Ưu điểm):* Ngắn gọn, quen thuộc vì giống hoàn toàn chuẩn OpenAI API gốc.
  - *Cons (Nhược điểm):* Không có nhắc mã từ IDE, dễ gõ sai `role` hoặc `content`.
  - *When to choose (Khi nào chọn):* Khi viết mã nhanh trong Jupyter Notebook hoặc kịch bản chạy thử nghiệm ngắn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** LLM truyền sai kiểu tham số hoặc không hiểu cách dùng tool.
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên không định nghĩa type hint cho tham số đầu vào của hàm Python hoặc viết docstring quá sơ sài.
- **Symptom - Dấu hiệu:** Mô hình gọi tool nhưng truyền giá trị không đúng định dạng (ví dụ: truyền string trong khi hàm yêu cầu float), dẫn đến crash code Python.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn chỉ định type hints đầy đủ cho tham số đầu vào và viết docstring rõ ràng mô tả rõ nhiệm vụ của tool.

## 11. Knowledge Extension - Kiến thức mở rộng
- **LCEL vs Direct Invocation:** LangChain từng quảng bá rất mạnh cú pháp LCEL (ví dụ: `prompt | llm | parser`), tuy nhiên trong thực tế viết agent có chứa nhiều câu lệnh rẽ nhánh và gọi công cụ, việc sử dụng các phương thức gọi trực tiếp như `invoke` hoặc `stream` được các kỹ sư ưa chuộng hơn vì dễ debug, dễ đặt điểm ngắt (breakpoints) kiểm tra giá trị.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `ChatOpenAI` là lớp adapter tương thích chuẩn OpenAI dùng cho nhiều provider.
2. `invoke` dùng cho cuộc gọi lấy kết quả toàn vẹn; `stream` dùng cho luồng dữ liệu thời gian thực.
3. Class `SystemMessage`, `HumanMessage` giúp tăng tính kỹ nghệ cho tin nhắn.
4. `@tool` decorator tự động dịch docstring thành mô tả tool và type hints thành tham số.

### Self-check questions
1. Phương thức nào của Runnable trong LangChain trả về kết quả hoàn chỉnh cùng một lúc?
2. Hãy chỉ ra điểm khác nhau giữa plain dict và typed messages trong LangChain.
3. Làm thế nào để decorator `@tool` biết được cấu trúc tham số đầu vào của công cụ?
4. class `ChatOpenAI` có thể cấu hình để gọi các mô hình trên OpenRouter như thế nào?

### Flashcards
- **Q:** Giao diện thực thi thống nhất của LangChain có tên là gì?
  **A:** Runnable Interface.
- **Q:** class nào dùng để biểu diễn tin nhắn hệ thống (system prompt) trong LangChain Core?
  **A:** `SystemMessage`.
- **Q:** Thuộc tính nào trên đối tượng `@tool` chứa schema JSON của các đối số đầu vào?
  **A:** Thuộc tính `.args`.

### Interview Q&A nếu phù hợp
- **Q:** Bạn hãy giải thích cơ chế tự động sinh schema của decorator `@tool` trong LangChain Core. Tại sao docstring lại cực kỳ quan trọng trong cơ chế này?
  **A:** Khi ta gắn `@tool` lên một hàm Python, decorator này sử dụng kỹ thuật phản chiếu mã nguồn (reflection/introspection) để đọc chữ ký của hàm. Nó phân tích các type hints của tham số (ví dụ `symbol: str`) để dựng thành JSON Schema đặc tả kiểu dữ liệu đầu vào. Đồng thời, nó lấy chuỗi tài liệu `docstring` của hàm làm mô tả (description) cho công cụ. Docstring cực kỳ quan trọng vì đây là thông tin duy nhất được gửi tới LLM để mô hình hiểu được "khi nào cần dùng công cụ này" và "công cụ này giải quyết bài toán gì". Nếu docstring sơ sài hoặc không rõ nghĩa, mô hình sẽ không nhận diện được ngữ cảnh để gọi công cụ phù hợp.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.

---

# 78. Day 1 - Bind Tools and Structured Outputs - Your First LangChain AI Agent

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (Cơ chế bind_tools, vòng lặp chạy tool bằng tay, và with_structured_output)
- Slide: Đã dùng (Slide W4D1 trang 8 về tool binding và loop)
- Code: Đã dùng (`1_lab1.ipynb` các cell liên kết tool, vòng lặp chạy tool bằng tay và structured output dùng class Pydantic Company)
- Summary lịch sử: Đã dùng (Bài 76 và 77 làm bối cảnh cơ sở)

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn kết hợp mô hình LLM và các tool để tạo ra một AI Agent hoàn chỉnh đầu tiên chạy trên LangChain Core (Layer 1).
- Phương thức `bind_tools` giúp liên kết các đối tượng `@tool` vào LLM, tạo ra thực thể `llm_with_tools`.
- Phân tích cơ chế chạy tool: LLM khi nhận diện câu hỏi cần tool sẽ không tự chạy code Python. Mô hình chỉ trả về đối tượng `AIMessage` chứa các yêu cầu gọi tool trong trường `.tool_calls`. Lập trình viên phải tự viết vòng lặp gọi hàm Python thô, bọc kết quả vào `ToolMessage`, rồi gọi lại LLM lần thứ 2 để nhận câu trả lời cuối.
- Khám phá tính năng Structured Outputs thông qua phương thức `with_structured_output`, nhận một class định nghĩa từ `BaseModel` của Pydantic để ép định dạng đầu ra của LLM thành một object Python đã parse hoàn chỉnh.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm được bản chất của luồng gọi công cụ thủ công trong hệ thống LLM.
  - Hiểu vai trò của `ToolMessage` và tại sao nó bắt buộc phải map khớp ID cuộc gọi tool (`tool_call_id`).
  - Hiểu cách thức hoạt động của tính năng ép cấu trúc đầu ra `with_structured_output`.
- **Practical goals - mục tiêu thực hành:**
  - Triển khai thành công một vòng lặp chạy tool bằng tay (Manual Tool Loop) trong Python.
  - Sử dụng Pydantic để ép mô hình trả về một đối tượng Python có cấu trúc và truy xuất trực tiếp các thuộc tính của nó.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao mô hình LLM cần cả `AIMessage` và `ToolMessage` ở lượt gọi thứ hai để hoàn thành câu trả lời.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp việc định nghĩa tool bằng `@tool` của bài 77 để tiến hành liên kết (`bind_tools`) và dựng agent hoàn chỉnh. Đây là tiền đề cực kỳ quan trọng để hiểu được "nắp capo" của agent trước khi học cách tự động hóa vòng lặp này bằng LangGraph ở Day 2.

## 5. Core Theory - Lý thuyết cốt lõi
- **bind_tools:** Phương thức bọc ngoài của LLM để thông báo danh sách các công cụ khả dụng cho mô hình dưới dạng JSON Schema.
- **tool_calls:** Danh sách các yêu cầu gọi công cụ được mô hình trả về trong đối tượng `AIMessage` khi nó nhận định câu hỏi cần thông tin từ tool. Mỗi yêu cầu chứa: `name`, `args`, và một `id` duy nhất.
- **ToolMessage:** Lớp tin nhắn trong LangChain bọc kết quả trả về từ code Python của tool. Yêu cầu bắt buộc phải truyền `tool_call_id` khớp với `id` của yêu cầu gọi tool ban đầu.
- **with_structured_output:** Phương thức ép mô hình trả về dữ liệu tuân thủ một Pydantic class hoặc JSON schema định sẵn, giúp tự động parse chuỗi JSON thô thành object Python.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình của Vòng lặp chạy Tool bằng tay (Manual Tool Execution Loop):
```
[User Input] 
      │
      ▼
llm_with_tools.invoke(HumanMessage)
      │
      ▼
Nhận về AIMessage (chứa tool_calls trong .tool_calls)
      │
      ├─────────────────────────────────────────────────┐
      ▼                                                 ▼
Lưu AIMessage vào conversation                     Trích xuất call["name"], call["args"], call["id"]
      │                                                 │
      │                                                 ▼
      │                                            Thực thi tool Python thô:
      │                                            result = tool.invoke(call["args"])
      │                                                 │
      │                                                 ▼
      │                                            Bọc kết quả vào ToolMessage:
      │                                            ToolMessage(content=result, tool_call_id=id)
      │                                                 │
      ▼                                                 ▼
[conversation] ◄────────────────────────────────────────┘
 (Tích lũy: HumanMessage + AIMessage + ToolMessage)
      │
      ▼
llm_with_tools.invoke(conversation) (gọi lần 2)
      │
      ▼
[Final AIMessage] (Câu trả lời cuối cùng chứa thông tin của tool)
```

## 7. Techniques - Kỹ thuật sử dụng
- **Manual Conversation State Management - Quản lý trạng thái hội thoại thủ công:** Kỹ thuật tích lũy các tin nhắn theo đúng trình tự log hội thoại của LLM. Trình tự bắt buộc: `HumanMessage` -> `AIMessage` (chứa tool_call request) -> `ToolMessage` (chứa tool response). Thiếu bất kỳ tin nhắn nào trong luồng sẽ gây crash API hoặc lỗi logic.
- **Pydantic schema mapping - Ánh xạ schema Pydantic:** Sử dụng `llm.with_structured_output(PydanticModel)` để LLM tự động sử dụng tính năng JSON Schema của OpenAI, đảm bảo cấu trúc dữ liệu trả về 100% khớp với định nghĩa của code Python.

## 8. Code Walkthrough - Phân tích code nếu có
### File: `1_lab1.ipynb`
- **Purpose:** Liên kết công cụ, thực thi luồng lặp tool thủ công và ép đầu ra cấu trúc.
- **Key logic & snippet:**
  - *Tool Binding & Tool Call Request:*
    ```python
    # Liên kết tool get_share_price vào LLM
    llm_with_tools = llm.bind_tools([get_share_price])
    # Thực hiện gọi invoke lần 1
    response = llm_with_tools.invoke("What is the share price of Amazon?")
    print("content:", repr(response.content))
    print("tool_calls:", response.tool_calls)
    ```
    *Ghi chú:* Ở lượt gọi đầu, `.content` trả về chuỗi rỗng `""`. LLM chỉ sinh ra yêu cầu gọi công cụ ở trường `.tool_calls` dưới dạng `[{'name': 'get_share_price', 'args': {'symbol': 'AMZN'}, 'id': 'call_...'}]`.
  - *Manual Tool Loop:*
    ```python
    from langchain_core.messages import ToolMessage

    # Lịch sử hội thoại bắt đầu bằng câu hỏi của user
    conversation = [HumanMessage("What is the share price of Amazon?")]
    ai_message = llm_with_tools.invoke(conversation)
    # Lưu AIMessage (chứa yêu cầu gọi tool của LLM) vào lịch sử
    conversation.append(ai_message)

    # Chạy tool Python bằng tay
    for call in ai_message.tool_calls:
        if call["name"] == "get_share_price":
            result = get_share_price.invoke(call["args"])
            # Bọc kết quả vào ToolMessage và khớp ID
            conversation.append(ToolMessage(content=str(result), tool_call_id=call["id"]))

    # Gửi lại toàn bộ lịch sử để LLM tổng hợp câu trả lời
    final = llm_with_tools.invoke(conversation)
    print(final.content)
    ```
    *Ghi chú:* `ToolMessage` nhận `content=str(result)` (phải là string) và truyền `tool_call_id` khớp với ID từ yêu cầu của LLM. Lượt gọi thứ hai sẽ trả về câu trả lời cuối cùng.
  - *Structured Outputs với Pydantic:*
    ```python
    from pydantic import BaseModel, Field

    # Định nghĩa cấu trúc dữ liệu mong muốn
    class Company(BaseModel):
        name: str = Field(description="The company name")
        ticker: str = Field(description="The stock ticker symbol")
        founded_year: int = Field(description="The year the company was founded")

    # Ép LLM xuất ra dạng Company
    structured_llm = llm.with_structured_output(Company)
    company = structured_llm.invoke("Tell me about Amazon the technology company")
    print(company)
    print("Just the ticker:", company.ticker)
    ```
    *Ghi chú:* Phương thức `with_structured_output` ẩn hoàn toàn việc parse chuỗi JSON thô. Kết quả trả về là một instance của `Company`, ta có thể gọi trực tiếp `company.ticker`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Tự viết Manual Tool Loop (Layer 1):**
  - *Pros (Ưu điểm):* Hiểu rõ tường tận cấu trúc trao đổi tin nhắn, dễ dàng chèn mã kiểm soát tùy biến ở giữa quá trình gọi LLM.
  - *Cons (Nhược điểm):* Code lặp lại nhiều, dễ xảy ra lỗi nếu quản lý danh sách tin nhắn không chuẩn.
  - *When to choose (Khi nào chọn):* Khi viết các script tiện ích siêu nhẹ, không muốn cài đặt thêm dependency `langgraph`.
- **Sử dụng LangGraph (Layer 2) hoặc create_agent (Layer 3):**
  - *Pros (Ưu điểm):* Tự động hóa hoàn toàn vòng lặp chạy tool, hỗ trợ quản lý trạng thái phức tạp, lưu lịch sử tự động.
  - *Cons (Nhược điểm):* Bọc code qua nhiều tầng thư viện làm tăng độ phức tạp khi debug lỗi nội bộ.
  - *When to choose (Khi nào chọn):* Các ứng dụng agent thực tế trong sản xuất.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - Lỗi thường gặp:** Lỗi API cấu trúc tin nhắn không hợp lệ từ nhà cung cấp mô hình.
- **Root cause - Nguyên nhân gốc rễ:** Lập trình viên quên không `append` đối tượng `AIMessage` (chứa yêu cầu gọi tool) vào lịch sử trò chuyện, mà chỉ gửi `HumanMessage` và `ToolMessage` ở lượt gọi thứ hai. Hoặc quên không truyền `tool_call_id` vào `ToolMessage`.
- **Symptom - Dấu hiệu:** Lỗi crash chương trình kèm thông báo từ OpenAI API: `BadRequestError: Invalid parameter: messages...`.
- **Fix / prevention - Cách sửa/phòng tránh:** Luôn đảm bảo lịch sử hội thoại có cấu trúc tuần tự: `HumanMessage` -> `AIMessage` (chứa tool_calls) -> `ToolMessage` (chứa kết quả chạy tool thô tương ứng với id).

## 11. Knowledge Extension - Kiến thức mở rộng
- **Mối liên hệ giữa Pydantic và JSON Schema:** `with_structured_output` thực chất kích hoạt tính năng `response_format` chuẩn JSON Schema hoặc Function Calling của API OpenAI ở tầng dưới. Nó giúp đảm bảo tính deterministic (xác định) của cấu trúc đầu ra, giải quyết triệt để lỗi sinh JSON thiếu ngoặc hay sai cấu trúc trường của các mô hình đời cũ.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `bind_tools` thông báo cho LLM biết các công cụ khả dụng thông qua JSON Schema.
2. `ToolMessage` là class bọc kết quả thực thi tool thô của Python.
3. Luôn luôn giữ đúng trình tự tin nhắn: `HumanMessage` -> `AIMessage` -> `ToolMessage`.
4. `with_structured_output` bọc ngoài mô hình để tự động parse đầu ra thành object Pydantic.

### Self-check questions
1. Tại sao LLM chỉ trả về yêu cầu gọi tool ở `.tool_calls` mà không tự chạy hàm Python?
2. Trình bày 3 loại tin nhắn tối thiểu cần có trong danh sách tin nhắn ở lượt gọi thứ 2 để LLM trả lời được câu hỏi cần tool.
3. Vai trò của tham số `tool_call_id` trong `ToolMessage` là gì?
4. Làm thế nào để cấu hình mô hình tự động chuyển đổi chuỗi JSON trả về thành một đối tượng Pydantic có kiểu cụ thể?

### Flashcards
- **Q:** Hàm nào dùng để ép LLM trả về một đối tượng có cấu trúc định sẵn?
  **A:** `with_structured_output`.
- **Q:** Thuộc tính nào của `AIMessage` chứa các yêu cầu gọi công cụ từ mô hình?
  **A:** `.tool_calls`.
- **Q:** Nếu quên append `AIMessage` chứa yêu cầu gọi tool vào lịch sử trước khi gửi `ToolMessage`, lỗi gì sẽ xảy ra?
  **A:** Lỗi BadRequestError từ API nhà cung cấp do cấu trúc tin nhắn không hợp lệ (mô hình không thể map kết quả tool với yêu cầu gọi tool nào).

### Interview Q&A nếu phù hợp
- **Q:** Tại sao LangChain Core lại tách biệt phương thức `bind_tools` và việc thực thi tool thực tế (lập trình viên phải tự viết code chạy tool thô trong Python)? Lợi ích của thiết kế này là gì?
  **A:** Thiết kế tách biệt này mang lại 2 lợi ích cốt lõi:
  1. **Tính độc lập của môi trường (Sandbox & Security):** Mô hình LLM chạy trên máy chủ đám mây của nhà cung cấp (như OpenAI) nên không thể và không nên tự ý chạy code Python trực tiếp trên máy chủ cục bộ của lập trình viên vì lý do bảo mật. Việc tách biệt giúp máy chủ LLM chỉ làm nhiệm vụ tính toán, quyết định "muốn chạy tool gì", còn việc thực thi thực tế diễn ra an toàn trong môi trường local của ta.
  2. **Kiểm soát và Can thiệp:** Lập trình viên có toàn quyền kiểm soát quá trình thực thi: có thể thêm log, gác cổng bảo mật, kiểm tra quyền truy cập của người dùng trước khi chạy hàm Python, hoặc thậm chí thay thế kết quả chạy tool mà mô hình không hề hay biết. Đây chính là nền tảng để xây dựng các cơ chế bảo mật và Human-in-the-loop cho agent.

## 13. Missing Inputs - Còn thiếu gì
Không có thông tin thiếu hụt đáng kể.
