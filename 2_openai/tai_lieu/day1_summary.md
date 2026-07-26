# 32. Day 1 - OpenAI Agents SDK Intro and Async Python (asyncio) Explained

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`32. Day 1 - OpenAI Agents SDK Intro and Async Python (asyncio) Explained.txt`)
- Slide: Đã dùng (`FINAL Agents W2D1.pdf` - Trang 3, 4, 5, 6, 7, 8, 9)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: Không có (Đây là buổi học đầu tiên của khóa học)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các tài liệu hoàn toàn khớp nhau về mặt lý thuyết nền tảng của Async Python và giới thiệu chung về SDK.

## 2. Executive Summary - Tóm tắt cốt lõi
- OpenAI Agents SDK là một framework (khung phần mềm) mã nguồn mở, gọn nhẹ và linh hoạt, hỗ trợ nhiều mô hình ngôn ngữ lớn chứ không chỉ riêng mô hình của OpenAI.
- Thiết kế của SDK hướng tới việc giảm thiểu tối đa các abstraction (lớp trừu tượng) nhằm cung cấp một phương pháp lập trình code-first trực quan.
- Framework này là sự kế thừa trực tiếp từ Swarm - một dự án thử nghiệm trước đây của OpenAI dành cho hệ thống multi-agent.
- Lập trình bất đồng bộ Async Python thông qua thư viện `asyncio` là nền tảng hoạt động của hầu hết các framework dành cho AI Agent.
- Cú pháp `async def` chuyển đổi một hàm thông thường thành một `coroutine - chương trình đồng hành`, có thể tạm dừng và khôi phục hoạt động một cách chủ động.
- Từ khóa `await` chịu trách nhiệm lập lịch và chạy `coroutine` trên `event loop - vòng lặp sự kiện` đơn luồng.
- `Cooperative multitasking - đa nhiệm hợp tác` trong asyncio an sau và tránh được các race conditions (tình trạng tranh chấp tài nguyên) phức tạp của multi-threading truyền thống.
- Sử dụng `asyncio.gather` là kỹ thuật bắt buộc để thực thi song song các tác vụ I/O bound (ràng buộc vào/ra) như các cuộc gọi API đến LLM.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu định vị của OpenAI Agents SDK trong hệ sinh thái agent frameworks.
  - Hiểu cơ chế hoạt động của `event loop - vòng lặp sự kiện` và `coroutine - chương trình đồng hành` trong asyncio.
  - Phân biệt giữa `cooperative multitasking - đa nhiệm hợp tác` và `preemptive multitasking - đa nhiệm ưu tiên`.
- Practical goals - mục tiêu thực hành:
  - Nắm vững cú pháp khai báo `async def` và gọi hàm bất đồng bộ với `await`.
  - Phân biệt các kịch bản áp dụng asyncio (I/O bound) và multi-processing (CPU bound).
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao AI Agents lại cực kỳ phù hợp với lập trình bất đồng bộ.
  - Cách event loop quản lý việc chuyển đổi tác vụ khi gặp lệnh `await`.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này mở đầu cho Week 2 (tuần học về Agent Frameworks), kết thúc phần kiến thức nền tảng của Week 1 nơi học viên tự xây dựng agent loop thuần túy bằng code Python (no framework).

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: OpenAI Agents SDK
  - Meaning - nghĩa: Framework mã nguồn mở hỗ trợ phát triển AI Agent với thiết kế gọn nhẹ, code-first.
  - Why it matters - vì sao quan trọng: Giúp lập trình viên nhanh chóng xây dựng các hệ thống agent mà không bị che khuất bởi các lớp code phức tạp ẩn bên trong thư viện.
  - Relationship - liên hệ với khái niệm khác: Là phiên bản hoàn thiện của dự án Swarm trước đây.
- Term - thuật ngữ: Coroutine
  - Meaning - nghĩa: Một chương trình đồng hành được định nghĩa bằng cú pháp `async def`, có khả năng tạm dừng và khôi phục thực thi tại các điểm xác định.
  - Why it matters - vì sao quan trọng: Đây là đơn vị thực thi cơ bản trong lập trình bất đồng bộ Python, không trực tiếp chạy khi được gọi mà trả về một coroutine object.
  - Relationship - liên hệ với khái niệm khác: Được kích hoạt thực thi thực tế khi đi kèm từ khóa `await`.
- Term - thuật ngữ: Event loop - vòng lặp sự kiện
  - Meaning - nghĩa: Bộ điều phối chạy trên một luồng duy nhất, có nhiệm vụ quản lý, lập lịch và chạy các coroutines được đăng ký.
  - Why it matters - vì sao quan trọng: Giúp chạy đa nhiệm hiệu quả mà không cần tạo nhiều luồng hệ điều hành, tiết kiệm tài nguyên.
  - Relationship - liên hệ với khái niệm khác: Nhận quyền điều khiển khi một coroutine chạm tới từ khóa `await`.
- Term - thuật ngữ: Cooperative multitasking - đa nhiệm hợp tác
  - Meaning - nghĩa: Cơ chế đa nhiệm mà trong đó các tác vụ tự nguyện nhường quyền điều khiển (yield control) cho event loop khi rảnh rỗi.
  - Why it matters - vì sao quan trọng: Tránh được race conditions (tình trạng tranh chấp tài nguyên) vì tại một thời điểm chỉ có duy nhất một coroutine được chạy trên CPU.
  - Relationship - liên hệ với khái niệm khác: Đối lập với preemptive multitasking - đa nhiệm ưu tiên (nơi hệ điều hành tự động ngắt luồng để chuyển tác vụ).

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi bất đồng bộ của asyncio:
1. Input: Danh sách các coroutines được tạo ra từ hàm `async def`.
2. Processing steps:
   - Event loop khởi động trên luồng hiện tại của Python.
   - Các coroutine được lập lịch thực thi thông qua từ khóa `await` hoặc `asyncio.gather`.
   - Event loop chạy coroutine đầu tiên.
   - Khi coroutine gặp một tác vụ I/O bound (ví dụ: gửi request lên API của OpenAI) được đánh dấu bằng `await`, nó tạm dừng và nhường lại quyền điều khiển cho event loop.
   - Event loop kiểm tra hàng đợi và chạy coroutine tiếp theo đang sẵn sàng.
   - Khi API phản hồi, kết quả được trả về, event loop đưa coroutine ban đầu trở lại hàng đợi để tiếp tục chạy từ điểm tạm dừng.
3. Output: Kết quả thu được từ tất cả các coroutines sau khi hoàn thành.
4. Control flow / data flow: Luân chuyển đơn luồng, quyền điều khiển được nhường một cách tường minh qua `await`.
5. Decision points: Xác định tính chất công việc:
   - Nếu là I/O bound (chờ mạng, đọc ghi database) -> Sử dụng asyncio.
   - Nếu là CPU bound (tính toán toán học nặng) -> Sử dụng multiprocessing.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: asyncio.gather
  - Purpose - mục đích: Gom nhóm nhiều coroutines để chạy song song bất đồng bộ.
  - When to use - dùng khi nào: Khi cần gửi đồng thời nhiều request tới LLM mà không muốn chờ request này xong mới gửi request khác.
  - Trade-off - đánh đổi: Cần quản lý lỗi (exceptions) cẩn thận, vì nếu một coroutine bị crash mà không có cơ chế bắt lỗi phù hợp có thể làm gián đoạn toàn bộ quá trình thu thập kết quả.
  - Common mistake - lỗi dễ gặp: Truyền trực tiếp tên coroutine function (quên dấu ngoặc tròn `()`) vào gather thay vì truyền coroutine object được tạo ra từ việc gọi hàm.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Lập trình bất đồng bộ với AsyncIO
  - Pros: Rất nhẹ, tốn ít tài nguyên hệ thống, dễ dàng quản lý hàng ngàn kết nối mạng đồng thời, loại bỏ hoàn toàn lỗi tranh chấp luồng.
  - Cons: Không giải quyết được bài toán song song hóa thực sự trên phần cứng đa nhân đối với các tác vụ xử lý tính toán nặng.
  - When to choose: Lựa chọn tối ưu cho các AI Agent hoặc ứng dụng web chủ yếu gọi API ngoài (I/O bound).
