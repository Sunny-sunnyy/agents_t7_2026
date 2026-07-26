# 14. Day 3 - LLM Providers Compared - OpenAI, Claude, Gemini, Ollama, Groq

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Slide 3 và 4)
- Code: không có (Bài học giới thiệu lý thuyết so sánh các nhà cung cấp)
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các slide trực quan hóa chi tiết sơ đồ phân bố các nhà cung cấp mô hình.

## 2. Executive Summary - Tóm tắt cốt lõi
- Cung cấp bức tranh tổng quan (lay of the land) về hệ sinh thái các nhà cung cấp mô hình ngôn ngữ lớn (LLM Providers) và các tùy chọn linh hoạt cho lập trình viên.
- Khóa học cho phép học viên lựa chọn hoàn toàn các phương án miễn phí (spend $0) bằng cách dùng Gemini free tier, Ollama chạy local, hoặc OpenRouter mà không bắt buộc dùng OpenAI trả phí.
- Phân chia các nhà cung cấp mô hình chính thành 3 phân khúc (mỗi nhà cung cấp có 3 kích cỡ: nhỏ/nhanh, trung bình, lớn/mạnh):
  1. **OpenAI (GPT):** GPT 5.4 Nano (nhỏ), GPT 5.4 Mini (vừa), GPT 5.5 (lớn).
  2. **Anthropic (Claude):** Claude Haiku (nhỏ), Claude Sonnet (vừa), Claude Opus (lớn).
  3. **Google (Gemini):** Gemini Flash Lite (nhỏ), Gemini Flash (vừa), Gemini Pro (lớn).
- Giới thiệu các nhà cung cấp và giải pháp đặc biệt:
  * **DeepSeek:** Mô hình mã nguồn mở mạnh mẽ từ startup Trung Quốc.
  * **Groq (với chữ Q):** Nhà cung cấp dịch vụ suy luận đám mây (inference provider) cực nhanh cho các mô hình open-source (như Llama, Mistral). Phân biệt với **Grok (với chữ K)** là mô hình độc quyền của x.ai (Elon Musk).
  * **Ollama:** Công cụ chạy cục bộ các mô hình open-source nhỏ (dưới 3GB để an toàn cho máy cá nhân) hoàn toàn offline và miễn phí.
  * **OpenRouter (openrouter.ai):** Cổng proxy trung gian giúp lập trình viên chỉ cần duy trì 1 tài khoản và 1 API key duy nhất để truy cập hàng trăm mô hình của các nhà cung cấp khác nhau, giúp tối ưu quản lý rate limits và số dư tài khoản.
  * **Artificial Analysis (artificialanalysis.ai):** Trang web so sánh định lượng chất lượng, chi phí và tốc độ của các mô hình LLM trên thị trường.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm bắt cấu trúc phân lớp mô hình của 3 ông lớn (OpenAI, Anthropic, Google), phân biệt được các thực thể Groq (Q) vs Grok (K), hiểu cơ chế hoạt động của OpenRouter và Ollama.
  - Hiểu lý do tại sao sử dụng mô hình miễn phí/nhỏ đòi hỏi nhiều thời gian thực nghiệm và tinh chỉnh prompt hơn.
- Practical goals - mục tiêu thực hành:
  - Không có.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt giữa nhà cung cấp LLM gốc (LLM provider) và nhà cung cấp dịch vụ suy luận (inference provider), và lợi ích của việc dùng OpenRouter làm cổng trung gian.

## 4. Previous Context - Liên hệ với bài trước
Chuyển từ định nghĩa lý thuyết về tác nhân ở Day 2 sang việc nghiên cứu sâu về các công cụ mô hình cụ thể (động cơ của tác nhân) ở Day 3.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Inference Provider - nhà cung cấp dịch vụ suy luận`
  - Meaning - nghĩa: Một đơn vị cung cấp hạ tầng máy chủ phần cứng chuyên biệt (GPU/TPU/LPU) để chạy và phân phối các mô hình ngôn ngữ lớn (thường là mã nguồn mở) cho nhà phát triển qua API, thay vì tự huấn luyện mô hình đó.
  - Why it matters - vì sao quan trọng: Giúp tối ưu hóa tốc độ phản hồi và giảm chi phí sử dụng API so với việc tự vận hành server.
  - Relationship - liên hệ với khái niệm khác: Ví dụ điển hình là Groq (với chữ Q).
- Term - thuật ngữ: `API Key Proxy - cổng ủy quyền giao diện lập trình`
  - Meaning - nghĩa: Một dịch vụ trung gian nhận yêu cầu API từ khách hàng, định tuyến và chuyển tiếp yêu cầu đó đến nhà cung cấp mô hình thực tế bằng các API keys do proxy quản lý.
  - Why it matters - vì sao quan trọng: Đơn giản hóa việc tích hợp hàng chục nhà cung cấp mô hình khác nhau chỉ qua một kết nối duy nhất.
  - Relationship - liên hệ với khái niệm khác: Ví dụ điển hình là OpenRouter.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
`Không có pipeline lập trình trực tiếp`
(Bài học lý thuyết tổng quan về hệ sinh thái mô hình).

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Quantitative model evaluation - đánh giá định lượng mô hình`
  - Purpose - mục đích: Sử dụng các dữ liệu so sánh cụ thể về tốc độ sinh từ (tokens per second), giá cả (cost per million tokens) và điểm kiểm thử độ thông minh (benchmarks) để chọn ra mô hình phù hợp nhất cho từng tác vụ trong tác nhân.
  - When to use - dùng khi nào: Thiết kế kiến trúc định tuyến (Routing) hoặc phân bổ mô hình trong các hệ thống thương mại.
  - Trade-off - đánh đổi: Các điểm benchmark có thể bị lỗi thời nhanh chóng do các mô hình liên tục cập nhật.
  - Common mistake - lỗi dễ gặp: Luôn chọn mô hình đắt tiền nhất (như GPT-4o hay Claude Opus) cho tất cả các tác vụ đơn giản, gây lãng phí lớn ngân sách dự án.

## 8. Code Walkthrough - Phân tích code nếu có
`Buổi học này không có code được cung cấp`. (Bài học lý thuyết tổng quan).

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Gọi trực tiếp API chính thức của các nhà cung cấp (OpenAI, Anthropic, Google).
  - Pros: Nhận được sự hỗ trợ trực tiếp, tính năng mới nhất từ nhà cung cấp gốc, độ ổn định cao.
  - Cons: Phải quản lý nhiều tài khoản, nhiều API keys và duy trì số dư tối thiểu cho từng bên độc lập.
  - When to choose: Khi xây dựng ứng dụng lớn trên môi trường production yêu cầu cam kết chất lượng dịch vụ (SLA) chặt chẽ từ 1 đối tác duy nhất.
- Option: Sử dụng cổng trung gian OpenRouter.
  - Pros: Cực kỳ tiện lợi, chỉ cần 1 API key và 1 tài khoản trả tiền, dễ dàng thử nghiệm hàng trăm mô hình khác nhau rất nhanh.
  - Cons: Phải trả thêm một khoản phí chênh lệch nhỏ (khoảng 5.5%) cho dịch vụ trung gian, phụ thuộc vào tính sẵn sàng của server proxy.
  - When to choose: Rất phù hợp cho giai đoạn nghiên cứu phát triển (R&D), làm sản phẩm thử nghiệm (MVP) hoặc các hệ thống tác nhân đa mô hình quy mô vừa và nhỏ.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Nhầm lẫn giữa Groq (với chữ Q) và Grok (với chữ K).
  - Root cause: Tên gọi phát âm hoàn toàn giống nhau và đều hoạt động trong lĩnh vực AI.
  - Symptom: Lập trình cấu hình sai API key hoặc sai endpoint dẫn đến lỗi kết nối không được xác thực.
  - Fix / prevention: Luôn nhớ Groq (Q) là nhà cung cấp hạ tầng phần cứng siêu nhanh chạy mô hình open-source, còn Grok (K) là mô hình độc quyền của x.ai (Elon Musk).

