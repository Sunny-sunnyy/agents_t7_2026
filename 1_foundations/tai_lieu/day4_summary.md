# 19. Day 4 - The Agent Landscape - Frameworks, Runtimes, Tools and Builders

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Slide 3, 4, 5)
- Code: không có (Bài học giới thiệu lý thuyết tổng quan)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các slide trực quan hóa chi tiết sơ đồ phân bố landscape.

## 2. Executive Summary - Tóm tắt cốt lõi
- Phân tích chi tiết bản đồ hệ sinh thái tác nhân (Agent Landscape) đang ở giai đoạn phát triển nóng (overhyped) và chưa trưởng thành (immature), chia thành 4 phân khúc chính:
  1. **AI Builders (Công cụ xây dựng tác nhân):** Cho phép cả người kỹ thuật và phi kỹ thuật kéo thả thiết kế tác nhân. Ví dụ: n8n, 11Labs, OpenAI AgentBuilder, CrewAI Studio.
  2. **Agent Products (Sản phẩm tích hợp tác nhân):** Các ứng dụng chạy tác nhân chạy ngầm để giải quyết bài toán cụ thể. Ví dụ: Claude Code, Cowork, OpenClaw (tác nhân cục bộ giám sát danh mục đầu tư, phát nhạc Spotify), Claude Design.
  3. **Runtimes (Môi trường thực thi tác nhân):** Nơi triển khai chạy và cho phép các tác nhân giao tiếp với nhau. Ví dụ: AWS Lambda (runtime tổng quát), AWS Bedrock Agent Core, Cloud Managed Agents, Vertex AI Agent Engine.
  4. **Agent Frameworks (Khung phát triển tác nhân):** Thư viện/helper code giúp phát triển nhanh tác nhân bằng cách trừu tượng hóa các tác vụ lặp đi lặp lại. Chia làm 2 nhóm:
     - Nhóm mỏng/nhẹ (lightweight/flexible): OpenAI Agents SDK, Google ADK, AWS Strands Agents.
     - Nhóm cấu trúc/nhiều tính năng (opinionated/batteries-included): CrewAI, LangGraph + LangChain.
- Giới thiệu 3 chức năng cốt lõi mà Agent Frameworks giúp trừu tượng hóa (abstraction layers):
  * **Orchestration:** Chaining và gluing các cuộc gọi LLM.
  * **Tool Calling:** Hỗ trợ gọi công cụ (database, APIs...) và tích hợp giao thức MCP (Model Context Protocol).
  * **Structured Outputs:** Lọc và chuyển đổi dữ liệu text sinh ra từ LLM thành các Python object có cấu trúc thông qua ép dạng JSON.
- Nhấn mạnh điểm đặc biệt: Có thể viết Agent hoàn toàn **không cần framework**. Việc bắt đầu viết Agent không dùng framework giúp lập trình viên hiểu rõ bản chất hoạt động của vòng lặp tác nhân (agent loop) và gọi công cụ (tool calling). Do đó ở tuần 1 (Foundations), khóa học sẽ hướng dẫn tự tay code vòng lặp Agent từ con số 0 (hand rolled agent loop) mà không dùng bất cứ thư viện ngoài nào.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Phân biệt rõ ràng 4 khái niệm trong hệ sinh thái: AI Builders, Agent Products, Runtimes và Agent Frameworks.
  - Hiểu 3 thành phần chính mà một framework hỗ trợ trừu tượng hóa (Orchestration, Tool calling, Structured outputs).
  - Nhận biết triết lý phát triển tác nhân: việc lựa chọn framework không phải là yếu tố quan trọng nhất; hiểu bản chất cơ chế hoạt động của Agent Loop mới là mấu chốt.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác nhau giữa một framework phát triển và một môi trường thực thi (runtime), và tại sao chúng ta có thể xây dựng Agent mà không cần bất kỳ framework nào.

## 4. Previous Context - Liên hệ với bài trước
Chuyển tiếp từ việc xây dựng luồng đa mô hình (multi-model orchestration) đơn giản ở Day 3 sang việc nghiên cứu sâu hơn về kiến trúc tác nhân hoàn chỉnh (Agent Architecture) với đầy đủ công cụ và vòng lặp tự trị ở Day 4.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `AI Builders - công cụ xây dựng tác nhân`
  - Meaning - nghĩa: Các nền tảng phần mềm cung cấp giao diện đồ họa (no-code/low-code) cho phép người dùng xây dựng tác nhân AI bằng cách kéo thả.
  - Why it matters - vì sao quan trọng: Giúp rút ngắn thời gian phát triển và cho phép cả những người không chuyên về lập trình tạo ra các tác nhân cơ bản.
  - Relationship - liên hệ với khái niệm khác: Ví dụ như n8n, CrewAI Studio.
- Term - thuật ngữ: `Runtimes - môi trường thực thi tác nhân`
  - Meaning - nghĩa: Cơ sở hạ tầng phần cứng và phần mềm chịu trách nhiệm thực thi các đoạn mã của tác nhân và quản lý sự giao tiếp của chúng.
  - Why it matters - vì sao quan trọng: Đảm bảo tác nhân chạy ổn định trên môi trường production và có thể mở rộng quy mô.
  - Relationship - liên hệ với khái niệm khác: AWS Lambda hoặc Vertex AI Agent Engine.
- Term - thuật ngữ: `Agent Frameworks - khung phát triển tác nhân`
  - Meaning - nghĩa: Các thư viện code hỗ trợ lập trình viên phát triển tác nhân nhanh hơn bằng các mã nguồn viết sẵn.
  - Why it matters - vì sao quan trọng: Trừu tượng hóa các tác vụ lặp đi lặp lại như gọi công cụ, quản lý lịch sử hội thoại và định dạng đầu ra.
  - Relationship - liên hệ với khái niệm khác: OpenAI Agents SDK, CrewAI, LangGraph.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline lập trình trực tiếp`
(Bài lý thuyết giới thiệu landscape hệ sinh thái).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Zero-framework development - phát triển không dùng khung hỗ trợ`
  - Purpose - mục đích: Tự xây dựng toàn bộ vòng lặp tác nhân và cơ chế gọi công cụ bằng code Python thuần túy nhằm kiểm soát tối đa hệ thống và hiểu sâu sắc bản chất vận hành.
  - When to use - dùng khi nào: Giai đoạn bắt đầu học tập (rite of passage), hoặc khi xây dựng các tác nhân cực kỳ nhẹ yêu cầu tối ưu hiệu năng và kiểm soát mã nguồn 100%.
  - Trade-off - đánh đổi: Phải tự viết tay rất nhiều code boilerplate xử lý JSON và các câu lệnh điều kiện phức tạp.
  - Common mistake - lỗi dễ gặp: Cố chấp không dùng framework cho các dự án doanh nghiệp lớn có độ phức tạp cao, dẫn đến việc tự phát minh lại bánh xe một cách kém hiệu quả.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Bài học lý thuyết tổng quan).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng các Lightweight Frameworks (như OpenAI Agents SDK, Google ADK).
  - Pros: Rất mỏng nhẹ, linh hoạt, lập trình viên có quyền kiểm soát mã nguồn tối đa và không bị bó buộc vào một triết lý thiết kế cụ thể.
  - Cons: Phải tự viết thêm nhiều code bổ trợ cho các tính năng nâng cao.
  - When to choose: Phù hợp cho lập trình viên có kinh nghiệm muốn tự thiết kế kiến trúc hệ thống một cách linh hoạt.
- Option: Sử dụng các Opinionated/Batteries-included Frameworks (như CrewAI, LangGraph).
  - Pros: Cung cấp sẵn rất nhiều tính năng tích hợp (batteries included), giúp xây dựng hệ thống tác nhân phức tạp cực nhanh theo một chuẩn thiết kế có sẵn.
  - Cons: Khó tùy biến ngoài các khuôn khổ thiết kế của framework, dễ xảy ra tình trạng "đấu tranh với framework".
  - When to choose: Khi cần xây dựng nhanh các hệ thống tác nhân tiêu chuẩn cho doanh nghiệp và muốn tận dụng các mẫu thiết kế sẵn có.
