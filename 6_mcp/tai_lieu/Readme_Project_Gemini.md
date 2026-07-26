# Tai Lieu Ky Thuat San Giao Dich Co Phieu Tu Tri (Autonomous AI Trading Floor)

## 1. Executive Summary - Tom Tat Cot Loi va Muc Dinh Du An

Du an **Autonomous AI Trading Floor** (San giao dich co phieu tu tri) la mot he thong giao dich tai chinh mo phong thuong mai theo mo hinh Multi-Agent va Model Context Protocol (MCP). He thong duoc thiet ke de tu dong hoa quy trinh phan tich thi truong, thu thap tin tuc, quan ly danh muc va thuc thi cac lenh giao dich co phieu ma khong can su can thiep thu cong cua con nguoi.

### Muc Dinh va Nhiem Vu Chinh:
- **Xaydung San Giao Dich Tu Tri (Autonomous Trading System)**: Vận hành 4 Trader Agent độc lập đại diện cho 4 trường phái đầu tư tài chính huyền thoại:
  - `Warren` (Warren Buffett): Đầu tư giá trị dài hạn (Value Investing).
  - `George` (George Soros): Đầu cơ rủi ro cao, giao dịch theo đòn bẩy và xu hướng thị trường (Aggressive Growth / Macro Speculation).
  - `Ray` (Ray Dalio): Đầu tư hệ thống, cân bằng tài sản và phòng vệ rủi ro (Systematic / Risk Parity).
  - `Cathie` (Cathie Wood): Đầu tư vào công nghệ đột phá, đổi mới sáng tạo và tài sản kỹ thuật số (Disruptive Innovation / Crypto).
- **Phan Tich Nguyet Canh & Chuyen Biet Vai Tro (Context-Engineered Role Separation)**: Tách biệt vai trò giữa Trader (đưa ra quyết định tài chính) và Researcher (nghiên cứu thị trường) nhằm tối ưu hóa chi phí token và ngăn chặn quá tải Context Window.
- **Tich Hop He Sinh Thai Đa MCP (Multi-MCP Infrastructure)**: Trang bị 6 MCP Server độc lập bọc 17 công cụ chuyên biệt để tương tác với cơ sở dữ liệu, giá thị trường thực/giả lập, tin tức web, thông báo đẩy và bộ nhớ dài hạn.
- **Tu Tien Hoa Chien Luoc (Self-Improving Feedback Loop)**: Triển khai vòng lặp phản hồi tự trị cho phép các Trader Agent tự đánh giá hiệu quả PnL thực tế, rút kinh nghiệm và tự động sửa đổi văn bản chiến lược của chính mình qua công cụ `change_strategy`.
- **Khai Nang Quan Sat & Giám Sát Real-Time (Production Observability)**: Xây dựng hệ thống thu thập vết chạy (TracingProcessor) ghi nhận toàn bộ luồng suy nghĩ (thought), gọi công cụ (tool call) và phản hồi vào cơ sở dữ liệu SQLite để hiển thị lên giao diện web sản xuất.

### Canh Bao Giao Duc Nghiêm Ngat (Strict Educational Warning):
Dự án hoàn toàn phục vụ mục đích nghiên cứu, học thuật và phát triển công nghệ AI Agent. Tuyệt đối không sử dụng mã nguồn này để đưa ra quyết định đầu tư thực tế hoặc giao dịch bằng tiền thật trên thị trường chứng khoán.

---

## 2. End-to-End System Architecture - Kien Truc Tong The He Thong

He thong duoc thiet ke theo mo hinh Client-Server decouple hoàn toàn giữa Backend xử lý Agentic và Frontend hiển thị giao diện.

