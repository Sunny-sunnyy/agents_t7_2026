# The Sidekick - Autonomous AI Coworker

Tài liệu này cung cấp cái nhìn toàn diện và chi tiết về dự án **The Sidekick (AI Coworker tự chủ)** - sản phẩm của Week 4 Day 5 thuộc khóa học "AI Engineer Agentic Track: The Complete Agent & MCP Course". 

Dựa trên triết lý thiết kế hệ thống hiện đại, tài liệu này sẽ làm rõ kiến trúc, cách thức vận hành của từng module, cơ chế phối hợp tạo slide tự động, và hướng dẫn lập trình chi tiết để giải quyết các bài tập thực hành nâng cao.

---

## 1. Mục đích chính của dự án & Triết lý Stack-not-a-ladder

### 1.1. Mục đích chính
Mục tiêu của Sidekick là tạo ra một **AI Coworker** thực sự tự chủ, có thể nhận một yêu cầu mở của con người cùng tiêu chí thành công (Success Criteria), tự lập kế hoạch hoạt động, tương tác với thế giới thực qua trình duyệt Web và hệ thống tệp tin, tự kiểm tra chất lượng công việc của mình, và chỉ bàn giao kết quả khi đã thỏa mãn các yêu cầu đề ra.

### 1.2. Triết lý Stack-not-a-ladder (Ngăn xếp không phải thang leo)
Trong lĩnh vực lập trình AI Agent, các framework thường có xu hướng ép lập trình viên phải làm việc ở một tầng trừu tượng duy nhất (ví dụ: chỉ dùng Layer 4 với các Harness đóng gói sẵn, hoặc chỉ dùng Layer 2 để tự vẽ từng node và cạnh của đồ thị).

Sidekick thực thi triết lý **Stack-not-a-ladder**: tự do lựa chọn độ cao trừu tượng phù hợp cho từng thành phần của hệ thống:
*   **Layer 3 (Agent Loop Cơ bản):** Sử dụng `create_agent` để nhanh chóng có được một Worker agent thông minh, có to-do list, bộ lọc bảo mật PII, và cơ chế tự phục hồi lỗi thông qua middleware mà không cần lập trình lại từ đầu.
*   **Layer 2 (Custom Orchestration Loop):** Bọc ngoài Worker bằng một vòng lặp đánh giá (Evaluator Loop) và thiết lập bộ lưu trữ trạng thái (InMemorySaver checkpointer) để kiểm soát luồng chạy của ứng dụng Gradio UI và cơ chế Human-in-the-Loop.
*   **Layer 1 (Execution):** Kết nối trực tiếp đến các công cụ phần cứng/phần mềm cục bộ (Serper Search, Wikipedia, Pushover) và các hệ thống bên ngoài thông qua giao thức Model Context Protocol (MCP Sessions).

Việc kết hợp Layer 3 Worker và Layer 2 Evaluator ngoài giúp nhà phát triển giữ được code ngắn gọn, sạch sẽ mà vẫn kiểm soát tuyệt đối được chất lượng và giao diện UI.

---

## 2. Kiến trúc tổng quan (High-Level Architecture)

Dưới đây là sơ đồ kiến trúc thực tế của hệ thống Sidekick:

```mermaid
graph TB
    subgraph "UI Layer (app.py & styles.py)"
        GRADIO["Gradio 6 Web UI"]
        CHAT["Chatbot Panel<br/>(Hội thoại)"]
        TODO["Plan Panel<br/>(To-Do cập nhật real-time)"]
        APPROVE["Approve Button<br/>(Giao diện HITL)"]
    end

    subgraph "Layer 2 - Custom Orchestration (sidekick.py)"
        USER_IN["User Request + Success Criteria"]
        EVAL["Evaluator (LLM-as-a-Judge)<br/>ChatOpenAI + Structured Output"]
        LOOP["Evaluator Loop<br/>(Max 3 attempts)"]
        MEM["InMemorySaver<br/>(Checkpointer)"]
    end

    subgraph "Layer 3 - Worker Agent (sidekick.py)"
        WORKER["Worker Agent<br/>(create_agent)"]
        
        subgraph "Middleware Stack"
            MW1["TolerateToolErrors"]
            MW2["TodoListMiddleware"]
            MW3["PIIMiddleware (email)"]
            MW4["PIIMiddleware (credit_card)"]
            MW5["ModelCallLimitMiddleware (30)"]
            MW6["HumanInTheLoopMiddleware"]
        end
    end

    subgraph "Layer 1 - Tools Layer (sidekick_tools.py)"
        subgraph "MCP Servers (Persistent)"
            PW["Playwright Browser Server<br/>(~35 tools)"]
            FS["Filesystem Server<br/>(~5 tools)"]
        end
        subgraph "LangChain Community Tools"
            SEARCH["Google Serper Search"]
            WIKI["Wikipedia Lookup"]
        end
        subgraph "Custom Tools"
            PUSH["send_push_notification<br/>(Pushover API)"]
            HUMAN["request_human_help<br/>(HITL bypass)"]
        end
    end

    USER_IN --> GRADIO
    GRADIO --> WORKER
    WORKER --> PW & FS & SEARCH & WIKI & PUSH & HUMAN
    WORKER --> EVAL
    EVAL --> LOOP
    LOOP -->|"Chưa đạt"| WORKER
    LOOP -->|"Đạt / Cần hỏi người dùng"| GRADIO
    GRADIO --> CHAT & TODO & APPROVE
    WORKER -.-> MEM
```

### Các thành phần chính trong kiến trúc:
*   **Worker Agent:** Lõi xử lý tác vụ chính, thực thi các tool và cập nhật trạng thái công việc.
*   **Evaluator (LLM Judge):** Đóng vai trò phản biện, chạy độc lập với Worker, kiểm tra sản phẩm đầu ra và đối chiếu với tiêu chí thành công.
*   **MCP Sessions (Persistent):** Giữ nguyên trạng thái của trình duyệt Chrome (cookie, phiên đăng nhập) qua nhiều tool call liên tiếp.
*   **Gradio Web UI:** Cung cấp trải nghiệm tương tác thời gian thực, đồng bộ hóa kế hoạch và nút phê duyệt human-in-the-loop.

---

## 3. Cấu trúc thư mục dự án

Cấu trúc toàn bộ thư mục của dự án để phục vụ thực nghiệm và học tập:

```
4_langchain_langgraph/
├── 1_lab1.ipynb              # Lab 1 - Layer 1: Gọi LLM trực tiếp và thiết kế prompt cơ bản
├── 2_lab2.ipynb              # Lab 2 - Layer 2: Xây dựng đồ thị bằng LangGraph thủ công
├── 3_lab3.ipynb              # Lab 3 - Layer 3: Sử dụng create_agent và các middleware đóng gói
├── 4_lab4.ipynb              # Lab 4 - Layer 4: Deep Agents và Harness mặc định của framework
├── 5_lab5.ipynb              # Lab 5 - Sidekick: File notebook thực nghiệm từng bước của Sidekick
├── sidekick.py               # Module code trung tâm: Worker, Evaluator và luồng chạy chính
├── sidekick_tools.py         # Module tools: Persistent MCP client, custom tools và API wrappers
├── app.py                    # Giao diện Web UI Gradio 6
├── styles.py                 # Định nghĩa theme, mã CSS và đoạn JS ép Light Mode cho Gradio
├── slide_kit.py              # Công cụ tạo slide PowerPoint Voltway Research bằng python-pptx
├── sandbox/                  # Thư mục sandbox dành cho Filesystem MCP đọc/ghi
│   └── skills/
│       └── fleet-slide/
│           ├── SKILL.md      # Skill chỉ dẫn hệ thống tạo slide cho thiết bị fleet analyst
│           └── logo.png      # Logo của thương hiệu giả tưởng Voltway Research
└── tai_lieu/                 # Thư mục chứa các file tài liệu summary và README
    ├── day1_summary.md
    ├── day2_summary.md
    ├── day3_summary.md
    ├── day4_summary.md
    ├── day5_summary.md
    ├── README_Project.md
    └── Readme_Project_Gemini.md  # <-- File hướng dẫn chi tiết này
```

---

## 4. Phân tích chi tiết từng Module mã nguồn

### 4.1. sidekick_tools.py - Quản lý công cụ và MCP Sessions
Module này đảm nhận vai trò thiết lập, gộp nhóm và quản lý vòng đời của toàn bộ 41 tools.