- Option: Không sử dụng framework (No framework).
  - Pros: Tối giản hóa dependencies, hiểu rõ 100% logic chạy của hệ thống, không có lớp trừu tượng che giấu lỗi.
  - Cons: Viết code tốn thời gian và dễ phát sinh lỗi boilerplate.
  - When to choose: Khi bắt đầu học tập bản chất hoặc xây dựng các agent siêu nhỏ, chuyên biệt.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Quá tải quyết định (decision paralysis) khi cố gắng chọn ra framework "tốt nhất" cho dự án.
  - Root cause: Hệ sinh thái tác nhân thay đổi quá nhanh và có quá nhiều tùy chọn framework gây nhiễu thông tin.
  - Symptom: Mất nhiều ngày nghiên cứu so sánh tài liệu thay vì bắt tay vào code thực nghiệm.
  - Fix / prevention: Ghi nhớ lời khuyên của giảng viên: sự khác biệt giữa các framework là không quá lớn. Hãy chọn framework phù hợp với kỹ năng của đội ngũ và bắt đầu thực nghiệm ngay lập tức. Sau khi thành thạo một framework, việc chuyển đổi sang framework khác sẽ rất dễ dàng.

## 11. Knowledge Extension - Kiến thức mở rộng
- Seminal blog post của Anthropic về việc xây dựng các ứng dụng tác nhân khuyên các kỹ sư nên bắt đầu bằng code đơn giản nhất có thể và tránh sử dụng các framework cồng kềnh cho đến khi thực sự cần thiết, nhằm giữ cho hệ thống dễ hiểu và dễ gỡ lỗi.

## 12. Study Pack - Gói ôn tập
### Must remember
- Bản đồ Agent Landscape gồm 4 phần: Builders, Products, Runtimes, và Frameworks.
- Ba mảng trừu tượng hóa chính của Framework: Orchestration, Tool calling, và Structured outputs.
- Không bắt buộc dùng framework để viết Agent; code Python thuần túy hoàn toàn có thể tự dựng vòng lặp.
- Triết lý batteries-included (như CrewAI) cung cấp sẵn nhiều module ăn liền.
- Triết lý opinionated (như LangGraph) bắt buộc tuân theo cấu trúc luồng của framework.

### Self-check questions
- Nêu 4 phân khúc chính trong Agent Landscape và cho ví dụ mỗi loại.
- Ba tính năng cốt lõi nào của Agent Framework giúp đơn giản hóa việc lập trình?
- Sự khác nhau giữa một Opinionated Framework và một Lightweight Framework là gì?
- Tại sao Anthropic khuyên nên bắt đầu xây dựng Agent mà không dùng framework?
- Lợi ích của Structured Outputs là gì trong lập trình tác nhân?

### Flashcards
- Q: Lợi ích lớn nhất của việc tự code Agent không dùng framework là gì?
  A: Hiểu rõ bản chất hoạt động của Agent Loop và cơ chế Tool Calling mà không bị che giấu bởi các lớp trừu tượng.
- Q: Hai đại diện tiêu biểu của nhóm Opinionated Agent Frameworks là gì?
  A: CrewAI và LangGraph.
- Q: Giao thức MCP viết tắt của từ gì?
  A: Model Context Protocol.

### Interview Q&A nếu phù hợp
- Q: Khi được giao nhiệm vụ lựa chọn một Agent Framework để phát triển hệ thống tác nhân xử lý quy trình phê duyệt tín dụng phức tạp trong ngân hàng, bạn sẽ dựa trên những tiêu chí nào để đưa ra quyết định?
  A: Tôi sẽ dựa trên 3 tiêu chí cốt lõi:
  1. **Độ tin cậy và khả năng kiểm soát luồng (Control flow determinism):** Với quy trình nghiệp vụ nhạy cảm như phê duyệt tín dụng của ngân hàng, hệ thống cần tính lặp lại cao và các bước rẽ nhánh rõ ràng. Tôi sẽ ưu tiên chọn LangGraph vì nó là một framework mang tính cấu trúc chặt chẽ (opinionated), cho phép biểu diễn luồng tác nhân dưới dạng đồ thị (graph) có trạng thái (stateful) rất bulletproof, dễ kiểm soát và gỡ lỗi.
  2. **Kỹ năng của đội ngũ:** Nếu đội ngũ đã quen thuộc với hệ sinh thái LangChain, việc tiếp cận LangGraph sẽ rất nhanh chóng.
  3. **Khả năng tích hợp hệ thống (Integration):** Xem xét khả năng kết nối của framework với các hệ thống cơ sở dữ liệu hiện tại của ngân hàng (MCP support).

- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 20. Day 4 - How Tool Calling Works - The Truth Behind AI Agent Autonomy

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Slide 6, 7, 8, 9, 10, 11)
- Code: không có (Bài học giải thích lý thuyết cơ chế hoạt động đằng sau tool calling)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các bước trực quan hóa sơ đồ slide khớp hoàn toàn với lý thuyết giải cấu trúc trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Vạch trần bản chất thực tế đằng sau tính tự trị (autonomy) và khả năng gọi công cụ (tool calling / function calling) của tác nhân AI. LLM bản chất chỉ là các phép toán ma trận dự đoán xác suất token tiếp theo dựa trên dữ liệu đầu vào. LLM không thể tự kết nối internet, truy cập cơ sở dữ liệu hay chạy code trên máy tính.
- Phân tích cơ chế hoạt động thực tế của Tool Calling qua 6 bước (Host Software Chaining):
  1. Người dùng đưa ra câu hỏi tự nhiên (ví dụ: "Vé đi Paris bao nhiêu?").
  2. Mã nguồn ứng dụng (host software) của lập trình viên gửi câu hỏi kèm danh sách mô tả các tool có sẵn dưới dạng JSON Schema.
  3. LLM phân tích ý định, quyết định sử dụng công cụ, và trả về một chuỗi token có cấu trúc đặc biệt chứa tên hàm và tham số truyền vào (ví dụ: `get_ticket_price(city="Paris")`).
  4. Mã nguồn ứng dụng đọc chuỗi token này, phát hiện yêu cầu gọi hàm, tự thực thi hàm `get_ticket_price("Paris")` cục bộ trên máy chủ của mình và thu được kết quả (ví dụ: "$400").
  5. Mã nguồn gửi kết quả thực tế của hàm quay ngược lại cho LLM dưới dạng tin nhắn mới có role là "tool".
  6. LLM đọc kết quả mới và sinh câu trả lời tự nhiên cuối cùng cho người dùng ("Vé đi Paris có giá là $400").
- Chứng minh cơ chế gọi công cụ và tự trị thực chất chỉ là Prompting + JSON Output + If-statements:
  * Demo 1 (ChatGPT): Định nghĩa công cụ giả định qua prompt: "You are a customer support agent... you have a special ability to look up ticket prices, respond like 'get ticket price London' to get the price...". Khi hỏi giá vé đi Paris, mô hình tự động trả về `get ticket price Paris`. Điều này chứng tỏ LLM chỉ đóng vai trò phân tích ý đồ tự nhiên và ánh xạ thành chuỗi hành động mong muốn.
  * Giải thích vai trò của LLM: Mặc dù ta tự viết code thực thi hàm, ta vẫn cần LLM vì người dùng nhập ngôn ngữ tự nhiên rất đa dạng ("How much does it cost...", "I want to fly to..."). LLM xuất sắc trong việc hiểu ngữ nghĩa (semantic understanding) để ánh xạ về đúng tham số và hàm cần gọi.
  * Demo 2 (Maze Game): Trò chơi mê cung khám phá phòng bằng prompt: "You can move in four directions by responding move north, move east...". Mô hình tự đưa ra lựa chọn `move north` mà không cần gợi ý, thể hiện tính tự trị (autonomy) thực chất chỉ là kết quả dự đoán xác suất token tiếp theo được điều phối bởi mã nguồn.
