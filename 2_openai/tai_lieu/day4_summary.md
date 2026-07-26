# 48. Day 4 - Plan a Deep Research AI Agent with the OpenAI Agents SDK

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`48. Day 4 - Plan a Deep Research AI Agent with the OpenAI Agents SDK.txt`)
- Slide: Đã dùng (`FINAL Agents W2D4.pdf` - Trang 2, 3)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`, `day3_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các khái niệm tổng quan về ca sử dụng Deep Research và phân rã kiến trúc multi-agent đồng bộ hoàn toàn.

## 2. Executive Summary - Tóm tắt cốt lõi
- Deep Research (Nghiên cứu chuyên sâu) là một trong những ca sử dụng kinh điển và giá trị nhất của AI Agent, thực hiện tìm kiếm đa bước qua Internet để tổng hợp thông tin và viết báo cáo chi tiết.
- Chiến lược thiết kế: Lựa chọn phương án điều phối bằng Code (Orchestration by Code) để đảm bảo độ tin cậy, chắc chắn và tính deterministic (hướng xác định) tối đa cho quy trình chạy thực tế, tránh các lỗi đi lạc luồng của LLM Orchestration.
- Kiến trúc hệ thống phân rã thành 4 Agent con chuyên biệt:
  1. Search Agent: Thực hiện tìm kiếm web và tóm tắt kết quả.
  2. Planner Agent: Phân tích yêu cầu và lên kế hoạch N truy vấn tìm kiếm khác nhau.
  3. Writer Agent: Tổng hợp kết quả tìm kiếm để viết báo cáo Markdown chi tiết.
  4. Emailer Agent: Soạn thảo và gửi email HTML kết quả báo cáo.
- Luồng điều khiển: Tương ứng với 4 hàm Python gọi `Runner.run()` riêng biệt nối tiếp nhau, lấy đầu ra của bước trước làm đầu vào của bước sau.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ khái niệm và cấu trúc của một Deep Research Agent.
  - Phân tích sự phù hợp của Orchestration by Code cho các tác vụ dạng pipeline tuần tự.
- Practical goals - mục tiêu thực hành:
  - Biết cách phân rã một bài toán nghiệp vụ phức tạp thành các tác nhân con chuyên biệt.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao điều phối bằng Code lại được ưu tiên cho các hệ thống production cần độ tin cậy cao.

## 4. Previous Context - Liên hệ với bài trước
- Hiện thực hóa lý thuyết so sánh giữa điều phối bằng Code và điều phối bằng LLM ở bài 40 để áp dụng vào xây dựng dự án Deep Research thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Deep Research AI Agent
  - Meaning - nghĩa: Tác nhân AI có khả năng nhận một chủ đề nghiên cứu mở, tự động lập kế hoạch tìm kiếm thông tin, truy cập internet thu thập dữ liệu và tổng hợp thành báo cáo hoàn chỉnh.
  - Why it matters - vì sao quan trọng: Tự động hóa hoàn toàn các công việc bàn giấy, nghiên cứu thị trường, phân tích dữ liệu tốn nhiều thời gian của con người.
  - Relationship - liên hệ với khái niệm khác: Sử dụng cấu trúc phối hợp 4 agent con (Search, Planner, Writer, Emailer).

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Không có pipeline rõ ràng trong tài liệu nguồn. Thay vào đó là thiết kế luồng chạy tổng quát:
1. Nhận yêu cầu nghiên cứu của người dùng -> chuyển cho Planner Agent.
2. Planner Agent lập kế hoạch tìm kiếm -> Trả về danh sách N truy vấn.
3. Chạy song song N truy vấn thông qua Search Agent -> Thu thập N bản tóm tắt kết quả.
4. Gửi N tóm tắt cho Writer Agent -> Sinh báo cáo Markdown chi tiết.
5. Gửi báo cáo cho Emailer Agent -> Đóng gói và gửi email HTML cho người dùng.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Orchestration by Code for Pipeline Workflows
  - Purpose - mục đích: Sử dụng mã nguồn Python để kiểm soát tuyệt đối từng bước chuyển tiếp dữ liệu giữa các agent.
  - When to use - dùng khi nào: Khi quy trình nghiệp vụ có các bước cố định, cần độ chính xác cao và không được phép sai sót.
  - Trade-off - đánh đổi: Code Python sẽ dài và Laborious (tốn công sức viết) hơn so với việc để LLM tự quyết định luồng chạy.
  - Common mistake - lỗi dễ gặp: Lạm dụng LLM Orchestration cho các quy trình tuần tự đơn giản khiến hệ thống chạy không ổn định.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Orchestration by Code
  - Pros: Rất Predictable (dễ dự đoán), deterministic (hướng xác định), dễ gỡ lỗi, kiểm soát luồng chạy của ứng dụng một cách tuyệt đối.
  - Cons: Kém linh hoạt khi gặp các kịch bản động cần thay đổi kế hoạch liên tục.
  - When to choose: Lựa chọn hàng đầu cho các hệ thống doanh nghiệp thực tế sản xuất.