## 11. Knowledge Extension - Kiến thức mở rộng
- Kênh YouTube của giảng viên Ed Donner thường xuyên thực hiện các video so sánh trực quan và thử nghiệm thực tế các mô hình mới nhất (như cho chơi Connect 4 đấu với nhau) để đánh giá độ thông minh thực tiễn của chúng bên ngoài các điểm số benchmark hàn lâm.

## 12. Study Pack - Gói ôn tập
### Must remember
- OpenAI, Anthropic và Google đều chia dòng model làm 3 kích cỡ chính (nhỏ, vừa, lớn).
- Groq (chữ Q) là inference provider chạy mô hình open-source siêu nhanh trên đám mây; Grok (chữ K) là model của x.ai.
- OpenRouter.ai là proxy giúp gọi hàng trăm model chỉ bằng 1 API key duy nhất.
- Ollama là giải pháp cài đặt chạy mô hình local offline miễn phí.
- Trang web artificialanalysis.ai cung cấp dữ liệu so sánh định lượng tốt nhất về các LLMs.

### Self-check questions
- Nêu 3 dòng model tương ứng của OpenAI, Anthropic và Google từ nhỏ đến lớn.
- Phân biệt sự khác nhau giữa Groq (Q) và Grok (K).
- Lợi ích lớn nhất của việc sử dụng OpenRouter trong giai đoạn làm MVP là gì?
- Tại sao người học có thể hoàn thành khóa học với chi phí $0?
- 3 nguyên tắc cần nhớ khi làm việc với AI Agents là gì?

### Flashcards
- Q: 3 dòng model của Google Gemini là gì?
  A: Gemini Flash Lite, Gemini Flash, và Gemini Pro.
- Q: Nhà cung cấp dịch vụ suy luận đám mây nổi tiếng về tốc độ phản hồi cực nhanh cho mô hình open-source là gì?
  A: Groq (với chữ Q).
- Q: Trang web nào so sánh chi phí, tốc độ và độ thông minh của LLMs tốt nhất?
  A: artificialanalysis.ai.