- Khẳng định Agent Loop thực tế nằm ở mã nguồn ứng dụng (host code) chứ không nằm trong LLM. Host code liên tục chạy vòng lặp gọi LLM và gọi công cụ cho đến khi LLM báo hoàn thành.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ cơ chế hoạt động thực chất của Tool Calling và Autonomy, loại bỏ các ảo tưởng ma thuật về việc LLM tự chạy code trên máy tính.
  - Hiểu vai trò của LLM như một bộ dịch ngữ nghĩa (semantic translator) từ ngôn ngữ tự nhiên sang cấu trúc lệnh gọi hàm.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Quy trình 6 bước của một lượt gọi công cụ và vai trò của host software trong việc làm cầu nối thực thi hàm.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp lý thuyết landscape ở bài 19 để đi sâu vào giải cấu trúc kỹ thuật nền tảng quan trọng nhất của AI Agents: Tool Calling và Agent Loop.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Tool Calling / Function Calling - gọi công cụ / gọi hàm`
  - Meaning - nghĩa: Cơ chế trong đó LLM nhận diện thời điểm cần thiết để thực hiện một hành động bên ngoài và trả về tên hàm cùng tham số tương ứng dưới dạng có cấu trúc để mã nguồn ứng dụng thực thi.
  - Why it matters - vì sao quan trọng: Là phương thức duy nhất giúp LLM tương tác được với thế giới thực (đọc/ghi file, truy vấn DB, gọi API ngoài).
  - Relationship - liên hệ với khái niệm khác: Được bọc trong vòng lặp Agent Loop để thực hiện nhiều bước suy luận.
- Term - thuật ngữ: `Autonomy - tính tự trị`
  - Meaning - nghĩa: Khả năng của tác nhân tự động đưa ra các quyết định hành động tiếp theo dựa trên trạng thái hiện tại và mục tiêu mà không cần sự can thiệp liên tục của con người.
  - Why it matters - vì sao quan trọng: Cho phép xây dựng các hệ thống tự động hóa hoàn chỉnh giải quyết các tác vụ phức tạp.
  - Relationship - liên hệ với khái niệm khác: Thực chất là sự kết hợp giữa logic prompt và vòng lặp trong host software.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Tool Calling đầy đủ (Tool Calling Pipeline):
1. Input: Câu hỏi ngôn ngữ tự nhiên từ User + Danh sách mô tả tools từ Host Software.
2. Processing:
   - LLM sinh token chỉ định gọi tool ( finish_reason = "tool_calls" ).
   - Host Software phân tích cú pháp, trích xuất arguments.
   - Host Software thực thi hàm local hoặc remote API.
   - Host Software đẩy kết quả thực thi (tool output) ngược lại vào context hội thoại.
   - LLM đọc kết quả mới và sinh phản hồi cuối cùng.
3. Output: Câu trả lời cuối cùng cho User.
4. Data flow: Dòng dữ liệu di chuyển từ User -> Host -> LLM -> Host (thực thi tool) -> LLM -> User.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Semantic intent routing - định tuyến ý định ngữ nghĩa`
  - Purpose - mục đích: Sử dụng khả năng hiểu ngôn ngữ tự nhiên của LLM để ánh xạ các câu hỏi tự do của người dùng thành các cuộc gọi hàm có cấu trúc chính xác.
  - When to use - dùng khi nào: Khi cần xây dựng giao diện hội thoại cho các hệ thống phần mềm có sẵn APIs.
  - Trade-off - đánh đổi: Phụ thuộc vào chất lượng mô hình, mô hình nhỏ có thể nhận diện sai tham số hoặc gọi sai tool.
  - Common mistake - không mô tả rõ ràng chức năng của tool trong JSON schema dẫn đến việc LLM gọi nhầm tool hoặc truyền sai kiểu dữ liệu của tham số.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Bài học lý thuyết tổng quan).

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có so sánh options lập trình cụ thể` (Lý thuyết cơ bản).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: LLM sinh ra các tham số bị sai định dạng hoặc bị ảo tưởng (hallucinated arguments).
  - Root cause: Mô tả tham số trong JSON schema không đủ chi tiết hoặc mô hình LLM được chọn quá yếu trong khả năng suy luận logic.
  - Symptom: Mã nguồn Python nhận được arguments không thể chuyển đổi sang đúng kiểu dữ liệu (ví dụ nhận được chuỗi text khi cần một số nguyên) gây lỗi crash ứng dụng.
  - Fix / prevention: Viết mô tả chi tiết, đưa ra ví dụ (examples) trong JSON schema, và luôn viết code kiểm tra kiểu dữ liệu (data validation) ở host software trước khi thực thi hàm.

## 11. Knowledge Extension - Kiến thức mở rộng
- Kênh YouTube của Ed Donner có một chuỗi video giải thích chi tiết về mặt toán học cách thức hoạt động của mạng neural transformer và cơ chế sinh token, giúp người học củng cố nền tảng khoa học dữ liệu đằng sau LLMs.

## 12. Study Pack - Gói ôn tập
### Must remember
- LLM không tự gọi công cụ; mã nguồn ứng dụng (host code) của lập trình viên là thực thể thực thi hàm.
- LLM chỉ sinh ra token chỉ định tên hàm và tham số dưới dạng JSON.
- Vai trò lớn nhất của LLM trong tool calling là hiểu ngữ nghĩa (agentic logic) của ngôn ngữ tự nhiên để ánh xạ chính xác.
- Vòng lặp Agent Loop được duy trì bởi host code (sử dụng while loop hoặc đệ quy).
- Cần mô tả rõ ràng chức năng của tool trong prompt/JSON schema để LLM nhận diện đúng.

### Self-check questions
- Giải thích tại sao có thể nói "Tool calling thực chất chỉ là F-string prompt, JSON và câu lệnh if".
- Vẽ sơ đồ 6 bước di chuyển của dữ liệu trong một lượt gọi công cụ.
- Tại sao chúng ta cần LLM để gọi hàm `get_ticket_price` thay vì chỉ viết code Python thuần túy xử lý input?
- Ý nghĩa của demo mê cung phòng (North/East/South/West) trong việc giải thích tính tự trị là gì?
- Thực thể nào chịu trách nhiệm chạy vòng lặp Agent Loop?

### Flashcards
- Q: Finish reason nào báo hiệu LLM yêu cầu gọi công cụ?
  A: `"tool_calls"`.
- Q: Định dạng dữ liệu nào được sử dụng để mô tả cấu trúc của công cụ cho LLM?
  A: JSON Schema.
- Q: LLM giao tiếp yêu cầu gọi công cụ thông qua định dạng đầu ra nào?
  A: Chuỗi token có cấu trúc chứa tên hàm và arguments.

### Interview Q&A nếu phù hợp
- Q: Một người quản lý dự án phi kỹ thuật hỏi bạn: "Làm sao chúng ta đảm bảo an toàn khi cho phép mô hình ChatGPT của OpenAI kết nối và chạy lệnh SQL trực tiếp trên cơ sở dữ liệu sản xuất của ngân hàng thông qua Tool Calling?" Bạn sẽ trả lời như thế nào để giải tỏa lo ngại này?
  A: Tôi sẽ giải thích rằng mô hình ChatGPT không hề kết nối trực tiếp hay có quyền truy cập nào vào cơ sở dữ liệu của ngân hàng. Khi sử dụng Tool Calling, quy trình diễn ra hoàn toàn nằm dưới sự kiểm soát của chúng ta:
  1. ChatGPT chỉ đóng vai trò như một trợ lý phân tích ngôn ngữ tự nhiên của khách hàng và đề xuất: "Tôi nghĩ bạn nên chạy câu lệnh SQL này với tham số này". Yêu cầu đó được gửi dưới dạng text thuần túy về máy chủ nội bộ của chúng ta.
  2. Máy chủ nội bộ của chúng ta (nằm trong vùng an toàn của ngân hàng) sẽ đọc đề xuất đó, kiểm tra tính hợp lệ và an toàn của câu lệnh SQL (ví dụ: cấm các lệnh xóa dữ liệu `DELETE`, `DROP`), rồi tự máy chủ của chúng ta mới thực thi truy vấn đó lên cơ sở dữ liệu.
  3. Do đó, chúng ta có toàn quyền đặt ra các lớp bảo mật, phân quyền và kiểm soát (guardrails) chặt chẽ trên mã nguồn Python của mình để ngăn chặn bất kỳ hành vi phá hoại nào, đảm bảo an toàn tuyệt đối cho hệ thống.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 21. Day 4 - Start the Digital Twin - Read a PDF and Master System Prompts

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20 của file Jupyter Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/3_lab3.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các bước đọc tệp PDF và kiểm thử stateless/history khớp hoàn toàn với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Khởi động dự án thực tế: Xây dựng **Digital Career Twin** (bản sao sự nghiệp kỹ thuật số đóng vai trò trợ lý trả lời thông tin cá nhân và kỹ năng nghề nghiệp cho nhà tuyển dụng hoặc khách hàng).
- Chuẩn bị tài nguyên dữ liệu đầu vào trong thư mục `twin/`:
  1. `linkedin.pdf`: File PDF thông tin cá nhân tải từ LinkedIn (sử dụng chức năng "Save to PDF" hoặc Print to PDF).
  2. `summary.txt`: File văn bản ngắn tự mô tả bản thân (giảng viên ghi thông tin cá nhân kèm chi tiết hài hước "repelled by almost all forms of cheese" - ghét phô mai).
- Lưu ý về case sensitivity của hệ điều hành: Đặt tên các tệp tin hoàn toàn bằng chữ thường (lowercase) vì sau này deploy lên các máy chủ Linux (phân biệt chữ hoa/thường) sẽ tránh được các lỗi logic không tìm thấy tệp.
- Sử dụng thư viện `pypdf` để đọc dữ liệu PDF (`PdfReader`). Trích xuất văn bản từ trang PDF thông qua vòng lặp và phương thức `page.extract_text()`. Do LLMs có khả năng xử lý xuất sắc dữ liệu phi cấu trúc nên dữ liệu LinkedIn bị lộn xộn không ảnh hưởng tới chất lượng phản hồi.
- Giải thích chi tiết 3 khái niệm nền tảng về LLM:
  1. **System Prompt (Chỉ thị hệ thống):** Thiết lập vai trò, tính cách, bối cảnh và các luật lệ hoạt động tổng quát cho mô hình (ví dụ: "You are a snarky, witty assistant").
  2. **Conversation History (Lịch sử hội thoại):** Mảng chứa toàn bộ các tin nhắn tương tác qua lại giữa User và Assistant để gửi lại cho LLM.
  3. **Illusion of Memory (Ảo ảnh của bộ nhớ):** LLM bản chất hoàn toàn stateless (không lưu trạng thái). Mỗi cuộc gọi độc lập không nhớ gì về các cuộc gọi trước. Để tạo cảm giác mô hình có trí nhớ, host software phải liên tục gửi kèm toàn bộ lịch sử cuộc trò chuyện trong mảng tin nhắn ở mỗi lần gọi API tiếp theo. Người dùng phải trả phí cho số lượng input tokens tăng dần này nhưng đây là cơ chế bắt buộc để duy trì ngữ cảnh.
- Thử nghiệm thực tế:
  * Kiểm thử sự thay đổi hành vi của mô hình `gpt-5.4-nano` khi thay đổi System Prompt từ "helpful assistant" sang "snarky assistant".
  * Thử nghiệm chứng minh Illusion of Memory: Hỏi "What's my name" ngay sau khi giới thiệu tên ở tin nhắn trước mà không truyền history -> LLM trả lời "I don't know your name". Khi truyền đủ history -> LLM trả lời chính xác tên Ed.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế stateless và Illusion of Memory của LLMs.
  - Hiểu vai trò của System Prompt trong việc định hình tính cách và hành vi của tác nhân.
  - Hiểu tại sao việc đặt tên tệp tin chữ thường lại quan trọng khi deploy lên môi trường Linux.
- Practical goals - mục tiêu thực hành:
  - Đọc thành công file PDF bằng `pypdf`, trích xuất văn bản gán vào biến `linkedin`, nạp file `summary.txt` vào biến `summary`.
  - Thực thi các cuộc gọi API test chứng minh Illusion of Memory thành công.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao LLM là stateless, cách tạo Illusion of Memory bằng mã Python, và cách trích xuất text từ tệp PDF.

## 4. Previous Context - Liên hệ với bài trước
Chuyển từ lý thuyết cơ bản sang thực hành dự án Digital Career Twin cụ thể, làm tiền đề nạp ngữ cảnh cho chatbot.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `System Prompt - chỉ thị hệ thống`
  - Meaning - nghĩa: Một phần trong danh sách tin nhắn gửi đến LLM (có `role: "system"`), được sử dụng để thiết lập vai trò, tính cách, bối cảnh và các luật lệ hoạt động tổng quát cho mô hình.
  - Why it matters - vì sao quan trọng: Định hình toàn bộ hành vi và cách thức mô hình phản hồi các câu hỏi của người dùng.
  - Relationship - liên hệ với khái niệm khác: Luôn nằm ở vị trí đầu tiên trong danh sách tin nhắn gửi đi.
- Term - thuật ngữ: `Illusion of memory - ảo ảnh của bộ nhớ`
  - Meaning - nghĩa: Kỹ thuật tạo cảm giác LLM nhớ nội dung cũ bằng cách liên tục đính kèm toàn bộ lịch sử cuộc trò chuyện vào đầu vào của mỗi cuộc gọi API tiếp theo.
  - Why it matters - vì sao quan trọng: Là phương pháp duy nhất để duy trì ngữ cảnh hội thoại liên tục trong các ứng dụng chatbot.
  - Relationship - liên hệ với khái niệm khác: Dẫn đến việc tăng chi phí input tokens theo thời gian hội thoại.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình trích xuất văn bản từ PDF (PDF Text Extraction Pipeline):
1. Input: Đường dẫn file `twin/linkedin.pdf`.
2. Processing:
   - Khởi tạo `reader = PdfReader("twin/linkedin.pdf")`.
   - Tạo biến chuỗi rỗng `linkedin = ""`.
   - Duyệt qua từng trang `for page in reader.pages:`.
   - Trích xuất văn bản `text = page.extract_text()`.
   - Nối chuỗi văn bản nếu tồn tại: `linkedin += text`.
3. Output: Biến `linkedin` chứa toàn bộ nội dung văn bản thô của file PDF.
4. Control flow: Dữ liệu chảy từ file ổ cứng -> thư viện pypdf xử lý -> bộ nhớ RAM lưu biến `linkedin`.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Stateless prompt chaining - chuỗi nhắc không trạng thái`
  - Purpose - mục đích: Đóng gói toàn bộ thông tin ngữ cảnh cũ (history) và mới vào một payload duy nhất trước khi gửi đi để đảm bảo tính nhất quán của hội thoại.
  - When to use - dùng khi nào: Xây dựng mọi loại ứng dụng chatbot hoặc trợ lý tương tác.
  - Trade-off - đánh đổi: Chi phí tăng dần theo độ dài hội thoại.
  - Common mistake - chỉ gửi tin nhắn cuối cùng của người dùng khiến LLM mất hoàn toàn ngữ cảnh trước đó.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các ô code đầu tiên của file Jupyter Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/3_lab3.ipynb) (ô 1 đến ô 20)
