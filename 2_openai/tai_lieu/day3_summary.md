# 44. Day 3 - Use Any LLM with the OpenAI Agents SDK - Gemini, Groq and More

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`44. Day 3 - Use Any LLM with the OpenAI Agents SDK - Gemini, Groq and More.txt`)
- Slide: Đã dùng (`FINAL Agents W2D3.pdf` - Trang 2, 4)
- Code: Đã dùng (`3_lab3.ipynb` - Part 1: lines 19 đến 263)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các tài liệu đồng bộ. Các bước thiết lập client và model object ngoài khớp hoàn toàn giữa slide lý thuyết, transcript giải thích và notebook Lab 3.

## 2. Executive Summary - Tóm tắt cốt lõi
- OpenAI Agents SDK hỗ trợ tích hợp và sử dụng bất kỳ mô hình ngôn ngữ lớn (LLM) nào có endpoint tương thích với OpenAI API (ví dụ như Google Gemini, Moonshot Kimi thông qua OpenRouter, gpt-oss thông qua Groq).
- Quy trình tích hợp gồm 3 bước:
  1. Xác định OpenAI compatible base URL.
  2. Tạo client bất đồng bộ `AsyncOpenAI` với API key và base URL tương ứng.
  3. Tạo đối tượng model `OpenAIChatCompletionsModel` để truyền vào constructor của Agent.
- Việc sử dụng các model object này giúp dễ dàng cấu hình chạy thử nghiệm nhiều mô hình khác nhau trong cùng một luồng điều phối của Agent Manager.
- Phân tích hiệu năng thực tế cho thấy Gemini chạy rất nhanh, GPT-OSS chạy cực kỳ nhanh trên hạ tầng Groq (dưới 1.5 giây), trong khi Kimi chạy chậm hơn (khoảng 77 giây) do thực hiện nhiều bước tư duy sâu (thinking/reasoning).

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế tương thích API của OpenAI.
  - Nắm bắt quy trình 3 bước để tích hợp model ngoài.
- Practical goals - mục tiêu thực hành:
  - Thực hành khởi tạo client bất đồng bộ.
  - Đóng gói model object và truyền vào Agent.
  - Thực thi luồng chạy so sánh chất lượng email giữa Gemini, Kimi và GPT-OSS.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt về thời gian phản hồi (latency) của các mô hình do cơ chế suy luận khác nhau.

## 4. Previous Context - Liên hệ với bài trước
- Nối tiếp cơ chế điều phối multi-agent qua Tools ở bài 42. Ở bài này, thay vì sử dụng cùng một mô hình OpenAI GPT cho tất cả các SDR Agent con, ta đổi sang sử dụng các mô hình của nhà cung cấp khác nhau để so sánh chất lượng.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: OpenAI compatible endpoint
  - Meaning - nghĩa: Điểm cuối API của bên thứ ba được thiết kế để nhận cấu trúc request và trả về cấu trúc response y hệt như OpenAI Chat Completions API.
  - Why it matters - vì sao quan trọng: Cho phép lập trình viên tái sử dụng toàn bộ thư viện và SDK của OpenAI để gọi các mô hình khác mà không cần viết lại mã nguồn.
  - Relationship - liên hệ với khái niệm khác: Sử dụng thông qua base URL của nhà cung cấp.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng tích hợp và thực thi LLM ngoài:
1. Input: Cấu hình API keys và base URLs trong `.env`.
2. Processing steps:
   - Tạo client bất đồng bộ: `client = AsyncOpenAI(base_url=URL, api_key=KEY)`.
   - Đóng gói client vào model object: `model_obj = OpenAIChatCompletionsModel(model=MODEL_NAME, openai_client=client)`.
   - Tạo Agent: `Agent(..., model=model_obj)`.
   - Biến Agent thành tool: `agent.as_tool()`.
   - Chạy Agent Manager để gọi các tool này soạn thảo email.
3. Output: Email được sinh ra từ các LLM ngoài được thu thập và đánh giá bởi Manager Agent.
4. Control flow / data flow: Luồng dữ liệu đi từ Manager Agent (OpenAI) qua tool calls đến các sub-agents (Gemini/Kimi/GPT-OSS) và trả kết quả về Manager.
5. Decision points: Manager Agent quyết định chọn email của Kimi vì chất lượng viết tốt nhất mặc dù thời gian chạy lâu nhất.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Asynchronous OpenAI client initialization
  - Purpose - mục đích: Khởi tạo client hỗ trợ gọi API bất đồng bộ để tránh chặn luồng chạy của ứng dụng.
  - When to use - dùng khi nào: Bắt buộc khi làm việc với OpenAI Agents SDK vì SDK được xây dựng hoàn toàn trên nền tảng async Python.
  - Trade-off - đánh đổi: Phải quản lý đúng các từ khóa `async` và `await` trong toàn bộ code.
  - Common mistake - lỗi dễ gặp: Khởi tạo đối tượng đồng bộ `OpenAI` thay vì `AsyncOpenAI` dẫn đến lỗi không tương thích kiểu dữ liệu trong SDK.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/3_lab3.ipynb#L100-254)