- Option: Orchestration by LLM
  - Pros: Mang tính Autonomous (tự trị) cao, có khả năng tự lập kế hoạch hành động linh hoạt dựa trên ngữ cảnh thực tế.
  - Cons: Kém ổn định, khó kiểm soát hành vi, dễ bị lặp vô hạn và tốn kém tài nguyên.
  - When to choose: Các ứng dụng mang tính thử nghiệm, nghiên cứu, hoặc trợ lý ảo đa năng cần sự linh hoạt lớn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Agent lập kế hoạch bị lặp từ khóa tìm kiếm hoặc bỏ sót các góc nhìn quan trọng của câu hỏi.
  - Root cause: Planner Agent được viết với prompt quá chung chung và không giới hạn số lượng từ khóa.
  - Fix / prevention: Chỉ định rõ số lượng từ khóa cần sinh trong prompt (ví dụ: "Output N terms to query for") và hướng dẫn Planner phân tách câu hỏi thành các khía cạnh độc lập.

## 11. Knowledge Extension - Kiến thức mở rộng
- Không có.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Deep Research AI Agent là tác nhân tự động lập kế hoạch và tìm kiếm web để viết báo cáo.
2. Kiến trúc tối ưu gồm 4 agent chuyên biệt: Search, Planner, Writer, Emailer.
3. Sử dụng điều phối bằng Code để đảm bảo độ tin cậy tối đa cho luồng chạy.

### Self-check questions
1. Tại sao kiến trúc Deep Research lại cần tách biệt Planner Agent và Writer Agent?
2. So sánh tính ổn định của Deep Research điều phối bằng code và điều phối bằng LLM?

### Flashcards
- Q: 4 Agent con trong hệ thống Deep Research?
  - A: Search Agent (tìm kiếm), Planner Agent (lên kế hoạch), Writer Agent (viết báo cáo), Emailer Agent (gửi email).

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 49. Day 4 - Build a Web Search Agent with OpenAI Agents SDK Hosted Tools

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`49. Day 4 - Build a Web Search Agent with OpenAI Agents SDK Hosted Tools.txt`)
- Slide: Đã dùng (`FINAL Agents W2D4.pdf` - Trang 3)
- Code: Đã dùng (`4_lab4.ipynb` - lines 93 đến 168)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`, `day3_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các phân tích chi phí và cách khai báo `WebSearchTool` được đồng bộ.

## 2. Executive Summary - Tóm tắt cốt lõi
- OpenAI Hosted Tools là tập hợp các công cụ chạy trên hạ tầng cloud do OpenAI quản lý và cung cấp trực tiếp cho SDK (ví dụ: `WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool`, `HostedMCPTool`, `ImageGenerationTool`).
- Phân tích trade-offs của Hosted Tools:
  - **Ưu điểm**: Rất tiện lợi cho việc phát triển nhanh (prototyping), không cần tự viết code triển khai tool hay quản lý máy chủ.
  - **Nhược điểm**: Chi phí cực kỳ đắt (ví dụ: `WebSearchTool` tốn 1 cent mỗi cuộc gọi tìm kiếm) và bị khóa chặt vào hệ sinh thái của OpenAI (vendor lock-in), không thể chuyển đổi sang LLM ngoài như Gemini.