```
+-----------------------------------------------------------------------------------+
|                                 FRONTEND LAYER                                    |
|              (Vite + TypeScript + uPlot + Vanilla CSS Glassmorphism)              |
|   - Real-time Polling: Assets Chart (6s), Activity Logs (2s), Market Status (10s)  |
|   - Multi-Theme: Light Mode / Dark Mode                                           |
+----------------------------------------+------------------------------------------+
                                         | HTTP REST API (Vite Proxy: /api -> 8000)
                                         v
+-----------------------------------------------------------------------------------+
|                                 BACKEND API LAYER                                 |
|                                (FastAPI - api.py)                                 |
|   - GET /api/traders             : Lay danh sach 4 Trader                         |
|   - GET /api/traders/{name}      : Chi tiet so du, PnL, holdings, time-series    |
|   - GET /api/traders/{name}/logs : Log hoat dong da duoc phan mau real-time        |
|   - GET /api/market              : Trang thai san (Open/Closed) & Nguon gia      |
+----------------------------------------+------------------------------------------+
                                         | Read Access to SQLite DB
                                         v
+-----------------------------------------------------------------------------------+
|                              PERSISTENCE & LOGGING                                |
|                              (SQLite3 - accounts.db)                              |
|   - Table 'accounts' : Luu tru serialize JSON trang thai tai khoan va chien luoc  |
|   - Table 'logs'     : Luu tru vet chay (trace/span) cua Agent tu LogTracer       |
+----------------------------------------+------------------------------------------+
                                         ^
                                         | Log Writing & Account State Persistence
+----------------------------------------+------------------------------------------+
|                          AGENT ORCHESTRATION LAYER                                |
|                    (Python asyncio + OpenAI Agents SDK)                          |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | TRADER AGENT (Warren / George / Ray / Cathie)                               |  |
|  | - Core Logic: Trade / Rebalance Decisions                                   |  |
|  | - MCP Servers: Accounts Server, Market Data Server, Pushover Server        |  |
|  | - Agent-as-Tool: Researcher Tool (Embedded Sub-Agent)                       |  |
|  +-------------------------------------+---------------------------------------+  |
|                                        | Calls Sub-Agent via .as_tool()            |
|                                        v                                          |
|  +-----------------------------------------------------------------------------+  |
|  | RESEARCHER AGENT (Dedicated per Trader)                                     |  |
|  | - Core Logic: Web Scraping, Search & Memory Management                        |  |
|  | - MCP Servers: Fetch Server, Tavily Search Server, Memory LibSQL Server      |  |
|  | - Isolated Database: file:./memory/{name}.db                                |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

### Cac Thanh Phan Chinh Cua Ha Tang MCP:
1. **Accounts MCP Server** (`backend/accounts_server.py`):
   - Công cụ: `get_account`, `buy_shares`, `sell_shares`, `change_strategy`.
   - Resource: `account://{name}`, `strategy://{name}`.
2. **Market Data MCP Server** (`backend/market_server.py`):
   - Công cụ: `get_share_price`, `is_market_open`.
   - Cơ chế Fallback: Nếu không có `MASSIVE_API_KEY`, tự động chuyển sang `simulated_price` (sinh giá ngẫu nhiên mịn noise-based từ `backend/market_simulator.py`).
3. **Pushover MCP Server** (`backend/push_server.py`):
   - Công cụ: `send_push_notification` (bắn tin nhắn cảnh báo về điện thoại di động).
4. **Fetch MCP Server** (`@modelcontextprotocol/server-fetch`):
   - Công cụ: `fetch` (quét và rút gọn nội dung trang web HTML thành Markdown).
5. **Tavily Search MCP Server** (`tavily-mcp`):
   - Công cụ: `tavily_search` (tìm kiếm thông tin mới nhất trên Internet).
6. **Memory LibSQL MCP Server** (`mcp-memory-libsql`):
   - Công cụ: `create_entities`, `read_graph`, `search_nodes`, `open_nodes`.
   - Kết nối DB cô lập: `LIBSQL_URL=file:./memory/{name}.db`.

---

## 3. Co Che Lap Trinh Bat Tuan Tu & Bat Dong Bo (Async & Non-Sequential Programming)

Hệ thống tận dụng tối đa cơ chế `async/await` của Python và JavaScript để xử lý hàng loạt tác vụ I/O bound (gọi API LLM, truy vấn MCP Server qua Stdio, ghi DB) một cách bất đồng bộ.

### A. Vận Hành Song Song 4 Trader Với `asyncio.gather`
Trong `backend/trading_floor.py`, thay vì chạy từng Trader theo thứ tự tuyến tính (khiến thời gian chờ đợi nhân lên 4 lần), hệ thống khởi chạy đồng thời cả 4 Trader Agent:

```python
# backend/trading_floor.py
async def run_every_n_minutes():
    add_trace_processor(LogTracer())
    traders = create_traders()
    while True:
        if RUN_EVEN_WHEN_MARKET_IS_CLOSED or is_market_open():
            # Khoi chay 4 Trader song song dong thoi
            await asyncio.gather(*[trader.run() for trader in traders])
        else:
            print("Market is closed, skipping run")
        await asyncio.sleep(RUN_EVERY_N_MINUTES * 60)
```