- Purpose - mục đích: Kết nối các API LLM ngoài, khởi tạo các SDR Agent và chạy so sánh.
- Key logic - logic chính:
  - Dòng 100: Xác định 3 base URL tương thích.
  - Dòng 118: Khởi tạo 3 client bất đồng bộ `AsyncOpenAI`.
  - Dòng 136: Đóng gói thành 3 đối tượng `OpenAIChatCompletionsModel`.
  - Dòng 147: Khởi tạo các Agent truyền đối tượng model vào đối số `model`.
  - Dòng 160: Chuyển đổi các Agent này thành tool calls.
- Important lines / functions:
  - `AsyncOpenAI(base_url=..., api_key=...)` (Dòng 118)
  - `OpenAIChatCompletionsModel(model=..., openai_client=...)` (Dòng 136)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Bước 1: Khai báo các base URL tương thích OpenAI API
  GEMINI_BASE_URL = "https://generativelanguage.googleapis.com/v1beta/openai/"
  OPENROUTER_BASE_URL = "https://openrouter.ai/api/v1"
  GROQ_BASE_URL = "https://api.groq.com/openai/v1"
  
  # Bước 2: Khởi tạo client bất đồng bộ AsyncOpenAI cho từng nhà cung cấp
  gemini_client = AsyncOpenAI(base_url=GEMINI_BASE_URL, api_key=google_api_key)
  openrouter_client = AsyncOpenAI(base_url=OPENROUTER_BASE_URL, api_key=openrouter_api_key)
  groq_client = AsyncOpenAI(base_url=GROQ_BASE_URL, api_key=groq_api_key)
  
  # Bước 3: Đóng gói thành các đối tượng Model tương thích với SDK
  gemini_model = OpenAIChatCompletionsModel(model="gemini-3.1-flash-lite", openai_client=gemini_client)
  kimi_model = OpenAIChatCompletionsModel(model="moonshotai/kimi-k2.6", openai_client=openrouter_client)
  oss_model = OpenAIChatCompletionsModel(model="openai/gpt-oss-120b", openai_client=groq_client)
  
  # Truyền model object vào Agent (thay vì truyền chuỗi text thông thường)
  sales_agent1 = Agent(name="Gemini Sales Agent", instructions=instructions, model=gemini_model)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng OpenRouter làm cổng trung gian
  - Pros: Truy cập được hàng trăm mô hình khác nhau chỉ bằng một API key và một base URL duy nhất.
  - Cons: Trải qua thêm một cầu trung gian làm tăng nhẹ độ trễ phản hồi (latency), phụ thuộc vào độ ổn định của OpenRouter.
  - When to choose: Rất tốt cho việc phát triển, thử nghiệm nhanh nhiều dòng mô hình khác nhau.
- Option: Gọi trực tiếp API chính thức của nhà cung cấp (Gemini API, Groq API)
  - Pros: Độ trễ thấp nhất, độ ổn định cao nhất, kiểm soát trực tiếp hạn mức rate limits.
  - Cons: Phải quản lý nhiều API keys và base URLs khác nhau trong code.
  - When to choose: Bắt buộc cho môi trường chạy thực tế (production).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi kết nối API bị từ chối hoặc sai base URL.
  - Root cause: Quên thêm hậu tố `/v1` hoặc `/openai/v1` vào cuối base URL của nhà cung cấp.
  - Fix / prevention: Đối chiếu kỹ với tài liệu hướng dẫn (như Guide 9 trong repo) để điền chính xác đường dẫn base URL, ví dụ với Groq phải là `/openai/v1` chứ không phải chỉ là `/v1`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Có thể sử dụng thư viện **LiteLLM** hoặc **AnyLLM** làm một lớp trừu tượng trung gian để tự động chuyển đổi định dạng API của bất kỳ nhà cung cấp nào (kể cả không tương thích OpenAI) về dạng chuẩn mà SDK yêu cầu.