- Cấu hình Search Agent sử dụng `WebSearchTool` kết hợp `ModelSettings(tool_choice="required")` để ép buộc Agent gọi công cụ tìm kiếm trên web.
- Tracing cho thấy Hosted Tools được tích hợp sâu vào cuộc gọi completions của OpenAI API nên không hiển thị dưới dạng tool call độc lập giống như các công cụ tự viết.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm được định nghĩa và các loại OpenAI Hosted Tools.
  - Hiểu rõ nhược điểm chi phí và vendor lock-in của hosted tools.
- Practical goals - mục tiêu thực hành:
  - Khởi tạo Search Agent sử dụng `WebSearchTool()`.
  - Cấu hình bắt buộc gọi tool qua `tool_choice="required"`.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao hosted tools chỉ thích hợp cho việc làm prototype và không khuyến nghị cho production thực tế.

## 4. Previous Context - Liên hệ với bài trước
- Áp dụng kỹ thuật ép buộc gọi công cụ bằng `tool_choice` ở bài 41 vào việc thiết lập tác nhân tìm kiếm web.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: OpenAI Hosted Tools
  - Meaning - nghĩa: Các công cụ do OpenAI xây dựng sẵn và chạy trực tiếp trên máy chủ cloud của họ, lập trình viên có thể tích hợp ngay vào Agent qua SDK mà không cần code logic.
  - Why it matters - vì sao quan trọng: Giúp rút ngắn thời gian làm prototype sản phẩm agent.
  - Relationship - liên hệ với khái niệm khác: Gồm `WebSearchTool`, `FileSearchTool`, `CodeInterpreterTool`, v.v.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng thực thi tìm kiếm web:
1. Nhận từ khóa tìm kiếm (search term) và lý do tìm kiếm từ Planner.
2. Agent phân tích câu lệnh -> Gọi `WebSearchTool` thực hiện tìm kiếm internet.
3. WebSearchTool trả về danh sách kết quả kèm links.
4. Agent đọc kết quả, viết bản tóm tắt ngắn gọn dưới 300 từ (2-3 đoạn văn) và trả về cho code.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Hosted Tool Integration
  - Purpose - mục đích: Sử dụng các công cụ cloud của OpenAI để thực hiện các tác vụ phức tạp (như tìm kiếm web) mà không cần tự code.
  - When to use - dùng khi nào: Giai đoạn phát triển thử nghiệm nhanh (prototyping).
  - Trade-off - đánh đổi: Sự nhanh gọn đổi lấy chi phí sử dụng cao và sự ràng buộc nhà cung cấp (vendor lock-in).
  - Common mistake - lỗi dễ gặp: Lạm dụng hosted tools cho hệ thống lớn chạy thực tế gây bùng nổ chi phí API.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/4_lab4.ipynb#L130-157)
- Purpose - mục đích: Khởi tạo Search Agent và thực thi tìm kiếm web.
- Key logic - logic chính:
  - Dòng 137: Khai báo `settings = ModelSettings(tool_choice="required")` và danh sách `tools = [WebSearchTool()]`.
  - Dòng 147: Khởi tạo `search_agent` truyền danh sách tools và settings.
  - Dòng 156: Chạy `Runner.run` thực hiện tìm kiếm.
- Important lines / functions:
  - `WebSearchTool()` (Dòng 138)
  - `ModelSettings(tool_choice="required")` (Dòng 137)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Cấu hình bắt buộc Agent phải gọi công cụ tìm kiếm
  settings = ModelSettings(tool_choice="required")
  # Sử dụng công cụ tìm kiếm web có sẵn của OpenAI
  tools = [WebSearchTool()]
  
  # Khởi tạo tác nhân tìm kiếm
  search_agent = Agent(
      name="Search Agent", 
      instructions=INSTRUCTIONS, 
      tools=tools, 
      model=MODEL_NAME, 
      model_settings=settings
  )
  # Chạy tìm kiếm thô cho từ khóa
  result = await Runner.run(search_agent, task)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng OpenAI Hosted WebSearchTool
  - Pros: Cực kỳ nhanh gọn, không cần tự code logic tìm kiếm hay đăng ký API bên thứ ba.
  - Cons: Chi phí rất đắt (1 cent/call), bị lock-in vào mô hình OpenAI.
  - When to choose: Làm prototype thử nghiệm nhanh.