### B. Quản Lý Đa Ngữ Cảnh Async Với `AsyncExitStack`
Khi mỗi Trader chạy, nó cần mở đồng thời nhiều MCP Server chạy dưới dạng tiến trình con (Stdio Subprocess). Việc mở và dọn dẹp các kết nối async này được quản lý an toàn bằng `AsyncExitStack` trong `backend/traders.py`:

```python
# backend/traders.py
async def run_with_mcp_servers(self):
    async with AsyncExitStack() as stack:
        # Mo song song cac Trader MCP Servers
        trader_servers = [
            await stack.enter_async_context(server) for server in trader_mcp_servers()
        ]
        # Mo song song cac Researcher MCP Servers danh rieng cho Trader nay
        researcher_servers = [
            await stack.enter_async_context(server)
            for server in researcher_mcp_servers(self.name)
        ]
        await self.run_agent(trader_servers, researcher_servers)
```

### C. Polling Bất Đồng Bộ Ở Frontend (Asynchronous Client Polling)
Tại Frontend (`frontend/src/main.ts`), trình duyệt thiết lập các khoảng thời gian polling bất đồng bộ để liên tục làm mới dữ liệu mà không gây nghẽn giao diện người dùng:

```typescript
// frontend/src/main.ts
async function main(): Promise<void> {
  await loadMarket();
  await buildPanels();
  await pollData();
  await pollLogs();
  
  // Cap nhat du lieu tai san va danh muc moi 6 giay
  setInterval(pollData, DATA_POLL_MS); 
  // Cap nhat nhat ky hoat dong real-time moi 2 giay
  setInterval(pollLogs, LOG_POLL_MS);   
}
```

---

## 4. Dieu Phoi Workflow Ban Code vs. LLM (Mixed Orchestration)

Dự án áp dụng mô hình điều phối hỗn hợp (Mixed Orchestration), kết hợp giữa tính ổn định tuyệt đối của mã lập trình và tính linh hoạt tự trị của mô hình ngôn ngữ.

```
                    +----------------------------------------+
                    |        CODE ORCHESTRATION              |
                    |     (Python Timers & Loops)            |
                    | - Run every N minutes                  |
                    | - Check market open/close status       |
                    | - Parallel dispatch via asyncio.gather |
                    +-------------------+--------------------+
                                        |
                                        v
                    +----------------------------------------+
                    |        LLM ORCHESTRATION               |
                    |     (Autonomous Decision Engine)       |
                    | - Agent decides whether to buy/sell    |
                    | - Agent decides when to research news  |
                    | - Agent executes tool chaining loops   |
                    +----------------------------------------+
```

### 1. Code Orchestration (Điều phối bằng mã nguồn):
- **Vai trò**: Đảm bảo hệ thống vận hành theo đúng chu kỳ thời gian (ví dụ: mỗi 60 phút), kiểm tra chính xác trạng thái đóng/mở cửa của sàn chứng khoán Mỹ, và luân phiên trạng thái giữa `do_trade` (thực thi giao dịch) và `do_rebalance` (cân bằng lại danh mục).
- **Ưu điểm**: Đảm bảo tính dự đoán được (deterministic), ngăn ngừa việc Agent tự chạy liên tục làm cạn kiệt tài khoản API.

### 2. LLM Orchestration (Điều phối bằng mô hình ngôn ngữ):
- **Vai trò**: Giao phó hoàn toàn quyền quyết định hành động cho LLM trong mỗi chu kỳ:
  - Agent tự chọn xem nên gọi công cụ nào (`get_account`, `get_share_price`, `buy_shares`, hay `sell_shares`).
  - Agent tự quyết định khi nào cần thông tin và kích hoạt công cụ `Researcher`.
- **Kỹ thuật Agent-as-Tool**: Đóng gói toàn bộ Agent Researcher thành một công cụ duy nhất phơi ra cho Trader:

```python
# backend/traders.py
async def get_researcher_tool(mcp_servers, model_name) -> Tool:
    researcher = await get_researcher(mcp_servers, model_name)
    # Boc toan bo Researcher Agent thanh mot Tool cua SDK
    return researcher.as_tool(tool_name="Researcher", tool_description=research_tool())
```

---

