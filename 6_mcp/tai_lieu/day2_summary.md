# Day 2 - Building and Running Your Own MCP Servers

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

---

# 127. Day 2 - MCP Recap - Core Concepts Before Building Your Own MCP Server

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 1-11)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: đã dùng (tham khảo [day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day1_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Slide và transcript hoàn toàn đồng bộ, ôn tập lại toàn bộ kiến thức của ngày 1.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học tiến hành ôn tập và củng cố toàn bộ các khái niệm cốt lõi của MCP trước khi học viên tự bắt tay vào lập trình một MCP Server.
- Nhắc lại ba thành phần vật lý trong hệ sinh thái: `MCP Host - ứng dụng chứa agent`, `MCP Client - mã kết nối trong host` và `MCP Server - chương trình cung cấp công cụ`.
- Một MCP Server có hai phương thức/API hoạt động chính: `list_tools` (trả về lược đồ JSON mô tả công cụ) và `call_tool` (thực thi logic của công cụ).
- Hai cơ chế vận chuyển chính của MCP gồm `STDIO - nhập xuất chuẩn` (dành cho Local Server chạy cục bộ) và `Streamable HTTP - HTTP có thể luồng` (dành cho Remote Server chạy qua internet).
- MCP Server chạy cục bộ (Local Server) được kích hoạt bởi Client thông qua việc spawn một tiến trình con (Python thông qua `uvx` hoặc Node/JavaScript thông qua `npx`).
- Local Server tuy chạy cục bộ trên máy tính của người dùng nhưng hoàn toàn có thể đóng vai trò làm proxy để gọi API ra ngoài internet lấy thông tin.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Ôn tập và củng cố định nghĩa Agent = LLM + Harness.
  - Khắc sâu hoạt động của cơ chế Stdio: Client spawn tiến trình con (subprocess) và tương tác qua stdin/stdout.
  - Phân biệt rõ sự khác nhau về cú pháp tham số giữa Stdio local server và HTTP remote server.
- **Practical goals - mục tiêu thực hành:**
  - Nhận diện nhanh các tham số cấu hình của MCP Server (như command, args, url) để tích hợp vào Agent.
- **What learner should be able to explain - người học cần giải thích được:**
  - Giải thích cơ chế Stdio hoạt động như thế nào trong MCP.
  - Giải thích tại sao local server vẫn truy cập được internet bình thường.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này liên kết trực tiếp với các nội dung lý thuyết và lab thực hành của [day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day1_summary.md), hệ thống hóa lại toàn bộ bài 120-126 trước khi bước sang phần lập trình thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `STDIO Transport - cơ chế vận chuyển qua dòng nhập xuất chuẩn`
  - **Meaning - nghĩa:** Cơ chế kết nối liên tiến trình (IPC) bằng cách sử dụng stdin để gửi lệnh và stdout để đọc kết quả từ tiến trình con.
  - **Why it matters - vì sao quan trọng:** Đây là nền tảng giúp tích hợp nhanh các công cụ chạy local trên máy tính một cách bảo mật không qua internet.
- **Term - thuật ngữ:** `Streamable HTTP Transport - cơ chế vận chuyển qua HTTP có thể luồng`
  - **Meaning - nghĩa:** Cơ chế kết nối Client-Server qua giao thức mạng HTTP, hỗ trợ truyền nhận dữ liệu luồng hai chiều.
  - **Why it matters - vì sao quan trọng:** Bắt buộc phải sử dụng khi kết nối tới các Remote Server nằm trên đám mây của bên thứ ba.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn` do bài này là bài ôn tập (recap) lý thuyết chung.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Local subprocess execution - thực thi tiến trình con cục bộ`
  - **Purpose - mục đích:** Chạy mã nguồn công cụ trong môi trường độc lập.
  - **When to use - dùng khi nào:** Sử dụng khi Client khởi tạo kết nối Stdio tới Server cục bộ.
  - **Trade-off - đánh đổi:** An toàn, không lo port bị xung đột mạng, tuy nhiên phụ thuộc hoàn toàn vào hệ điều hành quản lý vòng đời của tiến trình con.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Chọn cơ chế truyền dẫn STDIO
  - **Pros - ưu điểm:** Không cần mở cổng mạng, giao tiếp nội bộ cực nhanh, bảo mật tối đa.
  - **Cons - nhược điểm:** Bắt buộc Server phải chạy trên cùng máy vật lý với Client.
  - **When to choose - khi nào chọn:** Lựa chọn tối ưu cho việc phát triển Local Agent.
- **Option:** Chọn cơ chế truyền dẫn Streamable HTTP
  - **Pros - ưu điểm:** Hỗ trợ kết nối xuyên môi trường mạng, tích hợp dịch vụ cloud.
  - **Cons - nhược điểm:** Cần cấu hình bảo mật đường truyền, độ trễ mạng cao.
  - **When to choose - khi nào chọn:** Khi tích hợp với các ứng dụng SaaS bên thứ ba.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Nhầm lẫn khái niệm Local Server không thể kết nối mạng.
  - **Root cause - nguyên nhân gốc rễ:** Do chữ "Server" khiến người học nghĩ phải chạy trên web, hoặc chữ "Local" khiến nghĩ rằng không thể lấy dữ liệu online.
  - **Symptom - triệu chứng:** Không dám dùng local server cho các tác vụ lấy dữ liệu thời gian thực.
  - **Fix / prevention - cách sửa/phòng tránh:** Ghi nhớ rằng Local Server chỉ là vỏ bọc trung gian giao tiếp Stdio với Host, còn bản thân mã nguồn của nó vẫn có thể thực hiện gọi HTTP request ra internet bình thường.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Giao thức JSON-RPC:** MCP thực chất sử dụng đặc tả JSON-RPC 2.0 trên các đường truyền STDIO hoặc HTTP để thực hiện việc truyền nhận thông điệp có cấu trúc giữa Client và Server.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Host là ứng dụng chạy LLM, Client là mã kết nối, Server là nơi chứa công cụ.
2. Hai phương thức của Server là `list_tools` và `call_tool`.
3. Stdio là cách kết nối phổ biến nhất cho local server.
4. Streamable HTTP thay thế cho cơ chế SSE cũ.
5. Cấu hình Stdio local server yêu cầu chỉ định rõ command (uvx, npx) và args.

### Self-check questions - câu hỏi tự kiểm tra
1. Kể tên ba thành phần chính trong kiến trúc MCP?
2. Sự khác biệt chính giữa Stdio và Streamable HTTP là gì?
3. Tại sao Stdio không thể dùng cho Remote MCP Server?
4. local server có thể gọi API ra internet không? Cho ví dụ?
5. `uvx` và `npx` đóng vai trò gì trong các tham số MCP?

### Flashcards
- **Q:** Giao thức truyền thông điệp của MCP thực chất dựa trên chuẩn nào?
  **A:** JSON-RPC 2.0.
- **Q:** Local MCP Server chạy trên thiết bị nào của người dùng?
  **A:** Chạy trực tiếp trên máy tính cục bộ của người dùng dưới dạng một tiến trình con (subprocess).
- **Q:** MCP Client nằm ở đâu trong hệ thống?
  **A:** Nằm bên trong tiến trình của MCP Host.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 128. Day 2 - Why Build Your Own MCP Server (and When You Shouldn't)

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 12)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: đã dùng (tham khảo [day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day1_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide và transcript nhất quán hoàn toàn.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học phân tích sâu về lý do tại sao (và khi nào) một nhà phát triển nên thiết kế một MCP Server riêng, đồng thời đưa ra cảnh báo quan trọng về việc lạm dụng công nghệ này.
- **Ba lý do chính nên xây dựng MCP Server:**
  1. Muốn đóng gói công cụ của mình để chia sẻ rộng rãi cho cộng đồng hoặc bên thứ ba sử dụng tức thì.
  2. Xây dựng thư viện công cụ dùng chung trong doanh nghiệp (nơi có nhiều đội nhóm phát triển bằng nhiều ngôn ngữ và công nghệ khác nhau cần một chuẩn giao tiếp chung).
  3. Để học tập và hiểu sâu sắc nguyên lý vận hành bên dưới (plumbing) của giao thức.
- **Lý do KHÔNG nên xây dựng MCP Server:**
  - Nếu chỉ xây dựng công cụ để cho Agent của chính mình chạy cục bộ, việc dựng MCP Server là một giải pháp cực kỳ phức tạp không cần thiết (over-engineering).
  - MCP sẽ ép chương trình phải vượt qua `process boundary (ranh giới tiến trình)`, quản lý luồng Stdio và map dữ liệu phức tạp.
  - Giải pháp đơn giản hơn nhiều là viết hàm Python thông thường và bọc nó bằng decorator `@function_tool` của SDK.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm được các kịch bản thực tế phù hợp để xây dựng MCP Server.
  - Hiểu được chi phí kỹ thuật (technical overhead) phát sinh khi dùng MCP (chuyển đổi tiến trình, serialize dữ liệu).
- **Practical goals - mục tiêu thực hành:**
  - Nhận diện và loại bỏ tư duy lạm dụng MCP khi phát triển công cụ nội bộ cho Agent.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao nói MCP làm tăng độ phức tạp kỹ thuật không cần thiết đối với công cụ nội bộ.
  - Khi nào một doanh nghiệp lớn nên chuẩn hóa thư viện công cụ của họ theo MCP.

## 4. Previous Context - Liên hệ với bài trước
- Nối tiếp các khái niệm về cấu hình Local Server ở bài trước, bài học này đưa ra lăng kính phản biện (critical thinking) giúp lập trình viên có quyết định kiến trúc đúng đắn.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Process boundary - ranh giới tiến trình`
  - **Meaning - nghĩa:** Ranh giới ngăn cách các vùng bộ nhớ và tài nguyên của các chương trình chạy độc lập trên hệ điều hành.
  - **Why it matters - vì sao quan trọng:** Việc giao tiếp vượt qua ranh giới tiến trình đòi hỏi phải tuần tự hóa (serialize) dữ liệu và tốn chi phí IPC, dễ phát sinh lỗi hơn gọi hàm trực tiếp.
- **Term - thuật ngữ:** `@function_tool`
  - **Meaning - nghĩa:** Decorator (bộ trang trí) của OpenAI Agents SDK giúp biến một hàm Python bình thường thành một công cụ Agent trong 1 dòng code.
  - **Why it matters - vì sao quan trọng:** Là giải pháp thay thế đơn giản nhất để cung cấp công cụ tự viết cho Agent mà không cần bọc MCP.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn` do bài này là bài lập luận phân tích kiến trúc lựa chọn.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Direct function registration - đăng ký hàm trực tiếp`
  - **Purpose - mục đích:** Cung cấp công cụ cục bộ cho Agent với độ trễ thấp nhất và ít lỗi nhất.
  - **When to use - dùng khi nào:** Khi viết công cụ chạy trong cùng một ứng dụng với Agent.
  - **Trade-off - đánh đổi:** Rất nhanh, an toàn, dễ code, tuy nhiên không thể chia sẻ công cụ này cho các ứng dụng viết bằng ngôn ngữ khác (như Node/TypeScript) một cách trực tiếp.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Xây dựng MCP Server bọc ngoài công cụ
  - **Pros - ưu điểm:** Cho phép bất kỳ ứng dụng nào hỗ trợ MCP (như Claude Desktop, Cursor) gọi công cụ này ngay lập tức; giải quyết bài toán đa ngôn ngữ (chạy server Python, client Node).
  - **Cons - nhược điểm:** Tăng độ phức tạp kỹ thuật, tốn CPU/RAM để spawn tiến trình con, khó debug dữ liệu truyền qua pipe Stdio.
  - **When to choose - khi nào chọn:** Khi viết công cụ thương mại/cộng đồng để chia sẻ rộng rãi, hoặc dùng cho thư viện dùng chung của doanh nghiệp lớn.
- **Option:** Đăng ký công cụ trực tiếp (Direct Tool Function)
  - **Pros - ưu điểm:** Code cực kỳ nhanh, gỡ lỗi trực tiếp trong cùng một IDE, không tốn tài nguyên IPC.
  - **Cons - nhược điểm:** Chỉ dùng được trong nội bộ ứng dụng đó.
  - **When to choose - khi nào chọn:** Khi viết công cụ riêng cho dự án Agent cá nhân/nội bộ.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Đóng gói tất cả các hàm tiện ích của Agent thành các MCP server riêng biệt chỉ vì muốn đi theo xu hướng.
  - **Root cause - nguyên nhân gốc rễ:** Conflate (đánh đồng) khái niệm xây dựng công cụ (tool building) với xây dựng MCP Server.
  - **Symptom - triệu chứng:** Dự án chạy chậm, ngốn RAM, liên tục gặp lỗi gãy kết nối Stdio khi khởi chạy tiến trình con.
  - **Fix / prevention - cách sửa/phòng tránh:** Sử dụng hàm Python trực tiếp và chỉ chuyển sang MCP khi có nhu cầu chia sẻ công cụ cho các Host bên ngoài.

## 11. Knowledge Extension - Kiến thức mở rộng
- **IPC (Inter-Process Communication):** Giao tiếp giữa các tiến trình là một kỹ thuật cổ điển trong hệ điều hành. MCP chọn Stdio vì nó là giao thức IPC đơn giản nhất, hoạt động nhất quán trên cả Windows, Linux và macOS mà không cần quản lý bộ nhớ chia sẻ hay socket phức tạp.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Chỉ viết MCP Server khi muốn chia sẻ công cụ cho người khác hoặc tích hợp doanh nghiệp đa công nghệ.
2. Đừng tạo MCP Server cho các công cụ tự viết chỉ chạy trong Agent nội bộ của mình.
3. Dùng `@function_tool` để đăng ký hàm trực tiếp làm công cụ của Agent.
4. MCP Server chạy trên một tiến trình riêng biệt và giao tiếp qua Stdio.
5. Việc chạy qua Stdio tạo ra overhead kỹ thuật và làm tăng nguy cơ lỗi truyền thông điệp.

### Self-check questions - câu hỏi tự kiểm tra
1. Ba lý do chính đáng để viết một MCP Server là gì?
2. Tại sao tác giả lại phản đối việc viết MCP Server cho các công cụ nội bộ của Agent?
3. Ranh giới tiến trình (process boundary) ảnh hưởng thế dung lượng và hiệu năng thế nào?
4. Làm thế nào để đăng ký một hàm Python thông thường làm công cụ của Agent trong OpenAI Agents SDK?
5. Điểm bất lợi của việc đăng ký hàm trực tiếp là gì?

### Flashcards
- **Q:** Khi nào nên viết công cụ dạng Direct Function Tool thay vì MCP?
  **A:** Khi công cụ đó chỉ được sử dụng nội bộ bởi chính ứng dụng Agent của bạn.
- **Q:** Một doanh nghiệp có nhiều đội nhóm viết công cụ bằng Python, Go, Node.js thì giải pháp tích hợp Agent tốt nhất là gì?
  **A:** Đóng gói tất cả công cụ đó thành các MCP Server độc lập để các Host dễ dàng kết nối đồng bộ.
- **Q:** Nhược điểm kỹ thuật lớn nhất của Stdio transport trong MCP là gì?
  **A:** Nó tạo ra một ranh giới tiến trình, buộc phải serialize dữ liệu qua lại và khó bắt lỗi (debug) dòng dữ liệu thô.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 129. Day 2 - MCP Marketplaces and Building an MCP Server with FastMCP

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 13)
- Code: đã dùng (Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/2_lab2.ipynb#L1-L116) Cell 1-10; Python files: [accounts.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts.py), [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py) phần khung xương)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code và transcript khớp nhau. Đoạn mã accounts.py được giới thiệu là thành quả tái sử dụng từ dự án Multi-Agent Crew ở Tuần 3.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu hai sàn giao dịch công cụ MCP (marketplaces/directories) phổ biến nhất hiện nay:
  1. `Glama` (glama.ai/mcp): Cho phép duyệt, tìm kiếm và phân loại công cụ theo lượt tải hàng tuần.
  2. `Smithery` (smithery.ai): Thư mục chứa các MCP Server nổi bật như Tavily, Context7, Google Sheets.
- Hướng dẫn cách lấy tham số kết nối từ marketplace (ví dụ lấy lệnh npx của Firecrawl) để tích hợp thẳng vào Agent.
- Thực hành xây dựng MCP Server đầu tiên bằng Python sử dụng thư viện `FastMCP` của Anthropic (`mcp.server.fastmcp`).
- Tái sử dụng module quản lý tài khoản giao dịch tài chính [accounts.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts.py) (được viết bởi Multi-Agent Crew ở tuần 3) làm logic nghiệp vụ nền tảng.
- Khởi tạo tài khoản kiểm thử mang tên "Ed", thực hiện các nghiệp vụ: reset tài khoản, mua 3 cổ phiếu AMZN (với lý do Amazon là một hiệu sách triển vọng vào những năm 2000), xem báo cáo danh mục đầu tư và lịch sử giao dịch.
- Viết mã nguồn khung xương cho [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py) dùng `FastMCP` và viết công cụ `get_balance` đầu tiên bọc hàm lấy số dư của tài khoản.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cách tìm kiếm và khai thác các MCP Server từ marketplaces.
  - Hiểu cách thức hoạt động của thư viện FastMCP giúp tinh giản việc tạo server.
- **Practical goals - mục tiêu thực hành:**
  - Duyệt web tìm kiếm công cụ trên Glama/Smithery.
  - Khởi tạo thành công một đối tượng `FastMCP` trong Python.
  - Viết thành công một công cụ MCP bằng decorator `@mcp.tool()` có đầy đủ docstring mô tả.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao docstring trong hàm bọc `@mcp.tool()` lại là thành phần quan trọng nhất đối với LLM.
  - Mối liên hệ giữa API FastAPI và FastMCP trong thiết kế.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này thực hiện lời hứa ở cuối bài 128: Mặc dù khuyên không nên tự viết MCP server cho công cụ nội bộ, nhưng vì mục đích giáo dục hiểu sâu hạ tầng (plumbing), chúng ta sẽ tự xây dựng một accounts MCP server.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `FastMCP`
  - **Meaning - nghĩa:** Thư viện lập trình cao cấp do Anthropic cung cấp nhằm đơn giản hóa tối đa việc xây dựng MCP Server bằng Python hoặc TypeScript.
  - **Why it matters - vì sao quan trọng:** Tự động hóa việc tạo lược đồ JSON schema từ các hàm code Python bình thường, giúp nhà phát triển tập trung vào viết logic nghiệp vụ.
- **Term - thuật ngữ:** `FastMCP decorators - bộ trang trí FastMCP`
  - **Meaning - nghĩa:** Các cú pháp như `@mcp.tool()` dùng để đăng ký hàm làm công cụ của server.
  - **Why it matters - vì sao quan trọng:** Giúp khai báo nhanh gọn cấu trúc API của MCP Server tương tự cách FastAPI khai báo các endpoint HTTP.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Agent lấy tham số và tích hợp một server từ Marketplace:
1. **Input:** Người dùng muốn một tính năng (ví dụ: quét web bằng Firecrawl).
2. **Processing steps:**
   - Người dùng truy cập Glama/Smithery, tìm kiếm "Firecrawl".
   - Lọc theo số lượt tải để chọn bản cài đặt uy tín nhất.
   - Sao chép cấu hình tham số khởi chạy Stdio (lệnh npx và khóa API yêu cầu).
   - Dán tham số đó vào file cấu hình của Agent Host.
3. **Output:** Agent Host kết nối thành công và trang bị thêm công cụ mới cho LLM.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Docstring schema generation - sinh lược đồ từ ghi chú hàm`
  - **Purpose - mục đích:** Khai báo mô tả tiếng Anh tự nhiên cho LLM mà không cần viết JSON thủ công.
  - **When to use - dùng khi nào:** Khi khai báo bất kỳ công cụ nào dưới decorator `@mcp.tool()`.
  - **Trade-off - đánh đổi:** Rất tiện lợi và sạch sẽ, tuy nhiên lập trình viên phải viết docstring cực kỳ chuẩn chỉ (tuân thủ định dạng tả tham số) để FastMCP phân tích đúng.
  - **Common mistake - lỗi dễ gặp:** Viết docstring sơ sài hoặc bỏ trống phần giải thích tham số, khiến LLM không biết truyền đối số gì khi gọi tool.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/2_lab2.ipynb) (Cell 1-10) và [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py) (khung xương đầu).
- **Purpose - mục đích:** Dùng thử các tính năng của module accounts và viết server MCP quản lý tài khoản.
- **Key logic - logic chính:**
  - Dùng `Account.get("Ed")` để tạo/tải đối tượng tài khoản kiểm thử.
  - Dùng `FastMCP("accounts_server")` khởi tạo đối tượng server.
  - Bọc hàm lấy số dư bằng `@mcp.tool()`.
- **Important lines / functions:**
  - `FastMCP`: Lớp chính tạo server.
  - `@mcp.tool()`: Đăng ký công cụ.
  - `mcp.run(transport='stdio')`: Chạy server lắng nghe qua đường Stdio.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 1-13 (accounts_server.py):** Khởi tạo khung xương MCP Server:
    ```python
    from mcp.server.fastmcp import FastMCP
    from .accounts import Account

    # Khởi tạo đối tượng server với tên định danh
    mcp = FastMCP("accounts_server")

    # Đăng ký hàm get_balance làm công cụ của server
    @mcp.tool()
    async def get_balance(name: str) -> float:
        """Get the cash balance of the given account name.

        Args:
            name: The name of the account holder # Docstring này sẽ được FastMCP chuyển thành mô tả đối số JSON
        """
        return Account.get(name).balance # Gọi trực tiếp vào module accounts để lấy số dư
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** FastMCP không nhận dạng đúng kiểu dữ liệu của đối số truyền vào công cụ.
  - **Root cause - nguyên nhân gốc rễ:** Lập trình viên không khai báo gợi ý kiểu (type hinting) cho tham số của hàm Python.
  - **Symptom - triệu chứng:** FastMCP ném lỗi phân tích cú pháp khi khởi chạy hoặc schema sinh ra bị thiếu thông tin kiểu dữ liệu (mặc định hiểu là string).
  - **Fix / prevention - cách sửa/phòng tránh:** Luôn khai báo rõ ràng kiểu dữ liệu cho tham số đầu vào và kiểu trả về của hàm (ví dụ: `name: str -> float`).

## 11. Knowledge Extension - Kiến thức mở rộng
- **Smithery Registry CLI:** Smithery cung cấp một công cụ dòng lệnh (CLI) giúp tự động hóa việc cài đặt các MCP server vào Claude Desktop hoặc dự án Agent của bạn bằng lệnh `npx -y @smithery/cli install <server-name>`.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Glama và Smithery là các marketplace hàng đầu để duyệt tìm MCP Server.
2. FastMCP là thư viện chính thức giúp viết MCP Server bằng Python nhanh gọn.
3. FastMCP tự động phân tích docstring của hàm để viết mô tả JSON schema cho LLM.
4. Phải khai báo type hinting đầy đủ cho các tham số trong hàm `@mcp.tool()`.
5. accounts.py là module nghiệp vụ giao dịch cổ phiếu được tái sử dụng từ tuần 3.

### Self-check questions - câu hỏi tự kiểm tra
1. Làm thế nào để lấy thông tin tham số cấu hình của một server trên Glama?
2. Thư viện FastMCP mang lại lợi ích gì so với việc viết giao thức MCP thủ công?
3. accounts.py cung cấp những tính năng nghiệp vụ tài chính nào?
4. Tại sao docstring của hàm viết dưới `@mcp.tool()` lại bắt buộc phải có đầy đủ chú thích tham số?
5. Câu lệnh chạy server Stdio trong khối `__main__` của Python là gì?

### Flashcards
- **Q:** Smithery là gì?
  **A:** Là một registry/directory trực tuyến giúp quản lý, cài đặt các MCP Server.
- **Q:** Decorator nào dùng để đăng ký công cụ trong FastMCP?
  **A:** `@mcp.tool()`.
- **Q:** Làm thế nào để chạy một FastMCP Server qua Stdio?
  **A:** Sử dụng lệnh `mcp.run(transport='stdio')` ở phần thực thi chính.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 130. Day 2 - Run and Call Your Own MCP Server from an AI Agent

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 13-14)
- Code: đã dùng (Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/2_lab2.ipynb#L118-L182) Cell 11-14; Python files: [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py) bản hoàn chỉnh, [accounts_client.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_client.py), [push_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/push_server.py))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code khớp hoàn toàn với kịch bản chạy trong transcript và trace.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hoàn thiện mã nguồn [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py) với đầy đủ các công cụ nghiệp vụ: `get_holdings`, `buy_shares`, `sell_shares`, `change_strategy`.
- Tích hợp thêm hai `Resources - tài nguyên` của MCP vào server nhằm phơi bày dữ liệu báo cáo tài khoản và chiến lược giao dịch:
  - `accounts://accounts_server/{name}`
  - `accounts://strategy/{name}`
- Viết mã nguồn [accounts_client.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_client.py) dùng thư viện mcp gốc để kết nối Stdio và kiểm tra đọc dữ liệu tài nguyên (resources) từ server.
- Khởi chạy và thử nghiệm gọi MCP Server của chúng ta ngay trong notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/2_lab2.ipynb) bằng câu lệnh chạy cục bộ:
  - `params = {"command": "uv", "args": ["run", "-m", "backend.accounts_server"]}`
- Trang bị MCP Server tự viết cho một Agent, giao nhiệm vụ kiểm tra số dư và cổ phiếu của tài khoản "Ed", xác nhận Agent chạy thành công thông qua in kết quả và kiểm tra trace trên OpenAI Platform.
- Đưa ra bài tập thực hành mở rộng: Xây dựng một MCP Server gửi thông báo đẩy (push notification) lên điện thoại di động thông qua ứng dụng Pushover (lời giải mẫu tại [push_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/push_server.py)).

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cách thức hoạt động của `Resources (tài nguyên)` trong giao thức MCP (cung cấp dữ liệu đọc tĩnh/động cho LLM).
  - Nắm được cách client kết nối Stdio thủ công bằng cách sử dụng `stdio_client` và `ClientSession` của thư viện `mcp` gốc.
  - Hiểu được quy trình debug Agent gọi MCP server thông qua traces.
- **Practical goals - mục tiêu thực hành:**
  - Triển khai thành công các decorator `@mcp.resource()` trên server.
  - Viết code Client gọi `read_resource()` thành công.
  - Chạy Agent kiểm thử tài khoản Ed thành công.
  - Tự code được một Pushover MCP Server hoạt động được.
- **What learner should be able to explain - người học cần giải thích được:**
  - Sự khác nhau giữa một Tool và một Resource trong thiết kế của MCP.
  - Cách Agent nhận diện và truy xuất dữ liệu từ Resource URL.

## 4. Previous Context - Liên hệ với bài trước
- Đây là bước hoàn thiện cuối cùng của chuỗi bài học Day 2, hiện thực hóa toàn bộ luồng chạy hoàn chỉnh đầu-cuối (End-to-End) của một MCP Server tự viết tích hợp vào Agent.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Resources - tài nguyên`
  - **Meaning - nghĩa:** Thành phần trong giao thức MCP cung cấp dữ liệu chỉ đọc (read-only) cho LLM dưới dạng ngữ cảnh (ví dụ: file văn bản, tài liệu API, log hệ thống). Được định danh bằng cấu trúc URI (như `accounts://...`).
  - **Why it matters - vì sao quan trọng:** Giúp LLM kéo dữ liệu ngữ cảnh thô về một cách an toàn mà không cần cấp quyền thực thi hành động (như Tool).
- **Term - thuật ngữ:** `ClientSession`
  - **Meaning - nghĩa:** Đối tượng trong thư viện `mcp` quản lý phiên làm việc giao tiếp giữa Client và Server.
  - **Why it matters - vì sao quan trọng:** Chịu trách nhiệm khởi tạo kết nối (`initialize`) và gửi các yêu cầu đọc tài nguyên hoặc gọi công cụ.
- **Term - thuật ngữ:** `Pushover notifications - thông báo đẩy Pushover`
  - **Meaning - nghĩa:** Dịch vụ gửi thông báo đẩy thời gian thực tới điện thoại thông qua API HTTP đơn giản.
  - **Why it matters - vì sao quan trọng:** Là công cụ tuyệt vời để Agent báo cáo trạng thái hoàn thành công việc lên thiết bị di động của người dùng.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng hoạt động khi Agent đọc Resource từ MCP Server:
1. **Input:** Lệnh yêu cầu thông tin tĩnh từ Agent Host.
2. **Processing steps:**
   - Host gọi Client gửi thông điệp yêu cầu đọc tài nguyên theo địa chỉ URI chỉ định (ví dụ: `accounts://strategy/ed`).
   - Server nhận thông điệp, trích xuất tham số `{name}` từ URI.
   - Server gọi hàm xử lý tương ứng (`read_strategy_resource`), truy vấn chiến lược của tài khoản "ed".
   - Server đóng gói chuỗi kết quả và gửi trả lại qua stdout.
3. **Output:** Client nhận dữ liệu, chuyển về định dạng text phản hồi cho Host để đưa vào ngữ cảnh của LLM.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `URI templating for resources - định mẫu URI cho tài nguyên`
  - **Purpose - mục đích:** Định danh địa chỉ truy xuất tài nguyên động dựa trên các biến truyền vào.
  - **When to use - dùng khi nào:** Khi khai báo decorator `@mcp.resource("accounts://accounts_server/{name}")`.
  - **Trade-off - đánh đổi:** Rất trực quan và chuẩn hóa theo kiến trúc REST, tuy nhiên Client phải truyền đúng cấu trúc URI nếu không Server sẽ báo lỗi không khớp đường dẫn.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [accounts_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_server.py) (phần tài nguyên), [accounts_client.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts_client.py) (kết nối thủ công), [push_server.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/push_server.py) (Pushover server).
- **Purpose - mục đích:** Triển khai đầu-cuối việc chạy server, đọc tài nguyên bằng client gốc, và viết server thông báo đẩy.
- **Key logic - logic chính:**
  - Server dùng `@mcp.resource()` để định nghĩa các đường dẫn URI.
  - Client dùng `stdio_client` và `ClientSession` để kết nối và gọi `read_resource`.
  - Push server dùng `FastMCP` bọc API của Pushover.
- **Important lines / functions:**
  - `@mcp.resource(...)`: Decorator đăng ký tài nguyên.
  - `read_resource(...)`: Phương thức client đọc tài nguyên.
  - `requests.post(...)`: Gọi API của Pushover để bắn thông báo.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 59-68 (accounts_server.py):** Khai báo tài nguyên trên server:
    ```python
    # Đăng ký tài nguyên xem báo cáo chi tiết tài khoản với URI động
    @mcp.resource("accounts://accounts_server/{name}")
    async def read_account_resource(name: str) -> str:
        account = Account.get(name.lower())
        return account.report() # Trả về chuỗi JSON chứa toàn bộ thông tin tài khoản

    # Đăng ký tài nguyên xem chiến lược tài khoản
    @mcp.resource("accounts://strategy/{name}")
    async def read_strategy_resource(name: str) -> str:
        account = Account.get(name.lower())
        return account.get_strategy() # Trả về chuỗi mô tả chiến lược
    ```
  - **Dòng 13-18 (accounts_client.py):** Client gọi đọc tài nguyên thủ công:
    ```python
    from mcp.client.stdio import stdio_client
    from mcp import StdioServerParameters

    # Hàm bất tuần tự đọc tài nguyên từ server Stdio
    async def read_accounts_resource(name):
        # Thiết lập kết nối Stdio con
        async with stdio_client(params) as streams:
            # Khởi tạo session giao thức MCP
            async with mcp.ClientSession(*streams) as session:
                await session.initialize() # Thực hiện bắt tay khởi tạo
                # Gọi đọc tài nguyên theo đúng định dạng URI
                result = await session.read_resource(f"accounts://accounts_server/{name}")
                return result.contents[0].text # Lấy văn bản trả về
    ```
  - **Dòng 14-27 (push_server.py):** Triển khai server thông báo đẩy Pushover:
    ```python
    # Tạo server chuyên gửi thông báo đẩy
    mcp = FastMCP("push_server")

    # Định nghĩa cấu trúc đối số bằng Pydantic để FastMCP sinh schema chuẩn
    class PushModelArgs(BaseModel):
        message: str = Field(description="A brief message to push")

    @mcp.tool()
    def push(args: PushModelArgs):
        """Send a push notification with this brief message"""
        print(f"Push: {args.message}")
        payload = {"user": pushover_user, "token": pushover_token, "message": args.message}
        requests.post(pushover_url, data=payload) # Gọi API Pushover qua HTTP post
        return "Push notification sent"
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Sử dụng Tool (Công cụ) để lấy dữ liệu báo cáo
  - **Pros - ưu điểm:** Linh hoạt, LLM có thể truyền tham số tùy ý thông qua đối số của hàm.
  - **Cons - nhược điểm:** LLM phải mất công suy nghĩ sinh tham số, không tuân theo chuẩn REST URI.
  - **When to choose - khi nào chọn:** Khi dữ liệu cần lấy phụ thuộc vào các tham số phức tạp thay đổi liên tục.
- **Option:** Sử dụng Resource (Tài nguyên) để lấy dữ liệu báo cáo
  - **Pros - ưu điểm:** Tách biệt rõ ràng quyền hạn (chỉ đọc), chuẩn hóa dữ liệu thông qua các URI cố định hoặc URI động có khuôn mẫu.
  - **Cons - nhược điểm:** Không thể thực thi hành động thay đổi dữ liệu trên server.
  - **When to choose - khi nào chọn:** Các tác vụ xem dữ liệu tĩnh như đọc tài liệu, xem cấu hình hoặc báo cáo tài khoản cố định.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Client gọi đọc tài nguyên bị lỗi gãy kết nối hoặc trả về None.
  - **Root cause - nguyên nhân gốc rễ:** Client quên gọi lệnh `await session.initialize()` để thực hiện bắt tay (handshake) giao thức trước khi yêu cầu đọc tài nguyên.
  - **Symptom - triệu chứng:** Báo lỗi vi phạm trạng thái phiên làm việc (Session state invalid).
  - **Fix / prevention - cách sửa/phòng tránh:** Luôn gọi `await session.initialize()` ngay sau khi khởi tạo `ClientSession`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **MCP Prompts:** Ngoài Tools và Resources, FastMCP còn hỗ trợ decorator `@mcp.prompt()` để định nghĩa các mẫu lời nhắc chuẩn (prompt templates). Điều này giúp Host có thể lấy các cấu trúc lời nhắc được thiết kế tối ưu từ Server để gửi cho LLM.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Resources cung cấp dữ liệu chỉ đọc thông qua các định danh URI.
2. Cú pháp đăng ký tài nguyên động trong FastMCP là `@mcp.resource("schema://đường_dẫn/{biến}")`.
3. Client Stdio thủ công yêu cầu sử dụng `stdio_client` và gọi `session.initialize()`.
4. Pushover là dịch vụ gửi thông báo đẩy tiện lợi lên điện thoại qua HTTP API.
5. Vết chạy (Trace) ghi nhận chi tiết việc Agent gọi các công cụ của server để hoàn thành nhiệm vụ.

### Self-check questions - câu hỏi tự kiểm tra
1. Sự khác nhau cốt lõi về mặt ngữ nghĩa và quyền hạn giữa Tool và Resource trong MCP là gì?
2. Hãy viết lại cấu trúc URI mẫu của tài nguyên strategy của tài khoản Ed?
3. Các bước thiết lập và giao tiếp của một Client Stdio thủ công trong Python là gì?
4. Pushover MCP Server hoạt động theo cơ chế Stdio cục bộ hay HTTP từ xa đối với Client?
5. Làm thế nào để kiểm tra vết chạy của Agent sau khi kết thúc thực thi?

### Flashcards
- **Q:** Resource URI trong MCP dùng để làm gì?
  **A:** Định danh duy nhất cho một nguồn tài nguyên chỉ đọc trên Server để Client truy xuất.
- **Q:** Client Stdio thủ công cần gọi phương thức nào để bắt đầu giao tiếp với Server?
  **A:** `await session.initialize()`.
- **Q:** Lợi ích của việc dùng Pushover MCP Server là gì?
  **A:** Giúp Agent có thể chủ động bắn thông báo đẩy thông tin hoàn thành hoặc cảnh báo lên điện thoại của người dùng.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.
