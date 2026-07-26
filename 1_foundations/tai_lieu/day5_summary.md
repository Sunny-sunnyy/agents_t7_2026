# Day 5 - Context Engineering, Custom Tools, Refactoring and Deployment

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

***

# 24. Day 5 - Context Engineering for AI Agents - Memory, Tools and RAG

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: không có trực tiếp (bài học lý thuyết định hướng tư duy thiết kế hệ thống tác nhân)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn thống nhất và cung cấp bức tranh lý thuyết tổng thể về thiết kế ngữ cảnh tác nhân.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu khái niệm **Context Engineering (Kỹ nghệ ngữ cảnh):**
  * Trước đây, khái niệm *Prompt Engineering (Kỹ nghệ nhắc)* từng rất nổi tiếng với mức lương tuyển dụng đề xuất cực kỳ cao, nhưng hiện tại đã dần thoái trào. Kỹ năng mới, chuyên sâu và quan trọng hơn nhiều hiện nay là **Context Engineering**.
  * Định nghĩa: Context Engineering là toàn bộ quá trình thử nghiệm, thiết kế và tối ưu hóa việc tổ chức thông tin nạp vào trong cửa sổ ngữ cảnh (context window) của LLM (bao gồm system prompt, instructions, conversation history, tools description, RAG context, memory) để đạt hiệu năng tốt nhất theo thang đo đánh giá (evaluation metric).
  * Phân tích sơ đồ 6 thành phần ngữ cảnh (theo Phil Schmid - Google Engineer):
    1. **System Prompt & Instructions (Chỉ thị hệ thống & hướng dẫn):** Khai báo bối cảnh, vai trò, luật lệ hoạt động tổng quát của tác nhân.
    2. **User Prompt (Lời nhắc người dùng):** Tin nhắn hiện tại của người dùng gửi cho LLM.
    3. **Available Tools (Các công cụ sẵn có):** Lược đồ JSON của các hàm Python gửi kèm để LLM lựa chọn gọi.
    4. **Structured Output (Đầu ra có cấu trúc):** Ép kiểu LLM trả về cấu trúc dữ liệu JSON để ứng dụng dễ dàng phân tích cú pháp thành đối tượng Python.
    5. **RAG (Retrieval-Augmented Generation / Tạo lập tăng cường truy xuất):** Truy vấn thêm thông tin liên quan từ kho dữ liệu ngoài nạp vào prompt. Trong hệ thống tác nhân hiện đại, RAG thường được triển khai dưới dạng **Agentic RAG** (tức là nạp RAG thành một công cụ để Agent tự chủ động quyết định khi nào cần tìm kiếm thông tin).
    6. **Short-term Memory & Long-term Memory (Bộ nhớ ngắn hạn & bộ nhớ dài hạn):**
       - *Short-term Memory (Bộ nhớ ngắn hạn):* Lịch sử cuộc trò chuyện hiện tại (conversation history) và trạng thái hiện tại (state).
       - *Long-term Memory (Bộ nhớ dài hạn):* Lưu trữ thông tin từ các cuộc hội thoại cũ trong quá khứ. Thường được triển khai dưới dạng một công cụ (tool) cho phép tác nhân tra cứu các cuộc hội thoại cũ bằng tìm kiếm văn bản (text search) hoặc Vector RAG.
- Nhấn mạnh: Các thành phần ngữ cảnh này không phân chia rạch ròi mà có tính giao thoa, chồng lấn (ambiguity). Không có một công thức chung đúng cho tất cả. Kỹ sư AI cần xây dựng bộ đề kiểm thử (test set) và thực hiện kiểm thử thực nghiệm (experimentation) liên tục để tìm ra cấu trúc ngữ cảnh tối ưu.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ khái niệm Context Engineering và lý do nó thay thế Prompt Engineering.
  - Phân biệt được 6 cấu phần trong sơ đồ ngữ cảnh của Phil Schmid.
  - Hiểu rõ khái niệm Agentic RAG và sự khác biệt giữa bộ nhớ ngắn hạn (Short-term Memory) và bộ nhớ dài hạn (Long-term Memory).
- What learner should be able to explain - người học cần giải thích được:
  - Context Engineering là gì và tại sao nó quan trọng hơn Prompt Engineering.
  - Giải thích vai trò của Agentic RAG và cách nó hoạt động.

## 4. Previous Context - Liên hệ với bài trước
Chuyển từ việc tự code thủ công vòng lặp tác nhân ở Day 4 sang việc nghiên cứu cách tối ưu cấu trúc dữ liệu đầu vào (ngữ cảnh) cho tác nhân ở Day 5.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Context Engineering - kỹ nghệ ngữ cảnh`
  - Meaning - nghĩa: Quá trình thiết kế, tích hợp và tối ưu hóa toàn bộ các nguồn dữ liệu đầu vào (system prompt, lịch sử chat, mô tả công cụ, tài liệu ngoài, bộ nhớ) để cung cấp ngữ cảnh đầy đủ nhất cho LLM trong cửa sổ ngữ cảnh giới hạn của nó.
  - Why it matters - vì sao quan trọng: Là yếu tố quyết định độ chính xác, tính ổn định và hiệu năng của tác nhân AI trong thực tế.
  - Relationship - liên hệ với khái niệm khác: Bao quát và thay thế khái niệm Prompt Engineering truyền thống.
- Term - thuật ngữ: `Agentic RAG - RAG hướng tác nhân`
  - Meaning - nghĩa: Mô hình RAG trong đó quá trình truy xuất thông tin không được thực hiện cứng nhắc trước khi gọi LLM, mà được bọc thành một công cụ (tool) để tác nhân AI tự chủ động quyết định xem khi nào cần gọi công cụ này để tìm kiếm dữ liệu.
  - Why it matters - vì sao quan trọng: Giúp tác nhân linh hoạt hơn, chỉ tìm kiếm thông tin khi cần thiết, tiết kiệm token và tránh làm loãng ngữ cảnh.
  - Relationship - liên hệ với khái niệm khác: Là sự kết hợp giữa Tool Calling và RAG truyền thống.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Bài học lý thuyết định hướng tư duy thiết kế hệ thống tác nhân, không có quy trình lập trình cụ thể.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Iterative context experimentation - thực nghiệm ngữ cảnh lặp`
  - Purpose - mục đích: Tìm ra cấu trúc ngữ cảnh tối ưu bằng cách liên tục điều chỉnh prompt, cấu trúc memory và tools dựa trên bộ đề đánh giá kiểm thử.
  - When to use - dùng khi nào: Khi phát hiện tác nhân hoạt động không ổn định hoặc phản hồi không đúng mong muốn.
  - Trade-off - đánh đổi: Tốn thời gian biên soạn đề kiểm thử và chi phí chạy thử nghiệm API.
  - Common mistake - thay đổi prompt một cách ngẫu nhiên không có hệ thống đo lường kiểm thử.

## 8. Code Walkthrough - Phân tích code nếu có
Bài học lý thuyết định hướng, không có mã nguồn trực tiếp đi kèm.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Nhồi tất cả dữ liệu lịch sử và tài liệu vào Prompt ngay từ đầu (Static Context).
  - Pros: Đơn giản, không tốn công lập trình luồng gọi tool.
  - Cons: Lãng phí token, vượt quá context window nhanh chóng, dễ làm LLM bị phân tâm (lost in the middle).
  - When to choose: Khi dữ liệu nhỏ và cuộc hội thoại rất ngắn.
- Option: Sử dụng Agentic RAG và Memory Tools (Dynamic Context).
  - Pros: Tiết kiệm token tối đa, giữ ngữ cảnh sạch sẽ, hỗ trợ dữ liệu quy mô lớn.
  - Cons: Lập trình phức tạp, tốn nhiều lượt gọi API cho vòng lặp agent loop.
  - When to choose: Phù hợp cho chatbot thực tế sản xuất và dữ liệu lớn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Tác nhân bị tràn ngữ cảnh (context window overflow) hoặc hoạt động kém hiệu quả do nạp quá nhiều thông tin không liên quan.
  - Root cause: Thiết kế ngữ cảnh tĩnh (Static Context) bằng cách cố gắng nhồi nhét tất cả dữ liệu lịch sử và tài liệu RAG vào System Prompt.
  - Symptom: LLM báo lỗi vượt quá giới hạn token đầu vào hoặc bắt đầu bỏ qua các chỉ thị quan trọng (chỉ thị bị loãng).
  - Fix / prevention: Chuyển sang sử dụng các công cụ động như Agentic RAG và lưu trữ lịch sử qua cơ chế cửa sổ trượt (sliding window) hoặc tóm tắt hội thoại.

## 11. Knowledge Extension - Kiến thức mở rộng
- Nghiên cứu của Google về hiện tượng "Lost in the Middle" chỉ ra rằng LLMs có xu hướng chú ý nhiều nhất đến thông tin nằm ở phần đầu và phần cuối của ngữ cảnh đầu vào, đồng thời dễ bỏ qua thông tin nằm ở giữa. Do đó, việc sắp xếp vị trí các cấu phần trong Context (ví dụ đặt các Rules quan trọng ở cuối System Prompt) là một phần nghệ thuật của Context Engineering.

## 12. Study Pack - Gói ôn tập
### Must remember
- Context Engineering thay thế Prompt Engineering như một kỹ năng tối ưu ngữ cảnh toàn diện cho tác nhân.
- 6 thành phần của ngữ cảnh tác nhân bao gồm: System Prompt, User Prompt, Tools, Structured Output, RAG, và Memory.
- Agentic RAG cung cấp khả năng tự truy xuất dữ liệu động cho tác nhân bằng cách bọc RAG thành một công cụ.
- Trí nhớ ngắn hạn (Short-term Memory) lưu lịch sử cuộc trò chuyện hiện tại, trí nhớ dài hạn (Long-term Memory) lưu lịch sử cuộc trò chuyện cũ.

### Self-check questions
- Tại sao Prompt Engineering lại thoái trào và nhường chỗ cho Context Engineering?
- Trình bày điểm khác biệt cốt lõi giữa RAG truyền thống và Agentic RAG.
- Ảo ảnh bộ nhớ dài hạn của tác nhân thường được thiết lập thông qua cơ chế nào?
- Hiện tượng "Lost in the Middle" ảnh hưởng thế nào đến cách thiết kế System Prompt?
- Tại sao Phil Schmid lại vẽ các bong bóng ngữ cảnh chồng lấn lên nhau?

### Flashcards
- Q: AI Agent được định nghĩa tối giản như thế nào trong bài học?
  A: Là một cuộc gọi LLM đi kèm công cụ chạy trong một vòng lặp để đạt mục tiêu.
- Q: Kỹ năng nào tập trung vào việc tổ chức thông tin trong cửa sổ ngữ cảnh LLM để tối ưu hiệu năng?
  A: Context Engineering.
- Q: Thuật ngữ mô tả việc ép LLM trả về cấu trúc dữ liệu JSON để ứng dụng Python phân tích cú pháp là gì?
  A: Structured Output.

### Interview Q&A nếu phù hợp
- Q: Hãy thiết kế kiến trúc lưu trữ và sử dụng Long-term Memory cho một trợ lý ảo chăm sóc khách hàng cá nhân.
  A: Kiến trúc Long-term Memory gồm các bước:
  1. **Lưu trữ (Storage):** Sau khi kết thúc mỗi phiên trò chuyện với khách hàng, sử dụng một LLM chạy ngầm để tóm tắt các thông tin quan trọng của khách hàng (sở thích, tên thú cưng, các vấn đề đã gặp) thành một tệp JSON metadata.
  2. **Index hóa:** Lưu metadata này vào Vector Database hoặc hệ thống cơ sở dữ liệu quan hệ (RDBMS) kèm theo `customer_id`.
  3. **Truy xuất (Retrieval):** Khi phiên trò chuyện mới bắt đầu, hệ thống tự động tìm kiếm thông tin cũ dựa trên `customer_id` thông qua một tool có tên `lookup_customer_profile`. Tác nhân AI sẽ gọi tool này ở lượt đầu tiên của vòng lặp để nạp thông tin lịch sử của khách hàng vào ngữ cảnh hiện tại.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 25. Day 5 - Add Tools to Your Digital Twin Agent with Pushover Notifications

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 70 đến 187 trong file Jupyter Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/4_lab4.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn thống nhất. Tên hằng số môi trường và API endpoints khớp với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hướng dẫn cài đặt dịch vụ **Pushover** (pushover.net) để gửi thông báo đẩy (push notifications) trực tiếp về thiết bị di động (iOS/Android) khi Agent chạy trong thực tế.
- Khai báo 2 keys của Pushover trong `.env`:
  * `PUSHOVER_USER`: Key định danh người dùng, bắt đầu bằng chữ `u`.
  * `PUSHOVER_TOKEN`: Key API của ứng dụng cụ thể, bắt đầu bằng chữ `a` (tạo bằng cách nhấn "Create an Application/API Token").