## 5. Autonomous Tool Chaining - Chuoi Goi Cong Cu Tu Tri

Autonomous Tool Chaining là khả năng Agent tự lập luận và gọi liên tục nhiều công cụ nối tiếp nhau (hoặc gọi lặp lại một công cụ với các tham số khác nhau) nhằm hoàn thành một mục tiêu phức tạp mà không cần sự can thiệp của lập trình viên.

### Phân Tích Thực Tế Chuỗi Gọi Cụ Của Agent George:
Trong một chu kỳ chạy đơn lẻ, Agent `George` (sử dụng mô hình DeepSeek V3/V4) đã tự trị thực hiện tổng cộng **58 lượt gọi công cụ (tool calls)**:
1. Gọi `get_account` để xem số dư tiền mặt ($10,000) và holdings hiện tại.
2. Quyết định kích hoạt công cụ `Researcher` lần 1: Yêu cầu tìm kiếm tin tức về các cổ phiếu công nghệ biến động mạnh.
3. Researcher tự gọi `tavily_search` quét tin tức trực tuyến -> gọi `fetch` đọc bài viết chi tiết -> gọi `create_entities` lưu vào LibSQL database riêng của George -> trả kết quả tóm tắt cho George.
4. George phân tích thấy cơ hội ở mã cổ phiếu `NVDA` nhưng muốn kiểm tra thêm xu hướng vĩ mô -> tiếp tục tự động kích hoạt `Researcher` lần 2 với truy vấn chuyên sâu hơn.
5. Sau khi nhận đủ dữ liệu, George gọi `get_share_price("NVDA")` kiểm tra giá thị trường.
6. Gọi `buy_shares("NVDA", 15)` để đặt lệnh mua.
7. Gọi `send_push_notification` gửi thông báo đẩy về điện thoại của người dùng.

```
[Trader George]
  ├── Tool Call: get_account()
  ├── Tool Call: Researcher("Find volatile tech stocks")
  │     ├── [Sub-Agent Researcher] Tavily Search
  │     ├── [Sub-Agent Researcher] Fetch URL
  │     └── [Sub-Agent Researcher] Save to LibSQL Graph
  ├── Tool Call: Researcher("Check macro trend for NVDA")
  ├── Tool Call: get_share_price("NVDA")
  ├── Tool Call: buy_shares("NVDA", 15)
  └── Tool Call: send_push_notification("Bought 15 shares of NVDA")
```

---

## 6. Information Leakage va Ky Thuat Nang Cap Bao Mat Bo Nho Dai Han

### A. Vấn Đề Information Leakage (Rò Rỉ Thông Tin)
Trong môi trường Multi-Agent giao dịch cạnh tranh, nếu tất cả các Agent dùng chung một cơ sở dữ liệu bộ nhớ dài hạn (ví dụ: một tệp `memory.json` duy nhất):
- Tri thức nghiên cứu của `Warren` (đầu tư giá trị kiên nhẫn) sẽ bị `George` (đầu cơ rủi ro) đọc được.
- Điều này gây ra hiện tượng **Strategy Convergence** (hội tụ chiến lược): Các Trader bắt đầu đưa ra các quyết định giao dịch giống hệt nhau, triệt tiêu tính đa dạng danh mục và làm mất đi đặc trưng riêng của từng huyền thoại đầu tư.

### B. Kỹ Thuật Phân Tách Bộ Nhớ Cô Lập (LibSQL Isolated Memory)
Dự án đã vá lỗ hổng này bằng cách nâng cấp từ tệp JSON thô sang gói `@modelcontextprotocol/server-memory` phiên bản cơ sở dữ liệu LibSQL (`mcp-memory-libsql`).

```python
# backend/mcp_servers.py
def researcher_mcp_servers(name: str):
    # Chi dinh LIBSQL_URL dong tro toi file .db rieng biet cua tung Agent
    memory = MCPServerStdio(
        {
            "command": "npx",
            "args": ["-y", "mcp-memory-libsql"],
            "env": {"LIBSQL_URL": f"file:./memory/{name}.db"},
        },
        client_session_timeout_seconds=TIMEOUT,
    )
    return [fetch, tavily, memory]
```

