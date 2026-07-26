# 10. Day 2 - What Is an AI Agent Definitions, Workflows vs Agents Explained

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Slide 3 và 4)
- Code: không có (Buổi học này không có code được cung cấp)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các slide trực quan hóa 3 định nghĩa về tác nhân và sự phân biệt giữa Workflows và Agents của Anthropic.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học làm rõ khái niệm AI Agent trong bối cảnh công nghệ đang phát triển nhanh và chưa có một định nghĩa chuẩn hóa duy nhất.
- Trình bày 3 định nghĩa về AI Agent theo tiến trình thời gian từ vĩ mô đến cụ thể:
  1. Định nghĩa của Sam Altman (OpenAI): Hệ thống AI có khả năng hoạt động độc lập để làm việc thay cho con người (ví dụ: OpenAI Operator duyệt web tự trị).
  2. Định nghĩa đồng thuận đầu năm 2025 (Anthropic, Hugging Face): Hệ thống phần mềm mà trong đó mô hình ngôn ngữ lớn (LLM) kiểm soát quy trình công việc (workflow).
  3. Định nghĩa prevailing view hiện tại (Simon Willison - Cuối 2025): Một mô hình ngôn ngữ lớn (LLM) kết hợp với các công cụ (Tools) chạy trong một vòng lặp (Loop) để đạt được một mục tiêu (Goal) cụ thể. Đây là định nghĩa nền tảng được áp dụng xuyên suốt khóa học.
- Phân biệt hai dạng hệ thống tác nhân (Agentic Systems) theo tài liệu của Anthropic:
  * Workflows (Quy trình công việc): Hệ thống xâu chuỗi các cuộc gọi LLM theo các đường đi mã nguồn được định sẵn (predefined code paths), có thể kiểm thử độc lập và lặp lại dễ dàng. Đây là cấu trúc được ưa chuộng nhất trong các hệ thống doanh nghiệp thực tế.
  * Agents (Tác nhân thực thụ): Hệ thống động, mở rộng (open-ended), LLM tự quyết định hành động tiếp theo trong một vòng lặp mà không có đường đi code định sẵn.
- Nhấn mạnh vai trò của kỹ sư AI: LLM chỉ dự đoán token thống kê; tác nhân thực tế là phần mã nguồn (Python) do kỹ sư viết để diễn dịch token đó thành hành động và kiểm soát luồng chạy.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm vững 3 định nghĩa khác nhau về AI Agent và định nghĩa prevailing hiện tại.
  - Phân biệt được sự khác nhau giữa Workflows và Agents trong hệ thống tác nhân (Agentic Systems).
  - Hiểu lý do tại sao các hệ thống thương mại thực tế thường ưu tiên thiết kế dạng Workflows hơn là Agents tự do.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt cốt lộ giữa một cuộc gọi LLM thuần túy (LLM call) và một tác nhân AI (AI Agent).
  - Định nghĩa "An LLM with Tools in a Loop to achieve a Goal" nghĩa là gì trên thực tế lập trình.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp phần chuẩn bị kỹ thuật và chạy dòng code gọi API đầu tiên của Day 1 để xây dựng nền tảng lý thuyết định hình tư duy thiết kế hệ thống tác nhân ở Day 2.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `AI Agent - tác nhân trí tuệ nhân tạo`
  - Meaning - nghĩa: Hệ thống phần mềm sử dụng LLM làm hạt nhân điều khiển, kết hợp với các công cụ hỗ trợ, chạy trong một vòng lặp để thực thi các hành động tự trị nhằm đạt được mục tiêu xác định.
  - Why it matters - vì sao quan trọng: Nâng tầm ứng dụng LLM từ các chatbot hỏi đáp thông thường lên thành các hệ thống tự trị có khả năng thực thi hành động trong thế giới thực.
  - Relationship - liên hệ với khái niệm khác: Được cấu thành từ 4 thành phần chính: LLM, Tools (công cụ), Loop (vòng lặp), và Goal (mục tiêu).