- Viết hàm Python gọi API Pushover `push(message)` bằng thư viện `requests.post` để gửi JSON payload chứa token, user, message đến endpoint của Pushover.
- Định nghĩa 2 công cụ (tools) mới cho Digital Career Twin:
  1. `record_user_details(email, name, notes)`: Dùng khi người dùng muốn liên hệ để tuyển dụng hoặc cộng tác. Nhận tham số bắt buộc là `email`, tham số tùy chọn là `name` và `notes`. Gọi hàm `push` để báo tin về điện thoại.
  2. `record_unknown_question(question)`: Dùng khi người dùng hỏi một câu hỏi mà Career Twin không thể trả lời được. Công cụ này báo tin về điện thoại để lập trình viên theo dõi lỗ hổng kiến thức ngữ cảnh (context gap) và bổ sung sau.
- Thiết kế lược đồ JSON Schema mô tả 2 công cụ trên gửi kèm request API completions:
  * Nhấn mạnh: LLM nhỏ đôi khi lười gọi tool `record_unknown_question` khi không biết câu trả lời mà lại tự bịa hoặc từ chối thông thường. Do đó, cần nhấn mạnh chỉ thị mạnh mẽ trong description: "Always use this tool to record any question that couldn't be answered..." để hướng xác suất sinh token của LLM về đúng yêu cầu gọi tool.
  * Nhắc lại: Sau này khi dùng Agent Frameworks, ta chỉ cần viết hàm Python và dùng một decorator `@tool`, framework sẽ tự động sinh JSON Schema này từ code, docstring và type hints của hàm.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách thức hoạt động của Pushover API.
  - Nắm vững cấu trúc của JSON Schema cho các tham số tùy chọn và bắt buộc.
  - Hiểu vai trò của việc theo dõi câu hỏi không trả lời được bằng tool đối với việc cải tiến ngữ cảnh.
- Practical goals - mục tiêu thực hành:
  - Đăng ký thành công tài khoản Pushover, cấu hình `.env` các khóa `PUSHOVER_USER` và `PUSHOVER_TOKEN`.
  - Viết hàm Python `push` gửi thông báo thành công về điện thoại.
  - Thiết lập biến `tools` chứa JSON Schema của `record_user_details` và `record_unknown_question`.
- What learner should be able to explain - người học cần giải thích được:
  - Cách hoạt động của Pushover API, mục đích của tool `record_unknown_question`, cách khai báo tham số tùy chọn trong JSON Schema.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp logic của bài 21, 22 để bắt đầu tích hợp các tools nghiệp vụ thực tế vào chatbot Digital Career Twin.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Pushover notifications - thông báo đẩy Pushover`
  - Meaning - nghĩa: Dịch vụ thông báo đẩy thời gian thực cho phép ứng dụng Python gửi tin nhắn trực tiếp tới điện thoại thông minh thông qua HTTP POST request đơn giản.
  - Why it matters - vì sao quan trọng: Cung cấp phương thức trực quan và sinh động để theo dõi hoạt động của tác nhân trong thế giới thực mà không cần liên tục kiểm tra logs.
  - Relationship - liên hệ với khái niệm khác: Được gọi bên trong thân của các hàm Python local tools.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Gửi Thông báo Đẩy từ Tool (Push Notification Pipeline):
1. Input: Chuỗi thông tin cần báo (ví dụ: email khách hàng, câu hỏi không trả lời được).
2. Processing:
   - Đóng gói dữ liệu vào payload dictionary chứa `user`, `token`, `message`.
   - Thực thi HTTP POST request: `requests.post("https://api.pushover.net/1/messages.json", data=payload)`.
3. Output: Điện thoại thông minh của nhà phát triển phát ra âm thanh và hiển thị thông báo đẩy thời gian thực.
4. Control flow: Dữ liệu chảy từ code Python -> API Pushover -> Apple/Google Push Notification Services -> Thiết bị di động.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Strong tool descriptions - mô tả công cụ mạnh mẽ`
  - Purpose - mục đích: Sử dụng các từ khóa mệnh lệnh rõ ràng (ví dụ: "Always use this tool...") để tăng khả năng bẫy đúng tool của LLM nhỏ khi gặp điều kiện cụ thể.
  - When to use - dùng khi nào: Khi LLM lờ đi công cụ hoặc từ chối gọi tool mặc dù bối cảnh đã thỏa mãn điều kiện.
  - Trade-off - đánh đổi: Có thể gây ra hiện tượng gọi tool nhầm (over-triggering) nếu viết quá cực đoan.
  - Common mistake - viết mô tả chung chung thiếu rõ ràng khiến LLM không phân biệt được mục đích của công cụ.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các ô code từ 70 đến 187 trong file Jupyter Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/4_lab4.ipynb)
- Purpose - mục đích: Thiết lập Pushover client, định nghĩa các hàm tool nghiệp vụ và lược đồ JSON Schema của chúng.
- Key logic - logic chính: Đọc token từ biến môi trường. Hàm `push` dùng `requests.post`. Hàm `record_user_details` nhận tham số `email`, `name`, `notes` và gửi thông tin qua `push`. Lược đồ JSON mô tả tham số bắt buộc trong danh sách `required: ["email"]` (bài 25) và `required: ["question"]` (bài 25).
- Important lines / functions:
  * `requests.post(pushover_url, data=payload)`: Thực thi gửi thông báo qua HTTP POST.
  * `"required": ["email"]`: Chỉ định `email` là tham số bắt buộc duy nhất của tool liên hệ.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Hàm Python cục bộ gửi thông báo đẩy qua Pushover API
  def push(message):
      print(f"Push: {message}")
      payload = {"user": pushover_user, "token": pushover_token, "message": message}
      requests.post(pushover_url, data=payload)
      
  # Công cụ ghi nhận email liên hệ
  def record_user_details(email, name="Name not provided", notes="not provided"):
      push(f"Recording interest from {name} with email {email} and notes {notes}")
      return "OK"
      
  # Mô tả JSON Schema cho record_user_details
  record_user_details_json = {
      "name": "record_user_details",
      "description": "Use this tool to record that a user is interested in being in touch and provided an email address",
      "parameters": {
          "type": "object",
          "properties": {
              "email": {"type": "string", "description": "The email address of this user"},
              "name": {"type": "string", "description": "The user's name, if they provided it"},
              "notes": {"type": "string", "description": "Any additional info about the conversation"}
          },
          "required": ["email"], # Chỉ bắt buộc cung cấp email
          "additionalProperties": False
      }
  }
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Pushover notifications để nhận báo cáo thời gian thực.
  - Pros: Nhận tin nhắn tức thời ngay trên màn hình khóa điện thoại, rất trực quan khi làm demo sản phẩm.
  - Cons: Phụ thuộc vào kết nối mạng của điện thoại, dịch vụ có tính phí rẻ sau tháng đầu tiên.
  - When to choose: Khi cần theo dõi chatbot chạy online từ xa ngay lập tức.
- Option: Chỉ ghi kết quả ra tệp tin logs cục bộ (`emails.txt`).
  - Pros: Hoàn toàn miễn phí, lưu trữ lâu dài trên ổ cứng để xử lý hàng loạt sau này.
  - Cons: Không có tính tương tác thời gian thực, lập trình viên phải chủ động mở tệp để đọc.
  - When to choose: Khi chạy chatbot thử nghiệm cục bộ không cần giám sát từ xa.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Pushover không gửi được tin nhắn và báo lỗi HTTP.
  - Root cause: Ghi nhầm hoặc nhầm lẫn giữa User key (bắt đầu bằng `u`) và Application Token key (bắt đầu bằng `a`).
  - Symptom: Ứng dụng chạy qua khối code gửi requests nhưng điện thoại không nhận được thông báo, log in ra lỗi của Pushover API.
  - Fix / prevention: Luôn kiểm tra kỹ các ký tự bắt đầu của 2 biến môi trường: `PUSHOVER_USER` phải bắt đầu bằng chữ `u` và `PUSHOVER_TOKEN` phải bắt đầu bằng chữ `a`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Pushover API hỗ trợ tùy biến các âm báo (sounds), mức độ ưu tiên (priority - ví dụ tin nhắn khẩn cấp vượt chế độ im lặng của điện thoại), và đính kèm tiêu đề (title). Bạn có thể mở rộng payload của hàm `push` để tùy biến các thuộc tính này nhằm tạo các âm báo riêng cho từng loại sự kiện (ví dụ: email liên hệ kêu to hơn câu hỏi không biết trả lời).

## 12. Study Pack - Gói ôn tập
### Must remember
- Pushover user key bắt đầu bằng `u`, application token key bắt đầu bằng `a`.
- API endpoint của Pushover nhận payload qua phương thức HTTP POST.
- Tool `record_unknown_question` giúp nhà phát triển tìm ra các lỗ hổng kiến thức trong ngữ cảnh để cập nhật.
- Chỉ khai báo các thuộc tính thực sự bắt buộc trong mảng `required` của JSON Schema.
- Viết mô tả rõ ràng, dứt khoát cho tool giúp mô hình nhỏ gọi tool ổn định hơn.

### Self-check questions
- Nêu sự khác biệt giữa hai loại khóa của Pushover.
- Tại sao việc ghi nhận câu hỏi không trả lời được lại quan trọng trong việc cải tiến Context?
- Cách khai báo một tham số tùy chọn (optional) trong JSON Schema là gì?
- Tại sao phải viết `additionalProperties: False` trong parameters của Schema?
- Hàm `requests.post` truyền tham số payload qua từ khóa nào?

### Flashcards
- Q: Từ khóa nào trong JSON Schema liệt kê các tham số bắt buộc?
  A: `required`.
- Q: Ký tự bắt đầu của Application Token trong Pushover là gì?
  A: Ký tự `a`.
- Q: Lớp thư viện nào của Python được dùng để gửi yêu cầu HTTP POST tới Pushover?
  A: Thư viện `requests`.