- Option: Lập trình đa luồng / đa tiến trình (Multi-threading / Multi-processing)
  - Pros: Tận dụng tối đa sức mạnh phần cứng đa nhân CPU, thực hiện tính toán song song thực sự.
  - Cons: Overhead (chi phí vận hành) lớn, mã nguồn phức tạp, dễ phát sinh lỗi race conditions nếu quản lý bộ nhớ chung không tốt.
  - When to choose: Khi AI Agent cần thực thi các thuật toán tính toán toán học phức tạp trực tiếp trên máy chủ cục bộ (CPU bound).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Coroutine không thực thi mà chỉ trả về thông báo dạng `<coroutine object...>` trong console.
  - Root cause: Lập trình viên gọi hàm `async def` như một hàm Python thông thường mà quên đặt từ khóa `await` phía trước.
  - Symptom: Giá trị nhận được là đối tượng coroutine chứ không phải kết quả xử lý bên trong hàm.
  - Fix / prevention: Luôn kiểm tra kỹ mã nguồn và đảm bảo mọi lời gọi coroutine đều được đính kèm từ khóa `await`.

## 11. Knowledge Extension - Kiến thức mở rộng
- OpenAI Agents SDK được thiết kế hỗ trợ song song cả Python và TypeScript. Phiên bản TypeScript rất thích hợp khi xây dựng các backend server trên Node.js nhờ cơ chế bất đồng bộ non-blocking I/O tự nhiên của ngôn ngữ này.

## 12. Study Pack - Gói ôn tập
### Must remember
1. OpenAI Agents SDK là mã nguồn mở và hoạt động được với nhiều nhà cung cấp LLM khác nhau.
2. Hàm định nghĩa bằng `async def` trả về một coroutine object chứ không thực thi ngay lập tức.
3. Từ khóa `await` là bắt buộc để lập lịch chạy coroutine trên event loop.
4. Lập trình bất đồng bộ `asyncio` hoạt động trên cơ chế cooperative multitasking đơn luồng.
5. Dùng `asyncio.gather` để đồng thời thực hiện nhiều cuộc gọi bất đồng bộ.

### Self-check questions
1. Khác biệt cốt lõi giữa coroutine và hàm thông thường trong Python là gì?
2. Tại sao mô hình cooperative multitasking lại giúp tránh được race conditions?
3. Khi nào lập trình viên nên chọn multi-processing thay vì asyncio?

### Flashcards
- Q: Coroutine trong Python được tạo ra như thế nào?
  - A: Được tạo ra bằng cách định nghĩa hàm với từ khóa `async def` và gọi hàm đó kèm cặp ngoặc tròn `()`.
- Q: Tại sao gọi coroutine mà không dùng `await` thì hàm không chạy?
  - A: Vì việc gọi hàm chỉ mới khởi tạo đối tượng coroutine. Chỉ khi có `await`, đối tượng này mới được đưa vào event loop để lập lịch chạy thực sự.

### Interview Q&A nếu phù hợp
- Q: AsyncIO có giúp tăng tốc độ xử lý của một vòng lặp tính toán ma trận lớn không? Tại sao?
  - A: Không. Tác vụ tính toán ma trận là tác vụ CPU bound. Vì AsyncIO chỉ chạy trên một luồng đơn và dựa vào việc nhường quyền điều khiển khi chờ I/O, một tác vụ CPU bound chạy liên tục sẽ chặn (block) toàn bộ event loop, khiến không tác vụ nào khác chạy được. Trong trường hợp này cần sử dụng multi-processing.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 33. Day 1 - OpenAI Agents SDK Core Concepts - Agent, Trace and Runner.run

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`33. Day 1 - OpenAI Agents SDK Core Concepts - Agent, Trace and Runner.run.txt`)
- Slide: Đã dùng (`FINAL Agents W2D1.pdf` - Trang 9, 10, 11)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: Không có (Đây là buổi học đầu tiên của khóa học)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các khái niệm Agent, Tracing và Runner.run được trình bày thống nhất giữa slide giới thiệu và lời giải thích trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- OpenAI Agents SDK là một framework code-first gọn nhẹ, tối giản hóa tối đa các prompt ẩn (framework voodoo) để lập trình viên kiểm soát trực tiếp các prompt gửi đến mô hình.
- Đối tượng `Agent` được định nghĩa là sự kết hợp của một mô hình LLM, system prompt (được gọi là `instructions` trong SDK), và một bộ công cụ (`tools`).
- Vòng lặp agent loop được điều phối tự động thông qua phương thức `Runner.run()`.
- Khái niệm `application level turn - lượt ứng dụng` đại diện cho một chu kỳ chạy khép kín của `Runner.run` cho đến khi LLM hoàn thành tác vụ và đạt điểm dừng.
- Hỗ trợ hai phương pháp cộng tác chính giữa các agent: `agents as tools - agent đóng vai trò công cụ` và `handoffs - bàn giao ngữ cảnh`. Phương pháp `agents as tools` được ưu tiên nhờ tính tường minh và ít voodoo.
- `Guardrails - lan can bảo vệ` là cơ chế giám sát đầu vào và đầu ra để tăng tính ổn định cho Agent, có thể dễ dàng viết bằng code Python thuần túy.
- Quy tắc vàng trong thiết kế hệ thống agent: Luôn bắt đầu đơn giản nhất với duy nhất 1 agent, chỉ phân rã thành multi-agent khi thực sự có nhu cầu về nghiệp vụ hoặc prompt phân tách.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách cấu tạo của lớp `Agent` trong SDK.
  - Hiểu vai trò của `Runner` và cơ chế chạy vòng lặp agent loop trong một `application level turn`.
  - Phân biệt sự khác nhau giữa hai mô hình cộng tác: `agents as tools` và `handoffs`.
  - Nắm vững vai trò giám sát của `guardrails`.
- Practical goals - mục tiêu thực hành:
  - Biết cách cấu hình một Agent với model name, instructions và tools.
  - Nắm rõ 3 bước sử dụng SDK: 1. Tạo instance Agent -> 2. Wrap trong trace -> 3. Gọi Runner.run.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao framework voodoo có hại cho việc gỡ lỗi (debugging) các dự án Agent thực tế.
  - Tại sao "agents as tools" lại trực quan và dễ kiểm soát hơn "handoffs".

## 4. Previous Context - Liên hệ với bài trước
- Kế thừa bài giới thiệu tổng quan về asyncio ở bài 32, bài học này cung cấp các mô hình lớp đối tượng cốt lõi giúp học viên hình dung cấu trúc thiết kế của OpenAI Agents SDK trước khi bắt đầu viết code thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Agent class
  - Meaning - nghĩa: Lớp đối tượng cấu tạo từ LLM Model + Instructions + Tools.
  - Why it matters - vì sao quan trọng: Đây là đơn vị tư duy cơ bản, đóng gói hành vi và tài nguyên của một tác vụ cụ thể.
  - Relationship - liên hệ với khái niệm khác: Có thể được dùng như một tool của agent khác trong mô hình `agents as tools`.
- Term - thuật ngữ: Runner
  - Meaning - nghĩa: Bộ chạy trung tâm điều phối vòng lặp gọi LLM và thực thi công cụ.
  - Why it matters - vì sao quan trọng: Giúp tự động hóa toàn bộ quá trình lặp của Agent cho đến khi đạt điểm dừng mà lập trình viên không cần viết mã vòng lặp thủ công.
  - Relationship - liên hệ với khái niệm khác: Gọi thực thi bất đồng bộ bằng phương thức `Runner.run()`.
- Term - thuật ngữ: Application level turn - lượt ứng dụng
  - Meaning - nghĩa: Chu kỳ xử lý trọn vẹn của `Runner.run()` từ lúc nhận prompt ban đầu của user cho đến khi trả về kết quả cuối cùng.
  - Why it matters - vì sao quan trọng: Giúp phân biệt với các lượt gọi LLM nội bộ lẻ tẻ ở giữa (để gọi tool hoặc gọi sub-agent).
  - Relationship - liên hệ với khái niệm khác: Một application level turn có thể chứa nhiều cuộc hội thoại LLM/tool.