#### Class `McpSessions`
MCP hoạt động trên giao thức stdio bất đồng bộ. Nếu mỗi lần gọi tool chúng ta lại mở và đóng phiên, trình duyệt Chrome của Playwright sẽ liên tục khởi động lại, gây mất lịch sử duyệt web và rất tốn tài nguyên.

`McpSessions` giải quyết triệt để vấn đề này bằng cách sử dụng `AsyncExitStack` để chạy các phiên kết nối Playwright và Filesystem đồng thời trong một asyncio background task duy nhất:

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
                self.tools += await load_mcp_tools(session, server_name=name)
            self._ready.set()
            await self._stop.wait() # Treo luồng ngầm để duy trì kết nối persistent
```
*   `sessions.start()` sẽ tạo ra background task duy trì phiên và trả về tập hợp ~37 tools động từ MCP servers.
*   `sessions.stop()` sẽ kích hoạt `_stop.set()`, tự động giải phóng `AsyncExitStack` và tắt trình duyệt Chrome sạch sẽ.

#### Custom Tools
*   `send_push_notification`: Dùng Pushover API để gửi thông báo.
*   `request_human_help`: Dùng để tạm dừng chạy khi gặp chướng ngại (captcha, login, 2FA) và hướng dẫn người dùng thao tác trên màn hình headed Chrome.

#### LangChain Community Tools
*   `GoogleSerperRun`: Công cụ tìm kiếm.
*   `WikipediaQueryRun`: Công cụ tra cứu biểu thức bách khoa. Lưu ý phải thiết lập `wikipedia.set_user_agent(...)` để tránh lỗi HTTP 403.

---

### 4.2. sidekick.py - Logic điều phối trung tâm

#### Pydantic Model `EvaluatorOutput`
Sử dụng kỹ thuật Structured Output để bắt LLM Judge phải trả về cấu trúc JSON sạch sẽ gồm 3 trường:

```python
class EvaluatorOutput(BaseModel):
    feedback: str = Field(description="Feedback on the assistant's response")
    success_criteria_met: bool = Field(description="Whether the success criteria have been met")
    user_input_needed: bool = Field(
        description="True if the assistant has a question, needs clarification, or is stuck and needs the user"
    )
```

#### Custom Middleware `TolerateToolErrors`
Khi tương tác với môi trường internet thực tế (Playwright), trình duyệt rất dễ gặp các lỗi mạng hoặc lỗi phần tử HTML. Middleware này đánh chặn exception của tool và trả ngược lại cho LLM một message thông báo để nó tự tìm hướng xử lý khác mà không làm sập luồng chạy.

```python
class TolerateToolErrors(AgentMiddleware):
    async def awrap_tool_call(self, request, handler):
        try:
            return await handler(request)
        except Exception as error:
            return ToolMessage(
                content=f"That tool call failed: {error}. Try another approach.",
                tool_call_id=request.tool_call["id"],
            )