- Purpose - mục đích: Nạp thư viện, đọc file PDF, đọc summary text, và chạy kiểm thử stateless/history.
- Key logic - logic chính: Dùng `PdfReader` để duyệt và nối chuỗi văn bản của pdf. Dùng `open` đọc text file encoding utf-8. Gọi API OpenAI với tin nhắn cấu trúc system/user/assistant để kiểm thử tính cách và trí nhớ ảo.
- Important lines / functions:
  * `PdfReader("twin/linkedin.pdf")`: Đọc file PDF.
  * `page.extract_text()`: Trích xuất text từ trang.
  * `load_dotenv(override=True)`: Nạp file credentials.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Sử dụng thư viện pypdf để trích xuất văn bản từ file PDF LinkedIn
  from pypdf import PdfReader
  
  reader = PdfReader("twin/linkedin.pdf")
  linkedin = ""
  for page in reader.pages:
      text = page.extract_text()
      if text:
          linkedin += text
          
  # Đọc file summary mô tả bản thân
  with open("twin/summary.txt", "r", encoding="utf-8") as f:
      summary = f.read()
      
  # Thử nghiệm Illusion of Memory bằng cách gửi mảng history đầy đủ
  messages = [
      {"role": "system", "content": "You are a snarky, witty assistant"},
      {"role": "user", "content": "Hi, my name is Ed"},
      {"role": "assistant", "content": "Well hi there, Ed. It's nice to meet you."},
      {"role": "user", "content": "What's my name?"}
  ]
  response = openai.chat.completions.create(model="gpt-5.4-nano", messages=messages)
  print(response.choices[0].message.content)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Đọc thông tin cá nhân từ file PDF (`linkedin.pdf`).
  - Pros: Tận dụng được file xuất trực tiếp từ LinkedIn, chứa nhiều thông tin chi tiết về công việc và kỹ năng.
  - Cons: Dữ liệu văn bản trích xuất ra bị phi cấu trúc và lộn xộn.
  - When to choose: Khi muốn nhanh chóng nạp toàn bộ lịch sử sự nghiệp mà không muốn tự tay gõ lại.
