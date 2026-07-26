# Day 5 - Production Rollout, Framework Selection & Agentic Engineering Principles

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

---

# 140. Day 5 - Add Observability, Evaluation and Feedback to AI Traders

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 1-3)
- Code: đã dùng (Notebook [5_lab5.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/5_lab5.ipynb#L27-L45) Cell 1; Python files: [tracers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/tracers.py), [database.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/database.py), [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide, code và transcript thống nhất hoàn toàn.

## 2. Executive Summary - Tóm tắt cốt lõi
- Tích hợp thêm hai cấu phần thiết yếu cho hệ thống AI thương mại: `Observability - khả năng quan sát` và `Evaluation and Feedback loop - vòng lặp đánh giá và phản hồi`.
- **Triển khai khả năng quan sát:**
  - Viết lớp `LogTracer` kế thừa lớp `TracingProcessor` của OpenAI Agents SDK để thu thập toàn bộ vết chạy (traces) và phân đoạn (spans).
  - Tách lọc tự động tên của 4 trader từ `trace_id` và ghi log trực tiếp vào cơ sở dữ liệu SQLite `accounts.db` thông qua hàm `write_log`.
  - Phân màu các loại log khác nhau (agent, function, generation, response, account) để hiển thị trực quan lên giao diện.
- **Triển khai vòng lặp phản hồi tự trị:**
  - Khai báo công cụ `change_strategy` trong [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py).
  - Hướng dẫn các Agent trong prompt hệ thống tự phân tích kết quả giao dịch thực tế của mình (lời/lỗ), rút kinh nghiệm và tự động cập nhật chiến lược bằng cách gọi công cụ `change_strategy`.
  - Điều này giúp khép kín vòng lặp tự tối ưu hóa: Hành động -> Đánh giá hiệu quả -> Rút bài học -> Thay đổi hướng đi đầu tư.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cách thức hoạt động của hệ thống observability tùy chỉnh bằng cách kế thừa `TracingProcessor`.
  - Nắm vững tầm quan trọng của vòng lặp phản hồi giúp Agent tự sửa đổi mã lệnh (instructions/strategy) của chính mình.
- **Practical goals - mục tiêu thực hành:**
  - Đăng ký thành công `LogTracer` vào SDK.
  - Sử dụng thành công công cụ `change_strategy` để sửa đổi chiến lược của Warren trong SQLite.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao tính năng tự tiến hóa chiến lược (self-improving strategy) lại là đỉnh cao của thiết kế Agentic AI.
  - Cách thức kết xuất vết chạy Stdio MCP Server sang cơ sở dữ liệu.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này nâng cấp mã nguồn sàn giao dịch từ bài 139 bằng cách thêm bộ thu vết `LogTracer` và công cụ tự tiến hóa chiến lược trong `accounts_server.py`.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Observability - khả năng quan sát`
  - **Meaning - nghĩa:** Khả năng đo lường và theo dõi trạng thái bên trong của một hệ thống Agent dựa trên các đầu ra và vết chạy (traces) mà nó tạo ra.
  - **Why it matters - vì sao quan trọng:** Giúp nhà phát triển phát hiện lỗi ảo giác, gỡ lỗi và tối ưu hóa luồng suy nghĩ của LLM.
- **Term - thuật ngữ:** `Feedback loop - vòng lặp phản hồi`
  - **Meaning - nghĩa:** Cơ chế trong đó kết quả đầu ra của hành động (lời/lỗ tài sản) được đưa ngược lại làm dữ liệu đầu vào để Agent tự đánh giá và điều chỉnh hành vi tiếp theo.
  - **Why it matters - vì sao quan trọng:** Là chìa khóa để Agent tự học hỏi (self-improve) mà không cần lập trình viên can thiệp sửa code thủ công.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình tự tiến hóa chiến lược của Trader:
1. **Input:** Lệnh kích hoạt chu kỳ giao dịch rebalance của Trader.
2. **Processing steps:**
   - Trader truy vấn số dư và kết quả các giao dịch trong quá khứ qua `Accounts Server`.
   - Trader nhận thấy một số mã cổ phiếu công nghệ (như AMD) đang thua lỗ nặng.
   - Trader đối chiếu với chiến lược hiện tại của mình.
   - Trader tự lập luận (thought) và soạn thảo văn bản chiến lược mới: hạn chế tỷ trọng công nghệ, tăng đầu tư VOO.
   - Trader gọi công cụ `change_strategy` để ghi đè văn bản chiến lược mới này vào database.
3. **Output:** Ghi nhận "Changed strategy" trong log và chiến lược hiển thị trên UI được cập nhật.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `TracingProcessor subclassing - kế thừa bộ xử lý vết`
  - **Purpose - mục đích:** Đánh chặn mọi hành động của Agent ở mức thấp nhất để chuyển hướng ghi nhận log.
  - **When to use - dùng khi nào:** Khi cần đồng bộ vết chạy của Agent lên cơ sở dữ liệu riêng của doanh nghiệp thay vì chỉ xem trên giao diện đám mây của OpenAI.
  - **Trade-off - đánh đổi:** Cho phép kiểm soát dữ liệu log tuyệt đối, tuy nhiên phải tự viết code parse dữ liệu span/trace tương đối phức tạp.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [tracers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/tracers.py) (ghi log) và [5_lab5.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/5_lab5.ipynb) (Cell 1).
- **Purpose - mục đích:** Phân tích lớp giám sát vết chạy `LogTracer`.
- **Key logic - logic chính:**
  - Lớp `LogTracer` ghi nhận thời gian, loại span và thông điệp thô, đẩy vào SQLite cục bộ.
- **Important lines / functions:**
  - `on_span_start(self, span)`: Hàm hook khi span bắt đầu.
  - `on_span_end(self, span)`: Hàm hook khi span kết thúc.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 38-52 (tracers.py):** Đánh chặn sự kiện bắt đầu span để ghi nhận hoạt động của Agent:
    ```python
    def on_span_start(self, span) -> None:
        # Lấy tên trader từ trace_id
        name = self.get_name(span)
        # Lấy loại span (ví dụ: tool, agent, generation)
        type = span.span_data.type if span.span_data else "span"
        if name:
            message = "Started"
            # Ghép thêm các thông tin chi tiết của span nếu có
            if span.span_data:
                if span.span_data.type:
                    message += f" {span.span_data.type}"
                if hasattr(span.span_data, "name") and span.span_data.name:
                    message += f" {span.span_data.name}"
            # Ghi trực tiếp vào bảng logs trong sqlite3
            write_log(name, type, message)
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Chiến lược của Agent bị sửa đổi lung tung hoặc mất phương hướng hoàn toàn sau vài vòng lặp rebalance.
  - **Root cause - nguyên nhân gốc rễ:** Do LLM được trao quyền tự sửa đổi quá cao mà không kèm theo các giới hạn nghiêm ngặt (guardrails) trong prompt, dẫn đến việc nó tự viết lại chiến lược trái ngược với định hướng ban đầu.
  - **Symptom - triệu chứng:** Warren Buffett vốn dĩ là nhà đầu tư giá trị kiên nhẫn lại tự chuyển chiến lược thành "Đầu cơ rủi ro cao vào Altcoins".
  - **Fix / prevention - cách sửa/phòng tránh:** Cấu hình prompt hệ thống quy định chặt chẽ các giới hạn chiến lược cốt lõi mà Agent không bao giờ được phép thay đổi, chỉ được tối ưu hóa các chi tiết nhỏ.

## 11. Knowledge Extension - Kiến thức mở rộng
- **LangSmith integration:** Với các dự án Agent lớn, thay vì SQLite cục bộ, các kỹ sư thường tích hợp các nền tảng như LangSmith hoặc Weights & Biases để trực quan hóa sơ đồ cây thực thi của Agent, theo dõi chi tiết lượng token tiêu thụ và chi phí gọi API theo thời gian thực.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. `LogTracer` kế thừa `TracingProcessor` để ghi vết Agent xuống database SQLite.
2. Công cụ `change_strategy` được định nghĩa trong `accounts_server.py`.
3. Vòng lặp phản hồi giúp Agent tự học hỏi và tối ưu hóa chính instructions của mình.
4. Log được chia màu trực quan: agent (cyan), function (green), account (red).
5. 4 Trader trên UI đại diện cho 4 huyền thoại giao dịch tài chính.

### Self-check questions - câu hỏi tự kiểm tra
1. Bộ thu vết tùy chỉnh `LogTracer` ghi đè 4 phương thức nào của SDK?
2. Hãy nêu triết lý hoạt động của vòng lặp phản hồi tự tiến hóa chiến lược?
3. Làm thế nào để phân màu các loại log hiển thị trên màn hình Gradio?
4. Trình bày cách thức `LogTracer` phân giải tên Agent từ `trace_id`?
5. Sự khác biệt giữa SQLite DB memory và tệp tin JSON memory là gì?

### Flashcards
- **Q:** Lớp nào của OpenAI Agents SDK được kế thừa để tạo custom tracer?
  **A:** `TracingProcessor`.
- **Q:** Công cụ tự tiến hóa chiến lược hoạt động thế nào?
  **A:** Agent đọc lịch sử giao dịch và lời lỗ, rút ra bài học rồi gọi tool `change_strategy` tự ghi đè chiến lược của chính mình.
- **Q:** SQLite database lưu log hoạt động tên là gì?
  **A:** `accounts.db` (bảng `logs`).

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 141. Day 5 - Ship the Trading App - FastAPI Backend and React Front End

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Slide: đã dùng (Trang 3)
- Code: đã dùng (Notebook [5_lab5.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/5_lab5.ipynb#L46-L127) Cell 2-3; Python files: [api.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/api.py); TypeScript files: [main.ts](file:///G:/AIAgent_t7_2026/agents/6_mcp/frontend/src/main.ts), [api.ts](file:///G:/AIAgent_t7_2026/agents/6_mcp/frontend/src/api.ts), [panel.ts](file:///G:/AIAgent_t7_2026/agents/6_mcp/frontend/src/panel.ts), [styles.css](file:///G:/AIAgent_t7_2026/agents/6_mcp/frontend/src/styles.css))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code khớp hoàn toàn với kịch bản chạy trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hướng dẫn chuyển đổi từ một ứng dụng demo Gradio nguyên khối sang cấu trúc ứng dụng sản xuất (Production-ready fullstack app) tách biệt hoàn toàn hai lớp Backend và Frontend.
- **Xây dựng lớp API dự phòng (Decoupled API Backend):**
  - Viết ứng dụng FastAPI trong [api.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/api.py) để phơi bày dữ liệu dưới dạng JSON qua HTTP API.
  - Các endpoint chính: `/api/traders` (danh sách 4 trader), `/api/traders/{name}` (thông tin chi tiết, số dư, holdings, danh mục, chuỗi thời gian tài sản), `/api/traders/{name}/logs` (nhật ký hoạt động thời gian thực đã được phân màu), và `/api/market` (trạng thái đóng/mở của sàn và nguồn giá).
- **Xây dựng giao diện sản xuất chuyên nghiệp (Production Frontend):**
  - Sử dụng khung phát triển Vite + TypeScript tạo ứng dụng web đơn trang (SPA) cực kỳ mượt mà nằm trong thư mục [frontend](file:///G:/AIAgent_t7_2026/agents/6_mcp/frontend).
  - Tích hợp biểu đồ chuỗi thời gian tài sản gọn nhẹ qua thư viện `uPlot` (trong `chart.ts`), heatmap biểu diễn tỷ trọng danh mục (trong `heatmap.ts`), và bảng lịch sử giao dịch (trong `transactions.ts`).
  - Sử dụng cơ chế proxy của Vite (`vite.config.ts`) chuyển hướng toàn bộ các request `/api` sang cổng backend `8000` để tránh lỗi CORS.
  - Triển khai thành công tính năng đổi giao diện tối/sáng (Dark/Light mode).

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cách thức thiết kế và phân tách kiến trúc hệ thống Agent theo mô hình Client-Server.
  - Hiểu cách thức cấu hình proxy trong Vite để giải quyết bài toán CORS trong phát triển.
  - Nắm được cách thức truyền tải log hoạt động từ database SQLite lên browser qua HTTP polling.
- **Practical goals - mục tiêu thực hành:**
  - Cài đặt thành công dependencies của node trong thư mục frontend qua `npm install`.
  - Khởi chạy FastAPI trên cổng 8000 qua `uvrun uvicorn backend.api:app --port 8000`.
  - Khởi chạy Vite frontend qua `npm run dev` và truy cập http://localhost:5173.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao Gradio chỉ thích hợp làm prototype nội bộ còn Vite + FastAPI lại phù hợp cho triển khai sản xuất.
  - Cơ chế đồng bộ hóa bất đồng bộ giữa backend lập lịch (`trading_floor.py`) và API server (`api.py`).

## 4. Previous Context - Liên hệ với bài trước
- Tích hợp lớp cơ sở dữ liệu `accounts.db` và LogTracer đã viết ở bài 139 lên một giao diện web chuyên nghiệp.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `FastAPI - khung phát triển FastAPI`
  - **Meaning - nghĩa:** Khung phát triển web (web framework) bằng Python có tốc độ xử lý rất nhanh, chuyên dùng để xây dựng các API HTTP phục vụ cho ứng dụng frontend tiêu thụ.
  - **Why it matters - vì sao quan trọng:** Giúp phơi bày các dịch vụ và dữ liệu của Agent ra ngoài môi trường mạng một cách dễ dàng và chuẩn hóa.
- **Term - thuật ngữ:** `Vite - công cụ build Vite`
  - **Meaning - nghĩa:** Công cụ xây dựng và phát triển mã nguồn frontend thế hệ mới cực nhanh dành cho các ứng dụng JavaScript/TypeScript.
  - **Why it matters - vì sao quan trọng:** Giúp tối ưu hóa tốc độ tải trang và xây dựng bundle production gọn nhẹ.
- **Term - thuật ngữ:** `CORS (Cross-Origin Resource Sharing)`
  - **Meaning - nghĩa:** Cơ chế bảo mật của trình duyệt ngăn chặn mã JavaScript trên một tên miền này thực hiện truy vấn HTTP sang một tên miền khác.
  - **Why it matters - vì sao quan trọng:** Việc cấu hình proxy trong Vite giúp gộp chung nguồn (same-origin) giả lập, giúp lập trình viên không phải tắt cấu hình bảo mật CORS trên API server trong quá trình phát triển.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình giao tiếp bất đồng bộ trên sàn giao dịch sản xuất:
1. **Tiến trình Backend Lập lịch (`trading_floor.py`):** Cứ mỗi 60 phút (hoặc chu kỳ cấu hình) lại thức dậy, chạy song song 4 Agent, gọi các MCP Server để giao dịch, sau đó tự ghi nhận dữ liệu tài sản mới và nhật ký vào file SQLite `accounts.db`. Tiến trình này hoàn toàn không biết gì về frontend.
2. **Tiến trình API Server (`api.py`):** Lắng nghe yêu cầu HTTP tại port `8000`. Khi nhận request, nó thực hiện đọc dữ liệu mới nhất từ file SQLite `accounts.db` và trả về JSON.
3. **Tiến trình Frontend Web (`main.ts`):** Chạy trên trình duyệt của người dùng. Cứ mỗi 6 giây nó lại gọi API lấy dữ liệu tài sản mới để vẽ lại biểu đồ, và cứ mỗi 2 giây lại gọi API lấy log vết chạy mới để hiển thị lên bảng nhật ký.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `FastAPI route mapping - ánh xạ tuyến đường API`
  - **Purpose - mục đích:** Cung cấp cổng giao tiếp JSON chuẩn cho frontend.
  - **When to use - dùng khi nào:** Mọi ứng dụng Agent có giao diện người dùng chuyên nghiệp bên ngoài Python.
  - **Trade-off - đánh đổi:** Giúp hệ thống dễ mở rộng, bảo mật và di chuyển hạ tầng, tuy nhiên đòi hỏi lập trình viên phải quản lý thêm một cổng dịch vụ web hoạt động liên tục.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [api.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/api.py), [api.ts](file:///G:/AIAgent_t7_2026/agents/6_mcp/frontend/src/api.ts), [main.ts](file:///G:/AIAgent_t7_2026/agents/6_mcp/frontend/src/main.ts) và [5_lab5.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/5_lab5.ipynb) (Cell 2-3).
- **Purpose - mục đích:** Vận hành API Backend FastAPI và gọi từ Frontend TypeScript.
- **Key logic - logic chính:**
  - Khởi tạo FastAPI `app = FastAPI()`.
  - Cung cấp route `/api/traders/{name}` để lấy chi tiết số dư, holdings và chuỗi thời gian.
  - File `api.ts` dùng hàm `fetch()` để gọi API.
- **Important lines / functions:**
  - `uvicorn backend.api:app --port 8000`: Lệnh khởi chạy uvicorn.
  - `npm run dev`: Lệnh khởi chạy Vite.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 85-103 (api.py):** Route chi tiết thông tin Trader:
    ```python
    @app.get("/api/traders/{name}")
    def get_trader(name: str) -> dict:
        """Trả về toàn bộ trạng thái của một trader: giá trị danh mục, lời/lỗ, holdings, lịch sử."""
        trader = require_trader(name) # Kiểm tra xem trader có tồn tại trong danh sách
        account = Account.get(name)   # Đọc tài khoản từ SQLite
        holdings = holdings_detail(account) # Tính toán giá trị hiện tại của holdings
        # Tổng tài sản = Tiền mặt + Giá trị thị trường của toàn bộ cổ phiếu sở hữu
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
            # Format chuỗi thời gian để frontend vẽ biểu đồ uPlot
            "time_series": [{"datetime": ts, "value": value} for ts, value in account.portfolio_value_time_series],
        }
    ```
  - **Dòng 108-114 (main.ts):** Vòng lặp chính khởi chạy và thiết lập polling dữ liệu:
    ```typescript
    async function main(): Promise<void> {
      await loadMarket();  // Đọc thông tin sàn mở/đóng và nguồn giá
      await buildPanels(); // Dựng DOM HTML cho 4 góc màn hình của 4 trader
      await pollData();    // Gọi API lấy dữ liệu tài sản lần đầu
      await pollLogs();    // Gọi API lấy nhật ký hoạt động lần đầu
      
      // Lập lịch định kỳ gọi API cập nhật thông tin
      setInterval(pollData, DATA_POLL_MS); // Polling dữ liệu mỗi 6 giây (6000ms)
      setInterval(pollLogs, LOG_POLL_MS);   // Polling nhật ký mỗi 2 giây (2000ms)
    }
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Trình duyệt báo lỗi CORS và không hiển thị dữ liệu của 4 trader lên giao diện Vite.
  - **Root cause - nguyên nhân gốc rễ:** Do truy cập trực tiếp frontend ở địa chỉ khác cổng của backend mà không thông qua Vite proxy, khiến trình duyệt chặn cuộc gọi.
  - **Symptom - triệu chứng:** Console của trình duyệt báo lỗi đỏ lòm `Access-Control-Allow-Origin`.
  - **Fix / prevention - cách sửa/phòng tránh:** Hãy chắc chắn truy cập website thông qua địa chỉ của Vite dev server `http://localhost:5173` thay vì cổng của FastAPI `http://localhost:8000`, và đảm bảo file `vite.config.ts` đã cấu hình proxy chính xác.

## 11. Knowledge Extension - Kiến thức mở rộng
- **uPlot charting library:** Dự án sử dụng `uPlot` thay vì Chart.js hay Recharts. uPlot là một thư viện vẽ biểu đồ cực kỳ nhỏ gọn (<15 KB) và có hiệu năng vẽ siêu nhanh (vẽ được hàng triệu điểm dữ liệu trên giây), giúp giao diện web cập nhật cực kỳ mượt mà trên các thiết bị cấu hình yếu.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. FastAPI đóng vai trò API wrapper cung cấp dữ liệu JSON.
2. Vite + TypeScript xây dựng frontend SPA hoạt động trên cổng 5173.
3. API và frontend chỉ giao tiếp thông qua giao thức HTTP.
4. Vite proxy chuyển hướng cuộc gọi `/api` sang port 8000 để tránh lỗi CORS.
5. Biểu đồ tài sản được vẽ bằng thư viện siêu nhẹ uPlot.

### Self-check questions - câu hỏi tự kiểm tra
1. Hãy nêu tên và chức năng của 4 endpoint chính trong `api.py`?
2. Polling interval của dữ liệu tài sản và log hoạt động được thiết lập bao nhiêu giây?
3. Làm thế nào để chạy thử nghiệm API FastAPI độc lập trên trình duyệt?
4. Vite proxy hoạt động thế nào trong quá trình phát triển (development)?
5. Tại sao nói giao diện Vite + FastAPI giúp nâng cấp tính mở rộng (scalability) của dự án?

### Flashcards
- **Q:** Lệnh khởi chạy API Backend FastAPI là gì?
  **A:** `uv run uvicorn backend.api:app --port 8000`.
- **Q:** Thư viện nào được frontend dùng để vẽ biểu đồ tài sản?
  **A:** uPlot.
- **Q:** Vite server chạy trên cổng mặc định nào?
  **A:** Cổng 5173 (`http://localhost:5173`).

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 142. Day 5 - Inspecting Traces and Your Capstone Trading Floor Challenge

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 12)
- Code: đã dùng (Bảng log SQLite và trace ghi nhận của các Agent)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide và transcript khớp nhau.

## 2. Executive Summary - Tóm tắt cốt lõi
- Phân tích sâu kết quả chạy thực tế của các Trader Agent thông qua OpenAI traces để đánh giá tính tự trị:
  - Agent `George` (DeepSeek V3/V4) đã thực hiện tổng cộng **58 lượt gọi công cụ (tool calls)** trong một chu kỳ chạy đơn lẻ.
  - George đã chủ động gọi công cụ `Researcher` **2 lần** một cách hoàn toàn tự động.
  - Đây là minh chứng rõ nét cho thấy việc điều phối bằng LLM (LLM orchestration) mang lại những hành động khám phá tri thức vượt ngoài các luồng tuần tự thông thường mà con người lập trình cứng.
- Ra mắt thử thách tốt nghiệp (Capstone Challenge) yêu cầu học viên tự phát triển dự án theo hai hướng lựa chọn:
  - Hướng 1: Tiếp tục nâng cấp sàn giao dịch hiện tại bằng cách tích hợp thêm các MCP Server mới (như Playwright để duyệt web nâng cao, Qdrant để quản lý bộ nhớ vector RAG), hoặc lập trình thêm các nghiệp vụ tài chính như bán khống (short selling).
  - Hướng 2: Bê nguyên kiến trúc 2 tầng (Trader-Researcher) và mô hình phối hợp MCP này áp dụng vào một ngành dọc nghiệp vụ hoàn toàn khác mà học viên hiểu rõ, xây dựng hệ thống đo lường hiệu quả thực tế để tự cải tiến Agent.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nhận biết được hành vi tự trị phức tạp của Agent qua số lượng tool calls trong trace thực tế.
  - Hiểu cách thức áp dụng kiến trúc đa Agent cộng tác vào các ngành dọc nghiệp vụ khác ngoài tài chính.
- **Practical goals - mục tiêu thực hành:**
  - Đọc hiểu sâu cây trace thực thi của Agent trên OpenAI platform hoặc các framework logging.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao George lại gọi Researcher 2 lần thay vì 1 lần.
  - Cách thức đo lường hiệu quả nghiệp vụ thực tế khi chuyển sang ngành dọc khác.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này đánh giá trực quan kết quả chạy sàn giao dịch ở bài 141 thông qua hệ thống trace, đồng thời đóng gói nhiệm vụ thực hành cuối khóa.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Autonomous tool chaining - chuỗi gọi công cụ tự trị`
  - **Meaning - nghĩa:** Khả năng LLM tự lập luận để quyết định gọi liên tục nhiều công cụ khác nhau (hoặc gọi lặp lại một công cụ với tham số khác) để giải quyết tác vụ mà không cần sự can thiệp của con người.
  - **Why it matters - vì sao quan trọng:** Thể hiện sức mạnh tự trị thực sự của Agent so với các hàm lập trình truyền thống.
- **Term - thuật ngữ:** `Short selling - bán khống`
  - **Meaning - nghĩa:** Nghiệp vụ tài chính trong đó người giao dịch mượn tài sản để bán trước với hy vọng giá sẽ giảm để mua lại trả sau kiếm lời.
  - **Why it matters - vì sao quan trọng:** Là một công cụ tài chính nâng cao giúp Agent thực thi các chiến lược phòng vệ giá (hedging) phức tạp hơn.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline đặc thù trong bài này` ngoài việc phân tích vết chạy trace.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Post-execution trace debugging - gỡ lỗi vết chạy sau thực thi`
  - **Purpose - mục đích:** Kiểm tra xem Agent có thực sự gọi công cụ hay chỉ "bịa" ra kết quả (hallucinated execution).
  - **When to use - dùng khi nào:** Luôn thực hiện trong suốt quá trình R&D phát triển Agent.
  - **Trade-off - đánh đổi:** Giúp đảm bảo tính trung thực tuyệt đối của luồng chạy, tuy nhiên việc đọc các tệp log trace khổng lồ tốn khá nhiều thời gian và công sức của kỹ sư.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này` (chủ yếu hướng dẫn đọc trace trên web UI).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Nâng cấp sàn giao dịch chứng khoán (Capstone Project)
  - **Pros - ưu điểm:** Có sẵn khung sườn code, chỉ cần lắp ghép thêm MCP server hoặc prompt mới, dễ dàng kiểm chứng hiệu quả qua bảng đồ thị Gradio/Vite.
  - **Cons - nhược điểm:** Bị giới hạn trong nghiệp vụ tài chính chứng khoán.
  - **When to choose - khi nào chọn:** Phù hợp cho học viên muốn nhanh chóng luyện tập kỹ năng tích hợp MCP và tối ưu hóa Agent sẵn có.
- **Option:** Xây dựng hệ thống Agent mới cho ngành dọc nghiệp vụ của riêng mình
  - **Pros - ưu điểm:** Giải quyết trực tiếp bài toán thực tế của bản thân hoặc doanh nghiệp, mang lại giá trị thương mại thực tế cao.
  - **Cons - nhược điểm:** Phải tự thiết kế lại từ đầu các mô hình dữ liệu, APIs và prompt hệ thống phù hợp.
  - **When to choose - khi nào chọn:** Lựa chọn tốt nhất cho các kỹ sư muốn đưa Agent vào ứng dụng sản xuất thực tế tại doanh nghiệp của mình.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Tin tưởng tuyệt đối rằng Agent đang hoạt động tốt chỉ vì nó đưa ra câu trả lời nghe rất thuyết phục trên UI.
  - **Root cause - nguyên nhân gốc rễ:** Không chịu kiểm tra vết chạy (traces) thực tế của mô hình.
  - **Symptom - triệu chứng:** Agent không hề gọi công cụ tìm kiếm web hay đọc dữ liệu tài khoản, mà tự ảo giác ra giá cổ phiếu và số dư để trả lời.
  - **Fix / prevention - cách sửa/phòng tránh:** Luôn duy trì kỷ luật kiểm tra vết chạy (traces) thường xuyên trong quá trình phát triển để đảm bảo mô hình thực sự gọi công cụ.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Autonomous Agents in Vertical Domains:** Sự kết hợp giữa các Agent tự trị với các MCP server chuyên biệt đang mở ra làn sóng số hóa mạnh mẽ ở các ngành dọc như: Tự động hóa thủ tục hành chính, trợ lý phân tích hồ sơ bệnh án y khoa, hay hệ thống rà soát điều khoản pháp lý tự động.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. George thực hiện 58 tool calls và gọi Researcher 2 lần hoàn toàn tự trị.
2. Việc gọi công cụ lặp lại là đặc trưng của mô hình điều phối bằng LLM.
3. Thử thách cuối khóa yêu cầu mở rộng MCP server hoặc áp dụng kiến trúc sang ngành dọc khác.
4. Kiểm tra trace là cách duy nhất để phát hiện hiện tượng ảo giác gọi công cụ.
5. Học viên được khuyến khích chia sẻ thành quả dự án tốt nghiệp lên LinkedIn.

### Self-check questions - câu hỏi tự kiểm tra
1. Tại sao George lại gọi Researcher 2 lần trong trace chạy thực tế?
2. Kể tên một vài MCP server nâng cao có thể tích hợp thêm vào sàn giao dịch?
3. Trình bày cách thức phát hiện Agent tự bịa ra câu trả lời mà không gọi công cụ?
4. Hãy nêu ý tưởng áp dụng kiến trúc 2 tầng (Trader-Researcher) vào mảng y tế hoặc giáo dục?
5. Tag tên giảng viên Ed Donner trên mạng xã hội nào khi hoàn thành khóa học?

### Flashcards
- **Q:** George đã gọi tổng cộng bao nhiêu tool call trong trace chạy thực tế của Ed?
  **A:** 58 tool calls.
- **Q:** Việc kiểm tra trace thường xuyên giúp ngăn ngừa lỗi gì?
  **A:** Lỗi ảo giác thực thi (hallucinated execution - Agent bịa câu trả lời không gọi tool).
- **Q:** Ý tưởng mở rộng nghiệp vụ tài chính cho Agent là gì?
  **A:** Tích hợp tính năng bán khống (short selling).

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 143. Day 5 - Choosing an Agent Framework and 10 Things That Really Matter

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 4-5)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide và transcript thống nhất hoàn toàn về 10 nguyên lý cốt lõi.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giải quyết câu hỏi lớn của khóa học: **Nên chọn khung phát triển (Agent Framework) nào cho dự án?**
  - Câu trả lời của tác giả: **Việc lựa chọn framework không thực sự quá quan trọng.** Hầu hết các framework hiện tại đều có khả năng thực hiện các tác vụ tương đương nhau. Hãy chọn framework phù hợp với phong cách lập trình cá nhân và kỹ năng của đội ngũ phát triển.
  - Phân loại nhanh: Chọn `CrewAI` nếu thích kiểu "batteries-included" (mọi thứ đóng gói sẵn qua cấu hình YAML). Chọn `OpenAI Agents SDK`, `Google ADK`, hoặc `LangChain Create Agent` nếu ưa chuộng sự tối giản, gọn nhẹ và linh hoạt cao.
  - Lựa chọn cá nhân của tác giả: `OpenAI Agents SDK` kết hợp với hệ sinh thái `MCP`.
- **Đúc kết 10 nguyên lý vàng trong kỹ nghệ Agentic AI (10 Principles of Agentic AI Engineering):**
  1. *Start with the problem, not the solution:* Tập trung giải quyết bài toán nghiệp vụ thực tế, tránh chạy theo trào lưu công nghệ AI Agent vô ích.
  2. *Have a metric to evaluate success:* Luôn xây dựng các chỉ số đo lường hiệu quả thực tế (chỉ số kinh doanh/vận hành) của Agent.
  3. *Favor workflow over autonomy initially:* Khi bắt đầu, luôn ưu tiên xây dựng luồng kiểm soát bằng code cứng (workflow) trước. Khi hệ thống đã resilient (bền bỉ), mới thử nghiệm tăng thêm tính tự trị (autonomy) cho LLM. Trong thực tế, hầu hết các hệ thống Agent chạy sản xuất thương mại đều là dạng workflow.
  4. *Work bottom-up, not top-down:* Giải quyết bài toán nhỏ nhất trước rồi mới ghép nối lên hệ thống lớn, thay vì ngồi vẽ các sơ đồ kiến trúc hộp và đường nối phức tạp ngay từ đầu.
  5. *Start simple, then add:* Bắt đầu bằng 1 lượt gọi LLM duy nhất. Chỉ chia nhỏ thành nhiều Agent khi dữ liệu thực nghiệm chứng minh điều đó mang lại hiệu năng tốt hơn.
  6. *Start with large frontier models, then reduce:* Luôn bắt đầu phát triển với các mô hình lớn nhất (như GPT-5, Claude Fable 5) để viết prompt ổn định, sau đó mới tìm cách hạ cấp sang mô hình nhỏ hơn để tối ưu hóa chi phí.
  7. *Think context rather than memory:* Tư duy rộng về tất cả các nguồn tài nguyên đầu vào cung cấp cho LLM (Context Engineering) thay vì chỉ chăm chăm nghĩ về bộ nhớ (Memory).
  8. *Most problems are solved with prompts:* Phần lớn các hành vi bất thường hoặc lỗi của Agent đều có thể xử lý triệt để bằng cách tinh chỉnh, lặp lại Prompt hệ thống.
  9. *Look at the traces:* Luôn duy trì kỷ luật kiểm tra traces để hiểu rõ bản chất hoạt động của Agent phía sau hậu trường.
  10. *Be a scientist; no shortcut to R&D:* Phát triển Agent là một quá trình thực nghiệm khoa học. Không có đường tắt nào ngoài việc xắn tay áo lên thử nghiệm, đo lường và lặp lại.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm vững cách thức lựa chọn framework dựa trên nhu cầu thực tế và kỹ năng đội ngũ.
  - Hiểu sâu sắc 10 nguyên lý cốt lõi của kỹ nghệ Agentic AI.
  - Phân biệt rõ tại sao workflow được ưu tiên hơn autonomy trong môi trường sản xuất thương mại.
- **Practical goals - mục tiêu thực hành:**
  - Áp dụng 10 nguyên lý này vào quy trình R&D thiết kế hệ thống Agent thực tế.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao việc tinh chỉnh prompts thường mang lại hiệu quả cao hơn việc đổi sang dùng framework khác.
  - Tại sao nên bắt đầu phát triển bằng mô hình lớn trước rồi mới tối ưu hóa bằng mô hình nhỏ.

## 4. Previous Context - Liên hệ với bài trước
- Đây là bài học đúc kết kinh nghiệm sau 6 tuần thực hành liên tục qua nhiều framework khác nhau (OpenAI SDK, CrewAI, LangGraph, ADK, Mastra, Agno, MCP).

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Batteries-included framework - khung phát triển đóng gói sẵn`
  - **Meaning - nghĩa:** Các framework cung cấp sẵn đầy đủ hạ tầng từ quản lý luồng, cấu hình YAML, phân vai trò đến ghi log tích hợp (ví dụ: CrewAI).
  - **Why it matters - vì sao quan trọng:** Giúp nhà phát triển xây dựng Agent cực nhanh không cần viết code nền tảng nhiều, nhưng giảm đi tính linh hoạt tinh chỉnh sâu.
- **Term - thuật ngữ:** `Minimalist framework - khung phát triển tối giản`
  - **Meaning - nghĩa:** Các framework chỉ cung cấp các lớp bọc mỏng xung quanh API gọi mô hình và định nghĩa công cụ (ví dụ: OpenAI Agents SDK).
  - **Why it matters - vì sao quan trọng:** Cung cấp tính linh hoạt tối đa để lập trình viên tự xây dựng kiến trúc điều phối riêng của mình.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline đặc thù trong bài này` do đây là bài tổng kết nguyên lý lý thuyết.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Bottom-up agent development - phát triển đại lý từ dưới lên`
  - **Purpose - mục đích:** Xây dựng hệ thống Agent ổn định bằng cách giải quyết từng phần nhỏ.
  - **When to use - dùng khi nào:** Bắt đầu bất kỳ dự án Agentic AI nào.
  - **Trade-off - đánh đổi:** Tránh được sự phức tạp hỗn loạn của các sơ đồ kiến trúc lớn ngay từ đầu, giúp gỡ lỗi cực nhanh, tuy nhiên đòi hỏi sự kiên nhẫn để ghép nối các module nhỏ lên cao dần.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này` (bài lý thuyết thuần túy).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Chọn Framework "Batteries-included" (như CrewAI)
  - **Pros - ưu điểm:** Xây dựng Agent cực nhanh, cú pháp cấu hình rõ ràng, tích hợp sẵn nhiều công cụ và cơ chế quản lý trạng thái.
  - **Cons - nhược điểm:** Khó can thiệp sâu vào luồng điều phối bên trong, bị giới hạn bởi các mẫu (templates) thiết kế sẵn của framework.
  - **When to choose - khi nào chọn:** Khi cần xây dựng nhanh các đội ngũ Agent cộng tác tiêu chuẩn theo các mô hình quản lý quen thuộc.
- **Option:** Chọn Framework "Minimalist" (như OpenAI Agents SDK, Google ADK)
  - **Pros - ưu điểm:** Kiểm soát tuyệt đối mọi lượt gọi API và cấu trúc ngữ cảnh truyền vào LLM, dễ dàng hoán đổi và tích hợp MCP server tùy biến.
  - **Cons - nhược điểm:** Phải tự viết thêm nhiều code bổ trợ (plumbing code) để quản lý lịch sử chat và trạng thái cuộc gọi.
  - **When to choose - khi nào chọn:** Các dự án Agent đòi hỏi tính tùy biến cao, tích hợp sâu vào hệ thống hạ tầng sẵn có của doanh nghiệp.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Hệ thống Agent chạy cực kỳ bất ổn định và tốn chi phí khổng lồ ngay từ những ngày đầu phát triển.
  - **Root cause - nguyên nhân gốc rễ:** Do bắt đầu dự án bằng cách thiết kế ngay một hệ thống đa Agent phức tạp sử dụng các mô hình nhỏ (như GPT-3.5 hoặc các mô hình mã nguồn mở nhỏ) chạy tự trị (autonomy) hoàn toàn.
  - **Symptom - triệu chứng:** Agent liên tục hiểu sai prompt, gọi sai công cụ, rơi vào vòng lặp vô hạn và tiêu tốn hết hạn mức API key.
  - **Fix / prevention - cách sửa/phòng tránh:** Đảo ngược chiến lược: Bắt đầu đơn giản bằng 1 Agent dùng mô hình lớn nhất (frontier model) chạy theo luồng workflow lập trình cứng. Sau khi ổn định mới chia nhỏ Agent và hạ cấp mô hình.

## 11. Knowledge Extension - Kiến thức mở rộng
- **R&D Discipline in AI:** Triết lý "Be a scientist" nhấn mạnh rằng phát triển AI Agent giống như nghiên cứu hóa học hơn là lập trình phần mềm truyền thống. Mọi thay đổi nhỏ trong prompt hay thứ tự công cụ đều cần được kiểm thử thông qua các tập dữ liệu đánh giá (evaluation datasets) để chứng minh hiệu quả một cách định lượng, tránh việc phán đoán chủ quan bằng cảm giác.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Việc lựa chọn framework không phải là yếu tố quyết định sự thành bại của dự án Agent.
2. Luôn bắt đầu bằng workflow (điều phối bằng code) trước khi thử nghiệm autonomy (tự trị).
3. Phát triển từ dưới lên (bottom-up): bắt đầu bằng 1 cuộc gọi LLM đơn giản.
4. Phát triển bằng mô hình lớn trước rồi mới tối ưu hóa hạ cấp mô hình để tiết kiệm tiền.
5. Kiểm tra traces và iterate tinh chỉnh Prompts giải quyết được phần lớn các lỗi thực thi.

### Self-check questions - câu hỏi tự kiểm tra
1. Hãy liệt kê 10 nguyên lý cốt lõi của kỹ nghệ Agentic AI?
2. Tại sao workflow thường được ưu tiên hơn autonomy khi đưa Agent lên môi trường production?
3. Trình bày chiến lược tối ưu hóa chi phí mô hình khi phát triển Agent?
4. Khái niệm "context over memory" khuyên nhà phát triển điều gì?
5. Sự khác biệt giữa phát triển Agent từ trên xuống (top-down) và từ dưới lên (bottom-up) là gì?

### Flashcards
- **Q:** Ed khuyên chọn Agent Framework như thế nào?
  **A:** Chọn framework phù hợp với phong cách của bạn và kỹ năng đội ngũ, vì bản chất chúng đều tương tự nhau và sự lựa chọn này không quá quan trọng.
- **Q:** Nguyên lý thứ 3 của Agentic AI Engineering khuyên gì về luồng điều phối?
  **A:** Ưu tiên sử dụng workflow điều phối bằng code cứng ban đầu thay vì giao quyền tự trị hoàn toàn cho LLM.
- **Q:** Tại sao nên dùng mô hình lớn (frontier model) khi bắt đầu viết prompt?
  **A:** Vì mô hình lớn hiểu chỉ thị rất tốt, giúp lập trình viên xác định được prompt đã chuẩn chưa trước khi tối ưu hóa chi phí bằng mô hình nhỏ.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 144. Day 5 - Course Wrap-Up - Your Agentic AI Engineering Journey

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 1-2, 13-15)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide và transcript thống nhất hoàn toàn.

## 2. Executive Summary - Tóm tắt cốt lõi
- Tổng kết hành trình học tập kéo dài 6 tuần của học viên để đạt được danh hiệu `Agentic AI Engineer - Kỹ sư AI tự trị`:
  - **Tuần 1 - Nền tảng (Foundations):** Làm quen với việc gọi LLM trực tiếp và xây dựng Agent đầu tiên - Digital Twin (career agent).
  - **Tuần 2 - OpenAI Agents SDK:** Thực hành bọc công cụ nâng cao, SDR Agent, phát triển Deep Research App và triển khai nhanh lên Gradio.
  - **Tuần 3 - CrewAI:** Thấu hiểu khái niệm Crew, phát triển Stock Picker Agent và đội ngũ kỹ sư phần mềm (Developer/Engineering Team) cộng tác qua cấu hình YAML.
  - **Tuần 4 - LangGraph:** Khảo sát các cấp độ trừu tượng của LangChain, xây dựng Sidekick Agent bằng LangGraph giúp kiểm soát luồng trạng thái phức tạp.
  - **Tuần 5 - Khung phát triển Agent (Agent Frameworks):** Thực hiện chuyến tham quan nhanh qua hàng loạt framework nổi tiếng (ADK, Mastra, Agno) để nhận thấy sự tương đồng bản chất và thực hành viết Agent Loop.
  - **Tuần 6 - Model Context Protocol (MCP):** Nghiên cứu sâu kiến trúc Host-Client-Server, hai cơ chế truyền tải (transports), tích hợp đa nguồn ngữ cảnh và hoàn thành sàn giao dịch cổ phiếu tự trị.
- Kêu gọi học viên thực hiện đánh giá khóa học trên nền tảng Udemy để giúp thuật toán đề xuất khóa học đến nhiều người hơn, kết nối và chia sẻ chứng chỉ tốt nghiệp trên mạng xã hội LinkedIn.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Ôn tập và củng cố toàn bộ lộ trình kiến thức đã đi qua trong 6 tuần.
  - Tự hào và ghi nhận danh hiệu kỹ sư Agentic AI chuyên nghiệp.
- **Practical goals - mục tiêu thực hành:**
  - Kết nối mạng lưới chuyên môn trên LinkedIn và hoàn thành khảo sát chất lượng khóa học.

## 4. Previous Context - Liên hệ với bài trước
- Đây là bài học kết luận khép lại toàn bộ chương trình học tập của mảng Agentic Track.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Agentic AI Engineer - Kỹ sư AI tự trị`
  - **Meaning - nghĩa:** Kỹ sư phần mềm chuyên nghiệp có năng lực thiết kế, vận hành, kiểm thử và tối ưu hóa các hệ thống trí tuệ nhân tạo có khả năng tự trị đưa ra hành động thông qua công cụ.
  - **Why it matters - vì sao quan trọng:** Là vị trí nhân sự công nghệ đang được săn đón hàng đầu trong kỷ nguyên số hóa AI hiện nay.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline đặc thù trong bài này` ngoài việc tổng kết lộ trình học tập.

## 7. Techniques - Kỹ thuật sử dụng
`Không áp dụng kỹ thuật lập trình đặc thù`.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này` (bài wrap-up).

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
`Không có lỗi thường gặp`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Lộ trình tiếp theo dành cho một kỹ sư Agentic AI chuyên nghiệp là tiếp tục tiến sâu vào mảng **Production Track** để học cách đóng gói Docker container, triển khai Agent lên dịch vụ đám mây (AWS, GCP, Azure), thiết lập các API Gateway bảo mật và xây dựng hạ tầng giám sát tải lượng token lớn trong thực tế.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Khóa học kéo dài 6 tuần bao quát từ LLM thô, SDK, CrewAI, LangGraph đến MCP.
2. Tuần 6 kết thúc với sàn giao dịch tự trị sử dụng Vite và FastAPI.
3. Học viên đã chính thức tốt nghiệp và nắm vững kiến trúc MCP.
4. Đánh giá chất lượng trên Udemy đóng vai trò quan trọng đối với sự phát triển của khóa học.
5. Ed Donner luôn hoan nghênh việc kết nối và hỗ trợ học viên trên LinkedIn.

### Self-check questions - câu hỏi tự kiểm tra
1. Hãy điểm lại các cột mốc dự án chính đã hoàn thành từ Tuần 1 đến Tuần 6?
2. Tuần 4 tập trung vào framework nào và dự án tốt nghiệp của tuần đó là gì?
3. MCP Host, Client và Server tương tác với nhau thế nào trong kiến trúc tổng quát?
4. Những bước tiếp theo cần thực hiện sau khi hoàn thành Agentic Track là gì?
5. Địa chỉ trang web curriculum cá nhân của giảng viên Ed Donner là gì?

### Flashcards
- **Q:** Dự án capstone của Tuần 2 là gì?
  **A:** SDR (Sales Development Representative) Agent và Deep Research App chạy trên Gradio.
- **Q:** Dự án tốt nghiệp của Tuần 4 sử dụng framework nào?
  **A:** LangGraph (dự án Sidekick Agent).
- **Q:** Địa chỉ LinkedIn của Ed Donner để kết nối là gì?
  **A:** `https://www.linkedin.com/in/eddonner/`.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.
