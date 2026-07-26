# 1. Day 1 - Build Your First Autonomous AI Agent with n8n (No-Code Demo)

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng (Mô tả cấu trúc workflow tích hợp trên n8n, không có code Python/Jupyter Notebook trực tiếp)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Bài học này tập trung vào minh họa trực quan trực tiếp (no-code demo) để người học nắm bắt khái niệm cốt lõi trước khi đi vào lập trình thực tế.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học mở đầu bằng cách giới thiệu trực quan khái niệm về agentic AI và cách xây dựng một tác nhân tự trị (autonomous agent) bằng công cụ kéo thả n8n.
- Một tác nhân AI (AI Agent) cơ bản được định nghĩa là việc gọi một mô hình ngôn ngữ lớn (LLM) trong một vòng lặp (loop) kết hợp với bộ nhớ (memory) và các công cụ (tools) để hoàn thành một mục tiêu cụ thể.
- Minh họa cách kết nối LLM (GPT-4o Mini) với một bộ nhớ đơn giản (simple memory) để duy trì ngữ cảnh trò chuyện ổn định với người dùng.
- Giới thiệu cách thức trang bị công cụ (tools) cho LLM thông qua việc tích hợp API bên thứ ba, cụ thể là công cụ MarketStack để lấy dữ liệu giá cổ phiếu thời gian thực.
- Trực quan hóa khả năng tự trị (autonomy) của Agent bằng cách liên kết thêm các công cụ đọc và ghi dữ liệu từ Google Sheets (bảng tính Investments chứa thông tin danh mục đầu tư).
- Agent có khả năng tự động phân tích danh mục đầu tư hiện tại của người dùng, tự đưa ra quyết định lựa chọn cổ phiếu để tối ưu hóa và tự động ghi thêm giao dịch mới (SPY, BND) vào Google Sheets mà không cần lập trình từng bước hay sự can thiệp thủ công từ người dùng.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu định nghĩa cơ bản của một tác nhân AI (AI Agent): Sự kết hợp giữa LLM, bộ nhớ (memory) và công cụ (tools) hoạt động trong một vòng lặp.
  - Hiểu khái niệm tính tự trị (autonomy) của tác nhân: Khả năng tự lập kế hoạch, tự chọn công cụ và tham số phù hợp để đạt mục tiêu cuối cùng.
- Practical goals - mục tiêu thực hành:
  - Biết cách đăng ký và sử dụng cơ bản nền tảng n8n (no-code / low-code) để thiết lập luồng Agent.
  - Biết cách cấu hình và liên kết các node: Chat Trigger, AI Agent, Chat Model (OpenAI GPT-4o Mini), Simple Memory và các node công cụ (Google Sheets, MarketStack).
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt lớn giữa việc sử dụng LLM như một chatbot thông thường (chỉ hỏi đáp tĩnh dựa trên tri thức có sẵn) và sử dụng LLM như một tác nhân tự trị (có khả năng gọi công cụ và chủ động thay đổi trạng thái của các hệ thống bên ngoài).

## 4. Previous Context - Liên hệ với bài trước
Đây là bài học mở đầu (Week 1, Day 1) của khóa học, thiết lập bối cảnh thực tế và tạo động lực trực quan trước khi đi sâu vào lập trình code ở các bài tiếp theo.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `AI Agent - tác nhân trí tuệ nhân tạo`
  - Meaning - nghĩa: Hệ thống máy tính tận dụng sức mạnh trí tuệ của LLM để lập kế hoạch, chọn công cụ và thực hiện các bước hành động lặp đi lặp lại nhằm đạt được mục tiêu do con người thiết lập.
  - Why it matters - vì sao quan trọng: Giúp chuyển dịch công nghệ AI từ việc chỉ trả lời văn bản đơn thuần sang việc chủ động giải quyết các quy trình nghiệp vụ thực tế, tự động tương tác với thế giới số.
  - Relationship - liên hệ với khái niệm khác: Sử dụng LLM làm bộ não chỉ huy, sử dụng Memory để nhớ ngữ cảnh hội thoại, và sử dụng Tools làm cánh tay tương tác với các ứng dụng khác.
- Term - thuật ngữ: `Autonomy - tính tự trị`
  - Meaning - nghĩa: Khả năng tự đưa ra quyết định của tác nhân về việc làm thế nào để đạt mục tiêu mà không cần con người viết sẵn các câu lệnh điều kiện (if-else) chi tiết cho từng trường hợp.
  - Why it matters - vì sao quan trọng: Giúp xử lý các yêu cầu phức tạp, có tính tùy biến cao và có khả năng tự sửa lỗi khi các bước trung gian gặp sự cố.
  - Relationship - liên hệ với khái niệm khác: Phụ thuộc trực tiếp vào khả năng suy luận (reasoning) của LLM và cách mô tả các công cụ đầu vào (tool description).
- Term - thuật ngữ: `Tool - công cụ`
  - Meaning - nghĩa: Các chương trình, API hoặc cơ sở dữ liệu được định nghĩa sẵn mà LLM có quyền lựa chọn gọi trong quá trình xử lý yêu cầu.
  - Why it matters - vì sao quan trọng: Giải quyết giới hạn về tri thức tĩnh của LLM, cho phép truy xuất dữ liệu mới nhất (thời gian thực) hoặc thực hiện các hành động thực tế (như ghi file, gửi email).
  - Relationship - liên hệ với khái niệm khác: Được tích hợp vào Agent thông qua các khai báo cấu trúc đầu vào mà LLM có thể đọc và hiểu được mục đích sử dụng.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Trong bài học demo kéo thả này, luồng hoạt động diễn ra như sau:
1. Input: Tin nhắn từ người dùng yêu cầu kiểm tra hoặc tối ưu hóa danh mục đầu tư (gửi qua giao diện Chat Trigger của n8n).
2. Processing steps:
   - Chat Trigger tiếp nhận tin nhắn và chuyển tiếp dữ liệu đến node AI Agent.
   - Node AI Agent kiểm tra ngữ cảnh lịch sử trò chuyện thông qua Simple Memory.
   - LLM (GPT-4o Mini) phân tích câu lệnh của người dùng để xác định mục tiêu.
   - Nếu người dùng hỏi về tổng giá trị danh mục: Agent kích hoạt tool Google Sheets (đọc danh sách cổ phiếu hiện tại như Apple, Amazon), đồng thời kích hoạt tool MarketStack (lấy giá khớp phiên mới nhất của các ticker đó), sau đó thực hiện tính toán số học.
   - Nếu người dùng yêu cầu tối ưu hóa danh mục: LLM tự quyết định đề xuất các mã cổ phiếu an toàn/đa dạng hóa (như SPY, BND), tự tính toán số lượng, sau đó gọi tool Google Sheets (ghi thêm dòng mới) để cập nhật trực tiếp lên bảng tính trên Google Drive.
3. Output: Phản hồi giải thích bằng ngôn ngữ tự nhiên gửi lại khung chat cho người dùng, đồng thời bảng tính Google Sheets của người dùng được cập nhật thêm các giao dịch mới một cách tự động.
4. Control flow / data flow: Luồng kiểm soát thuộc về LLM (Agent Node); LLM đóng vai trò điều phối dòng dữ liệu qua các công cụ trung gian dựa trên suy luận logic của nó.
5. Decision points: LLM tự quyết định khi nào cần gọi tool đọc Sheets, khi nào cần gọi tool MarketStack, và khi nào cần gọi tool ghi Sheets dựa trên ý định (intent) được phân tích từ tin nhắn của người dùng.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Tool integration - tích hợp công cụ`
  - Purpose - mục đích: Cung cấp cho LLM giao diện lập trình để tương tác với thế giới bên ngoài (đọc/ghi dữ liệu thời gian thực).
  - When to use - dùng khi nào: Khi yêu cầu của người dùng đòi hỏi thông tin nằm ngoài dữ liệu huấn luyện của mô hình hoặc cần thực thi hành động làm thay đổi trạng thái của hệ thống khác.
  - Trade-off - đánh đổi: Tăng độ trễ phản hồi (do phải gọi API bên thứ ba) và tăng chi phí token sử dụng (do phải truyền thêm mô tả công cụ vào ngữ cảnh prompt).
  - Common mistake - lỗi dễ gặp: Viết mô tả mục đích sử dụng công cụ (tool description) sơ sài khiến LLM hiểu lầm và gọi sai công cụ hoặc truyền sai định dạng tham số đầu vào.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`. (Buổi học demo trực quan trên công cụ n8n kéo thả, không sử dụng code Python trực tiếp).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng nền tảng No-code/Low-code (n8n, Flowise, Make) để xây dựng tác nhân AI.
  - Pros: Thời gian phát triển cực nhanh (tính bằng phút), giao diện trực quan trực tiếp dễ theo dõi luồng dữ liệu, hỗ trợ hàng trăm tích hợp API có sẵn không cần viết code kết nối.
  - Cons: Giới hạn khả năng tùy biến logic phức tạp, khó thực hiện kiểm thử tự động (automated testing), khó quản lý phiên bản mã nguồn (git version control), và chi phí vận hành có thể cao khi scale lớn.
  - When to choose: Phù hợp cho việc làm mẫu thử nghiệm nhanh (prototyping) để chứng minh tính khả thi, hoặc tự động hóa các quy trình công việc nội bộ đơn giản.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Agent gọi sai công cụ hoặc bị lặp vòng lặp vô hạn (infinite loop) khi cố gắng sửa lỗi truyền tham số.
  - Root cause: Định nghĩa schema của công cụ không khớp với mong đợi của API bên thứ ba, hoặc mô tả chức năng công cụ không đủ chi tiết khiến LLM suy luận mơ hồ.
  - Symptom: Agent báo lỗi không thực thi được hành động hoặc đưa ra câu trả lời sai lệch hoàn toàn so với thực tế dữ liệu.
  - Fix / prevention: Thiết lập mô tả công cụ chi tiết, giới hạn chặt chẽ các tham số đầu vào bằng định dạng chuẩn (như JSON schema) và cấu hình giới hạn số lượt gọi tối đa (max iterations) để tránh lặp vô hạn gây tốn chi phí API.

## 11. Knowledge Extension - Kiến thức mở rộng
- Nền tảng n8n hỗ trợ đắc lực cho các tác vụ tự động hóa quy trình nghiệp vụ văn phòng (RPA - Robotic Process Automation). Tuy nhiên, để xây dựng các hệ thống AI Agents có khả năng tùy biến cao, tích hợp sâu vào hệ thống backend thương mại lớn, lập trình viên thường tự xây dựng vòng lặp tác nhân bằng code (Python/TypeScript) thông qua các framework chuyên dụng như OpenAI Agents SDK, CrewAI hay LangGraph. Đây cũng là trọng tâm kỹ thuật của khóa học này trong các tuần tiếp theo.

## 12. Study Pack - Gói ôn tập
### Must remember
- Một tác nhân AI (AI Agent) hoàn chỉnh được cấu thành từ 3 thành phần cốt lõi: Bộ não (LLM), Bộ nhớ (Memory) và Công cụ (Tools).
- Tính tự trị (autonomy) là điểm phân biệt lớn nhất giữa một ứng dụng gọi LLM thông thường và một tác nhân AI thực thụ.
- n8n là công cụ no-code/low-code tuyệt vời để xây dựng nhanh bản thử nghiệm tác nhân mà không cần viết code kết nối API phức tạp.
- Để LLM sử dụng công cụ thành công, lập trình viên phải cung cấp mô tả chức năng công cụ (tool description) rõ ràng và dễ hiểu đối với mô hình.
- Vòng lặp tác nhân (agent loop) hoạt động theo cơ chế phản hồi liên tục: nhận yêu cầu -> chọn công cụ -> nhận kết quả từ công cụ -> đánh giá tiến trình -> lặp lại hoặc đưa ra câu trả lời cuối cùng.

### Self-check questions
- Giải thích cách thức một LLM có thể nhận diện và quyết định gọi một công cụ bên ngoài (ví dụ MarketStack) dựa trên câu hỏi của người dùng.
- Sự khác biệt về mặt kỹ thuật giữa Simple Memory (bộ nhớ đơn giản) và việc truyền lại toàn bộ lịch sử trò chuyện trong API call là gì?
- Tại sao việc phân tích độ đa dạng của danh mục đầu tư trong bài demo lại được coi là hành động tự trị (autonomous)?
- Những rủi ro nào có thể xảy ra khi cấp quyền ghi (write permission) vào Google Sheets cho một tác nhân AI tự trị?
- Làm thế nào để ngăn chặn một tác nhân AI rơi vào vòng lặp vô hạn khi một công cụ liên tục trả về kết quả lỗi?