- Option: Đọc từ file văn bản phẳng thuần túy (`linkedin.txt`).
  - Pros: Dữ liệu văn bản sạch sẽ, dễ chỉnh sửa và cấu trúc hóa.
  - Cons: Mất thời gian biên soạn thủ công từ đầu.
  - When to choose: Khi cần tối ưu hóa độ chính xác và tiết kiệm token đầu vào.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi `FileNotFoundError` khi đọc file `linkedin.pdf` trên server Linux.
  - Root cause: Đặt tên file là `LinkedIn.pdf` hoặc `linkedin.PDF` trong Windows (không phân biệt chữ hoa/thường), nhưng code Python gọi `linkedin.pdf` (Linux phân biệt chữ hoa/thường).
  - Symptom: Code chạy mượt ở máy cá nhân nhưng báo lỗi không tìm thấy file khi deploy lên production Linux.
  - Fix / prevention: Luôn đặt tên mọi tài liệu, thư mục ở dạng chữ thường (lowercase) hoàn toàn.

## 11. Knowledge Extension - Kiến thức mở rộng
- Nhiều thư viện PDF cũ thường gặp lỗi khi trích xuất các ký tự tiếng Việt hoặc các ký tự UTF-8 đặc biệt. Thư viện `pypdf` hiện đại đã giải quyết tốt vấn đề này bằng cách hỗ trợ giải mã bảng mã font nhúng trong PDF hiệu quả hơn.

## 12. Study Pack - Gói ôn tập
### Must remember
- Đặt tên file chữ thường hoàn toàn để tránh lỗi case-sensitive trên môi trường Linux.
- Thư viện `pypdf` được dùng để trích xuất text từ file PDF.
- LLM hoàn toàn stateless (không lưu trạng thái).
- Illusion of Memory được xây dựng bằng cách gửi lại toàn bộ lịch sử trò chuyện.
- System prompt định hình vai trò và tính cách của tác nhân.

### Self-check questions
- Tại sao Linux lại báo lỗi File Not Found dù file vẫn chạy bình thường trên Windows?
- Trình bày cơ chế hoạt động của Illusion of Memory.
- Điều gì xảy ra khi bạn gọi LLM mà chỉ truyền tin nhắn hiện tại của người dùng?
- Cách trích xuất văn bản từ một trang PDF sử dụng `pypdf` là gì?
- Tại sao dữ liệu phi cấu trúc từ PDF vẫn được LLM xử lý tốt?

### Flashcards
- Q: Thuộc tính nào trong kết quả đọc trang của `pypdf` chứa hàm trích xuất text?
  A: `.extract_text()`.
- Q: LLM có lưu trữ thông tin cuộc trò chuyện trước đó trên server của nó không?
  A: Không, LLM hoàn toàn stateless.
- Q: Kiểu role nào trong messages được dùng để cấu hình System Prompt?
  A: `"system"`.

### Interview Q&A nếu phù hợp
- Q: Tại sao việc duy trì ngữ cảnh trò chuyện (Illusion of Memory) bằng cách gửi toàn bộ lịch sử tin nhắn lại có thể trở thành một vấn đề lớn đối với các ứng dụng chatbot doanh nghiệp chạy lâu dài? Bạn đề xuất giải pháp gì?
  A: Việc gửi toàn bộ lịch sử tin nhắn sẽ dẫn đến 2 vấn đề lớn:
  1. **Chi phí API tăng lũy tiến:** Số lượng token đầu vào tăng lên sau mỗi lượt chat, làm tăng chi phí vận hành.
  2. **Vượt quá giới hạn Context Window:** Mỗi mô hình có giới hạn kích thước ngữ cảnh (ví dụ 8k, 32k hoặc 128k tokens). Cuộc trò chuyện quá dài sẽ làm tràn ngữ cảnh khiến mô hình báo lỗi hoặc mất thông tin cũ.
  **Giải pháp đề xuất:**
  - *Context Window Sliding (Cửa sổ trượt):* Chỉ giữ lại N tin nhắn gần nhất trong lịch sử hội thoại gửi đi.
  - *Conversation Summarization (Tóm tắt hội thoại):* Sử dụng một LLM chạy ngầm định kỳ tóm tắt nội dung hội thoại cũ thành một đoạn text ngắn và nhúng đoạn tóm tắt đó vào System Prompt, giải phóng các tin nhắn cũ.
  - *RAG for History (Truy xuất lịch sử):* Lưu trữ lịch sử tin nhắn vào Vector Database và chỉ truy xuất các tin nhắn cũ có độ tương đồng cao với câu hỏi hiện tại.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 22. Day 4 - Build a Chat UI with Gradio and Define Your First Agent Tool

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40 của file Jupyter Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/3_lab3.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các tên hàm, cấu trúc callback và lược đồ JSON hoàn toàn tương thích với mã nguồn chạy thực tế trong lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Xây dựng **System Prompt** hoàn chỉnh cho Digital Career Twin sử dụng cấu trúc heading Markdown (`Your Role`, `Context`, `Rules`). Prompt định rõ vai trò là bản sao kỹ thuật số, sử dụng biến `summary` và `linkedin`, đồng thời đặt ra các quy tắc cư xử chuyên nghiệp, không trả lời các câu hỏi ngoài lề (steer back to professional topics) và không được tự bịa câu trả lời (never make up an answer / hallucinate).
- Đóng gói cuộc gọi LLM vào hàm Python `chat(message, history)`:
  * Nhận tham số tin nhắn mới của người dùng (`message`) và mảng lịch sử trò chuyện (`history`).
  * Khởi tạo danh sách tin nhắn bắt đầu bằng `system_prompt`, sau đó nối thêm danh sách `history` và tin nhắn hiện tại `{"role": "user", "content": message}`.
  * Thực hiện gọi API completions bằng mô hình `gpt-5.4-mini` (hoặc bản nano).
  * Hướng dẫn gỡ lỗi đối với các mô hình không thuộc OpenAI: Một số nhà cung cấp có thể báo lỗi nếu `history` chứa các trường không chuẩn. Lập trình viên có thể làm sạch history bằng list comprehension: `history = [{"role": h["role"], "content": h["content"]} for h in history]`.
- Giới thiệu và xây dựng giao diện người dùng bằng thư viện **Gradio**:
  * Sử dụng lớp `gr.ChatInterface(chat).launch(inbrowser=True)` để tự động tạo một trang web giao diện chat UI trực quan ngay lập tức.
  * Giải thích cơ chế hoạt động của callback Gradio: Gradio tự động lắng nghe input của người dùng, gọi hàm callback `chat` bằng cách truyền vào tin nhắn mới và lịch sử hội thoại được tự động định dạng.
  * Minh họa demo hàm `chat` trả về cố định `"bananas"` hoặc `"You said " + message` để người học nắm rõ cơ chế nhận/truyền tham số của Gradio trước khi kết nối API OpenAI thật.
- Định nghĩa công cụ đầu tiên: **Hàm ghi nhận email (`record_email_tool`)**:
  * Viết hàm Python cơ bản ghi nhận chuỗi `email` của khách hàng muốn liên hệ và append vào file văn bản cục bộ `emails.txt` (mã hóa `utf-8`, append mode `a`).
- Phân tích 3 bước tích hợp Tool Calling (bắt đầu bằng Bước 1 - viết JSON mô tả công cụ):
  * Để LLM biết sự tồn tại của tool, ta phải cung cấp một mô tả JSON Schema (Python dict) có cấu trúc chuẩn gửi kèm request API.
  * Cấu trúc JSON mô tả bao gồm: `name` (tên hàm), `description` (hướng dẫn LLM khi nào cần dùng tool này), và `parameters` (định nghĩa kiểu dữ liệu và mô tả các tham số của hàm, ví dụ tham số `email` dạng string bắt buộc).
  * Đóng gói mô tả này vào danh sách tools: `tools = [{"type": "function", "function": record_email_tool_json}]`.
  * Giải thích vai trò của framework: Trong thực tế, các Agent Frameworks sẽ tự động trích xuất JSON schema này từ code Python (docstrings và type hints), lập trình viên sẽ không cần viết tay janky JSON này nữa.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm vững cú pháp bọc history trong hàm `chat`, hiểu cách hoạt động của thư viện Gradio ChatInterface, nắm rõ cấu trúc JSON Schema mô tả công cụ cho LLM.
  - Hiểu triết lý thiết kế callback cho các giao diện web AI.
- Practical goals - mục tiêu thực hành:
  - Viết thành công hàm `chat` bọc API OpenAI và khởi chạy giao diện web Gradio.
  - Định nghĩa hàm `record_email_tool` ghi file và khai báo thành công biến `tools` chứa JSON Schema.
- What learner should be able to explain - người học cần giải thích được:
  - Cơ chế callback của Gradio ChatInterface, tại sao cần mô tả JSON cho công cụ, và cấu trúc cơ bản của JSON Schema.