## 12. Study Pack - Gói ôn tập
### Must remember
1. SDK mặc định dùng OpenAI nếu đối số `model` là string.
2. Cần truyền đối tượng `OpenAIChatCompletionsModel` nếu dùng LLM ngoài.
3. Client phải là `AsyncOpenAI` để hỗ trợ lập trình bất đồng bộ.
4. Base URL của Gemini: `https://generativelanguage.googleapis.com/v1beta/openai/`.
5. Các mô hình reasoning (như Kimi) có thời gian xử lý rất lâu nhưng đem lại chất lượng viết tốt hơn.

### Self-check questions
1. Trình bày các bước cấu hình để một Agent sử dụng mô hình Llama-3 qua Groq API?
2. Tại sao ta phải dùng AsyncOpenAI thay vì OpenAI client thông thường?
3. Điều gì xảy ra nếu ta truyền trực tiếp tên model `"gemini-3.1-flash-lite"` dạng string vào đối số `model` của Agent?

### Flashcards
- Q: Tác dụng của lớp OpenAIChatCompletionsModel?
  - A: Đóng gói cấu hình client và tên model của bên thứ ba thành một đối tượng tương thích với kiến trúc Agent của OpenAI SDK.
- Q: Vì sao Groq lại có tốc độ phản hồi cực nhanh?
  - A: Do chạy trên phần cứng chip LPU chuyên dụng cho xử lý ngôn ngữ thay vì chip GPU thông thường.

### Interview Q&A nếu phù hợp
- Q: Trong một hệ thống multi-agent thực tế, bạn sẽ lựa chọn model như thế nào để tối ưu giữa chi phí, tốc độ và chất lượng?
  - A: Tôi sẽ áp dụng mô hình phân cấp: Agent Planner/Manager trung tâm chịu trách nhiệm lập kế hoạch và đưa ra quyết định cuối cùng sẽ sử dụng model lớn, thông minh nhất (như GPT-4o). Các Agent con thực hiện các công việc viết lách thô hoặc tìm kiếm thông tin đơn giản sẽ dùng các mô hình nhỏ, rẻ và nhanh (như Gemini Flash Lite hoặc Llama-3-8B qua Groq) để giảm thiểu tối đa chi phí và thời gian chờ đợi của người dùng.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 45. Day 3 - Structured Outputs with Pydantic in the OpenAI Agents SDK

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`45. Day 3 - Structured Outputs with Pydantic in the OpenAI Agents SDK.txt`)
- Slide: Đã dùng (`FINAL Agents W2D3.pdf` - Trang 4)
- Code: Đã dùng (`3_lab3.ipynb` - Part 2: lines 269 đến 356)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các khái niệm về Constrained Decoding và cấu trúc Pydantic subclass từ BaseModel đồng bộ hoàn hảo giữa lý thuyết và notebook Lab 3.

## 2. Executive Summary - Tóm tắt cốt lõi
- Structured Outputs (Đầu ra có cấu trúc) là kỹ thuật ép buộc LLM trả về kết quả dưới định dạng JSON tuân theo một schema (lược đồ) cấu trúc định trước, sau đó framework tự động chuyển đổi thành đối tượng Python.
- Phương pháp này sử dụng thư viện **Pydantic** để định nghĩa schema thông qua một class kế thừa từ `BaseModel`.
- Giải thích cơ chế kỹ thuật chuyên sâu **Constrained Decoding** (Giải mã ràng buộc): Trong quá trình suy luận, khi LLM dự đoán token tiếp theo, hệ thống sẽ gán xác suất bằng 0 cho tất cả các token vi phạm quy tắc cú pháp JSON schema. Điều này đảm bảo kết quả trả về bắt buộc phải đúng cấu trúc 100%.
- Cấu hình cho Agent bằng cách truyền lớp Pydantic vào tham số `output_type` của constructor `Agent`.
- Phản hồi trả về trong thuộc tính `.final_output` sẽ là một instance của đối tượng Pydantic, giúp lập trình viên viết code rẽ nhánh trực tiếp mà không cần phân tích văn bản thô.
- Thiết kế Schema tối ưu: Nên giữ JSON schema đơn giản, ít lồng nhau (nesting) để tránh làm giảm hiệu năng suy luận của LLM.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế Structured Outputs và kỹ thuật Constrained Decoding.
  - Nắm được cách Pydantic định nghĩa schema.
- Practical goals - mục tiêu thực hành:
  - Thực hành tạo class BaseModel với các Field và Description.
  - Khởi tạo Agent có cấu hình `output_type`.
  - Lấy và sử dụng thuộc tính từ đối tượng output.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao kỹ thuật Constrained Decoding lại đem lại độ chính xác cấu trúc tuyệt đối so với việc chỉ viết prompt yêu cầu trả về JSON.