### Flashcards
- Q: AI Agent là gì?
  A: Là sự kết hợp của LLM (bộ não), Memory (bộ nhớ) và Tools (công cụ) hoạt động trong một vòng lặp để giải quyết mục tiêu được đề ra.
- Q: Khái niệm Autonomy trong AI Agent nghĩa là gì?
  A: Là khả năng tác nhân tự quyết định các bước đi tiếp theo và lựa chọn công cụ phù hợp mà không cần con người lập trình cứng từng dòng lệnh rẽ nhánh.
- Q: Vai trò của Tool Description là gì?
  A: Cung cấp chỉ dẫn bằng văn bản để LLM hiểu được công cụ đó làm gì, nhận tham số nào và khi nào thì nên sử dụng nó.

### Interview Q&A nếu phù hợp
- Q: Khi tích hợp một công cụ (như đọc/ghi cơ sở dữ liệu) vào AI Agent, bạn sẽ làm thế nào để đảm bảo tính an toàn hệ thống?
  A: Cần áp dụng nguyên tắc đặc quyền tối thiểu (least privilege): chỉ cấp quyền đọc/ghi ở phạm vi hẹp nhất có thể; thiết lập các lớp kiểm duyệt trung gian (human-in-the-loop) đối với các hành động rủi ro cao (như chuyển tiền, xóa dữ liệu); và kiểm soát chặt chẽ đầu vào (input validation) trước khi thực thi lệnh lên hệ thống thật.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 2. Day 1 - Course Roadmap - 6 Weeks, 8 Projects in Agentic AI Engineering

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: không có
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các slide cung cấp trực quan hóa biểu đồ lộ trình 6 tuần học tập.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học phác thảo lộ trình học tập toàn diện kéo dài 6 tuần, tập trung vào 3 mảng lớn: Lý thuyết tác nhân (Theory), Framework lập trình (Frameworks), và Dự án thực tế (Projects).
- Giới thiệu 8 dự án thực tế phân bổ xuyên suốt khóa học nhằm xây dựng năng lực triển khai thương mại cho học viên.
- Phân tích chi tiết nội dung học của từng tuần, từ xây dựng Digital Twin ở Tuần 1, sử dụng OpenAI Agents SDK ở Tuần 2, CrewAI ở Tuần 3, LangGraph ở Tuần 4, các framework khác ở Tuần 5 và đỉnh cao là Model Context Protocol (MCP) ở Tuần 6.
- Giới thiệu thông tin giảng viên Ed Donner: Cựu Managing Director tại JP Morgan dẫn dắt đội ngũ 300 kỹ sư, đồng sáng lập startup Nebula.io, có kinh nghiệm thực tế sâu sắc về công nghệ tài chính và AI.
- Phân tích vị trí của khóa học này trong hệ sinh thái các khóa học AI của giảng viên (AI Builder, AI Coder, AI Leader và bộ ba AI Engineer Core/Agentic/Production).
- Định nghĩa rõ sự khác biệt giữa khóa học này và khóa AI Coder: Khóa học này dạy dùng code để xây dựng tác nhân (building agents); khóa AI Coder dạy dùng các tác nhân có sẵn để hỗ trợ sinh code viết phần mềm (using agents).

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm bắt lộ trình học tập 6 tuần và hiểu cách kế thừa kiến thức giữa các tuần học.
  - Hiểu rõ sự kết hợp giữa hai khía cạnh tư duy trong AI Engineering: Kỹ sư phần mềm (Software Engineer) và Nhà khoa học dữ liệu (Data Scientist).
  - Phân biệt được mục tiêu của các khóa học khác nhau trong lộ trình trở thành kỹ sư AI chuyên nghiệp.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao một kỹ sư AI Agent cần phải trang bị tư duy thực nghiệm của một Data Scientist thay vì chỉ tư duy logic tất định của một Software Engineer thông thường.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp bài demo kéo thả n8n ở Bài 1 nhằm phác thảo lộ trình code hóa các tác nhân đó bằng Python và các framework chuyên dụng trong 6 tuần tiếp theo.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Software Engineering perspective - góc nhìn kỹ nghệ phần mềm`
  - Meaning - nghĩa: Tư duy tập trung vào cấu trúc code, quản lý phiên bản, kiểm thử tự động, tính modular và tính tất định (deterministic - cùng một đầu vào luôn cho ra một đầu ra).
  - Why it matters - vì sao quan trọng: Đảm bảo mã nguồn của hệ thống tác nhân AI chạy ổn định, dễ bảo trì, dễ mở rộng và kiểm soát lỗi tốt.
  - Relationship - liên hệ với khái niệm khác: Bổ trợ và cân bằng với góc nhìn khoa học dữ liệu (Data Science).
- Term - thuật ngữ: `Data Science perspective - góc nhìn khoa học dữ liệu`
  - Meaning - nghĩa: Tư duy tập trung vào thực nghiệm, thống kê, phân tích xác suất và chấp nhận tính bất định (non-deterministic - cùng đầu vào có thể cho ra đầu ra khác nhau do tính ngẫu nhiên của mô hình).
  - Why it matters - vì sao quan trọng: Cần thiết để tinh chỉnh prompt, cấu hình parameters của LLM và tối ưu hóa hiệu năng tổng thể của tác nhân thông qua thử nghiệm liên tục.
  - Relationship - liên hệ với khái niệm khác: Cần được áp dụng khi tinh chỉnh hành vi của Agent loop mà các dòng code thông thường không kiểm soát được trực tiếp.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn`
Tài liệu bài này đi theo luồng tư duy giới thiệu thông tin:
1. Lộ trình học 6 tuần (6 Weeks Curriculum) và 8 dự án cốt lõi (8 Projects).
2. Thông tin cá nhân và kinh nghiệm thực tế của giảng viên Ed Donner.
3. Bản đồ phân bổ vị trí các khóa học trong hệ sinh thái đào tạo AI.
4. Lời khuyên định hướng nghề nghiệp và xây dựng thương hiệu cá nhân qua mạng xã hội (LinkedIn).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Iterative experimentation - thực nghiệm lặp`
  - Purpose - mục đích: Liên tục chạy thử nghiệm, thay đổi prompt, nhiệt độ (temperature) hoặc tham số của mô hình để tìm ra cấu hình cho kết quả ổn định nhất.
  - When to use - dùng khi nào: Khi hành vi của Agent loop không ổn định, đưa ra kết quả không nhất quán hoặc gặp lỗi suy luận logic.
  - Trade-off - đánh đổi: Tốn thời gian thực nghiệm thủ công và phát sinh nhiều chi phí token kiểm thử.
  - Common mistake - lỗi dễ gặp: Lập trình viên mong muốn mô hình hoạt động hoàn hảo ngay từ lần gọi đầu tiên và nản lòng khi thấy kết quả ngẫu nhiên của mô hình.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Học toàn bộ khóa học tuần tự từ tuần 1 đến tuần 6.
  - Pros: Lộ trình xây dựng bài bản, các tuần học kế thừa kiến thức lẫn nhau giúp học viên không bị hổng kiến thức nền tảng.
  - Cons: Tốn thời gian tối thiểu 6 tuần thực học.
  - When to choose: Khuyên dùng cho tất cả học viên để đạt hiệu quả cao nhất.
- Option: Học tắt tuần 1 và tuần 2, sau đó nhảy thẳng sang tuần 6 (MCP).
  - Pros: Rút ngắn thời gian nếu học viên chỉ có nhu cầu học về giao thức MCP (Model Context Protocol).
  - Cons: Bị thiếu hụt kiến thức thực tiễn về các framework phổ biến như CrewAI và LangGraph.
  - When to choose: Chỉ dành cho lập trình viên đã có kinh nghiệm lập trình tác nhân trước đó và cần cập nhật gấp công nghệ MCP.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Học viên nản lòng và từ bỏ khi gặp các lỗi bất định (non-deterministic errors) hoặc lỗi janky (kỳ cục/chưa hoàn thiện) của các thư viện agentic AI còn non trẻ.
  - Root cause: Chưa quen với tư duy khoa học dữ liệu, kỳ vọng hệ thống LLM hoạt động tất định 100% như phần mềm truyền thống.
  - Symptom: Phàn nàn rằng thư viện hoạt động không ổn định và đổ lỗi cho mô hình hoặc mã nguồn của khóa học.
  - Fix / prevention: Chấp nhận tính bất định như một phần thuộc tính của LLM; thực hiện chia nhỏ bước chạy của Agent; ghi log chi tiết từng bước suy luận để tìm điểm lỗi và tinh chỉnh prompt hoặc bổ sung guardrails phù hợp.

## 11. Knowledge Extension - Kiến thức mở rộng
- Ngành AI Engineering đang dịch chuyển mạnh mẽ từ việc chỉ tích hợp API LLM đơn giản (nhập prompt - nhận câu trả lời) sang việc xây dựng các kiến trúc tác nhân phức tạp. Điều này đòi hỏi kỹ sư AI không chỉ giỏi thuật toán mà phải có kỹ năng thiết kế kiến trúc phần mềm tốt để kiểm soát dòng dữ liệu và trạng thái của tác nhân trong môi trường production.

## 12. Study Pack - Gói ôn tập
### Must remember
- Khóa học kéo dài 6 tuần bao gồm 8 dự án thực tế từ Digital Twin đến các tác nhân giao dịch chứng khoán thương mại.
- AI Engineering đòi hỏi sự kết hợp nhuần nhuyễn giữa tư duy Kỹ nghệ phần mềm (Software Engineering) và Khoa học dữ liệu (Data Science).
- Khóa học này tập trung vào việc lập trình viết code xây dựng tác nhân (building agents), khác với việc chỉ sử dụng các tác nhân hỗ trợ viết code (using agents).
- MCP (Model Context Protocol) là một giao thức quan trọng được học ở tuần cuối nhưng được lồng ghép suốt khóa học.
- Việc chia sẻ tiến độ học tập và dự án thực tế trên LinkedIn là cách giảng viên khuyến nghị để tạo cơ hội nghề nghiệp.

### Self-check questions
- Hãy kể tên 3 mảng hoạt động chính bổ trợ lẫn nhau trong khóa học này.
- Tại sao giảng viên khuyên học viên không nên bỏ qua tuần học Foundations (Tuần 1)?
- Điểm khác biệt lớn nhất giữa khóa học AI Coder và khóa học AI Engineer Agentic Track là gì?
- Tại sao việc có tư duy Data Scientist lại quan trọng khi gỡ lỗi (debug) các Agent loops?
- Ed Donner khuyên bạn nên làm gì khi đăng bài chia sẻ dự án trên LinkedIn để tăng tương tác?

### Flashcards
- Q: Sự khác biệt giữa Software Engineering và Data Science trong AI Engineering là gì?
  A: Software Engineering hướng tới cấu trúc code sạch và tính tất định; Data Science hướng tới tư duy thực nghiệm và chấp nhận tính bất định của mô hình.
- Q: Dự án của tuần finale (Tuần 6) là gì?
  A: Dự án Equity Traders (Tác nhân giao dịch chứng khoán thương mại ứng dụng MCP).
- Q: Framework nào sẽ được học sâu ở Tuần 4?
  A: Framework LangGraph (rất phổ biến trong môi trường doanh nghiệp lớn).

### Interview Q&A nếu phù hợp
- Q: Làm thế nào bạn gỡ lỗi cho một AI Agent hoạt động không nhất quán (lúc trả về kết quả đúng, lúc trả về kết quả sai)?
  A: Tôi sẽ tách nhỏ luồng hoạt động của Agent thành các bước đơn lẻ để kiểm tra. Tôi sẽ ghi log lại chính xác System Prompt, User Prompt và kết quả trả về của LLM tại mỗi bước. Sau đó, tôi áp dụng tư duy Data Science để thực hiện thực nghiệm lặp: tinh chỉnh Prompt để tăng tính ràng buộc, giảm nhiệt độ (temperature) của mô hình để giảm tính ngẫu nhiên, hoặc cấu hình thêm các lớp Eval để tự động chấm điểm và sửa đổi kết quả ở các bước trung gian trước khi đưa ra output cuối.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 3. Your Path to Becoming a Proficient AI Engineer

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: không có
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Bài học này tập trung phân tích sâu vào các mục tiêu đầu ra năng lực của lộ trình học tập.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học định vị cụ thể vị trí nghề nghiệp `applied AI engineer (kỹ sư AI ứng dụng)` và vẽ ra lộ trình học tập rõ ràng để đạt được chức danh này.
- Phân tích chi tiết 6 khóa học trong chương trình đào tạo của giảng viên Ed Donner, chỉ rõ mục tiêu và kết quả đầu ra cụ thể của từng khóa.
- Người học sau khi hoàn thành khóa AI Builder sẽ có khả năng xây dựng các tác nhân no-code và tác nhân giọng nói (voice agents) bằng n8n và ElevenLabs.
- Khóa AI Coder giúp người học làm chủ các công cụ lập trình AI như Claude Code để xây dựng phần mềm với tốc độ vượt trội.
- Khóa AI Leader tập trung vào tư duy quản lý dự án, khởi nghiệp AI và mang lại giá trị thương mại cho doanh nghiệp.
- Bộ ba khóa học AI Engineer (Core, Agentic, Production) trang bị kỹ năng lập trình Python sâu rộng từ API, RAG, Fine-tuning đến Agent loop (OpenAI SDK, CrewAI, LangGraph, MCP) và triển khai đám mây (AWS, GCP, Azure) an toàn, chịu lỗi ở quy mô lớn.
- Phân loại đối tượng người học tối ưu cho từng giai đoạn: 3 khóa đầu dành cho mọi đối tượng; 2 khóa tiếp theo dành cho người có chuyên môn kỹ thuật hoặc mong muốn theo đuổi kỹ thuật; khóa cuối cùng yêu cầu trình độ kỹ thuật vững chắc.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ mục tiêu đào tạo của từng khóa học trong chương trình.
  - Định hình được các kỹ năng cần thiết của một Applied AI Engineer từ mức độ cơ bản (no-code) đến nâng cao (production).
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Đầu ra năng lực cụ thể của bản thân sau khi hoàn thành từng giai đoạn trong lộ trình học tập 6 khóa học.

## 4. Previous Context - Liên hệ với bài trước
Chi tiết hóa sơ đồ lộ trình học tập đã được phác thảo sơ bộ ở Bài 2, làm rõ kỹ năng thực tế mà người học sẽ thu hoạch được ở mỗi chặng.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Applied AI engineer - kỹ sư AI ứng dụng`
  - Meaning - nghĩa: Kỹ sư phần mềm chuyên môn hóa trong việc tích hợp, vận hành và tối ưu hóa các công nghệ AI/LLM để giải quyết các bài toán kinh doanh cụ thể, thay vì nghiên cứu sâu về toán học hay huấn luyện mô hình nền tảng từ đầu.
  - Why it matters - vì sao quan trọng: Là vị trí thực tiễn cao, có nhu cầu tuyển dụng rất lớn từ các doanh nghiệp muốn ứng dụng AI vào thực tế sản xuất.
  - Relationship - liên hệ với khái niệm khác: Đứng giữa nhà nghiên cứu AI (AI Researcher) và kỹ sư phần mềm truyền thống.