### Lợi Ích Của Giải Pháp LibSQL:
1. **Bảo mật tri thức tuyệt đối**: `memory/warren.db`, `memory/george.db`, `memory/ray.db`, và `memory/cathie.db` hoàn toàn độc lập. Không Agent nào có thể đọc hoặc ghi đè vào bộ nhớ của Agent khác.
2. **Giải quyết xung đột ghi đồng thời (Concurrency Conflicts)**: Tránh triệt để lỗi khóa tệp (file lock / access denied) khi 4 Agent cùng lúc truy cập bộ nhớ như ở tệp JSON truyền thống.

---

## 7. Ky Thuat TracingProcessor, Observability va Activity Logging

Khả năng quan sát (Observability) là yếu tố sống còn để gỡ lỗi ảo giác (hallucination) và theo dõi luồng suy nghĩ của Agent trong môi trường sản xuất.

### A. Lớp `LogTracer` Kế Thừa `TracingProcessor`
Trong `backend/tracers.py`, lớp `LogTracer` kế thừa từ `TracingProcessor` của OpenAI Agents SDK để đánh chặn mọi sự kiện trace và span:

```python
# backend/tracers.py
from agents import TracingProcessor, Trace, Span
from .database import write_log

class LogTracer(TracingProcessor):
    def get_name(self, trace_or_span: Trace | Span) -> str | None:
        trace_id = trace_or_span.trace_id
        # Trich xuat ten Agent tu trace_id (vi du: "warren0123" -> "warren")
        name = trace_id.split("_")[1]
        return name.split("0")[0] if '0' in name else None

    def on_span_start(self, span: Span) -> None:
        name = self.get_name(span)
        type = span.span_data.type if span.span_data else "span"
        if name:
            message = "Started"
            if span.span_data:
                if span.span_data.type:
                    message += f" {span.span_data.type}"
                if hasattr(span.span_data, "name") and span.span_data.name:
                    message += f" {span.span_data.name}"
            write_log(name, type, message)

    def on_span_end(self, span: Span) -> None:
        name = self.get_name(span)
        type = span.span_data.type if span.span_data else "span"
        if name:
            message = "Completed"
            write_log(name, type, message)
```

### B. Ghi Nhật Ký Hoạt Động Vào SQLite Database (`accounts.db`)
Hàm `write_log` trong `backend/database.py` lưu trực tiếp log vào bảng `logs`:

```python
# backend/database.py
def write_log(name: str, type: str, message: str):
    with sqlite3.connect(DB) as conn:
        cursor = conn.cursor()
        cursor.execute(
            'INSERT INTO logs (name, datetime, type, message) VALUES (?, ?, ?, ?)',
            (name, datetime.now().isoformat(), type, message)
        )
        conn.commit()
```

### C. Phân Màu Log Trực Quan Trên UI (Colorful Tagging)
Tại Frontend (`frontend/src/log.ts`), log được phân tích và gắn màu theo loại tác vụ:
- `agent` (Cyan - Thân thiện): Thể hiện luồng suy nghĩ và quyết định của Agent.
- `function` / `tool` (Green - Công cụ): Thể hiện các lượt gọi công cụ thành công.
- `account` (Red - Tài khoản): Thể hiện biến động số dư và giao dịch Mua/Bán.

---

## 8. Ky Thuat Trien Khai Vong Lap Phan Hoi Tu Tri (Autonomous Feedback Loop)

Vòng lặp phản hồi giúp Agent có khả năng tự tiến hóa (Self-Improving Strategy) bằng cách tự đánh giá hiệu quả đầu tư thực tế và sửa đổi câu chỉ thị (instructions) của chính mình mà không cần con người can thiệp.

```
+-------------------------------------------------------------------+
|                     AUTONOMOUS FEEDBACK LOOP                      |
|                                                                   |
|   1. EXECUTE       : Trader executes trades based on strategy     |
|         |                                                         |
|         v                                                         |
|   2. EVALUATE      : Trader reads balance, holdings & PnL         |
|         |                                                         |
|         v                                                         |
|   3. REFLECT       : Trader analyzes losing stocks in thought     |
|         |                                                         |
|         v                                                         |
|   4. ADAPT         : Trader calls 'change_strategy' tool          |
|         |                                                         |
|         v                                                         |
|   5. PERSIST       : New strategy string overwritten in SQLite    |
+-------------------------------------------------------------------+
```

### A. Định Nghĩa Công Cụ `change_strategy`
Trong `backend/accounts_server.py`, server cung cấp công cụ ghi đè chiến lược:

```python
# backend/accounts_server.py
@mcp.tool()
def change_strategy(name: str, new_strategy: str) -> str:
    """Thay doi van ban chien luoc dau tu cua Trader trong SQLite database."""
    account = Account.get(name)
    account.strategy = new_strategy
    account.save()
    return f"Strategy updated for {name}"
```

### B. Cấu Hình System Prompt Kích Hoạt Phản Tư (Reflection Prompt)
Trong `backend/templates.py`, prompt chỉ dẫn cho Trader biết cách tự điều chỉnh khi thấy kết quả PnL âm:

> "Hãy đánh giá danh mục đầu tư hiện tại và kết quả lời/lỗ (PnL) của bạn. Nếu nhận thấy chiến lược hiện tại hoạt động không hiệu quả hoặc một số mã cổ phiếu liên tục thua lỗ, bạn có quyền tự biên soạn một chiến lược đầu tư mới phù hợp hơn và gọi công cụ `change_strategy` để ghi nhận chiến lược mới đó."

---

## 9. Đanh Gia Tu Dong va Nang Cao Hieu Suat He Thong Tu Dong

### A. Chỉ Số Đo Lường Hiệu Quả Thực Tế (Business Metrics):
1. **Profit and Loss (PnL)**: Lời/lỗ phần trăm so với vốn ban đầu $10,000.
2. **Portfolio Value Time Series**: Chuỗi thời gian tổng tài sản (Tiền mặt + Giá trị thị trường của toàn bộ cổ phiếu sở hữu).
3. **Trade Efficiency**: Tỷ lệ giao dịch thành công mang lại lợi nhuận tích cực.

### B. Tối Ưu Bằng Phân Tách Vai Trò Độc Lập (Context-Engineered Role Separation):
- **Trader Agent**: Chỉ chứa công cụ tài khoản và giao dịch. Prompt hệ thống cực kỳ ngắn gọn, tập trung vào lập luận tài chính.
- **Researcher Agent**: Đảm nhận toàn bộ phần context nặng nề (kết quả tìm kiếm web từ Tavily, nội dung HTML thô từ Fetch).
- **Kết quả**: Trader chỉ nhận được văn bản tóm tắt sạch sẽ từ Researcher, giúp tiết kiệm tới 80% chi phí token đầu vào cho Trader và tránh hiện tượng trôi context (context degradation).

### C. Chiến Lược Tối Ưu Chi Phí Mô Hình (Model Downsizing Strategy):
1. **Giai đoạn R&D**: Sử dụng các mô hình Frontier cao cấp nhất (`gpt-5.5`, `claude-3.5-sonnet`) để viết prompt chuẩn và xác minh khả năng gọi tool.
2. **Giai đoạn Production**: Chuyển sang sử dụng các mô hình nhỏ/rẻ hơn nhưng cực nhanh (`gpt-4o-mini`, `gpt-5.4-mini`, `deepseek-v4-flash`) cho 4 Trader chạy định kỳ hàng giờ, giúp giảm chi phí vận hành tới 95%.

---

## 10. Ky Thuat Xay Dung Lop API (Decoupled API Backend)

Để tách biệt hoàn toàn backend Python với bất kỳ giao diện người dùng nào, dự án sử dụng khung phát triển **FastAPI** (`backend/api.py`).

```python
# backend/api.py
from fastapi import FastAPI, HTTPException
from .accounts import Account, holdings_detail
from .database import get_logs

app = FastAPI(title="Trading Floor API")

@app.get("/api/traders")
def get_traders():
    """Tra ve danh sach 4 Trader Agent."""
    return TRADERS

@app.get("/api/traders/{name}")
def get_trader(name: str):
    """Tra ve chi tiet so du, holdings, PnL va chuoi thoi gian tai san."""
    account = Account.get(name)
    holdings = holdings_detail(account)
    portfolio_value = account.balance + sum(h["market_value"] for h in holdings)
    return {
        "name": name,
        "balance": account.balance,
        "strategy": account.strategy,
        "portfolio_value": portfolio_value,
        "pnl": account.calculate_profit_loss(portfolio_value),
        "holdings": holdings,
        "transactions": account.list_transactions(),
        "time_series": account.portfolio_value_time_series,
    }

@app.get("/api/traders/{name}/logs")
def get_trader_logs(name: str):
    """Tra ve nhat ky hoat dong real-time da duoc phan loai cua Trader."""
    return get_logs(name)
```

---

