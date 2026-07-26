# Day 1 - MCP Foundations & Web-Browsing Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

---

# 120. Day 1 - Welcome to MCP Week - Agent Frameworks and the Agent Harness

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 1-7)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: không có (đây là Day 1)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các nguồn nhất quán hoàn toàn về khái niệm và cấu trúc bài học.

## 2. Executive Summary - Tóm tắt cốt lõi
- Chào mừng học viên đến với tuần 6 - tuần cuối cùng của khóa học (MCP week), tuần học được tác giả đánh giá là hấp dẫn và thực chiến nhất.
- Khuyến nghị học viên đã nhảy cóc thẳng tới tuần 6 nên quay lại học tuần 1 và tuần 2 để nắm vững nền tảng về `native LLM call - cuộc gọi mô hình ngôn ngữ lớn nguyên bản` và `OpenAI Agents SDK`.
- Tái khẳng định định nghĩa của `AI agent (đại lý trí tuệ nhân tạo)`: Là sự kết hợp giữa một `LLM (mô hình ngôn ngữ lớn)` được trang bị `tool (công cụ)` và đặt trong một `loop (vòng lặp)` nhằm đạt được `goal (mục tiêu)`.
- Giới thiệu khái niệm `Agent harness - khung đỡ/bệ phóng agent` là thuật ngữ chỉ toàn bộ phần hạ tầng bao gồm vòng lặp và công cụ để vận hành một LLM thành một Agent hoạt động độc lập.
- Trình bày một `continuum (dải liên tục)` của các `agent framework (khung phát triển đại lý)` từ mức độ thấp/nhẹ (lập trình viên tự viết nhiều) đến mức độ cao/nặng (khung đóng gói sẵn nhiều tính năng).
- Khái quát về `Claude Agent SDK - bộ phát triển Claude Agent`, một SDK đặc thù của Anthropic dùng để lập trình và điều khiển Claude Code thông qua Python hoặc TypeScript, không hỗ trợ hoán đổi mô hình khác.
- Lựa chọn điểm rơi trên dải liên tục tùy thuộc vào tính chất dự án, độ trưởng thành của sản phẩm và năng lực của đội ngũ phát triển.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu rõ định nghĩa của Agent thông qua công thức: LLM + Harness = Agent.
  - Phân biệt được các loại `framework (khung phát triển)` trên dải liên tục (continuum) từ mức độ thấp (low-level) đến mức độ cao (high-level).
  - Nắm được khái niệm sơ bộ và vị trí của Claude Agent SDK.
- **Practical goals - mục tiêu thực hành:**
  - Nhận diện được khi nào nên chọn framework gọn nhẹ để tăng khả năng kiểm soát và dễ dàng `debug (gỡ lỗi)`.
- **What learner should be able to explain - người học cần giải thích được:**
  - Giải thích khái niệm `Agent harness` và tại sao các framework mức độ cao đôi khi gây khó khăn khi gỡ lỗi.
  - Định vị được các framework phổ biến (LangGraph, OpenAI Agents SDK, CrewAI) trên dải liên tục.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này là bài khai mở của tuần 6, đóng vai trò liên kết và hệ thống hóa lại toàn bộ các công nghệ đã học từ Tuần 1 đến Tuần 5: từ việc gọi API trực tiếp ở tuần 1, dùng OpenAI Agents SDK ở tuần 2, CrewAI ở tuần 3, LangGraph ở tuần 4 và các framework khác ở tuần 5.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Agent harness - khung đỡ/bệ phóng agent`
  - **Meaning - nghĩa:** Phần mã nguồn và hạ tầng bao quanh LLM, chịu trách nhiệm quản lý vòng lặp chạy, kiểm soát trạng thái, tích hợp công cụ và xử lý bộ nhớ.
  - **Why it matters - vì sao quan trọng:** Đây là thành phần quyết định giúp biến một mô hình ngôn ngữ tĩnh thành một thực thể chủ động thực hiện hành vi.
- **Term - thuật ngữ:** `Framework continuum - dải liên tục của khung phát triển`
  - **Meaning - nghĩa:** Sự phân cấp các công cụ hỗ trợ xây dựng Agent dựa trên mức độ trừu tượng hóa (abstraction). Bên trái là mức thấp (kiểm soát cao, như LangGraph), bên phải là mức cao (tiện lợi cao, như CrewAI, LangChain Deep Agents).
  - **Why it matters - vì sao quan trọng:** Giúp nhà phát triển định hướng kiến trúc dự án phù hợp với bài toán thực tế.
- **Term - thuật ngữ:** `Claude Agent SDK - bộ phát triển Claude Agent`
  - **Meaning - nghĩa:** SDK chính thức do Anthropic cung cấp nhằm vận hành programmatic đối với công cụ Claude Code bằng Python hoặc TypeScript.
  - **Why it matters - vì sao quan trọng:** Khác với các framework trung lập, SDK này được tối ưu hóa cực kỳ sâu và chỉ chạy duy nhất với các dòng mô hình Claude.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline rõ ràng trong tài liệu nguồn` do bài này là bài lý thuyết tổng quan giới thiệu và định hướng kiến trúc.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Control-convenience trade-off - đánh đổi giữa kiểm soát và tiện lợi`
  - **Purpose - mục đích:** Lựa chọn công cụ phát triển tối ưu.
  - **When to use - dùng khi nào:** Sử dụng khi thiết kế hệ thống Agent từ đầu.
  - **Trade-off - đánh đổi:** Framework mức thấp đòi hỏi lập trình viên viết nhiều code tự thiết kế graph hơn nhưng dễ gỡ lỗi; framework mức cao (như CrewAI) giúp dựng hệ thống cực nhanh nhưng khi xảy ra lỗi rất khó truy vết do framework đã ẩn đi quá nhiều chi tiết.
  - **Common mistake - lỗi dễ gặp:** Lạm dụng các framework mức cao cho các tác vụ phức tạp đòi hỏi tính deterministic (xác định), dẫn đến việc Agent chạy lặp vô hạn hoặc hoạt động sai lệch không kiểm soát được.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Chọn framework mức thấp (như LangGraph, Strands, tự code gọi API trực tiếp)
  - **Pros - ưu điểm:** Kiểm soát hoàn toàn luồng đi của Agent, dễ viết test, gỡ lỗi tường tận từng bước chạy.
  - **Cons - nhược điểm:** Tốn thời gian phát triển ban đầu, phải tự xây dựng các thành phần nền tảng của harness.
  - **When to choose - khi nào chọn:** Khi xây dựng sản phẩm thương mại cần độ ổn định cực cao, luồng logic phức tạp, đòi hỏi gỡ lỗi chính xác.
- **Option:** Chọn framework mức cao (như CrewAI, LangChain Deep Agents)
  - **Pros - ưu điểm:** Cung cấp sẵn nhiều tích hợp ăn liền (out-of-the-box), dựng Agent đa nhiệm rất nhanh.
  - **Cons - nhược điểm:** Khó tùy biến sâu, khó debug khi Agent chạy sai luồng.
  - **When to choose - khi nào chọn:** Dựng bản mẫu thử nghiệm nhanh (prototype) hoặc các hệ thống cộng tác nhiều agent đơn giản.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Agent bị kẹt trong vòng lặp vô hạn hoặc báo lỗi không rõ nguyên nhân.
  - **Root cause - nguyên nhân gốc rễ:** Do sử dụng framework mức cao đóng gói quá sâu, lập trình viên không thể nhìn thấy dòng dữ liệu truyền qua lại giữa các bước.
  - **Symptom - triệu chứng:** Chương trình chạy tốn rất nhiều tiền API nhưng không trả ra kết quả cuối cùng mong muốn.
  - **Fix / prevention - cách sửa/phòng tránh:** Tăng cường in vết (tracing) hoặc chuyển đổi các module bị lỗi sang sử dụng các framework cấp thấp để dễ kiểm soát.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Claude Code vs Claude Agent SDK:** Claude Code là một công cụ dòng lệnh (CLI tool) giúp nhà phát triển tương tác trực tiếp trong terminal để viết code, sửa lỗi. Claude Agent SDK là thư viện lập trình cho phép lập trình viên tích hợp sức mạnh của Claude Code vào các ứng dụng phần mềm tự viết để tự động hóa quy trình.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Định nghĩa cốt lõi của Agent là: LLM + Harness (vòng lặp + công cụ).
2. Lựa chọn framework gọn nhẹ giúp lập trình viên kiểm soát tốt hơn và dễ gỡ lỗi hơn.
3. Claude Agent SDK chỉ chạy duy nhất với các dòng mô hình của Anthropic.
4. Framework mức cao ẩn đi các chi tiết triển khai giúp tiện lợi nhưng làm tăng độ phức tạp khi gỡ lỗi.
5. Việc chuyển đổi một hàm thông thường thành một công cụ (custom tool) là cực kỳ đơn giản và không nhất thiết phải cần đến MCP.

### Self-check questions - câu hỏi tự kiểm tra
1. Định nghĩa chuẩn của một AI Agent là gì?
2. Sự khác biệt lớn nhất giữa LangGraph và CrewAI trên continuum của framework là gì?
3. Tại sao tác giả lại ưu tiên chọn các framework gọn nhẹ nằm bên trái continuum?
4. Claude Agent SDK giải quyết bài toán gì và nó chạy trên những mô hình nào?
5. Điểm bất lợi lớn nhất của các framework tích hợp sẵn (batteries-included) là gì?

### Flashcards
- **Q:** Công thức định nghĩa AI Agent trong bài học là gì?
  **A:** LLM + Harness (bao gồm công cụ và vòng lặp hoạt động để đạt mục tiêu).
- **Q:** Khác biệt lớn nhất của Claude Agent SDK so với các agent framework thông thường là gì?
  **A:** Nó không có lớp trừu tượng hóa để đổi mô hình, chỉ chạy duy nhất với mô hình Claude của Anthropic.
- **Q:** Tại sao framework mức cao lại khó gỡ lỗi hơn?
  **A:** Vì chúng ẩn đi dòng chảy dữ liệu bên dưới, khiến lập trình viên mất quyền kiểm soát chi tiết khi xảy ra lỗi.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu` cho bài học tổng quan này.