- Term - thuật ngữ: `Production deployment - triển khai lên môi trường vận hành`
  - Meaning - nghĩa: Quá trình phát hành ứng dụng lên các máy chủ đám mây, đảm bảo hệ thống tự động mở rộng (scaling), chịu lỗi (resiliency), bảo mật (security) và giám sát được trạng thái (observability) khi có nhiều người dùng thực tế.
  - Why it matters - vì sao quan trọng: Đưa ứng dụng thoát khỏi môi trường thử nghiệm cá nhân (localhost) để tạo ra giá trị thương mại thực tế.
  - Relationship - liên hệ với khái niệm khác: Được giải quyết triệt để trong khóa học AI Engineer Production Track.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn`
Tài liệu đi theo luồng phân tích logic:
1. Đặt câu hỏi về cách liên kết các khóa học (Học gì trước, học gì sau).
2. Chi tiết hóa đầu ra của 3 khóa học cơ bản (AI Builder, AI Coder, AI Leader).
3. Chi tiết hóa đầu ra của bộ ba khóa học kỹ sư (Core, Agentic, Production).
4. Phân loại nhóm đối tượng học viên phù hợp cho từng khóa.
5. Cung cấp lời khuyên về thứ tự học tập tối ưu và giới thiệu tài liệu ưu đãi ở cuối khóa học.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Multi-disciplinary curriculum mapping - lập bản đồ chương trình học đa ngành`
  - Purpose - mục đích: Thiết lập một lộ trình học tập có cấu trúc phân tầng rõ ràng, giúp người học tích lũy kỹ năng bổ trợ lẫn nhau mà không bị ngợp.
  - When to use - dùng khi nào: Khi cần đào tạo một lập trình viên toàn diện về AI từ mức chưa có kinh nghiệm đến mức chuyên gia triển khai thực tế.
  - Trade-off - đánh đổi: Người học phải kiên trì theo đuổi một lộ trình dài hạn thay vì chỉ học các kỹ thuật ngắn hạn.
  - Common mistake - lỗi dễ gặp: Cố gắng học các kỹ năng nâng cao (như triển khai production cloud) khi chưa thành thạo cách gọi API cơ bản hoặc chưa nắm vững cấu trúc Prompt.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Học tuần tự từ khóa 1 đến khóa 6.
  - Pros: Lộ trình mượt mà nhất, giảm thiểu tối đa rủi ro thiếu hụt kiến thức bổ trợ, cực kỳ phù hợp cho người mới bắt đầu.
  - Cons: Yêu cầu đầu tư thời gian và công sức lớn nhất.
  - When to choose: Lựa chọn tối ưu cho người học muốn đi bài bản từ gốc.
- Option: Tự chọn khóa học dựa trên nền tảng sẵn có (ví dụ: nhảy thẳng vào khóa Agentic nếu đã thạo API).
  - Pros: Tiết kiệm thời gian, tập trung ngay vào công nghệ mong muốn.
  - Cons: Có thể gặp khó khăn nhỏ khi thư viện cập nhật hoặc khi cần kết nối các khái niệm nâng cao.
  - When to choose: Dành cho lập trình viên đã có kinh nghiệm lập trình Python cứng và hiểu rõ về các mô hình LLM.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Học viên cố gắng học các khóa kỹ sư nâng cao nhưng bị nản lòng vì các lỗi cú pháp Python cơ bản hoặc lỗi thiết lập môi trường.
  - Root cause: Bỏ qua các khóa học cơ bản hoặc các tài liệu hướng dẫn tự học (Self-study guides) trong repo.
  - Symptom: Đặt câu hỏi hỏi đáp về các lỗi cơ bản của Python (như NameError, định dạng F-string) trên diễn đàn khóa học nâng cao.
  - Fix / prevention: Chủ động đọc kỹ các file hướng dẫn trong thư mục `guides/` (như Guide 6 về Python Foundations) trước khi bắt đầu viết code Agent phức tạp.

## 11. Knowledge Extension - Kiến thức mở rộng
- Vai trò "Applied AI Engineer" đòi hỏi sự nhạy bén về mặt thương mại (lấy từ tư duy của khóa AI Leader) để chọn lựa mô hình AI có chi phí tối ưu (cost-efficient) và hiệu năng phù hợp thay vì chỉ chọn mô hình đắt tiền nhất.

## 12. Study Pack - Gói ôn tập
### Must remember
- Lộ trình đào tạo hoàn chỉnh gồm 6 khóa học bổ trợ lẫn nhau và có rất ít nội dung trùng lặp.
- Applied AI Engineer là vị trí thiết lập kết nối giữa AI và các bài toán nghiệp vụ doanh nghiệp thực tế.
- Khóa AI Builder dạy no-code; AI Coder dạy cách dùng tác nhân viết code; bộ ba AI Engineer dạy lập trình xây dựng tác nhân.
- Khóa Production Track là khóa nâng cao nhất, giải quyết bài toán quy mô lớn và bảo mật trên môi trường cloud.
- Bài giảng cuối cùng của khóa học chứa tài liệu tổng hợp lộ trình và các ưu đãi đặc quyền cho học viên hiện tại.

### Self-check questions
- Bạn sẽ làm được gì sau khi hoàn thành khóa học AI Builder?
- Sự khác biệt về kỹ năng giữa khóa AI Engineer Core Track và AI Engineer Agentic Track là gì?
- Khóa học nào giải quyết bài toán deploy hệ thống AI lên đám mây ở quy mô lớn?
- Lộ trình học 6 khóa học được phân loại đối tượng người học như thế nào?
- Bạn có thể tìm thấy tài liệu ưu đãi đặc quyền cho học viên ở đâu?

### Flashcards
- Q: Kỹ năng chính đạt được sau khóa AI Coder là gì?
  A: Làm chủ các tác nhân lập trình (như Claude Code) để tăng tốc độ viết phần mềm truyền thống.
- Q: Khóa học nào tập trung vào việc quản lý dự án AI và tối ưu hóa thương mại?
  A: Khóa AI Leader.
- Q: Lộ trình học tối ưu được khuyên dùng là gì?
  A: Đi tuần tự từ khóa 1 đến khóa 6.