## 4. Previous Context - Liên hệ với bài trước
- Giải quyết bài toán phân tích cú pháp kết quả thô của các Agent viết email thô bằng cách chuẩn hóa đầu ra đánh giá email thành một đối tượng JSON cấu trúc sạch sẽ.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Constrained decoding (giải mã ràng buộc)
  - Meaning - nghĩa: Kỹ thuật can thiệp vào phân phối xác suất token đầu ra của LLM trong thời gian suy luận (inference time), loại bỏ các token không hợp lệ theo ngữ pháp của schema.
  - Why it matters - vì sao quan trọng: Đảm bảo đầu ra JSON của LLM luôn hợp lệ và khớp chính xác 100% với schema định nghĩa, loại bỏ hoàn toàn lỗi cú pháp JSON.
  - Relationship - liên hệ với khái niệm khác: Được thực hiện ở cấp độ engine suy luận của nhà cung cấp (như OpenAI API).
- Term - thuật ngữ: Pydantic BaseModel
  - Meaning - nghĩa: Lớp cơ sở trong thư viện Pydantic dùng để định nghĩa cấu trúc dữ liệu, thực hiện kiểm tra kiểu (validation) và chuyển đổi dữ liệu qua lại với JSON.
  - Why it matters - vì sao quan trọng: Giúp khai báo cấu trúc schema cho Agent một cách tự nhiên bằng code Python.
  - Relationship - liên hệ với khái niệm khác: Làm đầu vào cho đối số `output_type` của Agent.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng dữ liệu của Structured Outputs:
1. Input: Văn bản email cần kiểm tra được gửi vào `Runner.run(checker, email)`.
2. Processing steps:
   - SDK chuyển đổi class `EmailReview` thành JSON schema bằng phương thức `.model_json_schema()`.
   - Schema này được gửi kèm trong API request gửi lên OpenAI.
   - OpenAI API áp dụng Constrained Decoding để sinh ra chuỗi JSON tuân thủ schema.
   - SDK nhận chuỗi JSON đầu ra, tự động phân tích cú pháp và khởi tạo thành đối tượng Python `EmailReview`.
3. Output: Thuộc tính `result.final_output` chứa đối tượng Python `EmailReview` đã điền đầy đủ dữ liệu.
4. Control flow / data flow: Luồng đi khép kín từ định nghĩa code -> JSON schema -> LLM -> JSON -> đối tượng Python.
5. Decision points: Lập trình viên sử dụng các thuộc tính boolean như `review.is_professional` để đưa ra quyết định rẽ nhánh logic tiếp theo trong code.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Pydantic Field descriptions
  - Purpose - mục đích: Cung cấp mô tả bằng ngôn ngữ tự nhiên cho từng trường trong schema để hướng dẫn LLM hiểu ý nghĩa và điền thông tin chính xác.
  - When to use - dùng khi nào: Luôn luôn khi định nghĩa BaseModel cho Agent.
  - Trade-off - đánh đổi: Làm tăng nhẹ độ dài của prompt gửi lên.
  - Common mistake - lỗi dễ gặp: Quên viết mô tả description, khiến LLM điền sai thông tin hoặc nhầm lẫn giữa các trường có tên tương tự.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/3_lab3.ipynb#L295-356)
- Purpose - mục đích: Định nghĩa schema đánh giá email bằng Pydantic và chạy Agent kiểm tra.
- Key logic - logic chính:
  - Dòng 295: Định nghĩa class `EmailReview` kế thừa từ `BaseModel` với 3 thuộc tính và mô tả Field tương ứng.
  - Dòng 333: Khởi tạo agent `Checker` với đối số `output_type=EmailReview`.
  - Dòng 334: Chạy runner kiểm tra nội dung email thô.
  - Dòng 343: Truy cập thuộc tính `.is_professional` trên đối tượng kết quả.