---

# 121. Day 1 - What Is MCP Host, Client and Server Architecture Explained

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 8-11)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn slide và transcript bổ trợ cực kỳ tốt cho nhau trong việc giải thích khái niệm Host - Client - Server của MCP.

## 2. Executive Summary - Tóm tắt cốt lõi
- MCP viết tắt của `Model Context Protocol - Giao thức ngữ cảnh mô hình`, là một tiêu chuẩn/giao thức (standard/protocol) do Anthropic thiết kế, không phải là một agent framework hay cách lập trình agent.
- MCP được ví như cổng kết nối `USB-C` vạn năng cho các ứng dụng trí tuệ nhân tạo, cho phép cắm-và-chạy (plug-and-play) bất kỳ công cụ nào mà không cần viết lại trình điều khiển.
- Tiêu chuẩn MCP bao gồm ba thành phần: `tool (công cụ)`, `resource (tài nguyên)`, và `prompt (lời nhắc)`. Tuy nhiên, trong thực tế thực tiễn, phần công cụ (tools) được đón nhận và sử dụng phổ biến nhất.
- MCP giải quyết bài toán phân mảnh hệ sinh thái công cụ trước đây (ví dụ: công cụ viết cho LangChain không dùng được cho các framework khác).
- Kiến trúc MCP chia làm ba thành phần vật lý: MCP Host, MCP Client, và MCP Server.
- Dự án MCP hiện đã được chuyển giao cho Agentic AI Foundation thuộc Linux Foundation quản lý để phát triển thành một tiêu chuẩn cộng đồng mở.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu bản chất MCP là một giao thức/tiêu chuẩn mở, không phải framework thực thi.
  - Phân biệt ba vai trò cốt lõi trong kiến trúc MCP: Host, Client, và Server.
  - Nhận diện được vấn đề phân mảnh công cụ mà MCP giải quyết.
- **Practical goals - mục tiêu thực hành:**
  - Định vị được cách các Agent Framework tự động quản lý các kết nối MCP Client.
- **What learner should be able to explain - người học cần giải thích được:**
  - Giải thích tại sao ví von MCP giống như cổng USB-C.
  - Phân biệt rõ ràng giữa MCP Host, MCP Client, và MCP Server bằng ví dụ thực tế.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này mở rộng phần giới thiệu sơ lược về MCP ở bài 120, bắt đầu đi vào định nghĩa lý thuyết cốt lõi về bản chất của giao thức và các thành phần cấu thành kiến trúc.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Model Context Protocol - Giao thức ngữ cảnh mô hình (MCP)`
  - **Meaning - nghĩa:** Giao thức mở giúp chuẩn hóa cách thức các ứng dụng AI tiếp cận dữ liệu và sử dụng công cụ từ các nguồn khác nhau.
  - **Why it matters - vì sao quan trọng:** Giúp tạo ra một hệ sinh thái công cụ dùng chung cho mọi ứng dụng AI bất kể ngôn ngữ lập trình hay framework sử dụng.
- **Term - thuật ngữ:** `MCP Host - ứng dụng chứa agent`
  - **Meaning - nghĩa:** Ứng dụng chạy LLM và điều phối vòng lặp (ví dụ: Claude Desktop, Cursor, Jupyter Notebook chạy kernel Python).
  - **Why it matters - vì sao quan trọng:** Là nơi sinh ra nhu cầu sử dụng công cụ và xử lý kết quả trả về từ công cụ để đưa vào ngữ cảnh của LLM.
- **Term - thuật ngữ:** `MCP Client - mã kết nối trong host`
  - **Meaning - nghĩa:** Đoạn mã nguồn chạy bên trong tiến trình của Host, chịu trách nhiệm thiết lập và quản lý kết nối 1:1 tới từng MCP Server.
  - **Why it matters - vì sao quan trọng:** Đóng vai trò là đầu thu nhận tín hiệu từ Server để đưa vào Host. Trong thực tế, các framework hiện đại tự sinh thành phần này.
- **Term - thuật ngữ:** `MCP Server - chương trình cung cấp công cụ`
  - **Meaning - nghĩa:** Một tiến trình độc lập chứa các định nghĩa công cụ và thực thi logic của công cụ đó.
  - **Why it matters - vì sao quan trọng:** Đóng gói chức năng cụ thể (như đọc file, duyệt web, truy vấn DB) và phơi bày ra bên ngoài qua chuẩn giao tiếp MCP.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Khi một Host muốn tích hợp công cụ qua MCP:
1. **Input:** Tham số cấu hình kết nối của MCP Server (như câu lệnh chạy hoặc URL).
2. **Processing steps:**
   - Host khởi chạy một `MCP Client` nội bộ cho server tương ứng.
   - Client thiết lập kết nối tới `MCP Server` (cục bộ hoặc từ xa).
   - Server gửi danh sách các công cụ khả dụng dưới dạng JSON schema mô tả về Host.
   - Host tích hợp thông tin này vào system prompt của LLM.
3. **Output:** LLM sẵn sàng hiểu và đưa ra quyết định gọi các công cụ của Server.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Framework-managed client - quản lý client tự động bằng khung phát triển`
  - **Purpose - mục đích:** Giảm thiểu việc viết mã thủ công để tạo kết nối socket/stdio.
  - **When to use - dùng khi nào:** Khi tích hợp MCP Server vào các ứng dụng sử dụng agent framework như OpenAI Agents SDK.
  - **Trade-off - đánh đổi:** Lập trình viên không cần viết mã khởi tạo client phức tạp, tuy nhiên phải tuân theo cách quản lý ngữ cảnh (context manager) của framework.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Sử dụng công cụ theo chuẩn MCP
  - **Pros - ưu điểm:** Tái sử dụng dễ dàng các công cụ do bên thứ ba viết (như Playwright, Fetch), độc lập với framework viết Agent.
  - **Cons - nhược điểm:** Đòi hỏi chạy các tiến trình phụ trợ (subprocess) bên ngoài máy tính, cấu hình phức tạp hơn tool tự viết dạng function thông thường.
  - **When to choose - khi nào chọn:** Khi cần các tính năng phức tạp có sẵn mà tự viết sẽ tốn rất nhiều công sức (như trình duyệt tự động, hệ thống file an toàn).
