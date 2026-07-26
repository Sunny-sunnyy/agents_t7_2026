# Autonomous Traders - Sàn Giao Dịch Cổ Phiếu Tự Trị

> **Dự án tốt nghiệp (Capstone Project)** — Tuần 6: Model Context Protocol (MCP)
> Khóa học: AI Engineer Agentic Track: The Complete Agent & MCP Course — Ed Donner
> Tài liệu phân tích End-to-End bởi Claude Opus

---

## Mục lục

1. [Executive Summary](#1-executive-summary)
2. [Kiến trúc tổng thể](#2-kiến-trúc-tổng-thể)
3. [Cây thư mục dự án](#3-cây-thư-mục-dự-án)
4. [6 MCP Servers chi tiết](#4-6-mcp-servers-chi-tiết)
5. [Hệ thống Agent 2 tầng: Trader + Researcher](#5-hệ-thống-agent-2-tầng-trader--researcher)
6. [Kỹ thuật lập trình bất tuần tự và bất đồng bộ](#6-kỹ-thuật-lập-trình-bất-tuần-tự-và-bất-đồng-bộ)
7. [Điều phối Workflow bằng code — Code Orchestration](#7-điều-phối-workflow-bằng-code--code-orchestration)
8. [Chuỗi gọi công cụ tự trị — Autonomous Tool Chaining](#8-chuỗi-gọi-công-cụ-tự-trị--autonomous-tool-chaining)
9. [Agent-as-Tool Pattern](#9-agent-as-tool-pattern)
10. [Information Leakage và cách khắc phục](#10-information-leakage-và-cách-khắc-phục)
11. [Nâng cấp bảo mật bộ nhớ dài hạn — LibSQL Memory](#11-nâng-cấp-bảo-mật-bộ-nhớ-dài-hạn--libsql-memory)
12. [TracingProcessor và LogTracer](#12-tracingprocessor-và-logtracer)
13. [Triển khai khả năng quan sát — Observability](#13-triển-khai-khả-năng-quan-sát--observability)
14. [Vòng lặp phản hồi tự trị — Evaluation & Feedback Loop](#14-vòng-lặp-phản-hồi-tự-trị--evaluation--feedback-loop)
15. [Xây dựng lớp API — FastAPI Backend](#15-xây-dựng-lớp-api--fastapi-backend)
16. [Xây dựng giao diện sản xuất — Vite + TypeScript Frontend](#16-xây-dựng-giao-diện-sản-xuất--vite--typescript-frontend)
17. [Data Flow: 3 tiến trình bất đồng bộ](#17-data-flow-3-tiến-trình-bất-đồng-bộ)
18. [Đánh giá tự động và nâng cao hiệu suất hệ thống](#18-đánh-giá-tự-động-và-nâng-cao-hiệu-suất-hệ-thống)
19. [10 nguyên lý Agentic AI Engineering](#19-10-nguyên-lý-agentic-ai-engineering)
20. [Tổng kết sản phẩm đạt được](#20-tổng-kết-sản-phẩm-đạt-được)
21. [Hướng dẫn khởi chạy](#21-hướng-dẫn-khởi-chạy)

---

## 1. Executive Summary

### Nhiệm vụ chính

Dự án **Autonomous Traders** xây dựng một **sàn giao dịch cổ phiếu mô phỏng tự trị (autonomous equity trading simulation)** hoàn chỉnh, trong đó **4 Agent AI giao dịch** hoạt động song song, mỗi Agent mang phong cách đầu tư của một huyền thoại tài chính khác nhau, tự động nghiên cứu thị trường, đưa ra quyết định mua/bán cổ phiếu, và **tự tiến hóa chiến lược** dựa trên kết quả thực tế.

### Mục đích chính

- **Minh họa kiến trúc Multi-Agent** cộng tác phức tạp: nhiều Agent chạy song song, mỗi Agent có bộ công cụ riêng biệt, phối hợp thông qua MCP servers.
- **Kết hợp Code Orchestration + LLM Orchestration**: vòng lặp Python cứng kiểm soát chu kỳ, LLM tự quyết định hành động bên trong mỗi chu kỳ.
- **Xây dựng hệ thống production-ready**: từ prototype Gradio đến fullstack app FastAPI + Vite + TypeScript.
- **Phục vụ hoàn toàn mục đích giáo dục** — tuyệt đối KHÔNG sử dụng cho giao dịch tiền thật.

### 6 tính năng nổi bật

| # | Tính năng | Mô tả |
|---|-----------|-------|
| 1 | **Commercial Focus** | Ứng dụng sâu vào ngành dọc tài chính (Financial Services) |
| 2 | **Multi-MCP Configuration** | 6 MCP servers song song, 17+ công cụ |
| 3 | **Mixed Orchestration** | Kết hợp điều phối bằng Python code + LLM autonomy |
| 4 | **Agent Cooperation** | Mô hình `agent-as-tool` (`as_tool()`) để phối hợp |
| 5 | **Feedback & Evaluation Loop** | Agent tự đánh giá lời/lỗ và tự sửa chiến lược |
| 6 | **Strict Educational Warning** | Hoàn toàn cho mục đích học tập |

---

## 2. Kiến trúc tổng thể

### Sơ đồ kiến trúc hệ thống

```mermaid
graph TB
    subgraph "Trading Floor Engine<br/>(trading_floor.py)"
        TF["Scheduler Loop<br/>asyncio.gather()"]
    end

    subgraph "Trader Agents"
        W["Warren<br/>Value Investing"]
        G["George<br/>Macro Trading"]
        R["Ray<br/>Systematic/Risk Parity"]
        C["Cathie<br/>Crypto/Disruptive"]
    end

    subgraph "Trader MCP Servers (3)"
        AS["Accounts Server<br/>accounts_server.py"]
        PS["Push Server<br/>push_server.py"]
        MS["Market Server<br/>market.py / market_server.py"]
    end

    subgraph "Researcher Agents (as_tool)"
        RW["Researcher for Warren"]
        RG["Researcher for George"]
        RR["Researcher for Ray"]
        RC["Researcher for Cathie"]
    end

    subgraph "Researcher MCP Servers (3)"
        FS["Fetch Server<br/>mcp-server-fetch"]
        TS["Tavily Search<br/>tavily-mcp"]
        MEM["Memory Server<br/>mcp-memory-libsql"]
    end

    subgraph "Data Layer"
        DB["accounts.db<br/>(SQLite)"]
        MEMDB["memory/*.db<br/>(LibSQL per trader)"]
    end

    subgraph "Observability"
        LT["LogTracer<br/>(TracingProcessor)"]
    end

    subgraph "Frontend Layer"
        API["FastAPI<br/>api.py :8000"]
        VITE["Vite + TypeScript<br/>:5173"]
        GRADIO["Gradio Dashboard<br/>app.py"]
    end

    TF -->|"await asyncio.gather()"| W & G & R & C
    W -->|"MCP Stdio"| AS & PS & MS
    G -->|"MCP Stdio"| AS & PS & MS
    R -->|"MCP Stdio"| AS & PS & MS
    C -->|"MCP Stdio"| AS & PS & MS

    W -->|"as_tool()"| RW
    G -->|"as_tool()"| RG
    R -->|"as_tool()"| RR
    C -->|"as_tool()"| RC

    RW -->|"MCP Stdio"| FS & TS & MEM
    RG -->|"MCP Stdio"| FS & TS & MEM
    RR -->|"MCP Stdio"| FS & TS & MEM
    RC -->|"MCP Stdio"| FS & TS & MEM

    AS -->|"read/write"| DB
    LT -->|"write_log()"| DB
    MEM -->|"isolated DB"| MEMDB

    API -->|"read only"| DB
    VITE -->|"HTTP /api proxy"| API
    GRADIO -->|"read directly"| DB
```

### Mô tả kiến trúc

Kiến trúc hệ thống được chia thành **5 tầng chính**:

1. **Trading Floor Engine** (`trading_floor.py`): Scheduler Python chạy vòng lặp vô hạn, mỗi chu kỳ (mặc định 60 phút) khởi chạy đồng thời 4 Trader bằng `asyncio.gather()`.

2. **Agent Layer** — 2 loại Agent:
   - **Trader Agent**: Quyết định mua/bán cổ phiếu, quản lý danh mục đầu tư.
   - **Researcher Agent**: Nghiên cứu tin tức, tìm kiếm cơ hội đầu tư trên web.

3. **MCP Server Layer** — 6 MCP Servers tổng cộng:
   - 3 servers phục vụ Trader (Accounts, Push, Market)
   - 3 servers phục vụ Researcher (Fetch, Tavily, Memory)

4. **Data Layer**: SQLite database chung (`accounts.db`) cho tài khoản + logs; LibSQL databases cô lập (`memory/*.db`) cho bộ nhớ dài hạn của mỗi Researcher.

5. **Presentation Layer**: 2 phương án giao diện — Gradio (prototype) và Vite+FastAPI (production).

---

## 3. Cây thư mục dự án

```
6_mcp/
├── app.py                      # Entry point cho Gradio dashboard
├── accounts.db                 # SQLite DB chung (accounts + logs)
├── 4_lab4.ipynb                # Lab Day 4 - Xây dựng trading floor
├── 5_lab5.ipynb                # Lab Day 5 - Observability + Production frontend
│
├── backend/                    # Python package chứa toàn bộ logic Agent
│   ├── __init__.py
│   ├── trading_floor.py        # Scheduler vòng lặp chạy 4 trader
│   ├── traders.py              # Class Trader + logic khởi tạo Agent
│   ├── tracers.py              # LogTracer kế thừa TracingProcessor
│   ├── mcp_servers.py          # Cấu hình 6 MCP Servers (Stdio)
│   ├── accounts.py             # Model Account (Pydantic) + buy/sell logic
│   ├── accounts_server.py      # MCP Server: Accounts (tools + resources)
│   ├── accounts_client.py      # MCP Client: đọc account qua Stdio
│   ├── api.py                  # FastAPI app phơi bày JSON API
│   ├── database.py             # SQLite CRUD (accounts + logs tables)
│   ├── market.py               # Giá cổ phiếu (Massive API hoặc simulator)
│   ├── market_server.py        # MCP Server: Market Data (lookup_share_price)
│   ├── market_simulator.py     # Giả lập giá bằng value noise
│   ├── push_server.py          # MCP Server: Pushover push notification
│   ├── templates.py            # System prompts cho Trader + Researcher
│   └── reset.py                # Reset 4 tài khoản về $10,000 + chiến lược gốc
│
├── frontend/                   # Vite + TypeScript SPA
│   ├── index.html              # HTML shell
│   ├── vite.config.ts          # Proxy /api -> port 8000
│   ├── package.json            # Dependencies (uPlot)
│   ├── tsconfig.json
│   └── src/
│       ├── main.ts             # Entry point: build panels, polling loop
│       ├── api.ts              # HTTP client gọi FastAPI endpoints
│       ├── panel.ts            # Component TraderPanel (1 góc màn hình)
│       ├── chart.ts            # Biểu đồ uPlot (portfolio value over time)
│       ├── heatmap.ts          # Heatmap tỷ trọng holdings
│       ├── log.ts              # Log viewer (phân màu theo loại span)
│       ├── state.ts            # State management cho mỗi trader
│       ├── transactions.ts     # Bảng lịch sử giao dịch
│       ├── theme.ts            # Dark/Light mode toggle
│       └── styles.css          # Toàn bộ CSS
│
├── memory/                     # LibSQL databases cô lập cho mỗi Researcher
│   ├── warren.db
│   ├── george.db
│   ├── ray.db
│   └── cathie.db
│
├── demo/                       # Gradio UI package (prototype dashboard)
│
└── tai_lieu/                   # Tài liệu học tập
    ├── day4_summary.md
    ├── day5_summary.md
    └── Readme_Project_Opus.md  # File này
```

---

## 4. 6 MCP Servers chi tiết

Hệ thống sử dụng **6 MCP Server** chạy qua cơ chế truyền tải **Stdio** (Standard Input/Output), được khai báo trong [mcp_servers.py](file:///home/hieu0606sunny/AiAgent_t7_2026_wsl/agents/6_mcp/backend/mcp_servers.py).

### 4.1 Nhóm Trader Servers (3 servers)

| Server | File nguồn | Lệnh khởi chạy | Tools phơi bày |
|--------|-----------|-----------------|----------------|
| **Accounts Server** | `accounts_server.py` | `uv run -m backend.accounts_server` | `get_balance`, `get_holdings`, `buy_shares`, `sell_shares`, `change_strategy` + 2 resources |
| **Push Notification Server** | `push_server.py` | `uv run -m backend.push_server` | `push` (gửi thông báo qua Pushover API) |
| **Market Data Server** | `market_server.py` hoặc Massive MCP | Xem dưới | `lookup_share_price` (hoặc tools của Massive) |

**Cơ chế fallback Market Data:**

```python
# mcp_servers.py — Tự động chọn nguồn giá
if massive_api_key:
    # Nếu có MASSIVE_API_KEY, dùng server của Massive (giá thực)
    market_params = {
        "command": "uvx",
        "args": ["--from", "git+https://github.com/massive-com/mcp_massive@v0.10.0", "mcp_massive"],
        "env": {"MASSIVE_API_KEY": massive_api_key},
    }
else:
    # Không có key → dùng market_server.py tự viết (giá giả lập)
    market_params = {"command": "uv", "args": ["run", "-m", "backend.market_server"], "cwd": PROJECT_DIR}
```

### 4.2 Nhóm Researcher Servers (3 servers)

| Server | Package | Tools phơi bày | Ghi chú |
|--------|---------|----------------|---------|
| **Fetch Server** | `mcp-server-fetch` (uvx) | `fetch` (đọc trang web qua headless browser) | Dự phòng khi Tavily bị rate limit |
| **Tavily Search Server** | `tavily-mcp` (npx) | `tavily_search` | Lọc chỉ cho phép `tavily_search` bằng `create_static_tool_filter` |
| **Memory Server** | `mcp-memory-libsql` (npx) | Knowledge graph CRUD | LibSQL database cô lập theo tên trader |

**Kỹ thuật lọc công cụ (Tool Filtering):**

```python
# mcp_servers.py — Chỉ cho Researcher dùng tavily_search, không dùng deep-research
search = MCPServerStdio(
    {"command": "npx", "args": ["-y", "tavily-mcp@latest"], "env": tavily_env},
    client_session_timeout_seconds=TIMEOUT,
    tool_filter=create_static_tool_filter(allowed_tool_names=["tavily_search"]),
    # ^ Kỹ thuật Context Engineering: giới hạn công cụ Agent "nhìn thấy"
    # để Agent tập trung vào tìm kiếm nhanh thay vì chạy deep-research tốn token
)
```

### 4.3 Tổng hợp: Cấu hình hàm khởi tạo

```python
# mcp_servers.py

def trader_mcp_servers() -> list[MCPServerStdio]:
    """3 MCP servers cho Trader: Accounts, Push, Market."""
    params = [
        {"command": "uv", "args": ["run", "-m", "backend.accounts_server"], "cwd": PROJECT_DIR},
        {"command": "uv", "args": ["run", "-m", "backend.push_server"], "cwd": PROJECT_DIR},
        market_params,
    ]
    return [MCPServerStdio(p, client_session_timeout_seconds=TIMEOUT) for p in params]


def researcher_mcp_servers(name: str) -> list[MCPServerStdio]:
    """3 MCP servers cho Researcher: Fetch, Tavily, Memory (cô lập theo tên)."""
    fetch = MCPServerStdio(
        {"command": "uvx", "args": ["mcp-server-fetch"]},
        client_session_timeout_seconds=TIMEOUT,
    )
    search = MCPServerStdio(
        {"command": "npx", "args": ["-y", "tavily-mcp@latest"], "env": tavily_env},
        client_session_timeout_seconds=TIMEOUT,
        tool_filter=create_static_tool_filter(allowed_tool_names=["tavily_search"]),
    )
    memory = MCPServerStdio(
        {
            "command": "npx",
            "args": ["-y", "mcp-memory-libsql"],
            # Mỗi Researcher có database riêng: memory/warren.db, memory/george.db, ...
            "env": {"LIBSQL_URL": f"file:./memory/{name}.db"},
        },
        client_session_timeout_seconds=TIMEOUT,
    )
    return [fetch, search, memory]
```

---

## 5. Hệ thống Agent 2 tầng: Trader + Researcher

### 5.1 Thiết kế tổng quan

Hệ thống sử dụng kiến trúc **2 tầng Agent** được thiết kế dựa trên nguyên lý **Context Engineering** — phân chia vai trò theo ngữ cảnh tối ưu thay vì bắt chước tổ chức con người:

```mermaid
graph LR
    subgraph "Tầng 1: Trader Agent"
        T["Trader<br/>(quyết định mua/bán)"]
    end

    subgraph "Tầng 2: Researcher Agent (as_tool)"
        R["Researcher<br/>(nghiên cứu web/tin tức)"]
    end

    T -->|"Gọi tool 'Researcher'<br/>LLM Orchestration"| R
    R -->|"Trả kết quả tóm tắt"| T
```

**Tại sao tách 2 tầng?**
- **Tiết kiệm token**: Trader không cần nạp toàn bộ kết quả tìm kiếm web thô, chỉ nhận bản tóm tắt sạch.
- **Prompts gọn gàng**: Mỗi Agent có bộ instructions tập trung vào đúng nhiệm vụ.
- **Tách bạch công cụ**: Trader dùng 3 MCP servers (accounts, push, market); Researcher dùng 3 MCP servers khác (fetch, search, memory).
- **Không bị loãng context**: Nhồi nhét cả 6 servers vào 1 Agent sẽ làm LLM dễ bị nhầm lẫn.

### 5.2 Bốn Trader Agent

Mỗi Trader Agent đại diện cho một huyền thoại giao dịch tài chính, mang phong cách đầu tư riêng biệt:

| Trader | Huyền thoại | Phong cách | Chiến lược ban đầu |
|--------|-------------|-----------|---------------------|
| **Warren** | Warren Buffett | Patience (Kiên nhẫn) | Đầu tư giá trị dài hạn, tập trung vào doanh nghiệp chất lượng cao |
| **George** | George Soros | Bold (Táo bạo) | Giao dịch vĩ mô, đặt cược ngược xu hướng thị trường |
| **Ray** | Ray Dalio | Systematic (Hệ thống) | Phân bổ rủi ro đa dạng, risk parity, theo dõi chu kỳ kinh tế |
| **Cathie** | Cathie Wood | Crypto (Đổi mới sáng tạo) | Đầu tư táo bạo vào crypto ETF và công nghệ đột phá |

**Chiến lược ban đầu** được khai báo trong [reset.py](file:///home/hieu0606sunny/AiAgent_t7_2026_wsl/agents/6_mcp/backend/reset.py) và lưu vào SQLite. Mỗi Trader bắt đầu với **$10,000 tiền mặt**.

### 5.3 Lớp Trader — Code walkthrough

```python
# traders.py — Class Trader

class Trader:
    def __init__(self, name: str, lastname="Trader", model_name="gpt-5.4-mini"):
        self.name = name
        self.lastname = lastname
        self.agent = None
        self.model_name = model_name
        self.do_trade = True  # Luân phiên: True = giao dịch mới, False = rebalance

    async def create_agent(self, trader_mcp_servers, researcher_mcp_servers) -> Agent:
        # 1. Tạo Researcher → bọc thành Tool
        tool = await get_researcher_tool(researcher_mcp_servers, self.model_name)
        # 2. Tạo Trader Agent với Tool "Researcher" + 3 MCP Servers
        self.agent = Agent(
            name=self.name,
            instructions=trader_instructions(self.name),  # System prompt từ templates.py
            model=get_model(self.model_name),              # Hỗ trợ đa mô hình
            tools=[tool],                                   # Researcher as Tool
            mcp_servers=trader_mcp_servers,                 # 3 MCP servers
        )
        return self.agent

    async def run(self):
        """Chạy 1 chu kỳ giao dịch, luân phiên trade/rebalance."""
        try:
            await self.run_with_trace()
        except Exception as e:
            print(f"Error running trader {self.name}: {e}")
        self.do_trade = not self.do_trade  # Đảo trạng thái cho chu kỳ tiếp theo
```

**Cơ chế luân phiên Trade / Rebalance:**
- Chu kỳ lẻ (`do_trade = True`): Agent nhận `trade_message` → tìm kiếm cơ hội mới, mua cổ phiếu.
- Chu kỳ chẵn (`do_trade = False`): Agent nhận `rebalance_message` → xem xét danh mục hiện tại, bán/mua lại + cân nhắc thay đổi chiến lược.

### 5.4 Hỗ trợ đa mô hình LLM

Dự án hỗ trợ chạy 4 Trader trên **4 mô hình AI khác nhau** bằng biến môi trường `USE_MANY_MODELS`:

```python
# trading_floor.py
if USE_MANY_MODELS:
    model_names = ["gpt-5.5", "deepseek-v4-flash", "gemini-3.5-flash", "grok-4.3"]
else:
    model_names = ["gpt-5.4-mini"] * 4  # Tất cả dùng chung 1 mô hình
```

Hàm `get_model()` trong [traders.py](file:///home/hieu0606sunny/AiAgent_t7_2026_wsl/agents/6_mcp/backend/traders.py) tự động routing đến đúng API endpoint:

```python
# traders.py — Routing mô hình theo tên
def get_model(model_name: str):
    if "/" in model_name:
        return OpenAIChatCompletionsModel(model=model_name, openai_client=openrouter_client)
    elif "deepseek" in model_name:
        return OpenAIChatCompletionsModel(model=model_name, openai_client=deepseek_client)
    elif "grok" in model_name:
        return OpenAIChatCompletionsModel(model=model_name, openai_client=grok_client)
    elif "gemini" in model_name:
        return OpenAIChatCompletionsModel(model=model_name, openai_client=gemini_client)
    else:
        return model_name  # OpenAI native (gpt-5.4-mini, gpt-5.5)
```

### 5.5 System Prompts — Templates

Prompts được tách riêng vào [templates.py](file:///home/hieu0606sunny/AiAgent_t7_2026_wsl/agents/6_mcp/backend/templates.py), tuân thủ nguyên tắc phân tách mã nguồn chuyên nghiệp:

| Hàm | Mục đích | Agent nhận |
|-----|----------|-----------|
| `researcher_instructions()` | System prompt cho Researcher: tìm kiếm web, lưu tri thức vào knowledge graph | Researcher |
| `trader_instructions(name)` | System prompt cho Trader: quản lý danh mục, gọi Researcher, gửi push | Trader |
| `trade_message(name, strategy, account)` | User message: tìm cơ hội mới + thực hiện giao dịch | Trader (chu kỳ trade) |
| `rebalance_message(name, strategy, account)` | User message: xem xét danh mục + cập nhật chiến lược | Trader (chu kỳ rebalance) |
| `research_tool()` | Mô tả tool description cho `as_tool()` | Trader (mô tả Researcher) |

---

## 6. Kỹ thuật lập trình bất tuần tự và bất đồng bộ

### 6.1 `asyncio.gather()` — Chạy song song 4 Trader

Kỹ thuật cốt lõi cho phép 4 Trader Agent hoạt động **đồng thời** thay vì tuần tự:

```python
# trading_floor.py — Chạy song song cả 4 trader
async def run_every_n_minutes():
    add_trace_processor(LogTracer())  # Đăng ký bộ thu vết 1 lần
    traders = create_traders()         # Khởi tạo 4 Trader
    while True:
        if RUN_EVEN_WHEN_MARKET_IS_CLOSED or is_market_open():
            # asyncio.gather() khởi chạy song song TẤT CẢ 4 trader
            # Mỗi trader.run() là một coroutine async độc lập
            await asyncio.gather(*[trader.run() for trader in traders])
        else:
            print("Market is closed, skipping run")
        # Ngủ chờ chu kỳ tiếp theo (mặc định 60 phút)
        await asyncio.sleep(RUN_EVERY_N_MINUTES * 60)
```

**Tại sao dùng `asyncio.gather()` thay vì chạy tuần tự?**
- 4 Trader hoạt động **không phụ thuộc lẫn nhau** — mỗi Agent có tài khoản riêng, MCP servers riêng.
- Nếu chạy tuần tự: Tổng thời gian = Σ(thời gian mỗi trader). Nếu mỗi trader mất 2 phút → tổng 8 phút.
- Với `asyncio.gather()`: Tổng thời gian = max(thời gian mỗi trader) ≈ 2 phút.
- Kỹ thuật này tận dụng **I/O-bound concurrency** của Python asyncio — trong khi trader A chờ API response, trader B đang xử lý.

### 6.2 `AsyncExitStack` — Quản lý đa ngữ cảnh async

Khi mỗi Trader cần mở đồng thời 3 MCP servers (Trader) + 3 MCP servers (Researcher) = **6 context managers async**, `AsyncExitStack` là giải pháp tối ưu:

```python
# traders.py — Mở song song 6 MCP servers cho 1 Trader
async def run_with_mcp_servers(self):
    async with AsyncExitStack() as stack:
        # Mở 3 MCP servers cho Trader
        trader_servers = [
            await stack.enter_async_context(server) for server in trader_mcp_servers()
        ]
        # Mở 3 MCP servers cho Researcher (cô lập theo tên)
        researcher_servers = [
            await stack.enter_async_context(server)
            for server in researcher_mcp_servers(self.name)
        ]
        await self.run_agent(trader_servers, researcher_servers)
    # Khi thoát khỏi `async with`, AsyncExitStack tự đóng tất cả 6 servers
```

**`AsyncExitStack` giải quyết gì?**
- Không cần viết 6 lớp `async with` lồng nhau (pyramid of doom).
- Tự động cleanup: nếu 1 server crash, các server còn lại vẫn được đóng đúng cách.
- Số lượng servers có thể thay đổi linh hoạt (thêm/bớt) mà không cần sửa cấu trúc code.

### 6.3 Frontend Polling — `setInterval()` bất đồng bộ

Frontend TypeScript sử dụng cơ chế **polling bất đồng bộ** để cập nhật UI:

```typescript
// main.ts — Polling loop
async function main(): Promise<void> {
  await loadMarket();   // Đọc thông tin sàn mở/đóng
  await buildPanels();  // Dựng DOM cho 4 trader panels
  await pollData();     // Gọi API lấy dữ liệu lần đầu
  await pollLogs();     // Gọi API lấy logs lần đầu

  // Lập lịch polling định kỳ
  setInterval(pollData, 6000);  // Dữ liệu tài sản: mỗi 6 giây
  setInterval(pollLogs, 2000);  // Nhật ký hoạt động: mỗi 2 giây
}
```

---

## 7. Điều phối Workflow bằng code — Code Orchestration

### 7.1 Khái niệm

**Code Orchestration** (điều phối bằng mã nguồn) là kỹ thuật kiểm soát thứ tự thực thi, vòng lặp và logic rẽ nhánh của các Agent bằng mã lập trình Python cứng, thay vì để LLM tự quyết định.

### 7.2 Áp dụng trong dự án

Dự án sử dụng Code Orchestration cho **vòng lặp scheduler bên ngoài**:

```mermaid
flowchart TD
    START["Khởi động<br/>trading_floor.py"] --> REG["Đăng ký LogTracer"]
    REG --> CREATE["Tạo 4 Trader objects"]
    CREATE --> CHECK{"Sàn mở cửa?<br/>hoặc RUN_EVEN_WHEN<br/>_MARKET_IS_CLOSED?"}
    CHECK -->|Yes| GATHER["asyncio.gather()<br/>Chạy song song 4 trader"]
    CHECK -->|No| SKIP["Skip: Market is closed"]
    GATHER --> SLEEP["asyncio.sleep()<br/>Chờ RUN_EVERY_N_MINUTES"]
    SKIP --> SLEEP
    SLEEP --> CHECK
```

**Phần Code Orchestration kiểm soát:**
- ⏰ **Thời gian chạy**: `RUN_EVERY_N_MINUTES` (mặc định 60 phút)
- 🏛️ **Điều kiện chạy**: `is_market_open()` + `RUN_EVEN_WHEN_MARKET_IS_CLOSED`
- 🔄 **Luân phiên mode**: `self.do_trade = not self.do_trade` (trade ↔ rebalance)
- ⚡ **Song song hóa**: `asyncio.gather()` chạy 4 trader đồng thời

**Phần LLM Orchestration tự quyết bên trong mỗi Trader:**
- LLM tự quyết định: gọi Researcher hay không? Mua cổ phiếu nào? Bán bao nhiêu?
- LLM tự quyết định: cập nhật chiến lược hay giữ nguyên?
- LLM tự quyết định: gửi nội dung push notification gì?

### 7.3 Tại sao kết hợp cả hai?

| Khía cạnh | Code Orchestration | LLM Orchestration |
|-----------|-------------------|-------------------|
| **Tính ổn định** | Cao — kết quả dự đoán được | Thấp — phụ thuộc vào suy luận LLM |
| **Tính linh hoạt** | Thấp — phải sửa code khi đổi logic | Cao — LLM tự thích ứng |
| **Dùng cho** | Vòng lặp, lập lịch, kiểm tra điều kiện | Ra quyết định nghiệp vụ phức tạp |
| **Ví dụ** | "Chạy mỗi 60 phút" | "Mua 10 cổ phiếu AAPL vì..." |

---

## 8. Chuỗi gọi công cụ tự trị — Autonomous Tool Chaining

### 8.1 Khái niệm

**Autonomous Tool Chaining** là khả năng LLM tự lập luận (reasoning) để quyết định gọi liên tục nhiều công cụ khác nhau — hoặc gọi lặp lại cùng một công cụ với tham số khác — mà **không cần sự can thiệp của con người** tại bất kỳ bước nào.

### 8.2 Minh chứng thực tế từ traces

Trong một chu kỳ chạy thực tế, Agent **George** (chạy trên DeepSeek V3/V4) đã thực hiện:
- **58 lượt gọi công cụ (tool calls)** trong 1 chu kỳ đơn lẻ
- Gọi công cụ **Researcher 2 lần** hoàn toàn tự động (lần 1: nghiên cứu cơ hội, lần 2: xác nhận thông tin bổ sung)

Đây là chuỗi hành động tự trị điển hình:

```
1. George → get_balance("George")              # Kiểm tra số dư
2. George → get_holdings("George")              # Xem danh mục hiện tại
3. George → Researcher("Tìm cơ hội macro...")   # Gọi Researcher lần 1
   3.1 Researcher → tavily_search(...)          # Researcher tự tìm web
   3.2 Researcher → fetch(url)                  # Researcher đọc bài báo
   3.3 Researcher → create_entities(...)        # Lưu vào knowledge graph
   3.4 Researcher → trả kết quả tóm tắt
4. George → lookup_share_price("NVDA")          # Kiểm tra giá
5. George → lookup_share_price("TSLA")          # Kiểm tra giá khác
6. George → buy_shares("George", "NVDA", 5, "Macro thesis: ...")  # Mua!
7. George → Researcher("Xác nhận tin tức về...")  # Gọi Researcher lần 2
   7.1 Researcher → tavily_search(...)
   7.2 Researcher → read_entities(...)          # Đọc lại knowledge graph
   7.3 Researcher → trả kết quả
8. George → sell_shares("George", "AMD", 3, "Cut loss...")  # Bán!
9. George → push("Portfolio update: ...")       # Gửi thông báo
```

**Điểm mấu chốt:** Toàn bộ chuỗi từ bước 1 đến bước 9 diễn ra **hoàn toàn tự động**. Code Python chỉ gọi `Runner.run(agent, message, max_turns=30)` một lần duy nhất — phần còn lại là LLM tự quyết.

### 8.3 Giới hạn `max_turns`

```python
MAX_TURNS = 30  # Giới hạn tối đa 30 lượt gọi tool để tránh vòng lặp vô hạn
await Runner.run(self.agent, message, max_turns=MAX_TURNS)
```

`max_turns=30` là guardrail quan trọng: nếu Agent bị rơi vào vòng lặp (gọi tool → thất bại → retry → thất bại...), nó sẽ tự dừng sau 30 lượt thay vì chạy vô tận tiêu tốn API quota.

---

## 9. Agent-as-Tool Pattern

### 9.1 Khái niệm

**Agent-as-Tool** là kỹ thuật đóng gói toàn bộ vòng lặp hoạt động của một Agent con (Researcher) thành **một công cụ duy nhất** (Tool object) phơi ra cho Agent cha (Trader) sử dụng.

### 9.2 So sánh với Handoff

| Khía cạnh | Agent-as-Tool | Handoff |
|-----------|--------------|---------|
| **Quyền kiểm soát** | Agent cha giữ quyền kiểm soát hội thoại | Toàn bộ hội thoại được chuyển sang Agent mới |
| **Kết quả** | Agent cha chỉ nhận bản tóm tắt | Agent mới tiếp quản toàn bộ |
| **Lịch sử chat** | Agent cha không thấy chi tiết bên trong Agent con | Lịch sử được chia sẻ |
| **Dùng khi** | Agent cha cần kết quả để tiếp tục quyết định | Nhiệm vụ cần chuyên gia tiếp quản hoàn toàn |

### 9.3 Implementation

```python
# traders.py — Đóng gói Researcher thành Tool

async def get_researcher(mcp_servers, model_name) -> Agent:
    """Tạo Agent Researcher với 3 MCP servers."""
    researcher = Agent(
        name="Researcher",
        instructions=researcher_instructions(),  # System prompt nghiên cứu
        model=get_model(model_name),
        mcp_servers=mcp_servers,                  # Fetch + Tavily + Memory
    )
    return researcher


async def get_researcher_tool(mcp_servers, model_name) -> Tool:
    """Bọc Researcher thành Tool cho Trader sử dụng."""
    researcher = await get_researcher(mcp_servers, model_name)
    # .as_tool() biến toàn bộ Agent thành 1 Tool object
    return researcher.as_tool(
        tool_name="Researcher",
        tool_description=research_tool()  # Mô tả để Trader hiểu tool làm gì
    )
```

**Từ góc nhìn của Trader Agent**, "Researcher" chỉ là một tool bình thường trong danh sách công cụ, giống như `buy_shares` hay `lookup_share_price`. Trader gọi nó bằng cách mô tả yêu cầu nghiên cứu, và nhận lại bản tóm tắt kết quả — mà **không biết** bên trong Researcher đã gọi bao nhiêu tools, truy cập bao nhiêu trang web.

---

## 10. Information Leakage và cách khắc phục

### 10.1 Vấn đề

**Information Leakage** (rò rỉ thông tin) xảy ra khi dữ liệu hoặc tri thức nghiên cứu của Agent này bị Agent khác đọc được ngoài ý muốn, do **dùng chung tệp lưu trữ hoặc database**.

**Hậu quả trong ngữ cảnh tài chính:**
- Chiến lược "Đầu cơ táo bạo" của George bị đồng hóa với chiến lược "Giá trị kiên nhẫn" của Warren.
- Mất tính đa dạng danh mục đầu tư → 4 trader đưa ra quyết định **giống hệt nhau**.
- Triệt tiêu mục đích thi đấu và so sánh hiệu suất giữa các chiến lược.

### 10.2 Cách khắc phục

Mỗi Researcher Agent sở hữu **một file database bộ nhớ dài hạn riêng biệt**, cô lập hoàn toàn:

```python
# mcp_servers.py — Database cô lập theo tên trader
memory = MCPServerStdio(
    {
        "command": "npx",
        "args": ["-y", "mcp-memory-libsql"],
        "env": {"LIBSQL_URL": f"file:./memory/{name}.db"},
        #                                    ^^^^^^^^^^^
        # Mỗi trader có file riêng:
        #   memory/warren.db  → Researcher của Warren
        #   memory/george.db  → Researcher của George
        #   memory/ray.db     → Researcher của Ray
        #   memory/cathie.db  → Researcher của Cathie
    },
    client_session_timeout_seconds=TIMEOUT,
)
```

**Kết quả:** 4 Researcher hoạt động như 4 **bộ não nghiên cứu hoàn toàn cô lập**, xây dựng knowledge graph riêng → duy trì tính đa dạng chiến lược giữa 4 Trader.

---

## 11. Nâng cấp bảo mật bộ nhớ dài hạn — LibSQL Memory

### 11.1 Vấn đề với JSON Memory truyền thống

Memory MCP Server truyền thống (`@modelcontextprotocol/server-memory`) lưu dữ liệu vào **file JSON thô**. Khi 4 Agent chạy song song (`asyncio.gather()`), 4 tiến trình Researcher đồng thời:
1. Mở file JSON
2. Đọc nội dung
3. Thêm dữ liệu mới
4. Ghi đè lại file

→ Xảy ra **race condition**: Agent B ghi đè file vừa được Agent A cập nhật → mất dữ liệu của Agent A.

### 11.2 Giải pháp: `mcp-memory-libsql`

Thay thế bằng package `mcp-memory-libsql` — Memory MCP Server sử dụng **LibSQL database**:

| Khía cạnh | JSON Memory | LibSQL Memory |
|-----------|-------------|---------------|
| **Concurrent writes** | Race condition, mất dữ liệu | SQLite-level locking, an toàn |
| **File format** | `.json` (đọc được bằng mắt) | `.db` (cần SQLite viewer) |
| **Scalability** | Giới hạn bởi file I/O | Hỗ trợ HTTP remote + replication |
| **Data integrity** | Không có transaction | ACID transactions |

**LibSQL** là một bản phân nhánh (fork) mã nguồn mở của SQLite, được tối ưu hóa cho môi trường đám mây và biên (edge computing). Nó hỗ trợ:
- Kết nối từ xa qua HTTP
- Cơ chế nhân bản (replication)
- An toàn khi ghi đồng thời từ nhiều tiến trình

---

## 12. TracingProcessor và LogTracer

### 12.1 Khái niệm TracingProcessor

`TracingProcessor` là lớp giao diện (interface) của **OpenAI Agents SDK** cung cấp **4 hook** (điểm đánh chặn) cho phép lập trình viên chèn thêm logic xử lý khi một trace hoặc span bắt đầu/kết thúc:

| Hook | Khi nào kích hoạt |
|------|-------------------|
| `on_trace_start(trace)` | Khi một trace mới bắt đầu (ví dụ: Warren bắt đầu giao dịch) |
| `on_trace_end(trace)` | Khi trace kết thúc |
| `on_span_start(span)` | Khi một span con bắt đầu (ví dụ: gọi tool `buy_shares`) |
| `on_span_end(span)` | Khi span con kết thúc |

### 12.2 LogTracer — Custom Implementation

[tracers.py](file:///home/hieu0606sunny/AiAgent_t7_2026_wsl/agents/6_mcp/backend/tracers.py) kế thừa `TracingProcessor` để **đánh chặn mọi hoạt động** của Agent và ghi vào SQLite:

```python
# tracers.py — LogTracer đầy đủ

ALPHANUM = string.ascii_lowercase + string.digits

def make_trace_id(tag: str) -> str:
    """
    Tạo trace_id có format: 'trace_<tag>0<random>'
    Ví dụ: 'trace_warren0a3f8b2c1d...'
    Mục đích: trace_id chứa tên trader để LogTracer parse ra được.
    """
    tag += "0"  # Dùng '0' làm ký tự phân tách
    pad_len = 32 - len(tag)
    random_suffix = ''.join(secrets.choice(ALPHANUM) for _ in range(pad_len))
    return f"trace_{tag}{random_suffix}"


class LogTracer(TracingProcessor):

    def get_name(self, trace_or_span: Trace | Span) -> str | None:
        """Trích xuất tên trader từ trace_id.
        
        trace_id format: 'trace_warren0a3f8b2c1d...'
        Bước 1: split('_') → ['trace', 'warren0a3f8b2c1d...']
        Bước 2: lấy phần tử [1] → 'warren0a3f8b2c1d...'
        Bước 3: split('0') → ['warren', 'a3f8b2c1d...']
        Bước 4: lấy phần tử [0] → 'warren'
        """
        trace_id = trace_or_span.trace_id
        name = trace_id.split("_")[1]
        if '0' in name:
            return name.split("0")[0]
        else:
            return None

    def on_trace_start(self, trace) -> None:
        name = self.get_name(trace)
        if name:
            write_log(name, "trace", f"Started: {trace.name}")

    def on_trace_end(self, trace) -> None:
        name = self.get_name(trace)
        if name:
            write_log(name, "trace", f"Ended: {trace.name}")

    def on_span_start(self, span) -> None:
        name = self.get_name(span)
        type = span.span_data.type if span.span_data else "span"
        if name:
            message = "Started"
            if span.span_data:
                if span.span_data.type:
                    message += f" {span.span_data.type}"  # Ví dụ: "function", "agent"
                if hasattr(span.span_data, "name") and span.span_data.name:
                    message += f" {span.span_data.name}"  # Ví dụ: "buy_shares"
                if hasattr(span.span_data, "server") and span.span_data.server:
                    message += f" {span.span_data.server}"
            if span.error:
                message += f" {span.error}"
            # Ghi trực tiếp vào SQLite
            write_log(name, type, message)

    def on_span_end(self, span) -> None:
        # Tương tự on_span_start nhưng ghi "Ended" thay vì "Started"
        name = self.get_name(span)
        type = span.span_data.type if span.span_data else "span"
        if name:
            message = "Ended"
            if span.span_data:
                if span.span_data.type:
                    message += f" {span.span_data.type}"
                if hasattr(span.span_data, "name") and span.span_data.name:
                    message += f" {span.span_data.name}"
                if hasattr(span.span_data, "server") and span.span_data.server:
                    message += f" {span.span_data.server}"
            if span.error:
                message += f" {span.error}"
            write_log(name, type, message)

    def force_flush(self) -> None:
        pass

    def shutdown(self) -> None:
        pass
```

### 12.3 Đăng ký LogTracer vào SDK

```python
# trading_floor.py — Đăng ký 1 lần duy nhất
from agents import add_trace_processor
add_trace_processor(LogTracer())
```

Sau khi đăng ký, **mọi** Agent trong process (cả 4 Trader + 4 Researcher) đều tự động được giám sát bởi LogTracer.

---

## 13. Triển khai khả năng quan sát — Observability

### 13.1 Tổng quan

**Observability** (khả năng quan sát) là khả năng đo lường và theo dõi trạng thái bên trong của hệ thống Agent dựa trên các đầu ra và vết chạy (traces) mà nó tạo ra.

### 13.2 Pipeline Observability

```mermaid
flowchart LR
    SDK["OpenAI Agents SDK<br/>(sinh traces/spans)"] -->|"hook events"| LT["LogTracer<br/>(TracingProcessor)"]
    LT -->|"write_log()"| DB["accounts.db<br/>bảng logs"]
    DB -->|"read_log()"| API["FastAPI<br/>/api/traders/{name}/logs"]
    API -->|"HTTP JSON"| FE["Frontend<br/>(polling mỗi 2s)"]
    FE -->|"render"| UI["Log Panel<br/>(phân màu theo loại)"]
```

### 13.3 Cấu trúc bảng logs trong SQLite

```python
# database.py — Khởi tạo bảng logs
cursor.execute('''
    CREATE TABLE IF NOT EXISTS logs (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT,          -- Tên trader (lowercase): 'warren', 'george'...
        datetime DATETIME,  -- Thời gian ghi log
        type TEXT,          -- Loại span: 'agent', 'function', 'generation'...
        message TEXT        -- Nội dung: 'Started function buy_shares'...
    )
''')
```

### 13.4 Ghi log vào database

```python
# database.py — Hàm ghi log
def write_log(name: str, type: str, message: str):
    with sqlite3.connect(DB) as conn:
        cursor = conn.cursor()
        cursor.execute('''
            INSERT INTO logs (name, datetime, type, message)
            VALUES (?, datetime('now'), ?, ?)
        ''', (name.lower(), type, message))
        conn.commit()
```

### 13.5 Phân màu log trên giao diện

Hệ thống phân màu log theo **loại span** để người dùng dễ dàng theo dõi trực quan:

```python
# api.py — Bảng màu cho log
LOG_COLORS = {
    "trace":      "#87CEEB",  # Xanh da trời nhạt — bắt đầu/kết thúc trace
    "agent":      "#00dddd",  # Cyan — hoạt động Agent
    "function":   "#00dd00",  # Xanh lá — gọi function/tool
    "generation": "#dddd00",  # Vàng — LLM đang sinh text
    "response":   "#aa00dd",  # Tím — Agent trả lời
    "account":    "#dd0000",  # Đỏ — thao tác tài khoản (mua/bán/thay đổi chiến lược)
}
```

### 13.6 Xây dựng log hoạt động của Agent ra bên ngoài

Toàn bộ pipeline này chính là kỹ thuật **đẩy log hoạt động của Agent ra bên ngoài** (UI/DB) thay vì chỉ xem trên giao diện đám mây của OpenAI:

1. **LogTracer** đánh chặn mọi span events ở mức thấp nhất trong SDK.
2. **SQLite** làm lớp trung gian lưu trữ, cho phép backend và frontend **hoàn toàn tách rời** (decoupled).
3. **FastAPI** phơi bày log qua HTTP endpoint.
4. **Frontend** polling mỗi 2 giây và render với màu sắc tương ứng.

---

## 14. Vòng lặp phản hồi tự trị — Evaluation & Feedback Loop

### 14.1 Khái niệm

**Feedback Loop** (vòng lặp phản hồi) là cơ chế trong đó **kết quả thực tế** của hành động (lời/lỗ tài sản) được đưa ngược lại làm dữ liệu đầu vào để Agent **tự đánh giá và điều chỉnh hành vi** tiếp theo.

### 14.2 Sơ đồ vòng lặp

```mermaid
flowchart TB
    A["Hành động: Mua/bán cổ phiếu"] --> B["Kết quả: Lời/lỗ thực tế"]
    B --> C["Đánh giá: Agent phân tích<br/>performance lịch sử"]
    C --> D{"Cần thay đổi<br/>chiến lược?"}
    D -->|"Có"| E["Gọi tool change_strategy<br/>Tự ghi đè chiến lược mới"]
    D -->|"Không"| F["Giữ nguyên chiến lược"]
    E --> G["Chu kỳ tiếp theo:<br/>Hành động dựa trên chiến lược MỚI"]
    F --> G
    G --> A
```

### 14.3 Tool `change_strategy`

Được khai báo trong [accounts_server.py](file:///home/hieu0606sunny/AiAgent_t7_2026_wsl/agents/6_mcp/backend/accounts_server.py):

```python
# accounts_server.py — Tool tự tiến hóa chiến lược

@mcp.tool()
async def change_strategy(name: str, strategy: str) -> str:
    """At your discretion, if you choose to, call this to change
    your investment strategy for the future.

    Args:
        name: The name of the account holder
        strategy: The new strategy for the account
    """
    return Account.get(name).change_strategy(strategy)
```

### 14.4 Kích hoạt qua Prompt Engineering

System prompt trong `templates.py` hướng dẫn Agent tự phân tích và tự sửa chiến lược:

```python
# templates.py — Trong trader_instructions()
"Review how your past trades have actually performed, and update your strategy
to reflect those lessons so your decisions keep improving over time;
you have a tool to change your strategy whenever you wish."

# templates.py — Trong rebalance_message()
"You also have a tool to change your strategy. Look at how your holdings
have actually performed and fold those lessons into your strategy so it
improves over time; you can evolve or even switch it whenever you wish."
```

### 14.5 Ý nghĩa

Đây là **đỉnh cao của thiết kế Agentic AI**: Agent không chỉ thực thi lệnh, mà còn **tự học hỏi từ kết quả thực tế** (self-improving). Vòng lặp này khép kín hoàn toàn:

> Hành động → Đánh giá hiệu quả → Rút bài học → Thay đổi chiến lược → Hành động tốt hơn

**Cảnh báo:** Cần thiết lập guardrails trong prompt để Agent không tự viết lại chiến lược trái ngược với định hướng ban đầu. Ví dụ: Warren Buffett không nên tự chuyển sang "Đầu cơ rủi ro cao vào Altcoins".

---

## 15. Xây dựng lớp API — FastAPI Backend

### 15.1 Tại sao cần lớp API?

Gradio dashboard đọc database **trực tiếp trong cùng process Python** — phù hợp làm prototype nội bộ nhưng **không scalable**. Chuyển sang kiến trúc **decoupled API** mang lại:

- Frontend và backend chạy trên **tiến trình riêng biệt**.
- Có thể thay thế frontend bất kỳ lúc nào (React, Vue, mobile app...).
- Backend có thể host trên server riêng.
- Giao tiếp qua **HTTP JSON** chuẩn hóa.

### 15.2 Các endpoint

File [api.py](file:///home/hieu0606sunny/AiAgent_t7_2026_wsl/agents/6_mcp/backend/api.py) khai báo **4 endpoint read-only**:

| Endpoint | Method | Response | Mô tả |
|----------|--------|----------|-------|
| `/api/traders` | GET | `list[dict]` | Danh sách 4 trader (name, lastname, model_name) |
| `/api/traders/{name}` | GET | `dict` | Chi tiết: balance, strategy, portfolio_value, pnl, holdings, transactions, time_series |
| `/api/traders/{name}/logs` | GET | `list[dict]` | Nhật ký hoạt động mới nhất (13 dòng gần nhất, kèm màu) |
| `/api/market` | GET | `dict` | Nguồn giá (massive/simulator) và trạng thái sàn (open/closed) |

### 15.3 Code walkthrough — Route chi tiết trader

```python
# api.py — Endpoint lấy toàn bộ thông tin 1 trader

@app.get("/api/traders/{name}")
def get_trader(name: str) -> dict:
    trader = require_trader(name)         # Validate trader tồn tại
    account = Account.get(name)           # Đọc từ SQLite
    holdings = holdings_detail(account)   # Tính market value từng cổ phiếu
    # Tổng tài sản = Tiền mặt + Giá trị thị trường của toàn bộ holdings
    portfolio_value = account.balance + sum(h["market_value"] for h in holdings)
    return {
        "name": trader["name"],
        "lastname": trader["lastname"],
        "model_name": trader["model_name"],
        "balance": account.balance,
        "strategy": account.strategy,
        "portfolio_value": portfolio_value,
        "pnl": account.calculate_profit_loss(portfolio_value),
        "holdings": holdings,
        "transactions": account.list_transactions(),
        # Chuỗi thời gian cho biểu đồ uPlot
        "time_series": [
            {"datetime": ts, "value": value}
            for ts, value in account.portfolio_value_time_series
        ],
    }
```

### 15.4 Tính toán Holdings Detail

```python
# api.py — Tính toán chi tiết holdings

def average_cost(account: Account, symbol: str) -> float:
    """Giá trung bình mua vào cho một mã cổ phiếu."""
    spend = sum(t.price * t.quantity for t in account.transactions
                if t.symbol == symbol and t.quantity > 0)
    bought = sum(t.quantity for t in account.transactions
                 if t.symbol == symbol and t.quantity > 0)
    return spend / bought if bought else 0.0

def holdings_detail(account: Account) -> list[dict]:
    """Holdings kèm giá hiện tại, market value, unrealized P&L."""
    details = []
    for symbol, quantity in account.holdings.items():
        price = market.get_share_price(symbol)
        cost = average_cost(account, symbol)
        details.append({
            "symbol": symbol,
            "quantity": quantity,
            "price": price,
            "avg_cost": cost,
            "market_value": price * quantity,
            "unrealized_pnl": (price - cost) * quantity,
        })
    return details
```

---

## 16. Xây dựng giao diện sản xuất — Vite + TypeScript Frontend

### 16.1 Tổng quan

Frontend production là ứng dụng **Single Page Application (SPA)** sử dụng:
- **Vite** — Build tool thế hệ mới, hot reload cực nhanh
- **TypeScript** — Type-safe JavaScript
- **uPlot** — Thư viện vẽ biểu đồ siêu nhẹ (<15 KB), vẽ hàng triệu điểm/giây

### 16.2 Cấu trúc component

```mermaid
graph TD
    MAIN["main.ts<br/>(Entry point + polling)"] --> MARKET["loadMarket()<br/>Hiển thị nguồn giá"]
    MAIN --> PANELS["buildPanels()<br/>Tạo 4 TraderPanel"]
    MAIN --> POLL_DATA["pollData()<br/>setInterval 6s"]
    MAIN --> POLL_LOGS["pollLogs()<br/>setInterval 2s"]

    PANELS --> P1["TraderPanel: Warren"]
    PANELS --> P2["TraderPanel: George"]
    PANELS --> P3["TraderPanel: Ray"]
    PANELS --> P4["TraderPanel: Cathie"]

    P1 --> CHART["PortfolioChart<br/>(chart.ts - uPlot)"]
    P1 --> HEAT["Heatmap<br/>(heatmap.ts)"]
    P1 --> LOG["LogView<br/>(log.ts)"]
    P1 --> TXN["TransactionsView<br/>(transactions.ts)"]

    API_TS["api.ts<br/>(HTTP client)"] -->|"fetch('/api/...')"| FASTAPI["FastAPI :8000"]
```

### 16.3 Vite Proxy — Giải quyết CORS

```typescript
// vite.config.ts — Proxy /api sang FastAPI backend
export default defineConfig({
  server: {
    port: 5173,
    proxy: {
      "/api": {
        target: "http://127.0.0.1:8000",  // Forward đến FastAPI
        changeOrigin: true,
      },
    },
  },
  build: { outDir: "dist" },
});
```

**Tại sao cần proxy?**
- Browser chặn **CORS** (Cross-Origin Resource Sharing) khi frontend `:5173` gọi API `:8000`.
- Proxy gộp chung nguồn (same-origin) → trình duyệt thấy mọi request đều đến `:5173`.
- **Không cần tắt CORS trên backend** — giải pháp bảo mật tốt hơn.

### 16.4 API Client TypeScript

```typescript
// api.ts — Type-safe HTTP client

export interface TraderDetail extends TraderInfo {
  balance: number;
  strategy: string;
  portfolio_value: number;
  pnl: number;
  holdings: Holding[];
  transactions: Transaction[];
  time_series: TimePoint[];
}

async function get<T>(path: string): Promise<T> {
  const r = await fetch(path);  // Gọi qua Vite proxy
  if (!r.ok) throw new Error(`${path} failed: ${r.status}`);
  return r.json() as Promise<T>;
}

export function getTrader(name: string): Promise<TraderDetail> {
  return get(`/api/traders/${encodeURIComponent(name)}`);
}
```

### 16.5 TraderPanel Component

Mỗi trader chiếm **1/4 màn hình** (grid layout), bao gồm:
- **Header**: Tên + Model + Lastname + Portfolio value (màu xanh/đỏ) + P&L
- **Strategy**: Văn bản chiến lược hiện tại
- **Chart**: Biểu đồ uPlot chuỗi thời gian portfolio value
- **Heatmap**: Tỷ trọng holdings (kích thước ô tỷ lệ với market value)
- **Activity Log**: Nhật ký hoạt động phân màu (polling mỗi 2s)
- **Recent Trades**: Bảng giao dịch gần nhất

### 16.6 Dark/Light Mode

```typescript
// theme.ts — Toggle dark/light theme
export function initTheme(btn: HTMLButtonElement): void {
  // Lưu preference vào localStorage
  // Toggle CSS class trên <html> element
  // Dispatch custom event 'themechange' để chart redraw
}
```

---

## 17. Data Flow: 3 tiến trình bất đồng bộ

### 17.1 Sơ đồ 3 tiến trình

Hệ thống production chạy **3 tiến trình hoàn toàn độc lập**, giao tiếp qua file SQLite:

```mermaid
sequenceDiagram
    participant TF as Trading Floor Engine<br/>(trading_floor.py)
    participant DB as accounts.db<br/>(SQLite)
    participant API as FastAPI Server<br/>(api.py :8000)
    participant FE as Vite Frontend<br/>(:5173 Browser)

    Note over TF: Tiến trình 1: Backend Scheduler
    loop Mỗi 60 phút
        TF->>TF: asyncio.gather(4 traders)
        TF->>DB: write_account() + write_log()
        Note over TF: 4 Traders giao dịch song song,<br/>gọi MCP servers, LogTracer ghi log
    end

    Note over API: Tiến trình 2: API Server
    Note over API: Lắng nghe HTTP port 8000

    Note over FE: Tiến trình 3: Frontend (Browser)
    loop Mỗi 6 giây
        FE->>API: GET /api/traders/{name}
        API->>DB: read_account()
        DB-->>API: JSON data
        API-->>FE: HTTP Response
        FE->>FE: Vẽ lại biểu đồ + cập nhật số liệu
    end

    loop Mỗi 2 giây
        FE->>API: GET /api/traders/{name}/logs
        API->>DB: read_log()
        DB-->>API: Log rows
        API-->>FE: HTTP Response
        FE->>FE: Render log entries (phân màu)
    end
```

### 17.2 Đặc điểm kiến trúc

**Decoupling hoàn toàn:**
- Trading Floor **không biết** Frontend tồn tại — nó chỉ ghi vào database.
- API Server **không biết** Trading Floor đang chạy — nó chỉ đọc database.
- Frontend **không biết** backend dùng Python hay ngôn ngữ gì — nó chỉ gọi HTTP.

**Lợi ích:**
- Có thể restart bất kỳ tiến trình nào mà **không ảnh hưởng** đến các tiến trình khác.
- Có thể thay thế frontend (React, mobile app) mà **không sửa backend**.
- Có thể scale API server (multiple instances) mà **không thay đổi logic Agent**.

---

## 18. Đánh giá tự động và nâng cao hiệu suất hệ thống

### 18.1 Cơ chế đánh giá tự động

Hệ thống tích hợp nhiều cơ chế đánh giá tự động ở nhiều tầng:

**Tầng 1 — Agent tự đánh giá (Self-Evaluation):**
- Trong mỗi chu kỳ `rebalance`, Agent đọc lịch sử giao dịch và số dư hiện tại.
- Agent so sánh performance thực tế với chiến lược ban đầu.
- Agent tự rút kinh nghiệm và gọi `change_strategy` nếu cần.

**Tầng 2 — Dashboard đánh giá so sánh:**
- Frontend hiển thị **bảng xếp hạng** (returns ranking) so sánh % lời/lỗ giữa 4 trader.
- Portfolio value time series cho phép **so sánh trực quan** hiệu suất theo thời gian.
- Hàm `markLeader()` tự động đánh dấu trader đang dẫn đầu:

```typescript
// main.ts — Đánh dấu trader dẫn đầu
function markLeader(): void {
  const values = [...states.values()]
    .map((s) => s.detail?.portfolio_value)
    .filter((v): v is number => v !== undefined);
  const best = Math.max(...values);
  const unique = values.filter((v) => v === best).length === 1;
  for (const [name, state] of states) {
    panels.get(name)!.setLeader(unique && state.detail?.portfolio_value === best);
  }
}
```

**Tầng 3 — Trace debugging (Post-execution):**
- Kiểm tra traces trên OpenAI platform để phát hiện **hallucinated execution** — Agent bịa kết quả mà không gọi tool.
- Đây là phương pháp duy nhất để đảm bảo Agent thực sự thực thi chứ không ảo giác.

### 18.2 Nâng cao hiệu suất

| Kỹ thuật | Mô tả | File |
|----------|-------|------|
| **Context Engineering** | Giới hạn tool Agent "nhìn thấy" bằng `create_static_tool_filter` | `mcp_servers.py` |
| **Luân phiên Trade/Rebalance** | Mỗi chu kỳ chỉ làm 1 việc → prompts ngắn gọn, ít token | `traders.py` |
| **Concurrent execution** | `asyncio.gather()` chạy song song 4 trader → tiết kiệm thời gian | `trading_floor.py` |
| **Isolated memory** | LibSQL database riêng → tránh data corruption | `mcp_servers.py` |
| **Market fallback** | Tự động dùng simulator khi không có API key → luôn chạy được | `market.py` |
| **Spread simulation** | Mô phỏng bid/ask spread (0.2%) để giao dịch sát thực tế hơn | `accounts.py` |

---

## 19. 10 nguyên lý Agentic AI Engineering

Đúc kết từ toàn bộ khóa học, áp dụng trực tiếp trong dự án Capstone:

| # | Nguyên lý | Áp dụng trong dự án |
|---|-----------|---------------------|
| 1 | **Start with the problem, not the solution** | Giải quyết bài toán nghiệp vụ tài chính cụ thể, không chạy theo công nghệ |
| 2 | **Have a metric to evaluate success** | Portfolio value, P&L, bảng xếp hạng returns giữa 4 trader |
| 3 | **Favor workflow over autonomy initially** | Code orchestration (Python loop) + LLM autonomy (bên trong mỗi trader) |
| 4 | **Work bottom-up, not top-down** | Xây từng phần nhỏ: Market → Accounts → Researcher → Trader → Trading Floor |
| 5 | **Start simple, then add** | Bắt đầu 1 trader → 4 trader → Gradio → Vite+FastAPI |
| 6 | **Start with large frontier models, then reduce** | Hỗ trợ đổi model (GPT-5.5 → GPT-5.4-mini) qua biến cấu hình |
| 7 | **Think context rather than memory** | Context Engineering: phân chia tools + prompts thay vì nhồi nhét |
| 8 | **Most problems are solved with prompts** | Chiến lược trader, hành vi researcher — tất cả điều khiển qua prompt |
| 9 | **Look at the traces** | LogTracer + Trace debugging trên OpenAI platform |
| 10 | **Be a scientist; no shortcut to R&D** | Mỗi thay đổi prompt → kiểm thử → đo lường → lặp lại |

---

## 20. Tổng kết sản phẩm đạt được

### 20.1 Sản phẩm hoàn chỉnh

| Thành phần | Mô tả |
|------------|-------|
| **4 Trader Agents** | Warren, George, Ray, Cathie — mỗi Agent có chiến lược, tài khoản, MCP servers riêng |
| **4 Researcher Agents** | Mỗi Researcher có bộ nhớ dài hạn cô lập (LibSQL) |
| **6 MCP Servers** | Accounts, Push, Market, Fetch, Tavily, Memory — tổng 17+ tools |
| **Scheduler Engine** | Python asyncio loop chạy 4 trader song song mỗi chu kỳ |
| **Observability** | LogTracer ghi mọi hoạt động Agent vào SQLite, phân màu log |
| **Self-Improving** | Vòng lặp phản hồi: Agent tự đánh giá và sửa chiến lược |
| **Gradio Dashboard** | Prototype UI hiển thị biểu đồ, logs, holdings |
| **FastAPI Backend** | 4 REST endpoints phơi bày dữ liệu JSON |
| **Vite + TypeScript Frontend** | Production SPA: biểu đồ uPlot, heatmap, dark/light mode, polling |
| **SQLite Database** | Lưu trữ tài khoản, giao dịch, portfolio time series, logs |

### 20.2 Kỹ thuật và công nghệ sử dụng

| Lĩnh vực | Công nghệ / Kỹ thuật |
|----------|----------------------|
| **Agent Framework** | OpenAI Agents SDK |
| **MCP Protocol** | Stdio transport, MCPServerStdio, FastMCP |
| **LLM Models** | GPT-5.5, GPT-5.4-mini, DeepSeek V4, Gemini 3.5 Flash, Grok 4.3 |
| **Python Async** | asyncio, asyncio.gather(), AsyncExitStack |
| **Database** | SQLite (accounts.db), LibSQL (memory/*.db) |
| **Backend API** | FastAPI, Uvicorn |
| **Frontend** | Vite, TypeScript, uPlot, vanilla CSS |
| **Market Data** | Massive API (live) + value noise simulator (fallback) |
| **Push Notifications** | Pushover API |
| **Web Search** | Tavily MCP Server |
| **Web Fetch** | mcp-server-fetch (headless browser) |
| **Knowledge Graph** | mcp-memory-libsql |
| **Tracing** | TracingProcessor, LogTracer (custom) |
| **Data Models** | Pydantic BaseModel (Account, Transaction) |
| **Config** | python-dotenv (.env file) |

### 20.3 Tổng kết các kỹ thuật nâng cao

| Kỹ thuật | Mục đích | Phần tài liệu |
|----------|----------|----------------|
| Lập trình bất tuần tự (`asyncio.gather`) | Chạy song song 4 trader | [Mục 6](#6-kỹ-thuật-lập-trình-bất-tuần-tự-và-bất-đồng-bộ) |
| Code Orchestration | Vòng lặp scheduler ổn định | [Mục 7](#7-điều-phối-workflow-bằng-code--code-orchestration) |
| Autonomous Tool Chaining | Agent tự gọi chuỗi tools | [Mục 8](#8-chuỗi-gọi-công-cụ-tự-trị--autonomous-tool-chaining) |
| Agent-as-Tool (`as_tool()`) | Bọc Researcher làm tool cho Trader | [Mục 9](#9-agent-as-tool-pattern) |
| Information Leakage prevention | Cô lập database bộ nhớ | [Mục 10](#10-information-leakage-và-cách-khắc-phục) |
| LibSQL Memory upgrade | Tránh race condition concurrent writes | [Mục 11](#11-nâng-cấp-bảo-mật-bộ-nhớ-dài-hạn--libsql-memory) |
| TracingProcessor + LogTracer | Đánh chặn traces, ghi log custom | [Mục 12](#12-tracingprocessor-và-logtracer) |
| Observability pipeline | Log → DB → API → Frontend → UI | [Mục 13](#13-triển-khai-khả-năng-quan-sát--observability) |
| Feedback Loop (change_strategy) | Agent tự tiến hóa chiến lược | [Mục 14](#14-vòng-lặp-phản-hồi-tự-trị--evaluation--feedback-loop) |
| FastAPI decoupled API | Phơi bày data qua HTTP JSON | [Mục 15](#15-xây-dựng-lớp-api--fastapi-backend) |
| Vite + TypeScript production SPA | Frontend chuyên nghiệp tách rời | [Mục 16](#16-xây-dựng-giao-diện-sản-xuất--vite--typescript-frontend) |
| 3-process async architecture | Backend/API/Frontend chạy độc lập | [Mục 17](#17-data-flow-3-tiến-trình-bất-đồng-bộ) |

---

## 21. Hướng dẫn khởi chạy

### 21.1 Yêu cầu

- Python 3.12+ với `uv` package manager
- Node.js (cho npx và frontend)
- API keys trong file `.env`:
  - `OPENAI_API_KEY` (bắt buộc)
  - `TAVILY_API_KEY` (bắt buộc cho web search)
  - `MASSIVE_API_KEY` (tùy chọn — không có sẽ dùng simulator)
  - `PUSHOVER_USER` + `PUSHOVER_TOKEN` (tùy chọn — push notifications)
  - `DEEPSEEK_API_KEY`, `GOOGLE_API_KEY`, `GROK_API_KEY` (tùy chọn — nếu dùng multi-model)

### 21.2 Phương án 1: Gradio Dashboard (Prototype)

```bash
# Terminal 1: Chạy dashboard Gradio
cd 6_mcp
uv run app.py

# Terminal 2: Chạy trading floor engine
cd 6_mcp
uv run -m backend.trading_floor
```

### 21.3 Phương án 2: Vite + FastAPI (Production)

```bash
# Terminal 1: Chạy FastAPI Backend
cd 6_mcp
uv run uvicorn backend.api:app --port 8000

# Terminal 2: Cài đặt và chạy Vite Frontend
cd 6_mcp/frontend
npm install        # Chỉ lần đầu
npm run dev        # Truy cập http://localhost:5173

# Terminal 3: Chạy trading floor engine
cd 6_mcp
uv run -m backend.trading_floor
```

### 21.4 Biến cấu hình (.env)

| Biến | Mặc định | Mô tả |
|------|----------|-------|
| `RUN_EVERY_N_MINUTES` | `60` | Chu kỳ chạy sàn giao dịch (phút) |
| `RUN_EVEN_WHEN_MARKET_IS_CLOSED` | `false` | Cho phép chạy khi sàn Mỹ đóng cửa |
| `USE_MANY_MODELS` | `false` | Phân bổ mô hình khác nhau cho 4 trader |

### 21.5 Reset tài khoản

```python
# Trong Python / Jupyter notebook
from backend.reset import reset_traders
reset_traders()  # Reset cả 4 trader về $10,000 + chiến lược gốc
```

---

> **Cảnh báo quan trọng:** Dự án này hoàn toàn phục vụ mục đích **giáo dục và nghiên cứu**. Tuyệt đối **KHÔNG** sử dụng để đưa ra quyết định đầu tư thực tế trên thị trường tài chính.