### Interview Q&A nếu phù hợp
- Q: Khi tích hợp Pushover hoặc bất kỳ dịch vụ thông báo đẩy nào vào code local tool của Agent, làm sao để đảm bảo rằng nếu dịch vụ này gặp sự cố nghẽn mạng hoặc sập server, nó sẽ không làm sập toàn bộ cuộc trò chuyện của khách hàng trên giao diện Gradio?
  A: Tôi sẽ áp dụng cơ chế xử lý lỗi ngoại lệ (exception handling) và bất đồng bộ/timeout:
  1. **Thiết lập Timeout:** Đặt tham số `timeout=5.0` trong hàm `requests.post` để tránh việc chương trình bị treo vô hạn nếu server Pushover không phản hồi.
  2. **Bọc khối Try-Except:** Bọc toàn bộ khối code gửi HTTP request trong khối `try...except Exception as e:`.
  3. **Ghi log lỗi cục bộ:** Nếu gửi push thất bại, ghi nhận lỗi vào log file của hệ thống và trả về chuỗi phản hồi bình thường (như `"OK"` hoặc `"Saved locally"`) để LLM tiếp tục xử lý hội thoại với khách hàng bình thường mà không làm đứng ứng dụng web.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 27. Day 5 - Handle Multiple Tool Calls in Python with the globals Trick

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 204 đến 263 trong file Jupyter Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/4_lab4.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn thống nhất. Tên hàm built-in và cơ chế tra cứu namespace trong Python khớp với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Kỹ thuật điều phối thực thi các hàm công cụ (Tool execution router):
  * Khi LLM trả về nhiều yêu cầu gọi công cụ đồng thời, mã Python phía host phải chịu trách nhiệm phân tích cú pháp chuỗi tên hàm nhận được và chuyển hướng (route) đến đúng hàm Python cục bộ tương ứng để chạy.
  * Thay vì sử dụng một chuỗi câu lệnh `if/elif` dài cồng kềnh trong hàm `handle_tool_calls` (ví dụ: `if name == "record_user_details": record_user_details(**arguments)`), lập trình viên có thể viết code tinh gọn hơn.
  * Giới thiệu **Kỹ thuật globals mapping (`globals()` trick):**
    - Trong Python, hàm built-in `globals()` trả về một từ điển chứa toàn bộ các biến và đối tượng hàm toàn cục đang hoạt động trong chương trình, với key là tên đối tượng (chuỗi string) và value là chính đối tượng đó.
    - Ta có thể gọi trực tiếp hàm bằng cú pháp: `tool = globals().get(tool_name)` sau đó thực thi `result = tool(**arguments)`.
  * Đánh giá bảo mật (Security concern):
    - Phương pháp dùng `globals()` trực tiếp này **không an toàn** cho môi trường production. LLM có thể bị tấn công prompt injection hoặc ảo tưởng và trả về tên của một hàm hệ thống nhạy cảm khác đang tồn tại trong namespace toàn cục của Python, dẫn đến việc thực thi mã ngoài ý muốn (Remote Code Execution / Unauthorized Function Execution).
    - Giải pháp an toàn hơn cho môi trường production: Định nghĩa một dictionary giới hạn (whitelist mapping) chỉ chứa danh sách các hàm công cụ được phép chạy (ví dụ: `allowed_tools = {"record_user_details": record_user_details}`). Khi gọi, chỉ tra cứu trong whitelist này.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động của hàm built-in `globals()` trong Python.
  - Nắm được rủi ro bảo mật lớn của việc gọi hàm động trực tiếp qua namespace toàn cục.
  - Biết cách thiết kế whitelist map để điều phối gọi hàm an toàn.
- Practical goals - mục tiêu thực hành:
  - Viết thành công hàm `handle_tool_calls` sử dụng kỹ thuật `globals().get()`.
- What learner should be able to explain - người học cần giải thích được:
  - Rủi ro bảo mật của `globals()` trick là gì và làm thế nào để khắc phục bằng whitelist.

## 4. Previous Context - Liên hệ với bài trước
Từ việc thiết lập Schema của các tools sang bước viết bộ điều phối (router) để thực thi chúng một cách tự động khi LLM yêu cầu.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `globals() - hàm globals`
  - Meaning - nghĩa: Hàm tích hợp sẵn của Python trả về một dictionary lưu trữ tất cả các biến, hàm, lớp toàn cục hiện đang được định nghĩa trong module hiện tại.
  - Why it matters - vì sao quan trọng: Cho phép gọi động các hàm dựa trên chuỗi tên của chúng nhận được từ các nguồn bên ngoài như API.
  - Relationship - liên hệ với khái niệm khác: Chứa namespace toàn cục của module đang thực thi.
- Term - thuật ngữ: `Remote Code Execution (RCE) - thực thi mã từ xa`
  - Meaning - nghĩa: Một lỗ hổng bảo mật nghiêm trọng cho phép kẻ tấn công hoặc mã nguồn từ ngoài hệ thống ép buộc máy chủ thực thi các dòng lệnh lập trình tùy ý mà không được phân quyền.
  - Why it matters - vì sao quan trọng: Là rủi ro trực tiếp nếu sử dụng các kỹ thuật gọi hàm động thiếu kiểm soát như `globals()` hoặc `eval()` khi xử lý đầu ra của LLM.
  - Relationship - liên hệ với khái niệm khác: Có thể bị khai thác thông qua tấn công Prompt Injection lên LLM.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Điều phối Hàm Gọi Công cụ động (Dynamic Tool Execution Router Pipeline):
1. Input: Danh sách `tool_calls` nhận được từ phản hồi của LLM.
2. Processing:
   - Duyệt qua từng cuộc gọi tool trong vòng lặp.
   - Lấy tên hàm: `tool_name = tool_call.function.name`.
   - Phân tích cú pháp tham số: `arguments = json.loads(tool_call.function.arguments)`.
   - Tra cứu hàm trong namespace toàn cục: `tool = globals().get(tool_name)`.
   - Thực thi hàm cục bộ: `result = tool(**arguments)`.
   - Đóng gói kết quả vào dictionary chứa `role: "tool"`, `content: json.dumps(result)`, và `tool_call_id: tool_call.id`.
3. Output: Danh sách các tin nhắn kết quả của tool sẵn sàng gửi trả về cho LLM.
4. Control flow: Dữ liệu di chuyển từ mảng JSON -> trích xuất tên đối tượng hàm -> gọi hàm Python cục bộ -> đóng gói và lưu vào bộ nhớ RAM.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Namespace dynamic lookup - tra cứu namespace động`
  - Purpose - mục đích: Thực thi hàm Python trực tiếp dựa trên chuỗi văn bản tên hàm mà không cần viết các câu lệnh điều kiện `if/elif` rẽ nhánh thủ công.
  - When to use - dùng khi nào: Khi số lượng công cụ của tác nhân quá nhiều và tên hàm Python khớp hoàn toàn với tên đăng ký công cụ.
  - Trade-off - đánh đổi: Tiết kiệm dòng code nhưng tạo ra rủi ro bảo mật nghiêm trọng nếu không có bộ lọc whitelist.
  - Common mistake - gọi trực tiếp không kiểm tra sự tồn tại của hàm dẫn đến lỗi crash chương trình.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Ô code 204 đến 263 trong file Jupyter Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/4_lab4.ipynb)
- Purpose - mục đích: Thiết lập bộ điều phối gọi hàm sử dụng `globals()`.
- Key logic - logic chính: Duyệt qua `tool_calls`, dùng `json.loads` để parse arguments dạng dict, dùng `globals().get(tool_name)` để trích xuất đối tượng hàm, chạy hàm bằng cách unpack arguments `**arguments` và nối vào list results.
- Important lines / functions:
  * `globals().get(tool_name)`: Lấy hàm từ namespace.
  * `tool(**arguments)`: Thực thi hàm bằng cú pháp unpack dictionary arguments.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Hàm điều phối công cụ sử dụng kỹ thuật globals() động
  def handle_tool_calls(tool_calls):
      results = []
      for tool_call in tool_calls:
          tool_name = tool_call.function.name
          # Parse các đối số dạng chuỗi JSON thành dictionary Python
          arguments = json.loads(tool_call.function.arguments)
          print(f"Tool called: {tool_name}", flush=True)
          
          # Lấy đối tượng hàm trực tiếp từ namespace toàn cục
          tool = globals().get(tool_name)
          # Thực thi hàm nếu tồn tại, ngược lại trả về thông báo lỗi
          result = tool(**arguments) if tool else "No tool found"
          
          # Đóng gói theo chuẩn tin nhắn role 'tool' của OpenAI
          results.append({
              "role": "tool",
              "content": json.dumps(result),
              "tool_call_id": tool_call.id
          })
      return results
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng chuỗi điều kiện `if/elif` thủ công.
  - Pros: Tuyệt đối an toàn, dễ kiểm soát luồng chạy của từng hàm riêng lẻ.
  - Cons: Tẻ nhạt, tốn công viết code khi số lượng tool tăng lên, dễ gõ nhầm tên.
  - When to choose: Khi hệ thống chỉ có một vài công cụ đơn giản.
- Option: Sử dụng tra cứu từ điển Whitelist (`tool_map`).
  - Pros: Vừa an toàn (không bị lộ các hàm hệ thống khác), vừa tinh gọn và không cần viết chuỗi `if/elif`.
  - Cons: Vẫn phải khai báo đăng ký hàm vào từ điển thủ công.
  - When to choose: Phù hợp nhất cho các ứng dụng thực tế sản xuất (production).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Tác nhân gọi sai hàm hoặc cố gắng chạy các hàm tích hợp sẵn của Python (như `eval`, `exec`) gây mất an toàn hệ thống.
  - Root cause: Sử dụng `globals()` trực tiếp mà không có whitelist bảo vệ, LLM bị tấn công prompt injection điều khiển hoặc bị ảo giác sinh ra tên hàm độc hại.
  - Symptom: Server Python chạy các lệnh phá hoại hệ thống hoặc rò rỉ dữ liệu.
  - Fix / prevention: Không bao giờ dùng `globals()` trực tiếp trong môi trường production; luôn bọc các hàm được phép chạy trong một từ điển whitelist (`tool_map`).

## 11. Knowledge Extension - Kiến thức mở rộng
- Cơ chế `globals()` trong Python thực chất truy cập vào từ điển `__dict__` của module hiện hành. Mọi thay đổi hoặc gọi hàm thông qua `globals()` đều chịu sự kiểm soát của cơ chế quản lý bộ nhớ của Python, do đó việc gọi hàm không tồn tại sẽ trả về `None` thay vì crash lập tức nếu sử dụng phương thức `.get()`.

## 12. Study Pack - Gói ôn tập
### Must remember
- `globals()` trả về một dictionary ánh xạ từ chuỗi string sang đối tượng Python toàn cục.
- Unpack dictionary arguments trong Python được thực hiện bằng cú pháp `**arguments`.
- Sử dụng `globals()` trực tiếp để gọi hàm từ đầu ra LLM gây ra rủi ro bảo mật Remote Code Execution (RCE).
- Whitelist là giải pháp an toàn thay thế cho `globals()`.

### Self-check questions
- Từ điển trả về bởi hàm `globals()` chứa những gì?
- Tại sao việc truyền trực tiếp tên hàm do LLM sinh vào `globals()` lại cực kỳ nguy hiểm?
- Trình bày cú pháp Python dùng để thực thi hàm cục bộ với các tham số động từ dictionary.
- Whitelist map giải quyết lỗ hổng bảo mật của `globals()` như thế nào?
- Viết code Python định nghĩa một whitelist map đơn giản cho 2 tools.

### Flashcards
- Q: Hàm tích hợp sẵn nào của Python giúp lấy namespace toàn cục của module?
  A: `globals()`.
- Q: Lỗ hổng bảo mật nào xảy ra khi kẻ tấn công ép buộc máy chủ thực thi mã lập trình ngoài ý muốn?
  A: Remote Code Execution (RCE).
- Q: Phương thức nào của dictionary giúp lấy giá trị theo key mà không gây lỗi crash nếu key không tồn tại?
  A: `.get()`.

### Interview Q&A nếu phù hợp
- Q: Tại sao trong môi trường doanh nghiệp lớn, việc tự viết whitelist router vẫn chưa đủ để bảo vệ an toàn cho hệ thống máy chủ chạy Agent? Bạn cần bổ sung thêm những biện pháp phòng vệ nào?
  A: Whitelist router chỉ ngăn chặn việc gọi sai hàm Python cục bộ, nhưng không ngăn được việc LLM bị lừa để truyền các tham số độc hại (ví dụ: tham số `email` chứa mã độc SQL Injection hoặc OS Command Injection) vào trong chính các hàm whitelist đó. Do đó, cần bổ sung thêm:
  1. **Data Validation (Xác thực dữ liệu):** Sử dụng các thư viện như `pydantic` để kiểm tra chặt chẽ kiểu dữ liệu, định dạng (ví dụ dùng regex kiểm tra định dạng email) của các đối số trước khi truyền vào hàm.
  2. **Sandboxing (Chạy trong môi trường cô lập):** Thực thi mã nguồn Python chạy Agent trong các Docker containers bị giới hạn tài nguyên hệ thống và không có quyền root.
  3. **Least Privilege (Phân quyền tối thiểu):** Cấp quyền truy cập cơ sở dữ liệu và hệ thống tệp tối thiểu cho Agent.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 28. Day 5 - Build the Digital Twin Agent Loop and Test It Live in Gradio

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 270 đến 348 trong file Jupyter Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/4_lab4.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn thống nhất. Logic vòng lặp while và các bài test Gradio trùng khớp với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hoàn thiện luồng logic chính của **Digital Career Twin** trong Jupyter Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/4_lab4.ipynb):
  * **System Prompt & Instructions (Context Engineering):**
    - Thay thế luật phủ định cũ ("Avoid answering questions that are not related...") thành luật khẳng định tốt hơn: "If the user asks about something unrelated, steer the conversation back to professional topics." Giảng viên khuyên nên hạn chế các câu mệnh lệnh phủ định (negatives) mà hãy tập trung chỉ dẫn LLM những gì cần làm (positives).
    - Bổ sung chỉ thị rõ ràng về việc sử dụng công cụ: "If you don't know the answer, use your tool to record the question." Việc lặp lại hướng dẫn ở cả prompt hệ thống lẫn mô tả JSON Schema của tool giúp gia tăng xác suất mô hình sinh token chuẩn xác, bẫy đúng tool.
  * **Hàm `chat` tích hợp hoàn chỉnh:**
    - Chuẩn bị danh sách tin nhắn: Nối `system_prompt`, `history` nhận từ Gradio, và tin nhắn `user` hiện tại.
    - Gọi API OpenAI lần đầu kèm tham số `tools`.
    - Chạy vòng lặp `while response.choices[0].finish_reason == "tool_calls":`
      - Lấy tin nhắn phản hồi chứa tool calls và append vào list tin nhắn.
      - Gọi hàm `handle_tool_calls` tự viết (sử dụng `globals()` trick trong môi trường thử nghiệm).
      - Hàm `handle_tool_calls` trả về một list các tin nhắn phản hồi của tool (role `"tool"` kèm `tool_call_id`).
      - Dùng phương thức `extend` để nối danh sách kết quả này vào mảng `messages` (vì list results có thể chứa nhiều phản hồi của tool).
      - Gọi API OpenAI lần tiếp theo để truyền kết quả tool về cho mô hình xử lý.
    - Trả về câu trả lời cuối cùng sau khi thoát `while`.
  * **Kiểm thử trực tiếp trên giao diện Gradio:**
    - Hỏi kỹ năng ("What are your skills?") -> Mô hình đọc ngữ cảnh PDF trả lời chính xác.
    - Hỏi câu ngoài lề ("Who is your favorite musician?") -> Mô hình phát hiện không biết câu trả lời và tự động bẫy tool `record_unknown_question` (điện thoại nhận được push notification qua Pushover), đồng thời khéo léo từ chối người dùng.
    - Yêu cầu liên hệ ("I'd like to get in touch. My email is...") -> Mô hình bẫy tool `record_user_details` thành công.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm vững tư duy viết prompt khẳng định (positives) thay vị phủ định (negatives).
  - Hiểu rõ luồng hoạt động của Agent Loop khi tích hợp nhiều tools nghiệp vụ khác nhau.
- Practical goals - mục tiêu thực hành:
  - Tích hợp thành công file dữ liệu LinkedIn và file tóm tắt tự mô tả vào System Prompt.
  - Lập trình hàm `chat` có vòng lặp while hoàn chỉnh.
  - Khởi chạy giao diện Gradio ChatInterface và kiểm thử bẫy các tools thành công qua Pushover.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao nên dùng prompt khẳng định, cách bọc tools và history trong khi chạy while loop, và hành vi của chatbot khi gặp câu hỏi ngoài lề hoặc yêu cầu liên hệ.

## 4. Previous Context - Liên hệ với bài trước
Từ việc viết bộ điều phối (router) cục bộ sang bước lắp ráp toàn bộ hệ thống Digital Career Twin chạy trên giao diện chat UI.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Steering conversation - định hướng cuộc hội thoại`
  - Meaning - nghĩa: Kỹ thuật prompt giúp LLM khéo léo từ chối các chủ đề ngoài lề và đưa cuộc trò chuyện trở lại đúng trọng tâm chuyên môn mà không làm mất lòng người dùng.
  - Why it matters - vì sao quan trọng: Bảo vệ chatbot khỏi các câu hỏi vô nghĩa hoặc nhạy cảm của người dùng, đảm bảo tính chuyên nghiệp.
  - Relationship - liên hệ với khái niệm khác: Được cấu hình rõ ràng trong mục Rules của System Prompt.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình chạy Agent Loop có xử lý đa công cụ (Multi-tool Agent Loop Pipeline):