- Term - thuật ngữ: `Agentic Workflow - quy trình tác nhân`
  - Meaning - nghĩa: Một hệ thống tác nhân vận hành dựa trên các đường đi của mã nguồn được lập trình định sẵn (predefined code paths), trong đó LLM có thể tham gia đưa ra quyết định phân nhánh nhưng lộ trình tổng thể vẫn nằm trong tầm kiểm soát của code.
  - Why it matters - vì sao quan trọng: Giúp hệ thống hoạt động ổn định, dễ kiểm thử và có khả năng lặp lại kết quả nhất quán, đáp ứng các tiêu chuẩn thương mại của doanh nghiệp.
  - Relationship - liên hệ với khái niệm khác: Khác biệt với Agents tự do ở việc giới hạn không gian quyết định của LLM trong các nhánh code định sẵn.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn`
(Bài học lý thuyết tập trung vào phân tích định nghĩa và so sánh hai trường phái thiết kế).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Predefined path routing - định tuyến đường đi xác định`
  - Purpose - mục đích: Thiết lập các cấu trúc lập trình bọc ngoài LLM nhằm giới hạn các hành động và hướng đi của tác nhân trong phạm vi an toàn, dễ kiểm soát.
  - When to use - dùng khi nào: Sử dụng khi xây dựng các ứng dụng doanh nghiệp thực tế yêu cầu tính nhất quán cao và không được phép xảy ra lỗi hệ thống nghiêm trọng.
  - Trade-off - đánh đổi: Làm giảm tính linh hoạt sáng tạo của tác nhân khi gặp các tình huống hoàn toàn mới ngoài kịch bản code.
  - Common mistake - lỗi dễ gặp: Để tác nhân hoạt động tự do hoàn toàn trong các bài toán nghiệp vụ chặt chẽ (như kế toán, thanh toán tiền) dẫn đến lỗi logic ngoài tầm kiểm soát.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Bài học lý thuyết tổng quan).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Thiết kế hệ thống tác nhân theo dạng Workflow (Quy trình xác định).
  - Pros: Rất dễ kiểm thử, có thể chạy thử nghiệm độc lập từng bước, kết quả đầu ra có tính lặp lại cao, chi phí API dễ dự đoán.
  - Cons: Tính linh hoạt thấp, đòi hỏi kỹ sư phải viết nhiều code điều phối để bắt kịp mọi kịch bản xảy ra.
  - When to choose: Phù hợp nhất cho các ứng dụng nghiệp vụ doanh nghiệp (production commercial systems) đòi hỏi độ chính xác tuyệt đối.
- Option: Thiết kế hệ thống tác nhân theo dạng Agent (Tác nhân tự do).
  - Pros: Tính linh hoạt cực cao, có khả năng giải quyết các tác vụ mở rộng và phức tạp một cách tự trị.
  - Cons: Rất khó kiểm thử hành vi, nguy cơ gặp lỗi vòng lặp vô hạn (infinite loop) gây tốn kém chi phí API, kết quả đầu ra không đồng nhất giữa các lần chạy.
  - When to choose: Các tác vụ mang tính chất sáng tạo hoặc tương tác linh hoạt như trợ lý lập trình (Claude Code) hoặc trợ lý duyệt web cá nhân.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Đồng nhất cuộc gọi LLM thuần túy với một AI Agent thực thụ.
  - Root cause: Lập trình viên nhầm tưởng rằng LLM có thể tự động thực hiện mọi thứ mà không cần viết thêm mã nguồn điều khiển xung quanh.
  - Symptom: Hệ thống không thể tự phục hồi khi gặp lỗi, hoặc không thể tương tác với các cơ sở dữ liệu bên ngoài.
  - Fix / prevention: Luôn ghi nhớ rằng LLM chỉ là công cụ thống kê dự đoán token tiếp theo. Tác nhân thực tế là phần code Python do chúng ta viết để bọc ngoài, gọi API, diễn dịch kết quả và điều khiển luồng chạy của chương trình.

## 11. Knowledge Extension - Kiến thức mở rộng
- Bài viết "Building Effective Agents" của Anthropic (cuối năm 2024) được coi là một trong những tài liệu định hình tư duy quan trọng nhất của kỹ nghệ tác nhân. Khái niệm phân tách giữa Workflows và Agents trong bài viết này giúp giải quyết sự tranh cãi kéo dài trong cộng đồng lập trình về định nghĩa thực sự của một tác nhân thông minh.

## 12. Study Pack - Gói ôn tập
### Must remember
- AI Agent được định nghĩa prevailing là một LLM kết hợp với Tools chạy trong một Loop để đạt được một Goal.
- Workflows sử dụng các đường đi được định sẵn (predefined paths) để xâu chuỗi các cuộc gọi LLM.
- Agents là hệ thống động, tự lập kế hoạch suy luận mở rộng (open-ended).
- Các hệ thống thương mại thực tế thường ưu tiên sử dụng cấu trúc Workflows để đảm bảo tính lặp lại và dễ kiểm thử.
- Kỹ sư AI cần phân biệt rõ ràng giữa bản chất dự đoán token của LLM và phần code điều khiển tác nhân.