- Important lines / functions:
  - `class EmailReview(BaseModel):` (Dòng 295)
  - `Field(description="...")` (Dòng 296)
  - `output_type=EmailReview` (Dòng 333)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Định nghĩa cấu trúc dữ liệu đầu ra mong muốn từ Agent
  class EmailReview(BaseModel):
      # Định nghĩa kiểu dữ liệu và mô tả chi tiết bằng tiếng Anh để LLM hiểu
      is_professional: bool = Field(description="Whether the email is professional and appropriate")
      number_of_sentences: int = Field(description="The number of sentences in the body of the email, not including the greeting and signature")
      contains_placeholders: bool = Field(description="Whether the email contains placeholders for personalization")
      
  # In ra JSON schema được sinh tự động bởi Pydantic để kiểm tra cấu trúc
  EmailReview.model_json_schema()
  
  # Khởi tạo Agent Checker và gán output_type là class Pydantic vừa định nghĩa
  checker = Agent(name="Checker", instructions="You review potential sales emails", model="gpt-5.4-mini", output_type=EmailReview)
  
  # Thực thi runner
  result = await Runner.run(checker, email)
  
  # Kết quả nhận được trực tiếp là một instance của đối tượng EmailReview
  review = result.final_output
  # Có thể truy cập trực tiếp các thuộc tính bằng dấu chấm "."
  print(review.is_professional)  # Trả về True hoặc False
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Structured Outputs cho Agent
  - Pros: Đảm bảo đầu ra có cấu trúc chính xác 100%, loại bỏ hoàn toàn lỗi parsing JSON thủ công, tích hợp mượt mà với code logic Python.
  - Cons: Không phải nhà cung cấp nào cũng hỗ trợ (ví dụ Groq không hỗ trợ trực tiếp), giới hạn sự tự do sáng tạo văn bản của mô hình.
  - When to choose: Mọi tác vụ phân tích, trích xuất dữ liệu, hoặc khi cần điều phối luồng chạy bằng Code Python.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: LLM sinh ra cấu trúc quá phức tạp dẫn đến lỗi suy luận hoặc sai lệch thông tin.
  - Root cause: Thiết kế schema Pydantic quá nhiều tầng lồng nhau (deeply nested) vượt quá khả năng xử lý cấu trúc của LLM.
  - Fix / prevention: Giữ schema đơn giản và phẳng (flat) nhất có thể, sử dụng code Python để hậu xử lý và ánh xạ dữ liệu thành cấu trúc phức tạp hơn nếu cần.

## 11. Knowledge Extension - Kiến thức mở rộng
- JSON Schema được tạo ra bởi Pydantic tuân theo tiêu chuẩn **Draft 7** của JSON Schema, chứa đầy đủ các thông tin kiểu dữ liệu (type), mô tả (description) và các ràng buộc giá trị (như min/max cho số, regex cho chuỗi).

## 12. Study Pack - Gói ôn tập
### Must remember
1. Structured Outputs ép buộc LLM trả về đối tượng Python thông qua JSON.
2. Sử dụng Pydantic `BaseModel` để khai báo cấu trúc dữ liệu.
3. Chỉ định `output_type=MyClass` trong cấu hình Agent.
4. Thêm `Field(description="...")` để giải thích ý nghĩa cho mô hình.
5. Constrained decoding can thiệp trực tiếp vào xác suất token đầu ra để đảm bảo tính hợp lệ của JSON.

### Self-check questions
1. Constrained decoding hoạt động thế nào ở cấp độ suy luận token?
2. Tại sao thiết kế schema phẳng lại tốt hơn schema lồng nhau?
3. Làm thế nào để lấy được schema định dạng JSON từ một class Pydantic?

### Flashcards
- Q: Pydantic Field description có vai trò gì trong Structured Outputs?
  - A: Nó được chèn vào prompt hệ thống làm đặc tả kỹ thuật để hướng dẫn mô hình hiểu chính xác nghiệp vụ của trường đó.
- Q: Mô hình nào phát minh ra tính năng Structured Outputs?
  - A: OpenAI.

### Interview Q&A nếu phù hợp
- Q: Làm thế nào để xử lý việc trích xuất thông tin từ một tài liệu lớn thành một danh sách các thực thể (ví dụ danh sách sản phẩm) bằng Structured Outputs?
  - A: Tôi sẽ định nghĩa một lớp Pydantic đại diện cho một thực thể đơn lẻ (ví dụ: `class Product(BaseModel)`), sau đó định nghĩa một lớp chứa danh sách các thực thể đó (ví dụ: `class ProductList(BaseModel): products: list[Product]`) và truyền `ProductList` vào `output_type` của Agent.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 47. Day 3 - Build Guardrails for AI Agents Plus Sandboxes and MCP

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`47. Day 3 - Build Guardrails for AI Agents Plus Sandboxes and MCP.txt`)
- Slide: Đã dùng (`FINAL Agents W2D3.pdf` - Trang 4)
- Code: Đã dùng (`3_lab3.ipynb` - Part 3, Sandbox và MCP: lines 360 đến 669)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Cơ chế hoạt động của guardrails, tripwires, và cấu hình sandbox/MCP được giải thích đồng bộ giữa transcript và notebook.