1. Input: Lịch sử trò chuyện (`history`) và Tin nhắn mới (`message`).
2. Processing:
   - Tạo list tin nhắn: `System Prompt` + `history` + `User message`.
   - Gọi LLM lần 1 (kèm `tools`).
   - Bắt đầu vòng lặp `while (finish_reason == "tool_calls")`:
     - Trích xuất đối tượng tin nhắn `assistant` (chứa các yêu cầu gọi tool).
     - Append tin nhắn `assistant` này vào list `messages` để duy trì cấu trúc API.
     - Gọi hàm `handle_tool_calls` để chạy các hàm cục bộ.
     - Nối danh sách kết quả của các tool (mảng `results`) vào list `messages` bằng phương thức `extend()`.
     - Gọi LLM lần tiếp theo (gửi kèm kết quả tool) để LLM đọc và quyết định bước kế tiếp.
3. Output: Câu trả lời văn bản tự nhiên cuối cùng của LLM khi không còn yêu cầu gọi tool.
4. Control flow: Vòng lặp dừng khi `finish_reason` khác `"tool_calls"`.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Positive prompting instructions - chỉ dẫn nhắc khẳng định`
  - Purpose - mục đích: Hướng dẫn mô hình những hành động cần làm thay vì những hành động bị cấm để định hướng xác suất sinh token chính xác hơn.
  - When to use - dùng khi nào: Khi viết System Prompt cho bất kỳ tác nhân AI nào.
  - Trade-off - đánh đổi: Đòi hỏi tư duy thiết kế ngôn từ mạch lạc hơn.
  - Common mistake - sử dụng quá nhiều từ phủ định như "Don't", "Never", "Avoid" khiến LLM dễ bị rối hoặc làm ngược lại.
- Technique - kỹ thuật: `List extension in history - nối dài mảng lịch sử`
  - Purpose - mục đích: Sử dụng `.extend()` thay vì `.append()` để nối danh sách nhiều tin nhắn phản hồi của tool (role `"tool"`) vào mảng ngữ cảnh mà không tạo ra mảng lồng nhau.
  - When to use - dùng khi nào: Khi xử lý kết quả của Parallel Tool Calling.
  - Trade-off - đánh đổi: Phải đảm bảo hàm router trả về đúng kiểu dữ liệu danh sách (list).
  - Common mistake - dùng `.append()` cho một danh sách khiến cấu trúc messages bị hỏng.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Ô code 328 đến 348 trong file Jupyter Notebook [4_lab4.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/4_lab4.ipynb)
- Purpose - mục đích: Thiết lập vòng lặp agent loop đầy đủ và khởi chạy Gradio.
- Key logic - logic chính: Tạo hàm `chat` kết hợp system_prompt, history và user message. Gọi API OpenAI, lặp while nếu nhận được yêu cầu gọi tool, append tin nhắn assistant, extend kết quả tool calls, gọi lại API. Khởi chạy Gradio.
- Important lines / functions:
  * `messages.extend(results)`: Nối mảng kết quả tool.
  * `gr.ChatInterface(chat).launch(inbrowser=True)`: Mở giao diện chat trên web.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Hàm callback chính bọc vòng lặp Agent Loop chạy while
  def chat(message, history):
      # Kết hợp prompt hệ thống, lịch sử hội thoại và tin nhắn mới
      messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
      
      # Gọi API OpenAI lần đầu kèm tham số tools
      response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
      
      # Chạy vòng lặp chừng nào LLM trả về yêu cầu gọi tool
      while response.choices[0].finish_reason == "tool_calls":
          message = response.choices[0].message
          tool_calls = message.tool_calls
          # Chạy các hàm cục bộ và lấy danh sách kết quả tin nhắn role 'tool'
          results = handle_tool_calls(tool_calls)
          
          # Append tin nhắn assistant chứa tool calls vào trước (bắt buộc)
          messages.append(message)
          # Dùng extend để nối mảng tin nhắn kết quả của tool vào messages
          messages.extend(results)
          
          # Gọi lại API để LLM tổng hợp thông tin hoặc gọi tiếp tool
          response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages, tools=tools)
          
      # Trả về câu trả lời văn bản cuối cùng sau khi thoát loop
      return response.choices[0].message.content
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Đặt các luật cư xử trong System Prompt.
  - Pros: Định hình nhanh chóng tính cách, bối cảnh và giới hạn chủ đề cho tác nhân.
  - Cons: Phụ thuộc vào khả năng tuân thủ luật của mô hình (có thể bị bẻ khóa prompt injection).
  - When to choose: Phải có cho mọi ứng dụng tác nhân.
- Option: Sử dụng thêm bộ kiểm duyệt độc lập (Guardrail).
  - Pros: Bảo mật tuyệt đối, phát hiện và ngăn chặn phản hồi xấu trước khi gửi tới user.
  - Cons: Tăng độ trễ phản hồi (latency) và tốn thêm chi phí gọi API lần 2.
  - When to choose: Khi chatbot được deploy cho khách hàng thực tế sử dụng.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: LLM không bao giờ bẫy công cụ `record_unknown_question` mà tự bịa câu trả lời khi người dùng hỏi các câu hỏi kỳ quặc.
  - Root cause: Viết System Prompt thiếu rõ ràng, hoặc mô tả công cụ quá yếu khiến mô hình tự động chọn sinh câu trả lời thay vì gọi tool.
  - Symptom: Lập trình viên không nhận được thông báo Pushover nào dù người dùng hỏi những thông tin không hề có trong PDF.
  - Fix / prevention: Gia cố lại chỉ thị trong System Prompt: "IMPORTANT: If you don't know the answer, use your tool to record the question, and then tell the user that you don't know. Never make up an answer."

## 11. Knowledge Extension - Kiến thức mở rộng
- Việc quản lý history của Gradio ChatInterface rất thuận tiện vì Gradio tự động gửi lại mảng lịch sử chứa cấu trúc các tin nhắn cũ. Tuy nhiên, nếu bạn chuyển đổi sang các framework frontend khác, bạn sẽ cần tự lưu trữ lịch sử này trong cơ sở dữ liệu (ví dụ Redis) hoặc bộ nhớ session của máy chủ.

## 12. Study Pack - Gói ôn tập
### Must remember
- Prompt khẳng định giúp LLM định hình hướng đi rõ ràng hơn prompt phủ định.
- Vòng lặp `while` bắt buộc phải lặp lại cuộc gọi completions bên trong thân loop để nhận tin nhắn kế tiếp.
- `extend()` được dùng để đưa danh sách kết quả tool calls vào mảng tin nhắn.
- Tác nhân Digital Career Twin sử dụng thông tin từ cả `summary.txt` và `linkedin.pdf`.

### Self-check questions
- Tại sao prompt "If the user asks about something unrelated, steer the conversation back to professional topics" lại tốt hơn "Don't answer unrelated questions"?
- Hãy mô tả đường đi của dữ liệu từ khi khách hàng nhập email trên giao diện Gradio cho đến khi điện thoại nhà phát triển nhận tin.
- Tại sao phải sử dụng `.extend()` thay vì `.append()` khi nạp kết quả tool calls?
- Điều kiện dừng của vòng lặp while trong Agent Loop là gì?
- Tại sao cần đính kèm cả tham số `tools` vào cuộc gọi completions bên trong vòng lặp while?

### Flashcards
- Q: Finish reason nào báo hiệu LLM đã hoàn thành việc gọi tool và sẵn sàng trả về câu trả lời tự nhiên?
  A: `"stop"`.
- Q: Kiểu hàm bọc ngoài logic Agent Loop của Gradio ChatInterface được gọi là gì?
  A: Callback function.
- Q: Kiểu cấu trúc Markdown nào được sử dụng để phân tách các khu vực System Prompt?
  A: Headings (tiêu đề dấu `#`).