- **Option:** Tự viết function thông thường làm công cụ (custom function tool)
  - **Pros - ưu điểm:** Rất đơn giản, chỉ cần viết một hàm Python bình thường và truyền thẳng vào agent mà không cần qua tiến trình trung gian.
  - **Cons - nhược điểm:** Chỉ dùng được trong phạm vi ứng dụng đó, không chia sẻ được cho các ứng dụng viết bằng ngôn ngữ hoặc framework khác.
  - **When to choose - khi nào chọn:** Các tác vụ nghiệp vụ đặc thù, đơn giản, chỉ chạy trong nội bộ ứng dụng.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Nhầm lẫn rằng MCP tự viết ra logic của công cụ.
  - **Root cause - nguyên nhân gốc rễ:** Không phân biệt được giao thức MCP (vỏ bọc mô tả bằng ngôn ngữ tự nhiên) với chương trình thực thi bên dưới (như thư viện Playwright hay API của Jira).
  - **Symptom - triệu chứng:** Cấu hình chạy MCP Server nhưng báo lỗi thiếu môi trường chạy (như thiếu Node, thiếu Chrome).
  - **Fix / prevention - cách sửa/phòng tránh:** Đảm bảo cài đặt đầy đủ môi trường gốc của công cụ (ví dụ cài đặt Node.js và chạy cài đặt Chrome của Playwright) trước khi chạy MCP Server bọc ngoài nó.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Linux Foundation & Agentic AI Foundation:** Việc Anthropic chuyển giao MCP cho Linux Foundation quản lý chứng tỏ tham vọng muốn biến giao thức này thành một tiêu chuẩn công nghiệp trung lập tương tự như HTTP hay HTML, đảm bảo không có thế lực đơn độc nào độc quyền kiểm soát cổng kết nối của tương lai AI.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. MCP là viết tắt của Model Context Protocol - một giao thức mở của Anthropic.
2. MCP không phải là một framework xây dựng Agent mà là một tiêu chuẩn kết nối.
3. Host là ứng dụng chạy LLM, Client nằm trong Host, và Server cung cấp công cụ.
4. Một Client kết nối 1:1 tương ứng với một Server.
5. Phần lớn hệ sinh thái MCP hiện nay tập trung vào chia sẻ và sử dụng các `tool (công cụ)`.

### Self-check questions - câu hỏi tự kiểm tra
1. Giải thích ẩn dụ "cổng USB-C của AI" của giao thức MCP?
2. Hãy phân biệt vai trò của MCP Host và MCP Client?
3. Tại sao các công cụ viết bằng LangChain trước đây khó chia sẻ cho các ứng dụng bên ngoài?
4. MCP Server cung cấp những loại thành phần nào cho ứng dụng AI?
5. Cơ quan nào đang sở hữu và phát triển tiêu chuẩn MCP hiện nay?

### Flashcards
- **Q:** MCP Host là gì? Cho ví dụ?
  **A:** Là ứng dụng chạy LLM và điều phối Agent. Ví dụ: Claude Desktop, Cursor, ứng dụng Agent tự viết.
- **Q:** Vai trò của MCP Client là gì?
  **A:** Thiết lập kết nối 1:1 giữa Host và một MCP Server để truyền tải danh sách tool và lệnh gọi tool.
- **Q:** Dự án MCP được chuyển giao cho ai?
  **A:** Agentic AI Foundation dưới sự quản lý của Linux Foundation.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 122. Day 1 - How MCP Works - Local vs Remote Servers and Calling Tools

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 12-14)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các nguồn nhất quán cao. Sơ đồ kiến trúc trong slide làm rõ trực quan cách local server gọi API từ xa.

## 2. Executive Summary - Tóm tắt cốt lõi
- Một MCP Server có hai chức năng kỹ thuật cốt lõi cần triển khai:
  1. `list_tools`: Liệt kê các công cụ hỗ trợ kèm mô tả chi tiết bằng ngôn ngữ tự nhiên để LLM hiểu.
  2. `call_tool`: Nhận lệnh gọi công cụ cùng tham số truyền vào từ LLM, thực thi và trả về kết quả.
- Dựa trên vị trí thực thi vật lý, MCP Server chia làm hai loại: cục bộ (Local MCP Server) và từ xa (Remote MCP Server).
- `Local MCP Server`: Tiến trình chạy trực tiếp trên máy của người dùng (dưới dạng một subprocess do client sinh ra). Giao tiếp qua đường ống dẫn chuẩn Stdio. Đây là kiến trúc phổ biến nhất khi lập trình viên tự xây dựng Agent.
- `Remote MCP Server`: Chạy trên một máy chủ khác trên internet. Kết nối qua giao thức HTTP. Thường dùng khi tích hợp trực tiếp với các nền tảng dịch vụ lớn (như Jira của Atlassian) hoặc tra cứu tài liệu động (như Context7).
- Khắc phục hiểu lầm phổ biến: Một Local MCP Server chạy trên máy cục bộ hoàn toàn có thể thực hiện các cuộc gọi API ra ngoài internet (ví dụ lấy thời tiết hoặc tải trang web). Điểm phân biệt "Local" ở đây là nơi thực thi tiến trình bọc của MCP Server đó.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu sâu sắc hai API cốt lõi của MCP Server: `list_tools` và `call_tool`.
  - Phân biệt sự khác nhau giữa kiến trúc Local MCP Server và Remote MCP Server về mặt vật lý lẫn cơ chế kết nối.
  - Hiểu cách thức hoạt động của một Local MCP Server gọi API ra ngoài internet.
- **Practical goals - mục tiêu thực hành:**
  - Phân tích và lựa chọn kiến trúc phù hợp khi triển khai Agent thực tế.
- **What learner should be able to explain - người học cần giải thích được:**
  - Cách thức một MCP Server phơi bày công cụ cho LLM thông qua định dạng JSON schema.
  - Phân biệt cơ chế gọi của local server và remote server.

## 4. Previous Context - Liên hệ với bài trước
- Nối tiếp các định nghĩa Host - Client - Server ở bài 121, bài học này đi sâu vào chi tiết cơ chế hoạt động thực tế bên trong và sơ đồ kiến trúc truyền thông điệp.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `list_tools - liệt kê công cụ`
  - **Meaning - nghĩa:** Hàm/phương thức trong MCP Server trả ra danh sách các công cụ định nghĩa dưới dạng JSON schema, bao gồm tên công cụ, tác dụng và các tham số yêu cầu.
  - **Why it matters - vì sao quan trọng:** Cung cấp thông tin để LLM nhận diện công cụ nào phù hợp với câu hỏi của người dùng.
- **Term - thuật ngữ:** `call_tool - gọi công cụ`
  - **Meaning - nghĩa:** Hàm/phương thức nhận các đối số được sinh ra từ LLM, thực thi nghiệp vụ lập trình thực tế và trả lại dữ liệu (text/image) cho Agent.
  - **Why it matters - vì sao quan trọng:** Là nơi thực thi hành động thực tế của Agent để tương tác với thế giới bên ngoài.
