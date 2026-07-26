# 38. Day 2 - Build a Multi-Agent Sales Team and Orchestrate Agents Three Ways

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`38. Day 2 - Build a Multi-Agent Sales Team and Orchestrate Agents Three Ways.txt`)
- Slide: Đã dùng (`FINAL Agents W2D2.pdf` - Trang 2, 3)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: Đã dùng (`day1_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các khái niệm tổng quan về dự án SDR và các phương pháp điều phối khớp hoàn toàn giữa slide và lời giải thích trong transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Buổi học tập trung xây dựng dự án SDR (Sales Development Representative) - một hệ thống outreach (tiếp cận) khách hàng tự động để viết và chọn lọc email bán hàng tối ưu.
- Khái niệm `agent orchestration - điều phối tác nhân` được giới thiệu để quản lý cách thức giao tiếp và truyền thông tin giữa các agent.
- Hai trường phái điều phối chính gồm: Lập trình bằng Code (Orchestration by Code) và Điều phối bằng LLM (Orchestration by LLMs).
- Điều phối bằng Code đơn giản, có tính deterministic (hướng xác định), dễ dự đoán và dễ debug nhất.
- Điều phối bằng LLM trao quyền tự trị (autonomy) cho mô hình để tự lập kế hoạch và lựa chọn công cụ, được chia làm hai loại: via Tools và via Handoffs.
- LLM orchestration tuy linh hoạt và mạnh mẽ nhưng đi kèm nhược điểm lớn là kém tin cậy (unreliable) và khó dự đoán trước.
- Cảnh báo về lỗi thiết kế over-engineering: Tránh việc phân rã hệ thống thành multi-agent quá sớm khi chưa chứng minh được 1 agent không thể xử lý tốt công việc.
- Nhấn mạnh nguyên tắc đo lường: Agent trong môi trường thực tế phải được đánh giá chất lượng đầu ra bằng các chỉ số thương mại thực tế (commercial metrics) thay vì chỉ đánh giá cảm tính.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm được định nghĩa và tầm quan trọng của agent orchestration.
  - Phân biệt sự khác nhau, ưu và nhược điểm của điều phối bằng code và điều phối bằng LLM.
  - Hiểu kiến trúc cơ bản của một đội ngũ SDR ảo.
- Practical goals - mục tiêu thực hành:
  - Định hình cấu trúc hệ thống agent tối giản trước khi triển khai.
  - Biết cách thiết lập các tiêu chí đánh giá định lượng cho sản phẩm agent thực tế.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao over-engineering (chia nhỏ agent quá nhanh) lại gây hại cho dự án.
  - Tại sao các số liệu thực tế (như tỷ lệ mở mail, phản hồi) lại quan trọng hơn đánh giá văn bản của LLM.

## 4. Previous Context - Liên hệ với bài trước
- Nối tiếp các khái niệm về Agent class, Runner và Tracing được tổng hợp ở `day1_summary.md`. Bài học này nâng cấp mô hình từ đơn tác vụ cô lập lên hệ thống multi-agent có sự phối hợp đồng bộ.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Agent orchestration
  - Meaning - nghĩa: Cơ chế điều phối và kiểm soát luồng công việc, thứ tự thực thi và truyền tin giữa các agent chuyên biệt.
  - Why it matters - vì sao quan trọng: Giúp liên kết các tác nhân riêng lẻ hoạt động như một hệ thống thống nhất để giải quyết bài toán phức tạp của doanh nghiệp.
  - Relationship - liên hệ với khái niệm khác: Chia làm hai mô hình triển khai chính: Orchestration by Code và Orchestration by LLMs.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Không có pipeline rõ ràng trong tài liệu nguồn. Thay vào đó là luồng tư duy thiết kế hệ thống SDR ảo:
1. Xác định bài toán nghiệp vụ cần tự động hóa (Outreach Sales).
2. Xây dựng các SDR Agents chuyên trách soạn thảo email thô với các phong cách khác nhau.
3. Thiết lập Agent lựa chọn hoặc gửi email.
4. Lựa chọn phương thức điều phối (Code hay LLM) dựa trên độ phức tạp và yêu cầu về tính chính xác của dự án.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Start Simple Design
  - Purpose - mục đích: Thiết lập và tối ưu hóa 1 agent duy nhất trước khi quyết định nâng cấp lên multi-agent.
  - When to use - dùng khi nào: Giai đoạn bắt đầu thiết kế bất kỳ hệ thống agent nào.
  - Trade-off - đánh đổi: Prompt của agent có thể trở nên quá dài và khó tối ưu nếu nhiệm vụ quá phức tạp.
  - Common mistake - lỗi dễ gặp: Chia nhỏ hệ thống thành quá nhiều agent con ngay từ đầu khiến hệ thống chạy chậm và tiêu tốn nhiều token.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Orchestration by Code
  - Pros: Rất Predictable (dễ dự đoán), deterministic (hướng xác định), dễ gỡ lỗi, kiểm soát luồng chạy của ứng dụng một cách tuyệt đối.
  - Cons: Thiếu tính linh hoạt khi gặp các kịch bản động cần thay đổi kế hoạch liên tục.
  - When to choose: Lựa chọn hàng đầu cho các hệ thống doanh nghiệp thực tế sản xuất.
- Option: Orchestration by LLM
  - Pros: Mang tính Autonomous (tự trị) cao, có khả năng tự lập kế hoạch hành động linh hoạt dựa trên ngữ cảnh thực tế.
  - Cons: Kém ổn định, khó kiểm soát hành vi, dễ bị lặp vô hạn và tốn kém tài nguyên.
  - When to choose: Các ứng dụng mang tính thử nghiệm, nghiên cứu, hoặc trợ lý ảo đa năng cần sự linh hoạt lớn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: SDR Agent viết email trông rất hợp lý (plausible) nhưng không đem lại hiệu quả chuyển đổi khách hàng thực tế.
  - Root cause: Thiết kế hệ thống đánh giá (evaluation) dựa trên cảm tính của LLM thay vì sử dụng các chỉ số đo lường thực tế.
  - Symptom: Email viết ra rất mượt mà nhưng tỷ lệ mở và phản hồi của khách hàng bằng không.
  - Fix / prevention: Xây dựng hệ thống đo lường chất lượng agent dựa trên các chỉ số thương mại thực tế ngoài đời như tỷ lệ mở mail, tỷ lệ click hoặc doanh thu đem lại để cải tiến prompt.

## 11. Knowledge Extension - Kiến thức mở rộng
- Khái niệm "Evaluation in Agentic AI": Việc đánh giá chất lượng của agent không chỉ là xem đầu ra có mượt mà hay không, mà phải kiểm tra dựa trên một tập test case chuẩn hóa (benchmark) hoặc các số liệu thực tế ngoài đời để tối ưu hóa prompt qua nhiều phiên bản.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Agent orchestration là điều phối luồng chạy của các agent.
2. Có hai cách điều phối: bằng code (deterministic) và bằng LLM (autonomous).
3. Hệ thống production thường ưu tiên điều phối bằng code.
4. Tránh over-engineering bằng cách bắt đầu với 1 agent duy nhất.
5. Cần đánh giá agent dựa trên các số liệu thương mại thực tế.

### Self-check questions
1. So sánh ưu và nhược điểm của điều phối bằng code và điều phối bằng LLM?
2. Tại sao tác giả lại cảnh báo việc chia nhỏ agent quá sớm?
3. Đánh giá chất lượng email viết bởi Agent bằng cách nào là tốt nhất?

### Flashcards
- Q: Định nghĩa đơn giản của Orchestration by Code?
  - A: Là việc dùng code Python kiểm soát trực tiếp các cuộc gọi `Runner.run` liên tiếp, lấy output của agent này làm input cho agent tiếp theo.
- Q: Tại sao LLM orchestration lại kém tin cậy?
  - A: Vì luồng đi phụ thuộc hoàn toàn vào các token do LLM sinh ra, LLM có thể bị lạc đề, gọi nhầm công cụ hoặc rơi vào vòng lặp vô hạn.

### Interview Q&A nếu phù hợp
- Q: Bạn sẽ thiết kế thế nào để đảm bảo một hệ thống Sales Outreach ảo hoạt động chính xác và đáng tin cậy trong môi trường doanh nghiệp?
  - A: Tôi sẽ lựa chọn phương pháp điều phối bằng Code (Orchestration by Code) để kiểm soát chặt chẽ luồng chạy. Tôi sẽ bắt đầu bằng 1 agent, sau đó chia nhỏ thành các tác nhân viết email chuyên biệt, kiểm soát kết quả đầu ra bằng Code Python (hoặc Pydantic structured output) và đo lường tỷ lệ mở mail thực tế để tối ưu prompt.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 39. Day 2 - Set Up Email Sending Tools for Your AI Sales Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`39. Day 2 - Set Up Email Sending Tools for Your AI Sales Agents.txt`)
- Slide: Đã dùng (`FINAL Agents W2D2.pdf` - Trang 3)
- Code: Đã dùng (`2_lab2.ipynb` - Part 1: lines 21 đến 258)
- Summary lịch sử: Đã dùng (`day1_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các bước cấu hình file môi trường và viết code Python gửi SMTP được đồng bộ chi tiết giữa transcript và notebook thực hành.

## 2. Executive Summary - Tóm tắt cốt lõi
- Việc cấu hình gửi email số lượng lớn bằng SendGrid hoặc Resend đòi hỏi nhiều thủ tục xác minh tên miền qua DNS rất phức tạp và không cần thiết cho mục đích học tập.
- Giải pháp đơn giản hơn là sử dụng giao thức SMTP (Simple Mail Transfer Protocol) để gửi email trực tiếp từ hòm thư cá nhân của học viên.
- Cần lấy mật khẩu ứng dụng (app-specific password) của nhà cung cấp dịch vụ email (ví dụ: Google App Password) thay cho mật khẩu đăng nhập thông thường để đảm bảo bảo mật.
- Các cấu hình cần lưu trong file `.env` gồm: `EMAIL_SMTP_SERVER`, `EMAIL_APP_PASSWORD`, `EMAIL_ADDRESS`.
- Python cung cấp thư viện chuẩn `smtplib` và `email.message` để xây dựng nội dung và thực hiện cuộc gọi SMTP gửi mail.
- Có thể cấu hình cờ `USE_EMAIL` để bật/tắt tính năng gửi mail, và sử dụng Pushover làm phương án fallback (dự phòng) gửi notification về điện thoại khi không muốn dùng SMTP.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động của giao thức SMTP.
  - Hiểu lý do cần sử dụng app-specific password thay vì mật khẩu thông thường.
- Practical goals - mục tiêu thực hành:
  - Thực hành cấu hình biến môi trường và chạy code gửi email thành công.
  - Sử dụng cờ điều hướng `USE_EMAIL` để quản lý các kênh gửi tin nhắn (email/pushover).
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt về độ phức tạp khi thiết lập SMTP cá nhân so với SendGrid/Resend.

## 4. Previous Context - Liên hệ với bài trước
- Kế thừa kỹ thuật viết tool với Pushover API ở bài 35. Bài này cung cấp thêm một kênh tương tác ngoại vi mới là email SMTP để Agent có thể gửi báo cáo trực tiếp vào hòm thư.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: SMTP (Simple Mail Transfer Protocol)
  - Meaning - nghĩa: Giao thức chuẩn để gửi thư điện tử (email) qua mạng Internet.
  - Why it matters - vì sao quan trọng: Giúp kết nối nhanh chóng mã nguồn Python với các máy chủ mail thông dụng (smtp.gmail.com).
  - Relationship - liên hệ với khái niệm khác: Sử dụng cổng 587 kết hợp mã hóa TLS.
- Term - thuật ngữ: App-specific password (mật khẩu ứng dụng)
  - Meaning - nghĩa: Một mật khẩu ngẫu nhiên 16 ký tự do nhà cung cấp email sinh ra để cho phép các ứng dụng bên thứ ba truy cập tài khoản một cách an toàn mà không cần tiết lộ mật khẩu chính.
  - Why it matters - vì sao quan trọng: Bảo vệ tài khoản người dùng và vượt qua lớp xác thực 2 yếu tố (2FA).
  - Relationship - liên hệ với khái niệm khác: Cần xóa bỏ các khoảng trắng khi lưu vào `.env`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng xử lý gửi tin nhắn (send_message):
1. Input: Tiêu đề (subject), thân văn bản thô (text_body), thân định dạng trang trí (html_body).
2. Processing steps:
   - Kiểm tra biến `USE_EMAIL`.
   - Nếu `USE_EMAIL` là `True`:
     - Khởi tạo đối tượng `EmailMessage`, gán tiêu đề, nội dung thô và nội dung HTML.
     - Mở kết nối TLS qua máy chủ `EMAIL_SMTP_SERVER` cổng 587 bằng `smtplib.SMTP`.
     - Đăng nhập bằng `EMAIL_ADDRESS` và `EMAIL_APP_PASSWORD`.
     - Thực hiện gửi mail và đóng kết nối.
   - Nếu `USE_EMAIL` là `False`:
     - Gọi helper `push` để đóng gói tiêu đề và nội dung thô gửi sang Pushover API để đẩy notification về điện thoại.
3. Output: Email được gửi đến hòm thư hoặc notification đẩy về điện thoại.
4. Control flow / data flow: Luồng kiểm tra điều hướng đơn giản bằng câu lệnh rẽ nhánh `if/else` trong Python.
5. Decision points: Cờ `USE_EMAIL` quyết định gửi mail SMTP hay tin nhắn push.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: smtplib.SMTP connection with TLS
  - Purpose - mục đích: Khởi tạo kết nối bảo mật tới máy chủ SMTP để gửi mail.
  - When to use - dùng khi nào: Khi muốn gửi mail trực tiếp từ mã nguồn Python.
  - Trade-off - đánh đổi: Tốc độ gửi bị giới hạn bởi nhà cung cấp (không dùng để gửi spam hoặc bulk email được).
  - Common mistake - lỗi dễ gặp: Quên gọi `server.starttls()` trước khi gọi `server.login()`, dẫn đến lỗi kết nối không an toàn bị máy chủ từ chối.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/2_lab2.ipynb#L90-258)
- Purpose - mục đích: Cấu hình SMTP, viết hàm `send_email` và điều hướng `send_message` gửi mail hoặc push tin nhắn.
- Key logic - logic chính:
  - Dòng 145: Định nghĩa hàm `send_email` tạo mail object và kết nối máy chủ gửi thư.
  - Dòng 236: Hàm `send_message` rẽ nhánh kiểm tra `USE_EMAIL` để quyết định gửi SMTP hay gọi API Pushover.
- Important lines / functions:
  - `smtplib.SMTP(EMAIL_SMTP_SERVER, 587)` (Dòng 153)
  - `server.starttls()` (Dòng 154)
  - `server.login(EMAIL_ADDRESS, EMAIL_APP_PASSWORD)` (Dòng 155)
  - `server.send_message(msg)` (Dòng 156)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Hàm helper gửi email qua SMTP
  def send_email(subject, text_body, html_body):
      msg = EmailMessage()
      msg["From"] = EMAIL_ADDRESS
      msg["To"] = EMAIL_ADDRESS  # Gửi từ mình tới chính mình để test
      msg["Subject"] = subject
      msg.set_content(text_body)
      # Thêm nội dung HTML thay thế cho văn bản thô để hiển thị đẹp hơn
      msg.add_alternative(html_body, subtype="html")
  
      # Mở kết nối SMTP tới server qua cổng 587
      with smtplib.SMTP(EMAIL_SMTP_SERVER, 587) as server:
          server.starttls()  # Kích hoạt mã hóa bảo mật TLS
          server.login(EMAIL_ADDRESS, EMAIL_APP_PASSWORD)  # Đăng nhập
          server.send_message(msg)  # Thực hiện gửi mail
          
  # Điều hướng tin nhắn linh hoạt
  def send_message(subject, text_body, html_body):
      if USE_EMAIL:
          send_email(subject, text_body, html_body)
      else:
          # Gửi tin nhắn push qua Pushover làm phương án dự phòng
          push(f"Subject: {subject}\n\n{text_body}")
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Gửi email qua SMTP cá nhân
  - Pros: Miễn phí, dễ thiết lập, email xuất hiện thực tế trong inbox giúp tăng tính trực quan của dự án.
  - Cons: Giới hạn tần suất gửi của nhà cung cấp hòm thư, không thể nhận email phản hồi tự động một cách dễ dàng.
  - When to choose: Lựa chọn tối ưu cho học tập, demo và môi trường development.
- Option: Sử dụng nhà cung cấp email chuyên nghiệp (SendGrid / Resend)
  - Pros: Khả năng gửi email hàng loạt lớn, có công cụ theo dõi tỷ lệ mở/click, có thể cấu hình nhận thư phản hồi để Agent tiếp tục trả lời.
  - Cons: Thủ tục xác thực tên miền DNS rất phức tạp, cần sở hữu tên miền riêng.
  - When to choose: Bắt buộc đối với các dự án agent tự động hóa thực tế trong doanh nghiệp (production).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Kết nối SMTP bị lỗi xác thực (Authentication Error).
  - Root cause: Google App Password được copy vào `.env` vẫn giữ nguyên các dấu cách trống ở giữa, hoặc người dùng điền mật khẩu đăng nhập Gmail thông thường khi chưa bật xác thực 2 lớp (2FA).
  - Fix / prevention: Đảm bảo đã bật 2FA trên tài khoản Gmail, truy cập trang tạo App Password để lấy chuỗi 16 ký tự và loại bỏ hoàn toàn các khoảng trắng khi dán vào file cấu hình `.env`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Giao thức SMTP chạy trên cổng 587 (dùng TLS) là tiêu chuẩn bảo mật hiện đại. Tránh dùng cổng 465 (SSL cũ) hoặc cổng 25 (không mã hóa) để tránh việc email bị chặn bởi các nhà mạng hoặc bị gắn cờ thư rác (spam).

## 12. Study Pack - Gói ôn tập
### Must remember
1. Dùng SMTP để gửi email trực tiếp từ hòm thư cá nhân mà không cần DNS verification phức tạp.
2. Cần cấu hình app-specific password cho tài khoản Gmail/Outlook.
3. Biến môi trường SMTP gồm: `EMAIL_SMTP_SERVER`, `EMAIL_APP_PASSWORD`, `EMAIL_ADDRESS`.
4. Thư viện `smtplib` và `email.message` xử lý gửi mail trong Python.
5. Cờ `USE_EMAIL` dùng để bật/tắt và fallback sang Pushover.

### Self-check questions
1. Tại sao không nên dùng mật khẩu Gmail chính thức để đăng nhập SMTP trong code?
2. Cổng kết nối SMTP mã hóa TLS thông dụng nhất là gì?
3. Hàm `add_alternative` trên đối tượng EmailMessage có nhiệm vụ gì?

### Flashcards
- Q: Tên máy chủ SMTP của Gmail?
  - A: `smtp.gmail.com`.
- Q: Tại sao email do Agent gửi thử nghiệm thường rơi vào hòm thư rác (Spam)?
  - A: Do nội dung email lạnh (cold email) soạn thảo bởi AI chứa các từ khóa tiếp thị và được gửi tự động từ địa chỉ IP cá nhân chưa có uy tín (domain reputation).

### Interview Q&A nếu phù hợp
- Q: Làm thế nào để Agent có thể tự động đọc và trả lời email của khách hàng?
  - A: Để đọc email, ta cần sử dụng giao thức IMAP (thông qua thư viện `imaplib` trong Python) để quét hòm thư định kỳ, trích xuất nội dung mail của khách hàng làm user prompt, đưa vào `Runner.run` để Agent phản hồi, và gọi tiếp hàm gửi mail SMTP ở trên để gửi lại câu trả lời.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 40. Day 2 - Agent Orchestration by Code vs by LLM in the OpenAI Agents SDK

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`40. Day 2 - Agent Orchestration by Code vs by LLM in the OpenAI Agents SDK.txt`)
- Slide: Đã dùng (`FINAL Agents W2D2.pdf` - Trang 3, 5)
- Code: Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này
- Summary lịch sử: Đã dùng (`day1_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Các định nghĩa và so sánh trade-offs giữa Code Orchestration và LLM Orchestration hoàn toàn nhất quán giữa tài liệu lý thuyết và transcript.

## 2. Executive Summary - Tóm tắt cốt lõi
- Phân tích chi tiết hai trường phái điều phối: Điều phối bằng Code (Orchestration by Code) và Điều phối bằng LLM (Orchestration by LLM).
- Điều phối bằng Code sử dụng các vòng lặp code Python để thực thi nhiều lệnh `Runner.run` nối tiếp nhau, lấy đầu ra của cuộc gọi này chế biến làm đầu vào của cuộc gọi tiếp theo.
- Điều phối bằng LLM chỉ thực hiện 1 cuộc gọi `Runner.run` duy nhất cho một Agent chính (Manager/Planner), và trang bị cho Agent này các công cụ (tools) mà khi thực thi sẽ gọi đến các sub-agents khác.
- Điều phối bằng LLM cung cấp sự tự trị (autonomy) rất cao, cho phép Agent tự lập kế hoạch và thay đổi linh hoạt các bước hành động dựa trên kết quả trung gian.
- Tuy nhiên, điều phối bằng LLM kém tin cậy, không ổn định, dễ bị đi lạc hướng hoặc lặp vô hạn.
- Hầu hết các hệ thống Agent thương mại trong sản xuất thực tế đều ưu tiên lựa chọn điều phối bằng Code vì các tiêu chuẩn Predictability (dễ dự đoán) và Determinism (hướng xác định).
- Kỹ thuật "structured outputs" (định dạng đầu ra JSON có Spec) là cầu nối trung gian xuất sắc giúp tăng tính kiểm soát khi điều phối bằng Code.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ cơ chế hoạt động của điều phối bằng code và điều phối bằng LLM.
  - So sánh các trade-offs cốt lõi của hai phương pháp.
- Practical goals - mục tiêu thực hành:
  - Nhận định được khi nào nên sử dụng mỗi loại điều phối.
  - Hiểu cách Structured Outputs hỗ trợ kiểm soát luồng chạy của code.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao các hệ thống thương mại thực tế lại ưa chuộng điều phối bằng code.
  - Ví dụ về ứng dụng phù hợp cho điều phối bằng LLM (như coding agents).

## 4. Previous Context - Liên hệ với bài trước
- Kết nối lý thuyết về kiến trúc multi-agent giới thiệu ở bài 38 để phân tích sâu hơn về mặt kỹ thuật và lập trình trước khi bước vào cài đặt chi tiết.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Structured outputs - kết quả đầu ra có cấu trúc
  - Meaning - nghĩa: Kỹ thuật ép buộc LLM trả về kết quả dưới định dạng JSON tuân theo một schema (lược đồ) cấu trúc định sẵn (ví dụ qua Pydantic).
  - Why it matters - vì sao quan trọng: Giúp code Python dễ dàng phân tích cú pháp để đưa ra các quyết định rẽ nhánh logic một cách chính xác.
  - Relationship - liên hệ với khái niệm khác: Công cụ đắc lực cho điều phối bằng Code.
- Term - thuật ngữ: Predictability (dễ dự đoán)
  - Meaning - nghĩa: Khả năng đảm bảo hệ thống luôn chạy theo một quy trình cố định với đầu ra nằm trong tầm kiểm soát.
  - Why it matters - vì sao quan trọng: Tiêu chí sống còn của các hệ thống phần mềm doanh nghiệp để tránh phát sinh lỗi không lường trước.
  - Relationship - liên hệ với khái niệm khác: Đặc trưng lớn nhất của điều phối bằng Code.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Không có pipeline rõ ràng trong tài liệu nguồn. Thay vào đó là bảng so sánh hai luồng tư duy điều phối:
1. Luồng Orchestration by Code:
   - Code Python khởi chạy `Runner.run(AgentA)`.
   - Lấy kết quả `final_output` của AgentA.
   - Code Python lọc, định dạng dữ liệu (ví dụ qua regex hoặc JSON).
   - Code Python rẽ nhánh: `if logic -> Runner.run(AgentB)` else `-> Runner.run(AgentC)`.
2. Luồng Orchestration by LLMs:
   - Code Python chạy duy nhất `Runner.run(ManagerAgent)`.
   - ManagerAgent tự suy luận prompt và tự gọi `AgentA.as_tool()` hoặc `AgentB.as_tool()`.
   - Ngữ cảnh được trao đổi ngầm thông qua tool calls.
   - ManagerAgent tự tổng hợp và trả về kết quả cuối cùng.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Structured Outputs in Code Orchestration
  - Purpose - mục đích: Đảm bảo đầu ra của LLM ở dạng JSON có cấu trúc để code Python dễ rẽ nhánh điều hướng.
  - When to use - dùng khi nào: Khi muốn kiểm soát chặt chẽ luồng nghiệp vụ của Agent bằng code.
  - Trade-off - đánh đổi: Giảm bớt sự sáng tạo tự nhiên của LLM và đòi hỏi thiết kế schema chi tiết.
  - Common mistake - lỗi dễ gặp: Không xử lý trường hợp LLM sinh JSON sai schema khiến code Python bị crash.

## 8. Code Walkthrough - Phân tích code nếu có
`Code được cung cấp trong session nhưng chưa thấy code liên quan trực tiếp tới lesson này`

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Orchestration by Code
  - Pros: Rất dễ kiểm thử độc lập từng Agent, dễ log, kiểm soát tuyệt đối luồng nghiệp vụ, cực kỳ predictable (dễ dự đoán).
  - Cons: Đòi hỏi viết nhiều code điều hướng Python, kém linh hoạt khi cấu trúc nhiệm vụ thay đổi liên tục.
  - When to choose: Hệ thống nghiệp vụ doanh nghiệp, tài chính, thanh toán, chăm sóc khách hàng tự động.
- Option: Orchestration by LLM
  - Pros: Tự động hóa hoàn toàn quy trình lập kế hoạch phức tạp, giải quyết được các nhiệm vụ mở rộng và linh hoạt cao.
  - Cons: Kém ổn định (unreliable), khó debug khi lỗi xảy ra ở các bước trung gian, tốn token.
  - When to choose: Các phần mềm hỗ trợ kỹ thuật tự trị, coding assistants (như Claude Code) hoặc nghiên cứu dữ liệu tự động.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Agent điều phối bằng LLM bị rơi vào vòng lặp vô hạn (infinite loop) hoặc lạc đề (hallucination).
  - Root cause: Cho LLM quá nhiều quyền tự quyết và không giới hạn số lượt chạy hoặc thiếu hướng dẫn chi tiết trong system prompt của Agent Manager.
  - Fix / prevention: Đặt giới hạn tối đa số lượt gọi LLM trong Runner, viết prompt quản lý thật chặt chẽ và chỉ rõ quy trình từng bước Agent cần tuân theo.

## 11. Knowledge Extension - Kiến thức mở rộng
- Structured Outputs sử dụng JSON Schema được hỗ trợ ở cấp độ API của OpenAI (với cấu hình `response_format`), đảm bảo mô hình trả về dữ liệu đúng cấu trúc với độ chính xác gần như 100% đối với các dòng model frontier.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Orchestration by Code dùng code Python để gọi Runner.run nối tiếp và rẽ nhánh.
2. Orchestration by LLM dùng 1 Runner.run duy nhất và để Agent gọi sub-agents như các tools.
3. Code orchestration đem lại tính predictable và determinism cao nhất cho production.
4. LLM orchestration mang lại sự autonomy cao nhưng kém tin cậy.
5. Structured outputs là kỹ thuật giúp code dễ xử lý kết quả của LLM.

### Self-check questions
1. Tại sao các sản phẩm như Claude Code lại bắt buộc phải dùng LLM orchestration?
2. Làm thế nào để code Python có thể rẽ nhánh chính xác dựa trên câu trả lời của LLM?
3. Điểm khác biệt lớn nhất về số lượng cuộc gọi `Runner.run` giữa hai phương pháp điều phối?

### Flashcards
- Q: Khi nào nên chọn điều phối bằng code?
  - A: Khi quy trình nghiệp vụ có các bước rõ ràng, cần đảm bảo tính chính xác cao và không được phép sai lệch (deterministic).
- Q: Structured Output giải quyết vấn đề gì trong code orchestration?
  - A: Giải quyết vấn đề văn bản tự do của LLM khó phân tích cú pháp bằng code, chuyển nó thành dạng cấu trúc JSON sạch sẽ.

### Interview Q&A nếu phù hợp
- Q: Trong thực tế, bạn có thể kết hợp cả hai phương pháp điều phối này trong cùng một ứng dụng không?
  - A: Có. Bạn có thể dùng Code để điều phối các giai đoạn lớn (milestones) của ứng dụng để đảm bảo tính an toàn và chắc chắn, nhưng ở một số bước nhỏ cần sự linh hoạt cao (ví dụ: bước viết và sửa lỗi code tự động), bạn có thể chạy một sub-agent loop sử dụng LLM orchestration.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 41. Day 2 - Orchestrate Multiple Sales Agents by Code with asyncio.gather

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`41. Day 2 - Orchestrate Multiple Sales Agents by Code with asyncio.gather.txt`)
- Slide: Đã dùng (`FINAL Agents W2D2.pdf` - Trang 3, 5)
- Code: Đã dùng (`2_lab2.ipynb` - Part 2: lines 282 đến 487)
- Summary lịch sử: Đã dùng (`day1_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các dòng code thực tế trong notebook Lab 2 hoàn toàn tương đồng với các bước thiết lập và phân tích trong transcript và slide.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hướng dẫn xây dựng dự án SDR ảo viết email tiếp cận khách hàng cho ComplAI (SaaS đảm bảo Soc2 compliance và chuẩn bị kiểm toán).
- Khởi tạo 3 Agent viết email thô với 3 system prompts (instructions) phong cách khác nhau: Professional (nghiêm túc), Humorous (hài hước), Executive (ngắn gọn, xúc tích).
- Sử dụng `asyncio.gather` để thực thi đồng thời cả 3 lời gọi `Runner.run` của các sales agents trong một trace "Parallel cold emails".
- Code Python chịu trách nhiệm lấy 3 kết quả thô, smush (nối) chúng lại thành một chuỗi duy nhất để làm input cho Agent thứ tư là `Sales Sender` (hoặc `Sales Picker`).
- Định nghĩa công cụ `send_email_tool` bằng `@function_tool` để thực hiện nhiệm vụ gửi email/push thực tế.
- Agent `Sales Sender` đọc cả 3 email thô, chọn email tốt nhất dựa trên góc nhìn khách hàng, và tự động gọi `send_email_tool` để gửi đi.
- Sử dụng tham số cấu hình `ModelSettings(tool_choice="required")` để ép buộc LLM phải sử dụng công cụ gửi email thay vì chỉ trả về text thuần túy.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách điều phối multi-agent bằng code kết hợp `asyncio.gather`.
  - Hiểu tác dụng của thuộc tính `tool_choice="required"`.
- Practical goals - mục tiêu thực hành:
  - Thực hành khởi tạo nhiều agent và chạy song song.
  - Trích xuất và smush dữ liệu tin nhắn.
  - Tích hợp công cụ thực thi vào agent chọn lọc.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao việc chạy song song giúp giảm đáng kể độ trễ của hệ thống (latency).
  - Cách ép buộc Agent thực thi gọi tool call.

## 4. Previous Context - Liên hệ với bài trước
- Hiện thực hóa lý thuyết về Lập trình bất đồng bộ bằng Code (bài 32) và cơ chế điều phối bằng code (bài 40) vào dự án thực tế SDR ở Part 2 của Lab 2.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: tool_choice="required"
  - Meaning - nghĩa: Cấu hình cài đặt mô hình bắt buộc LLM phải thực hiện ít nhất một cuộc gọi công cụ (tool call) trong lượt phản hồi thay vì trả về text tự do.
  - Why it matters - vì sao quan trọng: Đảm bảo Agent chắc chắn kích hoạt hành động gửi thư mà không bị quên hoặc bỏ qua do suy luận kém.
  - Relationship - liên hệ với khái niệm khác: Thiết lập qua class `ModelSettings` của SDK.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình hoạt động của hệ thống SDR điều phối bằng Code:
1. Input: User prompt "Write a cold sales email".
2. Processing steps:
   - Gọi đồng thời 3 sales agents qua `asyncio.gather` -> Tạo ra 3 email thô (Professional, Humorous, Executive).
   - Thu thập 3 email từ `result.final_output`.
   - Code Python thực hiện nối (smush) 3 văn bản email thành 1 chuỗi tin nhắn có định dạng rõ ràng.
   - Code Python chạy `Runner.run` cho `Sales Sender` agent với đầu vào là chuỗi email đã smush.
   - `Sales Sender` đọc, chọn ra email tốt nhất, tự động gọi `send_email_tool` với các đối số (subject, text_body, html_body) được trích xuất từ email được chọn.
   - Hàm Python `send_message` thực thi gửi email thực tế đến hòm thư.
3. Output: Email được gửi đi và in ra phản hồi cuối cùng trên console.
4. Control flow / data flow: Luồng đi tuần tự được điều phối hoàn toàn bằng code Python.
5. Decision points: Code Python quyết định thời điểm chạy các agent viết mail và thời điểm gọi agent lựa chọn.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Parallel execution with asyncio.gather
  - Purpose - mục đích: Tối ưu hiệu năng bằng cách chạy song song các cuộc gọi API LLM.
  - When to use - dùng khi nào: Khi muốn lấy đồng thời nhiều lựa chọn draft từ các agent phong cách khác nhau.
  - Trade-off - đánh đổi: Làm tăng số lượng API request đồng thời lên server (rate limits).
  - Common mistake - lỗi dễ gặp: Quên dùng `await` trước `asyncio.gather` khiến mã nguồn không thực thi.
- Technique - kỹ thuật: Forcing tool execution with tool_choice
  - Purpose - mục đích: Bắt buộc agent thực hiện hành động gọi công cụ.
  - When to use - dùng khi nào: Khi gặp trường hợp agent chỉ giải thích bằng văn bản thay vì kích hoạt function.
  - Trade-off - đánh đổi: Làm mất đi tính tự nhiên của Agent nếu Agent thực sự không cần dùng tool trong một số tình huống đặc biệt.
  - Common mistake - lỗi dễ gặp: Đặt `tool_choice="required"` nhưng lại không cung cấp bất kỳ công cụ nào trong đối số `tools` của Agent, gây crash lỗi API.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/2_lab2.ipynb#L286-476)
- Purpose - mục đích: Lập trình hệ thống SDR ảo viết, chọn lọc và gửi email điều phối bằng Code.
- Key logic - logic chính:
  - Dòng 308: Khởi tạo 3 sales agents với 3 instructions phong cách khác nhau.
  - Dòng 335: Chạy song song 3 agent qua `asyncio.gather` để lấy 3 bản nháp email thô.
  - Dòng 407: Định nghĩa `@function_tool` cho `send_email_tool`.
  - Dòng 449: Thiết lập `require_tool = ModelSettings(tool_choice="required")` và cấu hình cho `Sales Sender` agent.
  - Dòng 462: Kích hoạt quy trình lựa chọn email và thực thi gửi mail.
- Important lines / functions:
  - `asyncio.gather(...)` (Dòng 335)
  - `ModelSettings(tool_choice="required")` (Dòng 449)
  - `tools=[send_email_tool]` (Dòng 451)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Khởi tạo 3 Agent viết email thô
  sales_agent1 = Agent(name="Professional Sales Agent", instructions=instructions1, model=MODEL_NAME)
  sales_agent2 = Agent(name="Humorous Sales Agent", instructions=instructions2, model=MODEL_NAME)
  sales_agent3 = Agent(name="Executive Sales Agent", instructions=instructions3, model=MODEL_NAME)
  
  # Kích hoạt chạy song song 3 Agent bằng asyncio.gather để lấy 3 bản nháp email thô
  with trace("Parallel cold emails"):
      results = await asyncio.gather(
          Runner.run(sales_agent1, message),
          Runner.run(sales_agent2, message),
          Runner.run(sales_agent3, message),
      )
  # Lấy câu trả lời cuối cùng từ 3 đối tượng result
  outputs = [result.final_output for result in results]
  
  # Định nghĩa công cụ gửi thư và bọc trong decorator
  @function_tool
  def send_email_tool(subject: str, text_body: str, html_body: str) -> str:
      """ Send out an email with the given subject and body to all sales prospects """
      send_message(subject, text_body, html_body)
      return "Email sent successfully"
      
  # Ép buộc Agent phải gọi công cụ này
  require_tool = ModelSettings(tool_choice="required")
  sales_sender = Agent(
      name="Sales Sender", 
      instructions=decision, 
      model=MODEL_NAME, 
      tools=[send_email_tool], 
      model_settings=require_tool
  )
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Chạy song song qua `asyncio.gather`
  - Pros: Tiết kiệm thời gian chạy đáng kể (giảm độ trễ hệ thống xuống bằng thời gian chạy của agent lâu nhất).
  - Cons: Có thể chạm ngưỡng rate limits (giới hạn cuộc gọi) của API nhà cung cấp nhanh hơn.
  - When to choose: Thích hợp khi các tác vụ độc lập và cần lấy kết quả nhanh.
- Option: Chạy tuần tự (sequential)
  - Pros: An toàn về mặt rate limits, dễ debug từng bước.
  - Cons: Độ trễ lớn, người dùng phải chờ đợi lâu.
  - When to choose: Khi các tác vụ phụ thuộc dữ liệu của nhau hoặc khi tài nguyên rate limits bị hạn chế.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Agent chọn email viết tin nhắn giải thích thay vì gọi tool gửi đi.
  - Root cause: LLM lờ đi instructions do suy luận kém hoặc do prompt chưa đủ mạnh.
  - Fix / prevention: Sử dụng `ModelSettings(tool_choice="required")` để ép buộc mô hình bắt buộc gọi công cụ.

## 11. Knowledge Extension - Kiến thức mở rộng
- Thuộc tính `tool_choice` có thể nhận các giá trị: `"none"` (không gọi tool), `"auto"` (mô hình tự quyết định), `"required"` (bắt buộc gọi ít nhất một tool), hoặc chỉ định đích danh một tool cụ thể qua đối tượng dict dạng `{"type": "function", "function": {"name": "my_tool"}}`.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Dùng `asyncio.gather` để chạy song song nhiều Runner.run.
2. Nối (smush) kết quả bằng cách trích xuất `.final_output`.
3. `tool_choice="required"` bắt buộc Agent phải gọi công cụ.
4. Schema của tool được tự động sinh và kiểm tra qua `.params_json_schema`.
5. Kết quả của tool được Runner chuyển lại làm ngữ cảnh cho LLM.

### Self-check questions
1. Làm thế nào để cấu hình bắt buộc Agent phải sử dụng một công cụ cụ thể?
2. Tại sao việc chạy song song các Agent viết nháp lại quan trọng cho trải nghiệm người dùng?
3. Trình bày cách lấy JSON schema của một tool đã tạo bằng `@function_tool`?

### Flashcards
- Q: Tác dụng của `as_tool` trên một đối tượng Agent?
  - A: Chuyển đổi Agent đó thành một công cụ để Agent khác có thể gọi.
- Q: Làm thế nào để truy cập tham số schema của tool?
  - A: Gọi thuộc tính `tool_name.params_json_schema`.

### Interview Q&A nếu phù hợp
- Q: Nếu 1 trong 3 agent chạy song song qua `asyncio.gather` bị crash, chuyện gì sẽ xảy ra? Cách xử lý?
  - A: Theo mặc định, nếu một tác vụ bị lỗi, `asyncio.gather` sẽ ném ra exception ngay lập tức và hủy bỏ việc chờ các tác vụ khác. Để tránh việc này làm sập toàn bộ quy trình, ta có thể truyền đối số `return_exceptions=True` vào gather. Khi đó, gather sẽ trả về danh sách kết quả chứa cả đối tượng Exception của tác vụ bị lỗi, giúp ta kiểm tra và xử lý lỗi riêng biệt mà không ảnh hưởng tới các tác vụ thành công khác.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 42. Day 2 - Orchestrate Agents as Tools with a Sales Manager Agent

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`42. Day 2 - Orchestrate Agents as Tools with a Sales Manager Agent.txt`)
- Slide: Đã dùng (`FINAL Agents W2D2.pdf` - Trang 3)
- Code: Đã dùng (`2_lab2.ipynb` - Part 3a: lines 488 đến 607)
- Summary lịch sử: Đã dùng (`day1_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các ví dụ về chuyển đổi Agent thành công cụ và luồng trả quyền điều khiển về Manager Agent khớp hoàn toàn giữa slide và thực hành trong notebook.

## 2. Executive Summary - Tóm tắt cốt lõi
- "Agents as Tools" (Agent đóng vai trò công cụ) là phương pháp điều phối bằng LLM đơn giản nhất, trong đó Agent cha gọi Agent con thông qua một tool call.
- Để chuyển đổi một Agent con thành một công cụ, ta gọi phương thức `agent.as_tool(tool_name="...", tool_description="...")`.
- Phương thức `as_tool` tự động sinh mã nguồn wrapper (bao bọc) cục bộ; khi tool được gọi, nó lấy dữ liệu tham số đầu vào làm user prompt và kích hoạt một cuộc gọi `Runner.run` ngầm đến Agent con.
- Sau khi Agent con hoàn thành nhiệm vụ, kết quả đầu ra được gửi ngược lại (control passes back) làm kết quả của tool cho Agent cha (luồng A -> B -> A).
- Thiết lập Agent cha là `Sales Manager` có nhiệm vụ điều phối (Planner Agent), được cung cấp 4 công cụ (3 tools soạn thư và 1 tool gửi thư).
- Lập trình viên chỉ cần chạy 1 cuộc gọi `Runner.run(sales_manager, task)` duy nhất. Nhiệm vụ (task) được mô tả bằng ngôn ngữ tự nhiên (tiếng Anh) hướng dẫn các bước lập kế hoạch.
- Trực quan hóa cấu trúc liên kết và luồng chạy bằng cách gọi `draw_graph(sales_manager)`.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ cơ chế hoạt động của mô hình "Agents as Tools".
  - Nắm vững luồng đi của quyền kiểm soát (passes control back).
- Practical goals - mục tiêu thực hành:
  - Thực hành chuyển đổi Agent thành công cụ bằng `as_tool()`.
  - Cấu hình Agent Planner điều phối quy trình bằng tiếng Anh.
  - Trực quan hóa đồ thị agent.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao "Agents as Tools" lại ít voodoo và dễ kiểm soát lỗi hơn so với Handoffs.

## 4. Previous Context - Liên hệ với bài trước
- Thay thế quy trình điều phối bằng code Python ở bài 41 bằng việc chuyển giao toàn bộ quyền lập kế hoạch và điều phối cho LLM thông qua cơ chế gọi Tool.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: agent.as_tool()
  - Meaning - nghĩa: Phương thức của đối tượng Agent trong SDK để đóng gói chính nó thành một đối tượng công cụ tương thích với Agent khác.
  - Why it matters - vì sao quan trọng: Giúp tích hợp Agent con vào danh sách công cụ của Agent cha cực kỳ nhanh gọn mà không cần viết wrapper thủ công.
  - Relationship - liên hệ với khái niệm khác: Trích xuất tham số đầu vào của tool làm prompt gửi cho Agent con.
- Term - thuật ngữ: Planner Agent (Agent lập kế hoạch)
  - Meaning - nghĩa: Tác nhân đóng vai trò quản lý/điều phối trung tâm, chịu trách nhiệm nhận mục tiêu lớn từ user, tự chia nhỏ thành các bước và gọi các công cụ/agent chuyên gia để thực hiện.
  - Why it matters - vì sao quan trọng: Cốt lõi của hệ thống Agent tự trị cao.
  - Relationship - liên hệ với khái niệm khác: Đại diện bằng `Sales Manager` agent.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng dữ liệu của mô hình Agents as Tools:
1. Input: Sales Manager agent nhận nhiệm vụ lớn bằng tiếng Anh.
2. Processing steps:
   - Sales Manager phân tích nhiệm vụ -> quyết định gọi tool `sales_email_writer_1`.
   - Runner kích hoạt `sales_email_writer_1` tool call -> tự động chạy ngầm `Runner.run(sales_agent1, prompt)`.
   - `sales_agent1` trả về email nháp 1 -> gửi lại làm kết quả của tool cho Sales Manager.
   - Sales Manager nhận nháp 1 -> tiếp tục gọi tool `sales_email_writer_2` và `sales_email_writer_3` tương tự.
   - Sales Manager tập hợp cả 3 kết quả trả về, dùng suy luận để chọn email tốt nhất.
   - Sales Manager gọi tool `send_email_tool` với nội dung email đã chọn.
   - Runner chạy `send_email_tool` và gửi thư thực tế.
3. Output: Email được gửi đi và Sales Manager trả về thông báo hoàn thành nhiệm vụ.
4. Control flow / data flow: Luồng kiểm soát hai chiều (A -> B -> A), Manager luôn giữ quyền điều khiển tối cao.
5. Decision points: Manager tự quyết định thời điểm gọi từng tool con dựa trên instructions và tiến độ hoàn thành các bước của task.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: agent.as_tool
  - Purpose - mục đích: Chuyển đổi Agent thành công cụ.
  - When to use - dùng khi nào: Khi thiết kế kiến trúc phân cấp Manager - Employee.
  - Trade-off - đánh đổi: Cần cung cấp mô tả description công cụ cực kỳ chi tiết để Manager biết khi nào cần gọi.
  - Common mistake - lỗi dễ gặp: Viết description của tool quá chung chung hoặc trùng lặp, khiến Manager gọi nhầm hoặc bỏ qua.
- Technique - kỹ thuật: draw_graph
  - Purpose - mục đích: Vẽ sơ đồ liên kết trực quan giữa các agent và công cụ.
  - When to use - dùng khi nào: Khi debug kiến trúc multi-agent phức tạp.
  - Trade-off - đánh đổi: Đòi hỏi cài đặt thư viện visualization và hiển thị đồ họa.
  - Common mistake - lỗi dễ gặp: Không cấu hình đúng dependencies hiển thị khiến hình ảnh không render được.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/2_lab2.ipynb#L508-595)
- Purpose - mục đích: Đóng gói các SDR Agent thành công cụ, khởi tạo Sales Manager và thực thi Runner.
- Key logic - logic chính:
  - Dòng 515: Gọi `sales_agent1.as_tool(...)` để biến Agent thành công cụ `tool1`.
  - Dòng 540: Nhóm 4 công cụ lại thành một list `tools = [tool1, tool2, tool3, send_email_tool]`.
  - Dòng 574: Tạo `Sales Manager` agent và truyền danh sách tools.
  - Dòng 592: Chạy `Runner.run` một lần duy nhất với Sales Manager trong trace "Sales manager".
- Important lines / functions:
  - `sales_agent.as_tool(tool_name="...", tool_description="...")` (Dòng 515)
  - `draw_graph(sales_manager)` (Dòng 583)
  - `await Runner.run(sales_manager, task)` (Dòng 593)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Chuyển đổi Agent 1 thành một công cụ để Manager gọi
  tool1 = sales_agent1.as_tool(
      tool_name="sales_email_writer_1", 
      tool_description="Use this tool to write a sales email. In the input, just instruct it to write a sales email."
  )
  # Thực hiện tương tự cho Agent 2 và Agent 3
  tool2 = sales_agent2.as_tool(tool_name="sales_email_writer_2", tool_description=description)
  tool3 = sales_agent3.as_tool(tool_name="sales_email_writer_3", tool_description=description)
  
  # Tập hợp danh sách công cụ (gồm 3 agent tools và 1 function tool gửi mail)
  tools = [tool1, tool2, tool3, send_email_tool]
  
  # Tạo Agent Manager điều phối toàn bộ quy trình
  sales_manager = Agent(name="Sales Manager", instructions=instructions, tools=tools, model=MODEL_NAME)
  
  # Vẽ biểu đồ trực quan hóa liên kết của Sales Manager
  draw_graph(sales_manager)
  
  # Thực thi cuộc gọi Runner duy nhất để LLM tự động điều phối theo kịch bản tiếng Anh
  with trace("Sales manager"):
      result = await Runner.run(sales_manager, task)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Lập trình điều phối LLM qua Agents as Tools
  - Pros: Cực kỳ gọn gàng về mặt code Python (không cần viết code rẽ nhánh), cấu trúc phân cấp rõ ràng, quyền kiểm soát luôn trả lại cho Agent cha giúp quản lý lỗi tốt hơn.
  - Cons: Độ tin cậy phụ thuộc hoàn toàn vào khả năng lập kế hoạch của LLM của Agent cha, tốn nhiều lượt gọi LLM liên tiếp dẫn đến tăng đáng kể chi phí token và độ trễ phản hồi.
  - When to choose: Thích hợp cho các bài toán phân tích, nghiên cứu sâu (deep research) cần lập kế hoạch động và không yêu cầu phản hồi tức thời về thời gian.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Sales Manager chỉ gọi 1 hoặc 2 tool viết mail rồi dừng lại đánh giá luôn mà không gọi đủ 3 tool.
  - Root cause: LLM lười biếng hoặc không hiểu rõ yêu cầu cần thu thập đủ 3 bản nháp trước khi chọn.
  - Fix / prevention: Phải nhấn mạnh rõ ràng trong kịch bản task bằng ngôn ngữ tự nhiên: "Do not proceed until all three drafts are ready, one from each tool" (Không tiếp tục cho đến khi cả 3 bản nháp đã sẵn sàng, mỗi bản từ một công cụ).

## 11. Knowledge Extension - Kiến thức mở rộng
- Mô hình "Agents as Tools" thực chất là sự hiện thực hóa của mô hình **ReAct (Reason + Act)** ở cấp độ multi-agent, nơi mô hình chính thực hiện suy nghĩ (Thought), quyết định gọi agent phụ làm công cụ (Action), nhận kết quả (Observation), và lặp lại chu kỳ.

## 12. Study Pack - Gói ôn tập
### Must remember
1. `agent.as_tool()` đóng gói Agent thành công cụ.
2. Quyền điều khiển trong Agents as Tools đi theo luồng khép kín hai chiều (Bàn giao và Thu hồi: A -> B -> A).
3. Cần viết kịch bản hướng dẫn (task) bằng tiếng Anh thật chi tiết và rõ ràng.
4. Trực quan hóa bằng `draw_graph()`.
5. Cần ghi mô tả rõ ràng cho tham số `tool_description` để LLM biết khi nào cần gọi.

### Self-check questions
1. Sự khác nhau về luồng đi của quyền kiểm soát giữa điều phối bằng code và điều phối bằng LLM thông qua tools?
2. Tại sao ta phải viết prompt rất chặt chẽ cho Sales Manager về việc thu thập đủ 3 bản nháp?
3. Phương thức `as_tool` làm gì ở bên dưới hệ thống?

### Flashcards
- Q: Agents as Tools có yêu cầu cấu hình model giống nhau cho cả Agent cha và con không?
  - A: Không. Bạn hoàn toàn có thể dùng model lớn và thông minh (như GPT-4o) cho Agent cha để lập kế hoạch, và các model nhỏ, rẻ (gpt-5.4-mini) cho Agent con soạn thảo để tiết kiệm chi phí.
- Q: Tại sao sơ đồ vẽ bởi `draw_graph(sales_manager)` lại hiển thị 4 nhánh công cụ?
  - A: Vì Sales Manager được truyền danh sách 4 công cụ bao gồm 3 agent tools và 1 function tool gửi email.

### Interview Q&A nếu phù hợp
- Q: Làm thế nào để xử lý nếu một Agent con (Employee Agent) gặp lỗi nghiêm trọng khi đang chạy làm công cụ cho Agent cha (Manager Agent)?
  - A: Khi Agent con gặp lỗi, wrapper của tool sẽ bắt exception đó và trả về thông báo lỗi dạng string cho Agent cha. Agent cha (LLM) sẽ nhận được thông báo lỗi này dưới dạng Observation và có thể tự động quyết định thử lại (retry), gọi một Agent con khác, hoặc báo cáo lại lỗi cho người dùng. Đây chính là điểm mạnh của cơ chế "passes control back".

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 43. Day 2 - Orchestrate Agents with Handoffs in the OpenAI Agents SDK

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`43. Day 2 - Orchestrate Agents with Handoffs in the OpenAI Agents SDK.txt`)
- Slide: Đã dùng (`FINAL Agents W2D2.pdf` - Trang 3)
- Code: Đã dùng (`2_lab2.ipynb` - Part 3b: lines 631 đến 752)
- Summary lịch sử: Đã dùng (`day1_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các mô tả sơ đồ liên kết handoff nét dày một chiều và cách thiết lập tham số handoffs nhất quán giữa slide giới thiệu, transcript và notebook.

## 2. Executive Summary - Tóm tắt cốt lõi
- Handoffs (Bàn giao ngữ cảnh) là phương pháp điều phối bằng LLM thứ hai, trong đó quyền kiểm soát hội thoại được chuyển giao hoàn toàn từ Agent này sang Agent khác (luồng đi một chiều A -> B).
- Khác biệt lớn nhất với Tools: Với Tools, Agent cha thu hồi quyền kiểm soát sau khi Agent con chạy xong (A -> B -> A). Với Handoffs, Agent con sẽ trực tiếp tiếp quản cuộc hội thoại và trả lời user (A -> B).
- Triển khai Handoffs trong SDK bằng cách truyền trực tiếp đối tượng Agent con vào tham số `handoffs` khi khởi tạo: `Agent(..., handoffs=[sales_sender])` (không cần gọi `.as_tool()`).
- Thực tế ở bên dưới hệ thống, SDK tự động sinh ra một công cụ gọi là handoff tool để LLM gọi khi muốn chuyển giao quyền kiểm soát.
- Trên biểu đồ `draw_graph`, liên kết Handoff được biểu diễn bằng nét vẽ dày (thick line) thể hiện đường đi một chiều.
- Cảnh báo kỹ thuật quan trọng: Tên của Agent (`name`) không được phép chứa khoảng trắng (spaces) vì SDK sẽ chuyển đổi nó thành tên hàm Python. Cần đặt tên dạng `sales_sender` thay vì `sales sender` để tránh cảnh báo hoặc lỗi API.
- Handoffs thường kém tin cậy, đôi khi đòi hỏi phải ép buộc sử dụng tool hoặc viết prompt cực kỳ chặt chẽ để kích hoạt chuyển giao đúng thời điểm. Tác giả khuyên dùng Handoffs là phương án lựa chọn sau cùng.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ cơ chế hoạt động của Handoffs.
  - Phân biệt sự khác nhau giữa Tools (hai chiều) và Handoffs (một chiều).
  - Nắm rõ quy tắc đặt tên Agent trong SDK.
- Practical goals - mục tiêu thực hành:
  - Thực hành cấu hình `handoffs` cho Agent.
  - Đọc hiểu sơ đồ biểu diễn Handoff.
  - Khắc phục lỗi/cảnh báo về tên Agent chứa khoảng trắng.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao Handoffs lại kém tin cậy hơn Tools.
  - Tại sao tên Agent bắt buộc phải tuân thủ quy tắc đặt tên biến Python.

## 4. Previous Context - Liên hệ với bài trước
- So sánh trực tiếp với mô hình điều phối bằng LLM qua Tools ở bài 42 để học viên thấy được sự khác biệt trong việc chuyển giao quyền kiểm soát giữa các Agent.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Handoffs (bàn giao)
  - Meaning - nghĩa: Cơ chế chuyển giao ngữ cảnh hội thoại và quyền thực thi từ Agent này sang Agent khác một cách hoàn toàn.
  - Why it matters - vì sao quan trọng: Giúp xây dựng luồng đi dạng chuỗi (pipeline) hoặc chuyển tuyến hỗ trợ khách hàng (routing).
  - Relationship - liên hệ với khái niệm khác: Trích xuất thành một function tool ẩn dưới nền của SDK.
- Term - thuật ngữ: Handoff Tool Name Constraint
  - Meaning - nghĩa: Quy định bắt buộc tên Agent trong tham số `name` không được chứa dấu cách khi làm handoff.
  - Why it matters - vì sao quan trọng: Để SDK có thể tự sinh ra tên hàm Python hợp lệ (ví dụ: `transfer_to_sales_sender`).
  - Relationship - liên hệ với khái niệm khác: Chứa dấu cách sẽ gây ra cảnh báo tự động sửa tên của SDK hoặc crash lỗi biên dịch.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thực thi Handoff của Agent:
1. Input: Sales Manager agent nhận kịch bản nhiệm vụ và danh sách `handoffs=[sales_sender]`.
2. Processing steps:
   - Sales Manager chạy các tool viết email nháp để lấy dữ liệu.
   - Sau khi có đủ nháp, theo instructions: "Handoff to the sales sender to choose and send the best email", Sales Manager quyết định bàn giao.
   - Runner nhận lệnh bàn giao, tự động đóng gói ngữ cảnh hiện tại và chuyển sang gọi `sales_sender`.
   - `sales_sender` tiếp quản cuộc hội thoại, thực hiện bước chọn email tốt nhất và kích hoạt `send_email_tool`.
   - Email được gửi đi.
3. Output: Email được gửi đi thành công và `sales_sender` trả về kết quả cuối cùng.
4. Control flow / data flow: Luồng chuyển tiếp một chiều (Manager -> Sender -> End).
5. Decision points: Sales Manager tự quyết định thời điểm thực hiện handoff dựa trên tiến độ công việc và prompt hướng dẫn.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Agent Handoff Configuration
  - Purpose - mục đích: Chuyển giao quyền thực thi giữa các tác nhân.
  - When to use - dùng khi nào: Phù hợp cho luồng phân loại hỗ trợ khách hàng (từ Agent phân loại chuyển sang Agent chuyên gia hỗ trợ kỹ thuật hoặc Agent thanh toán).
  - Trade-off - đánh đổi: Dễ bị mất dấu vết hoặc đi sai luồng nếu Agent cha quyết định bàn giao sai thời điểm.
  - Common mistake - lỗi dễ gặp: Quên truyền Agent đích vào đối số `handoffs` mà chỉ viết yêu cầu bàn giao trong prompt, khiến LLM không có công cụ để thực hiện việc chuyển giao.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/2_openai/2_lab2.ipynb#L656-699)
- Purpose - mục đích: Lập trình luồng điều phối SDR bằng Handoffs từ Sales Manager sang Sales Sender.
- Key logic - logic chính:
  - Dòng 675: Khai báo danh sách tools viết nháp `tools = [tool1, tool2, tool3]`.
  - Dòng 676: Khai báo danh sách bàn giao `handoffs = [sales_sender]` (không cần `.as_tool()`).
  - Dòng 678: Khởi tạo `sales_manager` truyền cả `tools` và `handoffs`.
  - Dòng 697: Chạy `Runner.run` cho Sales Manager.
- Important lines / functions:
  - `handoffs = [sales_sender]` (Dòng 676)
  - `Agent(..., tools=tools, handoffs=handoffs, ...)` (Dòng 678)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Danh sách các công cụ viết nháp của Manager
  tools = [tool1, tool2, tool3]
  # Danh sách các Agent đích để bàn giao ngữ cảnh (không cần gọi .as_tool())
  handoffs = [sales_sender]
  
  # Khởi tạo Agent Sales Manager có cả tools và handoffs
  sales_manager = Agent(
      name="Sales Manager", 
      instructions=instructions, 
      tools=tools, 
      handoffs=handoffs, 
      model=MODEL_NAME
  )
  
  # Vẽ biểu đồ trực quan hóa liên kết (Handoff sẽ hiển thị bằng nét dày một chiều)
  draw_graph(sales_manager)
  
  # Chạy hệ thống với cuộc gọi duy nhất
  with trace("Sales manager"):
      result = await Runner.run(sales_manager, task)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Handoffs để điều phối
  - Pros: Thích hợp cho luồng nghiệp vụ dạng chuỗi chuyển tiếp hoàn toàn, giúp Agent con trực tiếp làm việc với user mà không bị ràng buộc bởi Agent cha.
  - Cons: Kém ổn định, chứa nhiều prompt ẩn bên dưới của SDK (framework voodoo), khó debug và kiểm soát hơn Tools.
  - When to choose: Các hệ thống chatbot phân tuyến (router) hỗ trợ khách hàng nhiều phòng ban.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Agent không thực hiện bàn giao hoặc báo lỗi warning về tên Agent.
  - Root cause: Đặt tên Agent chứa khoảng trắng (ví dụ: `sales_sender = Agent(name="Sales Sender", ...)`) khiến SDK gặp khó khăn khi sinh ra tên hàm Python cho công cụ handoff ẩn.
  - Symptom: Cơ sở dữ liệu báo lỗi cú pháp hoặc cảnh báo tự động thay đổi tên trong runtime.
  - Fix / prevention: Đổi tên Agent thành dạng không dấu cách, sử dụng gạch dưới (ví dụ: `sales_sender = Agent(name="sales_sender", ...)`).

## 11. Knowledge Extension - Kiến thức mở rộng
- Bản chất Handoffs trong OpenAI Agents SDK được sinh ra bằng cách tạo ra một công cụ ẩn có tên dạng `transfer_to_<agent_name>` với prompt được cấu hình sẵn để hướng dẫn mô hình chuyển giao ngữ cảnh. Điều này lý giải tại sao tên Agent phải tuân thủ định dạng đặt tên hàm của Python (snake_case, không chứa khoảng trắng).

## 12. Study Pack - Gói ôn tập
### Must remember
1. Handoffs bàn giao quyền kiểm soát một chiều (A -> B).
2. Truyền đối tượng Agent trực tiếp vào đối số `handoffs=[...]`.
3. Tên Agent làm handoff không được chứa khoảng trắng.
4. Nét vẽ dày trên `draw_graph` đại diện cho liên kết Handoff.
5. Handoffs thực chất là công cụ ẩn sinh ra bởi SDK.

### Self-check questions
1. Tại sao tên Agent làm handoff có khoảng trắng lại gây ra lỗi hoặc cảnh báo?
2. Sự khác biệt về mặt hiển thị đồ thị của Tools và Handoffs trên `draw_graph`?
3. Khi nào lập trình viên bắt buộc phải chọn Handoffs thay vì Tools?

### Flashcards
- Q: Handoffs có cần trả lại quyền kiểm soát cho Agent cha không?
  - A: Không. Control đi thẳng sang Agent con và Agent con sẽ là tác nhân đưa ra phản hồi cuối cùng cho user hoặc kết thúc tiến trình.
- Q: Tại sao tác giả khuyên hạn chế dùng Handoffs?
  - A: Vì tính bất ổn định và lượng prompt ẩn (voodoo) lớn tích hợp sẵn trong framework dễ gây ra các hành vi sai lệch khó dự đoán.

### Interview Q&A nếu phù hợp
- Q: Làm thế nào để kiểm soát và gỡ lỗi (debug) một tiến trình Handoff bị chạy sai hướng?
  - A: Tôi sẽ truy cập dashboard Tracing (`platform.openai.com/traces`) để xem chi tiết bước LLM quyết định gọi hàm `transfer_to_<agent>`. Qua đó, tôi kiểm tra xem instructions của Agent cha đã đủ rõ ràng về điều kiện bàn giao chưa, hoặc prompt ẩn của framework có bị xung đột với system prompt của tôi hay không để tiến hành điều chỉnh.

## 13. Missing Inputs - Còn thiếu gì
- Không có.