### Interview Q&A nếu phù hợp
- Q: Bạn hiểu thế nào là vị trí Applied AI Engineer và tại sao nó lại quan trọng đối với các doanh nghiệp hiện nay?
  A: Applied AI Engineer là kỹ sư ứng dụng AI. Doanh nghiệp ngày nay không cần tự huấn luyện các mô hình ngôn ngữ lớn từ đầu (rất tốn kém và phức tạp), thay vào đó họ cần những kỹ sư có khả năng hiểu rõ đặc tính của các mô hình có sẵn (thông qua API hoặc Open-source), biết cách kết nối chúng với dữ liệu doanh nghiệp (qua RAG), xây dựng các tác nhân tự trị để tự động hóa quy trình (Agentic AI) và đưa chúng lên môi trường cloud chạy ổn định ở quy mô lớn. Vị trí này giúp doanh nghiệp nhanh chóng áp dụng AI tạo ra giá trị kinh doanh thực tiễn với chi phí tối ưu.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 4. Day 1 - Environment Setup Overview - UV, API Keys, Costs and GitHub Repo

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: không có (chỉ nhắc tới cấu trúc thư mục repo và các file guide)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các slide minh họa trực quan 3 nguyên tắc làm việc và phân bổ chi phí API.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học cung cấp cái nhìn tổng quan về quy trình thiết lập môi trường lập trình - một bước thường khó khăn và dễ gây nản lòng cho lập trình viên nhưng bắt buộc phải hoàn thành.
- Giới thiệu công cụ `uv` - trình quản lý gói và môi trường Python hiện đại, siêu nhanh và đáng tin cậy giúp đơn giản hóa quá trình cài đặt.
- Phân tích chi tiết về chi phí API: Khóa học được thiết kế tối ưu để tổng chi phí OpenAI API chỉ dưới $5 cho toàn bộ bài học tiêu chuẩn.
- Đề cao tính linh hoạt: Học viên có thể hoàn toàn sử dụng các phương án thay thế miễn phí hoặc giá rẻ như Gemini (có free tier), OpenRouter, DeepSeek, hoặc chạy các mô hình nguồn mở cục bộ thông qua Ollama (miễn phí và offline). Chi tiết cấu hình được trình bày trong [09_ai_apis_and_ollama.ipynb](file:///G:/AIAgent_t7_2026/agents/guides/09_ai_apis_and_ollama.ipynb) (Guide 9).
- Giới thiệu cấu trúc repo GitHub của khóa học và thư mục [guides](file:///G:/AIAgent_t7_2026/agents/guides/) chứa 9 sổ tay hướng dẫn nền tảng (từ dòng lệnh, Git/GitHub, API, biến môi trường, đến Jupyter Notebooks và debug).
- Nhấn mạnh 3 nguyên tắc cốt lõi giúp học viên thành công: Tận dụng tối đa tài nguyên có sẵn, luôn kiên nhẫn khi giải quyết sự cố, và sẵn sàng thực nghiệm để kiểm soát tính bất định của tác nhân AI.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu quy trình 5 bước thiết lập môi trường lập trình chung.
  - Hiểu cách thức hoạt động và phân bổ chi phí API của các nhà cung cấp LLM khác nhau.
  - Nắm bắt cấu trúc thư mục của repo mã nguồn và vai trò của các file hướng dẫn trong thư mục `guides/`.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Các lựa chọn thay thế cho OpenAI API key nếu không muốn phát sinh chi phí và cách tiếp cận giải quyết vấn đề khi gặp lỗi cài đặt.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp lộ trình giới thiệu khóa học ở Bài 3 để bắt đầu bước vào các bài học hướng dẫn cài đặt môi trường cụ thể trên từng hệ điều hành.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Environment setup - thiết lập môi trường`
  - Meaning - nghĩa: Quá trình cài đặt trình biên dịch, trình soạn thảo mã nguồn, quản lý thư viện và cấu hình các biến hệ thống trên máy tính cá nhân để sẵn sàng thực thi dự án phần mềm.
  - Why it matters - vì sao quan trọng: Đảm bảo máy tính cá nhân có đầy đủ công cụ để chạy mã nguồn của dự án mà không gặp lỗi hệ thống.
  - Relationship - liên hệ với khái niệm khác: Cần thiết để khởi tạo môi trường ảo (`.venv`) ở các bước sau.
- Term - thuật ngữ: `API cost - chi phí giao diện lập trình ứng dụng`
  - Meaning - nghĩa: Khoản phí phải trả cho nhà cung cấp dịch vụ đám mây (như OpenAI, Anthropic) dựa trên số lượng ký tự đầu vào và đầu ra (tính bằng đơn vị tokens) khi gọi mô hình.
  - Why it matters - vì sao quan trọng: Cần được tối ưu hóa trong thiết kế tác nhân AI để tránh phát sinh chi phí vận hành quá lớn cho doanh nghiệp.
  - Relationship - liên hệ với khái niệm khác: Có thể thay thế bằng các mô hình chạy cục bộ (local models) để giảm chi phí về 0.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn`
Tài liệu đi theo trình tự chuẩn bị hành trang:
1. Chuẩn bị tâm lý đối mặt với các khó khăn khi thiết lập môi trường.
2. Lựa chọn nhà cung cấp mô hình (OpenAI / Gemini / OpenRouter / Ollama) và ước tính chi phí.
3. Khám phá cấu trúc mã nguồn dự án trên GitHub và các tài liệu tự học trong thư mục `guides/`.
4. Thiết lập tư duy kiên nhẫn gỡ lỗi và sẵn sàng chia sẻ, học hỏi cùng cộng đồng học viên trên LinkedIn.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Local virtualization - ảo hóa cục bộ`
  - Purpose - mục đích: Tạo ra một thư mục môi trường cô lập chứa phiên bản Python và các thư viện riêng biệt dành cho dự án hiện tại, tránh gây ảnh hưởng đến các ứng dụng Python khác trên máy tính.
  - When to use - dùng khi nào: Được áp dụng bắt buộc cho mọi dự án lập trình Python để duy trì tính nhất quán.
  - Trade-off - đánh đổi: Tiêu tốn thêm dung lượng lưu trữ ổ cứng.
  - Common mistake - lỗi dễ gặp: Quên kích hoạt môi trường ảo hoặc cài đặt thư viện vào Python hệ thống toàn cục (global Python) dẫn đến xung đột phiên bản.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Bài học lý thuyết tổng quan).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng OpenAI API chính thức (Mặc định).
  - Pros: Hoạt động mượt mà, kết quả suy luận chất lượng cao, đồng bộ tuyệt đối với mã nguồn hướng dẫn của giảng viên.
  - Cons: Phải nạp thẻ thanh toán quốc tế và mất chi phí (ước tính dưới $5).
  - When to choose: Phù hợp nhất cho học viên muốn có trải nghiệm học tập trơn tru, ít phải sửa lỗi cấu hình nhất.
- Option: Sử dụng các mô hình miễn phí/giá rẻ hoặc mô hình cục bộ (Gemini, OpenRouter, Ollama).
  - Pros: Hoàn toàn miễn phí, không yêu cầu liên kết thẻ tín dụng, an toàn dữ liệu cao khi chạy offline (Ollama).
  - Cons: Đòi hỏi học viên phải tự thay đổi cấu hình mã nguồn khởi tạo API client (theo hướng dẫn tại Guide 9), kết quả suy luận của tác nhân có thể không đạt độ chính xác cao như OpenAI.
  - When to choose: Phù hợp cho học viên muốn tiết kiệm chi phí hoặc muốn nghiên cứu sâu về mô hình nguồn mở.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Học viên gõ sai tên biến môi trường hoặc cấu hình sai định dạng file `.env`.
  - Root cause: Thiếu tập trung khi sao chép hoặc không đặt tên file chính xác là `.env` (ví dụ đặt nhầm thành `env.txt` hoặc `.env.env`).
  - Symptom: Hệ thống báo lỗi không tìm thấy API Key hoặc từ chối kết nối đến máy chủ mô hình.
  - Fix / prevention: Đặt tên file chính xác là `.env` tại thư mục gốc của dự án, kiểm tra kỹ chính tả của khóa (ví dụ: `OPENAI_API_KEY=sk-...`), và luôn nhớ lưu file lại sau khi chỉnh sửa.

## 11. Knowledge Extension - Kiến thức mở rộng
- Astral UV là một bước đột phá trong cộng đồng Python. Được viết bằng ngôn ngữ Rust, `uv` có tốc độ xử lý nhanh hơn từ 10 đến 100 lần so với trình quản lý gói `pip` truyền thống, tích hợp sẵn các tính năng quản lý phiên bản Python và tạo môi trường ảo nhanh chóng chỉ qua một câu lệnh.

## 12. Study Pack - Gói ôn tập
### Must remember
- Quá trình thiết lập môi trường lập trình sẽ sử dụng công cụ quản lý gói hiện đại `uv`.
- Chi phí sử dụng OpenAI API cho toàn bộ khóa học ước tính rất thấp (dưới $5).
- Học viên có toàn quyền lựa chọn các mô hình thay thế miễn phí như Gemini hoặc chạy local qua Ollama nhờ hướng dẫn chi tiết tại Guide 9.
- Thư mục `guides/` trong repo GitHub chứa 9 tài liệu nền tảng cực kỳ quan trọng cho người mới.
- Giải quyết sự cố và thực nghiệm liên tục là chìa khóa để làm chủ công nghệ Agentic AI.

### Self-check questions
- Công cụ `uv` giải quyết vấn đề gì của trình quản lý gói `pip` truyền thống?
- Bạn có thể tìm thấy hướng dẫn cấu hình API cho Gemini hoặc Ollama ở đâu trong repo?
- Ước tính chi phí API tối đa khi chạy hệ thống giao dịch chứng khoán thời gian thực là bao nhiêu?
- 3 nguyên tắc cốt lõi được giảng viên nhấn mạnh trong bài học này là gì?
- Tại sao việc gỡ lỗi trong Agentic AI lại đòi hỏi tư duy khoa học dữ liệu?

### Flashcards
- Q: Tên của thư mục chứa các tài liệu hướng dẫn tự học trong repo là gì?
  A: Thư mục `guides/`.
- Q: Lỗi phổ biến nhất khi cấu hình file `.env` là gì?
  A: Gõ sai tên biến môi trường (ví dụ gõ nhầm thành `OPENAPI_API_KEY` hoặc `OPEN_API_KEY`) hoặc không lưu file.
- Q: Lợi ích lớn nhất của việc sử dụng Ollama là gì?
  A: Cho phép chạy các mô hình ngôn ngữ lớn nguồn mở hoàn toàn miễn phí và offline trên máy tính cá nhân.

### Interview Q&A nếu phù hợp
- Q: Khi được giao nhiệm vụ thiết lập một dự án AI Agent mới trong doanh nghiệp, bạn sẽ cân nhắc những yếu tố nào liên quan đến chi phí và hạ tầng?
  A: Tôi sẽ cân nhắc 3 yếu tố chính: 
  1. Yêu cầu về độ chính xác và tính bảo mật của dữ liệu: Nếu dữ liệu cực kỳ nhạy cảm, tôi sẽ đề xuất giải pháp chạy mô hình nguồn mở cục bộ (như Llama hoặc Gemma qua Ollama) hoặc trên server nội bộ của doanh nghiệp.
  2. Ngân sách API: Nếu ngân sách hạn hẹp, tôi sẽ ưu tiên tích hợp các nhà cung cấp có chi phí thấp hoặc sử dụng mô hình nhỏ hơn cho các tác vụ đơn giản (như phân loại intent) và chỉ dùng mô hình lớn (như Claude hay GPT-4) cho các tác vụ lập kế hoạch phức tạp.
  3. Tính dễ bảo trì: Sử dụng các trình quản lý môi trường ảo như `uv` để đảm bảo toàn bộ đội ngũ lập trình có chung một môi trường phát triển nhất quán.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 5. Day 1 - Windows Setup - Install Cursor, Git, Clone the Repo and Run UV

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: không có (chỉ có các câu lệnh chạy terminal được mô tả trong transcript)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các bước cài đặt chi tiết trên hệ điều hành Windows được trình bày rõ ràng.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học là cẩm nang hướng dẫn thực hành từng bước để thiết lập môi trường phát triển AI Agents trên máy tính Windows.
- Phân tích 4 bẫy lỗi (gotchas) đặc thù và phổ biến của hệ điều hành Windows:
  1. Lỗi phân quyền bảo mật PowerShell Script Execution Policy (chặn chạy tập lệnh).
  2. Sự can thiệp của các chương trình diệt virus (Antivirus), VPN và Tường lửa (Firewall) chặn quá trình tải thư viện.
  3. Giới hạn độ dài đường dẫn file tối đa 260 ký tự của Windows (Long paths limit).
  4. Yêu cầu cài đặt bộ Microsoft Build Tools C++ khi chạy một số framework biên dịch từ mã nguồn như CrewAI.
- Quy trình cài đặt 3 bước cốt lõi:
  1. Tải, cài đặt Cursor IDE, và cài đặt các extension Python (AnySphere) và Jupyter (Microsoft).
  2. Cấu hình Git, tạo thư mục `projects`, và thực hiện clone repo (`git clone`).
  3. Cài đặt trình quản lý gói `uv` qua PowerShell và chạy câu lệnh `uv sync` để tự động tạo môi trường ảo `.venv` cô lập và tải đầy đủ dependencies của dự án.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu 4 gotchas phổ biến của Windows khi phát triển phần mềm Python/AI.
  - Hiểu cơ chế phân quyền bảo mật thực thi script của PowerShell.
  - Hiểu được lợi ích thực tế của việc sử dụng Virtual Environment (`.venv`) để cô lập dự án.
- Practical goals - mục tiêu thực hành:
  - Hoàn thành cài đặt Cursor, Git và clone repo thành công.
  - Cài đặt thành công `uv` và thực thi lệnh `uv sync` để khởi tạo thư mục `.venv` mà không có lỗi.
- What learner should be able to explain - người học cần giải thích được:
  - Ý nghĩa của việc thay đổi Execution Policy trên PowerShell sang `RemoteSigned` và cách giải quyết gotchas về độ dài đường dẫn 260 ký tự trên Windows.

## 4. Previous Context - Liên hệ với bài trước
Hiện thực hóa quy trình thiết lập môi trường tổng quát được phác thảo ở Bài 4 thành các thao tác và lệnh cài đặt cụ thể trên máy tính chạy Windows.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `PowerShell Script Execution Policy - chính sách thực thi kịch bản PowerShell`
  - Meaning - nghĩa: Cơ chế an ninh của Windows kiểm soát điều kiện để cho phép chạy các file kịch bản (như file `.ps1`). Mặc định Windows chặn mọi kịch bản để tránh virus tự chạy.
  - Why it matters - vì sao quan trọng: Nếu không điều chỉnh chính sách này, lập trình viên sẽ bị chặn khi cố gắng chạy các script cài đặt của `uv` hoặc script kích hoạt môi trường ảo.
  - Relationship - liên hệ với khái niệm khác: Cấu hình phân quyền thông qua lệnh `Set-ExecutionPolicy`.
- Term - thuật ngữ: `Microsoft Build Tools - bộ công cụ dựng Microsoft`
  - Meaning - nghĩa: Bộ trình biên dịch C++ chính thức của Microsoft dành cho Windows, dùng để biên dịch các gói thư viện Python viết bằng mã nguồn C/C++ trong quá trình cài đặt.
  - Why it matters - vì sao quan trọng: Cực kỳ cần thiết đối với một số dependencies phức tạp của framework CrewAI ở Tuần 3; nếu thiếu sẽ lỗi biên dịch và không thể cài đặt gói.
  - Relationship - liên hệ với khái niệm khác: Thường được tải thông qua bộ cài Visual Studio Build Tools.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thiết lập môi trường chi tiết trên Windows (Windows Environment Setup Pipeline):
1. Input: Máy tính Windows trống (chưa cài đặt công cụ phát triển phần mềm).
2. Processing steps:
   - Truy cập `cursor.com` cài đặt Cursor IDE phái sinh từ VS Code.
   - Mở Cursor, truy cập tab Extensions cài đặt: Python (AnySphere) và Jupyter (Microsoft).
   - Kiểm tra Git qua terminal Cursor bằng phím tắt `Ctrl + ~` và câu lệnh `git --version`. Nếu chưa có, tải và cài đặt từ trang chủ Git với các tùy chọn mặc định.
   - Tại PowerShell, dùng lệnh `cd ~` trở về thư mục home, dùng `mkdir projects` tạo thư mục và `cd projects` đi vào thư mục dự án.
   - Clone mã nguồn: `git clone https://github.com/ed-donner/agents.git`.
   - Chọn "Open Folder" trong Cursor để mở thư mục `agents` vừa clone.
   - Sao chép và chạy lệnh cài đặt `uv` chính thức của Astral từ tài liệu hướng dẫn lên PowerShell.
   - Chạy lệnh `uv sync` tại root dự án để tự tải Python 3.12 và toàn bộ các dependencies cần thiết.
3. Output: Thư mục môi trường ảo `.venv` được tạo thành công chứa đầy đủ thư viện hoạt động ổn định trên Windows.
4. Control flow / data flow: Chạy tuần tự dưới sự kiểm soát thủ công của lập trình viên thông qua terminal PowerShell.
5. Decision points: Học viên tự lựa chọn các công cụ tương đương nếu muốn (ví dụ dùng VS Code thay vì Cursor).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Command line navigation - điều hướng dòng lệnh`
  - Purpose - mục đích: Sử dụng các lệnh văn bản (`cd`, `ls`, `mkdir`) để di chuyển và quản lý file trong hệ điều hành nhanh chóng thông qua PowerShell thay vì nhấp chuột trên giao diện đồ họa.
  - When to use - dùng khi nào: Sử dụng thường xuyên khi bắt đầu cài đặt, chạy test hoặc khởi chạy các script tự động hóa.
  - Trade-off - đánh đổi: Yêu cầu ghi nhớ chính xác câu lệnh và các tham số điều hướng.
  - Common mistake - lỗi dễ gặp: Gõ sai tên thư mục hoặc nhầm lẫn giữa dấu gạch chéo xuôi `/` và ngược `\` trên các hệ điều hành khác nhau.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Chỉ có các câu lệnh tương tác shell được thực thi thủ công).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Cursor IDE (Mặc định).
  - Pros: Tích hợp sẵn mô hình AI tự động điền code (AI autocomplete) rất thông minh, giao diện quen thuộc do fork từ VS Code.
  - Cons: Có thể gặp một số lỗi giao diện nhỏ, phiên bản miễn phí bị giới hạn số lượt hỏi AI mỗi tháng.
  - When to choose: Phù hợp nhất cho học viên muốn tăng tốc lập trình bằng AI.
- Option: Sử dụng VS Code thuần.
  - Pros: Cực kỳ nhẹ, hoạt động ổn định tuyệt đối và có cộng đồng lập trình viên đông đảo nhất.
  - Cons: Không có sẵn các tính năng AI xịn của Cursor trừ khi cài thêm các extension trả phí bên thứ ba (như Copilot).
  - When to choose: Dành cho học viên máy cấu hình yếu hoặc không có nhu cầu sử dụng các tính năng hỗ trợ viết code của Cursor AI.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: PowerShell báo lỗi chữ đỏ không cho phép chạy script khi khởi chạy cài đặt hoặc chạy tập lệnh kích hoạt môi trường ảo.
  - Root cause: Do Execution Policy bảo mật của Windows đang ở trạng thái mặc định (Restricted).
  - Symptom: Xuất hiện thông báo lỗi `...cannot be loaded because running scripts is disabled on this system`.
  - Fix / prevention: Mở terminal PowerShell và chạy lệnh `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`, nhập `Y` để xác nhận đồng ý phân quyền.

## 11. Knowledge Extension - Kiến thức mở rộng
- Lỗi giới hạn đường dẫn 260 ký tự (Long paths limit) là một vấn đề lịch sử của hệ thống file Windows (FAT/NTFS). Khi lập trình các dự án Node.js hoặc Python có thư mục nested cực sâu (như `.venv/lib/site-packages/...`), Windows có thể báo lỗi hỏng file. Học viên nên bật tính năng hỗ trợ đường dẫn dài bằng cách chỉnh sửa registry tại khóa `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled = 1`.

## 12. Study Pack - Gói ôn tập
### Must remember
- Quá trình setup môi trường trên Windows đòi hỏi lưu ý 4 bẫy lỗi (gotchas) bao gồm phân quyền PowerShell, Firewall, giới hạn 260 ký tự đường dẫn và MS Build Tools C++.
- Cursor IDE và VS Code là hai công cụ soạn thảo mã nguồn chính được khuyên dùng.
- Thư mục ảo `.venv` được tạo tự động bởi lệnh `uv sync` dùng để cô lập các package thư viện của dự án.
- Phím tắt nhanh để mở terminal PowerShell trong Cursor/VS Code là `Ctrl + ~`.
- Trước khi chạy `uv sync`, lập trình viên phải đảm bảo đã mở đúng thư mục root `agents` trong Cursor (kiểm tra tên thư mục in hoa ở cột Explorer bên trái).

### Self-check questions
- Làm thế nào để sửa lỗi phân quyền chạy script `UnauthorizedAccess` trên Windows PowerShell?
- 4 gotchas phổ biến cần lưu ý khi thiết lập môi trường lập trình trên Windows là gì?
- Tại sao phải cài đặt Microsoft Build Tools trên Windows và tuần học nào sẽ bắt buộc cần đến nó?
- Lệnh nào dùng để kiểm tra phiên bản Git đã cài đặt trên máy tính?
- Cách kiểm tra xem Cursor đã mở chính xác thư mục dự án `agents` hay chưa là gì?

### Flashcards
- Q: Phím tắt mở terminal trên Windows Cursor là gì?
  A: `Ctrl + ~` (Control + Backtick).
- Q: Lệnh cài đặt dependencies tự động bằng công cụ `uv` là gì?
  A: `uv sync` (Chạy tại root thư mục dự án).
- Q: Lớp bảo mật nào của Windows có thể chặn quá trình tải package khi chạy `uv sync`?
  A: Phần mềm diệt virus (Antivirus), VPN hoặc Tường lửa (Firewall).

### Interview Q&A nếu phù hợp
- Q: Hãy trình bày cách bạn cô lập môi trường phát triển (development environment) cho một dự án Python trên hệ điều hành Windows và tại sao việc này lại quan trọng?
  A: Trên Windows, tôi sử dụng công cụ quản lý gói `uv` để cô lập môi trường. Bằng cách chạy lệnh `uv sync` ở thư mục gốc của dự án, `uv` sẽ tự động tạo ra một thư mục môi trường ảo `.venv` chứa riêng phiên bản Python phù hợp (ví dụ 3.12) và các gói thư viện dependencies được khai báo trong file cấu hình của dự án. Việc cô lập này cực kỳ quan trọng vì nó ngăn chặn xung đột phiên bản thư viện giữa dự án này với các dự án Python khác trên cùng một máy tính, giúp code hoạt động nhất quán và giảm thiểu lỗi "chạy được trên máy tôi nhưng lỗi trên máy người khác".

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 6. Upgrade to the AI Engineer Agentic Track

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: không có
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu chỉ chứa thông báo chuyển tiếp / nâng cấp khóa học, không có nội dung học thuật hay thực hành.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học này là một thông báo nâng cấp tài khoản / lộ trình học tập từ nền tảng.
- Không chứa nội dung lý thuyết, kỹ thuật giảng dạy hoặc mã nguồn thực hành.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Không có.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Không có.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp bài Windows setup (Bài 5) và là bước đệm chuyển tiếp sang bài macOS setup (Bài 7).

## 5. Core Theory - Lý thuyết cốt lõi
- Không có nội dung lý thuyết được trình bày trong bài này.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn`

## 7. Techniques - Kỹ thuật sử dụng
- Không có kỹ thuật chuyên môn nào được sử dụng.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Không có các lựa chọn kỹ thuật cần so sánh.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Không có lỗi hoặc bẫy kỹ thuật nào.

## 11. Knowledge Extension - Kiến thức mở rộng
- Không có kiến thức mở rộng liên quan.

## 12. Study Pack - Gói ôn tập
### Must remember
- Đây là mục thông tin chuyển tiếp không chứa kiến thức kỹ thuật.

### Self-check questions
- Không áp dụng.

### Flashcards
- Không áp dụng.

### Interview Q&A nếu phù hợp
- Không áp dụng.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 7. Day 1 - Mac Setup - Install Cursor, Git, Clone the Repo and Run UV

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: không có (chỉ có các câu lệnh chạy terminal macOS được mô tả trong transcript)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các bước cài đặt chi tiết trên hệ điều hành macOS được trình bày rõ ràng.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học cung cấp cẩm nang thực hành chi tiết cho người dùng hệ điều hành macOS (Mac và Linux) để thiết lập môi trường phát triển AI Agents.
- Quy trình cài đặt 3 bước cốt lõi trên macOS bao gồm:
  1. Tải và cài đặt Cursor IDE, đồng thời cấu hình extensions Python (AnySphere) và Jupyter (Microsoft).
  2. Cấu hình Git thông qua Xcode Command Line Tools (`xcode-select --install`), tạo thư mục `projects` trong thư mục home, và clone repo mã nguồn.
  3. Cài đặt trình quản lý gói `uv` qua Terminal bằng cURL và chạy `uv sync` để khởi tạo thư mục môi trường ảo `.venv` cô lập của dự án.
- Phân tích các gotchas đặc thù trên macOS như Gatekeeper (chặn chạy ứng dụng ngoài App Store) và tầm quan trọng của Xcode Command Line Tools trong việc biên dịch package Python C/C++.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu quy trình thiết lập môi trường phát triển AI trên macOS và Linux.
  - Hiểu tầm quan trọng của bộ Xcode Command Line Tools và cơ chế shell PATH.
  - Hiểu cách thức Cursor IDE tương tác với môi trường ảo `.venv` trên macOS.
- Practical goals - mục tiêu thực hành:
  - Hoàn thành cài đặt Cursor, Git và clone repo thành công trên macOS.
  - Cài đặt thành công `uv` qua cURL và thực thi lệnh `uv sync` để khởi tạo thư mục `.venv` mà không có lỗi.
- What learner should be able to explain - người học cần giải thích được:
  - Lý do tại sao macOS cần cài đặt Xcode Command Line Tools và cách nạp lại cấu hình shell (`source ~/.zshrc`) để Terminal nhận diện lệnh mới.

## 4. Previous Context - Liên hệ với bài trước
Song hành cùng bài Windows setup (Bài 5) nhưng chuyên biệt cho người dùng hệ điều hành macOS và Linux.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Xcode Command Line Tools - bộ công cụ dòng lệnh Xcode`
  - Meaning - nghĩa: Bộ thư viện và công cụ lập trình tối giản do Apple cung cấp (bao gồm trình biên dịch Clang, Make, Git), cho phép biên dịch mã nguồn C/C++ trực tiếp trong Terminal mà không cần tải bộ Xcode IDE cồng kềnh.
  - Why it matters - vì sao quan trọng: Là điều kiện bắt buộc để biên dịch các package Python viết bằng C/C++ (như một số dependencies của CrewAI ở Tuần 3) trên macOS.
  - Relationship - liên hệ với khái niệm khác: Cài đặt qua lệnh `xcode-select --install`.
- Term - thuật ngữ: `Shell configuration file - tệp cấu hình shell`
  - Meaning - nghĩa: File ẩn nằm ở thư mục home (ví dụ `.zshrc` đối với Zsh shell, `.bash_profile` đối với Bash shell) chứa các đường dẫn hệ thống và cấu hình khởi tạo của terminal.
  - Why it matters - vì sao quan trọng: Dùng để đăng ký đường dẫn cài đặt của `uv` vào biến môi trường hệ thống để hệ điều hành nhận diện lệnh `uv`.
  - Relationship - liên hệ với khái niệm khác: Được cập nhật tự động khi cài đặt `uv` và nạp lại bằng lệnh `source`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thiết lập môi trường chi tiết trên macOS (macOS Environment Setup Pipeline):
1. Input: Máy tính chạy macOS trống.
2. Processing steps:
   - Tải Cursor IDE từ trang chủ `cursor.com`. Cấu hình extensions Python và Jupyter.
   - Kiểm tra Git bằng lệnh `git --version` trong Terminal Cursor. Nếu chưa cài đặt, hệ thống sẽ tự động hiển thị pop-up yêu cầu cài đặt Xcode Command Line Tools.
   - Dùng lệnh `cd ~` trở về thư mục home, chạy `mkdir projects && cd projects` để tạo và di chuyển vào thư mục dự án.
   - Thực thi `git clone https://github.com/ed-donner/agents.git` để lấy mã nguồn.
   - Chọn "Open Folder" trong Cursor để mở thư mục `agents` vừa clone.
   - Chạy lệnh cài đặt `uv` chính thức của Astral: `curl -LsSf https://astral.sh/uv/install.sh | sh`.
   - Nạp lại shell để terminal nhận diện lệnh: `source ~/.zshrc` (hoặc mở terminal mới).
   - Chạy lệnh `uv sync` tại root thư mục dự án để tạo thư mục `.venv`.
3. Output: Thư mục môi trường ảo `.venv` hoàn thành trên macOS.
4. Control flow / data flow: Chạy tuần tự dưới sự kiểm soát thủ công của lập trình viên thông qua terminal macOS (Zsh).
5. Decision points: Học viên tự lựa chọn các công cụ tương đương nếu muốn (ví dụ cài đặt `uv` bằng Homebrew).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Command line package installation - cài đặt gói bằng dòng lệnh`
  - Purpose - mục đích: Sử dụng các lệnh cURL để tải xuống và cài đặt trực tiếp các công cụ hệ thống mà không cần tải thủ công file cài đặt qua trình duyệt.
  - When to use - dùng khi nào: Cài đặt nhanh các công cụ như `uv` hoặc `Homebrew`.
  - Trade-off - đánh đổi: Yêu cầu kết nối mạng ổn định và phải cẩn thận với nguồn tải tập lệnh để tránh rủi ro bảo mật.
  - Common mistake - quên nạp lại file cấu hình shell (`.zshrc`) khiến Terminal báo lỗi không nhận diện được lệnh `uv` sau khi cài đặt.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Chỉ có các câu lệnh macOS Terminal shell).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Cài đặt `uv` thông qua script chính thức (curl).
  - Pros: Nhanh, trực tiếp, luôn có phiên bản mới nhất từ Astral.
  - Cons: Đòi hỏi chạy một script tải trực tiếp từ internet.
  - When to choose: Khuyên dùng cho hầu hết học viên Mac.
- Option: Cài đặt `uv` thông qua trình quản lý gói Homebrew (`brew install uv`).
  - Pros: Dễ dàng quản lý cập nhật tập trung cùng các ứng dụng Mac khác.
  - Cons: Đòi hỏi học viên phải cài đặt sẵn Homebrew trên máy tính trước đó.
  - When to choose: Dành cho lập trình viên Mac đã có sẵn Homebrew.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Terminal báo lỗi `command not found: uv` sau khi cài đặt thành công.
  - Root cause: File cấu hình shell (Zsh) chưa được nạp lại nên chưa nhận diện được đường dẫn của `uv` trong biến `$PATH`.
  - Symptom: Gõ `uv` báo lỗi hệ thống không tìm thấy lệnh.
  - Fix / prevention: Khởi chạy lệnh `source ~/.zshrc` hoặc đơn giản là tắt Terminal đi và mở lại một cửa sổ mới.

## 11. Knowledge Extension - Kiến thức mở rộng
- Hệ điều hành macOS sử dụng shell mặc định là Zsh (Z shell) từ phiên bản macOS Catalina trở đi. Zsh hỗ trợ nhiều tính năng tùy biến mạnh mẽ và autocomplete thông minh hơn so với Bash shell truyền thống của Linux.

## 12. Study Pack - Gói ôn tập
### Must remember
- Xcode Command Line Tools là thành phần bắt buộc để chạy Git và biên dịch các package Python trên macOS.
- macOS sử dụng phím tắt `Cmd + ~` để mở terminal trong Cursor/VS Code thay vì `Ctrl + ~` như trên Windows.
- Lệnh cài đặt `uv` trên macOS sử dụng công cụ cURL.
- Sau khi cài đặt `uv`, cần chạy `source ~/.zshrc` để nạp lại cấu hình shell và nhận diện lệnh mới.
- Vòng lặp cài đặt luôn kết thúc bằng lệnh `uv sync` tại root thư mục dự án.

### Self-check questions
- Lệnh nào dùng để cài đặt Xcode Command Line Tools trên macOS?
- Cách khắc phục lỗi `command not found: uv` sau khi cài đặt trên Mac là gì?
- macOS sử dụng shell mặc định nào từ phiên bản Catalina trở đi?
- Tại sao bạn nên mở terminal mới hoặc dùng lệnh `source` sau khi cài đặt các công cụ CLI?
- Sự khác biệt về phím tắt mở terminal trong Cursor giữa Windows và Mac là gì?

### Flashcards
- Q: Lệnh cURL để cài đặt `uv` trên macOS là gì?
  A: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Q: Phím tắt mở terminal trên macOS Cursor là gì?
  A: `Cmd + ~` (hoặc `Cmd + j` / `Cmd + Shift + C` tùy thuộc vào cấu hình).
- Q: Shell mặc định của macOS hiện tại là gì?
  A: Zsh (Z shell).

### Interview Q&A nếu phù hợp
- Q: Hãy trình bày cách bạn cài đặt và quản lý các công cụ dòng lệnh (CLI tools) như Git hay Python trên hệ điều hành macOS một cách chuyên nghiệp?
  A: Trên macOS, phương pháp chuyên nghiệp nhất là sử dụng trình quản lý gói Homebrew. Đầu tiên, tôi cài đặt Homebrew, sau đó sử dụng nó để cài đặt các công cụ khác như Git (`brew install git`) hoặc Python. Tuy nhiên, đối với việc quản lý các thư viện Python chuyên biệt cho từng dự án, tôi sử dụng `uv` của Astral. Tôi cài đặt `uv` qua cURL hoặc Homebrew, sau đó để `uv` tự động tải phiên bản Python cần thiết và cài đặt độc lập vào thư mục `.venv` của dự án đó thông qua lệnh `uv sync`, giúp tránh xung đột với các phiên bản Python mặc định của hệ điều hành macOS.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 8. Day 1 - Set Up Your OpenAI API Key and .env File for the First Lab

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Mô tả cấu trúc file `.env` và cơ chế nạp biến môi trường ở các ô code đầu tiên của file Jupyter Notebook [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/1_lab1.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các bước cấu hình biến môi trường khớp chính xác với mã nguồn thực tế.

## 2. Executive Summary - Tóm tắt cốt lõi
- Bài học hướng dẫn thiết lập tài khoản và tạo mã khóa API Key chính thức trên nền tảng OpenAI (`platform.openai.com`).
- Nhấn mạnh quy trình cấu hình khóa an toàn: Key phải ở cấp độ tổ chức (Organization level) liên kết với dự án mặc định (Default project) và được cấp toàn quyền (All permissions) để tránh lỗi gọi mô hình.
- Phân tích chi tiết vai trò của file cấu hình `.env` cục bộ (local environment file): Đóng vai trò là nơi lưu trữ bảo mật các khóa API Key cá nhân, giúp code chạy được trên máy của lập trình viên mà không làm lộ thông tin nhạy cảm khi chia sẻ code lên Git/GitHub (do tệp `.env` đã được đưa vào cấu hình `.gitignore`).
- Hướng dẫn cấu trúc khai báo khóa chuẩn trong file `.env` (ví dụ: `OPENAI_API_KEY=sk-proj-...`) và cách lưu file trên ổ cứng.
- Thực hành thao tác trên Cursor IDE để kết nối file `.env` với Jupyter Notebook: Chọn đúng nhân môi trường ảo Python `.venv (Python 3.12)` và chạy các lệnh nạp biến môi trường bằng thư viện `python-dotenv`.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động của biến môi trường (environment variables) và lý do tại sao không nên gán trực tiếp API Key vào mã nguồn (hardcoding).
  - Hiểu sự khác biệt về quyền hạn giữa API Key ở cấp độ dự án (project level) và cấp độ tổ chức (organization level).
  - Hiểu vai trò bảo mật của tệp `.env` và cơ chế ngăn chặn gửi khóa của Cursor IDE.
- Practical goals - mục tiêu thực hành:
  - Tạo thành công OpenAI API Key cấp độ tổ chức và nạp tối thiểu $5 vào tài khoản.
  - Tạo file văn bản chuẩn đặt tên chính xác là `.env` tại thư mục root của dự án.
  - Cấu hình biến môi trường và chạy thử thành công các ô lệnh nạp biến trong file [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/1_lab1.ipynb) trả về kết quả `True`.
- What learner should be able to explain - người học cần giải thích được:
  - Ý nghĩa của hàm `load_dotenv(override=True)` và tại sao cần in kiểm tra tiền tố API Key cắt chuỗi thay vì in toàn bộ khóa.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp các bài học setup hệ thống (Bài 5 & 7), chuẩn bị các thông tin xác thực (credentials) để sẵn sàng thực hiện các lệnh gọi LLM trực tiếp trong bài học thực hành code đầu tiên (Bài 9).

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Environment Variable - biến môi trường`
  - Meaning - nghĩa: Các biến cấu hình dạng Key-Value nằm ngoài mã nguồn của chương trình, do hệ điều hành hoặc môi trường runtime quản lý, giúp thay đổi hành vi ứng dụng động mà không cần sửa code.
  - Why it matters - vì sao quan trọng: Đảm bảo bảo mật tối đa cho các khóa bí mật (secrets), mật khẩu, token kết nối của dự án.
  - Relationship - liên hệ với khái niệm khác: Được đọc và truy xuất trong chương trình Python thông qua module hệ thống `os.getenv()`.
- Term - thuật ngữ: `.env file - tệp biến môi trường`
  - Meaning - nghĩa: File văn bản phẳng lưu trữ cục bộ các cặp khai báo biến môi trường cho dự án. Thường được đưa vào file `.gitignore` để không bị push lên các kho lưu trữ mã nguồn mở.
  - Why it matters - vì sao quan trọng: Giúp thiết lập môi trường chạy cục bộ nhanh chóng và an toàn cho từng lập trình viên trong đội ngũ phát triển.
  - Relationship - liên hệ với khái niệm khác: Được phân tích và nạp vào bộ nhớ tiến trình bằng thư viện `python-dotenv`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình cấu hình API Key và nạp biến môi trường (API Key Setup & Environment Loading Pipeline):
1. Input: Chuỗi API Key được tạo từ tài khoản OpenAI platform.
2. Processing steps:
   - Tạo một file mới đặt tên chính xác là `.env` tại root của dự án `agents`.
   - Viết câu lệnh: `OPENAI_API_KEY=sk-proj-xxxxxx` (không có dấu cách quanh dấu `=`, thay `xxxxxx` bằng key thật).
   - Nhấn lưu file (Ctrl+S trên Windows, Cmd+S trên Mac) để đảm bảo file được ghi xuống đĩa cứng (xóa dấu chấm tròn trắng trên tab file của Cursor).
   - Mở Jupyter notebook [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/1_lab1.ipynb) trong Cursor.
   - Nhấp vào nút "Select Kernel" ở góc trên bên phải, chọn "Python Environments" và chọn nhân `.venv` (Python 3.12).
   - Khởi chạy ô lệnh chứa lệnh: `from dotenv import load_dotenv` để import module.
   - Khởi chạy ô lệnh chứa lệnh: `load_dotenv(override=True)` để nạp biến. Kết quả trả về của hàm này phải là `True`.
   - Khởi chạy ô lệnh tiếp theo để đọc biến bằng module `os` và in ra 8 ký tự đầu tiên của key nhằm kiểm tra.
3. Output: Output của ô lệnh in ra tiền tố của API key dạng `sk-proj-` và xác nhận key tồn tại.
4. Control flow / data flow: Chạy tuần tự các ô lệnh từ trên xuống dưới trong Jupyter Notebook.
5. Decision points: Học viên chọn khai báo các key khác tương ứng (như `GOOGLE_API_KEY` hay `GEMINI_API_KEY`) nếu sử dụng nhà cung cấp LLM khác.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Environment variable overriding - ghi đè biến môi trường`
  - Purpose - mục đích: Ép buộc hệ thống ghi đè các biến cấu hình từ tệp `.env` cục bộ lên các biến môi trường cùng tên đang có sẵn trong hệ điều hành.
  - When to use - dùng khi nào: Sử dụng tham số `override=True` trong hàm `load_dotenv()`.
  - Trade-off - đánh đổi: Có thể vô tình đè lên một cấu hình hệ thống toàn cục nếu đặt tên trùng lặp.
  - Common mistake - không khai báo `override=True` khiến Python tiếp tục đọc khóa cũ hoặc giá trị trống đã lưu trong bộ nhớ cache hệ thống.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các ô code đầu tiên của file [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/1_lab1.ipynb) (ô 1, 2 và 4)
- Purpose - mục đích: Nạp tệp cấu hình biến môi trường `.env`, đọc biến môi trường hệ thống và xác thực sự tồn tại của khóa trước khi chạy gọi API.
- Key logic - logic chính: Import hàm `load_dotenv` để đưa cấu hình từ file `.env` vào tiến trình hiện tại của kernel. Sử dụng module `os` đọc giá trị và cắt chuỗi `[:8]` để hiển thị kiểm tra an toàn.
- Important lines / functions:
  * `from dotenv import load_dotenv`: Import thư viện để đọc file cấu hình.
  * `load_dotenv(override=True)`: Đọc file `.env` tại root, ghi đè lên bộ nhớ tiến trình, trả về `True` nếu thành công.
  * `import os`: Thư viện tương tác với hệ điều hành.
  * `os.getenv('OPENAI_API_KEY')`: Đọc giá trị của biến môi trường hệ thống.
  * `openai_api_key[:8]`: Cắt chuỗi lấy 8 ký tự đầu của API Key để bảo mật thông tin nhạy cảm khi log ra màn hình.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Nhập hàm load_dotenv để đọc tệp .env cục bộ
  from dotenv import load_dotenv
  
  # Nạp các khóa từ file .env vào bộ nhớ tiến trình Python, cho phép ghi đè các cấu hình cũ
  load_dotenv(override=True)
  
  # Sử dụng thư viện os của hệ thống để đọc biến môi trường
  import os
  openai_api_key = os.getenv('OPENAI_API_KEY')
  
  # Kiểm tra và in ra tiền tố của khóa để xác nhận nạp thành công mà không làm lộ toàn bộ khóa
  if openai_api_key:
      print(f"OpenAI API Key exists and begins {openai_api_key[:8]}")
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Cấu hình API Key thông qua file `.env` (Mặc định).
  - Pros: Bảo mật tuyệt đối mã nguồn, dễ dàng chia sẻ code cho đội nhóm, dễ thay đổi cấu hình khóa.
  - Cons: Yêu cầu cài đặt thư viện ngoài `python-dotenv`.
  - When to choose: Phương pháp tốt nhất được áp dụng rộng rãi trong phát triển phần mềm doanh nghiệp.
- Option: Nhập trực tiếp API Key vào code (Hardcoding).
  - Pros: Nhanh gọn, không cần file cấu hình phụ.
  - Cons: Cực kỳ nguy hiểm, dễ bị rò rỉ khóa lên GitHub công cộng và bị khai thác tài chính ngoài ý muốn.
  - When to choose: Tuyệt đối không sử dụng trên thực tế (Anti-pattern).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lệnh `load_dotenv()` trả về giá trị `False`.
  - Root cause: Lập trình viên quên lưu file `.env` trên Cursor (tab file hiển thị dấu chấm tròn trắng), đặt file ở sai vị trí (phải đặt ở root thư mục dự án), hoặc đặt tên file sai (ví dụ `.env.txt`).
  - Symptom: Lệnh trả về `False` và các ô lệnh gọi API sau đó báo lỗi xác thực.
  - Fix / prevention: Nhấn lưu file `.env`, kiểm tra kỹ tên file chính xác là `.env` (không có đuôi file) và nằm ở thư mục root dự án.

## 11. Knowledge Extension - Kiến thức mở rộng
- Cursor IDE hiển thị biểu tượng dừng màu đỏ (stop sign) bên cạnh file `.env` ở cột Explorer bên trái. Đây là một tính năng bảo mật thông minh của Cursor để thông báo cho lập trình viên biết rằng file này đang bị bỏ qua và nội dung nhạy cảm bên trong sẽ không bao giờ được gửi đến các mô hình AI phục vụ cho các tính năng autocomplete của Cursor, đảm bảo an toàn tuyệt đối thông tin khóa.

## 12. Study Pack - Gói ôn tập
### Must remember
- OpenAI API Key dùng cho nhà phát triển khác hoàn toàn với tài khoản người dùng cuối ChatGPT.
- Phải tạo API Key ở cấp độ tổ chức (Organization level) và chọn default project để có đầy đủ quyền.
- File biến môi trường bắt buộc phải đặt tên chính xác là `.env` và lưu tại root của dự án.
- Dấu chấm tròn trắng trên tab file của Cursor báo hiệu file chưa được lưu xuống đĩa cứng.
- Phải chọn đúng kernel `.venv` cho Jupyter Notebook trong Cursor trước khi chạy code.

### Self-check questions
- Giải thích sự khác biệt giữa API Key ở cấp độ dự án và cấp độ tổ chức của OpenAI.
- Tại sao hàm `load_dotenv` trả về `False` và cách khắc phục lỗi này?
- Vai trò của tham số `override=True` trong hàm `load_dotenv` là gì?
- Tại sao in kiểm tra API Key chỉ nên in 8 ký tự đầu tiên?
- Biểu tượng biển báo dừng (stop sign) bên cạnh file `.env` trên Cursor IDE có ý nghĩa gì?

### Flashcards
- Q: Lệnh nạp biến môi trường từ file `.env` là gì?
  A: `load_dotenv(override=True)`
- Q: Lệnh đọc biến môi trường hệ thống trong Python là gì?
  A: `os.getenv('TÊN_BIẾN')`
- Q: File chứa các khóa bí mật cục bộ của dự án phải đặt tên là gì?
  A: `.env`

### Interview Q&A nếu phù hợp
- Q: Tại sao bạn không nên đưa API Keys trực tiếp vào mã nguồn và bạn sẽ làm thế nào để quản lý chúng một cách an toàn trong dự án?
  A: Việc đưa trực tiếp API Keys vào mã nguồn (hardcoding) cực kỳ nguy hiểm vì khi mã nguồn được đẩy lên hệ thống Git công cộng (như GitHub), các khóa này sẽ bị lộ và kẻ xấu có thể quét được để sử dụng trái phép, gây thiệt hại lớn về tài chính hoặc rò rỉ dữ liệu. Để quản lý an toàn, tôi lưu các khóa này vào một file cấu hình cục bộ tên là `.env` tại máy cá nhân, đồng thời thêm file `.env` này vào file `.gitignore` để Git không theo dõi và đẩy lên máy chủ. Trong mã nguồn, tôi sử dụng thư viện `python-dotenv` để nạp các biến này từ file `.env` vào bộ nhớ tiến trình lúc chạy và sử dụng `os.getenv()` để đọc động giá trị biến, đảm bảo mã nguồn đẩy lên GitHub hoàn toàn sạch và an toàn.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 9. Day 1 - Your First OpenAI API Call and Chaining LLM Calls in Python

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng (Chi tiết toàn bộ phần code lập trình gọi API và chaining trong file Jupyter Notebook [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/1_lab1.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Toàn bộ mã nguồn chạy thực tế trong lab khớp chính xác với giải thích trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Thực hành viết code Python gọi OpenAI API chính thức đầu tiên của khóa học bằng cách sử dụng mô hình rẻ nhất là `gpt-5.4-nano`.
- Giới thiệu cấu trúc danh sách tin nhắn (messages list) tiêu chuẩn của API: Một danh sách chứa các từ điển Python biểu diễn vai trò và nội dung: `[{"role": "user", "content": "..."}]`.
- Khám phá kỹ thuật `LLM Chaining - chuỗi liên kết mô hình ngôn ngữ`: Kết nối nhiều cuộc gọi mô hình liên tiếp sao cho kết quả đầu ra của cuộc gọi trước đóng vai trò làm dữ liệu đầu vào cho cuộc gọi sau. Đây là viên gạch nền tảng sơ khai để xây dựng các Agent loop phức tạp hơn.
- Trực quan hóa quy trình Chaining qua bài toán đố IQ 3 bước:
  1. Gọi mô hình `gpt-5.4-mini` đề xuất một câu hỏi IQ đầy thử thách.
  2. Lấy câu hỏi đó gửi lại cho mô hình `gpt-5.4-mini` giải thích và trả lời.
  3. Gửi cả câu hỏi và câu trả lời sang mô hình mạnh nhất là `gpt-5.4` đóng vai trò giám khảo (`LLM-as-a-judge`) để đánh giá đáp án.
- Thiết lập bài tập thực hành ứng dụng thương mại: Thiết lập chuỗi chaining 3 bước để tự động tạo cơ hội kinh doanh AI Agent (Lựa chọn ngành -> Tìm pain point -> Đề xuất giải pháp Agentic) và khuyến khích học viên nộp pull request đóng góp vào thư mục `Community Contributions`.
- Giới thiệu cách thức sử dụng Cursor Agent (`Ctrl + L` / `Cmd + L`) để giải thích code và hỗ trợ gỡ lỗi nhanh chóng.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cấu trúc JSON của API chat completions (mảng messages, định dạng từ điển role và content).
  - Hiểu nguyên lý hoạt động và tầm quan trọng của kỹ thuật LLM Chaining đối với việc giải quyết các tác vụ phức tạp.
  - Hiểu cách thức áp dụng kỹ thuật LLM-as-a-judge để tự động hóa việc chấm điểm và đánh giá chất lượng kết quả.
- Practical goals - mục tiêu thực hành:
  - Viết code Python khởi tạo OpenAI client và thực hiện thành công cuộc gọi API lấy fun fact.
  - Chạy thành công quy trình Chaining 3 bước (IQ Question -> Answer -> Evaluate) và hiển thị kết quả định dạng Markdown đẹp mắt.
  - Hoàn thành bài tập tự lập trình chuỗi sinh ý tưởng cơ hội kinh doanh AI Agent.
- What learner should be able to explain - người học cần giải thích được:
  - Khái niệm LLM Chaining, tại sao kỹ thuật này lại là bước đệm quan trọng hướng tới Agentic AI, và cách thức hoạt động của mô hình đánh giá (LLM-as-a-judge).

## 4. Previous Context - Liên hệ với bài trước
Kế thừa cấu hình API Key và file `.env` đã được load thành công ở Bài 8 để viết dòng code lập trình gọi mô hình AI đầu tiên của khóa học.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `LLM Chaining - chuỗi liên kết mô hình ngôn ngữ`
  - Meaning - nghĩa: Kỹ thuật thiết kế hệ thống phần mềm AI trong đó nhiều cuộc gọi mô hình ngôn ngữ lớn (LLM calls) được liên kết tuần tự, lấy output của bước trước chèn vào prompt làm input của bước sau để giải quyết một tác vụ lớn hơn.
  - Why it matters - vì sao quan trọng: Giúp phá vỡ các nhiệm vụ phức tạp, đòi hỏi nhiều bước suy luận thành các bước nhỏ hơn, giúp mô hình xử lý tập trung và tăng tính chính xác của kết quả cuối cùng.
  - Relationship - liên hệ với khái niệm khác: Là kiến trúc cơ bản để xây dựng các Agent workflows và Agent loops.
- Term - thuật ngữ: `LLM-as-a-judge - mô hình ngôn ngữ lớn đóng vai trò giám khảo`
  - Meaning - nghĩa: Kỹ thuật sử dụng một mô hình LLM mạnh (thường là mô hình lớn hơn, ví dụ GPT-4 hoặc GPT-5.4) để đánh giá, chấm điểm hoặc kiểm tra chất lượng kết quả đầu ra của một mô hình khác.
  - Why it matters - vì sao quan trọng: Tự động hóa quá trình kiểm thử chất lượng và đánh giá dữ liệu phi cấu trúc mà code logic thông thường không thể tự kiểm tra.
  - Relationship - liên hệ với khái niệm khác: Bước thứ 3 trong chuỗi IQ test demo của bài học.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Chaining 3 bước đánh giá IQ (3-Step IQ Chaining Pipeline):
1. Input: Prompt yêu cầu tạo câu hỏi IQ: "Please propose a hard, challenging question to assess someone's IQ. Respond only with the question."
2. Processing steps:
   - Bước 1 (Tạo câu hỏi): Gọi `gpt-5.4-mini` để sinh ra câu hỏi khó (ví dụ: bài toán đố kim đồng hồ tạo góc 90 độ).
   - Bước 2 (Giải câu hỏi): Trích xuất câu hỏi từ output của Bước 1, đóng gói vào messages list mới và gửi lại cho `gpt-5.4-mini` để tạo câu trả lời giải thích chi tiết (đầu ra dạng Markdown chứa đáp án 22 lần).
   - Bước 3 (Đánh giá đáp án): Đóng gói cả câu hỏi của Bước 1 và câu trả lời của Bước 2 vào một template F-string. Gửi toàn bộ nội dung sang mô hình mạnh hơn (`gpt-5.4`) đóng vai trò giám khảo để đánh giá tính chính xác của đáp án.
3. Output: Phản hồi đánh giá chi tiết của mô hình giám khảo (ví dụ xác nhận đáp án 22 lần là đúng kèm theo các điều kiện giả định).
4. Control flow / data flow: Dòng dữ liệu di chuyển tuần tự: Prompt -> LLM 1 (Question) -> LLM 2 (Answer) -> LLM 3 (Judge) -> Final Evaluation.
5. Decision points: Lập trình viên lựa chọn phân bổ các model có kích thước và chi phí khác nhau (như Mini, Nano hay bản lớn) cho từng bước để tối ưu hóa hiệu năng và chi phí.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `LLM Chaining - chuỗi liên kết LLM`
  - (Đã mô tả ở phần Core Theory).
- Technique - kỹ thuật: `Prompt template formatting - định dạng mẫu prompt`
  - Purpose - mục đích: Sử dụng các chuỗi định dạng (F-string trong Python) để chèn động các kết quả trung gian thu được từ các cuộc gọi mô hình trước đó vào một mẫu prompt chỉ dẫn lớn hơn.
  - When to use - dùng khi nào: Sử dụng liên tục trong quá trình kết nối (chaining) các bước xử lý của mô hình.
  - Trade-off - đánh đổi: Phải thiết lập cấu trúc xuống dòng và thụt lề chuẩn để tránh làm phá hỏng định dạng văn bản gửi cho mô hình.
  - Common mistake - quên ký tự `f` dẫn đến việc Python không render giá trị của biến mà gửi nguyên văn tên biến dạng chữ sang mô hình.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Phần cuối của file Jupyter Notebook [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/1_lab1.ipynb) (từ cell số 5 đến cell số 13)
- Purpose - mục đích: Khởi tạo client, gọi API cơ bản và thực thi chuỗi Chaining 3 bước.
- Key logic - logic chính: Tạo client `OpenAI()`, sử dụng `openai.chat.completions.create` với các tham số `model` và `messages`. Lấy kết quả từ `response.choices[0].message.content` để làm đầu vào cho lần gọi tiếp theo.
- Important lines / functions:
  * `openai = OpenAI()`: Khởi tạo client kết nối với API của OpenAI (tự động đọc khóa từ biến môi trường `OPENAI_API_KEY`).
  * `openai.chat.completions.create(...)`: Phương thức gửi yêu cầu chat completion đến OpenAI server.
  * `model="gpt-5.4-nano"` và `model="gpt-5.4-mini"`: Chọn lựa các model có chi phí khác nhau.
  * `response.choices[0].message.content`: Đường dẫn truy xuất nội dung văn bản phản hồi từ API response.
  * `display(Markdown(answer))`: Trực quan hóa câu trả lời dạng Markdown cho đẹp mắt trong Jupyter.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Khởi tạo client OpenAI
  openai = OpenAI()
  
  # Gửi tin nhắn lấy câu hỏi IQ
  question_prompt = "Please propose a hard, challenging question to assess someone's IQ. Respond only with the question."
  messages = [{"role": "user", "content": question_prompt}]
  
  # Gọi LLM (sử dụng gpt-5.4-mini để tiết kiệm chi phí nhưng suy luận đủ tốt)
  response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
  question = response.choices[0].message.content
  print("Câu hỏi IQ:", question)
  
  # Gửi câu hỏi này sang bước tiếp theo để lấy câu trả lời
  messages = [{"role": "user", "content": question}]
  response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
  answer = response.choices[0].message.content
  
  # Sử dụng F-string để lắp ghép câu hỏi và câu trả lời cho bước đánh giá
  evaluation_prompt = f"""
  Here is a question:
  {question}
  
  And here is a possible answer that might be correct or incorrect:
  {answer}
  
  Please evaluate if the answer is correct or incorrect.
  """
  
  # Gọi mô hình mạnh nhất (gpt-5.4) đóng vai trò giám khảo đánh giá kết quả
  messages = [{"role": "user", "content": evaluation_prompt}]
  response = openai.chat.completions.create(model="gpt-5.4", messages=messages)
  print("Kết quả đánh giá:", response.choices[0].message.content)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Chaining các mô hình nhỏ (nano/mini) kết hợp mô hình lớn (GPT-4/GPT-5) làm giám khảo.
  - Pros: Tiết kiệm tối đa chi phí API (do Mini/Nano rẻ hơn mô hình lớn hàng chục lần) mà vẫn đảm bảo bước kiểm soát chất lượng cuối cùng chính xác.
  - Cons: Đòi hỏi viết nhiều code điều phối dòng dữ liệu phức tạp hơn.
  - When to choose: Phù hợp nhất cho các hệ thống Agent thương mại cần tối ưu hóa chi phí vận hành.
- Option: Chỉ sử dụng duy nhất mô hình lớn (GPT-4/GPT-5) cho toàn bộ các bước.
  - Pros: Đơn giản, độ chính xác cao nhất ở mọi khâu.
  - Cons: Chi phí token cực kỳ đắt đỏ khi chạy ở quy mô lớn.
  - When to choose: Khi dự án có ngân sách dư dả hoặc tác vụ ở các bước đầu cực kỳ phức tạp.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi `NameError` khi chạy các cell code trong Jupyter Notebook.
  - Root cause: Lập trình viên chạy các ô code không đúng thứ tự từ trên xuống dưới (ví dụ chạy ô gọi API trước khi chạy ô khởi tạo client `openai`).
  - Symptom: Python báo lỗi `NameError: name 'openai' is not defined`.
  - Fix / prevention: Luôn chạy tuần tự các cell code từ đầu notebook, kiểm tra số thứ tự thực thi hiển thị ở cột bên trái của cell.

## 11. Knowledge Extension - Kiến thức mở rộng
- Bài tập mở rộng tự thực hành yêu cầu học viên chaining 3 bước để sinh ý tưởng cơ hội kinh doanh AI Agent: Chọn ngành -> Pain point -> Giải pháp. Điều này giúp học viên hình dung cách áp dụng chaining vào các quy trình tự động hóa tư duy thực tế.

## 12. Study Pack - Gói ôn tập
### Must remember
- Cuộc gọi OpenAI API yêu cầu dữ liệu đầu vào là messages dạng list chứa dicts: role (user, assistant, system) và content.
- LLM Chaining là kỹ thuật kết nối nhiều cuộc gọi mô hình liên tiếp để giải quyết bài toán đa bước một cách có cấu trúc.
- LLM-as-a-judge sử dụng mô hình mạnh hơn làm giám khảo để tự động hóa việc đánh giá chất lượng kết quả.
- Ô chạy trong Jupyter Notebook thực thi theo thứ tự người dùng bấm chạy, không phụ thuộc vào thứ tự hiển thị dòng trên/dưới.
- Sử dụng F-string trong Python là cách thông dụng nhất để định dạng mẫu prompt động trong chaining.

### Self-check questions
- Giải thích khái niệm LLM Chaining và tại sao nó lại được coi là bước đi đầu tiên hướng tới Agentic AI?
- Mô tả quy trình 3 bước chaining giải IQ đố trong bài học.
- Tại sao trong bài học lại kết hợp model `gpt-5.4-mini` với model `gpt-5.4` thay vì dùng toàn bộ `gpt-5.4`?
- Làm thế nào để giải quyết lỗi `NameError: name 'openai' is not defined` trong Jupyter Notebook?
- Giao diện gọi Cursor Agent hỗ trợ lập trình viên làm những gì?

### Flashcards
- Q: Cấu trúc của messages list gửi cho OpenAI API là gì?
  A: `[{"role": "user", "content": "nội dung tin nhắn"}]`
- Q: Kỹ thuật LLM-as-a-judge nghĩa là gì?
  A: Sử dụng một mô hình LLM lớn, mạnh làm giám khảo để đánh giá độ chính xác của mô hình khác.
- Q: Làm thế nào để render văn bản Markdown đẹp mắt trong Jupyter Notebook?
  A: Sử dụng thư viện `IPython.display` và gọi `display(Markdown(văn_bản_md))`.

### Interview Q&A nếu phù hợp
- Q: Bạn hãy giải thích khái niệm LLM Chaining, các trường hợp sử dụng tối ưu và so sánh nó với việc sử dụng một Prompt đơn lẻ cực kỳ chi tiết (Mega-Prompt) để giải quyết tác vụ phức tạp?
  A: LLM Chaining là kỹ thuật chia nhỏ một bài toán phức tạp thành nhiều bước nhỏ hơn và sử dụng các cuộc gọi LLM nối tiếp nhau, lấy output của bước trước chèn vào prompt của bước sau để xử lý.
  * So sánh với Mega-Prompt:
    - Về độ chính xác: Một Mega-Prompt đơn lẻ bắt LLM phải thực hiện quá nhiều tác vụ tư duy cùng một lúc (như phân tích, lập kế hoạch, viết code, tự kiểm tra), dẫn đến mô hình bị quá tải thông tin và dễ đưa ra kết quả lỗi. Chaining cô lập từng nhiệm vụ cụ thể ở từng bước nên mô hình tập trung sâu hơn, độ chính xác cao hơn.
    - Về chi phí: Với Chaining, chúng ta có thể phân bổ các mô hình nhỏ, rẻ (như GPT-4o Mini) cho các tác vụ phụ đơn giản ở bước đầu và chỉ dùng mô hình lớn đắt tiền (như GPT-4o) cho bước cuối cùng cần tư duy mạnh, giúp giảm đáng kể chi phí token so với việc dùng mô hình lớn cho toàn bộ Mega-Prompt.
    - Về gỡ lỗi: Chaining giúp lập trình viên dễ dàng định vị bước nào trong chuỗi đang bị lỗi để sửa đổi prompt hoặc cấu trúc, trong khi Mega-Prompt rất khó gỡ lỗi vì kết quả trả ra gộp chung.
  * Trường hợp sử dụng tối ưu: Rất phù hợp cho các quy trình như viết bài viết (Lập dàn ý -> Viết nháp -> Biên tập), kiểm tra code (Đọc code -> Sinh test cases -> Chạy đánh giá), hoặc hệ thống chăm sóc khách hàng (Phân loại ý định -> Tra cứu tài liệu -> Soạn câu trả lời -> Kiểm duyệt an toàn).

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.