- Option: Tự viết Custom Search Tool (ví dụ qua DuckDuckGo hoặc Tavily API)
  - Pros: Chi phí cực kỳ rẻ hoặc miễn phí, chạy được trên mọi mô hình LLM ngoài (Gemini/Llama).
  - Cons: Phải tự code đăng ký API và xử lý kết quả trả về.
  - When to choose: Bắt buộc cho môi trường chạy thực tế (production).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi không sử dụng được `WebSearchTool` khi chuyển sang chạy bằng mô hình Gemini hoặc Kimi.
  - Root cause: Hosted Tools của OpenAI chỉ hoạt động được khi sử dụng API và mô hình của chính OpenAI.
  - Fix / prevention: Phải đổi sang dùng custom search tool tự viết khi cấu hình Agent chạy bằng LLM ngoài.

## 11. Knowledge Extension - Kiến thức mở rộng
- Giá của các hosted tools được OpenAI cập nhật trong trang Pricing của tài liệu nhà phát triển. `WebSearchTool` hiện tại có giá 1 cent cho mỗi truy vấn tìm kiếm thô.

## 12. Study Pack - Gói ôn tập
### Must remember
1. OpenAI Hosted Tools chạy trực tiếp trên máy chủ cloud của OpenAI.
2. `WebSearchTool` có giá 1 cent mỗi lượt gọi.
3. Sử dụng hosted tools gây lock-in vào hệ sinh thái của OpenAI.
4. Custom tool là phương án bắt buộc cho production và LLM ngoài.

### Self-check questions
1. Kể tên 3 hosted tools phổ biến của OpenAI?
2. Tại sao hosted tools lại không thể chạy cùng mô hình Gemini?

### Flashcards
- Q: Tên công cụ chạy code cô lập trên cloud của OpenAI?
  - A: `CodeInterpreterTool`.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 50. Day 4 - Build Planner, Writer and Email Agents with Structured Outputs

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`50. Day 4 - Build Planner, Writer and Email Agents with Structured Outputs.txt`)
- Slide: Đã dùng (`FINAL Agents W2D4.pdf` - Trang 3)
- Code: Đã dùng (`4_lab4.ipynb` - lines 189 đến 317)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`, `day3_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các giải thích về quy tắc thứ tự sinh của Pydantic được minh chứng rõ trong code.

## 2. Executive Summary - Tóm tắt cốt lõi
- Xây dựng 3 tác nhân Planner Agent, Writer Agent, và Emailer Agent bằng cách sử dụng Structured Outputs (kết quả đầu ra có cấu trúc).
- Khái niệm kỹ thuật **Rationale-before-Query** (Lập luận trước truy vấn) trong thiết kế Pydantic class:
  - Khi định nghĩa cấu trúc dữ liệu, bắt buộc phải đặt thuộc tính giải thích lý do (`reason`) trước thuộc tính từ khóa tìm kiếm (`query`).
  - Do LLM sinh token theo dạng tuần tự từ trái sang phải, việc bắt buộc LLM viết lý do trước sẽ ép mô hình phải suy nghĩ, phân tích lập luận trước khi đưa ra từ khóa, giúp chất lượng từ khóa tìm kiếm được cải thiện rõ rệt.
  - Nếu đặt ngược lại (từ khóa trước, lý do sau), mô hình sẽ chọn từ khóa bừa bãi rồi tìm lý do hợp thức hóa sau (justification after the fact), cho kết quả rất tệ.