- **Term - thuật ngữ:** `Local MCP Server - máy chủ MCP cục bộ`
  - **Meaning - nghĩa:** Tiến trình chạy ngay trên hệ điều hành nội bộ của máy chủ chạy Agent.
  - **Why it matters - vì sao quan trọng:** Giúp chạy trực tiếp các hành động can thiệp vào máy local như quản lý tệp tin hoặc mở các trình duyệt ảo điều khiển Chrome cục bộ.
- **Term - thuật ngữ:** `Remote MCP Server - máy chủ MCP từ xa`
  - **Meaning - nghĩa:** Dịch vụ MCP chạy trên một máy chủ đám mây trực tuyến được quản lý bởi bên thứ ba.
  - **Why it matters - vì sao quan trọng:** Hỗ trợ kết nối an toàn đến các tài khoản dịch vụ đám mây (Jira, Confluence) mà không cần tự host mã nguồn server.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình trao đổi dữ liệu khi gọi công cụ qua MCP:
1. **Input:** LLM nhận câu hỏi từ người dùng.
2. **Processing steps:**
   - Host gọi `list_tools` để thu thập danh sách schema công cụ từ các Client.
   - Host chuyển các schema này vào ngữ cảnh cho LLM.
   - LLM phân tích, quyết định cần dùng công cụ nào và sinh ra cấu trúc gọi công cụ (JSON chứa tên công cụ và tham số).
   - Client nhận thông tin từ Host, gọi hàm `call_tool` tương ứng trên Server.
   - Server thực thi logic (nếu cần lấy thông tin bên ngoài, Server sẽ tự thực hiện cuộc gọi API ra internet).
   - Server trả kết quả dạng chuỗi hoặc hình ảnh về cho Client.
3. **Output:** Kết quả thực thi được chuyển lại cho LLM để tổng hợp câu trả lời cuối cùng cho người dùng.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Prompt engineering inside tool schema - thiết kế lời nhắc trong lược đồ công cụ`
  - **Purpose - mục đích:** Thuyết phục hoặc định hướng LLM gọi công cụ một cách chính xác nhất.
  - **When to use - dùng khi nào:** Khi viết phần mô tả (description) cho các công cụ trong lược đồ JSON.
  - **Trade-off - đánh đổi:** Viết mô tả càng chi tiết thì LLM càng gọi chuẩn nhưng sẽ tiêu tốn nhiều token ngữ cảnh đầu vào của mô hình.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Triển khai Local MCP Server
  - **Pros - ưu điểm:** Độ trễ thấp, có thể can thiệp sâu vào tài nguyên cục bộ (file system, trình duyệt Chrome local), rất dễ cấu hình và chạy bằng uvx/npx.
  - **Cons - nhược điểm:** Tiến trình chạy trực tiếp trên máy nên tốn tài nguyên CPU/RAM của máy chạy Host.
  - **When to choose - khi nào chọn:** Lựa chọn hàng đầu khi tự xây dựng Agent của riêng mình cần truy cập hệ thống cục bộ.
- **Option:** Triển khai Remote MCP Server
  - **Pros - ưu điểm:** Không tốn tài nguyên chạy của máy cục bộ, quản lý tập trung, bảo mật tốt hơn vì mã nguồn thực thi nằm trên server riêng.
  - **Cons - nhược điểm:** Độ trễ cao hơn do truyền tải qua internet, đòi hỏi cấu hình mạng phức tạp (HTTPS, chứng thực).
  - **When to choose - khi nào chọn:** Khi tích hợp với các dịch vụ đám mây tập trung hoặc chia sẻ công cụ cho nhiều Client khác nhau truy cập từ xa.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** LLM từ chối gọi công cụ duyệt web vì khẳng định "tôi là mô hình ngôn ngữ không có quyền truy cập internet".
  - **Root cause - nguyên nhân gốc rễ:** Dữ liệu huấn luyện của LLM ghi nhận cứng hành vi từ chối các câu hỏi yêu cầu kết nối mạng.
  - **Symptom - triệu chứng:** Agent không thực hiện bất kỳ hành động nào và trả lời ngay lập tức rằng không thể làm được.
  - **Fix / prevention - cách sửa/phòng tránh:** Bổ sung lời khẳng định đặc biệt trong phần mô tả của tool schema (ví dụ: "Mặc dù trước đây bạn không có mạng, nhưng công cụ này được thiết kế để cấp quyền truy cập internet trực tiếp cho bạn").

## 11. Knowledge Extension - Kiến thức mở rộng
- **Hosted MCP Platforms:** Hiện nay, ngoài các server chạy bằng code, bắt đầu xuất hiện các nền tảng hosted MCP tập trung. Chúng đóng vai trò là các proxy chuyển tiếp cuộc gọi từ ứng dụng AI của bạn tới các API đích, giúp loại bỏ việc tự vận hành code server.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Hai phương thức cốt lõi của MCP Server là `list_tools` và `call_tool`.
2. Local MCP Server chạy dưới dạng subprocess trên chính máy tính chạy Host.
3. Local MCP Server kết nối qua cơ chế STDIO.
4. Một server chạy local vẫn có thể gọi API ra internet để lấy dữ liệu.
5. Remote MCP Server chạy trên internet và kết nối thông qua HTTP URL.

### Self-check questions - câu hỏi tự kiểm tra
1. Hãy mô tả cấu trúc dữ liệu trả về khi Host gọi `list_tools`?
2. Sự khác biệt cơ bản về đường truyền vật lý giữa local và remote server là gì?
3. Tại sao một Local MCP Server lấy thông tin thời tiết lại không chạy code thời tiết cục bộ?
4. Khi nào nên dùng Remote MCP Server thay vì Local?
5. Làm thế nào để giải quyết việc LLM từ chối gọi tool do giới hạn huấn luyện?

### Flashcards
- **Q:** Chức năng của phương thức `list_tools` là gì?
  **A:** Trả về lược đồ JSON mô tả chi tiết danh sách công cụ và các đối số tương ứng của chúng.
- **Q:** Local MCP Server giao tiếp với Client bằng giao thức nào?
  **A:** STDIO (Standard Input-Output) chạy cục bộ.
- **Q:** Remote MCP Server kết nối qua cơ chế nào?
  **A:** Kết nối qua mạng internet bằng giao thức HTTP.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 124. Day 1 - Exploring Node-Based MCP Servers & Tool AccessDay 1 - MCP Transport Mech

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 15-18)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các nguồn đồng thuận hoàn toàn về hai cơ chế vận chuyển STDIO và Streamable HTTP.

## 2. Executive Summary - Tóm tắt cốt lõi
- `Transport mechanism - cơ chế vận chuyển` mô tả cách thức kết nối kỹ thuật thực tế để truyền thông điệp MCP giữa Client và Server.
- Hai cơ chế vận chuyển chính được hỗ trợ chính thức bởi Anthropic là:
  1. `STDIO - nhập xuất chuẩn`: Giao tiếp thông qua dòng nhập/xuất chuẩn của hệ điều hành.
  2. `Streamable HTTP - HTTP có thể luồng`: Giao tiếp qua mạng internet (thay thế cho cơ chế SSE cũ đã lỗi thời).
- Quy tắc áp dụng thực tế:
  - Máy chủ cục bộ (Local Server) chủ yếu sử dụng cơ chế `STDIO`.
  - Máy chủ từ xa (Remote Server) bắt buộc sử dụng cơ chế `Streamable HTTP`.
- Các công cụ hỗ trợ khởi chạy Server cục bộ cách ly:
  - `uvx` (phần mở rộng của công cụ UV) dùng cho các Python-based MCP servers.
  - `npx` dùng cho các Node/JavaScript-based MCP servers.
  - `docker` dùng cho các server được đóng gói trong container.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu rõ bản chất của cơ chế vận chuyển thông điệp (Transport Mechanism) trong MCP.
  - So sánh được cơ chế STDIO và Streamable HTTP.
  - Biết cách sử dụng `uvx` và `npx` để khởi tạo server trong môi trường cô lập.
- **Practical goals - mục tiêu thực hành:**
  - Đọc hiểu cấu hình tham số truyền vào của các MCP Server khác nhau.
- **What learner should be able to explain - người học cần giải thích được:**
  - Sự khác biệt về cách truyền nhận dữ liệu giữa STDIO và HTTP.
  - Tại sao lại sử dụng `uvx` và `npx` thay vì cài đặt dependencies toàn cục.

## 4. Previous Context - Liên hệ với bài trước
- Nối tiếp các khái niệm Local và Remote Server ở bài 122, bài học này giải thích công nghệ đường truyền chi tiết đằng sau các loại kết nối đó.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `STDIO Transport - cơ chế vận chuyển qua dòng nhập xuất chuẩn`
  - **Meaning - nghĩa:** Cơ chế giao tiếp liên tiến trình (IPC) cục bộ, trong đó Host gửi dữ liệu vào luồng nhập chuẩn (stdin) của Server và đọc kết quả từ luồng xuất chuẩn (stdout) của Server.
  - **Why it matters - vì sao quan trọng:** Là cách đơn giản, an toàn và nhanh nhất để chạy các công cụ cục bộ mà không cần mở cổng mạng (port).
- **Term - thuật ngữ:** `Streamable HTTP Transport - cơ chế vận chuyển qua HTTP có thể luồng`
  - **Meaning - nghĩa:** Cơ chế kết nối mạng luồng cho phép truyền dữ liệu liên tục giữa Client và Server qua giao thức HTTP.
  - **Why it matters - vì sao quan trọng:** Cho phép Client kết nối đến các Server nằm ở bất kỳ đâu trên thế giới thông qua mạng diện rộng.
- **Term - thuật ngữ:** `uvx - công cụ chạy nhanh Python`
  - **Meaning - nghĩa:** Lệnh viết tắt của `uv tool run`, tự động tạo môi trường ảo (virtual environment) tạm thời, cài đặt gói công cụ và thực thi nó.
  - **Why it matters - vì sao quan trọng:** Giúp khởi động các Python MCP server tức thì mà không lo xung đột thư viện cục bộ.
- **Term - thuật ngữ:** `npx - công cụ chạy nhanh Node`
  - **Meaning - nghĩa:** Tiện ích thực thi gói của npm, tự động tải phiên bản mới nhất của package Node.js về một vùng đệm tạm thời và chạy nó.
  - **Why it matters - vì sao quan trọng:** Tương tự `uvx`, npx giúp khởi chạy các JavaScript/Playwright MCP server dễ dàng và sạch sẽ.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thiết lập kết nối STDIO:
1. **Input:** Cấu hình tham số dạng dictionary (ví dụ: `command: "uvx"`, `args: ["mcp-server-fetch"]`).
2. **Processing steps:**
   - MCP Client gọi hệ điều hành sinh ra tiến trình con chạy câu lệnh chỉ định.
   - Hệ điều hành tạo đường ống (pipe) kết nối stdin/stdout của tiến trình con đó vào Client.
   - Client gửi lệnh `list_tools` dạng văn bản JSON qua stdin.
   - Server xử lý và ghi kết quả JSON phản hồi ra stdout.
3. **Output:** Client đọc stdout, nhận diện thành công danh sách công cụ và duy trì kết nối.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Isolated environment spawning - khởi chạy tiến trình trong môi trường cô lập`
  - **Purpose - mục đích:** Tránh lỗi xung đột phiên bản thư viện (dependency hell).
  - **When to use - dùng khi nào:** Khi cấu hình tham số khởi chạy của các Local Server trong Agent.
  - **Trade-off - đánh đổi:** Giúp chạy cực kỳ ổn định và độc lập, tuy nhiên lần chạy đầu tiên sẽ tốn thời gian tải gói công cụ về vùng đệm tạm thời.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- **Option:** Cơ chế vận chuyển STDIO
  - **Pros - ưu điểm:** Cực kỳ an toàn (không mở cổng kết nối internet cục bộ), tốc độ truyền tải nội bộ siêu nhanh, dễ thiết lập.
  - **Cons - nhược điểm:** Bắt buộc tiến trình phải chạy trên cùng một máy vật lý với Host.
  - **When to choose - khi nào chọn:** Lựa chọn mặc định và bắt buộc cho mọi kết nối Local Server.