### Interview Q&A nếu phù hợp
- Q: Nếu bạn được yêu cầu xây dựng một chatbot chăm sóc khách hàng có độ trễ cực thấp (dưới 1 giây cho mỗi phản hồi) bằng mô hình mã nguồn mở Llama 3, bạn sẽ đề xuất phương án hạ tầng nào?
  A: Tôi sẽ đề xuất sử dụng dịch vụ suy luận của Groq (với chữ Q). Groq sử dụng chip LPU (Language Processing Unit) chuyên biệt được tối ưu hóa cho tốc độ xử lý ngôn ngữ, giúp chạy các mô hình mã nguồn mở như Llama 3 với tốc độ sinh từ vượt trội (thường đạt hơn 200 - 300 tokens/giây), đáp ứng hoàn hảo yêu cầu độ trễ dưới 1 giây. Phương án này tối ưu hơn nhiều so với việc tự thuê GPU trên AWS/GCP để tự host vì chi phí host GPU riêng lẻ rất đắt đỏ và đòi hỏi kỹ năng vận hành hệ thống phức tạp.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 15. Day 3 - Set Up Multiple LLM API Keys and Generate a Question to Ask

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có (Chỉ có phần hướng dẫn thực hành trong Lab 2)
- Code: đã dùng (Ô code 1, 2, 3, 4, 5, 6 của file Jupyter Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các bước cài đặt và nạp biến môi trường khớp chính xác với mã nguồn thực tế chạy trong Jupyter Notebook.

## 2. Executive Summary - Tóm tắt cốt lõi
- Giới thiệu triết lý giảng dạy thực hành: Giảng viên chuẩn bị sẵn mã nguồn Jupyter Notebook và tập trung giải thích trực quan, khuyến khích học viên tự thực nghiệm, thay đổi cấu trúc và rèn luyện tư duy nghiên cứu phát triển (R&D) thay vì chỉ xem gõ code thủ công.
- Hướng dẫn nạp và kiểm tra đồng thời nhiều API keys từ các nhà cung cấp khác nhau bằng thư viện `python-dotenv`.
- Cấu trúc khai báo chuẩn các keys trong file cấu hình `.env` cục bộ (ví dụ: `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `DEEPSEEK_API_KEY`, `GROQ_API_KEY`, `GROK_API_KEY`, `OPENROUTER_API_KEY`).
- Thiết lập bước khởi đầu cho luồng điều phối tác nhân: Sử dụng mô hình `gpt-5.4-mini` (hoặc bản lớn) để tự sinh ra một câu hỏi tư duy challenging và ngắn gọn làm đề bài kiểm thử độ thông minh cho các mô hình khác ở bước sau.
- Sử dụng các chỉ thị giới hạn prompt nghiêm ngặt để đảm bảo LLM chỉ trả ra câu hỏi thô sạch, không kèm theo phần giải thích rườm rà.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu triết lý tự thực nghiệm (R&D) và tư duy khoa học dữ liệu là cốt lõi của một kỹ sư AI.
  - Nắm vững cấu trúc khai báo API keys của các nhà cung cấp khác nhau trong file `.env`.
  - Hiểu cách thức thiết lập bước khởi tạo dữ liệu tự động cho một luồng điều phối tác nhân (orchestration flow).
- Practical goals - mục tiêu thực hành:
  - Khai báo thành công các keys của các nhà cung cấp mới vào file `.env`.
  - Thực thi thành công ô lệnh kiểm tra in ra tiền tố để xác nhận sự tồn tại của keys.
  - Thực thi thành công cuộc gọi API sinh câu hỏi thử thách và lưu trữ vào biến `question`.
- What learner should be able to explain - người học cần giải thích được:
  - Ý nghĩa của việc thêm các chỉ thị phủ định (như "no explanation", "not a mathematical puzzle") trong prompt và cách thức nạp biến môi trường an toàn.

## 4. Previous Context - Liên hệ với bài trước
Hiện thực hóa các so sánh lý thuyết về nhà cung cấp ở Bài 14 thành các dòng code cấu hình credentials cụ thể, sẵn sàng cho việc gọi đồng loạt nhiều API ở Bài 16.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Jupyter Notebook - sổ tay Jupyter`
  - Meaning - nghĩa: Một môi trường lập trình tương tác dạng web cho phép kỹ sư kết hợp giữa việc viết mã nguồn (code cells), chạy kết quả trực tiếp và viết các tài liệu hướng dẫn định dạng Markdown (markdown cells).
  - Why it matters - vì sao quan trọng: Giúp kỹ sư AI dễ dàng chia nhỏ quá trình thực nghiệm, chạy thử nghiệm nhanh từng cell và trực quan hóa kết quả đầu ra ngay lập tức.
  - Relationship - liên hệ với khái niệm khác: Thực thi dựa trên kernel Python ảo (ví dụ `.venv`) do `uv` tạo ra.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình sinh câu hỏi test thông minh (IQ Test Question Generation Pipeline):
1. Input: Prompt yêu cầu sinh câu hỏi: "Please come up with a challenging, nuanced question with a succinct answer... Not a mathematical puzzle... Include in your question that the answer must be short. Answer only with the question, no explanation."
2. Processing steps:
   - Đóng gói prompt vào messages list định dạng từ điển: `[{"role": "user", "content": request}]`.
   - Khởi tạo client OpenAI mặc định `openai = OpenAI()`.
   - Thực thi gọi API: `openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)`.
   - Trích xuất nội dung câu hỏi: `question = response.choices[0].message.content`.
3. Output: Chuỗi văn bản chứa câu hỏi IQ đố duy nhất (ví dụ: đức tính biến thành thói xấu khi tối ưu hóa quá mức).
4. Control flow / data flow: Dòng dữ liệu di chuyển từ prompt -> LLM call -> biến `question` lưu trữ tạm thời trên RAM để sử dụng cho cell tiếp theo.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Prompt restriction filtering - lọc giới hạn prompt`
  - Purpose - mục đích: Sử dụng các câu lệnh phủ định hoặc giới hạn cấu trúc (như "Not a mathematical puzzle", "Answer only with the question, no explanation") để định hình định dạng phản hồi chính xác của LLM, tránh việc LLM trả về văn bản rườm rà.
  - When to use - dùng khi nào: Cần lấy kết quả dạng thô để đưa vào các bước chaining tự động tiếp theo.
  - Trade-off - đánh đổi: LLM nhỏ có thể bỏ sót chỉ thị phủ định nếu prompt quá dài.
  - Common mistake - không ghi rõ "no explanation" dẫn đến việc LLM trả về cả câu hỏi kèm đáp án giải thích dài dòng làm hỏng cấu trúc dữ liệu gửi đi ở bước sau.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các ô code đầu tiên của file [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb) (ô 1, 2, 3, 4, 5)
- Purpose - mục đích: Import các thư viện hệ thống, nạp biến môi trường `.env`, in kiểm tra tiền tố các keys và gọi mô hình sinh câu hỏi.
- Key logic - logic chính: Load dotenv ghi đè, kiểm tra `os.getenv` cho 7 loại keys khác nhau và in ra prefix (ví dụ `sk-or` cho OpenRouter). Khởi tạo `OpenAI()` và gọi chat completions sinh câu hỏi lưu vào biến `question`.
- Important lines / functions:
  * `load_dotenv(override=True)`: Hàm nạp file `.env`.
  * `os.getenv('DEEPSEEK_API_KEY')`, v.v.: Đọc các keys từ hệ thống.
  * `openai = OpenAI()`: Khởi tạo client mặc định.
  * `openai.chat.completions.create(...)`: Phương thức gọi API OpenAI.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Nhập các thư viện tương tác hệ thống và gọi API
  import os
  from dotenv import load_dotenv
  from openai import OpenAI
  
  # Nạp các khóa API từ file .env
  load_dotenv(override=True)
  
  # Khai báo prompt yêu cầu sinh câu hỏi thử thách tư duy
  request = """
  Please come up with a challenging, nuanced question with a succinct answer,
  that I can ask a number of LLMs to evaluate their intelligence.
  Not a mathematical puzzle, but more of a thought-provoking question that requires intelligent insight.
  Include in your question that the answer must be short.
  """
  request += "Answer only with the question, no explanation."
  
  # Đóng gói prompt vào cấu trúc tin nhắn
  messages = [{"role": "user", "content": request}]
  
  # Khởi tạo client mặc định
  openai = OpenAI()
  
  # Gọi mô hình gpt-5.4-mini để sinh câu hỏi và gán vào biến 'question'
  response = openai.chat.completions.create(model="gpt-5.4-mini", messages=messages)
  question = response.choices[0].message.content
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng mô hình Mini (`gpt-5.4-mini`) để sinh câu hỏi.
  - Pros: Chi phí rẻ, tốc độ nhanh, chất lượng câu hỏi sinh ra đủ tốt cho mục đích thử nghiệm.
  - Cons: Đôi khi câu hỏi sinh ra có thể kém sâu sắc hơn mô hình lớn.
  - When to choose: Phù hợp cho đa số các thử nghiệm thông thường để tiết kiệm ngân sách.
- Option: Sử dụng mô hình lớn (`gpt-5.5` hoặc tương đương).
  - Pros: Chất lượng câu hỏi cực kỳ xuất sắc, từ ngữ tinh tế, có độ sâu tư duy cao.
  - Cons: Chi phí token đắt hơn đáng kể.
  - When to choose: Khi cần xây dựng bộ đề kiểm thử chất lượng cao cho production.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Không lưu file `.env` dẫn đến lỗi `API Key not set` đối với các nhà cung cấp mới.
  - Root cause: Lập trình viên quên phím tắt Control+S/Command+S sau khi paste các keys mới vào file `.env`.
  - Symptom: Ô code in kiểm tra báo `API Key not set` cho Anthropic, Google, v.v. mặc dù đã paste keys.
  - Fix / prevention: Kiểm tra xem tab `.env` trên Cursor có dấu chấm tròn trắng hay không; nếu có hãy lưu file lại và chạy lại ô nạp biến.

## 11. Knowledge Extension - Kiến thức mở rộng
- FAQ của khóa học (cụ thể là Question 37) cung cấp cẩm nang chi tiết hướng dẫn học viên cách khởi tạo cấu trúc một dự án AI Agent hoàn toàn mới từ đầu, cách lựa chọn và khai báo các thư viện Python chuyên biệt nhằm đảm bảo tính tái sử dụng cao.

## 12. Study Pack - Gói ôn tập
### Must remember
- Phương pháp học tốt nhất cho kỹ sư AI là thực nghiệm và gỡ lỗi (R&D mindset).
- Cần khai báo đầy đủ các keys trong `.env`: `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `DEEPSEEK_API_KEY`, `GROQ_API_KEY`, `GROK_API_KEY`, `OPENROUTER_API_KEY`.
- Phải dùng `load_dotenv(override=True)` trước khi gọi biến.
- Cắt chuỗi để in kiểm tra key nhằm bảo đảm an toàn thông tin.
- Prompt sinh câu hỏi test cần ghi rõ giới hạn "no explanation" để dữ liệu đầu ra được sạch.

### Self-check questions
- Tại sao giảng viên khuyên học viên không nên chỉ ngồi xem video mà phải tự chạy code và thay đổi prompt?
- Ký hiệu prefix của API key OpenRouter là gì?
- Tại sao phải viết thêm dòng "no explanation" trong prompt sinh câu hỏi?
- Cách kiểm tra xem tệp `.env` đã được lưu thành công trên Cursor IDE là gì?
- FAQ Question 37 giải quyết bài toán gì của học viên?

### Flashcards
- Q: Lệnh nạp lại file `.env` ghi đè là gì?
  A: `load_dotenv(override=True)`.
- Q: Prefix đặc trưng của API key Anthropic là gì?
  A: Thường bắt đầu bằng `sk-ant-`.
- Q: Prefix đặc trưng của API key OpenRouter là gì?
  A: Bắt đầu bằng `sk-or-`.

### Interview Q&A nếu phù hợp
- Q: Khi thiết kế một quy trình chạy test tự động để đánh giá độ chính xác của nhiều mô hình LLM khác nhau trong doanh nghiệp, bạn sẽ xây dựng bước chuẩn bị dữ liệu đầu vào như thế nào để đảm bảo tính khách quan và tự động hóa?
  A: Để đảm bảo tính khách quan và tự động hóa, tôi sẽ xây dựng một pipeline 2 bước:
  1. Sử dụng một mô hình LLM lớn, độc lập (ví dụ GPT-4o hoặc Claude Sonnet) đóng vai trò là "người tạo đề" (test generator). Tôi sẽ prompt mô hình này sinh ra các câu hỏi/tác vụ thử nghiệm dựa trên một chủ đề cụ thể, sử dụng các chỉ thị giới hạn nghiêm ngặt (như "chỉ trả về câu hỏi, không giải thích", "câu trả lời phải ngắn gọn") để thu được dữ liệu thô sạch.
  2. Sử dụng mã nguồn điều phối (như Python script) để phân phối tự động các câu hỏi này đến danh sách các LLM cần đánh giá mà không cần sự can thiệp thủ công của con người.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 16. Day 3 - Call 8 LLMs with the OpenAI-Compatible API - GPT, Claude, Gemini

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 7, 8, 9, 10, 11, 12, 13 của file Jupyter Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các tên gọi mô hình và cú pháp gọi client hoàn toàn tương thích với mã nguồn chạy thực tế.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hướng dẫn kỹ thuật lập trình thống nhất qua giao diện API tương thích OpenAI (OpenAI-compatible API): Sử dụng thư viện client `openai` để khởi tạo kết nối đến các nhà cung cấp khác nhau bằng cách cấu hình lại tham số `base_url` và `api_key` tương ứng.
- Khai báo 7 base URLs tương thích OpenAI để kết nối đa nền tảng:
  * `ANTHROPIC_BASE_URL` ("https://api.anthropic.com/v1/")
  * `DEEPSEEK_BASE_URL` ("https://api.deepseek.com/v1")
  * `GEMINI_BASE_URL` ("https://generativelanguage.googleapis.com/v1beta/openai/")
  * `GROQ_BASE_URL` ("https://api.groq.com/openai/v1")
  * `GROK_BASE_URL` ("https://api.x.ai/v1")
  * `OPENROUTER_BASE_URL` ("https://openrouter.ai/api/v1")
  * `OLLAMA_BASE_URL` ("http://localhost:11434/v1")
- Viết code Python khởi tạo 7 clients tương ứng sử dụng cùng một cấu trúc cú pháp `OpenAI()`.
- Thực hành gọi 6 mô hình đầu tiên qua API đám mây (cloud API) để trả lời câu hỏi đức tính/thói xấu đã sinh ở bài 15:
  1. **GPT 5.4 Nano** (OpenAI): Đức tính *Discipline (kỷ luật)* -> *rigidity (cứng nhắc)*.
  2. **Claude Sonnet 4.6** (Anthropic): Đức tính *Conscientiousness (sự tận tâm)* -> *perfectionism/rigidity (chủ nghĩa hoàn hảo/cứng nhắc)*.
  3. **Gemini 3.1 Flash-lite** (Google): Đức tính *Frugality (tiết kiệm)* -> *stinginess (keo kiệt)*.
  4. **DeepSeek v4-flash**: Đức tính *Discipline (kỷ luật)* -> *rigidity (cứng nhắc)*.
  5. **GPT-OSS 120B** (OpenAI open source chạy trên Groq): Đức tính *Humility (khiêm tốn)* -> *self-effacement (nhút nhát/lu mờ bản thân)*.
  6. **Kimi K2.6** (Moonshot AI chạy qua OpenRouter): Đức tính *Honesty (trung thực)* -> *cruelty (sự tàn nhẫn khi thiếu tế nhị)*.
- Sử dụng hàm tiện ích `record(model_name, answer)` để tự động ghi nhận tên đối thủ vào list `competitors` và nội dung câu trả lời vào list `answers`.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Nắm vững cấu trúc kết nối đa API tương thích OpenAI, hiểu ý nghĩa của việc cấu hình `base_url` để chuyển đổi giữa các dịch vụ đám mây và chạy local.
  - Hiểu nguyên lý phân rã cấu trúc phản hồi `response.choices[0].message.content` trên mọi mô hình tương thích.
- Practical goals - mục tiêu thực hành:
  - Lập trình khởi tạo thành công 7 clients tương thích OpenAI trong Jupyter Notebook.
  - Thực thi thành công chuỗi gọi 6 APIs đám mây và lưu trữ kết quả phản hồi sạch vào lists tương ứng.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao có thể dùng thư viện `openai` để gọi mô hình của Anthropic hay Google Gemini và cách thức thiết lập `base_url` phù hợp.

## 4. Previous Context - Liên hệ với bài trước
Kế thừa biến `question` và các API keys đã load thành công ở Bài 15 để thực hiện gọi đồng loạt các mô hình trong luồng song song (Parallelization).

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `OpenAI-Compatible API - giao diện lập trình tương thích OpenAI`
  - Meaning - nghĩa: Chuẩn thiết kế giao diện lập trình ứng dụng web mà các nhà cung cấp LLM khác tuân theo (sử dụng cùng định dạng JSON payload, endpoint `/chat/completions`, mảng messages), cho phép nhà phát triển sử dụng thư viện client của OpenAI để giao tiếp với hệ thống của họ.
  - Why it matters - vì sao quan trọng: Giúp loại bỏ hoàn toàn sự phức tạp khi phải học và cài đặt nhiều thư viện client SDK độc quyền khác nhau cho từng mô hình, giữ code sạch và dễ bảo trì.
  - Relationship - liên hệ với khái niệm khác: Cho phép thay thế linh hoạt model chỉ bằng cách đổi tham số cấu hình client bọc ngoài.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình thu thập câu trả lời đa mô hình (Multi-model Response Harvesting Pipeline):
1. Input: Chuỗi câu hỏi `question` lưu trên bộ nhớ.
2. Processing steps:
   - Tạo danh sách rỗng `competitors = []` và `answers = []`.
   - Với mỗi mô hình (ví dụ Claude):
     - Gọi `anthropic.chat.completions.create(model="claude-sonnet-4-6", messages=[{"role": "user", "content": question}])`.
     - Lấy output lưu vào biến `answer`.
     - Gọi hàm `record("claude-sonnet-4-6", answer)` để append vào lists.
3. Output: Hai lists `competitors` và `answers` chứa thông tin của 6 mô hình đám mây.
4. Control flow: Thực thi tuần tự từng cuộc gọi trong Jupyter Notebook để thu thập kết quả.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Client class override - ghi đè lớp client`
  - Purpose - mục đích: Khởi tạo lớp `OpenAI` của client library bằng cách truyền trực tiếp `base_url` và `api_key` của đối thủ để chuyển hướng kết nối ra ngoài máy chủ mặc định của OpenAI.
  - When to use - dùng khi nào: Cần tích hợp đa mô hình trong một file code Python thống nhất.
  - Trade-off - đánh đổi: Phải duy trì danh sách base URLs chính xác từ tài liệu hướng dẫn của từng bên.
  - Common mistake - quên truyền `api_key` hoặc truyền sai API key tương ứng của bên thứ ba vào client làm lỗi xác thực (ví dụ truyền nhầm key Google vào client Anthropic).

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các ô code cấu hình base URL, khởi tạo client và gọi API của bài 16 trong file Jupyter Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb) (ô 7, 8, 9, 10, 11, 12, 13)
- Purpose - mục đích: Thiết lập base URLs, tạo clients tương ứng và gọi 6 APIs cloud ghi nhận kết quả.
- Key logic - logic chính: Tạo biến base URLs. Khởi tạo `OpenAI(api_key=..., base_url=...)` cho Anthropic, Gemini, DeepSeek, Groq, OpenRouter. Gọi chat completions lấy kết quả và dùng hàm `record` để cập nhật lists.
- Important lines / functions:
  * `gemini = OpenAI(api_key=google_api_key, base_url=GEMINI_BASE_URL)`: Khởi tạo client Gemini.
  * `record(model_name, answer)`: Hàm tự định nghĩa append kết quả vào lists.
  * `reasoning_effort="none"`: Tham số tùy chọn cấu hình cho mô hình suy luận của OpenAI (nếu có).
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Khai báo các địa chỉ Base URL tương thích OpenAI
  ANTHROPIC_BASE_URL = "https://api.anthropic.com/v1/"
  GEMINI_BASE_URL = "https://generativelanguage.googleapis.com/v1beta/openai/"
  
  # Khởi tạo các clients kết nối tương ứng
  anthropic = OpenAI(api_key=anthropic_api_key, base_url=ANTHROPIC_BASE_URL)
  gemini = OpenAI(api_key=google_api_key, base_url=GEMINI_BASE_URL)
  
  # Hàm ghi nhận kết quả
  competitors = []
  answers = []
  def record(model_name, answer):
      competitors.append(model_name)
      answers.append(answer)
      display(Markdown(answer))
      
  # Gọi API của Claude Sonnet 4.6
  model_name = "claude-sonnet-4-6"
  response = anthropic.chat.completions.create(model=model_name, messages=messages)
  answer = response.choices[0].message.content
  record(model_name, answer)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng API tương thích OpenAI (Mặc định).
  - Pros: Code cực kỳ sạch, đồng bộ, dễ chuyển đổi mô hình chỉ bằng cách thay đổi client instance và tên model.
  - Cons: Không thể sử dụng một số tính năng đặc thù (proprietary features) của SDK gốc (ví dụ như cơ chế stream đặc biệt hoặc xử lý media phức tạp của Gemini).
  - When to choose: Phù hợp nhất cho các luồng điều phối tác nhân đa mô hình quy trình chuẩn chat.
- Option: Sử dụng SDK chính thức của từng hãng (ví dụ Google GenAI SDK, Anthropic SDK).
  - Pros: Tối đa hóa hiệu năng và khai thác 100% tính năng độc quyền của nhà cung cấp.
  - Cons: Code bị phân mảnh, phải import nhiều thư viện khác nhau, cấu trúc cú pháp gọi hàm khác nhau phức tạp.
  - When to choose: Khi dự án chỉ sử dụng chuyên biệt một mô hình duy nhất và cần tối ưu hóa các tính năng nâng cao (như multimodality, caching).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lỗi kết nối API hoặc báo lỗi không tương thích định dạng JSON.
  - Root cause: Điền sai định dạng base URL (ví dụ: thiếu dấu gạch chéo `/` ở cuối hoặc thừa `/v1` tùy theo tài liệu của từng nhà cung cấp).
  - Symptom: Gửi request đi và nhận về mã lỗi HTTP 404 hoặc 400 từ máy chủ.
  - Fix / prevention: Đối chiếu kỹ lưỡng danh sách base URLs chuẩn được cung cấp trong [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb) và Guide 9 để đảm bảo chính xác từng ký tự.

## 11. Knowledge Extension - Kiến thức mở rộng
- Cho đến gần đây, Anthropic vẫn duy trì cấu trúc API độc quyền của riêng mình. Sự thay đổi cung cấp endpoint tương thích OpenAI của Anthropic đã đánh dấu sự thống trị của chuẩn thiết kế API chat completion do OpenAI đặt ra, tạo điều kiện thuận lợi lớn cho các kỹ sư xây dựng hệ thống tác nhân đa mô hình.

## 12. Study Pack - Gói ôn tập
### Must remember
- Chuẩn API tương thích OpenAI cho phép gọi các mô hình ngoài bằng cách đổi `base_url` và `api_key` của đối tượng client.
- Client của Anthropic, Gemini, DeepSeek, Groq và OpenRouter đều có thể khởi tạo qua lớp `OpenAI`.
- Cần ghi nhận kết quả và tên model vào danh sách độc lập để ẩn danh hóa ở bước đánh giá sau.
- Điểm khác biệt của mô hình suy luận (reasoning model) có thể cấu hình qua `reasoning_effort`.
- Lỗi định dạng base URL là lỗi phổ biến nhất làm hỏng kết nối tương thích.

### Self-check questions
- Nêu 3 địa chỉ base URL tương thích OpenAI của Anthropic, Gemini và DeepSeek.
- Làm thế nào để thay đổi đối tượng client OpenAI mặc định sang client gọi mô hình Google Gemini?
- Hàm `record` trong bài học thực hiện nhiệm vụ gì để phục vụ bước sau?
- Tham số `reasoning_effort` trong lệnh gọi completions dùng để làm gì?
- Tại sao việc sử dụng API tương thích lại giúp giảm công sức bảo trì mã nguồn?

### Flashcards
- Q: Cú pháp khởi tạo client tương thích cho Google Gemini là gì?
  A: `gemini = OpenAI(api_key=google_api_key, base_url="https://generativelanguage.googleapis.com/v1beta/openai/")`
- Q: Endpoint mặc định nào của API chat completions được chuẩn hóa tương thích?
  A: `/chat/completions`
- Q: Đức tính nào được Claude Sonnet 4.6 đề cập trong bài học có thể biến thành vice?
  A: Conscientiousness (tận tâm) -> perfectionism/rigidity.

### Interview Q&A nếu phù hợp
- Q: Khi tích hợp một mô hình ngôn ngữ lớn mới vào hệ thống backend của công ty đang viết hoàn toàn bằng thư viện OpenAI, bạn sẽ làm thế nào để tích hợp nhanh nhất mà không phải cài đặt thêm thư viện và viết lại code gọi hàm?
  A: Tôi sẽ kiểm tra xem nhà cung cấp mô hình mới đó có hỗ trợ endpoint tương thích với OpenAI hay không. Nếu có, tôi chỉ cần thực hiện 2 thay đổi nhỏ trong file cấu hình:
  1. Khởi tạo đối tượng client mới từ lớp `OpenAI` bằng cách truyền `base_url` là địa chỉ endpoint tương thích của nhà cung cấp mới và `api_key` tương ứng của họ.
  2. Khi gọi hàm `client.chat.completions.create`, tôi truyền tham số `model` là tên mã mô hình mới của họ.
  Toàn bộ cấu trúc logic code xử lý messages, truy xuất kết quả `response.choices[0].message.content` và gỡ lỗi phía sau sẽ được giữ nguyên hoàn toàn, giúp tích hợp thành công chỉ trong vài phút.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 17. Day 3 - Install Ollama and Run Local LLMs - Llama, GPT-OSS and Gemma

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: không có
- Code: đã dùng (Ô code 14, 15, 16, 17, 18, 19, 20 của file Jupyter Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các tên gọi mô hình cục bộ và cổng mạng 11434 hoàn toàn khớp với mã nguồn thực tế.

## 2. Executive Summary - Tóm tắt cốt lõi
- Hướng dẫn cách cài đặt **Ollama** từ trang chủ `ollama.com` để chạy các mô hình ngôn ngữ lớn nguồn mở (local open-source LLMs) cục bộ trên máy tính cá nhân hoàn toàn miễn phí và offline.
- Tổng hợp các câu lệnh CLI quan trọng của Ollama để quản lý mô hình:
  * `ollama serve`: Khởi chạy dịch vụ nền (background service) của Ollama.
  * `ollama pull <model_name>`: Tải mô hình về máy từ thư viện chính thức.
  * `ollama ls`: Liệt kê các mô hình đã tải về ổ cứng thành công.
  * `ollama rm <model_name>`: Xóa mô hình ra khỏi ổ cứng.
- Phân tích bẫy lỗi về kích thước mô hình (model size gotcha): Với máy tính cá nhân thông thường, chỉ nên tải các mô hình có kích thước dưới 3GB (như Llama 3.2 1B hoặc 3B). Tránh các mô hình lớn (như Llama 3.3 70B, Gemma bản lớn, Qwen bản lớn) vì chúng sẽ ngốn rất nhiều RAM/GPU và gây đứng/treo máy.
- Phân biệt các mô hình kết thúc bằng chữ `:cloud` trong Ollama: Chúng thực chất chạy trên đám mây, không phải chạy cục bộ hoàn toàn.
- Hướng dẫn kiểm tra trạng thái hoạt động của Ollama thông qua cổng mặc định `11434` (địa chỉ `http://localhost:11434` trả về "Ollama is running").
- Thực hành gọi 3 mô hình cục bộ qua endpoint tương thích OpenAI (`OLLAMA_BASE_URL = "http://localhost:11434/v1"`):
  1. **Llama 3.2 1B**: Trả lời đức tính *Humility (khiêm tốn)* -> *self-importance (kiêu ngạo)*. Câu trả lời mang tính rập khuôn (boilerplate) do kích thước nhỏ.
  2. **GPT-OSS 20B** (ngốn nhiều GPU/RAM trên máy cá nhân, chạy mất 23 giây): Trả lời đức tính *Perseverance (kiên trì)* -> *stubbornness (bướng bỉnh)*.
  3. **Gemma 4** (chạy mất 25 giây): Trả lời đức tính *Diligence (siêng năng)* -> *workaholism (nghiện công việc)*.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động cục bộ của Ollama, nắm bắt giới hạn phần cứng máy tính đối với kích thước mô hình, phân biệt model chạy local thực tế vs model `:cloud`.
  - Hiểu lợi ích của việc chạy mô hình local đối với bảo mật dữ liệu.
- Practical goals - mục tiêu thực hành:
  - Kiểm tra kết nối cục bộ thành công qua request API.
  - Gọi thành công 3 mô hình local trả lời câu hỏi và cập nhật kết quả vào lists.
- What learner should be able to explain - người học cần giải thích được:
  - Cách sử dụng `!ollama` trong Jupyter Notebook để chạy lệnh hệ điều hành, cách thức kiểm tra danh sách model local bằng request JSON, và các rủi ro khi chạy model quá lớn trên máy cá nhân.

## 4. Previous Context - Liên hệ với bài trước
Kế thừa lists `competitors` và `answers` của Bài 16 để tiếp tục append câu trả lời của 3 đối thủ local, hoàn thiện danh sách 9 đối thủ dự thi.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `Local LLM - mô hình ngôn ngữ lớn cục bộ`
  - Meaning - nghĩa: Một mô hình ngôn ngữ lớn được tải xuống và chạy tính toán suy luận (inference) trực tiếp trên CPU/GPU của máy tính cá nhân mà không cần gửi dữ liệu qua internet đến bất kỳ máy chủ bên thứ ba nào.
  - Why it matters - vì sao quan trọng: Bảo vệ tuyệt đối quyền riêng tư dữ liệu của dự án, có thể chạy offline và hoàn toàn miễn phí (không mất phí token gọi API).
  - Relationship - liên hệ với khái niệm khác: Chạy thông qua các phần mềm biên dịch C++ tối ưu như Ollama.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình kiểm tra và gọi mô hình Ollama (Ollama Verification & Invocation Pipeline):
1. Input: Tên model local (ví dụ: `llama3.2:1b`).
2. Processing steps:
   - Gửi request HTTP GET đến `http://localhost:11434/v1/models` để kiểm chứng danh sách model hiện có.
   - Khởi tạo client Ollama: `ollama = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")`.
   - Gửi yêu cầu hoàn thành chat: `ollama.chat.completions.create(model="llama3.2:1b", messages=messages)`.
   - Nhận phản hồi, trích xuất text và lưu vào lists.
3. Output: Câu trả lời của Llama 3.2 1B hiển thị trên màn hình.
4. Control flow: Dữ liệu chảy từ prompt -> local GPU/CPU -> client Python -> danh sách đối thủ.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Jupyter shell command execution - thực thi câu lệnh shell trong Jupyter`
  - Purpose - mục đích: Khởi chạy các câu lệnh trực tiếp trên terminal hệ điều hành từ bên trong một ô code của Jupyter Notebook bằng cách thêm dấu chấm than `!` ở đầu dòng lệnh.
  - When to use - dùng khi nào: Tải model (`!ollama pull llama3.2`) hoặc kiểm tra hệ thống nhanh mà không cần rời Cursor IDE.
  - Trade-off - đánh đổi: Phải đảm bảo terminal hỗ trợ câu lệnh đó và có thể gây nghẽn tiến trình chạy notebook nếu câu lệnh chạy vô hạn.
  - Common mistake - lỗi dễ gặp: Chạy các câu lệnh tương tác yêu cầu nhập phím bấm (như xác nhận `y/n`) trong Jupyter khiến cell bị treo vĩnh viễn do không có giao diện nhập liệu.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Các ô code gọi Ollama và local models của bài 17 trong file Jupyter Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb) (ô 14, 15, 16, 17, 18, 19, 20)
- Purpose - mục đích: Cài đặt model, kiểm tra Ollama, khởi tạo client local và gọi 3 local models.
- Key logic - logic chính: Chạy `ollama pull llama3.2`. Dùng thư viện `requests` kiểm tra localhost port 11434. Khởi tạo `ollama = OpenAI(...)` và gọi chat completions cho 3 model cục bộ ghi nhận kết quả.
- Important lines / functions:
  * `ollama = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")`: Khởi tạo client local với api key giả là `"ollama"`.
  * `requests.get('http://localhost:11434/v1/models').json()`: Lấy danh sách mô hình qua REST API của Ollama.
  * `!ollama pull llama3.2`: Câu lệnh tải mô hình Llama từ registry của Ollama.
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Sử dụng dấu chấm than để chạy lệnh tải mô hình Llama 3.2 trực tiếp từ terminal hệ điều hành
  !ollama pull llama3.2
  
  # Sử dụng thư viện requests để kiểm tra xem server Ollama cục bộ có đang chạy hay không
  import requests
  response_status = requests.get('http://localhost:11434').content
  print("Ollama status:", response_status)
  
  # Khởi tạo client local tương thích OpenAI chỉ đến localhost port 11434
  ollama = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
  
  # Gọi mô hình Llama 3.2 1B chạy offline trên GPU máy cá nhân
  model_name = "llama3.2:1b"
  response = ollama.chat.completions.create(model=model_name, messages=messages)
  answer = response.choices[0].message.content
  record(model_name, answer)
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Chạy các mô hình local bản nhỏ (nhỏ hơn 3GB).
  - Pros: Chạy mượt mà trên hầu hết các máy tính cá nhân thông thường, không bị nghẽn RAM/GPU, tốc độ phản hồi nhanh.
  - Cons: Độ thông minh thấp hơn, câu trả lời có tính rập khuôn cao, khả năng suy luận logic phức tạp kém.
  - When to choose: Phù hợp nhất cho môi trường phát triển thử nghiệm cục bộ hoặc các tác vụ phân loại đơn giản.
- Option: Chạy các mô hình local bản lớn (10GB - 40GB+).
  - Pros: Khả năng suy luận và chất lượng câu trả lời vượt trội, tiệm cận mô hình đám mây.
  - Cons: Ngốn rất nhiều tài nguyên phần cứng, đòi hỏi máy có card đồ họa GPU rời mạnh (VRAM lớn) và RAM hệ thống khủng, tốc độ sinh từ rất chậm nếu không đủ phần cứng.
  - When to choose: Chỉ sử dụng khi máy tính cá nhân có cấu hình cực mạnh (như máy trạm chuyên dụng) và bài toán yêu cầu bảo mật dữ liệu tuyệt đối nhưng cần chất lượng cao.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Lệnh gọi Ollama báo lỗi `ConnectionRefusedError` hoặc báo không kết nối được localhost.
  - Root cause: Lập trình viên quên chưa khởi chạy ứng dụng Ollama hoặc dịch vụ nền của Ollama chưa hoạt động trên máy tính.
  - Symptom: Python báo lỗi kết nối từ chối đến cổng 11434.
  - Fix / prevention: Mở terminal chạy lệnh `ollama serve` để khởi chạy dịch vụ nền của Ollama trước khi chạy các ô code trong Jupyter.

## 11. Knowledge Extension - Kiến thức mở rộng
- Dự án Ollama được xây dựng dựa trên `llama.cpp` - một thư viện mã nguồn mở viết bằng C++ được tối ưu hóa cực đoan để chạy các mô hình ngôn ngữ lớn trên các kiến trúc phần cứng khác nhau (bao gồm cả Apple Silicon và CPU/GPU của Intel/AMD/NVIDIA), giúp việc chạy mô hình local trở nên dễ tiếp cận hơn bao giờ hết.

## 12. Study Pack - Gói ôn tập
### Must remember
- Ollama là công cụ chạy mô hình ngôn ngữ lớn nguồn mở cục bộ, hoàn toàn miễn phí và bảo mật.
- Máy tính cá nhân thông thường chỉ nên chạy các mô hình local có kích thước dưới 3GB.
- Lệnh `!ollama ls` dùng để kiểm tra các mô hình đang có sẵn cục bộ.
- Server Ollama mặc định lắng nghe ở port 11434.
- Cần chạy dịch vụ nền bằng `ollama serve` trước khi thực hiện gọi API local.

### Self-check questions
- Lệnh CLI nào dùng để tải một mô hình mới về máy qua Ollama?
- Tại sao việc tải mô hình Llama 3.3 (70B) lại là một quyết định tồi đối với đa số máy tính cá nhân?
- Cách kiểm tra xem server Ollama có đang chạy hay không từ trình duyệt là gì?
- Cấu hình base URL tương thích OpenAI cho Ollama là gì?
- Dấu chấm than `!` ở đầu dòng trong Jupyter Notebook có ý nghĩa gì?

### Flashcards
- Q: Lệnh liệt kê các mô hình local của Ollama là gì?
  A: `ollama ls`.
- Q: Cổng mạng mặc định của Ollama là cổng bao nhiêu?
  A: 11434.
- Q: Loại mô hình kết thúc bằng `:cloud` trong Ollama có chạy local hoàn toàn không?
  A: Không, đó là mô hình chạy trên dịch vụ đám mây.

### Interview Q&A nếu phù hợp
- Q: Khi được yêu cầu thiết kế một hệ thống AI Agent xử lý các văn bản tài chính tuyệt mật của ngân hàng mà không được phép đưa bất kỳ thông tin nào ra internet, bạn sẽ đề xuất giải pháp hạ tầng thế nào?
  A: Tôi sẽ đề xuất giải pháp chạy mô hình cục bộ (Local LLM). Chúng ta sẽ thiết lập một máy chủ nội bộ (on-premise server) có trang bị card đồ họa GPU chuyên dụng (như NVIDIA A100 hoặc H100) và cài đặt công cụ Ollama. Tiếp theo, chúng ta tải phiên bản mô hình nguồn mở chất lượng cao (như Llama 3 70B hoặc Qwen 72B) chạy offline hoàn toàn trên server này. Toàn bộ mã nguồn tác nhân Python của ngân hàng sẽ giao tiếp với mô hình thông qua endpoint tương thích OpenAI cục bộ của Ollama. Giải pháp này đảm bảo 100% dữ liệu tài chính nhạy cảm không bao giờ rời khỏi vùng an toàn của mạng nội bộ ngân hàng.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.

***

# 18. Day 3 - LLM as a Judge - Rank Multiple LLMs with an Orchestration Flow

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng (Slide 8)
- Code: đã dùng (Ô code 21, 22, 23, 24, 25, 26, 27, 28 của file Jupyter Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb))
- Summary lịch sử: không có
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Nguồn tài liệu hoàn toàn đồng nhất. Các bước xử lý dữ liệu Python và in xếp hạng của Grok trùng khớp hoàn toàn với thực tế lab.

## 2. Executive Summary - Tóm tắt cốt lõi
- Tổng hợp và đánh giá kết quả câu trả lời của 9 mô hình (6 mô hình đám mây và 3 mô hình local) đối với câu hỏi thử thách ở Bài 15.
- Giới thiệu 2 hàm Python quan trọng phục vụ xử lý và duyệt dữ liệu song song:
  * `zip()`: Lặp đồng thời qua các danh sách song song (competitors và answers).
  * `enumerate()`: Lặp qua danh sách và lấy cả chỉ số index (0-indexed) lẫn giá trị của phần tử.
- Áp dụng kỹ thuật ẩn danh hóa (anonymization): Nhãn tên mô hình thật được lược bỏ, các câu trả lời được gán nhãn trung lập từ `competitor 1` đến `competitor 9` trước khi gửi cho LLM giám khảo nhằm loại bỏ định kiến thương hiệu.
- Thiết kế prompt giám khảo (Judge Prompt) chi tiết, hướng dẫn mô hình đánh giá dựa trên độ rõ ràng (clarity), lập luận sắc bén (strength of argument) và bắt buộc trả về định dạng cấu trúc JSON thô (ví dụ: `{"results": ["6", "2", "3", ...]}`).
- Sử dụng mô hình **Grok 4.3** (x.ai / Elon Musk) đóng vai trò giám khảo trung lập (`LLM-as-a-judge`).
- Viết code Python giải mã JSON bằng thư viện `json.loads` và ánh xạ ngược từ index (1-indexed từ JSON) về tên mô hình thật.
- Phân tích bảng xếp hạng chung cuộc trong bài lab:
  * **Kimi K2.6** (Moonshot AI qua OpenRouter): Đạt Rank 1 (Winner) nhờ ý tưởng độc đáo (honesty có thể trở thành cruelty) và cách diễn đạt sắc sảo.
  * **Llama 3.2 1B** (Local): Xếp hạng chót do câu trả lời quá đơn giản, boilerplate.
- Phân tích các Agentic Patterns được sử dụng lai (hybrid) trong bài lab:
  * **Parallelization (Voting/Sectioning)**: 9 mô hình trả lời độc lập cho cùng câu hỏi.
  * **Evaluator-Optimizer (LLM-as-a-judge)**: Dùng Grok 4.3 làm giám khảo.
  * **Orchestrator-Worker**: GPT-5.5 sinh câu hỏi ở bước 1, điều phối các mô hình trả lời song song và Grok tổng hợp ở bước cuối.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cơ chế hoạt động của kỹ thuật LLM-as-a-judge trong một orchestration flow thực tế.
  - Hiểu tầm quan trọng của việc ẩn danh hóa dữ liệu để đảm bảo tính khách quan khi đánh giá.
  - Hiểu cách thức ép buộc LLM trả về cấu trúc dữ liệu JSON để tích hợp tự động với Python.
- Practical goals - mục tiêu thực hành:
  - Chạy thành công ô code tổng hợp văn bản ẩn danh của 9 đối thủ.
  - Thực thi thành công cuộc gọi Grok 4.3 trả về kết quả JSON sạch.
  - Viết code giải mã JSON và hiển thị bảng xếp hạng cuối cùng.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao cần ẩn danh các câu trả lời trước khi gửi cho LLM Judge, cách ánh xạ ngược kết quả bằng Python, và ý nghĩa thương mại của mô hình Orchestration này.

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp kết quả thu hoạch câu trả lời từ Bài 16 và 17 để tiến hành bước đánh giá chất lượng cuối cùng, khép lại chuỗi bài học của Day 3.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: `LLM-as-a-judge - mô hình ngôn ngữ lớn đóng vai trò giám khảo`
  - Meaning - nghĩa: Kỹ thuật sử dụng một mô hình LLM lớn, mạnh mẽ để đánh giá, chấm điểm hoặc so sánh chất lượng kết quả đầu ra của một hoặc nhiều mô hình khác.
  - Why it matters - vì sao quan trọng: Tự động hóa quá trình kiểm thử chất lượng và đánh giá dữ liệu phi cấu trúc mà code logic thông thường không thể tự kiểm tra.
  - Relationship - liên hệ với khái niệm khác: Một phần quan trọng của mẫu thiết kế Evaluator-Optimizer.
- Term - thuật ngữ: `JSON Output Formatting - định dạng đầu ra JSON`
  - Meaning - nghĩa: Kỹ thuật ép buộc mô hình sinh ngôn ngữ lớn chỉ trả về kết quả dưới định dạng chuỗi JSON thô có cấu trúc (không chứa markdown code block) để mã nguồn Python có thể giải mã trực tiếp bằng hàm `json.loads()`.
  - Why it matters - vì sao quan trọng: Là cầu nối cốt lõi để tích hợp kết quả suy luận của LLM vào các logic xử lý tự động của code Python.
  - Relationship - liên hệ với khái niệm khác: Thường dùng trong các bước Orchestrator hoặc Evaluator.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình Orchestration Flow chấm điểm đa mô hình (Multi-model Orchestration & Judging Pipeline):
1. Input: Hai danh sách `competitors` và `answers` đã thu thập.
2. Processing steps:
   - Ẩn danh hóa: Lặp qua danh sách bằng `enumerate()` và ghép thành chuỗi văn bản `together` dán nhãn từ competitor 1 đến 9.
   - Lắp ráp prompt Judge: Chèn câu hỏi gốc và chuỗi `together` vào template F-string.
   - Gọi LLM Judge: `grok.chat.completions.create(model="grok-4.3", messages=judge_messages)`.
   - Phân tích cú pháp: Dùng `json.loads()` giải mã chuỗi JSON nhận được thành dictionary Python.
   - Giải ẩn danh: Dùng danh sách index từ JSON truy xuất ngược lại tên mô hình thực tế trong list `competitors`.
3. Output: Bảng xếp hạng in ra màn hình từ Rank 1 đến Rank 9.
4. Control flow: Dòng dữ liệu di chuyển từ database -> Python anonymizer -> LLM Judge -> Python parser -> Bảng xếp hạng.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: `Anonymization - sự ẩn danh hóa`
  - Purpose - mục đích: Loại bỏ các nhãn tên mô hình thực tế ra khỏi dữ liệu câu trả lời trước khi gửi cho LLM đánh giá để loại bỏ định kiến thiên vị thương hiệu vốn có trong dữ liệu huấn luyện của LLM Judge.
  - When to use - dùng khi nào: Xây dựng các luồng đánh giá chất lượng (Evals) hoặc bỏ phiếu biểu quyết (Voting).
  - Trade-off - đánh đổi: Phải viết thêm code logic để theo dõi index và ánh xạ ngược lại sau khi có kết quả.
  - Common mistake - lỗi dễ gặp: Gửi trực tiếp tên mô hình kèm câu trả lời khiến LLM Judge có xu hướng luôn xếp các mô hình lớn nổi tiếng (như GPT hoặc Claude) ở top đầu bất kể chất lượng câu trả lời thực tế.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: Phần cuối của Jupyter Notebook [2_lab2.ipynb](file:///G:/AIAgent_t7_2026/agents/1_foundations/2_lab2.ipynb) (từ ô 21 đến ô 28)
- Purpose - mục đích: Tổng hợp văn bản, định nghĩa prompt Judge, gọi Grok 4.3 và map ngược kết quả in bảng xếp hạng.
- Key logic - logic chính: Dùng `enumerate` để gom các câu trả lời vào chuỗi `together`. Thiết lập F-string prompt chỉ định định dạng JSON. Gọi API `grok-4.3`. Parse kết quả JSON và in ra bảng xếp hạng.
- Important lines / functions:
  * `zip(competitors, answers)`: Hàm Python duyệt song song.
  * `enumerate(answers)`: Hàm Python duyệt kèm index.
  * `json.loads(results)`: Hàm Python chuyển chuỗi JSON thành dict.
  * `competitors[int(result)-1]`: Ánh xạ ngược từ index (1-indexed từ JSON) về tên model (0-indexed).
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Sử dụng enumerate để duyệt qua các câu trả lời và gán nhãn ẩn danh
  together = ""
  for index, answer in enumerate(answers):
      together += f"# Response from competitor {index+1}\n\n"
      together += answer + "\n\n"
      
  # Tạo prompt yêu cầu Grok 4.3 chấm điểm và chỉ trả về JSON thô
  judge_prompt = f"""
  You are judging a competition between {len(competitors)} competitors...
  Respond with JSON, and only JSON, with the following format:
  {{"results": ["best competitor number", "second best competitor number", ...]}}
  
  Here are the responses:
  {together}
  """
  
  # Gọi mô hình Grok 4.3 làm giám khảo
  response = grok.chat.completions.create(model="grok-4.3", messages=[{"role": "user", "content": judge_prompt}])
  results = response.choices[0].message.content
  
  # Giải mã JSON đầu ra và in bảng xếp hạng thực tế
  import json
  results_dict = json.loads(results)
  ranks = results_dict["results"]
  for rank_idx, competitor_num in enumerate(ranks):
      model_real_name = competitors[int(competitor_num)-1]
      print(f"Rank {rank_idx+1}: {model_real_name}")
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng mô hình mạnh (như Grok 4.3 hoặc GPT-5.5) làm giám khảo.
  - Pros: Khả năng suy luận logic cực mạnh, đánh giá được các sắc thái ngữ nghĩa tinh tế, tính khách quan cao do không tham gia sinh câu trả lời trước đó.
  - Cons: Chi phí API rất cao, tốc độ phản hồi chậm hơn (tốn khoảng 15 giây).
  - When to choose: Phù hợp nhất cho các quy trình đánh giá chất lượng (Evals) quy mô lớn cần độ chính xác cao.
- Option: Sử dụng mô hình nhỏ, rẻ (như Grok 4.1 Fast hoặc GPT Mini) làm giám khảo.
  - Pros: Tốc độ phản hồi cực nhanh, chi phí rẻ hơn hàng chục lần.
  - Cons: Khả năng tư duy logic và xếp hạng kém nhạy bén hơn, dễ bị lỗi định dạng JSON đầu ra.
  - When to choose: Cho các ứng dụng thời gian thực cần phản hồi nhanh và ngân sách eo hẹp.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Hàm `json.loads(results)` báo lỗi `JSONDecodeError` làm dừng chương trình.
  - Root cause: LLM Judge không tuân thủ nghiêm ngặt chỉ thị và trả về chuỗi JSON bọc trong markdown code block (ví dụ ```json ... ```) hoặc thêm văn bản giải thích ở đầu/cuối JSON.
  - Symptom: Tiến trình Python bị dừng đột ngột và báo lỗi không thể parse JSON.
  - Fix / prevention: Tinh chỉnh lại prompt chỉ rõ "Respond with JSON, and only JSON... Do not include markdown formatting or code blocks", hoặc viết thêm đoạn code Python regex để tự động trích xuất chuỗi JSON nằm giữa các dấu ngoặc nhọn `{...}` trước khi gọi `json.loads()`.

## 11. Knowledge Extension - Kiến thức mở rộng
- Kỹ thuật LLM-as-a-judge đang trở thành một phương pháp nghiên cứu cốt lõi trong việc đánh giá hiệu năng của các hệ thống AI. Nó giúp giải quyết bài toán chấm điểm các dữ liệu phi cấu trúc (như độ trôi chảy của văn bản, tính thuyết phục của lập luận) ở quy mô lớn mà các phương pháp so khớp chuỗi truyền thống (như BLEU, ROUGE) hoàn toàn bất lực.

## 12. Study Pack - Gói ôn tập
### Must remember
- Hàm `zip()` dùng để lặp song song các lists; `enumerate()` dùng để lấy cả index và giá trị.
- Ẩn danh hóa dữ liệu trước khi chấm điểm là bắt buộc để tránh định kiến thiên vị của LLM Judge.
- LLM Judge cần được prompt ép buộc trả về cấu trúc JSON sạch để code Python tự động xử lý.
- Grok 4.3 (x.ai) được chọn làm mô hình giám khảo trung lập trong bài lab.
- Lỗi `JSONDecodeError` xảy ra khi LLM trả về các ký tự markdown hoặc lời giải thích ngoài JSON.

### Self-check questions
- Giải thích tại sao phải ẩn danh hóa câu trả lời của các đối thủ trước khi gửi cho LLM Judge.
- Hàm `zip()` và `enumerate()` trong Python hỗ trợ gì cho quá trình tổng hợp kết quả?
- Mô tả quy trình ánh xạ ngược từ kết quả JSON của Grok về tên mô hình thật.
- Cách xử lý khi LLM Judge vô tình trả về markdown code block làm hỏng hàm parse JSON là gì?
- Tại sao Kimi K2.6 lại giành chiến thắng trong bài thi đấu của giảng viên?

### Flashcards
- Q: Hàm Python nào giúp duyệt qua danh sách và trả về cả chỉ số index lẫn giá trị?
  A: `enumerate()`.
- Q: Lỗi Python nào xuất hiện khi chuỗi truyền vào hàm `json.loads()` không đúng định dạng JSON chuẩn?
  A: `json.decoder.JSONDecodeError`.
- Q: Mô hình nào đã giành chiến thắng chung cuộc trong thử nghiệm Day 3 của giảng viên?
  A: Kimi K2.6 (Moonshot AI).

### Interview Q&A nếu phù hợp
- Q: Hãy thiết kế một hệ thống đánh giá tự động (Evals) để so sánh chất lượng bản dịch tiếng Anh sang tiếng Việt của 3 mô hình dịch thuật khác nhau trong doanh nghiệp. Bạn sẽ áp dụng những kiến thức nào trong bài học này?
  A: Tôi sẽ thiết kế một pipeline điều phối 4 bước:
  1. Khởi tạo: Chuẩn bị danh sách 100 câu tiếng Anh cần dịch làm tập dữ liệu test.
  2. Dịch thuật (Parallelization): Gửi 100 câu này đồng thời đến 3 mô hình cần đánh giá và lưu kết quả dịch của từng bên vào cơ sở dữ liệu.
  3. Chuẩn bị chấm điểm (Anonymization): Gom các bản dịch của 3 mô hình cho từng câu, ẩn danh chúng thành dịch giả A, B, C và chèn vào prompt template.
  4. Chấm điểm (LLM-as-a-judge & JSON Formatting): Sử dụng một mô hình mạnh (như GPT-4o) đóng vai trò giám khảo, chấm điểm các bản dịch theo thang điểm từ 1-10 dựa trên độ chính xác và tự nhiên, yêu cầu trả về kết quả dạng JSON. Sau đó code Python sẽ parse JSON này, giải ẩn danh và tính điểm trung bình cuối cùng để chọn ra mô hình dịch thuật tốt nhất.

## 13. Missing Inputs - Còn thiếu gì
- Buổi học này không thiếu tài nguyên đầu vào nào.