- Term - thuật ngữ: Tracing
  - Meaning - nghĩa: Tính năng observability (khả năng quan sát) ghi lại toàn bộ nhật ký tương tác của hệ thống agent.
  - Why it matters - vì sao quan trọng: Giúp nhà phát triển nắm được luồng đi chi tiết của dữ liệu để dễ dàng kiểm thử và debug lỗi.
  - Relationship - liên hệ với khái niệm khác: Được kích hoạt thông qua context manager `with trace()`.
- Term - thuật ngữ: Guardrails
  - Meaning - nghĩa: Các rào chắn bảo vệ để lọc dữ liệu đầu vào hoặc kiểm tra định dạng dữ liệu đầu ra của Agent.
  - Why it matters - vì sao quan trọng: Đảm bảo Agent hoạt động trong khuôn khổ an toàn và đáng tin cậy.
  - Relationship - liên hệ với khái niệm khác: Có thể viết bằng code Python thuần hoặc dùng các class tích hợp sẵn của SDK.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi của Runner.run:
1. Input: Agent object (chứa instructions, tools), user prompt (chuỗi text hoặc list tin nhắn).
2. Processing steps:
   - Runner gửi prompt kèm instructions của Agent lên LLM.
   - LLM phản hồi:
     - Nếu LLM trả về văn bản thuần -> Runner dừng vòng lặp và trả về kết quả.
     - Nếu LLM yêu cầu gọi tool -> Runner chặn tiến trình, tự động tìm và thực thi Python function tương ứng với các tham số do LLM cung cấp.
   - Runner lấy kết quả đầu ra của tool đưa lại vào lịch sử trò chuyện và gửi tiếp request lên LLM.
   - Chu kỳ lặp lại cho đến khi LLM quyết định dừng (không gọi tool nữa) và trả về text phản hồi.
3. Output: Kết quả hoàn thành lượt ứng dụng (final_output).
4. Control flow / data flow: Luồng tuần hoàn khép kín giữa Runner, LLM, và local functions của Python.
5. Decision points: Vòng lặp kết thúc khi LLM nhận đủ thông tin từ các tool và đưa ra câu trả lời cuối cùng bằng text.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Agents as tools
  - Purpose - mục đích: Thiết lập quan hệ phân cấp bằng cách biến một Agent con thành một công cụ mà Agent cha có thể gọi.
  - When to use - dùng khi nào: Khi hệ thống cần phân rã thành các tác vụ chuyên biệt, ví dụ như Manager Agent gọi Agent chuyên gia gửi email.
  - Trade-off - đánh đổi: Làm tăng thời gian xử lý và số lượng token tiêu thụ.
  - Common mistake - lỗi dễ gặp: Phân rã quá sớm khi hệ thống chưa đủ lớn.
- Technique - kỹ thuật: Guardrails viết tay bằng Python
  - Purpose - mục đích: Thiết lập kiểm soát an toàn bằng mã nguồn Python tùy biến thay vì dựa hoàn toàn vào thư viện bên ngoài.
  - When to use - dùng khi nào: Khi chỉ cần kiểm tra nhanh các bộ lọc đơn giản (ví dụ: cấm nhập/xuất từ khóa nhạy cảm).
  - Trade-off - đánh đổi: Phải tự duy trì mã nguồn logic kiểm tra.
  - Common mistake - lỗi dễ gặp: Cố gắng sử dụng các thư viện guardrail quá nặng nề cho các tác vụ kiểm tra đơn giản.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Cộng tác dạng "Agents as tools"
  - Pros: Rất ít framework voodoo, luồng dữ liệu minh bạch, dễ viết test và bảo trì.
  - Cons: Lập trình viên phải tự xử lý cấu trúc dữ liệu JSON để giao tiếp giữa các agent nếu cần tùy biến sâu.
  - When to choose: Là giải pháp tối ưu cho hầu hết các thiết kế multi-agent cơ bản.
- Option: Cộng tác dạng "Handoffs"
  - Pros: Chuyển giao hội thoại mượt mà, framework tự động quản lý ngữ cảnh.
  - Cons: Chứa nhiều prompt ẩn (framework voodoo) bên dưới, dễ gây ra hành vi không mong muốn và khó debug.
  - When to choose: Chỉ dùng khi muốn chuyển hẳn phiên chat của user từ agent này sang agent khác dựa trên ý định tự động của LLM.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Hệ thống multi-agent hoạt động cực kỳ chậm và tốn kém tài nguyên (token).
  - Root cause: Over-engineering (thiết kế quá mức phức tạp) do chia nhỏ hệ thống thành quá nhiều sub-agents khi nhiệm vụ thực chất chỉ cần 1 agent duy nhất xử lý.
  - Symptom: Agent liên tục gọi qua lại các agent con (ping-pong effect) mà không đi đến câu trả lời cuối cùng.
  - Fix / prevention: Tuân thủ nguyên tắc "Start Simple": Thiết lập 1 agent duy nhất để giải quyết vấn đề trước, chỉ nâng cấp lên multi-agent khi có cơ sở rõ ràng rằng 1 agent không thể quản lý nổi instructions hoặc tools.

## 11. Knowledge Extension - Kiến thức mở rộng
- Khái niệm "Framework Voodoo": Chỉ các tác vụ tự động viết prompt ẩn dưới nền của các thư viện (như LangChain). Dù tiện lợi lúc đầu, chúng gây khó khăn rất lớn cho lập trình viên trong việc tối ưu hóa hiệu năng, chỉnh sửa prompt và kiểm soát chi phí token trong các hệ thống thực tế.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Agent class đại diện cho combo: LLM Model + Instructions + Tools.
2. `Runner.run` quản lý vòng lặp agent loop và trả về kết quả sau một `application level turn`.
3. Tránh việc để framework tự viết prompt ngầm (framework voodoo).
4. Luôn thiết kế bắt đầu với 1 agent duy nhất.
5. "Agents as tools" là cơ chế cộng tác tường minh và được ưu chuộng hơn "Handoffs".

### Self-check questions
1. Định nghĩa chính xác của "instructions" trong OpenAI Agents SDK?
2. Sự khác biệt giữa "agents as tools" và "handoffs" trong thiết kế multi-agent?
3. Tại sao over-engineering hệ thống agent lại nguy hiểm?

### Flashcards
- Q: Ba bước cơ bản để chạy một Agent trong OpenAI Agents SDK là gì?
  - A: 1. Khởi tạo đối tượng Agent (định nghĩa model, instructions, tools); 2. (Tùy chọn) Kích hoạt tracing với context manager `with trace(...)`; 3. Thực thi bất đồng bộ `await Runner.run(...)`.
- Q: Tại sao "Runner" lại tự động dừng vòng lặp?
  - A: Runner dừng vòng lặp khi LLM trả về tin nhắn văn bản thuần túy và không có yêu cầu gọi công cụ (tool call) nào nữa.

### Interview Q&A nếu phù hợp
- Q: Làm thế nào để giải quyết vấn đề tin cậy (reliability) trong các hệ thống agent dùng OpenAI Agents SDK?
  - A: Ta thiết lập Guardrails để kiểm soát đầu vào/đầu ra. Thay vì dùng các framework phức tạp, ta có thể viết trực tiếp các hàm Python để tiền xử lý đầu vào (input validation) và hậu xử lý đầu ra (output parsing/validation) trước và sau lệnh `Runner.run()`. Điều này giúp code gọn gàng, rõ ràng và cực kỳ tin cậy.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 34. Day 1 - Build Your First Agent with OpenAI Agents SDK - Runner and Tracing

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`34. Day 1 - Build Your First Agent with OpenAI Agents SDK - Runner and Tracing.txt`)
- Slide: Đã dùng (`FINAL Agents W2D1.pdf` - Trang 11, 12, 13)
- Code: Đã dùng (`1_lab1.ipynb` - Part 1: lines 52 đến 177)
- Summary lịch sử: Không có (Đây là buổi học đầu tiên của khóa học)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các dòng code thực tế trong notebook Lab 1 hoàn toàn tương đồng với các bước thiết lập và phân tích trong transcript và slide.