- Định nghĩa 3 Pydantic class:
  - `WebSearchItem` (reason, query) đại diện cho một tác vụ tìm kiếm.
  - `WebSearchPlan` (searches: list[WebSearchItem]) đại diện cho kế hoạch tìm kiếm.
  - `ReportData` (short_summary, markdown_report, follow_up_questions) đại diện cho cấu trúc báo cáo.
- Emailer Agent sử dụng công cụ cục bộ `send_email_tool` để gửi email HTML hoặc push tin nhắn làm dự phòng.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động của kỹ thuật Rationale-before-Query.
  - Nắm vững cấu trúc lồng nhau trong Pydantic (list of objects).
- Practical goals - mục tiêu thực hành:
  - Thiết kế các lớp Pydantic đúng thứ tự thuộc tính để định hướng tư duy cho LLM.
  - Khởi tạo Planner Agent, Writer Agent và Emailer Agent với cấu hình `output_type`.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao thứ tự khai báo thuộc tính trong Pydantic class lại ảnh hưởng trực tiếp tới chất lượng suy luận của LLM.

## 4. Previous Context - Liên hệ với bài trước
- Nâng cấp kỹ thuật Structured Outputs đơn giản ở bài 45 lên các cấu trúc dữ liệu lồng nhau phức tạp (list các đối tượng) để lập kế hoạch nghiên cứu.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Rationale-before-Query Design
  - Meaning - nghĩa: Phương pháp thiết kế thuộc tính Pydantic đặt phần lý giải lập luận xuất hiện trước phần kết quả hành động.
  - Why it matters - vì sao quan trọng: Tận dụng cơ chế sinh token tuần tự của LLM để ép mô hình suy nghĩ chín chắn trước khi đưa ra quyết định hành động.
  - Relationship - liên hệ với khái niệm khác: Tương đương với kỹ thuật Chain-of-Thought trong prompting.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình lập kế hoạch của Planner:
1. Nhận câu hỏi nghiên cứu của người dùng.
2. Phân tích nội dung -> Tạo ra danh sách `searches` dạng Pydantic object.
3. Cho từng phần tử trong danh sách:
   - LLM viết lý do tại sao cần tìm kiếm chủ đề này (`reason`).
   - Dựa trên lý do đó, LLM sinh ra từ khóa tìm kiếm chính xác (`query`).
4. Trả về kế hoạch hoàn chỉnh cho code Python xử lý.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Pydantic Ordering for LLM Reasoning
  - Purpose - mục đích: Ép buộc LLM thực hiện suy luận trước khi hành động thông qua cấu trúc JSON Schema.
  - When to use - dùng khi nào: Khi thiết kế bất kỳ Pydantic class nào làm Structured Output cho Agent đưa ra quyết định hoặc từ khóa.
  - Trade-off - đánh đổi: Làm tăng số lượng token đầu ra cần sinh (tăng chi phí và thời gian chạy).
  - Common mistake - lỗi dễ gặp: Khai báo thuộc tính hành động (`query`/`action`) trước thuộc tính suy luận (`reason`/`thought`).

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/4_lab4.ipynb#L189-263)
- Purpose - mục đích: Định nghĩa cấu trúc dữ liệu kế hoạch tìm kiếm và khởi tạo Planner Agent, Writer Agent.
- Key logic - logic chính:
  - Dòng 189: Khai báo class `WebSearchItem` đặt thuộc tính `reason` trước thuộc tính `query`.
  - Dòng 194: Khai báo class `WebSearchPlan` chứa list của `WebSearchItem`.
  - Dòng 220: Tạo `planner_agent` với `output_type=WebSearchPlan`.
  - Dòng 256: Định nghĩa class `ReportData` cho báo cáo cuối cùng.
  - Dòng 262: Tạo `writer_agent` với `output_type=ReportData`.