### Self-check questions
- Hãy nêu 3 định nghĩa về AI Agent và định nghĩa nào được sử dụng làm chuẩn trong khóa học này?
- Sự khác biệt cốt lõi giữa Workflows và Agents theo định nghĩa của Anthropic là gì?
- Tại sao các ứng dụng doanh nghiệp thực tế lại ưu ái cấu trúc Workflows hơn?
- Vai trò thực sự của một LLM trong hệ thống tác nhân kiểm soát workflow là gì?
- Tại sao nói LLM không trực tiếp thực hiện hành động?

### Flashcards
- Q: Định nghĩa prevailing của Simon Willison về AI Agent is gì?
  A: LLM + Tools + Loop = Goal (LLM với công cụ trong vòng lặp để đạt mục tiêu).
- Q: Hệ thống tác nhân nào sử dụng đường đi code định sẵn (predefined code paths)?
  A: Workflows (Quy trình công việc).
- Q: Ví dụ điển hình của một Agent tự do (open-ended) là gì?
  A: Claude Code hoặc OpenAI Operator.

### Interview Q&A nếu phù hợp
- Q: Khi thiết kế một hệ thống AI hỗ trợ quy trình duyệt và chi trả hóa đơn tự động cho phòng kế toán doanh nghiệp, bạn sẽ chọn kiến trúc Workflows hay Agents tự do? Tại sao?
  A: Tôi sẽ chọn kiến trúc Workflows. Quy trình duyệt và chi trả hóa đơn kế toán là một bài toán nghiệp vụ đòi hỏi tính nhất quán, độ chính xác tuyệt đối và phải tuân thủ nghiêm ngặt các quy định tài chính của doanh nghiệp. Sử dụng Workflows với các đường đi code định sẵn (predefined paths) sẽ giúp chúng ta kiểm soát chặt chẽ từng bước: LLM chỉ đóng vai trò phân tích thông tin trên hóa đơn hoặc phân loại hóa đơn vào các nhánh xử lý cố định đã được kiểm thử kỹ lưỡng. Nếu chọn Agents tự do, LLM có thể tự ý quyết định quy trình thanh toán hoặc gặp lỗi logic dẫn đến thanh toán sai đối tượng hoặc sai số tiền mà hệ thống code bọc ngoài không kịp ngăn chặn.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 11. Day 2 - Agentic AI Design Patterns - Chaining, Routing, Orchestrator

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Slide 5, 6, 7, 8, 9, 10)
- Code: không có (Buổi học này không có code được cung cấp)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các slide trực quan hóa chi tiết 5 mẫu thiết kế workflow và 1 mẫu thiết kế agent.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học trình bày các mẫu thiết kế (design patterns) tác nhân dựa trên bài viết kinh điển "Building Effective Agents" của Anthropic.
- Giới thiệu 5 Workflow Design Patterns chính:
  1. **Prompt Chaining (Chuỗi liên kết Prompt)**: Chia nhỏ tác vụ lớn thành chuỗi con cố định (fixed sub-tasks), output của bước trước là input của bước sau (đã thực hành ở Lab 1).
  2. **Routing (Điều hướng)**: Sử dụng một LLM làm bộ điều phối phân loại đầu vào và gửi đến LLM chuyên biệt phù hợp nhất nhằm tối ưu hóa tính phân rã trách nhiệm (separation of concerns).
  3. **Parallelization (Song song hóa)**: Sử dụng code (Python) chia nhỏ tác vụ để chạy song song nhiều LLM đồng thời, rồi dùng code tổng hợp kết quả. Có 2 biến thể:
     - Phân đoạn (Sectioning): Chia các phần việc chạy song song (ví dụ: viết các phần độc lập của báo cáo).
     - Biểu quyết (Voting): Chạy song song nhiều LLM cùng một tác vụ để lấy kết quả tối ưu.
  4. **Orchestrator-Worker (Người điều phối - Người thực thi)**:
     - Điểm khác biệt lớn nhất so với Parallelization là việc chia tác vụ động (dynamic) và gộp kết quả đều do LLM thực thi (Orchestrator và Synthesizer) quyết định thay vì lập trình cứng bằng code. Rất phù hợp cho các bài toán không dự đoán trước được các bước phụ.
  5. **Evaluator-Optimizer (Người đánh giá - Người tối ưu hóa / LLM-as-a-judge)**:
     - LLM Generator sinh ra giải pháp, LLM Evaluator kiểm tra đánh giá. Nếu bị từ chối (rejected), gửi ngược lại kèm feedback để tối ưu hóa trong vòng lặp cho đến khi được chấp nhận (accepted).
