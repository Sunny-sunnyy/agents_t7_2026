# 114. Day 4 - Intro to Mastra - The TypeScript-Native AI Agent Framework

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: không có code trực tiếp cho lesson này (code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới bài học lý thuyết này)
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md), [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day3_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các thông tin mô tả nguồn gốc và bối cảnh thiết kế của Mastra giữa slide và transcript khớp nhau.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu Mastra, một framework tác tử được thiết kế đặc thù hướng đối tượng (TypeScript-native) dành riêng cho hệ sinh thái JavaScript/TypeScript.
- Mastra được xây dựng bởi đội ngũ phát triển đứng sau Gatsby (Static Site Generator nổi tiếng trong thế giới React).
- Standout feature (tính năng nổi bật) của Mastra là trải nghiệm phát triển cục bộ cực kỳ tinh gọn thông qua Mastra Dev Studio.
- Sử dụng thư viện **Zod** để khai báo và xác thực kiểu dữ liệu đầu vào/đầu ra cho các công cụ (tương đương với Pydantic trong Python).
- Sử dụng **Vercel AI SDK** dưới nền tảng giúp cắm và hoán đổi hàng chục mô hình (model swap) từ nhiều nhà cung cấp khác nhau qua một dòng cấu hình chuỗi routing.
- Tuân thủ quy trình 5 bước xây dựng tác tử dịch thuật và SQLite whiteboard thông thường của Week 5.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu triết lý thiết kế của một framework TypeScript-native đầu tiên của khóa học.
  - Hiểu kiến trúc tích hợp của Mastra với Vercel AI SDK và thư viện Zod.
- Practical goals - mục tiêu thực hành:
  - Nắm được các bước thiết lập môi trường Node.js và NPM để chuẩn bị code TypeScript.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt về xuất xứ thiết kế của Mastra (khởi đầu từ TypeScript) so với các framework Python có port sang JS/TS.
  - Tại sao Vercel AI SDK lại giúp Mastra giải quyết bài toán hoán đổi mô hình linh hoạt.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Day 3 khép lại các Python frameworks, Day 4 mở ra một không gian lập trình hoàn toàn mới bằng TypeScript với Mastra để giúp học viên có bối cảnh đa ngôn ngữ khi thiết kế tác tử.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Mastra
  - Meaning - nghĩa: Khung phát triển tác tử TypeScript mã nguồn mở.
  - Why it matters - vì sao quan trọng: Cung cấp giải pháp xây dựng tác tử hiệu năng cao, tích hợp tự nhiên với các hệ sinh thái web React/Next.js/Node.js.
  - Relationship - liên hệ với khái niệm khác: Do đội ngũ Gatsby phát triển, cạnh tranh với các thư viện LangChain JS trong hệ sinh thái JavaScript.
- Term - thuật ngữ: Zod
  - Meaning - nghĩa: Thư viện khai báo và xác thực kiểu dữ liệu cho TypeScript.
  - Why it matters - vì sao quan trọng: Dùng để định nghĩa chặt chẽ cấu trúc schema đầu vào của tool để LLM gọi chính xác.
  - Relationship - liên hệ với khái niệm khác: Đóng vai trò tương tự như Pydantic trong các Python frameworks.
- Term - thuật ngữ: Vercel AI SDK
  - Meaning - nghĩa: Bộ phát triển phần mềm AI của Vercel.
  - Why it matters - vì sao quan trọng: Thư viện chuẩn công nghiệp để gọi các mô hình ngôn ngữ lớn trong môi trường JS/TS, hỗ trợ stream kết quả và gọi tool.
  - Relationship - liên hệ với khái niệm khác: Nằm dưới lớp bọc model của Mastra Agent.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình định cấu hình mô hình của Mastra:
1. Input: Cấu hình API keys trong `.env`.
2. Processing steps:
   - Sử dụng chuỗi định tuyến `"openai/gpt-5.4-mini"`.
   - Vercel AI SDK nhận diện tiền tố `openai/` và khởi tạo kết nối tương ứng.
   - Trả về đối tượng mô hình ngôn ngữ cho tác tử sử dụng.
3. Output: Agent sẵn sàng thực thi các cuộc gọi sinh văn bản hoặc gọi tool.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Model routing strings
  - Purpose - mục đích: Sử dụng một chuỗi ký tự duy nhất có định dạng `provider/model_name` để chỉ định mô hình.
  - When to use - dùng khi nào: Khai báo mô hình khi khởi tạo `Agent` trong Mastra.
  - Trade-off - đánh đổi: Phụ thuộc vào các provider đã được Vercel AI SDK hỗ trợ sẵn.

## 8. Code Walkthrough - Phân tích code nếu có
Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới bài học lý thuyết này.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Mastra Framework
  - Pros: Trải nghiệm local debugging tốt nhất qua Mastra Studio, thích hợp 100% cho lập trình viên web full-stack NodeJS/React, tích hợp Zod mạnh mẽ.
  - Cons: Yêu cầu cài đặt môi trường Node.js và NPM, cú pháp khai báo tool rườm rà hơn một chút so với Python.
  - When to choose: Lựa chọn hàng đầu khi xây dựng hệ thống tác tử tích hợp trực tiếp vào ứng dụng web viết bằng TypeScript (Next.js, Express, Nest.js).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Không chạy được code do lỗi version Node.js.
  - Root cause: Mastra và các gói mcp đi kèm yêu cầu các tính năng JavaScript hiện đại chỉ có ở Node.js v24 hoặc muộn hơn.
  - Symptom: Tiến trình build báo lỗi cú pháp hoặc crash khi khởi chạy.
  - Fix / prevention: Luôn kiểm tra `node --version` và sử dụng NVM (Node Version Manager) để chuyển sang Node v24+.

## 11. Knowledge Extension - Kiến thức mở rộng
Mastra tích hợp sẵn hệ thống Telemetry (đo lường từ xa) mạnh mẽ dựa trên OpenTelemetry tiêu chuẩn, cho phép dễ dàng cấu hình xuất dữ liệu trace của agent sang các công cụ APM chuyên nghiệp như Datadog hay Honeycomb.

## 12. Study Pack - Gói ôn tập
### Must remember
- Mastra là framework tác tử viết bằng TypeScript từ đầu.
- Mastra dùng Vercel AI SDK dưới nền tảng để kết nối mô hình.
- Thư viện Zod được dùng để khai báo tool input schema thay cho Pydantic.
- Mastra Studio chạy local trên cổng 4111.

### Self-check questions
1. Đội ngũ phát triển đứng sau Mastra là ai và họ nổi tiếng với sản phẩm nào trước đó?
2. Zod đóng vai trò gì trong việc xây dựng công cụ cho Mastra Agent?
3. Hãy nêu sự khác biệt giữa cách đổi mô hình của Google ADK (LiteLLM) và Mastra (Vercel AI SDK)?

### Flashcards
- Q: Thư viện TypeScript nào được Mastra dùng để xác thực schema của tool?
  A: Zod.
- Q: Cổng mặc định của Mastra Studio local playground là gì?
  A: Cổng 4111.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu thông tin hay tài nguyên cấu hình.

---

# 115. Day 4 - Build AI Agents in TypeScript with Mastra - Tools and MCP

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([tools.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/tools.ts), [step1.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/step1.ts), [step2.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/step2.ts), [step3.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/step3.ts), [step4.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/step4.ts), [lab.md](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/lab.md))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md), [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day3_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các file script step 1 đến step 4 thực tế chạy chính xác theo mô tả nạp tools và kết nối MCP.

## 2. Executive Summary - Tóm tắt cốt lõi
- Tiến hành cài đặt dependencies dự án Mastra qua lệnh `npm install`. Các gói code Node.js được nạp vào thư mục `node_modules`.
- Khởi tạo tác tử bằng `new Agent({ id, name, instructions, model })`. Tham số system prompt sử dụng `instructions` (số nhiều).
- Gọi chạy tác tử đơn giản thông qua phương thức `await agent.generate(message)`.
- Định nghĩa công cụ bằng hàm `createTool()` của Mastra, xác định `id`, `description`, `inputSchema` dạng Zod object, và hàm logic chạy bất đồng bộ `execute`.
- Cấu hình MCP filesystem server thông qua `new MCPClient()` chỉ định máy chủ filesystem Anthropic.
- Điểm vượt trội của Mastra: Hỗ trợ cấu hình stdio server sạch sẽ nhất tuần, cho phép thiết lập trực tiếp `stderr: "ignore"` và `cwd` trong servers parameters mà không cần janky hacks hay monkey patching.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách khai báo cấu trúc tool trong Mastra bằng `createTool` và Zod.
  - Hiểu cách Mastra quản lý cấu hình kết nối MCP stdio server tinh gọn.
- Practical goals - mục tiêu thực hành:
  - Viết được các file cấu hình TypeScript định nghĩa tools và kết nối filesystem MCP.
  - Khởi chạy các file step từ CLI bằng lệnh `npm run stepX`.
- What learner should be able to explain - người học cần giải thích được:
  - Cách thức gộp tools tự viết và tools trích xuất từ MCP server trong Mastra.
  - Vì sao cấu hình MCP của Mastra lại là cấu hình sạch sẽ nhất so với các Python frameworks trong tuần.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Bài 114, bài học này đưa lý thuyết của Mastra vào thực hành qua 4 bước đầu tiên của quy trình: Khởi tạo, chạy thử, thêm tools tự viết và tích hợp MCP filesystem tools.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: createTool
  - Meaning - nghĩa: Hàm khởi tạo công cụ của Mastra.
  - Why it matters - vì sao quan trọng: Class chuyên dụng để định hình đầy đủ mô tả, schema tham số đầu vào và logic thực thi của công cụ để LLM tiêu thụ.
  - Relationship - liên hệ với khái niệm khác: Nhận một schema Zod object để xác thực kiểu dữ liệu đầu vào.
- Term - thuật ngữ: MCPClient (in Mastra)
  - Meaning - nghĩa: Trình khách kết nối MCP của Mastra.
  - Why it matters - vì sao quan trọng: Lớp của Mastra dùng để cấu hình kết nối stdio đến các MCP server bên ngoài.
  - Relationship - liên hệ với khái niệm khác: Cung cấp phương thức `listTools()` bất đồng bộ để nạp các công cụ từ máy chủ vào mảng công cụ của tác tử.
- Term - thuật ngữ: generate (in Mastra)
  - Meaning - nghĩa: Phương thức sinh kết quả của Mastra Agent.
  - Why it matters - vì sao quan trọng: Cuộc gọi bất đồng bộ để gửi yêu cầu đến tác tử và nhận về kết quả sinh văn bản hoặc gọi tool.
  - Relationship - liên hệ với khái niệm khác: Tương đương với `run()` trong MAF hay `arun()` trong Agno.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình nạp tools từ MCP server vào Mastra Agent:
1. Input: Khởi tạo đối tượng MCPClient chứa thông tin filesystem server.
2. Processing steps:
   - Gọi phương thức bất đồng bộ `await filesystem.listTools()`.
   - Trích xuất danh sách các công cụ mà máy chủ filesystem cung cấp.
   - Sử dụng cú pháp spread (trải rộng) của ES6 để gộp chung với các board tools tự viết: `{ ...boardTools, ...(await filesystem.listTools()) }`.
   - Truyền danh sách gộp này vào thuộc tính `tools` khi khởi tạo `new Agent()`.
3. Output: Tác tử được trang bị đầy đủ cả công cụ quản lý board SQLite và công cụ tương tác file system.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Clean Stdio Configuration (stderr ignore)
  - Purpose - mục đích: Chuyển hướng stderr của tiến trình con MCP sang chế độ bỏ qua (ignore) trực tiếp trong tham số cấu hình của Mastra mà không cần monkey patch hay subclass janky.
  - When to use - dùng khi nào: Cấu hình `servers` parameters khi khởi tạo `new MCPClient` trong Mastra.
  - Trade-off - đánh đổi: Log khởi động của MCP server sẽ bị bỏ qua hoàn toàn.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [tools.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/tools.ts)
- Purpose - mục đích: Định nghĩa các công cụ SQLite board và MCP filesystem server.
- Key logic - logic chính: Sử dụng `createTool` với Zod input schemas để bọc board logic, và `MCPClient` để bọc filesystem server.
- Important lines / functions:
  - `export const planSteps = createTool({ id: "plan_steps", inputSchema: z.object({ goalId: z.number(), steps: z.array(z.string()) }), execute: async ({ goalId, steps }) => ... })` (L26-31): Cấu hình tool có schema đầu vào chặt chẽ gồm kiểu number và mảng string.
  - `export function makeFilesystem(dir = WORKSPACE): MCPClient` (L55-66): Hàm khởi tạo kết nối MCPClient chạy stdio.
  - `stderr: "ignore"` & `cwd: dir` (L61-62): Cấu hình sạch sẽ trực tiếp trên đối tượng server parameters giúp chạy ổn định trên Windows Jupyter.

### File: [step4.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/step4.ts)
- Purpose - mục đích: Script chạy thử nghiệm tích hợp MCP.
- Key logic - logic chính: Nạp MCP filesystem client, list tools và cắm vào agent để đọc/tóm tắt file notes.txt.
- Important lines / functions:
  - `tools: { ...(await filesystem.listTools()) }` (L23): Lấy danh sách công cụ từ MCP server và cắm vào agent.
  - `await worker.generate("Read notes.txt and summarize it in one short sentence.")` (L26): Chạy tác tử với yêu cầu đọc file.
  - `await filesystem.disconnect()` (L27): Đóng kết nối máy chủ MCP chủ động sau khi hoàn thành.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Stdio stderr ignore (Mastra style)
  - Pros: Cực kỳ sạch sẽ, cấu hình trực tiếp trên schema chính thức của framework, không cần viết thêm mã code hack hệ thống hay monkey patch.
  - Cons: Không có.
  - When to choose: Lựa chọn duy nhất và khuyến nghị khi cấu hình kết nối MCP server chạy stdio với Mastra.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi crash hoặc treo tiến trình npx khi chạy step 4.
  - Root cause: Quên đóng kết nối của MCP client sau khi hoàn thành tác vụ chạy agent.
  - Symptom: Tiến trình Node.js không thể thoát và terminal bị treo (hang) ở dòng lệnh cuối cùng.
  - Fix / prevention: Luôn gọi phương thức bất đồng bộ `await filesystem.disconnect()` ngay sau khi agent hoàn thành lệnh generate để giải phóng kết nối stdio.

## 11. Knowledge Extension - Kiến thức mở rộng
Vercel AI SDK sử dụng định dạng dữ liệu chuẩn của OpenAI dưới nền tảng. Khi Mastra chuyển đổi Zod schema thành JSON schema, nó tuân thủ chính xác đặc tả OpenAPI giúp mô hình ngôn ngữ lớn đọc hiểu tham số với độ chính xác cao nhất.

## 12. Study Pack - Gói ôn tập
### Must remember
- Mastra Agent nhận system prompt qua thuộc tính `instructions` (số nhiều).
- `createTool` là hàm định nghĩa tool, nhận `inputSchema` khai báo qua Zod.
- Sử dụng cú pháp spread `{ ...boardTools, ...(await filesystem.listTools()) }` để gộp các công cụ.
- Gọi `filesystem.disconnect()` để đóng tiến trình con MCP an toàn.

### Self-check questions
1. Trình bày cấu trúc khai báo một tool bằng hàm `createTool` trong Mastra?
2. Tại sao cấu hình MCP stdio server của Mastra được coi là sạch sẽ nhất tuần học?
3. Cách thức gộp các công cụ tự viết và các công cụ từ MCP server để truyền vào Mastra Agent?

### Flashcards
- Q: Hàm dùng để tạo công cụ tùy biến trong Mastra là gì?
  A: `createTool()`.
- Q: Lệnh dùng để đóng kết nối máy chủ MCP client trong Mastra là gì?
  A: `disconnect()`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình.

---

# 116. Day 4 - Run the Mastra Agent Loop and Explore Mastra Studio

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([step5.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/step5.ts), [worker.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/worker.ts), [tools.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/tools.ts))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md), [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day3_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Script thực thi `step5.ts` chạy hoàn chỉnh vòng lặp và tạo thành công file spanish.txt.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hoàn thành bước 5: Chạy vòng lặp tác tử dịch thuật tự chủ hoàn chỉnh trong tệp `step5.ts` bằng lệnh `npm run step5`.
- Tác tử tự vạch checklist steps trên board SQLite, sử dụng công cụ MCP đọc notes.txt, dịch sang tiếng Tây Ban Nha, ghi vào file spanish.txt và tick hoàn thành task.
- Mastra duy trì connection pool (nhóm kết nối mô hình) chạy ngầm, do đó bắt buộc gọi `process.exit(0)` thủ công ở cuối script để thoát tiến trình Node.js hoàn toàn.
- Khởi chạy visual developer studio cục bộ của Mastra bằng lệnh `npm run dev` (hoặc `npx mastra dev`) trên cổng `4111`.
- Giao diện Mastra Studio cho phép trò chuyện trực quan với agent và theo dõi chi tiết dấu vết (trace logs) các tool call thời gian thực rất mượt mà.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách thức vận hành vòng lặp tác tử tự chủ dịch thuật và cập nhật SQLite board trong môi trường Node.js.
  - Hiểu các tính năng hỗ trợ phát triển của giao diện Mastra Studio.
- Practical goals - mục tiêu thực hành:
  - Khởi chạy thành công vòng lặp tác tử bằng lệnh `npm run step5`.
  - Khởi động và tương tác với tác tử thông qua Mastra Studio Web UI trên cổng 4111.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao cần gọi `process.exit(0)` chủ động ở cuối script chạy tác tử Mastra.
  - Cách debug luồng đi của tác tử thông qua Mastra Studio.

## 4. Previous Context - Liên hệ với bài trước
Bài học này khép lại Day 4 và hoàn thiện toàn bộ quy trình 5 bước xây dựng tác tử trên Mastra, làm bàn đạp cho Day 5 - Project Agent Loop lớn ở cuối tuần.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Mastra Studio
  - Meaning - nghĩa: Giao diện phát triển và gỡ lỗi cục bộ của Mastra.
  - Why it matters - vì sao quan trọng: Cung cấp playground (môi trường chạy thử) trực quan để chat với agent, xem cấu hình tools và theo dõi vết gọi API trực quan.
  - Relationship - liên hệ với khái niệm khác: Tương tự như `adk web` của Google ADK nhưng chuyên biệt cho Mastra.
- Term - thuật ngữ: process.exit(0)
  - Meaning - nghĩa: Lệnh thoát tiến trình thành công trong Node.js.
  - Why it matters - vì sao quan trọng: Ngắt kết nối các tiến trình ngầm và giải phóng RAM chủ động khi chương trình đã hoàn thành nhiệm vụ.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình chạy tác tử dịch thuật trong Mastra Studio:
1. Input: Khởi chạy dev studio bằng lệnh `npm run dev` trên terminal.
2. Processing steps:
   - Mở trình duyệt truy cập `http://localhost:4111`.
   - Chọn tác tử `Worker` trong danh sách agents hiển thị.
   - Nhập thông điệp yêu cầu tác tử làm việc: "Go ahead and work your board".
   - Tác tử tự kích hoạt vòng lặp gọi các công cụ SQLite board và filesystem.
   - Studio ghi nhận trực quan từng bước gọi tool, thời gian phản hồi và payload JSON tương ứng.
3. Output: Trạng thái hoàn thành được trả về trên giao diện chat và lưu file thực tế trong workspace.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Controlling execution steps (maxSteps)
  - Purpose - mục đích: Thiết lập giới hạn tối đa số bước lặp của tác tử để tránh tình trạng LLM bị rơi vào vòng lặp vô hạn (infinite loop) gây tốn token khi gặp lỗi logic.
  - When to use - dùng khi nào: Truyền tham số `maxSteps` vào cấu hình tùy chọn của hàm `generate()` (ví dụ: `maxSteps: 25`).
  - Trade-off - đánh đổi: Tác tử sẽ bị ngắt giữa chừng nếu công việc thực sự đòi hỏi nhiều hơn số bước quy định.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [step5.ts](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/4_mastra/step5.ts)
- Purpose - mục đích: Chạy thử nghiệm vòng lặp tác tử hoàn chỉnh.
- Key logic - logic chính: Tạo tác tử, cắm tools, gọi generate giới hạn bước và chủ động ngắt tài nguyên để thoát chương trình.
- Important lines / functions:
  - `const filesystem = makeFilesystem();` (L39): Khởi tạo MCP filesystem server.
  - `tools: { ...boardTools, ...(await filesystem.listTools()) }` (L45): Cú pháp gộp tools.
  - `await worker.generate("Please work the pending goal on the board.", { maxSteps: 25 })` (L48): Thực thi loop, khống chế tối đa 25 bước lặp để bảo vệ token.
  - `await filesystem.disconnect();` (L49): Ngắt kết nối stdio của MCP client.
  - `process.exit(0);` (L58): Ép tiến trình Node.js kết thúc chủ động.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Mastra Dev Studio (Visual debugging)
  - Pros: Giao diện trực quan đẹp, dễ tương tác, xem vết gọi tool chi tiết dưới dạng cây (tree log) rất dễ gỡ lỗi.
  - Cons: Tốn tài nguyên RAM để duy trì server cục bộ.
  - When to choose: Lựa chọn tốt nhất khi phát triển cục bộ và cần debug luồng suy nghĩ phức tạp của tác tử Mastra.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Script chạy hoàn thành công việc nhưng terminal bị treo cứng không thoát.
  - Root cause: Mastra duy trì một connection pool kết nối với mô hình LLM để tối ưu hóa tốc độ các cuộc gọi sau, khiến tiến trình Node.js tiếp tục chạy ngầm chờ đợi.
  - Symptom: Command prompt không hiển thị lại dòng nhập lệnh mới mặc dù board đã in kết quả done.
  - Fix / prevention: Luôn thêm dòng `process.exit(0);` ở cuối file script chạy sản xuất (xem L58 của `step5.ts`).

## 11. Knowledge Extension - Kiến thức mở rộng
Mastra Studio sử dụng Next.js làm engine giao diện và chạy một REST API server ngầm để giao tiếp với các agent được đăng ký trong dự án. Bạn có thể nhúng các agent này trực tiếp vào ứng dụng Next.js thực tế bằng cách xuất cấu hình từ Mastra.

## 12. Study Pack - Gói ôn tập
### Must remember
- Chạy vòng lặp tác tử Mastra bằng lệnh `npm run step5`.
- Phải gọi `process.exit(0)` để kết thúc chương trình Node.js hoàn toàn.
- Lệnh khởi động Mastra Studio là `npm run dev`.
- Thuộc tính `maxSteps` giúp bảo vệ hệ thống khỏi vòng lặp vô hạn của LLM.

### Self-check questions
1. Tại sao Mastra Agent lại yêu cầu gọi `process.exit(0)` chủ động ở cuối mã nguồn?
2. Cách thức khởi động và các tính năng chính của Mastra Studio?
3. Thiết lập thuộc tính nào để bảo vệ hệ thống khỏi tình trạng tác tử bị lặp vô hạn tiêu tốn token?

### Flashcards
- Q: Lệnh dùng để khởi động Mastra Studio Web UI là gì?
  A: `npm run dev` (hoặc `npx mastra dev`).
- Q: Cấu hình tham số khống chế số bước chạy tối đa của Mastra Agent tên là gì?
  A: `maxSteps`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình cho bài học này.