## 2. Executive Summary - Tóm tắt cốt lõi
- Tên package chính thức đăng ký trên PyPI là `openai-agents` (sử dụng `pip install openai-agents` hoặc `uv add openai-agents`). Tránh tuyệt đối việc cài đặt gói `agents` vì đây là một thư viện reinforcement learning cũ, không liên quan và gây lỗi hệ thống.
- Các module cốt lõi của SDK như `Agent`, `Runner`, `trace` được import trực tiếp từ package `agents`.
- Khi khởi tạo Agent, `instructions` đóng vai trò là system prompt và `model` định nghĩa tên LLM (ví dụ: chuỗi ký tự `"gpt-5.4-mini"` cho mô hình OpenAI).
- `Runner.run` là một async function (hàm bất đồng bộ), trả về một coroutine object. Để thực thi, lập trình viên bắt buộc phải dùng từ khóa `await` trong môi trường bất đồng bộ.
- Phương thức `result.to_input_list()` chuyển đổi kết quả đầu ra thành danh sách lịch sử tin nhắn dạng list of dicts (OpenAI format), trong khi `result.final_output` chỉ trả về tin nhắn văn bản cuối cùng.
- Observability (Khả năng quan sát) được tích hợp sẵn thông qua block `with trace("Trace Name")`. Traces được lưu trữ và hiển thị trực quan miễn phí tại `platform.openai.com/traces` nếu biến môi trường `OPENAI_API_KEY` được thiết lập.
- Tracing hoạt động độc lập và hỗ trợ ghi nhận log của các mô hình phi OpenAI (như Gemini, Groq). Người dùng có thể cấu hình tắt trace qua biến môi trường hoặc tích hợp các nhà cung cấp khác như MLflow, LangFuse.
- Streaming kết quả đầu ra theo thời gian thực được hỗ trợ bằng cách dùng `Runner.run_streamed()` kết hợp vòng lặp bất đồng bộ `async for event in result.stream_events()` và lọc các sự kiện `ResponseTextDeltaEvent`.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách thức hoạt động của `Runner.run` và `Runner.run_streamed`.
  - Hiểu nguyên lý và cơ chế hoạt động của tính năng Tracing (observability) và sự độc lập của nó đối với LLM được chọn.
  - Phân biệt định dạng trả về của `to_input_list()` và `final_output`.
- Practical goals - mục tiêu thực hành:
  - Cài đặt thành công thư viện `openai-agents`.
  - Viết code khởi tạo Agent Jokester, thực thi Runner và in kết quả.
  - Cấu hình và xem traces trên OpenAI Platform dashboard.
  - Xây dựng vòng lặp streaming kết quả ra màn hình.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao phải sử dụng `await` khi gọi `Runner.run`.
  - Cách lọc các sự kiện trong stream events để chỉ lấy text delta.

## 4. Previous Context - Liên hệ với bài trước
- Hiện thực hóa trực tiếp các khái niệm lý thuyết về asyncio (bài 32) và Core Concepts (bài 33) vào thực hành viết code thực tế tại Part 1 của Lab 1.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: openai-agents package
  - Meaning - nghĩa: Tên gói đăng ký chính thức của OpenAI Agents SDK trên PyPI.
  - Why it matters - vì sao quan trọng: Tránh xung đột import do cài đặt nhầm thư viện cũ khác.
  - Relationship - liên hệ với khái niệm khác: Chứa module `agents` dùng để import các thành phần.
- Term - thuật ngữ: instructions
  - Meaning - nghĩa: Tham số truyền vào Agent biểu diễn system prompt.
  - Why it matters - vì sao quan trọng: Thiết lập hành vi, vai trò và quy tắc cho mô hình ngôn ngữ.
  - Relationship - liên hệ với khái niệm khác: Được đính kèm làm system message đầu tiên trong request API.
- Term - thuật ngữ: to_input_list()
  - Meaning - nghĩa: Phương thức trên đối tượng result của Runner trả về lịch sử tin nhắn dạng list of dicts.
  - Why it matters - vì sao quan trọng: Cần thiết để lập trình viên lưu giữ ngữ cảnh hội thoại phục vụ cho việc duy trì state/memory.
  - Relationship - liên hệ với khái niệm khác: Ngược với `final_output` chỉ lấy tin nhắn cuối cùng.
- Term - thuật ngữ: Tracing Platform
  - Meaning - nghĩa: Dashboard hiển thị trực quan chi tiết các agent traces tại `platform.openai.com/traces`.
  - Why it matters - vì sao quan trọng: Giúp lập trình viên debug luồng đi của dữ liệu, xem chi tiết thời gian phản hồi và các tham số gửi đi một cách đồ họa.
  - Relationship - liên hệ với khái niệm khác: Ghi nhận dữ liệu được bao bọc bởi context manager `with trace()`.
- Term - thuật ngữ: Runner.run_streamed
  - Meaning - nghĩa: Phương thức thực thi agent loop dưới dạng stream (truyền phát).
  - Why it matters - vì sao quan trọng: Cải thiện trải nghiệm người dùng (UX) nhờ việc hiển thị văn bản ngay khi mô hình đang generate mà không phải chờ đợi toàn bộ câu trả lời hoàn thành.
  - Relationship - liên hệ với khái niệm khác: Trả về một iterator bất đồng bộ chứa các stream events.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi Streaming kết quả đầu ra:
1. Input: Agent object, prompt yêu cầu của user.
2. Processing steps:
   - Gọi phương thức `Runner.run_streamed(agent, input=prompt)`.
   - Khởi động vòng lặp bất đồng bộ: `async for event in result.stream_events():`.
   - Trong mỗi vòng lặp, kiểm tra sự kiện: nếu `event.type == "raw_response_event"` và `isinstance(event.data, ResponseTextDeltaEvent)` -> Trích xuất text delta: `event.data.delta`.
   - In text delta ra màn hình sử dụng `print(event.data.delta, end="", flush=True)`.
3. Output: Văn bản được hiển thị dần trên console theo thời gian thực.
4. Control flow / data flow: Luồng dữ liệu stream liên tục từ API về Event loop rồi ra màn hình.
5. Decision points: Vòng lặp dừng khi kết thúc stream event từ API.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: with trace()
  - Purpose - mục đích: Bao bọc cuộc gọi agent loop trong một trace định danh để lưu nhật ký tương tác đồ họa.
  - When to use - dùng khi nào: Trong quá trình phát triển và kiểm thử hệ thống agent.
  - Trade-off - đánh đổi: Dữ liệu prompt/response được gửi lên máy chủ OpenAI, có thể vi phạm các chính sách bảo mật thông tin nội bộ của doanh nghiệp.
  - Common mistake - lỗi dễ gặp: Quên thiết lập `OPENAI_API_KEY` khiến hệ thống không thể đẩy dữ liệu trace lên platform.
- Technique - kỹ thuật: async for event in result.stream_events()
  - Purpose - mục đích: Lặp bất đồng bộ qua các sự kiện stream trả về từ API.
  - When to use - dùng khi nào: Khi phát triển ứng dụng chatbot thời gian thực.
  - Trade-off - đánh đổi: Mã nguồn xử lý phức tạp hơn so với việc đọc text tĩnh.
  - Common mistake - lỗi dễ gặp: Quên sử dụng từ khóa `async for` mà sử dụng `for` đồng bộ, gây lỗi cú pháp.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/1_lab1.ipynb#L57-172)
- Purpose - mục đích: Khởi tạo Agent Jokester, thực thi Runner.run đồng bộ/bất đồng bộ, thực hiện Tracing và Streaming.
- Key logic - logic chính:
  - Dòng 97: Tạo agent Jokester với model gpt-5.4-mini.
  - Dòng 108: Chạy `Runner.run` bằng từ khóa `await` trong môi trường async.
  - Dòng 146: Thêm observability bằng cách bao bọc lệnh `Runner.run` trong block `with trace("Telling a joke")`.
  - Dòng 168: Sử dụng `Runner.run_streamed` kết hợp với `async for event in result.stream_events()` để đọc các text delta của `ResponseTextDeltaEvent`.