## 2. Executive Summary - Tóm tắt cốt lõi
- Guardrails (Hàng rào bảo vệ) là các chốt kiểm soát an toàn nhằm ngăn chặn hành vi sai lệch của Agent trước khi gửi đầu ra cho người dùng.
- OpenAI SDK hỗ trợ 3 loại guardrail: input guardrail (chạy trên user input đầu tiên), output guardrail (chạy trên final output cuối cùng), và tool guardrail (chạy khi gọi công cụ).
- **Gotcha lớn**: Input guardrail chỉ kích hoạt cho agent đầu tiên trong chuỗi; output guardrail chỉ kích hoạt cho agent cuối cùng. Các agent trung gian sẽ hoàn toàn bị bỏ qua guardrail của chính chúng.
- Viết guardrail bằng cách sử dụng decorator `@output_guardrail` và trả về đối tượng `GuardrailFunctionOutput(tripwire_triggered=is_problem)`. Khi `tripwire_triggered=True`, hệ thống dừng chạy và báo lỗi tripwire.
- **Khuyến nghị thiết kế**: Nên tự viết guardrail bằng code Python thông thường (gọi các lệnh `Runner.run` kiểm tra tuần tự) thay vì cơ chế dựng sẵn của SDK (framework voodoo) để tránh bị ràng buộc vào framework, giúp code chạy được trên mọi framework khác và dễ debug hơn.
- **Sandbox Agents**: Runtime cô lập bảo mật (execution harness) cho phép Agent sửa lỗi code và thực thi shell commands mà không làm ảnh hưởng tới máy chủ vật lý.
  - Cần cấu hình: Manifest (khai báo thư mục code và quyền ghi file), Capabilities (năng lực filesystem/CLI), và SandboxRunConfig (chọn client chạy như `UnixLocalSandboxClient`). Yêu cầu WSL2 trên Windows.
  - Demo sửa lỗi logic mutable default argument trong `orders.py` (lỗi dùng chung list trống mặc định cho mọi customer ID).
- **MCP (Model Context Protocol)**: Giao thức cho phép nạp các công cụ có sẵn từ bên thứ ba vào Agent chỉ bằng vài dòng code.
  - Demo dùng MCP server Context7 qua `MCPServerStreamableHttp` để giúp mô hình cũ (GPT-4o-mini) truy vấn tài liệu mới nhất về Sandbox Agents năm 2026 thông qua API.
- **Xử lý đặc biệt**: Bỏ qua bài `46. Upgrade to the AI Engineer Agentic Track` do đây chỉ là file thông báo nâng cấp, không chứa kiến thức bài học.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động và giới hạn của 3 loại guardrail trong SDK.
  - Nắm vững khái niệm Sandbox runtime cô lập.
  - Hiểu lợi ích của giao thức MCP.
- Practical goals - mục tiêu thực hành:
  - Thực hành viết output guardrail với exception tripwire.
  - Cấu hình SandboxAgent với Manifest và Capabilities.
  - Tích hợp MCP server để truy vấn dữ liệu thời gian thực.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao việc tự viết guardrail bằng code Python lại tối ưu hơn việc dùng decorator của SDK.

## 4. Previous Context - Liên hệ với bài trước
- Sử dụng Agent Checker viết bằng Structured Outputs (bài 45) làm engine kiểm tra chất lượng cho Guardrail bảo vệ Agent Cowboy.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Tripwire (dây giăng bẫy)
  - Meaning - nghĩa: Trạng thái kích hoạt cảnh báo của Guardrail khi phát hiện dữ liệu vi phạm an toàn, lập tức dừng tiến trình và ném ra Exception.
  - Why it matters - vì sao quan trọng: Đảm bảo dữ liệu không an toàn tuyệt đối không được gửi tới khách hàng.
  - Relationship - liên hệ với khái niệm khác: Được thiết lập qua thuộc tính `tripwire_triggered` của `GuardrailFunctionOutput`.
- Term - thuật ngữ: Sandbox runtime
  - Meaning - nghĩa: Môi trường thực thi mã nguồn ảo hóa, bị cô lập hoàn toàn khỏi hệ thống máy tính chủ.
  - Why it matters - vì sao quan trọng: Cho phép chạy các đoạn code tự động do Agent sinh ra một cách an toàn mà không sợ phá hỏng hệ thống hoặc rò rỉ bảo mật.
  - Relationship - liên hệ với khái niệm khác: Được khai báo qua class `SandboxAgent`.