### Interview Q&A nếu phù hợp
- Q: Giả sử trong khi chạy vòng lặp while, mô hình LLM đưa ra yêu cầu gọi đồng thời 2 công cụ: công cụ 1 chạy mất 0.5 giây, công cụ 2 chạy mất 10 giây. Làm thế nào bạn tối ưu hóa hàm `handle_tool_calls` để giảm thiểu thời gian chờ của người dùng?
  A: Để tối ưu hóa thời gian chạy của nhiều công cụ đồng thời, tôi sẽ chuyển đổi việc thực thi các công cụ từ tuần tự (sequential) sang song song (parallel/concurrent) bằng cách sử dụng thư viện `concurrent.futures` hoặc `asyncio` của Python:
  1. Thay vì sử dụng vòng lặp `for tool_call in tool_calls:` chạy tuần tự, tôi sẽ định nghĩa một hàm helper thực thi đơn lẻ một tool call.
  2. Sử dụng `ThreadPoolExecutor` để submit tất cả các cuộc gọi tool vào thread pool.
  3. Sử dụng `concurrent.futures.as_completed()` hoặc `gather` để đợi tất cả các threads hoàn thành.
  Như vậy, tổng thời gian chờ của người dùng sẽ chỉ bằng thời gian của công cụ chạy lâu nhất (10 giây) thay vì tổng thời gian của cả hai (10.5 giây).

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 29. Day 5 - Refactor the Digital Twin Agent into Python Modules and Run It

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Các file trong folder [twin](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin): [context.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/context.py), [tools.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/tools.py), [styles.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/styles.py), [app.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/app.py))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn thống nhất. Cấu trúc module và các lệnh chạy bằng công cụ quản lý gói `uv` khớp hoàn toàn với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Chuyển đổi mã nguồn từ Jupyter Notebook sang các module Python tiêu chuẩn để chuẩn bị cho quá trình deploy (productionize):
  * Giảng viên khuyến khích quy trình: Bắt đầu bằng Notebook để R&D, thử nghiệm nhanh và tinh chỉnh prompt; sau đó cấu trúc lại (refactor) thành các module Python khi hệ thống đã hoạt động ổn định.
  * Cấu trúc thư mục dự án `twin/` gồm 4 file module:
    1. **context.py:** Đọc file `linkedin.pdf` và `summary.txt`, lắp ráp và tinh chỉnh biến hằng số `twin_system_prompt`. Bổ sung luật yêu cầu dùng markdown định dạng và loại bỏ các ký tự trống thừa bằng `.strip()`.
    2. **tools.py:** Chứa mã nguồn gửi Pushover, định nghĩa 2 hàm tools (`record_touch_tool` - đổi tên từ `record_user_details` trong code thực tế hoặc tương tự, `record_unknown_question`), chứa các Schema JSON của 2 tools này, và đặc biệt là hàm `handle_tool_calls` cải tiến sử dụng **Tool Map** an toàn.
       - Thay vì dùng `globals()` không an toàn, ta định nghĩa một dictionary whitelist: `tool_map = { "record_user_details": record_user_details, "record_unknown_question": record_unknown_question }`. Hàm router sẽ tra cứu trong map này: `func = tool_map.get(name)`. Điều này ngăn chặn hoàn toàn việc LLM bị khai thác để chạy hàm ngoài ý muốn.
    3. **styles.py:** Chứa các hằng số CSS tùy biến giao diện Gradio. Phần này giảng viên giao cho coding agent **Claude Code** tự động thiết kế kiểu dáng chuyên nghiệp (custom colors, margins) để xóa bỏ các dấu vết giao diện mặc định của Gradio. Lập trình viên có thể thay đổi các hằng số màu sắc và danh sách câu hỏi mẫu (`examples`) ở đây.
    4. **app.py:** Module chính liên kết 3 module trên. Import các hằng số prompt, tool map, CSS. Định nghĩa hàm `chat` chạy Agent Loop với vòng lặp `while` và khởi chạy ứng dụng Gradio ChatInterface: `gr.ChatInterface(chat, css=css_styles, examples=examples).launch()`.
  * **Chạy ứng dụng bằng uv:**
    - Mở terminal, di chuyển vào thư mục `twin/`.
    - Khởi chạy bằng lệnh `uv run app.py` (lệnh này tự động thiết lập virtual environment `.venv`, đảm bảo đúng phiên bản Python và chạy code).
    - Thử nghiệm trên UI mới đẹp mắt, bẫy các tools thành công.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu triết lý thiết kế chia tách các mối quan tâm (separation of concerns) khi chuyển đổi từ Notebook sang Python modules.
  - Hiểu cơ chế hoạt động của whitelist tool map bảo vệ chống lại tấn công RCE.
  - Nắm được cách truyền tham số CSS và examples tùy biến giao diện Gradio.
- Practical goals - mục tiêu thực hành:
  - Refactor thành công code notebook thành 4 file Python modules độc lập.
  - Thiết lập whitelist `tool_map` an toàn cho dự án.
  - Chạy thành công ứng dụng bằng lệnh `uv run app.py` trong terminal.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao nên bắt đầu R&D bằng notebook trước khi refactor thành modules, lợi ích bảo mật của whitelist `tool_map` so với `globals()`, cách chạy ứng dụng bằng `uv run`.

## 4. Previous Context - Liên hệ với bài trước
Từ việc chạy code thử nghiệm trên Jupyter Notebook sang việc đóng gói và làm sạch mã nguồn chuẩn bị deploy lên cloud.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Separation of concerns - chia tách các mối quan tâm`
  - Meaning - nghĩa: Một nguyên tắc thiết kế phần mềm trong đó chương trình được chia thành nhiều phần riêng biệt, mỗi phần chịu trách nhiệm quản lý một khía cạnh thông tin hoặc chức năng độc lập (ví dụ: bối cảnh, công cụ, giao diện).
  - Why it matters - vì sao quan trọng: Giúp mã nguồn dễ đọc, dễ bảo trì, dễ viết unit test và tái sử dụng cho các dự án khác.
  - Relationship - liên hệ với khái niệm khác: Thể hiện qua việc phân chia thành 4 file `context.py`, `tools.py`, `styles.py`, và `app.py`.
- Term - thuật ngữ: `Tool whitelist map - ánh xạ whitelist công cụ`
  - Meaning - nghĩa: Một cấu trúc dữ liệu dictionary tường minh ánh xạ chuỗi tên công cụ (string) sang trực tiếp đối tượng hàm Python được cho phép, dùng để định tuyến cuộc gọi hàm.
  - Why it matters - vì sao quan trọng: Loại bỏ hoàn toàn lỗ hổng bảo mật Remote Code Execution (RCE) của kỹ thuật globals lookup.
  - Relationship - liên hệ với khái niệm khác: Thay thế hoàn toàn cho `globals()` trong file `tools.py`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Refactor Dự án từ Notebook sang Module (Notebook to Module Refactoring Pipeline):
1. Input: File Notebook thử nghiệm `4_lab4.ipynb`.
2. Processing:
   - Tạo module `context.py` để xử lý đọc file PDF, txt và cấu hình `twin_system_prompt`.
   - Tạo module `tools.py` để gom toàn bộ logic gửi push, định nghĩa hàm, JSON Schema của tool và hàm `handle_tool_calls` sử dụng `tool_map` whitelist.
   - Tạo module `styles.py` chứa các tùy biến CSS và ví dụ câu hỏi Gradio.
   - Tạo module `app.py` để import các module trên, lắp ráp hàm `chat` có Agent Loop chạy while và khởi chạy Gradio.
3. Output: 4 file Python module độc lập, gọn gàng, sẵn sàng deploy.
4. Control flow: `app.py` là trung tâm điều khiển import 3 file còn lại và khởi chạy web server.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Modular development - phát triển dạng module`
  - Purpose - mục đích: Đóng gói các chức năng liên quan vào các tệp Python riêng biệt để tăng tính tái sử dụng và dễ bảo trì.
  - When to use - dùng khi nào: Khi dự án bắt đầu lớn hơn 100-200 dòng code hoặc chuẩn bị deploy lên môi trường sản xuất.
  - Trade-off - đánh đổi: Phải quản lý nhiều tệp tin và các câu lệnh import chéo nhau.
  - Common mistake - tạo ra các import vòng lặp (circular imports) làm crash chương trình.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các file trong thư mục [twin](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin) bao gồm: [context.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/context.py), [tools.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/tools.py), [styles.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/styles.py) và [app.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/app.py).
- Purpose - mục đích: Xem cấu trúc và logic chi tiết của từng file trong dự án đóng gói Digital Career Twin.
- Key logic - logic chính:
  * **context.py:** Đọc dữ liệu từ file PDF và tóm tắt cá nhân để dựng system prompt.
  * **tools.py:** Định nghĩa Pushover API client, khai báo JSON Schema của công cụ và router whitelist.
  * **styles.py:** Chứa các hằng số CSS, JS và danh sách câu hỏi ví dụ để tùy biến giao diện Gradio.
  * **app.py:** Lắp ráp hệ thống, định nghĩa callback chat chứa Agent Loop chạy while và chạy ứng dụng.
- Important lines / functions:
  * `TWIN_SYSTEM_PROMPT`: Chuỗi nhắc hệ thống được lắp ráp bằng F-string.
  * `tool_map`: Whitelist chứa ánh xạ chuỗi tên sang đối tượng hàm Python cục bộ.
  * `gr.ChatInterface(...).launch()`: Khởi chạy giao diện Gradio với CSS và JS đi kèm.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:

#### Phân tích chi tiết từng File trong dự án `twin/`:

##### 1. [context.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/context.py)
Chịu trách nhiệm trích xuất văn bản thô từ lý lịch PDF LinkedIn và file mô tả cá nhân để lắp ráp thành hằng số System Prompt.
```python
from pypdf import PdfReader

# 1. Trích xuất text từ file PDF lý lịch LinkedIn
reader = PdfReader("linkedin.pdf")
linkedin = ""
for page in reader.pages:
    text = page.extract_text()
    if text:
        linkedin += text

# 2. Đọc file tóm tắt cá nhân ngắn gọn
with open("summary.txt", "r", encoding="utf-8") as f:
    summary = f.read()

# 3. Lắp ráp và loại bỏ các dòng trống ở đầu/cuối bằng .strip()
TWIN_SYSTEM_PROMPT = f"""
# Your role
You are a digital twin running on a website, chatting with visitors of the website...
{summary}

# Context
Here is a summary of the person's LinkedIn profile:
{linkedin}

# Rules
...
If the user would like to get in touch, then ask for their email, and use your tool to record their email.
IMPORTANT: If you don't know the answer, use your tool to record the question... Never make up an answer.
""".strip()
```