- Important lines / functions:
  - `from agents import Agent, Runner, trace` (Dòng 63)
  - `await Runner.run(agent, "...")` (Dòng 108)
  - `result.final_output` (Dòng 119)
  - `result.to_input_list()` (Dòng 130)
  - `with trace("..."):` (Dòng 146)
  - `Runner.run_streamed(...)` (Dòng 168)
  - `async for event in result.stream_events():` (Dòng 169)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Nhập các thư viện cốt lõi từ SDK
  from agents import Agent, Runner, trace
  
  # Khởi tạo đối tượng Agent
  agent = Agent(name="Jokester", instructions="You are a joke teller", model="gpt-5.4-mini")
  
  # Chạy Agent bất đồng bộ và lấy kết quả
  result = await Runner.run(agent, "Tell a joke about Autonomous AI Agents")
  
  # In ra câu trả lời cuối cùng
  print(result.final_output)
  
  # Lấy toàn bộ lịch sử tin nhắn dạng list of dicts
  result.to_input_list()
  
  # Thêm tracing để xem trên dashboard OpenAI
  with trace("Telling a joke"):
      result = await Runner.run(agent, "Tell a joke about Autonomous AI Agents")
      
  # Streaming kết quả đầu ra
  result = Runner.run_streamed(agent, input="Please tell me 5 jokes about AI Agents.")
  async for event in result.stream_events():
      # Kiểm tra sự kiện trả về có phải là text delta của response không
      if event.type == "raw_response_event" and isinstance(event.data, ResponseTextDeltaEvent):
          print(event.data.delta, end="", flush=True)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Tracing mặc định lên OpenAI Platform
  - Pros: Tiện lợi, giao diện đẹp, miễn phí, không cần cấu hình cài đặt server.
  - Cons: Dữ liệu prompt được đẩy lên máy chủ OpenAI, có thể vi phạm bảo mật dữ liệu khách hàng.
  - When to choose: Phù hợp cho quá trình học tập, thử nghiệm cá nhân hoặc phát triển MVP.
- Option: Tùy biến Tracing (LangFuse, MLflow, Custom Tracer)
  - Pros: Bảo mật cao (có thể tự host), tích hợp tốt với hạ tầng doanh nghiệp.
  - Cons: Cần tốn chi phí hạ tầng và thời gian viết mã kết nối/cài đặt.
  - When to choose: Lựa chọn bắt buộc cho các dự án thương mại sản xuất (production).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Cài đặt nhầm thư viện dẫn đến lỗi import không có `Agent`, `Runner`.
  - Root cause: Chạy lệnh `pip install agents` thay vì `pip install openai-agents`.
  - Symptom: Lỗi `ImportError` hoặc `ModuleNotFoundError` xuất hiện khi chạy code.
  - Fix / prevention: Luôn ghi nhớ chạy `uv add openai-agents` hoặc `pip install openai-agents`. Nếu đã lỡ cài nhầm, thực hiện gỡ cài đặt: `pip uninstall agents` rồi cài lại gói chính xác.
- Failure mode: Quên từ khóa `async for` khi xử lý stream events dẫn đến lỗi cú pháp hoặc chương trình bị treo.
  - Root cause: Sử dụng vòng lặp `for` đồng bộ thông thường cho một generator bất đồng bộ.
  - Symptom: Python báo lỗi `TypeError: 'async_generator' object is not iterable`.
  - Fix / prevention: Luôn dùng `async for` khi lặp qua `result.stream_events()`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Mặc dù Tracing là dịch vụ của OpenAI, nó vẫn ghi lại đầy đủ vết hoạt động khi bạn sử dụng các mô hình ngôn ngữ lớn khác (như Gemini hay Llama thông qua các provider khác) trong SDK, miễn là biến môi trường `OPENAI_API_KEY` được cung cấp làm mã định danh tài khoản.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Gói PyPI chính thức là `openai-agents`.
2. Gọi `Runner.run` phải dùng `await`.
3. `to_input_list()` trả về danh sách tin nhắn dạng OpenAI list of dicts.
4. Tracing được quản lý qua `with trace("Trace Name")`.
5. Streaming sử dụng `Runner.run_streamed` kết hợp `async for`.

### Self-check questions
1. Tại sao lệnh `pip install agents` lại là sai lầm phổ biến khi tiếp cận SDK này?
2. Làm thế nào để lấy được danh sách toàn bộ các message gửi và nhận trong lượt chạy Runner?
3. Tracing có hoạt động khi ta cấu hình Agent sử dụng mô hình Gemini không?

### Flashcards
- Q: Tác dụng của `ResponseTextDeltaEvent` trong lập trình stream?
  - A: Là lớp sự kiện chứa phần văn bản (delta) mới được tạo ra từ LLM, dùng để in dần kết quả ra màn hình.
- Q: Xem các agent traces của OpenAI ở đâu?
  - A: Truy cập trang web `platform.openai.com/traces` sau khi đăng nhập tài khoản OpenAI đã liên kết API key.

### Interview Q&A nếu phù hợp
- Q: Làm thế nào để tắt hoàn toàn tính năng Tracing lên OpenAI Platform vì lý do bảo mật dữ liệu doanh nghiệp?
  - A: Bạn có thể tắt tracing bằng cách đặt biến môi trường `OPENAI_TRACING_ENABLED=false` trong file `.env` hoặc tắt trực tiếp bằng code Python trước khi gọi runner.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 35. Day 1 - Add Tools to an Agent with the function_tool Decorator

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Không có (File transcript `35. Day 1 - Add Tools to an Agent with the function_tool Decorator.txt` bị trống, dung lượng 68 bytes)
- Slide: Đã dùng (`FINAL Agents W2D1.pdf` - Trang 2, 10, 11)
- Code: Đã dùng (`1_lab1.ipynb` - Part 2: lines 178 đến 308)
- Summary lịch sử: Không có (Đây là buổi học đầu tiên của khóa học)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Do transcript bị trống, nội dung kỹ thuật cốt lõi và các ví dụ thực hành được khôi phục và đối chiếu hoàn toàn dựa trên mã nguồn Lab 1 (Part 2) và Slide. Các tài liệu này nhất quán tuyệt đối về cú pháp và logic.

## 2. Executive Summary - Tóm tắt cốt lõi
- OpenAI Agents SDK cung cấp `@function_tool` decorator để chuyển đổi nhanh một hàm Python thông thường thành một công cụ (tool) tương thích với Agent.
- Loại bỏ hoàn toàn sự phiền toái khi viết JSON schema thủ công (no janky JSON). SDK tự động suy luận JSON schema mô tả tham số dựa trên Python type hints và docstring của hàm.
- Docstring của hàm đóng vai trò là phần mô tả công dụng (description) của công cụ, giúp LLM đọc hiểu khi nào nên kích hoạt công cụ đó.
- Type hints định hình kiểu dữ liệu của đối số đầu vào (ví dụ: `message: str`), hướng dẫn LLM truyền đúng kiểu dữ liệu khi gọi API.
- Tích hợp công cụ vào Agent dễ dàng bằng cách truyền danh sách đối tượng tool vào tham số `tools` khi khởi tạo: `Agent(..., tools=[push_tool])`.
- Phân tích ví dụ gửi thông báo đẩy (push notification) tới điện thoại thông qua Pushover API dùng hàm `push_tool(message: str) -> str`.
- Runner tự động điều khiển việc bắt yêu cầu gọi tool từ LLM, chạy hàm Python nội bộ trên máy, và nạp kết quả trả về vào ngữ cảnh để LLM tiếp tục xử lý.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động của `@function_tool` decorator.
  - Hiểu cách SDK tự động trích xuất JSON schema cho Function Calling từ code Python (docstring & type hints).
  - Nắm vững luồng trao đổi dữ liệu khi Agent thực hiện gọi công cụ.