## 11. Xay Dung Giao Dien San Xuat Chuyen Nghiep (Production Frontend)

Frontend được phát triển bằng **Vite + TypeScript**, xây dựng một Single Page Application (SPA) mượt mà, chuẩn thương mại.

### A. Cấu Hình Vite Proxy Tránh Lỗi CORS (`frontend/vite.config.ts`)
Để tránh lỗi Cross-Origin Resource Sharing (CORS) khi Frontend (cổng `5173`) gọi API Backend (cổng `8000`), Vite được cấu hình proxy tự động:

```typescript
// frontend/vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
      },
    },
  },
});
```

### B. Biểu Đồ Chuỗi Thời Gian Siêu Nhẹ Với `uPlot` (`frontend/src/chart.ts`)
Thay vì dùng các thư viện nặng nề như Chart.js, dự án sử dụng **uPlot** (<15 KB), có khả năng vẽ hàng triệu điểm dữ liệu trên giây, giúp màn hình cập nhật cực kỳ mượt mà.

### C. Quản Lý Giao Diện Tối/Sáng (Dark/Light Mode) (`frontend/src/theme.ts`)
Hệ thống cho phép chuyển đổi theme tức thì, tự động lưu trạng thái vào `localStorage` của trình duyệt.

---

## 12. 10 Nguyen Ly Vang Trong Ky Nghe Agentic AI

1. **Start with the problem, not the solution**: Tập trung giải quyết bài toán nghiệp vụ tài chính thực tế, không chạy theo trào lưu tích hợp AI vô mục đích.
2. **Have a metric to evaluate success**: Luôn đo lường hiệu quả bằng các chỉ số kinh doanh thực tế (PnL, Portfolio Value, Win Rate).
3. **Favor workflow over autonomy initially**: Khi bắt đầu, ưu tiên dựng khung workflow bằng code trước (`trading_floor.py`). Khi luồng đã bền bỉ mới mở rộng quyền tự trị (autonomy) cho LLM.
4. **Work bottom-up, not top-down**: Giải quyết các bài toán nhỏ trước (viết hàm `get_share_price`, `buy_shares`), sau đó mới kết nối lên hệ thống Multi-Agent lớn.
5. **Start simple, then add**: Bắt đầu bằng 1 Agent đơn giản. Chỉ tách thành mô hình Trader-Researcher khi chứng minh được việc đó thực sự tiết kiệm token và tăng hiệu năng.
6. **Start with large frontier models, then reduce**: Dùng `GPT-5.5` hoặc `Claude 3.5 Sonnet` để kiểm tra logic prompt ban đầu, sau đó hạ cấp xuống `GPT-4o-mini` hoặc `DeepSeek` để tối ưu chi phí production.
7. **Think context rather than memory**: Quản lý toàn diện ngữ cảnh đầu vào (Context Engineering) thay vì chỉ chăm chăm nghĩ về lưu trữ bộ nhớ (Memory).
8. **Most problems are solved with prompts**: 90% các lỗi Agent hiểu sai hoặc gọi sai công cụ được giải quyết triệt để bằng cách tinh chỉnh prompt hệ thống.
9. **Look at the traces**: Duy trì kỷ luật kiểm tra log trace thường xuyên qua `LogTracer` để hiểu rõ bản chất hoạt động của Agent phía sau hậu trường.
10. **Be a scientist; no shortcut to R&D**: Phát triển Agent là quá trình thực nghiệm khoa học. Phải liên tục thử nghiệm, đo lường định lượng và lặp lại cải tiến.

---

## 13. Huong Dan Khoi Chay He Thong (Execution Guide)

### Cài Đặt Môi Trường:
```bash
# 1. Cai dat dependencies Python qua uv
uv sync

# 2. Cai dat dependencies Node.js cho Frontend
cd agents/6_mcp/frontend
npm install
cd ../../..
```

### Khởi Chạy Backend Scheduler:
```bash
uv run -m agents.6_mcp.backend.trading_floor
```

### Khởi Chạy FastAPI Server (Port 8000):
```bash
uv run uvicorn agents.6_mcp.backend.api:app --port 8000 --reload
```

### Khởi Chạy Production Frontend (Port 5173):
```bash
cd agents/6_mcp/frontend
npm run dev
```

Truy cập trình duyệt tại địa chỉ: `http://localhost:5173` để trải nghiệm giao diện sàn giao dịch cổ phiếu tự trị real-time.