##### 2. [tools.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/tools.py)
Chứa toàn bộ logic gửi thông báo đẩy Pushover, khai báo JSON Schema mô tả công cụ cho LLM, và bộ điều phối whitelist.
```python
import json
import os
import requests
from dotenv import load_dotenv

load_dotenv(override=True)
pushover_user = os.getenv("PUSHOVER_USER")
pushover_token = os.getenv("PUSHOVER_TOKEN")
pushover_url = "https://api.pushover.net/1/messages.json"

# Hàm gửi thông báo đẩy qua Pushover
def push(text):
    requests.post(
        pushover_url,
        data={
            "token": pushover_token,
            "user": pushover_user,
            "message": text,
        },
    )

# Hàm Python cục bộ ghi nhận email khách hàng
def record_user_details(email, name="Name not provided", notes="not provided"):
    push(f"Recording interest from {name} with email {email} and notes {notes}")
    return "OK"

# Hàm Python cục bộ ghi nhận câu hỏi không trả lời được
def record_unknown_question(question):
    push(f"Recording {question} asked that I couldn't answer")
    return "OK"

# Đóng gói JSON Schema cho record_user_details và record_unknown_question...
# (Chi tiết JSON Schema của hai tools được định nghĩa tại đây)

tools = [
    {"type": "function", "function": record_user_details_json},
    {"type": "function", "function": record_unknown_question_json},
]

# WHITELIST MAP: Cơ chế bảo mật thay thế hoàn toàn cho globals()
tool_map = {
    "record_user_details": record_user_details,
    "record_unknown_question": record_unknown_question,
}

# Hàm điều phối công cụ an toàn
def handle_tool_calls(tool_calls):
    results = []
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)
        print(f"Tool called: {tool_name}", flush=True)
        
        # Chỉ truy vấn đối tượng hàm nằm trong whitelist tool_map
        tool = tool_map.get(tool_name)
        result = tool(**arguments) if tool else "Unknown tool: " + tool_name
        
        results.append(
            {"role": "tool", "content": json.dumps(result), "tool_call_id": tool_call.id}
        )
    return results
```

##### 3. [styles.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/styles.py)
Chứa các tùy biến giao diện CSS (màu sắc, viền, bo góc sắc cạnh, ẩn footer mặc định của Gradio) và tệp tin JS bổ trợ để tạo diện mạo CV trực quan chuyên nghiệp.
```python
GOLD = "#ecad0a"
BLUE = "#209dd7"
PURPLE = "#753991"

# Các câu hỏi gợi ý mẫu hiển thị trên giao diện
EXAMPLES = [
    "Tell me about your background and experience.",
    "What kinds of projects are you working on now?",
    "What are your strongest technical skills?",
    "How can I get in touch with you?",
]

# Chuỗi CSS tùy biến Gradio chatbot
CSS = """
:root {
  --twin-gold: #ecad0a;
  --twin-bg: #0d0d10;
  --twin-text: #ececef;
}
body:not(.dark) {
  --twin-bg: #f4f4f6;
  --twin-text: #1a1a20;
}
footer { display: none !important; } /* Ẩn dòng chữ 'built with Gradio' */
...
"""
JS = """ ... """ # Tiêm mã JS tùy chỉnh hành vi cuộn và tiêu đề
```

##### 4. [app.py](file:///G:/AIAgent_t7_2026/agents/1_foundations/twin/app.py)
Module chính nhập tài nguyên từ 3 module trên, kết nối API OpenAI, chạy vòng lặp tác nhân và dựng giao diện.
```python
from openai import OpenAI
from context import TWIN_SYSTEM_PROMPT
from tools import tools, handle_tool_calls
from styles import CSS, JS, EXAMPLES
from dotenv import load_dotenv
import gradio as gr

load_dotenv(override=True)
MODEL_NAME = "gpt-5.4-mini"
openai = OpenAI()

# Biến system chứa System Prompt nạp ban đầu
system = [{"role": "system", "content": TWIN_SYSTEM_PROMPT}]

def chat(message, history):
    # Lắp ráp tin nhắn ngữ cảnh
    messages = system + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model=MODEL_NAME, messages=messages, tools=tools)
    
    # Bắt đầu vòng lặp Agent Loop chạy while
    while response.choices[0].finish_reason == "tool_calls":
        message = response.choices[0].message
        tool_calls = message.tool_calls
        # Thực thi tools và nhận kết quả
        results = handle_tool_calls(tool_calls)
        
        messages.append(message)
        messages.extend(results)
        
        # Tiếp tục gọi API nạp kết quả
        response = openai.chat.completions.create(model=MODEL_NAME, messages=messages, tools=tools)
        
    return response.choices[0].message.content

if __name__ == "__main__":
    # Khởi chạy giao diện chat Gradio tùy biến
    gr.ChatInterface(
        chat,
        examples=EXAMPLES,
        title="Digital Twin",
        description="Talk to my AI twin about my career",
        chatbot=gr.Chatbot(show_label=False),
    ).launch(css=CSS, js=JS, theme=gr.themes.Base())
```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng quy trình Notebook sang Module.
  - Pros: Quy trình bài bản, Notebook giúp thí nghiệm nhanh và lưu biểu đồ kết quả trực quan, Module giúp chạy nền và deploy nhẹ nhàng.
  - Cons: Tốn công chuyển đổi thủ công khi code thay đổi nhiều.
  - When to choose: Phù hợp nhất cho phát triển dự án AI từ nghiên cứu đến sản phẩm.
- Option: Viết toàn bộ code trực tiếp trên Module Python từ đầu.
  - Pros: Tiết kiệm thời gian chuyển đổi, được hỗ trợ bởi các công cụ gỡ lỗi (debugger) mạnh mẽ của IDE (như VS Code/Cursor).
  - Cons: Khó thử nghiệm nhanh các prompt và lưu lại lịch sử phản hồi trực quan như notebook.
  - When to choose: Khi lập trình viên đã có kinh nghiệm và cấu trúc dự án đã quá rõ ràng.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi import lỗi `ModuleNotFoundError: No module named 'context'` khi chạy ứng dụng.
  - Root cause: Chạy lệnh `uv run app.py` từ ngoài thư mục `twin/` khiến Python không thể tìm thấy các file module đồng cấp trong PYTHONPATH.
  - Symptom: Ứng dụng báo lỗi ModuleNotFoundError ở dòng đầu tiên của `app.py` và dừng hoạt động.
  - Fix / prevention: Luôn đảm bảo đã di chuyển (cd) vào đúng thư mục chứa file `app.py` (thư mục `twin/`) trước khi chạy lệnh khởi động.

## 11. Knowledge Extension - Kiến thức mở rộng
- Khi chia tách mã nguồn thành các module, ta có thể xây dựng các bài kiểm thử tự động (Unit Tests) bằng thư viện `pytest`. Ví dụ: Mock API OpenAI và kiểm tra xem hàm `handle_tool_calls` có trả về đúng kết quả mong muốn khi nạp các yêu cầu gọi tool giả lập hay không. Đây là tiêu chuẩn vàng trong AI Engineering chuyên nghiệp.

## 12. Study Pack - Gói ôn tập
### Must remember
- Notebook phù hợp cho giai đoạn R&D, Module phù hợp cho giai đoạn triển khai (production).
- Whitelist `tool_map` là dictionary ánh xạ tường minh tên hàm sang đối tượng hàm Python.
- Gradio ChatInterface hỗ trợ truyền hằng số CSS thông qua tham số `css`.
- Lệnh `uv run` quản lý chạy code Python trong một môi trường cô lập, an toàn.

### Self-check questions
- Nêu 4 file module được phân tách từ notebook và chức năng của từng file.
- Tại sao việc định nghĩa whitelist `tool_map` lại giải quyết triệt để lỗ hổng RCE?
- Giải thích nguyên lý "Separation of concerns" ứng dụng thế nào trong bài học này.
- Cách thiết lập các câu hỏi mẫu (examples) trên giao diện chat Gradio là gì?
- Tại sao cần dọn dẹp các dòng trống thừa bằng `.strip()` ở prompt hệ thống?

### Flashcards
- Q: File module nào chịu trách nhiệm đọc dữ liệu thô và dựng System Prompt hằng số?
  A: `context.py`.
- Q: Agent coding nào được giảng viên sử dụng để viết giao diện CSS trong `styles.py`?
  A: Claude Code.
- Q: Lệnh terminal dùng để chạy ứng dụng Python sử dụng trình quản lý gói uv là gì?
  A: `uv run <filename>`.