- Practical goals - mục tiêu thực hành:
  - Thực hành viết một Python function, bọc trong `@function_tool` decorator.
  - Khởi tạo Agent Notifier, cấu hình biến môi trường `.env` (`PUSHOVER_USER`, `PUSHOVER_TOKEN`), và gọi Agent thực thi gửi notification.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao việc thiếu docstring hoặc type hints trên hàm có `@function_tool` lại dẫn đến lỗi của Agent.
  - Cách xem mô tả của công cụ qua thuộc tính `.description`.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này mở rộng tính năng của Agent được giới thiệu ở bài 34. Bằng cách thêm `tools`, Agent không chỉ trả lời văn bản tĩnh mà có khả năng tương tác, gọi API ngoài và thực thi các hành động thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: @function_tool decorator
  - Meaning - nghĩa: Trình trang trí hàm Python để đăng ký hàm đó như một công cụ của Agent.
  - Why it matters - vì sao quan trọng: Giúp lập trình viên viết code công cụ nhanh chóng, sạch sẽ và an toàn mà không phải thiết lập cấu trúc JSON phức tạp.
  - Relationship - liên hệ với khái niệm khác: Tự động phân tích chữ ký hàm (function signature) để sinh JSON schema gửi lên API OpenAI.
- Term - thuật ngữ: Docstring
  - Meaning - nghĩa: Chuỗi văn bản chú thích đặt ở đầu thân hàm Python.
  - Why it matters - vì sao quan trọng: Được trích xuất thành trường mô tả công năng công cụ gửi cho LLM. Nếu viết không rõ nghĩa, LLM có thể gọi nhầm công cụ.
  - Relationship - liên hệ với khái niệm khác: Tự động ánh xạ vào thuộc tính `tool.description`.
- Term - thuật ngữ: Type hints
  - Meaning - nghĩa: Khai báo kiểu dữ liệu của biến/tham số đầu vào và đầu ra trong Python (như `param: str`).
  - Why it matters - vì sao quan trọng: Cung cấp kiểu dữ liệu của tham số cho JSON schema, giúp LLM truyền tham số chính xác.
  - Relationship - liên hệ với khái niệm khác: Pydantic đứng sau phân tích type hints này để sinh schema.
- Term - thuật ngữ: Pushover API
  - Meaning - nghĩa: Dịch vụ API trung gian cho phép gửi thông báo đẩy tức thời tới thiết bị di động.
  - Why it matters - vì sao quan trọng: Được chọn làm ví dụ minh họa trực quan trong lab về khả năng tương tác ngoại vi của Agent.
  - Relationship - liên hệ với khái niệm khác: Sử dụng thư viện `requests` để POST payload gồm `user`, `token`, và `message`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình tự động gọi công cụ của Runner:
1. Input: Agent chứa `push_tool`, user prompt "Notify the user that the pizza is here".
2. Processing steps:
   - Runner gửi prompt và instructions của Agent lên LLM kèm danh sách công cụ đã chuyển sang JSON schema.
   - LLM phân tích ngữ cảnh, nhận diện yêu cầu gửi thông báo đẩy trùng khớp với docstring mô tả của `push_tool`.
   - LLM phản hồi yêu cầu gọi công cụ: `call push_tool(message="The pizza is here")`.
   - Runner nhận yêu cầu, tạm ngưng gọi LLM, chuyển giao quyền thực thi xuống máy cục bộ chạy hàm `push_tool` trong Python.
   - Hàm `push_tool` gửi HTTP request đến Pushover API, nhận về status code 200, và trả về string: `"Push sent with API status code 200"`.
   - Runner đóng gói chuỗi kết quả này thành tin nhắn role="tool" và gửi tiếp request lên LLM.
   - LLM nhận kết quả, nhận định tác vụ đã thành công, đưa ra văn bản tổng hợp cuối cùng.
3. Output: Output hiển thị `final_output` xác nhận gửi tin nhắn và notification xuất hiện trên thiết bị di động.
4. Control flow / data flow: Luồng đi tuần hoàn: LLM (Cloud) -> Runner -> Python function (Local) -> API ngoài -> Runner -> LLM (Cloud).
5. Decision points: LLM tự động quyết định gọi công cụ hay không dựa vào việc đối chiếu docstring của công cụ với yêu cầu của user.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: @function_tool
  - Purpose - mục đích: Biến hàm Python thành công cụ Agent tự động sinh JSON schema.
  - When to use - dùng khi nào: Khi muốn Agent có thêm khả năng đọc/ghi file, truy cập DB, gọi API ngoài, thực thi tính toán.
  - Trade-off - đánh đổi: Đòi hỏi lập trình viên phải ghi chép docstring và type hints cực kỳ cẩn thận và rõ nghĩa.
  - Common mistake - lỗi dễ gặp: Quên viết docstring mô tả chi tiết công cụ làm gì, khiến LLM không bao giờ kích hoạt công cụ đó hoặc truyền sai tham số.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/1_lab1.ipynb#L178-294)
- Purpose - mục đích: Thiết lập công cụ `push_tool` gửi thông báo qua Pushover API và tích hợp vào Agent Notifier.
- Key logic - logic chính:
  - Dòng 248: Sử dụng decorator `@function_tool` trên hàm `push_tool(message: str) -> str`.
  - Dòng 281: Tạo Agent Notifier có truyền `push_tool` vào tham số `tools`.
  - Dòng 290: Thực thi `Runner.run` trong trace "Pizza has arrived" để gửi thông báo đẩy.
- Important lines / functions:
  - `@function_tool` (Dòng 248)
  - `def push_tool(message: str) -> str:` (Dòng 249)
  - `tools=[push_tool]` (Dòng 281)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Đăng ký hàm Python thành công cụ của Agent
  @function_tool
  def push_tool(message: str) -> str:
      # Docstring dưới đây rất quan trọng, nó mô tả cho LLM biết công cụ này làm gì
      """ Send the given message to the user as a push notification """
      # Chuẩn bị payload gửi tới Pushover API
      payload = {"user": pushover_user, "token": pushover_token, "message": message}
      # Thực hiện cuộc gọi API thực tế tới Pushover
      result = requests.post(pushover_url, data=payload).status_code
      # Trả về chuỗi thông báo kết quả cho Agent đọc
      return f"Push sent with API status code {result}"
      
  # Khởi tạo Agent Notifier có tích hợp công cụ push_tool
  notifier = Agent(
      name="Notifier", 
      model="gpt-5.4-mini", 
      instructions="You notify the user upon request", 
      tools=[push_tool]
  )
  
  # Chạy Agent trong trace để kiểm tra tính năng gửi thông báo
  with trace("Pizza has arrived"):
      result = await Runner.run(notifier, "Notify the user that the pizza is here")
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Tạo công cụ bằng decorator `@function_tool`
  - Pros: Tối giản code, phát triển cực nhanh, không viết JSON schema thủ công.
  - Cons: Không kiểm soát chi tiết từng trường JSON của schema ngoài việc dựa vào docstring/type hints.
  - When to choose: Lựa chọn khuyến nghị tốt nhất cho hầu hết mọi tác vụ local trong Python.
- Option: Viết JSON schema thủ công cho tool call
  - Pros: Kiểm soát tuyệt đối từng mô tả tham số, định dạng dữ liệu đầu ra và cấu trúc schema.
  - Cons: Code dài dòng, dễ xảy ra lỗi cú pháp, khó bảo trì.
  - When to choose: Chỉ khi làm việc với API thô hoặc không sử dụng ngôn ngữ Python.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: LLM không bao giờ kích hoạt công cụ hoặc truyền sai kiểu dữ liệu của tham số.
  - Root cause: Hàm Python thiếu docstring hoặc không khai báo type hints cho tham số đầu vào.
  - Symptom: Mô hình ngôn ngữ báo lỗi, hoặc tự đoán mò đối số, hoặc trả về kết quả sai lệch.
  - Fix / prevention: Luôn đảm bảo mọi hàm được bọc bởi `@function_tool` đều được khai báo rõ ràng kiểu dữ liệu của tất cả tham số đầu vào, kiểu trả về và docstring mô tả chi tiết chức năng.

## 11. Knowledge Extension - Kiến thức mở rộng
- Cơ chế tự động trích xuất signature hàm của SDK hoạt động dựa trên thư viện Pydantic. Pydantic chịu trách nhiệm kiểm tra kiểu dữ liệu đầu vào và sinh ra JSON schema chuẩn để gửi lên API của OpenAI.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Sử dụng decorator `@function_tool` để biến hàm Python thành công cụ.
2. Docstring của hàm là description của công cụ.
3. Type hints định nghĩa kiểu dữ liệu cho tham số của công cụ.
4. Tích hợp công cụ bằng cách truyền vào danh sách `tools=[...]` của Agent.
5. Không cần viết JSON schema thủ công.