- Phân tích Agent Design Pattern: Một LLM ở trung tâm kết hợp với các công cụ (Tools) hoạt động trong một vòng lặp (Loop) phản hồi mở rộng (open-ended) để đạt mục tiêu (Goal).

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ nguyên lý hoạt động của 5 Workflow Design Patterns và 1 Agent Design Pattern.
  - Phân biệt được sự khác biệt cốt lõi giữa song song hóa thuần túy (Parallelization) và song song hóa động (Orchestrator-Worker).
  - Hiểu cách thức áp dụng Routing và Evaluator-Optimizer trong thực tế thiết kế hệ thống.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt về ký hiệu màu sắc của các hộp (blue boxes đại diện cho code, yellow boxes đại diện cho LLM calls) trong sơ đồ mẫu thiết kế của Anthropic và ý nghĩa lập trình của chúng.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp định nghĩa tổng quan về Workflows và Agents ở Bài 10 để mô tả chi tiết các mẫu thiết kế cụ thể làm kim chỉ nam xây dựng kiến trúc tác nhân.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Prompt Chaining - chuỗi liên kết prompt`
  - Meaning - nghĩa: Kỹ thuật phân rã một tác vụ lớn phức tạp thành một chuỗi tuyến tính các cuộc gọi LLM kế tiếp nhau, trong đó output của cuộc gọi trước được nạp làm input cấu tạo prompt cho cuộc gọi sau.
  - Why it matters - vì sao quan trọng: Giúp cải thiện chất lượng suy luận của mô hình trên các tác vụ đa bước bằng cách cô lập sự tập trung của LLM vào từng bước nhỏ.
  - Relationship - liên hệ với khái niệm khác: Là viên gạch nền tảng nằm trong hầu hết các mẫu thiết kế tác nhân khác.
- Term - thuật ngữ: `Orchestrator-Worker - người điều phối - người thực thi`
  - Meaning - nghĩa: Mẫu thiết kế trong đó một LLM Orchestrator chịu trách nhiệm phân tích động tác vụ đầu vào, quyết định chia thành những công việc phụ nào để gửi song song cho các LLM Workers xử lý, và một LLM Synthesizer gom các kết quả trung gian để tạo đầu ra.
  - Why it matters - vì sao quan trọng: Cần thiết đối với các tác vụ phức tạp mà lập trình viên không thể biết trước hoặc không thể lập trình cứng các bước phụ.
  - Relationship - liên hệ với khái niệm khác: Khác biệt với Parallelization ở chỗ việc chia/gộp do LLM xử lý động thay vì code Python cứng.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline lập trình trực tiếp`