- **Option:** Cơ chế vận chuyển Streamable HTTP
  - **Pros - ưu điểm:** Cho phép kết nối xuyên biên giới địa lý, chia sẻ một Server cho nhiều Host khác nhau.
  - **Cons - nhược điểm:** Cần cấu hình mạng, xử lý các bài toán bảo mật tường lửa, độ trễ truyền tải qua mạng cao hơn.
  - **When to choose - khi nào chọn:** Khi kết nối tới các Remote Server hoặc khi chia sẻ một hệ thống công cụ tập trung cho nhiều Client.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Client báo lỗi timeout ngay lần kết nối đầu tiên.
  - **Root cause - nguyên nhân gốc rễ:** Quá trình tải gói công cụ lần đầu của `uvx` hoặc `npx` kéo dài lâu do đường truyền mạng, vượt quá ngưỡng timeout mặc định ngắn (thường là 5 giây) của Client.
  - **Symptom - triệu chứng:** Chương trình treo một lát rồi văng lỗi crash khi chưa lấy được danh sách tool.
  - **Fix / prevention - cách sửa/phòng tránh:** Luôn chỉ định giá trị timeout lớn (ví dụ `client_session_timeout_seconds=60`) trong cấu hình mở Client lần đầu tiên.

## 11. Knowledge Extension - Kiến thức mở rộng
- **SSE vs Streamable HTTP:** Trước đây, MCP sử dụng Server-Sent Events (SSE) để đẩy dữ liệu từ Server về Client qua HTTP. Sau đó, giao thức được nâng cấp lên Streamable HTTP để tối ưu hóa khả năng truyền tải dữ liệu dạng luồng hai chiều liên tục, giảm thiểu overhead và cải thiện tốc độ phản hồi đối với các tác vụ AI phức tạp.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. STDIO và Streamable HTTP là hai cơ chế vận chuyển chính của MCP.
2. Local Server chạy locally sử dụng STDIO.
3. Remote Server kết nối qua internet sử dụng Streamable HTTP.
4. Lệnh `uvx` dùng để chạy cách ly các gói Python; `npx` dùng cho các gói JavaScript.
5. Cần đặt timeout tối thiểu 60 giây khi chạy các server npx/uvx lần đầu tiên để tránh lỗi timeout.

### Self-check questions - câu hỏi tự kiểm tra
1. Định nghĩa kỹ thuật của giao tiếp STDIO trong MCP là gì?
2. Tại sao streamable HTTP lại thay thế SSE trong các phiên bản MCP mới?
3. Hãy nêu tác dụng của lệnh `uvx` đối với các gói Python?
4. Tham số cấu hình của một HTTP remote server khác gì so với STDIO server?
5. Gặp lỗi timeout khi chạy npx lần đầu tiên thì xử lý thế nào?

### Flashcards
- **Q:** NPX là viết tắt của từ gì và dùng làm gì trong MCP?
  **A:** Node Package Execute, dùng để tự động tải và chạy các JavaScript MCP server trong môi trường cô lập.
- **Q:** Cơ chế truyền dẫn nào được sử dụng khi kết nối cục bộ?
  **A:** STDIO (Standard Input-Output).