- Important lines / functions:
  - `reason: str = Field(...)` đặt trước `query: str = Field(...)` (Dòng 190, 191)
  - `output_type=WebSearchPlan` (Dòng 220)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Định nghĩa phần tử tìm kiếm đơn lẻ
  class WebSearchItem(BaseModel):
      # Bắt buộc khai báo reason trước query để LLM viết lý do trước khi sinh từ khóa
      reason: str = Field(description="Your reasoning for why this search is important to the query.")
      query: str = Field(description="The search term to use for the web search.")
  
  # Định nghĩa kế hoạch tìm kiếm chứa danh sách các phần tử
  class WebSearchPlan(BaseModel):
      searches: list[WebSearchItem] = Field(description="A list of web searches to perform to best answer the query.")
      
  # Khởi tạo Planner Agent
  planner_agent = Agent(
      name="Planner Agent", 
      instructions=INSTRUCTIONS, 
      model=MODEL_NAME, 
      output_type=WebSearchPlan
  )
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Thiết kế Rationale-before-Query
  - Pros: Chất lượng từ khóa tìm kiếm cực kỳ cao và bám sát mục tiêu.
  - Cons: Tốn thêm token đầu ra để sinh chuỗi lý do giải thích.
  - When to choose: Khuyến nghị cho tất cả các tác vụ lập kế hoạch và lựa chọn công cụ phức tạp.
- Option: Thiết kế Query-only (chỉ lấy từ khóa)
  - Pros: Tốc độ chạy nhanh nhất, tiết kiệm token tối đa.
  - Cons: Dễ sinh ra các từ khóa tìm kiếm hời hợt, trùng lặp hoặc không hiệu quả.
  - When to choose: Các tác vụ tìm kiếm cực kỳ đơn giản và rõ ràng.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: LLM sinh ra từ khóa trước rồi mới sinh lý do, làm mất tác dụng của Chain-of-Thought.
  - Root cause: Khai báo trường `query` trước trường `reason` trong class Pydantic.
  - Fix / prevention: Luôn kiểm tra kỹ thứ tự khai báo thuộc tính trong class Pydantic từ trên xuống dưới để đảm bảo trường suy luận luôn đứng trước trường kết quả.

## 11. Knowledge Extension - Kiến thức mở rộng
- Thứ tự thuộc tính trong Pydantic class được bảo toàn chính xác khi chuyển đổi sang JSON Schema (nhờ cơ chế meta-programming của Python), giúp chỉ định đúng thứ tự xuất hiện của các trường trong prompt hệ thống được framework sinh ra.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Thứ tự khai báo thuộc tính trong Pydantic quyết định thứ tự sinh token của LLM.
2. Đặt `reason` trước `query` để ép LLM suy nghĩ trước khi chọn từ khóa tìm kiếm.
3. Structured Outputs hỗ trợ khai báo list các đối tượng lồng nhau.

### Self-check questions
1. Giải thích tại sao việc viết lý do trước lại giúp LLM sinh từ khóa tìm kiếm tốt hơn?
2. Khai báo schema lồng nhau trong Pydantic được thực hiện như thế nào?

### Flashcards
- Q: Tên kỹ thuật ép LLM viết suy nghĩ trước khi đưa ra từ khóa?
  - A: Rationale-before-Query.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 51. Day 4 - Run the Full Deep Research Agent Orchestrated by Code

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`51. Day 4 - Run the Full Deep Research Agent Orchestrated by Code.txt`)
- Slide: Đã dùng (`FINAL Agents W2D4.pdf` - Trang 3)
- Code: Đã dùng (`4_lab4.ipynb` - lines 328 đến 398)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`, `day3_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Mã nguồn Python lắp ráp và kết quả chạy so sánh giữa 5 searches và 20 searches khớp hoàn toàn.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hướng dẫn viết 4 hàm Python để lắp ráp toàn bộ quy trình điều phối bằng Code:
  1. `run_searches(query)`: Chạy planner agent lấy danh sách từ khóa, sau đó dùng `asyncio.gather` chạy song song các tác vụ tìm kiếm web để tối ưu hiệu năng.
  2. `search(item)`: Gọi search agent tìm kiếm web và trả về tóm tắt thô dưới 300 từ.
  3. `write_report(query, search_results)`: Gọi writer agent tổng hợp thông tin viết báo cáo Markdown dài (5-10 trang, trên 1000 từ).
  4. `send_report_email(report)`: Gọi email agent đóng gói báo cáo gửi email HTML.