- Term - thuật ngữ: MCP (Model Context Protocol)
  - Meaning - nghĩa: Giao thức chuẩn hóa do Anthropic phát triển để kết nối các mô hình AI với các nguồn dữ liệu và công cụ ngoại vi một cách an toàn và đồng bộ.
  - Why it matters - vì sao quan trọng: Loại bỏ việc viết code boilerplate kết nối API thủ công cho từng công cụ.
  - Relationship - liên hệ với khái niệm khác: Được truyền vào đối số `mcp_servers` của Agent.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
1. Luồng chạy của Guardrail SDK:
   - User gửi yêu cầu -> Cowboy Agent sinh ra email phong cách cao bồi.
   - SDK tự động chặn email đầu ra, chuyển sang hàm `@output_guardrail email_guardrail`.
   - Hàm gọi Checker Agent kiểm tra -> Nếu chứa placeholders hoặc thô tục -> đặt `tripwire_triggered=True`.
   - SDK phát hiện tripwire -> hủy tiến trình, ném exception.
2. Luồng chạy của SandboxAgent:
   - Khai báo Manifest ánh xạ thư mục local `code/` vào sandbox.
   - Khởi chạy SandboxAgent -> Sandbox client dựng một môi trường unix ảo.
   - Agent đọc file `orders.py`, phát hiện bug logic, tự sinh bản sửa lỗi và ghi đè vào thư mục output được cấp quyền.
3. Luồng chạy của MCP Server:
   - Khởi tạo kết nối HTTP tới server MCP Context7.
   - Đăng ký server vào Agent qua `mcp_servers=[server]`.
   - Agent tự động nhận diện các công cụ tìm kiếm tài liệu của Context7, thực hiện truy vấn API để cập nhật tri thức mới nhất và trả lời user.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Decorator-based Guardrail
  - Purpose - mục đích: Tự động hóa việc chặn và kiểm tra dữ liệu đầu ra của Agent bằng SDK.
  - When to use - dùng khi nào: Khi muốn tích hợp bảo vệ nhanh vào Agent của OpenAI SDK.
  - Trade-off - đánh đổi: Bị phụ thuộc vào framework, giới hạn vị trí chặn (chỉ chạy ở agent đầu và cuối).
  - Common mistake - lỗi dễ gặp: Áp dụng guardrail cho một agent trung gian trong chuỗi handoffs và tự hỏi tại sao nó không bao giờ chạy.
- Technique - kỹ thuật: Explicit Code-based Guardrail
  - Purpose - mục đích: Tự viết code kiểm tra tuần tự bằng Python để kiểm soát tuyệt đối luồng chạy.
  - When to use - dùng khi nào: Khuyến nghị cho tất cả các hệ thống Agent thực tế.
  - Trade-off - đánh đổi: Đòi hỏi viết thêm vài dòng code gọi Runner thủ công.
  - Common mistake - lỗi dễ gặp: Quên không chặn gửi tin nhắn đi khi phát hiện ra lỗi kiểm tra trong code Python.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/3_lab3.ipynb#L397-659)
- Purpose - mục đích: Lập trình Guardrail, cấu hình SandboxAgent sửa bug và tích hợp MCP server.
- Key logic - logic chính:
  - Dòng 397: Định nghĩa `@output_guardrail email_guardrail` gọi Checker Agent và kiểm tra tripwire.
  - Dòng 413: Khởi tạo Cowboy Agent và truyền `output_guardrails=[email_guardrail]`.
  - Dòng 574: Khởi tạo Manifest và Capabilities cho Sandbox.
  - Dòng 594: Tạo `SandboxAgent`.
  - Dòng 655: Mở kết nối MCP Server `Context7` và gán vào Agent.