(Bài học tập trung giới thiệu sơ đồ tư duy thiết kế hệ thống).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Separation of concerns - phân rã trách nhiệm`
  - Purpose - mục đích: Tách biệt các yêu cầu xử lý nghiệp vụ phức tạp ra thành nhiều prompt nhỏ và chuyên biệt, thay vì dồn tất cả chỉ dẫn vào một prompt khổng lồ duy nhất (Mega-prompt).
  - When to use - dùng khi nào: Được áp dụng trong kỹ thuật Routing hoặc Chaining để tối đa hóa hiệu năng suy luận của LLM.
  - Trade-off - đánh đổi: Làm tăng số lượng cuộc gọi API và tăng độ trễ (latency) của toàn hệ thống.
  - Common mistake - lỗi dễ gặp: Thiết kế quá nhiều bước trung gian không cần thiết, làm phức tạp hóa hệ thống và gây lãng phí chi phí vận hành.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Bài học lý thuyết tổng quan).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Parallelization (Song song hóa bằng code cứng).
  - Pros: Hoạt động cực kỳ ổn định, tốc độ xử lý nhanh, lập trình viên kiểm soát tuyệt đối đường đi của luồng dữ liệu, chi phí API dễ dự đoán.
  - Cons: Không có tính thích ứng linh hoạt nếu cấu trúc của tác vụ thay đổi động trong thực tế chạy.
  - When to choose: Khi biết trước và cố định các phần việc cần làm song song (ví dụ: viết bài luận gồm 3 chương xác định).
- Option: Sử dụng Orchestrator-Worker (Song song hóa động bằng LLM).
  - Pros: Tính linh hoạt tối đa, tác nhân tự động phân tích và chia nhỏ khối lượng công việc phù hợp với thực tế đầu vào.
  - Cons: Chi phí API rất cao (do tốn token gọi LLM điều phối và tổng hợp), khó kiểm thử hành vi chia tác vụ động của LLM.
  - When to choose: Cho các bài toán mang tính chất mở rộng, tự lập kế hoạch gỡ lỗi hoặc xử lý yêu cầu phức tạp của khách hàng.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lập trình viên cố gắng áp dụng các kiến trúc tác nhân đa tầng phức tạp ngay từ khi bắt đầu dự án.
  - Root cause: Bị ảnh hưởng bởi sự cường điệu hóa công nghệ (hype), muốn tạo ra hệ thống trông hoành tráng nhưng thiếu thực tế.
  - Symptom: Hệ thống có hàng chục tác nhân gọi nhau chéo, chạy cực kỳ chậm, tốn nhiều chi phí API nhưng hiệu quả cuối cùng không cao hơn một prompt đơn lẻ.
  - Fix / prevention: Luôn tuân thủ nguyên tắc bắt đầu từ thiết kế đơn giản nhất (một LLM call duy nhất). Chỉ tiến hành chia tách và áp dụng các mẫu thiết kế khi có số liệu đo lường cụ thể chứng minh việc đó cải thiện rõ rệt business metric.

## 11. Knowledge Extension - Kiến thức mở rộng
- Hiểu sâu sắc các mẫu thiết kế này của Anthropic giúp kỹ sư dễ dàng chuyển đổi tư duy sang sử dụng các thư viện Agentic Frameworks phổ biến: ví dụ như CrewAI (mô phỏng kiến trúc Orchestrator-Worker rất tốt qua cơ chế Agent - Task) hay LangGraph (giúp xây dựng các vòng lặp và điều hướng Router linh hoạt bằng đồ thị).

## 12. Study Pack - Gói ôn tập
### Must remember
- Có 5 mẫu thiết kế workflow chính (Chaining, Routing, Parallelization, Orchestrator-Worker, Evaluator-Optimizer) và 1 mẫu thiết kế agent tự do.
- Hộp màu xanh (blue box) đại diện cho code cứng do kỹ sư viết; hộp màu vàng (yellow box) đại diện cho cuộc gọi LLM call.
- Orchestrator-Worker sử dụng LLM để chia và gộp task động; Parallelization sử dụng code Python để chia và gộp task cố định.
- Evaluator-Optimizer là kiến trúc bọc của kỹ thuật LLM-as-a-judge trong vòng lặp tối ưu hóa chất lượng sản phẩm đầu ra.
- Parallelization có hai nhánh con: Sectioning (Phân đoạn song song) và Voting (Biểu quyết song song).

### Self-check questions
- Giải thích sự khác biệt cốt lõi giữa hộp màu xanh (blue box) và hộp màu vàng (yellow box) trong sơ đồ của Anthropic.
- Sự khác nhau về vai trò phân chia và tổng hợp tác vụ giữa Parallelization và Orchestrator-Worker là gì?
- Tại sao mẫu thiết kế Routing lại giúp thực hiện nguyên lý phân rã trách nhiệm (separation of concerns)?
- Kỹ thuật Evaluator-Optimizer hoạt động như thế nào khi kết quả bị từ chối?
- Tại sao giảng viên khuyên không nên coi các mẫu thiết kế này là giáo điều cứng nhắc?

### Flashcards
- Q: Mẫu thiết kế nào chia nhỏ tác vụ cố định song song và gộp lại bằng code Python?
  A: Parallelization (Song song hóa).
- Q: Kỹ thuật LLM-as-a-judge thường xuất hiện trong mẫu thiết kế workflow nào?
  A: Evaluator-Optimizer (Người đánh giá - Người tối ưu hóa).
- Q: Biến thể Parallelization nào dùng để lấy nhiều kết quả của các LLM cùng chạy một task nhằm chọn ra kết quả tốt nhất?
  A: Voting (Biểu quyết).

### Interview Q&A nếu phù hợp
- Q: Hãy so sánh ưu và nhược điểm của việc sử dụng một Mega-prompt (prompt đơn lẻ khổng lồ) với việc triển khai mẫu thiết kế Routing kết hợp với các prompt chuyên biệt. Bạn sẽ đưa ra quyết định lựa chọn dựa trên những yếu tố nào?
  A: 
  * Mega-prompt:
    - Ưu điểm: Chỉ mất 1 cuộc gọi API duy nhất, độ trễ hệ thống thấp, triển khai nhanh chóng.
    - Nhược điểm: LLM dễ bị quá tải thông tin (context overload) dẫn đến bỏ sót chỉ thị, khó bảo trì và gỡ lỗi khi prompt quá dài.
  * Routing + Chuyên biệt hóa:
    - Ưu điểm: Áp dụng tốt nguyên tắc phân rã trách nhiệm (separation of concerns), mỗi prompt chuyên biệt chỉ tập trung sâu vào một nhiệm vụ nên kết quả có độ chính xác cao hơn rất nhiều, dễ bảo trì và cập nhật prompt độc lập.
    - Nhược điểm: Phát sinh tối thiểu 2 cuộc gọi API (1 cuộc gọi định tuyến và 1 cuộc gọi xử lý chuyên biệt), làm tăng độ trễ và chi phí vận hành.
  * Quyết định lựa chọn:
    - Tôi sẽ chọn Mega-prompt nếu tác vụ đơn giản, yêu cầu độ trễ thấp và ngân sách hạn hẹp.
    - Tôi sẽ chuyển sang kiến trúc Routing nếu kiểm thử thực tế cho thấy Mega-prompt thường xuyên gặp lỗi do nhầm lẫn intent của người dùng hoặc do yêu cầu nghiệp vụ của từng nhánh quá phức tạp và khác biệt nhau.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 12. Day 2 - Agentic AI Risks, Guardrails, Evals and Traps to Avoid

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Slide 11, 12, 13, 14, 15)
- Code: không có (Buổi học này không có code được cung cấp)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các slide trực quan hóa chi tiết các rủi ro, bẫy lỗi và định nghĩa về kỹ sư tác nhân.

## 2. Executive Summary - Tóm tắt cốt lõi
- Phân tích rủi ro lớn nhất của Agentic AI: Tính bất định (Unpredictability). Tính bất định này thể hiện ở 3 khía cạnh chính: Lộ trình chạy bất định (unpredictable path), Kết quả đầu ra bất định (unpredictable output), và Chi phí API biến động (unpredictable costs).
- Giới thiệu 2 phương pháp kỹ thuật chính để kiểm soát và giảm thiểu các rủi ro bất định:
  1. **Monitoring (Giám sát)**: Bao gồm việc triển khai Observability (tính khả sát - thu thập vết traces chi tiết của từng cuộc gọi LLM) và Evals (đánh giá hiệu năng dựa trên metrics kinh doanh thực tế như số lead, doanh thu hoặc áp dụng LLM-as-a-judge).
  2. **Guardrails (Rào chắn bảo vệ)**: Các đoạn mã logic lập trình (scaffolding code) bọc ngoài tác nhân để thực thi kiểm tra (checks/tests) tính hợp lệ của dữ liệu đầu vào (inputs) và đầu ra (outputs), đảm bảo tác nhân hoạt động trong giới hạn an toàn.
- Cảnh báo 2 bẫy lỗi kinh điển (Traps) đối với các kỹ sư mới bước vào không gian tác nhân AI:
  1. **Solution-oriented Focus (Quá tập trung vào giải pháp)**: Bị cuốn theo cơn sốt truyền thông (hype) nên yêu cầu làm tác nhân AI khi chưa định hình rõ bài toán kinh doanh. Nguyên tắc: Luôn xuất phát từ một bài toán nghiệp vụ cụ thể (business problem) và thiết lập thước đo thành công.
  2. **Anthropomorphizing (Nhân cách hóa)**: Coi LLM giống như con người và vội vàng vẽ các sơ đồ kiến trúc tác nhân phức tạp mô phỏng các vai trò phòng ban nhân sự (Trading Manager, Risk Manager, v.v.). Thực tế: LLM chỉ là bộ dự đoán token thống kê (statistical token predictors). Kỹ sư phải bắt đầu từ kiến trúc đơn giản nhất (1 LLM, 1 prompt) và tiến hóa cấu trúc dựa trên hiệu năng thực tế.
- Làm rõ tính mơ hồ của thuật ngữ `Agentic Engineer`: Có thể chỉ người sử dụng tác nhân hỗ trợ viết code (như dùng Claude Code) hoặc kỹ sư trực tiếp viết code để xây dựng tác nhân (mục tiêu của khóa học này).
- Nhấn mạnh vai trò của kỹ sư AI: Không đổ lỗi cho lỗi ảo giác của AI (`blaming AI hallucinations is not a move available to you`). Kỹ sư phải viết code guardrails và thiết kế hệ thống để kiểm soát và phòng ngừa ảo giác đó.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ 3 khía cạnh bất định của hệ thống tác nhân và cơ chế giảm thiểu rủi ro.
  - Hiểu sâu sắc sự khác biệt giữa Guardrails (kiểm soát giới hạn) và Monitoring (giám sát đo lường).
  - Nắm vững 2 bẫy lỗi lớn (Quá tập trung giải pháp và Nhân cách hóa LLM) để phòng tránh trong thiết kế thực tế.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao kỹ sư AI không được phép lấy lý do ảo giác của LLM để giải thích cho lỗi của hệ thống tác nhân và cách thiết lập tư duy xử lý lỗi chủ động.

## 4. Previous Context - Liên hệ với bài trước
Khép lại chuỗi bài học lý thuyết của Day 2 bằng các khuyến cáo an toàn kỹ thuật và định hình tư duy thực nghiệm thực tế trước khi học viên bước vào các bài Lab lập trình gọi số lượng lớn API ở Day 3.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Guardrails - rào chắn bảo vệ`
  - Meaning - nghĩa: Các đoạn mã lập trình logic bọc ngoài LLM thực hiện nhiệm vụ xác thực dữ liệu đầu vào và đầu ra của tác nhân để đảm bảo hệ thống vận hành an toàn, thống nhất trong giới hạn quy định.
  - Why it matters - vì sao quan trọng: Ngăn chặn tác nhân đưa ra các phản hồi độc hại, sai định dạng hoặc thực thi các hành động gây tổn hại đến hệ thống doanh nghiệp.
  - Relationship - liên hệ với khái niệm khác: Kết hợp với Monitoring để tạo thành bộ đôi bảo vệ an toàn cho hệ thống tác nhân.