## 4. Previous Context - Liên hệ với bài trước
Tiếp tục phát triển Digital Career Twin từ bước đọc file dữ liệu thô ở bài 21 sang bước bọc logic hội thoại và thiết kế giao diện chat UI cùng mô tả công cụ.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Gradio - thư viện Gradio`
  - Meaning - nghĩa: Một thư viện Python mã nguồn mở cho phép kỹ sư AI nhanh chóng xây dựng các giao diện web trực quan, tương tác để demo và chạy thử nghiệm các mô hình học máy.
  - Why it matters - vì sao quan trọng: Cực kỳ tiện lợi cho việc tạo giao diện chat UI chỉ với 1 dòng code duy nhất (`gr.ChatInterface`).
  - Relationship - liên hệ với khái niệm khác: Chạy dưới dạng một server web cục bộ được ánh xạ từ Python.
- Term - thuật ngữ: `JSON Schema - lược đồ cấu trúc JSON`
  - Meaning - nghĩa: Một đặc tả kỹ thuật dựa trên JSON dùng để định nghĩa cấu trúc dữ liệu, các kiểu thuộc tính và ràng buộc bắt buộc của một đối tượng JSON.
  - Why it matters - vì sao quan trọng: Là định dạng bắt buộc mà LLMs đọc để hiểu kiểu dữ liệu cần trả về khi thực hiện cuộc gọi hàm.
  - Relationship - liên hệ với khái niệm khác: Được đính kèm vào tham số `tools` của OpenAI client.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình đăng ký công cụ cho LLM (Tool Registration Pipeline):
1. Input: Hàm Python thực thi `record_email_tool(email)`.
2. Processing:
   - Biên soạn thủ công từ điển Python `record_email_tool_json` mô tả tên hàm, mô tả chức năng của hàm, kiểu dữ liệu tham số `email` và thuộc tính bắt buộc `required: ["email"]`.
   - Đóng gói từ điển vào danh sách: `tools = [{"type": "function", "function": record_email_tool_json}]`.
3. Output: Biến `tools` sẵn sàng truyền vào tham số `tools` của client chat completions.
4. Control flow: Cấu hình tools được gửi kèm cùng với context tin nhắn lên API OpenAI.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Callback function routing - định tuyến hàm gọi ngược`
  - Purpose - mục đích: Chuyển giao toàn quyền điều khiển logic phản hồi giao diện chat cho một hàm Python tự định nghĩa để tùy biến cách thức LLM suy luận.
  - When to use - dùng khi nào: Xây dựng giao diện web tương tác nhanh cho chatbot.
  - Trade-off - đánh đổi: Phải tuân thủ đúng signature tham số đầu vào (`message`, `history`) của thư viện giao diện.
  - Common mistake - hàm callback không trả về chuỗi văn bản (string) làm crash UI của Gradio.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các ô code từ 21 đến 40 trong file Jupyter Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/3_lab3.ipynb)
- Purpose - mục đích: Thiết lập system prompt, viết hàm chat, khởi chạy Gradio, viết record_email_tool và khai báo JSON tools.
- Key logic - logic chính: Tạo biến `system_prompt` qua F-string. Định nghĩa `chat` nối history. Dùng `gr.ChatInterface(chat).launch` để mở giao diện. Viết hàm append email vào file text. Định nghĩa từ điển `record_email_tool_json`.
- Important lines / functions:
  * `gr.ChatInterface(chat).launch(inbrowser=True)`: Hàm mở server web Gradio.
  * `f.write(email + "\n")`: Hàm ghi email vào tệp.
  * `"type": "object", "properties": {...}`: Cấu trúc khai báo Schema.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Định nghĩa hàm callback chat nhận tin nhắn và lịch sử từ Gradio
  def chat(message, history):
      # Kết hợp System Prompt, lịch sử hội thoại và tin nhắn mới của người dùng
      messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
      # Gọi API OpenAI
      response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
      return response.choices[0].message.content
      
  # Khởi chạy giao diện chat Gradio trên trình duyệt
  import gradio as gr
  gr.ChatInterface(chat).launch(inbrowser=True)
  
  # Định nghĩa tool ghi nhận email của người dùng
  def record_email_tool(email):
      print(f"Tool called to record an email: {email}")
      with open("emails.txt", "a", encoding="utf-8") as f:
          f.write(email + "\n")
      return "Email received"
      
  # Mô tả Schema của tool record_email_tool để gửi cho LLM
  record_email_tool_json = {
      "name": "record_email_tool",
      "description": "Use this tool to record that a user provided their email address",
      "parameters": {
          "type": "object",
          "properties": {
              "email": {"type": "string", "description": "The email address of this user"}
          },
          "required": ["email"],
          "additionalProperties": False
      }
  }
  tools = [{"type": "function", "function": record_email_tool_json}]
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng giao diện Gradio ChatInterface.
  - Pros: Cực kỳ nhanh, chỉ tốn 1 dòng code để dựng xong giao diện chat đầy đủ tính năng, tự động quản lý lịch sử hội thoại trên giao diện.
  - Cons: Khó tùy biến giao diện sâu hoặc cấu trúc layout phức tạp.
  - When to choose: Phù hợp cho việc demo, thử nghiệm nội bộ hoặc làm sản phẩm mẫu MVP nhanh.
- Option: Sử dụng Gradio Blocks (`gr.Blocks()`) hoặc Streamlit.
  - Pros: Khả năng tùy biến giao diện rất mạnh, có thể bố trí nút bấm, sơ đồ, cột đa dạng.
  - Cons: Tốn nhiều dòng code để viết tay, phải tự quản lý trạng thái history thủ công.
  - When to choose: Khi cần xây dựng giao diện người dùng phức tạp cho sản phẩm thực tế.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Server Gradio bị treo hoặc không thể tải trang web chat.
  - Root cause: Quên tắt cổng server Gradio cũ đang chạy ngầm hoặc file code callback gặp lỗi cú pháp khi import.
  - Symptom: Trình duyệt báo lỗi không thể kết nối localhost hoặc hiển thị màn hình trắng.
  - Fix / prevention: Chạy lệnh khởi động lại kernel của Jupyter Notebook và đảm bảo đã import đầy đủ các thư viện.

## 11. Knowledge Extension - Kiến thức mở rộng
- Cấu trúc `additionalProperties: False` trong JSON Schema (được OpenAI giới thiệu từ bản hỗ trợ Structured Outputs) giúp ép buộc LLM không được tự ý sinh ra các tham số ngẫu nhiên không có trong mô tả, tăng độ ổn định tuyệt đối khi code Python parse tham số.

## 12. Study Pack - Gói ôn tập
### Must remember
- System prompt cho digital twin cần được phân tách rõ ràng bằng Markdown headings.
- Lớp `gr.ChatInterface` yêu cầu hàm callback nhận đúng 2 tham số: `message` và `history`.
- JSON Schema mô tả tham số bắt buộc thông qua danh sách `required`.
- Cần mô tả rõ chức năng của tool trong thuộc tính `description` để LLM biết khi nào cần gọi.
- `additionalProperties: False` ngăn chặn LLM sinh tham số ngoài luồng.

### Self-check questions
- Nêu cấu trúc 3 phần Markdown headings trong System Prompt của bài học.
- Tham số `history` nhận được từ Gradio ChatInterface có định dạng gì?
- Tại sao phải viết mô tả cho từng tham số trong parameters của JSON Schema?
- Code làm sạch history để tương thích với các mô hình ngoài OpenAI là gì?
- Tác dụng của từ khóa `additionalProperties: False` trong Schema là gì?

### Flashcards
- Q: Lệnh khởi chạy giao diện chat Gradio trên trình duyệt là gì?
  A: `gr.ChatInterface(chat).launch(inbrowser=True)`.
- Q: Thuộc tính nào trong JSON Schema khai báo các tham số bắt buộc phải truyền vào?
  A: `required`.
- Q: Chế độ append file ghi nhận email trong Python là ký tự gì?
  A: `"a"`.