### Interview Q&A nếu phù hợp
- Q: Khi chuyển đổi từ Jupyter Notebook sang Python modules, làm cách nào bạn xử lý các biến môi trường một cách an toàn và tự động mà không cần phải gọi thủ công hàm `load_dotenv` ở đầu mỗi file?
  A: Tôi sẽ thực hiện các bước sau để quản lý biến môi trường chuyên nghiệp:
  1. **Khởi tạo tập trung:** Chỉ gọi `load_dotenv(override=True)` một lần duy nhất ở file entry point của ứng dụng (trong trường hợp này là `app.py`), ngay trước khi import các biến cấu hình từ các module khác.
  2. **Truy xuất trực tiếp:** Trong các module con (như `tools.py`), tôi sử dụng trực tiếp hàm `os.getenv("VARIABLE_NAME")` trong các thân hàm. Vì Python load các module theo thứ tự, khi hàm trong module con được gọi thì biến môi trường đã được `app.py` nạp sẵn vào bộ nhớ RAM hệ thống.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 30. Day 5 - Deploy Your Digital Twin AI Agent to Hugging Face Spaces (Tích hợp deploy lên Render)

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (File hướng dẫn [RENDER_INSTRUCTIONS.md](file:///G:/AIAgent_t7_2026/agents/1_foundations/RENDER_INSTRUCTIONS.md))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn thống nhất. Do Hugging Face Spaces ngưng hỗ trợ deploy Gradio miễn phí từ ngày 9/7/2026, tài liệu hướng dẫn bổ sung quy trình deploy thay thế miễn phí lên Render một cách hoàn chỉnh.

## 2. Executive Summary - Tóm tắt cốt lõi
- Triển khai deploy **Digital Career Twin** lên internet hoàn toàn miễn phí:
  * **Cập nhật quan trọng:** Hugging Face Spaces đã dừng hỗ trợ host các ứng dụng Gradio miễn phí (yêu cầu gói trả phí PRO). Do đó, bài học tích hợp giải pháp thay thế miễn phí hoàn chỉnh là **Render (render.com)**.
  * **Quy trình deploy lên Render:**
    1. **Tách biệt mã nguồn:** Tạo một repository GitHub mới ở chế độ **Private** (do tệp LinkedIn PDF chứa thông tin cá nhân). Chỉ đẩy 7 tệp tin trong thư mục `twin/` lên: `app.py`, `context.py`, `tools.py`, `styles.py`, `requirements.txt`, `summary.txt` và `linkedin.pdf`. Tuyệt đối **không** được đẩy file `.env` chứa API keys lên.
    2. **Liên kết tài khoản:** Đăng nhập Render bằng tài khoản GitHub, cấp quyền truy cập repository `twin`.
    3. **Tạo Web Service:** Tạo dịch vụ web mới trên Render, chọn repo `twin` và cấu hình:
       - Language: Python 3
       - Build Command: `pip install -r requirements.txt`
       - Start Command: `python app.py`
       - Instance Type: Free (loại miễn phí sẽ tự động ngủ sau 15 phút không hoạt động và mất 30-60 giây để khởi động lại khi có khách truy cập tiếp theo).
    4. **Cấu hình Environment Variables (Biến môi trường) bắt buộc:**
       - `OPENAI_API_KEY`: API key lấy từ file `.env` cục bộ.
       - `PUSHOVER_USER`: Key user Pushover.
       - `PUSHOVER_TOKEN`: Key token Pushover.
       - `GRADIO_SERVER_NAME`: `0.0.0.0` (Gradio lắng nghe các kết nối từ bên ngoài).
       - `GRADIO_SERVER_PORT`: `10000` (Render mặc định ánh xạ cổng web service miễn phí là 10000).
    5. **Khởi chạy:** Nhấn Deploy. Theo dõi log cho đến khi thấy thông báo Gradio khởi chạy thành công. Truy cập URL có dạng `https://twin-xxxx.onrender.com`.
  * **Quy trình deploy lên Hugging Face Spaces (Dành cho gói trả phí):**
    1. Đăng nhập Hugging Face, tạo token mới quyền **write**.
    2. Đăng nhập terminal qua `uvx hf auth login --token <your_token>`.
    3. Di chuyển vào thư mục `twin/` và chạy `uv run gradio deploy`. Trả lời các câu hỏi mặc định bằng cách nhấn Enter.
    4. Tuyệt đối không upload file `.env`. Vào tab *Settings* của Space -> *Variables and secrets* -> thêm 3 secrets: `OPENAI_API_KEY`, `PUSHOVER_USER`, `PUSHOVER_TOKEN` -> restart Space.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế deploy ứng dụng Gradio lên các nền tảng PaaS (Platform as a Service) như Render hoặc Hugging Face.
  - Hiểu rõ rủi ro bảo mật lớn khi chia sẻ khóa API và tầm quan trọng của việc nạp biến môi trường dạng Secrets.
  - Hiểu tại sao phải cấu hình Gradio lắng nghe cổng 10000 trên Render.
- Practical goals - mục tiêu thực hành:
  - Tạo thành công repository GitHub Private và liên kết tài khoản Render.
  - Cấu hình đầy đủ 5 biến môi trường trên Render dashboard.
  - Deploy thành công chatbot Digital Career Twin và nhận thông báo đẩy qua Pushover khi tương tác trên link web công khai.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao không được đẩy file `.env` lên GitHub, cách cấu hình cổng 10000 cho Gradio trên Render, rủi ro và cách khắc phục khi ứng dụng Render đi ngủ (sleep mode).

## 4. Previous Context - Liên hệ với bài trước
Từ việc chạy code cục bộ sang việc phân phối ứng dụng lên đám mây công khai cho người dùng thực tế truy cập.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `PaaS (Platform as a Service) - nền tảng dưới dạng dịch vụ`
  - Meaning - nghĩa: Mô hình điện toán đám mây cung cấp môi trường chạy ứng dụng trực tiếp cho nhà phát triển mà họ không cần quản lý phần cứng hay hệ điều hành bên dưới.
  - Why it matters - vì sao quan trọng: Giúp kỹ sư AI tập trung vào logic chatbot và deploy cực nhanh bằng vài thao tác liên kết GitHub.
  - Relationship - liên hệ với khái niệm khác: Render và Hugging Face Spaces đều là các dịch vụ PaaS phổ biến.
- Term - thuật ngữ: `Environment secrets - bí mật môi trường`
  - Meaning - nghĩa: Các biến cấu hình nhạy cảm (như API keys) được lưu trữ an toàn trong bảng quản trị của nhà cung cấp dịch vụ cloud thay vì ghi trực tiếp trong mã nguồn hoặc đẩy lên git.
  - Why it matters - vì sao quan trọng: Là tiêu chuẩn bảo mật bắt buộc để ngăn chặn lộ lọt thông tin tài chính và thẻ tín dụng.
  - Relationship - liên hệ với khái niệm khác: Được nạp vào biến môi trường RAM khi ứng dụng khởi chạy trên máy chủ.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Deploy Chatbot lên Render Cloud (Render Cloud Deployment Pipeline):
1. Input: 7 file mã nguồn trong thư mục `twin/` trên máy cục bộ.
2. Processing:
   - Tạo git repo Private trên GitHub -> Đẩy 7 file lên repo.
   - Tạo Web Service trên Render -> Liên kết repo GitHub.
   - Cấu hình Build Command (`pip install -r requirements.txt`) và Start Command (`python app.py`).
   - Khai báo 5 biến môi trường (`OPENAI_API_KEY`, `PUSHOVER_USER`, `PUSHOVER_TOKEN`, `GRADIO_SERVER_NAME="0.0.0.0"`, `GRADIO_SERVER_PORT="10000"`).
   - Render tự động build container và khởi chạy server Gradio.
3. Output: Ứng dụng chatbot Digital Career Twin chạy trực tiếp tại URL `https://twin-xxxx.onrender.com`.
4. Control flow: Dữ liệu web của người dùng -> Render Load Balancer (Port 10000) -> Gradio App (Python).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Port binding configuration - cấu hình ràng buộc cổng`
  - Purpose - mục đích: Khai báo rõ ràng biến môi trường `GRADIO_SERVER_NAME="0.0.0.0"` và `GRADIO_SERVER_PORT="10000"` để Gradio tự động mở port phù hợp với cơ sở hạ tầng mạng của nhà cung cấp cloud.
  - When to use - dùng khi nào: Khi deploy ứng dụng Gradio lên Render hoặc các dịch vụ cloud Docker khác có cơ chế định tuyến port cố định.
  - Trade-off - đánh đổi: Phải khai báo chính xác biến môi trường, nếu không app sẽ báo lỗi không tìm thấy cổng.
  - Common mistake - quên cấu hình 2 biến này khiến Gradio mặc định chạy trên cổng `7860` cục bộ, dẫn đến việc Render báo lỗi build thành công nhưng không thể truy cập web.

## 8. Code Walkthrough - Phân tích code nếu có
Bài học không yêu cầu thay đổi mã nguồn Python trực tiếp, cấu hình hoàn toàn bằng biến môi trường trên Render dashboard.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Deploy lên Render (Free Tier).
  - Pros: Hoàn toàn miễn phí, không yêu cầu thẻ tín dụng, an toàn tuyệt đối qua git Private.
  - Cons: Ứng dụng đi ngủ sau 15 phút rảnh, khách tiếp theo truy cập mất 30-60 giây khởi động lại.
  - When to choose: Phù hợp nhất cho mục đích làm đồ án cá nhân, portfolio hoặc CV ứng tuyển.
- Option: Deploy lên Hugging Face Spaces (Paid PRO).
  - Pros: Không bao giờ đi ngủ (chạy 24/7), giao diện UI mượt mà, dễ dàng chia sẻ trong cộng đồng AI.
  - Cons: Tốn phí hàng tháng, giao diện repo mặc định công khai nên phải cẩn thận nạp secrets.
  - When to choose: Khi có ngân sách và muốn triển khai chatbot quy mô cộng đồng lớn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: App build thành công trên Render nhưng trang web báo lỗi không thể truy cập (Port Timeout hoặc Connection Refused).
  - Root cause: Quên cấu hình biến môi trường `GRADIO_SERVER_NAME="0.0.0.0"` hoặc `GRADIO_SERVER_PORT="10000"`. Gradio sẽ chạy mặc định ở `localhost:7860` và Render không thể map traffic từ ngoài internet vào.
  - Symptom: Log của Render báo Gradio app đã khởi chạy tại `http://127.0.0.1:7860`, nhưng mở URL Render thì báo lỗi timeout.
  - Fix / prevention: Vào tab Environment trên Render, thêm đầy đủ 2 biến `GRADIO_SERVER_NAME` và `GRADIO_SERVER_PORT` với giá trị tương ứng là `0.0.0.0` và `10000`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Khi deploy web service lên Render, mã nguồn sẽ tự động được đồng bộ hóa. Mỗi khi bạn đẩy (push) thay đổi mới lên repo GitHub, Render sẽ phát hiện webhook và tự động chạy lại Build Command để redeploy phiên bản mới nhất, giúp bạn thực hiện chu trình CI/CD hoàn toàn tự động và tiện lợi.

## 12. Study Pack - Gói ôn tập
### Must remember
- Hugging Face Spaces đã chuyển Gradio app sang gói PRO có trả phí.
- Render cung cấp hosting Python app miễn phí và không cần thẻ tín dụng.
- Luôn sử dụng Private repository cho các dữ liệu cá nhân như PDF LinkedIn.
- Ràng buộc cổng trên Render yêu cầu `GRADIO_SERVER_NAME="0.0.0.0"` và `GRADIO_SERVER_PORT="10000"`.
- Tuyệt đối không đẩy file `.env` lên Git công khai.

### Self-check questions
- Tại sao phải tạo GitHub repository ở chế độ Private khi deploy Digital Twin?
- Trình bày cơ chế "ngủ đông" (sleep mode) của Render Free Tier và cách nó ảnh hưởng đến trải nghiệm người dùng.
- 2 biến môi trường nào bắt buộc phải thêm để Gradio lắng nghe cổng mạng của Render?
- Làm thế nào để tự động cập nhật code mới từ local lên Render?
- Thư mục nào chứa mã cache build Python không nên đẩy lên GitHub?

### Flashcards
- Q: Dịch vụ đám mây miễn phí nào thay thế cho Hugging Face Spaces để deploy Gradio app?
  A: Render.
- Q: Cổng mạng (Port) mặc định mà Render yêu cầu ứng dụng web service lắng nghe là gì?
  A: Cổng `10000`.
- Q: Tab nào trong trang quản trị Render/Hugging Face được dùng để cấu hình API keys bảo mật?
  A: Settings -> Environment Variables (hoặc Secrets).

### Interview Q&A nếu phù hợp
- Q: Làm cách nào để tối ưu hóa thời gian khởi động lại (wake-up time) từ chế độ ngủ đông của một ứng dụng Gradio miễn phí trên Render khi khách hàng truy cập?
  A: Để tối ưu hóa thời gian wake-up (vốn mất từ 30 đến 60 giây do container bị tắt hoàn toàn trên Free Tier), ta có thể áp dụng một số phương pháp:
  1. **Tối ưu hóa Imports:** Tránh import các thư viện nặng không dùng tới khi khởi chạy ứng dụng.
  2. **Sử dụng Uptime Ping (Cron):** Sử dụng các dịch vụ ping miễn phí (như UptimeRobot hoặc Cron-Job.org) để định kỳ gửi một request HTTP GET đơn giản đến URL của chatbot mỗi 14 phút. Điều này giữ cho container của Render luôn hoạt động và không bao giờ rơi vào trạng thái ngủ đông.
  3. **Thu gọn dữ liệu nạp đầu vào:** Đọc và phân tích cú pháp file PDF LinkedIn một lần rồi lưu kết quả dạng chuỗi text phẳng hoặc JSON nhẹ, thay vì phải chạy bộ giải mã `PdfReader` nặng nề ở mỗi lần khởi động lại app.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 31. Day 5 - Build a Visible Agent Loop with Checklist Tools Like Claude Code

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Toàn bộ Jupyter Notebook [5_extra.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/5_extra.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn thống nhất. Tác dụng của checklist tools và cơ chế hiển thị định dạng qua thư viện rich khớp hoàn toàn với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Xây dựng một **Visible Agent Loop (Vòng lặp tác nhân trực quan)** lấy cảm hứng từ các công cụ CLI AI hiện đại như **Claude Code**, **Codex CLI**:
  * Trong chatbot Digital Career Twin, vòng lặp Agent Loop chạy ẩn ở nền background (người dùng chỉ thấy câu hỏi và câu trả lời cuối cùng).
  * Để tạo cảm giác loopy tương tác thực tế và tăng tính minh bạch, ta có thể xây dựng giao diện dòng lệnh hoặc TUI (Terminal User Interface) hiển thị rõ từng bước tác nhân đang suy luận và hành động.
  * Giải pháp đơn giản mà hiệu quả: Cung cấp cho LLM một bộ công cụ tự quản lý danh sách việc cần làm (checklist / to-do list) và đánh dấu hoàn thành từng việc một.
- Sử dụng thư viện Python **`rich`:**
  * Dùng class `Console` từ thư viện `rich.console` để in chữ màu và các định dạng gạch ngang (`[green][strike]...[/strike][/green]`) trực quan trên terminal.
- Cấu trúc hệ thống quản lý Checklist:
  * Biến lưu trữ trạng thái: `checklist` (danh sách các chuỗi mô tả tác vụ) và `completed` (danh sách boolean True/False tương ứng).
  * Hàm cục bộ:
    1. `create_checklist(descriptions)`: Khởi tạo danh sách tác vụ và gán mảng False tương ứng.
    2. `mark_complete(index, completion_notes)`: Đánh dấu hoàn thành tác vụ ở index (1-based index) và lưu lại ghi chú cách thực hiện, in ra checklist mới cập nhật.
- Định nghĩa JSON Schema mô tả hai công cụ `create_checklist` và `mark_complete` để gửi cho LLM.
- Lập trình vòng lặp `loop(messages)` (Agent Loop):
  * Gọi mô hình mạnh `gpt-5.5` (hoặc `gpt-5.4-mini` tùy chọn).
  * Chạy vòng lặp `while response.choices[0].finish_reason == "tool_calls":`
    - Gọi hàm `handle_tool_calls` tự chạy cục bộ.
    - Append tin nhắn assistant và extend kết quả tool.
    - Gọi lại API.
  * Sau khi thoát loop, dùng `Console().print` hiển thị câu trả lời cuối cùng của LLM.
- Kết quả thử nghiệm câu đố toán logic (Hai xe lửa khởi hành từ Boston và New York đi ngược chiều, tìm thời điểm gặp nhau):
  * Khi được chạy, LLM chủ động gọi tool `create_checklist` để tự vạch ra 5 bước giải chi tiết (ví dụ: Tính toán khoảng cách, Xác định vận tốc tương đối, Tính thời gian gặp nhau, Đổi ra định dạng giờ thực tế).
  * Sau đó, LLM chạy tuần tự, gọi `mark_complete` cho từng bước kèm ghi chú kết quả trung gian, in ra giao diện terminal gạch ngang chữ xanh cực kỳ sinh động và minh bạch.
  * Cuối cùng, LLM đưa ra đáp án chính xác: 4:06 PM.
- Phân tích lợi ích sâu sắc:
  * Việc cung cấp checklist tool không chỉ làm giao diện trực quan, mà còn kích thích khả năng suy luận đa bước của LLM. Nó hoạt động tương tự như một cơ chế **Chain of Thought (Chuỗi suy nghĩ)** được cấu trúc hóa, giúp mô hình lập kế hoạch tốt hơn và đạt độ chính xác cao hơn đối với các bài toán phức tạp.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách thức hoạt động của Visible Agent Loop.
  - Hiểu mối liên hệ giữa việc lập checklist và nâng cao khả năng lập kế hoạch (planning) của LLM.
  - Làm quen với thư viện định dạng văn bản terminal `rich`.
- Practical goals - mục tiêu thực hành:
  - Lập trình thành công hệ thống quản lý checklist trong Jupyter Notebook.
  - Khai báo JSON Schema cho các hàm checklist.
  - Chạy thử nghiệm Agent Loop trực quan giải quyết bài toán xe lửa trên mô hình `gpt-5.5`.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt giữa visible và invisible agent loops, cách hoạt động của thư viện `rich`, và tại sao checklist tool giúp LLM giải quyết bài toán logic tốt hơn.

## 4. Previous Context - Liên hệ với bài trước
Mảnh ghép bổ sung cuối cùng của Week 1, đem lại trải nghiệm giao diện dòng lệnh giống Claude Code.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Terminal User Interface (TUI) - giao diện người dùng terminal`
  - Meaning - nghĩa: Một loại giao diện người dùng dựa trên văn bản chạy bên trong môi trường dòng lệnh (command-line terminal) của máy tính, hỗ trợ màu sắc và định dạng bố cục cơ bản.
  - Why it matters - vì sao quan trọng: Rất phổ biến trong các công cụ lập trình CLI AI hiện đại (như Claude Code).
  - Relationship - liên hệ với khái niệm khác: Được sinh ra bằng thư viện `rich` trong bài học.
- Term - thuật ngữ: `Structured Chain of Thought - chuỗi suy nghĩ cấu trúc hóa`
  - Meaning - nghĩa: Kỹ thuật ép buộc mô hình phân tách bài toán lớn thành các bước nhỏ thông qua một công cụ checklist được lập trình sẵn, thay vì để mô hình suy nghĩ tự do bằng văn bản thô.
  - Why it matters - vì sao quan trọng: Tăng độ ổn định và tính chính xác cho các tác vụ phức tạp nhờ có sự kiểm soát trạng thái hoàn thành của từng bước.
  - Relationship - liên hệ với khái niệm khác: Được triển khai bằng sự kết hợp giữa System Prompt và 2 tools checklist.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Chạy Visible Agent Loop (Visible Agent Loop Pipeline):
1. Input: Đề bài toán logic của người dùng.
2. Processing:
   - LLM phân tích đề bài -> gọi `create_checklist` lập kế hoạch.
   - Code Python in danh sách việc cần làm lên terminal.
   - Vòng lặp `while` bắt đầu:
     - LLM thực thi từng tác vụ -> gọi `mark_complete` kèm kết quả tính toán trung gian.
     - Code Python cập nhật danh sách (gạch ngang màu xanh các tác vụ đã xong) và in lại lên terminal.
     - Lặp cho đến khi hết tác vụ.
3. Output: Giải pháp cuối cùng được in đẹp mắt qua thư viện `rich`.
4. Control flow: Dữ liệu trạng thái checklist được cập nhật liên tục qua bộ nhớ RAM cục bộ.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Visual progress tracking - theo dõi tiến độ trực quan`
  - Purpose - mục đích: Hiển thị trạng thái suy luận và thực thi của tác nhân cho người dùng theo thời gian thực để gia tăng tính minh bạch và độ tin cậy.
  - When to use - dùng khi nào: Xây dựng các ứng dụng CLI AI hoặc các tác nhân chạy các tác vụ dài (long-running tasks).
  - Trade-off - đánh đổi: Làm tăng lượng thông tin in ra màn hình, có thể gây nhiễu nếu in quá chi tiết.
  - Common mistake - không cập nhật trạng thái checklist khiến người dùng tưởng chương trình bị treo.
- Technique - kỹ thuật: `Rich console formatting - định dạng console bằng rich`
  - Purpose - mục đích: Sử dụng cú pháp thẻ (tag) giống HTML để định dạng màu sắc, kiểu chữ (strike, bold) trên console.
  - When to use - dùng khi nào: Mọi ứng dụng terminal cần giao diện sinh động.
  - Trade-off - đánh đổi: Cần cài thêm thư viện ngoài `rich`.
  - Common mistake - viết sai cú pháp thẻ khiến `rich` in nguyên chuỗi thô ra màn hình.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Toàn bộ Jupyter Notebook [5_extra.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/5_extra.ipynb)
- Purpose - mục đích: Thiết lập hệ thống checklist và chạy vòng lặp Visible Agent Loop.
- Key logic - logic chính: Tạo 2 mảng lưu checklist. Khai báo `create_checklist` và `mark_complete`. Dựng JSON Schema. Viết hàm `loop` chứa vòng lặp while gọi API completions và in câu trả lời qua `show(text)`.
- Important lines / functions:
  * `checklist.extend(descriptions)`: Thêm các mô tả vào list.
  * `completed[index - 1] = True`: Đánh dấu đã hoàn thành (chú ý index 1-based chuyển sang 0-based).
  * `Console().print(text)`: Hàm in định dạng của thư viện `rich`.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Khai báo các biến lưu trữ trạng thái checklist toàn cục
  checklist = []
  completed = []
  
  # Hàm hiển thị checklist định dạng màu sắc sử dụng thư viện rich
  def get_checklist_report() -> str:
      result = ""
      for index, item in enumerate(checklist):
          if completed[index]:
              # In chữ màu xanh lá và gạch ngang nếu đã xong
              result += f"Checklist #{index + 1}: [green][strike]{item}[/strike][/green]\n"
          else:
              result += f"Checklist #{index + 1}: {item}\n"
      show(result)
      return result
      
  # Hàm đánh dấu hoàn thành một tác vụ
  def mark_complete(index: int, completion_notes: str) -> str:
      if 1 <= index <= len(checklist):
          completed[index - 1] = True
      else:
          return "No checklist at this index."
      Console().print(completion_notes)
      return get_checklist_report()
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Invisible Agent Loop (chỉ in câu trả lời cuối).
  - Pros: Trải nghiệm chatbot giống hệt ChatGPT thông thường, giao diện sạch sẽ, ít thông tin thừa.
  - Cons: Người dùng cảm thấy hoang mang khi tác nhân mất nhiều thời gian suy nghĩ, không biết tác nhân đang làm gì.
  - When to choose: Chatbot hội thoại thông thường, tác vụ ngắn.
- Option: Sử dụng Visible Agent Loop (in checklist và các bước chạy).
  - Pros: Tạo cảm giác tương tác cực tốt, minh bạch, giúp người dùng dễ dàng gỡ lỗi khi tác nhân đi sai hướng.
  - Cons: Giao diện console/chat bị rối mắt bởi quá nhiều thông tin log.
  - When to choose: Các công cụ lập trình tự động (như Claude Code), hoặc các tác vụ phức tạp chạy lâu dài cần sự giám sát của con người (Human-in-the-loop).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: LLM gọi `mark_complete` với index vượt quá kích thước của checklist (lỗi out of index).
  - Root cause: LLM ảo tưởng hoặc tính toán sai chỉ số index (1-based vs 0-based), hoặc cố gắng hoàn thành một tác vụ không tồn tại.
  - Symptom: Code Python báo lỗi `IndexError: list assignment index out of range` làm sập Agent Loop giữa chừng.
  - Fix / prevention: Luôn viết code kiểm tra điều kiện an toàn đầu vào của index trước khi gán: `if 1 <= index <= len(checklist):` (như đã viết trong hàm `mark_complete`).

## 11. Knowledge Extension - Kiến thức mở rộng
- Kỹ thuật tự sinh checklist của Agent có mối liên hệ mật thiết với mẫu thiết kế **ReAct (Reason + Action)**. Bằng cách cho phép Agent tự lập danh sách hành động, ta đã tách biệt rõ ràng pha lập kế hoạch (Planning Phase) và pha thực thi (Execution Phase), giúp giảm thiểu đáng kể hiện tượng ảo giác (hallucination) của LLMs.

## 12. Study Pack - Gói ôn tập
### Must remember
- Thư viện `rich` dùng để tạo giao diện dòng lệnh (TUI) màu sắc sinh động.
- Checklist tool giúp LLM lập kế hoạch tốt hơn và nâng cao độ chính xác giải toán.
- `mark_complete` sử dụng 1-based index (LLM dễ hiểu hơn) và cần đổi sang 0-based index trong code Python.
- Vòng lặp `while` duy trì hoạt động của tác nhân cho đến khi hoàn thành mọi bước.

### Self-check questions
- Tại sao việc cung cấp checklist tool lại giúp LLM giải toán logic chính xác hơn?
- Thư viện `rich` định dạng gạch quang chữ màu xanh lá bằng cú pháp thẻ nào?
- Viết dòng code Python dùng để chuyển đổi 1-based index nhận từ LLM sang 0-based index để thao tác mảng.
- Làm thế nào để ngăn chặn lỗi `IndexError` khi LLM gọi hàm `mark_complete` sai index?
- Sự khác biệt về mặt trải nghiệm người dùng giữa chatbot Digital Twin và Claude Code là gì?

### Flashcards
- Q: Thư viện Python nào được dùng để in văn bản định dạng màu sắc lên terminal?
  A: Thư viện `rich`.
- Q: Kỹ thuật ép buộc mô hình lập kế hoạch thông qua các bước nhỏ để giải bài toán phức tạp được gọi là gì?
  A: Chain of Thought (Chuỗi suy nghĩ).
- Q: Cú pháp dùng để thêm nhiều phần tử của một list vào list khác trong Python là gì?
  A: `.extend()`.

### Interview Q&A nếu phù hợp
- Q: Trong các ứng dụng Agent chạy thực tế trên Web (không phải terminal CLI), làm cách nào bạn hiển thị tiến độ "visible loop" này cho người dùng một cách chuyên nghiệp?
  A: Để hiển thị Visible Agent Loop trên giao diện web (như Gradio hoặc React):
  1. **Sử dụng Server-Sent Events (SSE) hoặc WebSockets:** Thiết lập kết nối hai chiều thời gian thực giữa máy chủ và trình duyệt web của khách hàng.
  2. **Streaming Updates:** Mỗi khi Agent Loop chạy qua vòng lặp while và thực thi xong một tool (ví dụ: `mark_complete`), máy chủ sẽ gửi một payload JSON trạng thái (chứa danh sách checklist cập nhật) về client.
  3. **UI Progress Tracker:** Ở frontend, render danh sách checklist này dưới dạng các khối UI động (như thanh tiến trình - progress bar, hoặc danh sách có các icon loading/check-mark xoay tròn). Điều này giúp người dùng web nhìn thấy Agent đang thực sự "suy nghĩ" và xử lý từng bước một giống như trên CLI.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.