- Term - thuật ngữ: `Observability - tính khả sát` (khả năng quan sát)
  - Meaning - nghĩa: Khả năng theo dõi và phân tích trạng thái hoạt động bên trong của hệ thống thông qua việc ghi vết (logging) và truy vết (tracing) chi tiết các cuộc gọi LLM trong toàn bộ vòng chạy tác nhân.
  - Why it matters - vì sao quan trọng: Giúp lập trình viên nhanh chóng xác định vị trí lỗi hoặc điểm nghẽn hiệu năng trong chuỗi tác nhân phức tạp.
  - Relationship - liên hệ với khái niệm khác: Một thành phần cốt lõi của hoạt động Monitoring.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline lập trình trực tiếp`
(Bài học tập trung giới thiệu các nguyên tắc quản lý rủi ro và tư duy thiết kế).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Input/Output validation - kiểm tra hợp lệ đầu vào/đầu ra`
  - Purpose - mục đích: Sử dụng mã nguồn Python kiểm duyệt dữ liệu (bằng các biểu thức chính quy Regex, thư viện Pydantic hoặc LLM evaluator) để chặn đứng các prompt tấn công hoặc các output hỏng định dạng trước khi chuyển tiếp sang bước sau.
  - When to use - dùng khi nào: Sử dụng khi xây dựng Guardrails cho tác nhân.
  - Trade-off - đánh đổi: Làm tăng nhẹ thời gian phản hồi của hệ thống.
  - Common mistake - lỗi dễ gặp: Bỏ qua kiểm tra dữ liệu đầu ra dẫn đến việc hệ thống thực thi các API hỏng hoặc trả về thông tin rác cho người dùng cuối.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Bài học lý thuyết tổng quan).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Thiết kế bắt đầu bằng kiến trúc đơn giản nhất (1 LLM, 1 prompt).
  - Pros: Chi phí vận hành tối thiểu, phát triển cực nhanh, dễ dàng đo lường hiệu năng làm mốc so sánh (baseline).
  - Cons: Không thể tối ưu hóa cho các tác vụ quá phức tạp đòi hỏi nhiều kỹ năng chuyên biệt.
  - When to choose: Bắt buộc chọn làm bước khởi đầu cho mọi dự án AI Agent.