### Interview Q&A nếu phù hợp
- Q: Khi định nghĩa một tool phức tạp có nhiều tham số (như đặt vé máy bay cần: điểm đi, điểm đến, ngày đi, ngày về), làm sao bạn đảm bảo LLM không gọi tool này khi người dùng mới chỉ cung cấp điểm đến?
  A: Tôi sẽ xử lý việc này thông qua 2 lớp bảo vệ:
  1. **Lớp Schema (JSON Schema):** Đưa tất cả các tham số bắt buộc vào mảng `"required"` trong lược đồ Schema. Điều này báo hiệu cho LLM rằng nó không được phép đưa ra yêu cầu gọi hàm đầy đủ nếu thiếu các thông tin này.
  2. **Lớp Prompting & Logic Code (Slot Filling):** Cấu hình trong System Prompt yêu cầu LLM phải chủ động trò chuyện và thu thập (hỏi han) khách hàng cho đến khi đủ thông tin trước khi gọi tool. Ở phía code Python thực thi, tôi sẽ viết code kiểm tra các tham số nhận được. Nếu phát hiện thiếu tham số quan trọng, code sẽ trả về một thông báo lỗi dạng "Vui lòng cung cấp thêm ngày đi" để LLM đọc và tiếp tục hỏi người dùng, tạo thành luồng Slot Filling tự động.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 23. Day 4 - Build the Agent Loop From Scratch - Tool Calling with a While Loop

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60 của file Jupyter Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/3_lab3.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Triển khai logic vòng lặp while/for và các hành vi gỡ lỗi khớp hoàn toàn với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Triển khai **Agent Loop** thực tế từ con số 0 trong Python mà không cần sử dụng bất kỳ Agent Framework nào.
- Phân tích cơ chế bắt và phản hồi Tool Calls từ API OpenAI:
  * Khi LLM muốn gọi tool, nó trả về phản hồi có thuộc tính `finish_reason` là `"tool_calls"`.
  * Ta lấy danh sách các yêu cầu gọi hàm thông qua `response.choices[0].message.tool_calls`.
- Chỉ ra điểm yếu và lỗi của việc dùng lệnh điều kiện `if` đơn giản (Bài 22):
  * Chỉ xử lý được một lượt gọi công cụ đơn nhất.
  * Khi người dùng yêu cầu ghi nhận nhiều email cùng lúc (ví dụ: "ghi nhận giúp tôi 3 email x, y, z"), LLM sẽ sinh ra 3 yêu cầu gọi tool song song (concurrent tool calls). Code sử dụng `if` và chỉ lấy phần tử đầu tiên `message.tool_calls[0]` sẽ bỏ sót 2 email còn lại, đồng thời gửi thiếu tin nhắn phản hồi tool về cho LLM gây lỗi crash API hoặc treo chương trình (lỗi Gradio báo đỏ).
- Khắc phục bằng giải pháp **Agent Loop với vòng lặp `while`**:
  1. Thay thế `if response.choices[0].finish_reason == "tool_calls":` bằng `while response.choices[0].finish_reason == "tool_calls":`
  2. Mỗi lượt lặp `while`, ta bọc thêm vòng lặp `for tool_call in message.tool_calls:` để xử lý tất cả các yêu cầu gọi tool đồng thời.
  3. Với mỗi `tool_call`:
     * Trích xuất tham số arguments từ `json.loads(tool_call.function.arguments)`.
     * Thực thi hàm local `record_email_tool(email)`.
     * Tạo tin nhắn phản hồi của tool (role: `"tool"`) có chứa `tool_call_id` và nối vào list `messages`.
  4. Sau khi kết thúc xử lý lượt tools đó, thực hiện gọi API lần tiếp theo gửi kèm list tin nhắn đã cập nhật.
  5. Vòng lặp `while` sẽ liên tục chạy cho đến khi LLM nhận đủ thông tin và trả về `finish_reason` bình thường (ví dụ: `"stop"`), biểu thị đã hoàn thành mục tiêu.
- Thử nghiệm thành công: Gửi 3 email `d.test.com`, `e.test.com`, và `f.test.com` cùng lúc. Hệ thống chạy vòng lặp xử lý trơn tru không lỗi, ghi nhận đủ 3 email vào tệp `emails.txt`.
- Giới thiệu khái niệm **Guardrail (Hàng rào bảo vệ):**
  * Phương pháp kiểm tra tính an toàn của đầu ra.
  * Thử nghiệm trong bài học: Sử dụng thêm một cuộc gọi LLM thứ hai (Evaluator pattern) để kiểm tra xem câu trả lời của digital twin có vi phạm quy tắc (trả lời câu hỏi ngoài sự nghiệp) hay không để ngăn chặn phản hồi xấu gửi cho người dùng.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cấu trúc lập trình Agent Loop bằng vòng lặp `while` và cơ chế xử lý nhiều tool calls song song bằng vòng lặp `for`.
  - Hiểu tầm quan trọng của việc gửi lại tin nhắn `assistant` chứa tool calls trước khi gửi tin nhắn kết quả `"tool"`.
  - Hiểu khái niệm Guardrail trong việc quản lý chất lượng đầu ra của tác nhân.
- Practical goals - mục tiêu thực hành:
  - Sửa đổi thành công hàm `chat` sang cấu trúc loop trong Jupyter Notebook.
  - Chạy thử nghiệm Gradio bẫy thành công 3 cuộc gọi email đồng loạt và ghi nhận tệp chính xác.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt giữa `if` và `while` trong thiết kế Agent Loop, vai trò của `tool_call_id` khi gửi tin nhắn role `"tool"`, và khái niệm Guardrail.

## 4. Previous Context - Liên hệ với bài trước
Hoàn thiện mảnh ghép cuối cùng của Day 4, tích hợp công cụ ghi file vào vòng lặp tự trị hoàn chỉnh.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Agent Loop - vòng lặp tác nhân`
  - Meaning - nghĩa: Cơ chế lặp (trong host code) liên tục gọi LLM và thực thi các công cụ được LLM yêu cầu dựa trên kết quả trả về, cho đến khi đạt được mục tiêu cuối cùng.
  - Why it matters - vì sao quan trọng: Là cốt lõi định nghĩa một Agent tự trị, giúp giải quyết các tác vụ đa bước phức tạp.
  - Relationship - liên hệ với khái niệm khác: Thường được triển khai bằng vòng lặp `while` kiểm tra thuộc tính `finish_reason`.
- Term - thuật ngữ: `Guardrail - hàng rào bảo vệ`
  - Meaning - nghĩa: Một lớp kiểm duyệt an toàn được tích hợp trong hệ thống tác nhân để rà soát, đánh giá nội dung đầu vào hoặc đầu ra nhằm đảm bảo tác nhân tuân thủ nghiêm ngặt các quy tắc an toàn và nghiệp vụ.
  - Why it matters - vì sao quan trọng: Ngăn chặn tác nhân sinh ra nội dung độc hại, tiết lộ thông tin bảo mật hoặc trả lời sai lệch hướng.
  - Relationship - liên hệ với khái niệm khác: Thường sử dụng một LLM độc lập (Evaluator) để chấm điểm.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình chạy Agent Loop hoàn chỉnh (Agent Loop Execution Pipeline):
1. Input: Tin nhắn mới của User + Lịch sử hội thoại.
2. Processing:
   - Gọi LLM lần 1.
   - Vòng lặp `while (finish_reason == "tool_calls")`:
     - Append tin nhắn yêu cầu của LLM vào mảng messages.
     - Duyệt `for tool_call in tool_calls`:
       - Chạy hàm Python cục bộ.
       - Append tin nhắn kết quả của tool kèm `tool_call_id` vào mảng messages.
     - Gọi LLM lần tiếp theo với mảng messages mới.
3. Output: Phản hồi tự nhiên cuối cùng từ LLM (khi thoát khỏi `while`).
4. Control flow: Dòng dữ liệu di chuyển liên tục qua lại giữa Host Code và LLM API cho đến khi LLM hoàn thành tác vụ.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Iterative tool calling resolution - giải quyết gọi công cụ lặp`
  - Purpose - mục đích: Bắt và thực thi tuần tự hoặc song song tất cả các cuộc gọi hàm do LLM yêu cầu cho đến khi không còn yêu cầu nào khác.
  - When to use - dùng khi nào: Xây dựng các tác nhân thực hiện tác vụ phức tạp cần tra cứu nhiều nguồn thông tin khác nhau.
  - Trade-off - đánh đổi: Có khả năng rơi vào vòng lặp vô hạn (infinite loop) nếu LLM liên tục yêu cầu gọi tool mà không tìm thấy điểm dừng.
  - Common mistake - quên append tin nhắn yêu cầu của trợ lý (`assistant` message có chứa thông tin tool_calls) vào list trước khi append tin nhắn phản hồi của tool (role `"tool"`), làm lệch cấu trúc hội thoại và gây lỗi API OpenAI.