### Self-check questions
1. Tại sao docstring của hàm Python lại cực kỳ quan trọng khi sử dụng `@function_tool`?
2. Runner đóng vai trò gì khi LLM gửi yêu cầu gọi công cụ (tool call)?
3. Kiểu dữ liệu trả về của hàm Python (return value) được chuyển giao cho LLM như thế nào?

### Flashcards
- Q: Làm thế nào để xem mô tả công cụ đã được SDK trích xuất?
  - A: Truy cập thuộc tính `.description` của đối tượng công cụ (ví dụ: `push_tool.description`).
- Q: Các biến môi trường nào cần thiết để thực hiện gửi Pushover notification?
  - A: Cần thiết lập `PUSHOVER_USER` và `PUSHOVER_TOKEN` trong file `.env`.

### Interview Q&A nếu phù hợp
- Q: Nếu hàm Python của bạn trả về một JSON phức tạp hoặc danh sách đối tượng thay vì một chuỗi text, LLM có hiểu được không?
  - A: Có. Runner sẽ tự động serialization (tuần tự hóa) kết quả trả về của hàm Python thành chuỗi JSON và gửi lên cho LLM. LLM hoàn toàn có khả năng phân tích chuỗi JSON này để lấy thông tin cần thiết.

## 13. Missing Inputs - Còn thiếu gì
- Transcript của bài 35 bị trống (68 bytes). Tuy nhiên, thông tin đã được khôi phục trọn vẹn và chính xác nhờ phân tích file slide và code Part 2 trong [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/1_lab1.ipynb#L178-308).

---

# 37. Day 1 - Adding Memory to Agents with Sessions and SQLiteSession

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`37. Day 1 - Adding Memory to Agents with Sessions and SQLiteSession.txt`)
- Slide: Đã dùng (`FINAL Agents W2D1.pdf` - Trang 10, 14)
- Code: Đã dùng (`1_lab1.ipynb` - Part 3: lines 309 đến 465)
- Summary lịch sử: Không có (Đây là buổi học đầu tiên của khóa học)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các ví dụ so sánh giữa memory thủ công và SQLiteSession trong notebook trùng khớp hoàn hảo với diễn giải trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Mặc định, các lời gọi `Runner.run` độc lập đều bắt đầu từ một trạng thái trống hoàn toàn (blank slate/stateless), ngay cả khi gọi lại cùng một đối tượng Agent.
- Ngữ cảnh trò chuyện chỉ được lưu giữ bên trong một lượt chạy Runner khép kín (application level turn).
- Hai cách tiếp cận chính để duy trì ngữ cảnh trò chuyện (memory) giữa các lần gọi Runner:
  1. Quản lý thủ công (Brute force): Lấy lịch sử hội thoại từ `result.to_input_list()`, nối thêm tin nhắn mới của user thành danh sách dicts, rồi truyền toàn bộ danh sách này vào lệnh `Runner.run()`. Cách này cho phép lưu trữ lịch sử ở bất kỳ đâu (Flat file, S3, MongoDB, Redis).
  2. Sử dụng `SQLiteSession` tích hợp của SDK để tự động lưu trữ và nạp lại lịch sử tin nhắn từ cơ sở dữ liệu SQLite cục bộ.
- Khởi tạo `session = SQLiteSession("session_id")` để lưu trong RAM (in-memory) phục vụ test nhanh, hoặc `SQLiteSession("session_id", "memory.db")` để lưu vĩnh viễn trên ổ cứng (persistent).
- Thực thi nạp bộ nhớ bằng cách truyền đối số `session=session` vào lệnh `Runner.run()`.
- Bản chất của bộ nhớ Agent thực chất chỉ là việc lưu trữ, truy vấn danh sách dicts các tin nhắn dựa trên session ID làm khóa, rồi gửi danh sách đó kèm tin nhắn mới cho LLM.
- Khái niệm context window (cửa sổ ngữ cảnh) là giới hạn vật lý về lượng token tối đa LLM xử lý. Đối với các tác vụ dài (lập trình, phân tích file lớn), lập trình viên phải áp dụng các kỹ thuật nén bộ nhớ như Truncating (cắt bỏ tin nhắn cũ) hoặc Compacting (tóm tắt nội dung hội thoại cũ).

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu bản chất stateless của các lời gọi `Runner.run` riêng biệt.
  - Hiểu cách hoạt động của `SQLiteSession` và quản lý memory thủ công (list of dicts).
  - Hiểu thách thức của context window và các giải pháp (truncating, compacting).
- Practical goals - mục tiêu thực hành:
  - Lập trình thành công tính năng memory thủ công bằng cách sử dụng `response.to_input_list()`.
  - Khởi tạo và sử dụng `SQLiteSession` cả ở dạng in-memory và persistent file.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao bộ nhớ Agent không phải là một cơ chế thần bí mà chỉ là lưu trữ tin nhắn lịch sử.
  - Sự khác nhau về trường hợp sử dụng (use cases) của in-memory session và on-disk session.

## 4. Previous Context - Liên hệ với bài trước
- Hoàn thiện chuỗi tính năng cơ bản của Agent (Agent -> Observability -> Tools -> Memory). Bài học này giúp kết nối các lượt chạy Runner rời rạc thành một luồng hội thoại dài hơi có tính liên kết và kế thừa thông tin.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: stateless - không trạng thái
  - Meaning - nghĩa: Trạng thái thiết lập mặc định ban đầu của hệ thống ở mỗi lần chạy mới, không ghi nhớ các tương tác trước đó.
  - Why it matters - vì sao quan trọng: Giải thích tại sao Agent quên tên người dùng khi thực hiện cuộc gọi `Runner.run` mới.
  - Relationship - liên hệ với khái niệm khác: Đối lập với stateful (có trạng thái) được thiết lập thông qua session.
- Term - thuật ngữ: SQLiteSession
  - Meaning - nghĩa: Lớp đối tượng trong SDK quản lý việc đọc/ghi lịch sử hội thoại tự động vào database SQLite.
  - Why it matters - vì sao quan trọng: Giúp lập trình viên triển khai nhanh tính năng memory cục bộ mà không cần viết mã SQL/ORM thủ công.
  - Relationship - liên hệ với khái niệm khác: Sử dụng ID truyền vào làm khóa tìm kiếm trong cơ sở dữ liệu.
- Term - thuật ngữ: Context window - cửa sổ ngữ cảnh
  - Meaning - nghĩa: Lượng token tối đa (bao gồm input và output) mà LLM có thể xử lý trong một request.
  - Why it matters - vì sao quan trọng: Giới hạn vật lý bắt buộc lập trình viên phải quản lý dung lượng lịch sử hội thoại khi xây dựng các agent chạy lâu dài.
  - Relationship - liên hệ với khái niệm khác: Quyết định sự cần thiết của các kỹ thuật nén bộ nhớ.
- Term - thuật ngữ: Compacting - tóm tắt hội thoại
  - Meaning - nghĩa: Kỹ thuật nén bộ nhớ bằng cách gọi LLM tóm tắt các hội thoại cũ thành một đoạn tóm tắt ngắn, sau đó xóa các tin nhắn chi tiết đó để giải phóng token.
  - Why it matters - vì sao quan trọng: Giúp giữ lại các thông tin cốt lõi của hội thoại dài mà không làm tràn context window.
  - Relationship - liên hệ với khái niệm khác: Là giải pháp thay thế cho kỹ thuật cắt bỏ đơn thuần (truncating).

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình nạp và ghi bộ nhớ của SQLiteSession:
1. Input: Agent object, session ID `SQLiteSession("12346")`, user prompt mới.
2. Processing steps:
   - Khi chạy `Runner.run(..., session=session)`:
   - SDK kết nối database SQLite, truy vấn tất cả các message có session_key là `"12346"`.
   - Ghép danh sách message lịch sử này với user prompt mới thành một danh sách hội thoại hoàn chỉnh.
   - Gửi danh sách hội thoại kèm instructions của Agent lên LLM.
   - LLM trả về kết quả phản hồi cuối cùng.
   - SDK tự động ghi user prompt mới và response của LLM vào database SQLite dưới khóa `"12346"`.