- Option: Thiết kế bắt đầu bằng kiến trúc đa tác nhân phức tạp (Multi-agent).
  - Pros: Phù hợp với trực giác phân công công việc của con người.
  - Cons: Cực kỳ khó kiểm thử, tốn kém chi phí API, dễ rơi vào bẫy nhân cách hóa LLM và hiệu năng thực tế thường kém hơn cấu trúc đơn giản.
  - When to choose: Tránh chọn khi bắt đầu; chỉ nâng cấp lên mức này khi baselines đơn giản không đáp ứng được mục tiêu và thực nghiệm chứng minh kiến trúc đa tác nhân cải thiện rõ rệt business metrics.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Kỹ sư đổ lỗi cho hiện tượng ảo giác của AI (AI Hallucination) khi hệ thống tác nhân vận hành sai lệch.
  - Root cause: Thiếu tư duy chịu trách nhiệm thiết kế hệ thống; nhầm tưởng LLM là một thực thể hoàn hảo tự quản lý thay vì xem nó là công cụ thống kê tiếp nối từ.
  - Symptom: Trong tài liệu gỡ lỗi ghi nhận "lỗi xảy ra do AI ảo giác" và bỏ qua việc cải tiến mã nguồn bảo vệ.
  - Fix / prevention: Chấp nhận đặc tính ảo giác là bản chất hoạt động của LLM. Kỹ sư phải chủ động viết mã nguồn bọc ngoài để bắt lỗi định dạng, kiểm tra tính hợp lý của dữ liệu và xây dựng các cơ chế fallback để hệ thống tự phục hồi.

