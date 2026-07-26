# Day 4 - Capstone Kickoff: Autonomous AI Trading Floor

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

---

# 136. Day 4 - Capstone Kickoff - Build an Autonomous AI Trading Floor

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 1-5)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: đã dùng (tham khảo [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day3_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide và transcript thống nhất hoàn toàn về các tính năng định hướng của Capstone project.

## 2. Executive Summary - Tóm tắt cốt lõi
- Khởi động dự án tốt nghiệp (Capstone project) mang tên `Autonomous Traders - Các nhà giao dịch tự trị` (hoặc sàn giao dịch cổ phiếu tự trị).
- **Dự án có sáu tính năng nổi bật:**
  1. `Commercial focus - định hướng thương mại`: Áp dụng sâu vào một ngành dọc cụ thể là dịch vụ tài chính (Financial Services) thay vì các agent lập trình hay chung chung.
  2. `Multi-MCP configuration - cấu hình đa MCP`: Trang bị song song 6 MCP server tương ứng với 17 công cụ khác nhau để Agent hoạt động.
  3. `Mixed orchestration - điều phối hỗn hợp`: Kết hợp linh hoạt giữa điều phối bằng mã lập trình Python (workflow) để chạy chu kỳ ổn định và điều phối bằng LLM (autonomy) cho phép Agent tự quyết định hành động.
  4. `Agent cooperation - sự hợp tác giữa các đại lý`: Sử dụng mô hình tích hợp Agent dưới dạng một công cụ (`agent-as-tool` hoặc `as_tool()`) để các Agent phối hợp làm việc tự động.
  5. `Feedback and evaluation loop - vòng lặp phản hồi và đánh giá`: Theo dõi hiệu năng giao dịch của Agent để đánh giá tính hiệu quả và nâng cấp chiến lược của Agent.
  6. `Strict educational warning - cảnh báo giáo dục nghiêm ngặt`: Dự án hoàn toàn phục vụ mục đích học tập, tuyệt đối không được sử dụng để đưa ra quyết định đầu tư thực tế trên thị trường.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu kiến trúc tổng quan và mục tiêu của dự án tốt nghiệp sàn giao dịch tự trị.
  - Phân biệt vai trò của điều phối bằng mã nguồn (code orchestration) và điều phối bằng mô hình ngôn ngữ (LLM orchestration).
  - Nắm vững tầm quan trọng của vòng lặp đánh giá hiệu năng đối với Agent.
- **Practical goals - mục tiêu thực hành:**
  - Chuẩn bị tư duy thiết kế hệ thống nhiều Agent cộng tác đa công cụ.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao cần kết hợp cả hai mô hình điều phối bằng code và bằng LLM trong một dự án phức tạp.
  - Cảnh báo pháp lý khi phát triển Agent tài chính.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này là bệ phóng tổng hợp toàn bộ các mảnh ghép đơn lẻ (Memory, Search, RAG, custom servers, market data integration) đã học từ Day 1 đến Day 3 thành một hệ thống thực tế hoàn chỉnh.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Code orchestration - điều phối bằng mã nguồn`
  - **Meaning - nghĩa:** Việc kiểm soát thứ tự thực thi, vòng lặp và logic rẽ nhánh của các Agent bằng mã lập trình cứng (như Python workflow).
  - **Why it matters - vì sao quan trọng:** Giúp đảm bảo tính ổn định tối đa của hệ thống, đưa ra kết quả có thể dự đoán được (deterministic).
- **Term - thuật ngữ:** `LLM orchestration - điều phối bằng mô hình ngôn ngữ`
  - **Meaning - nghĩa:** Việc giao phó quyền quyết định gọi tác vụ tiếp theo hoặc chuyển tiếp công việc cho một Agent khác cho chính mô hình ngôn ngữ tự trị quyết định thông qua mô tả công cụ.
  - **Why it matters - vì sao quan trọng:** Mang lại tính linh hoạt và khả năng tự xử lý các tình huống phi cấu trúc mà lập trình viên không lường trước được.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn` do đây là bài giới thiệu tổng quan kickoff định hướng dự án tốt nghiệp.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Agent-as-tool integration - tích hợp đại lý dưới dạng công cụ`
  - **Purpose - mục đích:** Cho phép các Agent cộng tác đa nhiệm một cách tự trị.
  - **When to use - dùng khi nào:** Khi xây dựng cấu trúc Agent cha điều phối nhiều Agent con thực hiện các nhiệm vụ chuyên biệt.
  - **Trade-off - đánh đổi:** Tăng cường tính mô-đun hóa và tiết kiệm context window cho Agent cha, tuy nhiên làm tăng số lượt gọi API và độ trễ phản hồi của hệ thống.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Điều phối Agent hoàn toàn bằng prompt và LLM
  - **Pros - ưu điểm:** Cực kỳ linh hoạt, hệ thống có thể tự thích ứng với các thay đổi lớn mà không cần viết lại mã nguồn.
  - **Cons - nhược điểm:** Dễ mất kiểm soát luồng, Agent có thể chạy lặp vô hạn hoặc bỏ qua nhiệm vụ chính.
  - **When to choose - khi nào chọn:** Các tác vụ mang tính sáng tạo, khám phá tri thức tự do.
- **Option:** Điều phối Agent kết hợp mã nguồn Python cứng
  - **Pros - ưu điểm:** Đảm bảo Agent chạy đúng chu kỳ thời gian chỉ định, gọi đúng thứ tự các thành phần, cấu trúc dữ liệu truyền qua lại ổn định.
  - **Cons - nhược điểm:** Khi muốn thay đổi quy trình nghiệp vụ phải sửa đổi mã nguồn lập trình.
  - **When to choose - khi nào chọn:** Các tác vụ doanh nghiệp tuần tự, đòi hỏi tính tuân thủ quy trình nghiêm ngặt (như chu kỳ quét thị trường định kỳ).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Sử dụng hệ thống Agent tự trị để đầu tư tiền thật trên thị trường chứng khoán.
  - **Root cause - nguyên nhân gốc rễ:** Quá tin tưởng vào các lý luận tự sinh của LLM mà quên đi rủi ro ảo giác và biến động bất ngờ của thị trường.
  - **Symptom - triệu chứng:** Thua lỗ tài chính nghiêm trọng do Agent đưa ra các quyết định mua bán sai lệch hoặc bị kẹt luồng gọi API.
  - **Fix / prevention - cách sửa/phòng tránh:** Chỉ sử dụng hệ thống trên các tài khoản kiểm thử mô phỏng (paper trading/sandbox accounts) để học tập và nghiên cứu.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Vertical Agent Systems:** Sự chuyển dịch từ các General Assistants (như ChatGPT) sang các Vertical Agent Systems (đại lý chuyên biệt ngành dọc) đang là xu hướng lớn trong công nghiệp AI, giúp giải quyết triệt để bài toán nghiệp vụ đặc thù của từng mảng (tài chính, y tế, pháp lý) nhờ được trang bị đúng tập công cụ chuẩn.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Capstone project là hệ thống giao dịch chứng khoán tự trị của 4 Agent.
2. Dự án trang bị 6 MCP server với 17 công cụ.
3. Code orchestration được dùng để chạy vòng lặp; LLM orchestration dùng để gọi Agent con.
4. Agent con được bọc dưới dạng công cụ bằng hàm `as_tool()`.
5. Tuyệt đối không sử dụng code của dự án để giao dịch tiền thật.

### Self-check questions - câu hỏi tự kiểm tra
1. Sáu tính năng cốt lõi của dự án Capstone là gì?
2. Tại sao dự án tốt nghiệp lại chọn ngành dọc dịch vụ tài chính để triển khai?
3. Hãy so sánh ưu nhược điểm của điều phối bằng code và điều phối bằng LLM?
4. Kỹ thuật bọc Agent con dưới dạng công cụ mang lại lợi ích gì cho Agent cha?
5. Cảnh báo an toàn quan trọng nhất của bài học là gì?

### Flashcards
- **Q:** Kỹ thuật nào giúp Agent cha gọi Agent con tự động?
  **A:** Biến Agent con thành một công cụ bằng cách gọi phương thức `as_tool()`.
- **Q:** Tại sao sàn giao dịch lại sử dụng vòng lặp Python cứng thay vì prompt?
  **A:** Để đảm bảo tính ổn định và định kỳ chính xác của chu kỳ quét thị trường.
- **Q:** Dự án Capstone sử dụng bao nhiêu MCP server?
  **A:** 6 MCP Server bọc 17 công cụ khác nhau.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 137. Day 4 - Trading Floor Architecture - Trader and Researcher AI Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 1-6)
- Code: đã dùng (Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/4_lab4.ipynb#L1-L176) Cell 1-7; Python files: [market.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/market.py), [accounts.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts.py), [traders.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/traders.py) phần khởi tạo)
- Summary lịch sử: đã dùng (tham khảo [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week6/day3_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide, code và transcript khớp nhau.

## 2. Executive Summary - Tóm tắt cốt lõi
- Trình bày kiến trúc hệ thống sàn giao dịch tự trị gồm hai thực thể Agent chính: các **Trader Agent** (Nhà giao dịch) và các **Researcher Agent** (Nhà nghiên cứu).
- Sàn giao dịch bao gồm 4 Trader Agent chạy song song độc lập, mỗi Agent quản lý một tài khoản tài chính riêng trong sqlite3 DB và được đặt tên theo các huyền thoại giao dịch: `Warren` (Warren Buffett - giá trị), `George` (George Soros - đầu cơ), `Ray` (Ray Dalio - hệ thống), và `Cathie` (Cathie Wood - công nghệ/crypto).
- **Nhiệm vụ và công cụ của Trader Agent:**
  - Đọc và ghi số dư tài khoản, danh mục đầu tư, lịch sử giao dịch và chiến lược đầu tư của mình thông qua `Accounts MCP Server`.
  - Kiểm tra giá thị trường thông qua `Market Data MCP Server` (tự động fallback về simulated market dữ liệu giả nếu không có Massive API Key).
  - Bắn cảnh báo hoạt động lên điện thoại người dùng qua `Pushover MCP Server`.
  - Gọi Agent `Researcher` làm công cụ nghiên cứu để xin khuyến nghị cơ hội đầu tư.
- **Nhiệm vụ và công cụ của Researcher Agent:**
  - Nhận yêu cầu nghiên cứu mã cổ phiếu cụ thể từ Trader.
  - Quét thông tin và đọc trang web bằng `Fetch MCP Server`.
  - Tìm kiếm thông tin cập nhật trên internet bằng `Tavily Search MCP Server`.
  - Lưu và đọc các tri thức nghiên cứu được vào cơ sở dữ liệu đồ thị của mình thông qua `Memory MCP Server`.
- Mỗi Trader sở hữu một Researcher riêng biệt để tránh việc rò rỉ tri thức (information leakage) và làm đồng quy (converge) các chiến lược cạnh tranh giữa các huyền thoại.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Nắm vững sơ đồ kiến trúc 2 tầng (Trader - Researcher) của sàn giao dịch.
  - Hiểu cách thức phân bổ công cụ dựa trên nguyên lý thiết kế ngữ cảnh (Context Engineering) thay vì bắt chước vai trò con người.
  - Nắm được cách thức hoạt động của Simulated Market Server dự phòng.
- **Practical goals - mục tiêu thực hành:**
  - Khởi chạy thành công hàm reset tài khoản 4 trader kiểm thử về mặc định $10,000.
  - Đọc được số dư và chiến lược ban đầu của Warren qua đối tượng `Account`.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao phải tách riêng cơ sở dữ liệu bộ nhớ (memory files) của các Researcher của từng Trader.
  - Tại sao việc chia nhỏ vai trò Trader-Researcher giúp tối ưu hóa token đầu vào.

## 4. Previous Context - Liên hệ với bài trước
- Sử dụng trực tiếp cấu hình Accounts server từ Day 2 và các kỹ thuật Memory, Tavily Search, Fetch server từ Day 3 để lắp ráp vào sơ đồ kiến trúc 2 tầng.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Trader Agent - đại lý giao dịch`
  - **Meaning - nghĩa:** Đại lý AI chịu trách nhiệm đưa ra quyết định tài chính (mua, bán, giữ cổ phiếu) dựa trên chiến lược đầu tư và số dư tài khoản thực tế.
  - **Why it matters - vì sao quan trọng:** Là nhân tố chính thực thi hành động kiếm lời trong hệ thống sàn giao dịch.
- **Term - thuật ngữ:** `Researcher Agent - đại lý nghiên cứu`
  - **Meaning - nghĩa:** Đại lý AI chịu trách nhiệm tìm kiếm tin tức trên web, đọc tệp tin tài liệu và xây dựng kho tri thức hỗ trợ đưa ra thông tin phân tích.
  - **Why it matters - vì sao quan trọng:** Đóng vai trò là trợ lý đắc lực cung cấp dữ liệu thị trường đã được tóm tắt sạch sẽ cho Trader đưa ra quyết định nhanh.
- **Term - thuật ngữ:** `Information leakage - rò rỉ thông tin`
  - **Meaning - nghĩa:** Hiện tượng dữ liệu hoặc tri thức của Agent này bị Agent khác đọc được một cách ngoài ý muốn do dùng chung tệp lưu trữ hoặc DB.
  - **Why it matters - vì sao quan trọng:** Trong tài chính, việc rò rỉ thông tin giữa các chiến lược đối nghịch sẽ làm mất tính đa dạng của danh mục đầu tư và triệt tiêu tính cạnh tranh của sàn giao dịch.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình giao tiếp giữa các tầng Agent trên sàn giao dịch:
1. **Input:** Chu kỳ gọi định kỳ kích hoạt Trader (ví dụ: Warren).
2. **Processing steps:**
   - Trader gọi `Accounts Server` lấy thông tin số dư cash hiện có và danh mục holdings.
   - Trader phân tích chiến lược đầu tư của mình (Value Investing).
   - Trader quyết định gọi công cụ `Researcher` (LLM orchestration) với yêu cầu: "Tìm kiếm các tin tức cơ hội đầu tư giá trị tiềm năng".
   - Researcher khởi chạy, gọi `Tavily Search` và `Fetch` quét thông tin, lưu tóm tắt vào `Memory DB` riêng của Warren.
   - Researcher phản hồi kết quả tóm tắt cho Trader.
   - Trader phân tích thông tin nhận được, đối chiếu giá thị trường từ `Market Data Server`.
   - Trader gọi lệnh mua/bán cổ phiếu trên `Accounts Server` nếu thấy cơ hội tốt.
3. **Output:** Ghi nhận giao dịch thành công trong DB và bắn thông báo Pushover về điện thoại.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Context-engineered role separation - chia tách vai trò định hướng ngữ cảnh`
  - **Purpose - mục đích:** Giúp Agent chạy ổn định và tiết kiệm chi phí token bằng cách giữ prompts gọn gàng.
  - **When to use - dùng khi nào:** Thiết kế hệ thống AI Agent đa nhiệm.
  - **Trade-off - đánh đổi:** Giúp Agent tập trung làm cực tốt một việc (chỉ giao dịch hoặc chỉ tìm tin) và không bị loãng context do nhồi nhét quá nhiều công cụ, tuy nhiên cấu trúc code gọi lồng nhau sẽ phức tạp hơn.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [accounts.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/accounts.py) (khởi tạo tài khoản), [market.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/market.py) (lấy giá), [traders.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/traders.py) (khai báo lớp) và [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/4_lab4.ipynb) (Cell 1-7).
- **Purpose - mục đích:** Khảo sát các thành phần hạ tầng giao dịch cổ phiếu và thông tin chiến lược của các trader.
- **Key logic - logic chính:**
  - Module `market.py` tự động kiểm tra `MASSIVE_API_KEY`, nếu không có sẽ tự chuyển hướng gọi hàm `simulated_price` sinh giá ngẫu nhiên mịn (noise-based).
  - Lệnh `reset_traders()` khởi tạo lại số dư cash $10,000 cho Warren, George, Ray, Cathie.
- **Important lines / functions:**
  - `simulated_price(symbol)`: Hàm tính giá cổ phiếu giả lập trong [market_simulator.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/market_simulator.py).
  - `Account.get("Warren")`: Lấy thông tin tài khoản Warren từ sqlite3.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 36-43 (market.py):** Cơ chế tự động fallback giá cổ phiếu:
    ```python
    def get_share_price(symbol: str) -> float:
        """Trả về giá hiện tại của mã cổ phiếu, từ Massive hoặc từ simulator."""
        if massive_api_key:
            try:
                # Nếu có key, gọi lấy giá thực từ Massive
                return get_share_price_massive(symbol)
            except Exception as e:
                # Nếu gọi Massive bị lỗi mạng, fallback về simulator giả lập
                print(f"Massive API unavailable ({e}); using a simulated price")
        return simulated_price(symbol) # Trả về giá giả lập
    ```
  - **Dòng 171-174 (Jupyter Notebook Cell 7):** Đọc thông tin Warren:
    ```python
    # reset_traders() # Giải phóng dòng ghi đè để reset tài khoản nếu muốn
    warren = Account.get("Warren") # Gọi đối tượng tài khoản của Warren
    print("Balance:", warren.balance) # In ra số dư cash
    print("Strategy:", warren.get_strategy()) # In ra chiến lược đầu tư
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Các Trader đưa ra quyết định giao dịch giống hệt nhau hoặc bị nhiễu loạn thông tin.
  - **Root cause - nguyên nhân gốc rễ:** Do dùng chung một tệp tin cơ sở dữ liệu bộ nhớ dài hạn (memory.json) cho toàn bộ các Researcher, dẫn đến việc nghiên cứu của Agent này bị Agent khác đọc được (information leakage).
  - **Symptom - triệu chứng:** Chiến lược "Đầu cơ táo bạo" của George bị đồng hóa với chiến lược "Giá trị kiên nhẫn" của Warren, làm mất tính đa dạng của hệ thống.
  - **Fix / prevention - cách sửa/phòng tránh:** Thiết lập mỗi Agent Researcher sở hữu một tệp tin cơ sở dữ liệu hoặc tham số kết nối database cô lập riêng biệt.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Semiconductor Market Dominance:** Khi chạy thử nghiệm dài hạn, các Agent có xu hướng tự động phân bổ phần lớn danh mục đầu tư vào các mã cổ phiếu bán dẫn (Nvidia, AMD, Qualcomm) do tần suất tin tức tích cực về AI trên internet trong những năm gần đây rất cao. Đây là một minh chứng thực tế về việc Agent bị ảnh hưởng bởi thiên kiến truyền thông trực tuyến khi thực hiện RAG.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Sàn giao dịch gồm 4 Trader: Warren, George, Ray, Cathie.
2. Trader dùng Accounts, Market, Push servers; Researcher dùng Fetch, Tavily, Memory servers.
3. Liên kết giữa Trader và Researcher là LLM orchestration (as_tool).
4. `market.py` tự động chuyển sang simulator giả lập nếu thiếu API key.
5. Mỗi Trader sở hữu một Researcher có file Memory riêng biệt để tránh rò rỉ thông tin.

### Self-check questions - câu hỏi tự kiểm tra
1. Hãy mô tả vai trò nhiệm vụ của George và Cathie trên sàn giao dịch?
2. Tại sao tác giả lại nhấn mạnh việc chia tách vai trò không nên dựa trên tổ chức con người?
3. Hoạt động của Simulated Market Server dựa trên nguyên lý toán học nào?
4. Làm thế nào để kiểm tra trạng thái đóng/mở của sàn giao dịch thực tế?
5. Gói code của sàn giao dịch nằm ở thư mục nào trong workspace?

### Flashcards
- **Q:** Kênh truyền thông tin nào được Trader dùng để cảnh báo người dùng?
  **A:** Pushover MCP Server (gửi thông báo đẩy).
- **Q:** Điểm khác biệt lớn nhất giữa chiến lược của Warren và Cathie là gì?
  **A:** Warren tập trung vào đầu tư giá trị dài hạn; Cathie tập trung vào công nghệ đột phá và tài sản kỹ thuật số (crypto).
- **Q:** Cơ chế fallback trong `market.py` giúp ích gì cho dự án?
  **A:** Giúp dự án chạy được ngay lập tức mà không bắt buộc người dùng phải đăng ký và trả tiền cho API Polygon.io/Massive.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 138. Day 4 - Wiring Up MCP Servers and the Researcher-as-Tool Pattern

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 4)
- Code: đã dùng (Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/4_lab4.ipynb#L181-L260) Cell 8-11; Python files: [mcp_servers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/mcp_servers.py), [traders.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/traders.py))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code khớp hoàn toàn với transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hướng dẫn thiết kế cấu trúc thư mục code sạch: phân tách rõ ràng lời nhắc hệ thống vào [templates.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/templates.py) và cấu hình máy chủ MCP vào [mcp_servers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/mcp_servers.py).
- Phân tích chi tiết module cấu hình máy chủ [mcp_servers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/mcp_servers.py) chứa hàm `trader_mcp_servers()` và `researcher_mcp_servers(name)`.
- **Nâng cấp bảo mật bộ nhớ dài hạn:**
  - Thay vì dùng Memory MCP server ghi file JSON truyền thống (dễ gây lỗi xung đột đọc/ghi khi chạy nhiều Agent song song), bài học nâng cấp sử dụng `@modelcontextprotocol/server-memory` phiên bản dùng cơ sở dữ liệu `libsql` thông qua gói Node `mcp-memory-libsql`.
  - Cấu hình biến môi trường `LIBSQL_URL` động trỏ tới tệp database riêng biệt theo định dạng: `f"file:./memory/{name}.db"` (ví dụ: `memory/warren.db`).
- **Thực thi mô hình Agent-as-Tool:**
  - Khởi tạo Agent `Researcher` với các server công cụ (Fetch, Tavily, Memory LibSQL).
  - Sử dụng phương thức `.as_tool(tool_name="Researcher", tool_description=...)` của OpenAI Agents SDK để đóng gói toàn bộ Agent này thành một đối tượng `Tool` bàn giao cho Trader Agent.
- Thực hiện chạy thử nghiệm độc lập Agent Warren, xem log trace ghi nhận các bước nhảy tự trị: đọc số dư cash -> gọi công cụ Researcher -> Researcher tự quét Tavily, đọc Fetch và ghi nhớ vào LibSQL -> gửi thông báo đẩy Pushover.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu kỹ thuật phân tách mã nguồn (Prompts, Servers, Logic) trong dự án Agent chuyên nghiệp.
  - Hiểu nguyên nhân nâng cấp lên LibSQL memory database thay vì tệp JSON thô.
  - Nắm vững cú pháp bọc Agent thành Tool (`as_tool()`) và sự khác biệt với cơ chế chuyển tiếp (handoff).
- **Practical goals - mục tiêu thực hành:**
  - Viết thành công hàm khởi tạo `trader_mcp_servers` và `researcher_mcp_servers` trong Python.
  - Chạy thử nghiệm thành công Agent Warren độc lập trong notebook.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao `mcp-memory-libsql` giúp giải quyết lỗi concurrency (đồng thời).
  - Giải thích luồng đi của dữ liệu từ khi Trader ra lệnh nghiên cứu đến khi nhận kết quả.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này hiện thực hóa sơ đồ kiến trúc 2 tầng đã mô tả ở bài 137 bằng mã nguồn Python cụ thể, chuẩn bị đầy đủ các lớp Agent cho việc chạy toàn sàn giao dịch.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `libsql`
  - **Meaning - nghĩa:** Phiên bản nâng cấp mã nguồn mở và phân tán của SQLite. Trong lab, nó được dùng dưới dạng tệp dữ liệu cục bộ `.db`.
  - **Why it matters - vì sao quan trọng:** Hỗ trợ xử lý ghi đồng thời tốt hơn tệp JSON thô, tránh lỗi khóa tệp (file lock) khi 4 Agent hoạt động song song.
- **Term - thuật ngữ:** `Agent-as-tool - đại lý dưới dạng công cụ`
  - **Meaning - nghĩa:** Kỹ thuật đóng gói toàn bộ vòng lặp hoạt động của một Agent con thành một công cụ duy nhất phơi ra cho Agent cha gọi.
  - **Why it matters - vì sao quan trọng:** Giúp Agent cha duy trì quyền kiểm soát cuộc hội thoại chính, chỉ lấy kết quả tóm tắt từ Agent con mà không bị lẫn lộn lịch sử chat chi tiết của Agent con.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng khởi tạo lồng ghép Agent con thành Tool trong [traders.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/traders.py):
1. **Input:** Gọi hàm `get_researcher_tool(researcher_mcp_servers, model_name)`.
2. **Processing steps:**
   - Hàm khởi tạo đối tượng `Agent` con mang tên "Researcher" với instructions của nhà nghiên cứu và 3 server công cụ.
   - Hàm gọi phương thức `.as_tool(...)` trên đối tượng agent này để nhận về một đối tượng `Tool` của SDK.
   - Khởi tạo Agent `Trader` (Warren) truyền đối tượng `Tool` này vào danh sách đối số `tools=[...]` của constructor.
3. **Output:** Agent Trader sẵn sàng hoạt động với công cụ "Researcher" trong tay.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Concurrency conflict prevention - ngăn chặn xung đột đồng thời`
  - **Purpose - mục đích:** Tránh lỗi ghi đè dữ liệu khi nhiều Agent chạy song song cùng lúc can thiệp vào một file.
  - **When to use - dùng khi nào:** Khi thiết kế bộ nhớ dài hạn (Memory) cho hệ thống đa Agent (Multi-Agent).
  - **Trade-off - đánh đổi:** Dùng LibSQL ổn định và chuyên nghiệp hơn, tuy nhiên lập trình viên không thể đọc trực tiếp bằng mắt thường như file text JSON thông thường mà phải dùng trình quản lý DB SQLite để xem dữ liệu.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [mcp_servers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/mcp_servers.py), [traders.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/traders.py) (phần as_tool) và [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/4_lab4.ipynb) (Cell 8-11).
- **Purpose - mục đích:** Liên kết các server Stdio và bọc Researcher thành công cụ của Trader.
- **Key logic - logic chính:**
  - Dùng `AsyncExitStack` để nạp đồng thời toàn bộ các ngữ cảnh Stdio.
  - Gọi `researcher.as_tool` để biến Agent thành công cụ.
- **Important lines / functions:**
  - `mcp-memory-libsql`: Gói npx chạy memory SQL.
  - `researcher.as_tool()`: Biến agent thành công cụ.
  - `AsyncExitStack()`: Quản lý đa ngữ cảnh async.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 51-58 (mcp_servers.py):** Khởi tạo bộ nhớ LibSQL tách biệt theo tên Agent:
    ```python
    memory = MCPServerStdio(
        {
            "command": "npx",
            "args": ["-y", "mcp-memory-libsql"],
            # Tạo đường dẫn file db riêng biệt (ví dụ: memory/warren.db) để tránh xung đột ghi đè
            "env": {"LIBSQL_URL": f"file:./memory/{name}.db"},
        },
        client_session_timeout_seconds=TIMEOUT,
    )
    ```
  - **Dòng 61-63 (traders.py):** Đóng gói Researcher thành công cụ:
    ```python
    async def get_researcher_tool(mcp_servers, model_name) -> Tool:
        # Khởi tạo Agent con Researcher
        researcher = await get_researcher(mcp_servers, model_name)
        # Bọc nó thành Tool của SDK, chỉ định mô tả công dụng cho Agent cha hiểu
        return researcher.as_tool(tool_name="Researcher", tool_description=research_tool())
    ```
  - **Dòng 220-225 (Jupyter Notebook Cell 10):** Chạy thử nghiệm độc lập Researcher:
    ```python
    # Sử dụng AsyncExitStack để mở song song cả 3 server của Researcher
    async with AsyncExitStack() as stack:
        servers = [await stack.enter_async_context(server) for server in researcher_mcp_servers("Warren")]
        researcher = await get_researcher(servers, "gpt-5.4-mini")
        with trace("Researcher"):
            result = await Runner.run(researcher, "What's the latest news on Amazon?", max_turns=30)
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Hệ thống bị crash hoặc mất mát dữ liệu bộ nhớ khi nhiều Agent chạy song song.
  - **Root cause - nguyên nhân gốc rễ:** Sử dụng tệp tin JSON thô cho bộ nhớ dài hạn, khi nhiều luồng tiến trình (process) cố gắng mở, đọc, sửa đổi và ghi đè cùng lúc lên một file vật lý duy nhất.
  - **Symptom - triệu chứng:** Xuất hiện lỗi ghi đè dữ liệu hoặc lỗi khóa tệp (file lock / access denied).
  - **Fix / prevention - cách sửa/phòng tránh:** Sử dụng gói `mcp-memory-libsql` để ghi vào các file SQLite chuyên biệt phân tách theo tên từng Agent (`{name}.db`).

## 11. Knowledge Extension - Kiến thức mở rộng
- **LibSQL vs SQLite:** LibSQL là một bản phân nhánh (fork) mã nguồn mở của SQLite được tối ưu hóa cho môi trường đám mây và biên (edge computing). Nó hỗ trợ kết nối từ xa qua HTTP và các cơ chế nhân bản (replication) giúp dữ liệu bộ nhớ của Agent có thể đồng bộ hóa dễ dàng lên đám mây khi dự án mở rộng quy mô.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Cấu hình Prompts lưu trong `templates.py`; máy chủ MCP lưu trong `mcp_servers.py`.
2. `mcp-memory-libsql` giải quyết bài toán ghi đồng thời tốt hơn tệp JSON thô.
3. Tham số `LIBSQL_URL` chỉ định file database vật lý cục bộ dạng `file:./memory/{name}.db`.
4. Phương thức `as_tool()` của SDK dùng để biến một Agent thành một công cụ.
5. `AsyncExitStack` là giải pháp tốt nhất trong Python để mở nhiều context manager bất tuần tự cùng lúc.

### Self-check questions - câu hỏi tự kiểm tra
1. Tại sao việc chia nhỏ Prompts và Servers vào các tệp tin độc lập lại quan trọng trong dự án chuyên nghiệp?
2. Hãy chỉ ra cú pháp vá lỗi đồng thời bộ nhớ dài hạn bằng LibSQL?
3. Đọc dữ liệu từ file database `.db` của LibSQL như thế nào?
4. Sự khác nhau giữa việc gọi Agent con làm Tool và chuyển tiếp hội thoại (handoff) là gì?
5. Tác dụng của lớp `AsyncExitStack` trong Python là gì?

### Flashcards
- **Q:** Gói npx nào được dùng để nâng cấp bộ nhớ dài hạn trong capstone?
  **A:** `mcp-memory-libsql`.
- **Q:** Phương thức nào biến một Agent thành một công cụ trong SDK?
  **A:** `agent.as_tool()`.
- **Q:** Tại sao mỗi trader lại cần một database bộ nhớ riêng?
  **A:** Để tránh rò rỉ thông tin nghiên cứu và làm đồng quy (hội tụ) các chiến lược cạnh tranh giữa các trader.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 139. Day 4 - Orchestrate the Trading Floor and Launch the Gradio Dashboard

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 5-6)
- Code: đã dùng (Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/4_lab4.ipynb#L303-L362) Cell 12-14; Python files: [trading_floor.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/trading_floor.py), [tracers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/tracers.py), [database.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/database.py))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code khớp hoàn toàn với kịch bản chạy trong transcript và trace.

## 2. Executive Summary - Tóm tắt cốt lõi
- Xây dựng luồng điều phối sàn giao dịch hoàn chỉnh trong [trading_floor.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/trading_floor.py) sử dụng kỹ thuật điều phối bằng code (Python workflow).
- Vận hành song song cả 4 Trader Agent bằng cơ chế lập trình bất tuần tự của Python:
  - `await asyncio.gather(*[trader.run() for trader in traders])`
- Giới thiệu các biến cấu hình quan trọng trong tệp tin `.env` để kiểm soát sàn giao dịch:
  - `RUN_EVERY_N_MINUTES`: Khoảng thời gian chu kỳ chạy của sàn (mặc định là 60 phút).
  - `RUN_EVEN_WHEN_MARKET_IS_CLOSED`: Cho phép chạy cả khi thị trường chứng khoán Mỹ đóng cửa (cuối tuần) phục vụ mục đích kiểm thử (mặc định là False).
  - `USE_MANY_MODELS`: Cho phép phân bổ các mô hình AI khác nhau cho 4 trader (Warren dùng `gpt-5.5`, George dùng `deepseek-v4-flash`, Ray dùng `gemini-3.5-flash`, Cathie dùng `grok-4.3`) thay vì tất cả dùng chung một mô hình (mặc định là False - dùng chung `gpt-4o-mini` hoặc `gpt-5.4-mini`).
- **Xây dựng giải pháp giám sát (Observability):**
  - Viết lớp giám sát tùy chỉnh `LogTracer` kế thừa từ `TracingProcessor` của SDK để đánh chặn các sự kiện trace/span của Agent.
  - Ghi nhận chi tiết hoạt động của từng Agent (gồm suy nghĩ, gọi công cụ, kết quả) vào bảng `logs` của cơ sở dữ liệu SQLite cục bộ `accounts.db`.
- **Khởi chạy giao diện giám sát:**
  - Khởi chạy ứng dụng Gradio dashboard thông qua câu lệnh: `uv run app.py` (nằm trong thư mục `demo`).
  - Giao diện hiển thị biểu đồ hiệu năng tài sản, danh mục sở hữu cổ phiếu, lịch sử giao dịch và vết chạy thời gian thực của 4 trader.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cách thức vận hành đồng thời các Agent bằng `asyncio.gather`.
  - Nắm được các tham số môi trường kiểm soát chu kỳ chạy và hoán đổi mô hình của sàn giao dịch.
  - Hiểu nguyên lý hoạt động của cơ chế ghi vết (tracing) và giám sát (observability) thông qua SQLite DB.
- **Practical goals - mục tiêu thực hành:**
  - Khởi chạy thành công Gradio dashboard bằng lệnh `uv run app.py`.
  - Khởi chạy thành công công cụ lập lịch sàn giao dịch bằng lệnh `uv run -m backend.trading_floor`.
  - Quan sát được các đồ thị tài sản thay đổi trên giao diện UI.
- **What learner should be able to explain - người học cần giải thích được:**
  - Cách thức `LogTracer` trích xuất tên Agent từ `trace_id` để ghi log chính xác.
  - Tại sao cần khống chế chu kỳ chạy của sàn giao dịch trong sản xuất.

## 4. Previous Context - Liên hệ với bài trước
- Đây là bài học lắp ráp và tích hợp giao diện hoàn chỉnh cho dự án tốt nghiệp, kết nối toàn bộ logic Agent đã viết ở bài 138 lên một dashboard trực quan.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `asyncio.gather`
  - **Meaning - nghĩa:** Hàm trong thư viện bất tuần tự của Python cho phép khởi chạy song song nhiều tác vụ đồng thời và chờ đợi cho đến khi tất cả hoàn thành.
  - **Why it matters - vì sao quan trọng:** Giúp vận hành sàn giao dịch hiệu quả, 4 trader có thể đồng thời đi nghiên cứu và thực hiện lệnh mua bán mà không cần chờ đợi nhau.
- **Term - thuật ngữ:** `TracingProcessor`
  - **Meaning - nghĩa:** Lớp giao diện của OpenAI Agents SDK cung cấp các hook (điểm đánh chặn) cho phép lập trình viên chèn thêm logic xử lý khi một trace hoặc span bắt đầu/kết thúc.
  - **Why it matters - vì sao quan trọng:** Là công cụ đắc lực để xây dựng các giải pháp giám sát (observability) và đẩy log hoạt động của Agent ra bên ngoài (UI/DB).
- **Term - thuật ngữ:** `Gradio dashboard`
  - **Meaning - nghĩa:** Khung phát triển ứng dụng web nhanh dùng để tạo bản demo giao diện trực quan cho các mô hình AI và Agent.
  - **Why it matters - vì sao quan trọng:** Giúp lập trình viên dễ dàng quan sát, kiểm thử và trình diễn sản phẩm Agent cho khách hàng mà không cần viết code frontend phức tạp.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình ghi vết và cập nhật Gradio Dashboard của Agent:
1. **Input:** Agent bắt đầu một hành động (ví dụ: Warren gọi công cụ `buy_shares`).
2. **Processing steps:**
   - OpenAI Agents SDK kích hoạt hook `on_span_start` trong lớp `LogTracer`.
   - `LogTracer` phân tích `trace_id` dạng `trace_warren0...` để lấy ra tên đối tượng "warren".
   - `LogTracer` gọi hàm `write_log` trong [database.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/database.py) để chèn dòng trạng thái: "Warren - tool - Started buy_shares" vào bảng `logs`.
   - Gradio Dashboard định kỳ truy vấn bảng `logs` và bảng `accounts` trong tệp `accounts.db`.
3. **Output:** Giao diện Dashboard cập nhật dòng chữ nhật ký hoạt động và vẽ lại biểu đồ tài sản của Warren.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Database-driven UI updates - cập nhật UI dựa trên cơ sở dữ liệu`
  - **Purpose - mục đích:** Tách biệt hoàn toàn (decoupling) giữa logic xử lý Agent ở backend và logic hiển thị ở frontend.
  - **When to use - dùng khi nào:** Khi xây dựng các hệ thống dashboard giám sát Agent đa nhiệm chạy ngầm.
  - **Trade-off - đánh đổi:** Giúp backend và frontend chạy độc lập trên các tiến trình riêng biệt, tuy nhiên đòi hỏi thiết lập cơ sở dữ liệu trung gian (SQLite) và có độ trễ cập nhật nhỏ (polling interval).

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [trading_floor.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/trading_floor.py), [tracers.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/tracers.py), [database.py](file:///G:/AIAgent_t7_2026/agents/6_mcp/backend/database.py) và [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/4_lab4.ipynb) (Cell 12-14).
- **Purpose - mục đích:** Lập lịch sàn giao dịch, ghi log hoạt động của Agent vào DB và chạy dashboard.
- **Key logic - logic chính:**
  - `asyncio.gather` khởi tạo song song 4 trader.
  - `LogTracer` ghi nhận span start/end ghi vào sqlite3 `accounts.db`.
- **Important lines / functions:**
  - `add_trace_processor(LogTracer())`: Đăng ký bộ thu vết vào SDK.
  - `asyncio.gather(*[trader.run() for trader in traders])`: Chạy song song.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 41-49 (trading_floor.py):** Vòng lặp scheduler chạy sàn giao dịch:
    ```python
    async def run_every_n_minutes():
        # Đăng ký bộ xử lý vết LogTracer để ghi log hoạt động vào DB
        add_trace_processor(LogTracer())
        # Khởi tạo danh sách 4 trader
        traders = create_traders()
        while True:
            # Kiểm tra xem có cấu hình chạy cuối tuần hoặc nếu sàn giao dịch đang mở cửa
            if RUN_EVEN_WHEN_MARKET_IS_CLOSED or is_market_open():
                # Chạy song song cả 4 trader đồng thời
                await asyncio.gather(*[trader.run() for trader in traders])
            else:
                print("Market is closed, skipping run")
            # Ngủ chờ chu kỳ tiếp theo
            await asyncio.sleep(RUN_EVERY_N_MINUTES * 60)
    ```
  - **Dòng 20-31 (tracers.py):** Lọc tìm tên Agent từ trace_id:
    ```python
    class LogTracer(TracingProcessor):
        def get_name(self, trace_or_span: Trace | Span) -> str | None:
            # Lấy trace_id (được sinh ra bằng hàm make_trace_id ở traders.py)
            trace_id = trace_or_span.trace_id
            # Tách chuỗi theo dấu gạch dưới
            name = trace_id.split("_")[1]
            if '0' in name:
                # Lấy phần tên đứng trước chữ số '0' làm định danh (ví dụ: warren)
                return name.split("0")[0]
            else:
                return None
    ```
  - **Dòng 13-23 (database.py):** Khởi tạo cấu trúc bảng SQLite:
    ```python
    with sqlite3.connect(DB) as conn:
        cursor = conn.cursor()
        # Bảng lưu trữ trạng thái tài khoản serialized JSON
        cursor.execute('CREATE TABLE IF NOT EXISTS accounts (name TEXT PRIMARY KEY, account TEXT)')
        # Bảng lưu trữ vết hoạt động
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS logs (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT,
                datetime DATETIME,
                type TEXT,
                message TEXT
            )
        ''')
        conn.commit()
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù`.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Sàn giao dịch không hoạt động và báo dòng chữ "Market is closed, skipping run" trong console.
  - **Root cause - nguyên nhân gốc rễ:** Đang chạy chương trình vào ngày cuối tuần (thứ Bảy/Chủ Nhật) khi thị trường tài chính Mỹ đóng cửa, trong khi tham số cấu hình chạy cuối tuần đang tắt.
  - **Symptom - triệu chứng:** Không thấy bất kỳ giao dịch hay log hoạt động mới nào xuất hiện trên dashboard.
  - **Fix / prevention - cách sửa/phòng tránh:** Vào tệp tin cấu hình môi trường `.env`, thiết lập dòng `RUN_EVEN_WHEN_MARKET_IS_CLOSED=True` và khởi động lại backend.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Gradio vs Streamlit:** Đối với các ứng dụng prototype của Agent, Gradio có ưu thế vượt trội hơn Streamlit ở các khối tương tác (components) như Chatbot và hiển thị bảng biểu động thời gian thực (Dataframe/Markdown log streaming). Nó cho phép thiết lập các hàm cập nhật định kỳ (every parameter) để tự động làm mới giao diện mà không cần reload toàn bộ trang.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. `trading_floor.py` là tiến trình backend lập lịch chạy sàn giao dịch.
2. `asyncio.gather` giúp chạy song song 4 trader cùng lúc.
3. Tham số `USE_MANY_MODELS` cho phép chỉ định mô hình riêng cho từng trader.
4. Lớp `LogTracer` kế thừa từ `TracingProcessor` để ghi vết hoạt động vào SQLite.
5. Lệnh chạy dashboard Gradio là `uv run app.py` trong thư mục `demo`.

### Self-check questions - câu hỏi tự kiểm tra
1. Hãy trình bày hoạt động lập lịch của sàn giao dịch trong `trading_floor.py`?
2. Có những biến cấu hình môi trường nào điều khiển hoạt động của sàn?
3. Cách thức `LogTracer` nhận diện và phân cấp log cho từng Trader?
4. Gradio Dashboard lấy dữ liệu từ đâu để vẽ đồ thị hiệu năng?
5. Làm thế nào để dừng hoạt động của sàn giao dịch để tránh cạn tiền API?

### Flashcards
- **Q:** Lệnh nào dùng để khởi động backend lập lịch sàn giao dịch?
  **A:** `uv run -m backend.trading_floor` (chạy từ thư mục gốc dự án).
- **Q:** SQLite database dùng chung cho dự án tên là gì?
  **A:** `accounts.db`.
- **Q:** Nhiệm vụ của lớp `LogTracer` là gì?
  **A:** Đánh chặn các span bắt đầu và kết thúc của Agent để ghi nhận nhật ký hoạt động (tool call, thought) vào cơ sở dữ liệu SQLite.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.