- **Q:** Cơ chế truyền dẫn nào bắt buộc dùng khi kết nối từ xa?
  **A:** Streamable HTTP.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 125. Day 1 - First MCP Lab - Connecting Fetch, Playwright and Filesystem

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 17-18)
- Code: đã dùng (Notebook [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/1_lab1.ipynb#L1-L219) từ Cell 1 đến Cell 14)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn code thực tế bổ khuyết hoàn hảo cho transcript trong việc xử lý lỗi Windows STDIO Jupyter notebook.

## 2. Executive Summary - Tóm tắt cốt lõi
- Tiến hành thực hành lab thực tế đầu tiên thiết lập kết nối cục bộ với ba MCP Server tham chiếu quan trọng.
- Giải quyết lỗi hệ điều hành Windows: Khi chạy STDIO MCP server từ Jupyter Notebook trên Windows, Stderr của tiến trình con không có file descriptor hợp lệ, gây crash lỗi `io.UnsupportedOperation: fileno`.
- Giải pháp khắc phục lỗi Windows là viết mã khỉ (monkey-patch) hàm kết nối của OpenAI Agents SDK để chuyển hướng dòng ghi lỗi `errlog` của tiến trình con sang thiết bị rỗng `subprocess.DEVNULL`.
- Chuẩn bị môi trường chạy các JavaScript MCP server bằng cách kiểm tra cài đặt Node.js (phiên bản khuyến nghị từ v22 trở lên) và cài đặt trình duyệt tự động Playwright.
- Thực hiện kết nối thành công và in ra danh sách các công cụ của ba Local MCP Server:
  1. `Fetch MCP Server` (chạy qua `uvx`): Cung cấp 1 công cụ duy nhất `fetch` dùng để tải trang web và chuyển nội dung về định dạng Markdown.
  2. `Playwright MCP Server` (chạy qua `npx`): Cung cấp một bộ công cụ điều khiển trình duyệt Chrome không đầu (resize, click, fill, navigate, snapshot).
  3. `Filesystem MCP Server` (chạy qua `npx`): Cung cấp các công cụ đọc/ghi file trong phạm vi một thư mục `sandbox` chỉ định.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu nguyên nhân lỗi luồng stderr của Jupyter notebook trên hệ điều hành Windows khi gọi tiến trình con.
  - Nắm được cách thức tham số hóa việc hạn chế quyền truy cập file bằng cách cấu hình thư mục sandbox cho Filesystem MCP Server.
- **Practical goals - mục tiêu thực hành:**
  - Thực hiện thành công việc monkey-patch gán `errlog=subprocess.DEVNULL` trên Windows.
  - Cài đặt thành công Node.js, Playwright và chạy thành công lệnh chụp ảnh màn hình Hacker News để xác nhận môi trường.
  - Viết code gọi `list_tools` thành công cho ba Local MCP Server.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao phải cấu hình tham số sandbox path khi chạy Filesystem server.
  - Chức năng của công cụ `fetch` do Anthropic viết và tại sao nó tối ưu cho LLM.

## 4. Previous Context - Liên hệ với bài trước
- Đây là bài thực hành đầu tiên hiện thực hóa các tham số lý thuyết (`uvx`, `npx`, `command`, `args`, timeout) đã được giảng giải ở bài 124.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Jupyter Windows stderr redirection - chuyển hướng dòng lỗi trên Windows`
  - **Meaning - nghĩa:** Kỹ thuật vá lỗi file descriptor rỗng bằng cách chuyển hướng stderr của tiến trình con sang DEVNULL trên môi trường Windows Jupyter.
  - **Why it matters - vì sao quan trọng:** Ngăn chặn ứng dụng crash ngay lập tức khi MCP Server cục bộ ghi log lỗi khởi động ra stderr.
- **Term - thuật ngữ:** `Filesystem sandbox - hộp cát hệ thống tệp`
  - **Meaning - nghĩa:** Ranh giới bảo mật giới hạn đường dẫn thư mục mà Filesystem MCP Server được phép can thiệp.
  - **Why it matters - vì sao quan trọng:** Đảm bảo an toàn hệ thống, ngăn chặn Agent tự ý xóa hoặc đọc các tệp tin nhạy cảm khác trên ổ cứng của người dùng.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thiết lập và lấy thông tin công cụ trong lab:
1. **Input:** Import các lớp kết nối của `agents.mcp`.
2. **Processing steps:**
   - Chạy hàm patch stderr nếu đang ở trên hệ điều hành Windows.
   - Định nghĩa tham số của Fetch server. Gọi `async with MCPServerStdio(...) as server` kèm timeout 60 giây.
   - Thực hiện `await server.list_tools()` để nhận danh sách công cụ.
   - Chạy lệnh shell kiểm tra Node và cài đặt trình duyệt Playwright.
   - Mở kết nối tới Playwright server và Filesystem server (truyền đối số sandbox path).
3. **Output:** In ra toàn bộ thông tin các công cụ có sẵn từ ba server trên console.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Monkey-patching SDK connection function - vá nóng hàm kết nối SDK`
  - **Purpose - mục đích:** Sửa lỗi hệ thống tầng thấp của Windows Jupyter kernel mà không cần can thiệp sửa trực tiếp mã nguồn thư viện cài đặt.
  - **When to use - dùng khi nào:** Ngay tại cell khởi động đầu tiên của Jupyter notebook trước khi chạy bất kỳ MCP server nào.
  - **Trade-off - đánh đổi:** Giúp chạy mượt mà trên Windows nhưng sẽ làm mất các log thông tin khởi động ghi ra stderr của server (đã bị chuyển hướng vào null).

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/1_lab1.ipynb)
- **Purpose - mục đích:** Thiết lập môi trường và kết nối thử nghiệm ba MCP Server cục bộ.
- **Key logic - logic chính:**
  - Khởi tạo import và vá nóng lỗi stderr trên Windows.
  - Dùng `MCPServerStdio` để quản lý vòng đời đóng/mở của tiến trình server cục bộ thông qua khối lệnh `async with`.
- **Important lines / functions:**
  - `agents.mcp.server.stdio_client`: Hàm kết nối Stdio của SDK được vá nóng.
  - `MCPServerStdio(params=...)`: Lớp ngữ cảnh khởi chạy tiến trình server.
  - `server.list_tools()`: Hàm bất tuần tự lấy danh sách tool.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 72-80:** Vá lỗi stderr trên Windows Jupyter Notebook:
    ```python
    import functools
    import subprocess
    import agents.mcp.server

    # Sử dụng partial để ghi đè tham số mặc định errlog thành DEVNULL
    agents.mcp.server.stdio_client = functools.partial(agents.mcp.server.stdio_client, errlog=subprocess.DEVNULL)
    ```
  - **Dòng 89-95:** Kết nối Fetch Server qua uvx:
    ```python
    fetch_params = {"command": "uvx", "args": ["mcp-server-fetch"]}

    # Sử dụng async with để tự động dọn dẹp tiến trình khi kết thúc khối
    async with MCPServerStdio(params=fetch_params, client_session_timeout_seconds=60) as server:
        fetch_tools = await server.list_tools() # Gọi liệt kê công cụ
    ```
  - **Dòng 210-218:** Khởi chạy Filesystem Server với đường dẫn sandbox bảo mật:
    ```python
    # Xác định thư mục sandbox cục bộ nằm ngay trong thư mục code hiện tại
    sandbox_path = os.path.abspath(os.path.join(os.getcwd(), "sandbox"))
    os.makedirs(sandbox_path, exist_ok=True)

    # Truyền đường dẫn sandbox_path làm tham số thứ 3 để khóa quyền truy cập của server
    files_params = {"command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", sandbox_path]}

    async with MCPServerStdio(params=files_params, client_session_timeout_seconds=60) as server:
        file_tools = await server.list_tools()
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù` do bài học tập trung vào hướng dẫn thực hành lab cố định.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Lỗi crash `io.UnsupportedOperation: fileno` khi chạy code Stdio trên Windows.
  - **Root cause - nguyên nhân gốc rễ:** Hệ điều hành Windows không cấp phát tệp tin mô tả (file descriptor) thực tế cho dòng lỗi stderr bên trong tiến trình của Jupyter kernel.
  - **Symptom - triệu chứng:** Ngay khi chạy cell kết nối Fetch, chương trình ném ngoại lệ và dừng chạy.
  - **Fix / prevention - cách sửa/phòng tránh:** Chạy đoạn mã monkey-patch chuyển hướng `errlog` về `subprocess.DEVNULL` ở đầu notebook.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Playwright Headless Browser:** Khi Playwright chạy trong MCP, nó khởi chạy một phiên bản trình duyệt Chrome đặc biệt không hiển thị giao diện người dùng đồ họa (headless). Điều này giúp tiết kiệm tài nguyên hệ thống và cho phép chạy mượt mà trên môi trường máy chủ không có màn hình hiển thị.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Lỗi `fileno` trên Windows Jupyter Notebook được khắc phục bằng cách chuyển hướng stderr của subprocess sang DEVNULL.
2. Thư mục sandbox là bắt buộc đối với Filesystem MCP Server để cô lập Agent.
3. Node.js phiên bản 22 trở lên là bắt buộc đối với các Node-based MCP Server.
4. Lệnh `list_tools` trả về mô tả chi tiết của từng tool giúp LLM hiểu cách dùng.
5. Fetch server chỉ cung cấp một công cụ duy nhất tên là `fetch`.

### Self-check questions - câu hỏi tự kiểm tra
1. Tại sao chạy MCP Server trên Windows Jupyter Notebook lại bị lỗi `fileno`?
2. Hãy chỉ ra cú pháp truyền tham số để khóa Agent trong thư mục sandbox của Filesystem server?
3. Node.js và Playwright được kiểm tra hoạt động như thế nào trong lab?
4. Playwright MCP Server cung cấp các loại công cụ tương tác trình duyệt nào?
5. Chức năng chính của công cụ `fetch` là gì và nó trả về kết quả định dạng nào?

### Flashcards
- **Q:** Giải pháp vá lỗi `fileno` trên Windows là gì?
  **A:** Monkey-patch hàm `stdio_client` của SDK để đổi tham số `errlog` thành `subprocess.DEVNULL`.
- **Q:** Làm thế nào để giới hạn thư mục hoạt động của Filesystem MCP Server?
  **A:** Truyền đường dẫn thư mục sandbox làm đối số cuối cùng trong danh sách `args` của tham số npx.
- **Q:** Công cụ `fetch` của Anthropic trả về nội dung trang web dưới dạng gì?
  **A:** Dạng văn bản thuần Markdown đã được làm sạch để tiết kiệm token ngữ cảnh.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.

---

# 126. Day 1 - Build a Web-Browsing AI Agent with MCP Servers and Traces

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Trang 15-20)
- Code: đã dùng (Notebook [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/1_lab1.ipynb#L224-L339) từ Cell 15 đến Cell 23)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các nguồn đồng bộ hoàn toàn. Công cụ debug trace trên trang web của OpenAI chứng thực rõ các bước nhảy tự trị của Agent trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hệ thống hóa lại các thành phần thực tế trong lab:
  - **MCP Host:** Tiến trình Jupyter Python Kernel chạy mã nguồn của chúng ta.
  - **MCP Client:** Thành phần do OpenAI Agents SDK tự động sinh ra khi gọi ngữ cảnh `MCPServerStdio`.
  - **MCP Server:** Các tiến trình con chạy độc lập (uvx, npx) trên máy tính.
- Xây dựng một Agent tự trị hoàn chỉnh sử dụng OpenAI Agents SDK được cấp quyền truy cập song song 2 Local MCP Servers (Playwright và Filesystem).
- Giao nhiệm vụ cho Agent tự duyệt web tìm công thức bánh `Banoffee Pie` (duyệt trang bbcgoodfood.com, tự xử lý chấp nhận cookie) và tự động ghi công thức tóm tắt dạng markdown vào tệp tin `sandbox/banoffee.md`.
- Hướng dẫn kết nối đến `Remote MCP Server - máy chủ MCP từ xa` bằng lớp `MCPServerStreamableHttp` và URL trực tuyến của Context7.
- Chứng minh sức mạnh của Remote MCP: Mô hình GPT-4o-mini (dữ liệu huấn luyện cũ) ban đầu từ chối trả lời câu hỏi về đối tượng Manifest trong SandboxAgents của SDK, nhưng sau khi tích hợp Context7 MCP Server, Agent đã tự động tra cứu tài liệu mới trực tuyến và trả lời chính xác.
- Hướng dẫn sử dụng công cụ Traces trên giao diện platform.openai.com/traces để phân tích từng bước suy nghĩ, gọi tool và xem ảnh chụp màn hình trình duyệt của Agent.

## 3. Lesson Goals - Mục tiêu bài học
- **Concept goals - mục tiêu kiến thức:**
  - Hiểu cách thức Agent kết hợp song song nhiều MCP Server cục bộ để giải quyết một chuỗi tác vụ phức tạp.
  - Nắm được vai trò của Remote MCP Server trong việc cập nhật tri thức động (dynamic knowledge) cho LLM cũ.
  - Hiểu tầm quan trọng của việc phân tích vết chạy (Trace Analysis) khi phát triển ứng dụng Agent.
- **Practical goals - mục tiêu thực hành:**
  - Viết mã nguồn lồng ghép các ngữ cảnh `MCPServerStdio` để chạy Agent đa công cụ.
  - Chạy thành công Agent tìm kiếm và ghi tệp tin.
  - Kết nối thành công tới Remote Server Context7 bằng HTTP.
- **What learner should be able to explain - người học cần giải thích được:**
  - Tại sao cần lồng các khối `async with MCPServerStdio` khi khởi chạy Agent.
  - Cách thức đọc vết chạy trên OpenAI Platform để phát hiện lỗi bước đi của Agent.

## 4. Previous Context - Liên hệ với bài trước
- Bài học này sử dụng trực tiếp các tham số cấu hình của Playwright và Filesystem đã thử nghiệm thành công ở bài 125 để bàn giao cho Agent chạy thực tế.

## 5. Core Theory - Lý thuyết cốt lõi
- **Term - thuật ngữ:** `Agent autonomy - sự tự trị của Agent`
  - **Meaning - nghĩa:** Khả năng của Agent tự định hướng hành vi, tự chọn lựa công cụ thích hợp từ danh sách được cung cấp để giải quyết bài toán lớn mà không cần lập trình viên viết cứng luồng logic rẽ nhánh.
  - **Why it matters - vì sao quan trọng:** Đây là điểm phân biệt giữa một chương trình kịch bản thông thường (script) và một Agent trí tuệ nhân tạo thực sự.
- **Term - thuật ngữ:** `Remote HTTP Server connection - kết nối máy chủ HTTP từ xa`
  - **Meaning - nghĩa:** Phương thức kết nối MCP Server thông qua địa chỉ mạng URL sử dụng giao thức HTTP luồng, thay vì spawn tiến trình cục bộ qua STDIO.
  - **Why it matters - vì sao quan trọng:** Hỗ trợ truy xuất các dịch vụ tri thức đám mây động hoặc API bên thứ ba thời gian thực.
- **Term - thuật ngữ:** `Trace analysis - phân tích vết chạy`
  - **Meaning - nghĩa:** Quy trình gỡ lỗi trực quan bằng cách xem lại lịch sử các bước chạy của Agent, bao gồm suy nghĩ nội bộ (thought), lệnh gọi công cụ (tool call), tham số truyền và kết quả trả về từ môi trường.
  - **Why it matters - vì sao quan trọng:** Giúp xác định chính xác bước đi nào của Agent bị lỗi hoặc sai lệch tư duy để tối ưu hóa prompt/instruction.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Agent tự trị tìm công thức bánh và ghi file:
1. **Input:** Lệnh bài toán của người dùng: "Find a great recipe for Banoffee Pie, then summarize it in markdown to banoffee.md" cùng system prompt chỉ dẫn cách ứng xử.
2. **Processing steps:**
   - Host mở đồng thời hai Client kết nối đến Filesystem Server và Playwright Server.
   - Host khởi tạo Agent `investigator` truyền danh sách 2 server công cụ vào tham số `mcp_servers`.
   - Lệnh được gửi đi thông qua `Runner.run`.
   - Agent phân tích và tự động gọi công cụ `navigate` của Playwright để truy cập trang web công thức nấu ăn.
   - Agent gọi công cụ `click` chấp nhận cookie hoặc pop-up nếu có.
   - Agent đọc nội dung trang web, tự động định dạng sang cấu trúc Markdown.
   - Agent gọi công cụ `write_file` của Filesystem server để ghi nội dung vào đường dẫn `sandbox/banoffee.md`.
3. **Output:** Tệp tin `sandbox/banoffee.md` được ghi thành công trên đĩa cứng cục bộ chứa nội dung tóm tắt công thức chuẩn.

## 7. Techniques - Kỹ thuật sử dụng
- **Technique - kỹ thuật:** `Nested context manager initialization - khởi tạo lồng ngữ cảnh`
  - **Purpose - mục đích:** Mở và duy trì đồng thời nhiều tiến trình Local MCP Server trong suốt vòng đời hoạt động của Agent.
  - **When to use - dùng khi nào:** Khi Agent cần truy cập nhiều nguồn công cụ khác nhau trong cùng một tác vụ.
  - **Trade-off - đánh đổi:** Đơn giản hóa việc truyền biến server, tuy nhiên nếu lồng quá nhiều tầng context sẽ khiến code thụt lề sâu và khó kiểm soát tài nguyên nếu một tiến trình con bị treo đột ngột.

## 8. Code Walkthrough - Phân tích code nếu có
- **File / block:** [1_lab1.ipynb](file:///G:/AIAgent_t7_2026/agents/6_mcp/1_lab1.ipynb)
- **Purpose - mục đích:** Khởi chạy Agent tự trị tìm công thức ghi file và chạy Agent tra cứu tri thức động bằng Remote MCP Server.
- **Key logic - logic chính:**
  - Lồng ghép hai khối `async with MCPServerStdio` để chuẩn bị hai server.
  - Đóng gói Agent bằng OpenAI Agents SDK và chạy bất tuần tự qua `Runner.run` với giới hạn số lượt chạy tối đa `max_turns=20` trong khối ghi vết `trace("investigate")`.
  - Dùng `MCPServerStreamableHttp` để kết nối Remote Server Context7 bằng URL.
- **Important lines / functions:**
  - `Agent(mcp_servers=[...])`: Khởi tạo đối tượng Agent với danh sách server.
  - `trace("name")`: Khối context manager ghi nhận vết chạy đẩy lên OpenAI Platform.
  - `MCPServerStreamableHttp(name=..., params=...)`: Lớp kết nối HTTP từ xa.
- **Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:**
  - **Dòng 235-258:** Khởi chạy Agent duyệt web và ghi file:
    ```python
    # Mở song song hai tiến trình con MCP Server cục bộ
    async with MCPServerStdio(params=files_params, client_session_timeout_seconds=60) as mcp_server_files:
        async with MCPServerStdio(params=playwright_params, client_session_timeout_seconds=60) as mcp_server_browser:
            # Khởi tạo đối tượng Agent điều phối
            agent = Agent(
                name="investigator", 
                instructions=INSTRUCTIONS, 
                model="gpt-4o-mini", # Notebook ghi gpt-5.4-mini nhưng chạy gpt-4o-mini thực tế
                mcp_servers=[mcp_server_files, mcp_server_browser] # Đút cả 2 server vào
            )
            # Bọc khối ghi vết để đẩy dữ liệu trace lên OpenAI
            with trace("investigate"):
                result = await Runner.run(agent, TASK, max_turns=20) # Chạy Agent với tối đa 20 lượt tương tác
                print(result.final_output)
    ```
  - **Dòng 308-316:** Khởi chạy Agent tra cứu tri thức mới qua Remote MCP Server Context7:
    ```python
    # Cấu hình địa chỉ HTTP URL của Remote Server
    params = {"url": "https://mcp.context7.com/mcp", "timeout": 60}

    # Sử dụng lớp kết nối Http đặc thù
    async with MCPServerStreamableHttp(name="Context7", params=params) as server:
        # Khởi tạo Agent sử dụng duy nhất Remote Server này làm tri thức phụ trợ
        agent = Agent(name="Expert", instructions="Use Context7 to answer the question.", mcp_servers=[server], model="gpt-4o-mini")
        result = await Runner.run(agent, question)

    print(result.final_output)
    ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
`Không có bản đồ lựa chọn đặc thù` do bài học tập trung vào hướng dẫn thực hành lab cố định.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- **Failure mode - trạng thái lỗi:** Agent dừng hoạt động giữa chừng mà chưa ghi được file kết quả cuối cùng.
  - **Root cause - nguyên nhân gốc rễ:** Quá trình duyệt web bằng Playwright phải qua rất nhiều bước nhỏ (chụp ảnh màn hình, click, cuộn trang), dẫn đến số lượng tương tác vượt quá giới hạn lượt mặc định của framework (thường mặc định là 10 lượt).
  - **Symptom - triệu chứng:** Log in ra Agent thông báo kết thúc lượt chạy nhưng tệp tin `banoffee.md` chưa xuất hiện hoặc bị trống.
  - **Fix / prevention - cách sửa/phòng tránh:** Tăng tham số giới hạn lượt chạy lên tối thiểu 20 bằng cách truyền `max_turns=20` vào hàm `Runner.run`.

## 11. Knowledge Extension - Kiến thức mở rộng
- **Context window injection of tool outputs:** Khi một MCP Server trả về kết quả cho Client, kết quả đó được tự động đẩy vào Context window của LLM dưới dạng một vai trò mới là `tool` (bên cạnh `user` và `system`). LLM sẽ phân tích nội dung này trong lượt suy nghĩ tiếp theo để đưa ra kết luận hoặc quyết định gọi công cụ khác.

## 12. Study Pack - Gói ôn tập
### Must remember - điều phải nhớ
1. Jupyter Kernel là Host, Agents SDK tạo Client, các tiến trình npx/uvx là Server.
2. Việc lồng các khối `async with` giúp khởi chạy nhiều Local MCP Server song song.
3. Cần nâng `max_turns` lên tối thiểu 20 đối với các Agent duyệt web phức tạp.
4. Lớp `MCPServerStreamableHttp` dùng để kết nối với các Remote Server qua URL.
5. Xem trace trên OpenAI Platform là cách gỡ lỗi trực quan và hiệu quả nhất đối với Agent tự trị.

### Self-check questions - câu hỏi tự kiểm tra
1. Trong cấu trúc lab thực tế, thành phần nào đóng vai trò là MCP Host, Client và Server?
2. Tại sao khối code chạy Agent duyệt web lại phải sử dụng lồng nhau hai lệnh `async with`?
3. Hãy giải thích tại sao GPT-4o-mini ban đầu từ chối trả lời câu hỏi về Manifest object nhưng sau đó lại trả lời được?
4. Những thông tin gì có thể quan sát được từ giao diện gỡ lỗi trace của OpenAI Platform?
5. Nếu Agent chạy vượt quá 10 lượt tương tác mà chưa hoàn thành nhiệm vụ, làm thế nào để khắc phục?

### Flashcards
- **Q:** Lớp kết nối nào được sử dụng để liên kết Remote MCP Server trong SDK?
  **A:** `MCPServerStreamableHttp`.
- **Q:** Tham số `max_turns` trong `Runner.run` dùng để làm gì?
  **A:** Khống chế số lượt tương tác tối đa giữa Agent và mô hình để tránh lặp vô hạn và cạn tiền API.
- **Q:** Làm thế nào để kích hoạt tính năng ghi vết (trace) trong OpenAI Agents SDK?
  **A:** Sử dụng khối lệnh ngữ cảnh `with trace("tên_vết_ghi"):` bọc quanh lệnh chạy runner.

## 13. Missing Inputs - Còn thiếu gì
`Không có thông tin thiếu`.