```

#### Ngăn xếp 5 Middleware của Worker:
1.  `TolerateToolErrors()`: Tự phục hồi lỗi của công cụ.
2.  `TodoListMiddleware()`: Tự động theo dõi và ghi chép to-do list.
3.  `PIIMiddleware("email")`: Lọc email đầu vào để bảo mật.
4.  `PIIMiddleware("credit_card", apply_to_tool_results=True)`: Xóa số thẻ tín dụng xuất hiện trong kết quả cào của trình duyệt.
5.  `ModelCallLimitMiddleware(run_limit=30)`: Chốt chặn an toàn không cho gọi LLM quá 30 lần.
6.  `HumanInTheLoopMiddleware`: Tạm dừng xin phép trước khi thực hiện các hành động nhạy cảm như gửi notification hoặc gọi human help.

---

### 4.3. app.py - Giao diện Web UI Gradio 6
Giao diện web Sidekick được xây dựng trên Gradio 6 với hai tính năng kỹ thuật quan trọng:

*   **Timer-based polling cho To-Do List:** Sử dụng `gr.Timer(1)` gọi hàm `watch_todos` mỗi 1 giây để cập nhật HTML của panel to-do panel độc lập. Nếu để output to-do list vào nút click "Go!", Gradio sẽ khóa panel ở trạng thái pending, khiến to-do list không thể cập nhật real-time trong khi agent đang chạy trình duyệt.
*   **State cleanup callback:** `gr.State(delete_callback=free_resources)` giúp tự động gọi `sidekick.cleanup()` khi người dùng đóng tab trình duyệt, dọn sạch sẽ các tiến trình Node.js và Chrome chạy ngầm trên hệ thống.

---

### 4.4. styles.py - Theme và giao diện
Chứa các mã CSS tùy chỉnh và mã JS force light mode (Served via `head=JS` của `ui.launch()`), ngăn chặn việc Gradio nhấp nháy giao diện tối (dark flash) khi ứng dụng mới load.

---

## 5. Phân tích sâu: Voltway Slide Generator (`slide_kit.py` + `SKILL.md`)

Trong thực tế, việc yêu cầu LLM tự viết mã code hoặc tự tính toán tọa độ để tạo tài liệu/slide báo cáo rất dễ gây ra lỗi **vỡ layout** hoặc lệch mã màu thương hiệu vì LLM hoạt động theo cơ chế xác suất. 

Sidekick giải quyết triệt để bài toán này bằng cách phối hợp giữa **Code template** và **Guideline instruction**:

```mermaid
sequenceDiagram
    participant Worker as Sidekick Worker (Layer 3)
    participant Sandbox as Sandbox Filesystem
    participant Skill as SKILL.md (Fleet Analyst Guideline)
    participant PythonCode as slide_kit.py (Design Engine)
    participant PPTX as PowerPoint File (.pptx)

    Worker->>Sandbox: Đọc yêu cầu thiết kế và dữ liệu fleet
    Worker->>Skill: Đọc SKILL.md để lấy hướng dẫn và nguyên tắc
    Note over Worker: LLM chắt lọc ra 3 key points<br/>và 1 recommendation tốt nhất
    Worker->>PythonCode: Gọi build_slide(title, key_points, recommendation, outfile)
    Note over PythonCode: Dựng slide 16:9, tô nền Navy (#0A2540),<br/>vẽ logo, thanh Teal bar (#00C2A8) định vị tuyệt đối
    PythonCode->>PPTX: Lưu file báo cáo đề xuất
    PythonCode-->>Worker: Slide tạo thành công
```

### 5.1. File slide_kit.py - Design Engine (Công cụ vẽ định hình)
`slide_kit.py` chịu trách nhiệm thiết lập bộ khung thiết kế tuyệt đối. Màu sắc và khoảng cách đều được code cứng theo quy chuẩn thương hiệu giả tưởng **Voltway Research**:
*   Kích thước slide: 13.333" x 7.5" (chuẩn 16:9).
*   Palette màu: `NAVY` (`RGBColor(0x0A, 0x25, 0x40)`), `TEAL` (`RGBColor(0x00, 0xC2, 0xA8)`), `WHITE` và `MIST`.
*   Sử dụng thư viện `pptx` để đặt hộp text và hình khối bằng tọa độ pixel chính xác:
    ```python
    rule = slide.shapes.add_shape(MSO_SHAPE.RECTANGLE, Inches(0.53), Inches(2.55), Inches(2.2), Inches(0.05))
    rule.fill.solid()
    rule.fill.fore_color.rgb = TEAL
    ```

### 5.2. File SKILL.md - Reasoning Engine (Bộ hướng dẫn nội dung)
Nằm tại `sandbox/skills/fleet-slide/SKILL.md`. File này chứa các quy tắc nghiệp vụ:
*   Phải đưa ra phân tích về tỷ lệ điện hóa của đội xe (EV adoption rate).
*   Chuyển đổi xe đi dưới 50 dặm/ngày sang EV.
*   Chọn lựa ra đúng **3 key points** và **1 recommendation** cô đọng nhất để đưa vào slide.

### 5.3. Ý nghĩa thiết kế
LLM chỉ cần tập trung làm tốt nhất vai trò lập luận và biên tập nội dung, sau đó đẩy dữ liệu sạch vào 4 tham số của hàm `build_slide()`. Code Python sẽ thực thi layout. Đây là cách tiếp cận chuẩn công nghiệp để tạo ra tài liệu tự động đẹp mắt và đúng quy chuẩn 100%.

---

## 6. Quy trình Workflow End-to-End & Vòng lặp Evaluator Loop

Hệ thống xử lý một yêu cầu người dùng theo luồng khép kín như sau:

```mermaid
flowchart TD
    A["User gửi: Request + Success Criteria"] --> B["Sidekick nhận turn: run_turn()"]
    B --> C["Worker khởi tạo và tự lên To-Do List"]
    C --> D{"Worker chạy luồng gọi tool"}
    
    D -->|"Tool thông thường (Browser, Filesystem...)"| E["Thực thi và lưu kết quả vào State"]
    D -->|"Tool lỗi (mạng chậm, phần tử lệch...)"| F["TolerateToolErrors trả về ToolMessage"]
    D -->|"Tool nhạy cảm (Pushover, human_help)"| G["HITL: tạm dừng và set paused = True"]
    
    F --> D
    
    G --> H["Gradio UI hiển thị nút Approve"]
    H --> I["User click Approve"]
    I --> J["resume() truyền Command approve"]
    J --> D
    
    E --> K{"Worker kết thúc suy luận?"}
    K -->|"Chưa"| D
    K -->|"Rồi"| L["evaluate() được kích hoạt"]
    
    L --> M{"Evaluator kiểm tra evidence (tools_used)"}
    M -->|"Đạt tiêu chí"| N["Trả kết quả + feedback về UI. END"]
    M -->|"Chưa đạt + hết lượt thử (attempts >= 3)"| N
    M -->|"Chưa đạt + còn lượt thử"| O["Trả feedback cho Worker quay lại chạy tiếp"]
    O -->|attempts += 1| D
```

### Cơ chế đánh giá dựa trên bằng chứng (Evidence-based Evaluation)
Trong hàm `evaluate()` của `sidekick.py`, prompt của Evaluator không chỉ nhận câu trả lời văn bản cuối cùng mà bắt buộc phải nhận thêm tham số `tools_used` (danh sách tên các công cụ thực tế đã được kích hoạt).

**Tại sao điều này quan trọng?**
LLM có thể gặp hiện tượng ảo tưởng (hallucination) và báo cáo miệng rằng: *"Tôi đã tìm kiếm thông tin và ghi báo cáo ra file flights.md"*. Evaluator sẽ đối chiếu `tools_used`. Nếu danh sách không hề có `GoogleSerperRun` hoặc `write_file`, Evaluator sẽ ngay lập tức đánh giá không đạt (`success_criteria_met = False`) và yêu cầu Worker làm lại vì thiếu bằng chứng thực thi thực tế.

---

## 7. Telemetry & Monitoring (LangSmith Traces)

Khi tích hợp Sidekick với LangSmith để theo dõi telemetry, bạn sẽ thấy một lượt chạy hoàn chỉnh có thể tạo ra **3 traces riêng biệt** trên hệ thống mặc dù chúng chia sẻ cùng một `thread_id` trong checkpointer:

| Trace | Kích hoạt bởi | Nội dung hoạt động |
|-------|---------------|-------------------|
| **Trace 1** | Gọi `.ainvoke()` / `.run_turn()` lần đầu | Worker bắt đầu thực hiện yêu cầu -> gặp tool nhạy cảm -> hệ thống tạm dừng (paused) và ghi nhớ trạng thái và thoát. |
| **Trace 2** | Gọi `.ainvoke()` với `Command(resume=...)` | Được kích hoạt khi người dùng click "Approve". Trace này kế thừa trạng thái cũ từ checkpointer, thực thi các tool còn lại đến khi Worker hoàn thành. |
| **Trace 3** | Gọi `evaluator.ainvoke()` | Được gọi riêng lẻ sau khi Worker kết thúc để LLM Judge thực hiện chấm điểm. |

**Giải thích kỹ thuật:** LangSmith tạo ra một trace mới cho mỗi cuộc gọi API độc lập. Do kiến trúc Sidekick phải ngắt luồng để chờ con người nhấn nút Approve trên web, đây là 3 cuộc gọi API mạng bất đồng bộ riêng biệt nên sinh ra 3 trace khác nhau trên bảng điều khiển.

---

## 8. Hướng dẫn chi tiết triển khai bài tập thực hành (Challenge)

Phần này cung cấp hướng dẫn lập trình chi tiết để bạn tự triển khai các thử thách nâng cao của Week 4 Day 5 Lab.

### 8.1. Expedia Flight Search (Login Bypass qua HITL)
*   **Vấn đề:** Các trang web đặt vé như Expedia, Skyscanner thường có hệ thống chặn bot rất mạnh (Cloudflare, Captcha, bắt đăng nhập).
*   **Giải pháp:** Tận dụng headed browser thực tế và tool `request_human_help`.

#### Các bước thực hiện:
1.  Trong `sidekick.py`, đảm bảo rằng `HumanInTheLoopMiddleware` đang được cấu hình để chặn tool `request_human_help`:
    ```python
    HumanInTheLoopMiddleware(
        interrupt_on={"send_push_notification": True, "request_human_help": True}
    )
    ```
2.  Khi Worker nhận tác vụ: *"Đăng nhập vào Expedia, tìm chuyến bay..."*, nó sẽ điều hướng tới trang đăng nhập của Expedia.
3.  Khi thấy màn hình login hoặc captcha, Worker sẽ tự động gọi:
    ```python
    request_human_help(instructions="Tôi đã điều hướng đến Expedia. Vui lòng click đăng nhập tài khoản và hoàn thành captcha trên màn hình Chrome, sau đó nhấn nút Approve trên giao diện web.")
    ```
4.  Hệ thống phát hiện và tạm dừng chạy, Gradio UI hiển thị nút **Approve and continue** cùng dòng chỉ dẫn trên.
5.  Bạn (con người) sẽ thao tác trực tiếp trên cửa sổ headed Chrome đang mở để đăng nhập. Sau khi xong, bạn click **Approve and continue** trên Gradio UI.
6.  Gradio gửi `Command(resume=...)` đánh thức agent, và Chrome tiếp tục hành trình lấy thông tin chuyến bay mà không bị chặn.

---

### 8.2. Gating Filesystem Write Tools (Bảo mật hộp cát)
*   **Vấn đề:** Mặc định Filesystem MCP server cho phép agent ghi/xóa file tự do trong sandbox. Để đảm bảo an toàn tuyệt đối, ta cần bắt agent xin phép trước khi thực hiện các hành động sửa đổi dữ liệu hệ thống.
*   **Giải pháp:** Thêm các ghi đè cho filesystem write tools vào bộ lọc chặn của `HumanInTheLoopMiddleware`.

#### Code lập trình cần sửa:
Trong file `sidekick.py`, cập nhật danh sách `interrupt_on` để bao gồm các tool thay đổi file của MCP filesystem (các tool này tên thường là `write_file`, `edit_file`, `move_file` được tải động từ server):

```python
# Sửa đoạn khởi tạo middleware của Worker trong sidekick.py như sau:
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
            interrupt_on={
                "send_push_notification": True, 
                "request_human_help": True,
                "write_file": True,    # Chặn hành động ghi file mới
                "edit_file": True,     # Chặn hành động sửa file hiện tại
                "move_file": True      # Chặn hành động di chuyển/xóa file
            }
        ),
    ],
    checkpointer=self.memory,
)
```

---

### 8.3. Tích hợp Custom Tool tự viết
*   **Vấn đề:** Bạn muốn Sidekick có khả năng ghi nhật ký toàn bộ truy vấn tìm kiếm của nó ra file để bạn theo dõi riêng biệt.
*   **Giải pháp:** Khai báo một custom tool dùng decorator `@tool` của LangChain và nạp vào hệ thống.

#### Code lập trình cần thêm:
1.  Mở file `sidekick_tools.py` và thêm code định nghĩa tool sau ở trên hàm `get_all_tools`:
    ```python
    @tool
    def save_search_log(query: str, status: str) -> str:
        """Save the search query and its status (e.g. success, no results) to a log file in the sandbox."""
        log_file_path = os.path.join(SANDBOX, "search_history.log")
        with open(log_file_path, "a", encoding="utf-8") as f:
            f.write(f"{datetime.now():%Y-%m-%d %H:%M:%S} | Query: {query} | Status: {status}\n")
        return "Log saved successfully."
    ```
2.  Cũng trong file `sidekick_tools.py`, cập nhật hàm `get_all_tools` để gộp tool mới này vào danh sách gửi đi:
    ```python
    async def get_all_tools(sandbox: str):
        """Return the full tool list (our tools plus the MCP server tools) and the session holder."""
        sessions = McpSessions(mcp_connections(sandbox))
        mcp_tools = await sessions.start()
        our_tools = [
            search, 
            send_push_notification, 
            wikipedia_lookup, 
            request_human_help,
            save_search_log  # <-- Thêm custom tool mới vào đây
        ]
        return our_tools + mcp_tools, sessions
    ```
3.  Khi khởi chạy lại Gradio UI (`uv run app.py`), Worker sẽ tự động nhận thấy công cụ `save_search_log` này và tự động gọi mỗi khi nó thực hiện các hành động tìm kiếm thông tin.

---

## 9. Bản đồ Trade-offs & Pitfalls (Bẫy thường gặp)

### 9.1. Luận bàn các Trade-offs trong thiết kế:
*   **Duyệt Google Flights qua URL query NLP vs Tương tác giao diện:**
    *   *NLP Query:* Tốc độ rất nhanh, tránh được captcha và hạn chế bị block. Nhưng phụ thuộc vào việc Google duy trì tính năng phân tích NLP qua URL trong tương lai.
    *   *Click từng nút trên UI:* Hoạt động ổn định trên mọi web nhưng code chạy chậm và dễ bị kiệt trình duyệt nếu click sai vị trí.
*   **Thực thi kiểu Evaluator ngoài (LLM-as-a-Judge) vs Tự đánh giá (Self-evaluation):**
    *   *Evaluator ngoài (Đã chọn):* Chính xác cao, khách quan. Tốn thêm 1 cuộc gọi LLM cuối turn.
    *   *Self-evaluation:* Tiết kiệm chi phí, tốc độ nhanh hơn. Tuy nhiên, Worker rất dễ nói dối (hallucination) tự nhận là đã hoàn thành dù tool lỗi.

### 9.2. Pitfalls và cách phòng tránh:
*   **Wikipedia API bị crash hoặc ném lỗi HTTP 403 Forbidden:**
    *   *Nguyên nhân:* Wikipedia chặn các kết nối từ script Python có User-Agent trống.
    *   *Khắc phục:* Bắt buộc gọi `wikipedia.set_user_agent("AgentName (contact_email)")` trước khi khởi tạo wrapper.
*   **Đồ thị Mermaid bị lỗi render graph trong Notebook:**
    *   *Nguyên nhân:* Tên các middleware chứa ký tự ngoặc vuông `[` và `]`.
    *   *Khắc phục:* Gọi code `.replace("[", " ").replace("]", " ")` để xóa sạch ngoặc vuông trước khi gọi render.
*   **To-do list không cập nhật live trên giao diện Gradio UI:**
    *   *Nguyên nhân:* Gắn `todos_panel` làm output của sự kiện click Go.
    *   *Khắc phục:* Decoupling hoàn toàn panel, chỉ cho phép `gr.Timer` thực hiện cập nhật định kỳ.

---

## 10. Sản phẩm đạt được & Bối cảnh khóa học

### 10.1. Sản phẩm đạt được
Kết thúc dự án Sidekick, người học sẽ nắm giữ:
1.  Một **personal coworker web app** chạy trên headed Chrome trình duyệt thực tế, tự động hóa các nhiệm vụ hàng ngày.
2.  Kiến thức làm chủ **Model Context Protocol (MCP)** để kết nối LLM với bất kỳ dịch vụ ngoài nào.
3.  Tư duy thiết kế kiến trúc agent theo kiểu **Stack-not-a-ladder** thực tế để áp dụng vào sản phẩm thương mại.

### 10.2. Bối cảnh trong toàn bộ khóa học
Sidekick là đỉnh cao kết hợp tất cả các ngày học của Week 4:
*   **Day 1 (Layer 1):** Hiểu cách gọi LLM trực tiếp.
*   **Day 2 (Layer 2):** Biết cách lập trình các State Machine và đồ thị bằng LangGraph.
*   **Day 3 (Layer 3):** Sử dụng `create_agent` và các middleware an toàn.
*   **Day 4 (Layer 4):** Tiếp cận Deep Agents trong hệ thống khép kín.
*   **Day 5 (Sidekick):** Giải phóng kiến trúc, phối hợp sức mạnh Layer 2 và Layer 3 để tạo ra ứng dụng AI Agent hoàn hảo nhất.