3. Output: Trả về câu trả lời cuối cùng cho user và cập nhật database.
4. Control flow / data flow: Luồng đồng bộ hóa dữ liệu lịch sử trước và sau khi gọi API LLM.
5. Decision points: Xác định môi trường lưu trữ DB (in-memory cho kiểm thử nhanh, file vật lý cho môi trường sản xuất).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: SQLiteSession in-memory
  - Purpose - mục đích: Thiết lập bộ nhớ nhanh trong RAM để kiểm thử trong quá trình code.
  - When to use - dùng khi nào: Khi chạy code thử nghiệm trên Jupyter Notebook mà không muốn tạo ra các file `.db` tạm trên ổ đĩa.
  - Trade-off - đánh đổi: Dữ liệu biến mất hoàn toàn khi tắt tiến trình Python.
  - Common mistake - lỗi dễ gặp: Sử dụng in-memory DB cho ứng dụng web sản xuất, khiến người dùng mất toàn bộ lịch sử trò chuyện khi server reboot.
- Technique - kỹ thuật: to_input_list() manual memory
  - Purpose - mục đích: Quản lý bộ nhớ thủ công để có khả năng lưu trữ lịch sử trên bất kỳ loại database nào.
  - When to use - dùng khi nào: Khi triển khai hệ thống agent lớn trên hạ tầng serverless cloud (như AWS Lambda) nơi SQLite file không phù hợp.
  - Trade-off - đánh đổi: Phải tự thiết kế mã nguồn kết nối, đọc ghi và quản lý cấu trúc DB.
  - Common mistake - lỗi dễ gặp: Quên lưu trữ tin nhắn phản hồi của LLM vào database, khiến cuộc trò chuyện bị mất ngữ cảnh của Agent.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/1_lab1.ipynb#L309-431)
- Purpose - mục đích: Trình bày hai phương pháp thiết lập Memory: Quản lý thủ công bằng Python list of dicts và quản lý tự động bằng `SQLiteSession`.
- Key logic - logic chính:
  - Dòng 333: Chứng minh tính stateless khi gọi hai lần `Runner.run` liên tiếp thì Agent Assistant không nhớ tên user "Ed".
  - Dòng 379: Dùng `response.to_input_list() + [{"role": "user", "content": "What's my name?"}]` để tạo ngữ cảnh hội thoại thủ công và gửi lại cho `Runner.run`.
  - Dòng 409: Khởi tạo `SQLiteSession("12346")`.
  - Dòng 418: Thực thi `Runner.run` truyền đối số `session=session`. Ở dòng 428, Agent đã ghi nhớ được tên user là "Ed".
- Important lines / functions:
  - `from agents import SQLiteSession` (Dòng 63)
  - `session = SQLiteSession("12346")` (Dòng 409)
  - `await Runner.run(agent, "Hi there. My name is Ed.", session=session)` (Dòng 418)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Nhập lớp SQLiteSession từ SDK
  from agents import SQLiteSession
  
  # Cách 1: Quản lý bộ nhớ thủ công bằng list of dicts
  # Chạy lần đầu tiên
  response = await Runner.run(agent, "Hi there. My name is Ed.")
  # Tạo danh sách tin nhắn mới bằng cách nối lịch sử cũ với tin nhắn mới của user
  next_input = response.to_input_list() + [{"role": "user", "content": "What's my name?"}]
  # Gửi toàn bộ danh sách ngữ cảnh này lên LLM
  response = await Runner.run(agent, next_input)
  print(response.final_output)  # Sẽ in ra: "Ed"
  
  # Cách 2: Sử dụng SQLiteSession tự động
  # Khởi tạo session trong bộ nhớ RAM
  # Nếu muốn lưu xuống ổ đĩa, dùng SQLiteSession("12346", "memory.db")
  session = SQLiteSession("12346")
  
  # Gửi tin nhắn lần 1 kèm session
  response = await Runner.run(agent, "Hi there. My name is Ed.", session=session)
  
  # Gửi tin nhắn lần 2 kèm session, SDK tự động nạp lịch sử từ DB
  response = await Runner.run(agent, "What's my name?", session=session)
  print(response.final_output)  # Sẽ in ra: "Ed"
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng SQLiteSession
  - Pros: Tiện lợi, tự động hóa hoàn toàn, hỗ trợ lưu persistent nhanh chóng bằng file cục bộ.
  - Cons: Bị ràng buộc với SQLite, không thích hợp cho môi trường phân tán gồm nhiều máy chủ chạy song song.
  - When to choose: Dự án nhỏ, chạy thử nghiệm nội bộ hoặc ứng dụng web đơn giản.
- Option: Quản lý bộ nhớ thủ công (Manual list of dicts)
  - Pros: Tự do lưu trữ lịch sử chat trên bất kỳ database nào (Postgres, MongoDB, Redis) hoặc cloud storage (S3).
  - Cons: Đòi hỏi lập trình viên viết thêm mã quản lý đọc ghi và cập nhật bộ nhớ.
  - When to choose: Lựa chọn tối ưu và bắt buộc cho các hệ thống enterprise production lớn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lịch sử trò chuyện của người dùng bị mất sạch sau mỗi lần restart web server.
  - Root cause: Khởi tạo `SQLiteSession("id")` mà không chỉ định file lưu trữ, khiến dữ liệu chỉ được lưu tạm thời trong RAM.
  - Symptom: Cơ sở dữ liệu in-memory bị giải phóng hoàn toàn khi tiến trình Python kết thúc.
  - Fix / prevention: Luôn khởi tạo kèm đường dẫn file vật lý cho môi trường production: `SQLiteSession("session_id", "path/to/db.db")`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Kỹ thuật "Compacting conversation history" (Tóm tắt hội thoại) thực chất được thực hiện bằng cách gửi một prompt đặc biệt yêu cầu LLM tóm tắt các tin nhắn cũ nhất, sau đó xóa các tin nhắn đó khỏi DB và lưu text tóm tắt vào một system message hoặc user message đặc biệt ở đầu lịch sử để làm ngữ cảnh nền.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Runner.run mặc định là stateless giữa các lần gọi độc lập.
2. Bộ nhớ Agent bản chất chỉ là lưu trữ và nạp lại danh sách lịch sử tin nhắn.
3. `SQLiteSession` tự động hóa việc đọc ghi lịch sử hội thoại vào SQLite database.
4. Đặt đường dẫn database file: `SQLiteSession("id", "file.db")` để lưu persistent.
5. Context window là giới hạn vật lý bắt buộc phải tối ưu qua các kỹ thuật nén như truncating hoặc compacting khi hội thoại quá dài.

### Self-check questions
1. Tại sao mỗi cuộc gọi `Runner.run` riêng lẻ lại được ví như một "blank slate"?
2. SQLiteSession in-memory hoạt động khác SQLiteSession on-disk như thế nào?
3. Mô tả cách thức hoạt động của cơ chế nén bộ nhớ Compacting?

### Flashcards
- Q: to_input_list() trả về kiểu dữ liệu gì?
  - A: Trả về một Python list chứa các dictionary mô tả lịch sử tin nhắn theo đúng OpenAI format.
- Q: Khi sử dụng SQLiteSession, dữ liệu được ghi vào DB ở thời điểm nào?
  - A: Được tự động ghi vào database ngay sau khi LLM phản hồi kết quả cuối cùng cho Runner.

### Interview Q&A nếu phù hợp
- Q: Làm thế nào để giải quyết vấn đề memory cho Agent trong một hệ thống phân tán gồm nhiều instances?
  - A: Ta không dùng SQLiteSession cục bộ. Thay vào đó, ta sử dụng giải pháp Quản lý thủ công (Manual Memory). Ta truy cập lịch sử tin nhắn bằng `to_input_list()`, lưu vào cơ sở dữ liệu tập trung (như Redis hoặc MongoDB), và nạp lại dữ liệu này từ database tập trung trước mỗi lượt chạy Runner.run.

## 13. Missing Inputs - Còn thiếu gì
- Không có.