## 11. Knowledge Extension - Kiến thức mở rộng
- Trong thực tế phát triển phần mềm doanh nghiệp, các kỹ sư thường tích hợp các nền tảng Observability chuyên dụng như LangSmith, Langfuse hoặc Arize Phoenix để theo dõi trực quan hóa traces của tác nhân và quản lý các bộ dữ liệu test evals tự động, giúp giảm thiểu đáng kể thời gian gỡ lỗi.

## 12. Study Pack - Gói ôn tập
### Must remember
- Rủi ro cốt lõi của tác nhân AI là tính bất định (Unpredictability) về lộ trình chạy, kết quả đầu ra và chi phí API.
- Hai kỹ thuật quản lý rủi ro chính là Monitoring (observability và evals) và Guardrails (validation code bọc ngoài).
- Tránh hai bẫy lỗi lớn: Solution-oriented Hype (chạy theo công nghệ không có bài toán) và Anthropomorphizing (nhân cách hóa LLM).
- LLM chỉ là Statistical Token Predictor (công cụ dự đoán token thống kê); kỹ sư AI phải code để kiểm soát lỗi chứ không được đổ lỗi cho ảo giác LLM.
- Thuật ngữ Agentic Engineer có thể ám chỉ người sử dụng coding agents để lập trình hoặc người lập trình ra tác nhân.

### Self-check questions
- Nêu 3 khía cạnh bất định của một hệ thống tác nhân AI.
- Sự khác biệt về mục đích sử dụng giữa Guardrails và Monitoring là gì?
- Tại sao việc vẽ sơ đồ tác nhân phức tạp mô phỏng các vai trò phòng ban nhân sự ngay khi bắt đầu dự án lại là một bẫy lỗi?
- Tại sao kỹ sư AI không được phép lấy lý do ảo giác LLM để giải thích cho lỗi hệ thống?
- Hai nghĩa của cụm từ "Agentic Engineer" là gì?

### Flashcards
- Q: 3 rủi ro bất định của hệ thống tác nhân là gì?
  A: Lộ trình chạy (path), kết quả đầu ra (output), và chi phí API (costs).
- Q: Lớp mã nguồn kiểm tra dữ liệu đầu vào và đầu ra của tác nhân để đảm bảo an toàn gọi là gì?
  A: Guardrails (Rào chắn bảo vệ).
- Q: Thống kê chi tiết các cuộc gọi LLM trong toàn bộ vòng chạy tác nhân gọi là gì?
  A: Traces (Truy vết - thuộc Observability).

### Interview Q&A nếu phù hợp
- Q: Khi thiết kế một tác nhân AI duyệt web tự động thay mặt người dùng mua sắm hàng hóa trực tuyến, bạn sẽ thiết lập hệ thống Guardrails và Monitoring như thế nào để bảo vệ tài khoản ngân hàng của người dùng?
  A: Tôi sẽ thiết lập hệ thống an toàn đa lớp:
  1. Guardrails (Rào chắn bảo vệ):
     - Input guardrail: Kiểm duyệt kỹ lưỡng yêu cầu mua sắm của người dùng để loại bỏ các từ khóa độc hại hoặc yêu cầu mua sắm vượt quá danh mục cho phép.
     - Output guardrail (Code cứng): Thiết lập hạn mức chi tiêu tối đa cho mỗi giao dịch bằng mã Python cứng. Nếu LLM trích xuất số tiền thanh toán lớn hơn hạn mức này (ví dụ > $50), code logic hệ thống sẽ chặn giao dịch lại ngay lập tức và từ chối gọi API thanh toán.
     - Phê duyệt trung gian (Human-in-the-loop): Mọi giao dịch trước khi thanh toán thật đều phải hiển thị màn hình xác nhận thông tin (mặt hàng, số tiền) và chờ người dùng nhấn nút "Xác nhận duyệt thanh toán" thủ công.
  2. Monitoring (Giám sát):
     - Sử dụng công cụ tracing để ghi lại toàn bộ các bước duyệt web của tác nhân (URLs truy cập, các nút đã click) để phục vụ kiểm toán khi có sự cố.
     - Thiết lập Business Evals: Theo dõi tỷ lệ mua hàng thành công, số lượng giao dịch bị lỗi hoặc bị hủy, và tổng số tiền giao dịch hàng ngày để phát hiện sớm các dấu hiệu bất thường.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.