- Important lines / functions:
  - `@output_guardrail` (Dòng 397)
  - `GuardrailFunctionOutput(...)` (Dòng 402)
  - `SandboxAgent(...)` (Dòng 594)
  - `MCPServerStreamableHttp(...)` (Dòng 655)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Định nghĩa hàm kiểm duyệt đầu ra của email
  @output_guardrail
  async def email_guardrail(ctx, agent, message):
      # Gọi Agent Checker kiểm tra nội dung email sinh ra
      result = await Runner.run(checker, message, context=ctx.context)
      review = result.final_output
      # Phát hiện lỗi nếu có placeholders hoặc không lịch sự
      is_problem = review.contains_placeholders or not review.is_professional
      # Trả về đối tượng kết quả kiểm duyệt của SDK
      return GuardrailFunctionOutput(
          output_info={"review": review},
          tripwire_triggered=is_problem  # Nếu True sẽ kích hoạt dừng khẩn cấp
      )
  
  # Cấu hình Sandbox để Agent có thể sửa file an toàn
  manifest = Manifest(
      entries={"code": LocalDir(src=CODE_DIR)}, 
      extra_path_grants=[SandboxPathGrant(path=str(OUTPUT_DIR))]
  )
  capabilities = Capabilities.default()
  run_config = RunConfig(sandbox=SandboxRunConfig(client=UnixLocalSandboxClient()), workflow_name="Sandbox coding example")
  
  # Tạo Sandbox Agent chuyên sửa bug
  agent = SandboxAgent(
      name="Engineer", 
      instructions=instructions, 
      model="gpt-5.4-mini", 
      default_manifest=manifest, 
      capabilities=capabilities
  )
  
  # Kết nối nhanh MCP Server Context7 để lấy thông tin API mới nhất
  async with MCPServerStreamableHttp(name="Context7", params=params) as server:
      agent = Agent(
          name="Expert", 
          instructions="Use Context7 to answer the question", 
          mcp_servers=[server], 
          model="gpt-4o-mini"
      )
      result = await Runner.run(agent, task)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Guardrails tích hợp sẵn của SDK
  - Pros: Tự động chặn và ném lỗi ở cấp độ framework, tích hợp gọn gàng qua constructor.
  - Cons: Giới hạn gotcha chỉ chạy ở agent đầu/cuối, khó debug prompt voodoo ẩn bên dưới, không tương thích chéo framework.
  - When to choose: Dự án nhỏ, viết nhanh bằng OpenAI SDK.
- Option: Tự viết Guardrails bằng code Python thuần
  - Pros: Hoàn toàn linh hoạt, kiểm soát chính xác vị trí chạy check, dễ log và debug, chạy được trên mọi framework khác.
  - Cons: Tăng số lượng dòng code Python quản lý thủ công.
  - When to choose: Lựa chọn tốt nhất cho mọi dự án phần mềm doanh nghiệp thực tế.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Guardrail không bao giờ chạy khiến email không an toàn bị gửi đi.
  - Root cause: Gán guardrail vào một agent trung gian trong chuỗi handoffs (chỉ agent đầu tiên chạy input guardrail và agent cuối cùng chạy output guardrail).
  - Fix / prevention: Đảm bảo chỉ gán input guardrail cho Agent đón nhận yêu cầu đầu tiên từ user, và output guardrail cho Agent kết thúc trả kết quả cuối cùng.

## 11. Knowledge Extension - Kiến thức mở rộng
- Lỗi mutable default argument trong Python (như `def __init__(self, orders=[])`) là do danh sách rỗng `[]` được khởi tạo duy nhất một lần khi module được load, dẫn đến mọi instance khởi tạo mà không truyền đối số `orders` sẽ dùng chung một đối tượng list vật lý trong bộ nhớ.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Input guardrail chỉ chạy cho agent đầu tiên; output guardrail chỉ chạy cho agent cuối cùng.
2. Tripwire triggered = True sẽ dừng thực thi và ném Exception.
3. Tác giả khuyên tự viết guardrail bằng code Python thuần để đơn giản hóa hệ thống.
4. Sandbox Agent cung cấp môi trường thực thi shell/files cô lập an toàn.
5. MCP giúp kết nối nhanh các công cụ ngoại vi của bên thứ ba vào Agent chỉ bằng vài dòng code.

### Self-check questions
1. Trình bày cơ chế "zero out" trong constrained decoding?
2. Giải thích lỗi gotcha lớn nhất của guardrail trong OpenAI SDK?
3. Nêu 3 khái niệm cần thiết lập khi cấu hình Sandbox Agent?

### Flashcards
- Q: Tripwire là gì?
  - A: Cơ chế giăng bẫy dừng khẩn cấp luồng chạy của Agent khi phát hiện vi phạm quy tắc an toàn.
- Q: MCP viết tắt của từ gì?
  - A: Model Context Protocol.

### Interview Q&A nếu phù hợp
- Q: Tại sao việc chạy code do Agent sinh ra trong môi trường Sandbox lại cực kỳ quan trọng cho vấn đề bảo mật của doanh nghiệp?
  - A: Khi Agent sinh code tự động, nó có thể vô tình hoặc cố ý (do prompt injection) viết các đoạn mã độc hại như xóa sạch dữ liệu ổ cứng, truy cập trộm file hệ thống hoặc gửi thông tin nhạy cảm ra ngoài qua mạng. Việc chạy trong Sandbox cô lập hoàn toàn quyền truy cập mạng và file hệ thống của Agent, chỉ cho phép thao tác trong thư mục được cấp quyền giúp bảo vệ an toàn tuyệt đối hệ thống chủ.

## 13. Missing Inputs - Còn thiếu gì
- Không có.