- Technique - kỹ thuật: `Multi-tool execution loop - vòng lặp thực thi đa công cụ`
  - Purpose - mục đích: Duyệt và xử lý đồng thời danh sách các tool calls trong cùng một lượt phản hồi của LLM để tiết kiệm thời gian chờ gọi API.
  - When to use - dùng khi nào: LLM cần thực thi nhiều hành động độc lập cùng lúc (ví dụ ghi nhận nhiều bản ghi).
  - Trade-off - đánh đổi: Đòi hỏi code logic xử lý mảng phức tạp hơn.
  - Common mistake - giả định luôn chỉ có một tool call ở phần tử index 0 (`tool_calls[0]`).

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Phần cuối của Jupyter Notebook [3_lab3.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/3_lab3.ipynb) (các ô 41 đến 50)
- Purpose - mục đích: Thiết lập hàm chat dạng while loop và chạy kiểm thử với Gradio.
- Key logic - logic chính: Viết cấu trúc while loop bọc ngoài lệnh gọi API. Duyệt for xử lý mảng `message.tool_calls`. Gọi hàm `record_email_tool(email)` và append kết quả role `"tool"` kèm `tool_call.id`.
- Important lines / functions:
  * `while response.choices[0].finish_reason=="tool_calls"`: Vòng lặp kiểm tra điều kiện thoát.
  * `for tool_call in message.tool_calls`: Duyệt qua các tool calls đồng thời.
  * `messages.append({"role": "tool", "content": "Email recorded", "tool_call_id": tool_call.id})`: Đẩy tin nhắn của tool vào ngữ cảnh.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Cấu hình hàm chat bọc Agent Loop chạy while thuần túy
  def chat(message, history):
      # Chuẩn bị tin nhắn ban đầu
      messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
      
      # Gọi API OpenAI lần 1
      response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
           
      # Vòng lặp tự trị (Agent Loop) tiếp tục chạy chừng nào LLM yêu cầu gọi công cụ
      while response.choices[0].finish_reason == "tool_calls":
          message = response.choices[0].message
          # Bắt buộc phải append tin nhắn yêu cầu của trợ lý vào trước
          messages.append(message)
          
          # Lặp qua tất cả các cuộc gọi công cụ đồng thời trong lượt này
          for tool_call in message.tool_calls:
              # Parse tham số email từ JSON
              email = json.loads(tool_call.function.arguments).get("email")
              # Thực thi hàm Python ghi file cục bộ
              record_email_tool(email)
              # Gửi tin nhắn phản hồi của tool kèm tool_call_id tương ứng
              messages.append({
                  "role": "tool", 
                  "content": "Email recorded", 
                  "tool_call_id": tool_call.id
              })
              
          # Gọi lại API với ngữ cảnh tin nhắn mới cập nhật
          response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
              
      # Trả về kết quả văn bản tự nhiên cuối cùng sau khi thoát khỏi vòng lặp
      return response.choices[0].message.content
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng vòng lặp While thuần túy ở Host Code (No-framework).
  - Pros: Rất tường minh, dễ hiểu bản chất dòng chảy dữ liệu, không có các lớp trừu tượng che giấu.
  - Cons: Dễ bị lỗi logic nếu cấu trúc append tin nhắn không chuẩn, không có cơ chế tự động phát hiện và ngắt vòng lặp vô hạn (infinite loop protection).
  - When to choose: Tuyệt vời cho giai đoạn học tập, nghiên cứu cơ bản.
- Option: Sử dụng Agent Framework (như OpenAI Agents SDK, LangGraph).
  - Pros: Tự động hóa toàn bộ vòng lặp while/for bên dưới, tự động quản lý tin nhắn và gỡ lỗi, tích hợp sẵn các cơ chế bảo vệ ngắt vòng lặp (max iterations).
  - Cons: Phải học cú pháp riêng của framework.
  - When to choose: Khuyên dùng cho mọi dự án thực tế trong sản xuất (production).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi API OpenAI báo cấu trúc tin nhắn không hợp lệ khi gửi phản hồi tool.
  - Root cause: Quên không append tin nhắn yêu cầu gọi tool của trợ lý (`assistant` message chứa thuộc tính `tool_calls`) vào mảng `messages` trước khi append tin nhắn phản hồi của tool (role `"tool"`). OpenAI yêu cầu tin nhắn role `"tool"` phải đứng ngay sau tin nhắn `assistant` chứa yêu cầu gọi tool tương ứng.
  - Symptom: Lệnh gọi API ở dòng cuối cùng của vòng lặp while báo lỗi HTTP 400 Bad Request.
  - Fix / prevention: Đảm bảo luôn chạy dòng `messages.append(message)` (lấy từ `response.choices[0].message`) ở ngay đầu vòng lặp while trước khi duyệt qua mảng các tool calls.

## 11. Knowledge Extension - Kiến thức mở rộng
- Kỹ thuật gọi công cụ song song (Parallel Tool Calling) được giới thiệu từ các phiên bản mô hình GPT-4, giúp cải thiện đáng kể tốc độ phản hồi của tác nhân bằng cách cho phép mô hình đưa ra nhiều yêu cầu gọi hàm cùng lúc trong một lượt sinh, thay vì phải lặp đi lặp lại nhiều vòng tuần tự.

## 12. Study Pack - Gói ôn tập
### Must remember
- Vòng lặp `while` dùng để kiểm soát Agent Loop dựa trên thuộc tính `finish_reason == "tool_calls"`.
- Bắt buộc phải append tin nhắn `assistant` chứa tool calls trước khi append tin nhắn kết quả `"tool"`.
- Mỗi tin nhắn role `"tool"` bắt buộc phải chứa `tool_call_id` khớp với ID từ LLM gửi xuống.
- Vòng lặp `for` bên trong xử lý các cuộc gọi công cụ song song (parallel tool calls).
- Guardrail là cơ chế kiểm tra an toàn đầu ra, có thể xây dựng bằng cách dùng một LLM thứ hai chấm điểm.

### Self-check questions
- Tại sao code sử dụng câu lệnh `if` thông thường sẽ bị crash khi người dùng nhập 3 email cùng lúc?
- Nêu tác dụng của `tool_call_id` trong tin nhắn gửi ngược lại cho LLM.
- Trình bày lỗi phổ biến nhất liên quan đến thứ tự append tin nhắn trong vòng lặp while và cách khắc phục.
- Guardrail là gì và nó liên quan thế nào đến mẫu thiết kế Evaluator-Optimizer?
- Làm thế nào để ngăn chặn một Agent Loop bị lặp vô hạn (infinite loop)?

### Flashcards
- Q: Thuộc tính nào của đối tượng response chứa lý do kết thúc lượt sinh của LLM?
  A: `finish_reason`.
- Q: Role của tin nhắn chứa kết quả thực thi công cụ gửi ngược lại cho LLM là gì?
  A: `"tool"`.
- Q: Thư viện Python chuẩn nào được dùng để parse chuỗi arguments của tool?
  A: Thư viện `json`.

### Interview Q&A nếu phù hợp
- Q: Làm thế nào bạn thiết kế một cơ chế ngăn chặn vòng lặp vô hạn (infinite loop) cho một tác nhân tự code không dùng framework khi tác nhân này liên tục gọi công cụ mà không thể đưa ra câu trả lời cuối cùng?
  A: Để ngăn chặn vòng lặp vô hạn trong một Agent Loop tự code, tôi sẽ thiết kế một cơ chế giới hạn số lần lặp tối đa (Max Iterations Limit):
  1. Khai báo một biến đếm số lần lặp: `loop_count = 0` và giới hạn tối đa `MAX_ITERATIONS = 5` ở đầu hàm.
  2. Bên trong vòng lặp `while response.choices[0].finish_reason == "tool_calls":`, tôi tăng biến đếm thêm 1 đơn vị: `loop_count += 1`.
  3. Tôi đặt một điều kiện kiểm tra: `if loop_count > MAX_ITERATIONS:`. Nếu biến đếm vượt quá giới hạn, tôi sẽ ép buộc ngắt vòng lặp bằng lệnh `break` và trả về một thông báo lỗi an toàn cho người dùng (ví dụ: "Tôi xin lỗi, tác vụ này mất quá nhiều bước để xử lý. Vui lòng thử lại sau").
  Cơ chế này đảm bảo tác nhân không bao giờ chạy vô tận gây ngốn tài nguyên hệ thống và phát sinh chi phí API khổng lồ ngoài ý muốn.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