- Chạy thử nghiệm toàn bộ luồng dưới một trace umbrella duy nhất bằng cách bọc trong `with trace("Research trace")`.
- So sánh hiệu năng và chất lượng:
  - **Cấu hình thấp (5 searches, GPT-5.4-mini)**: Tốc độ nhanh, chi phí rẻ nhưng báo cáo còn sơ sài và chứa thông tin chưa chính xác (ví dụ chọn Autogen là top framework trong khi Microsoft đã dừng phát triển).
  - **Cấu hình cao (20 searches, GPT-5.5)**: Thời gian chạy lâu hơn, chi phí đắt hơn (khoảng 22 cents) nhưng chất lượng phân tích cực kỳ sâu sắc, chính xác và chuyên nghiệp (đưa ra danh sách top framework hoàn hảo gồm LangGraph, CrewAI, Pydantic AI, v.v.).

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách lắp ráp các Agent độc lập thành một workflow điều phối bằng code.
  - Đánh giá sự khác biệt về chất lượng báo cáo dựa trên số lượng tìm kiếm và sức mạnh của model.
- Practical goals - mục tiêu thực hành:
  - Thực hành lập trình lập lịch song song bằng `asyncio.gather`.
  - Nhóm các cuộc gọi completions vào một trace chung bằng `with trace()`.
  - Cấu hình chạy thử nghiệm hệ thống với các tham số chất lượng khác nhau.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao việc tăng số lượng searches và dùng model Frontier lại làm thay đổi hoàn toàn chất lượng của Deep Research.

## 4. Previous Context - Liên hệ với bài trước
- Áp dụng kỹ thuật chạy song song bằng code ở bài 41 kết hợp Structured Outputs ở bài 45 để hoàn thành dự án Deep Research hoàn chỉnh.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Parallel Searching (Tìm kiếm song song)
  - Meaning - nghĩa: Cơ chế kích hoạt đồng thời nhiều tiến trình gọi API tìm kiếm web thay vì chạy tuần tự từng từ khóa một.
  - Why it matters - vì sao quan trọng: Giảm thiểu tối đa thời gian chờ đợi (latency) của hệ thống Deep Research xuống bằng thời gian chạy của một cuộc tìm kiếm lâu nhất.
  - Relationship - liên hệ với khái niệm khác: Thực hiện qua `asyncio.gather(*tasks)` trong Python.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi chi tiết của Deep Research điều phối bằng Code:
1. Nhận yêu cầu -> gọi `run_searches(query)`.
2. Planner sinh 5 (hoặc 20) từ khóa tìm kiếm.
3. Kích hoạt song song các coroutines `search(item)` qua `asyncio.gather`.
4. Nhận kết quả tóm tắt tìm kiếm -> Gọi `write_report()`.
5. Writer Agent sinh báo cáo định dạng `ReportData`.
6. Gọi `send_report_email(report)`.
7. Email Agent trích xuất Markdown chuyển thành HTML và gửi đi qua tool.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: asyncio.gather for API scaling
  - Purpose - mục đích: Chạy song song nhiều tác vụ tìm kiếm gọi API ngoài để tối ưu thời gian.
  - When to use - dùng khi nào: Khi có danh sách các tác vụ độc lập cần thực thi đồng thời.
  - Trade-off - đánh đổi: Dễ bị vượt quá giới hạn rate limits của nhà cung cấp API.
  - Common mistake - lỗi dễ gặp: Không unpack danh sách tác vụ bằng dấu sao `*` (ví dụ: `asyncio.gather(tasks)` thay vì `asyncio.gather(*tasks)`).

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/4_lab4.ipynb#L333-398)
- Purpose - mục đích: Lắp ráp quy trình và thực thi Showtime cho Deep Research.
- Key logic - logic chính:
  - Dòng 333: Hàm `run_searches` chạy planner và lập lịch song song các tác vụ tìm kiếm bằng `asyncio.gather(*tasks)`.
  - Dòng 344: Hàm `search` đóng gói thông tin và gọi `search_agent`.
  - Dòng 363: Hàm `write_report` tổng hợp kết quả viết báo cáo.
  - Dòng 370: Hàm `send_report_email` gửi email báo cáo.
  - Dòng 392: Khối lệnh thực thi Showtime bọc trong `with trace("Research trace")`.
- Important lines / functions:
  - `await asyncio.gather(*tasks)` (Dòng 339)
  - `with trace("Research trace"):` (Dòng 392)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Hàm điều phối chạy kế hoạch tìm kiếm
  async def run_searches(query: str):
      print("Planning searches...")
      # Gọi Planner Agent để lấy kế hoạch tìm kiếm
      result = await Runner.run(planner_agent, f"Query: {query}")
      searches = result.final_output.searches
      print(f"Will perform {len(searches)} searches")
      # Tạo danh sách các coroutines tìm kiếm
      tasks = [search(item) for item in searches]
      # Chạy song song tất cả các tác vụ tìm kiếm web bằng asyncio.gather
      results = await asyncio.gather(*tasks)
      print("Finished searching")
      return results
      
  # Thực thi Showtime của hệ thống Deep Research
  with trace("Research trace"):
      print("Starting research...")
      # 1. Lập kế hoạch và thực hiện tìm kiếm song song
      search_results = await run_searches(query)
      # 2. Tổng hợp viết báo cáo chi tiết
      report = await write_report(query, search_results)
      # 3. Đóng gói và gửi email báo cáo
      await send_report_email(report)  
      print("Hooray!")
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Cấu hình chất lượng cao (Frontier model, 20 searches)
  - Pros: Báo cáo cực kỳ chi tiết, chính xác, cập nhật thông tin thực tế xuất sắc.
  - Cons: Thời gian chạy lâu (vài phút), chi phí API cao (khoảng 22 cents).
  - When to choose: Các nhiệm vụ nghiên cứu chuyên sâu quan trọng của doanh nghiệp.
- Option: Cấu hình nhanh (Cheap model, 5 searches)
  - Pros: Tốc độ phản hồi cực nhanh, chi phí siêu rẻ (dưới 1 cent).
  - Cons: Báo cáo ngắn, có thể chứa lỗi logic hoặc thông tin lỗi thời do thiếu nguồn dữ liệu.
  - When to choose: Các tác vụ tìm kiếm nhanh, kiểm thử chức năng (debugging/development).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Hệ thống bị treo hoặc sập khi chạy 20 searches song song.
  - Root cause: Số lượng cuộc gọi API đồng thời quá lớn vượt quá giới hạn Rate Limits (TPM/RPM) của tài khoản OpenAI.
  - Fix / prevention: Sử dụng Semaphore (ví dụ: `asyncio.Semaphore(5)`) để giới hạn số lượng tác vụ chạy song song tối đa tại một thời điểm hoặc nâng cấp hạn mức tài khoản.

## 11. Knowledge Extension - Kiến thức mở rộng
- Sử dụng thuộc tính `with trace` của SDK cho phép nhóm tất cả các cuộc gọi Runner.run rời rạc dưới một nút cha chung trong dashboard Tracing, giúp việc giám sát và đánh giá tiến trình chạy đa bước trở nên dễ dàng và trực quan.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `asyncio.gather(*tasks)` dùng để thực thi song song các cuộc gọi API LLM.
2. Group các cuộc gọi bằng `with trace("name")`.
3. Tăng số lượng searches và dùng model mạnh sẽ cải thiện vượt trội chất lượng báo cáo Deep Research.
4. Điều phối bằng code giúp giữ quyền kiểm soát tuyệt đối ở từng bước trung gian.

### Self-check questions
1. Tại sao các cuộc gọi Runner.run rời rạc trong Deep Research lại hiển thị chung một sơ đồ trên dashboard Tracing?
2. Cách xử lý giới hạn Rate Limits khi chạy song song 20 searches?

### Flashcards
- Q: Lệnh Python dùng để giải nén danh sách các coroutines và chạy song song?
  - A: `asyncio.gather(*tasks)`.

## 13. Missing Inputs - Còn thiếu gì
- Không có.
