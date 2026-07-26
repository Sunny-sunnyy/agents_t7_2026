# 52. Day 5 - Turn Your Deep Research Agent into Python Modules for Deploy

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`52. Day 5 - Turn Your Deep Research Agent into Python Modules for Deploy.txt`)
- Slide: Đã dùng (`FINAL Agents W2D5.pdf` - Trang 2, 3)
- Code: Đã dùng (`deep_research/planner_agent.py`, `deep_research/search_agent.py`, `deep_research/writer_agent.py`, `deep_research/email_agent.py`, `deep_research/research_manager.py`)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`, `day3_summary.md`, `day4_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các tệp mã nguồn Python mô-đun hóa trong thư mục deep_research khớp hoàn toàn với mô tả cấu trúc và logic trong transcript và slide.

## 2. Executive Summary - Tóm tắt cốt lõi
- Chuyển đổi mã nguồn từ Jupyter Notebook (`4_lab4.ipynb`) thành cấu trúc các Python modules (mô-đun) chuyên biệt phục vụ cho việc đóng gói và triển khai ứng dụng.
- Tổ chức mã nguồn dạng mô-đun:
  - 4 mô-đun Agent độc lập chứa system prompts, Pydantic schemas và logic khởi tạo riêng: `planner_agent.py`, `search_agent.py`, `writer_agent.py`, `email_agent.py`.
  - Nạp các cấu hình nhạy cảm và tham số (như `DEFAULT_MODEL_NAME`, `HOW_MANY_SEARCHES`, `USE_EMAIL`) từ file `.env` với cấu hình fallback mặc định để tránh việc hard-code.
- Xây dựng mô-đun điều phối chính `research_manager.py` chứa class `ResearchManager` chịu trách nhiệm chạy tuần tự các hàm Python.
- Ứng dụng cơ chế **Python Generator** sử dụng lệnh rẽ nhánh **yield** trong hàm chạy chính `run()` để sinh ra các status updates trực tiếp. Điều này giúp tích hợp mượt mà với Gradio UI để hiển thị trạng thái chạy của Agent trên giao diện theo thời gian thực (real-time updates).

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu lý do và lợi ích của thiết kế dạng mô-đun (modular design) trong phát triển phần mềm.
  - Nắm vững cơ chế hoạt động của Python generators và từ khóa yield.
- Practical goals - mục tiêu thực hành:
  - Thực hành tái cấu trúc code từ notebook thành các file mô-đun `.py` riêng biệt.
  - Viết generator function trả về các cập nhật trạng thái phục vụ cho giao diện.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao modularization (mô-đun hóa) lại là bước đệm bắt buộc trước khi triển khai (deployment) ứng dụng Agent.

## 4. Previous Context - Liên hệ với bài trước
- Kế thừa toàn bộ logic và prompt của 4 Agent viết ở Day 4 để chuyển đổi thành cấu trúc mô-đun sạch sẽ trên đĩa.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Modular Design (Thiết kế dạng mô-đun)
  - Meaning - nghĩa: Nguyên lý thiết kế phần mềm chia nhỏ hệ thống thành các phần (modules) độc lập, mỗi phần chịu trách nhiệm cho một chức năng riêng biệt.
  - Why it matters - vì sao quan trọng: Giúp mã nguồn dễ bảo trì, tái sử dụng, kiểm thử độc lập và triển khai mượt mà.
  - Relationship - liên hệ với khái niệm khác: Trích xuất 4 agent thành 4 file Python riêng.
- Term - thuật ngữ: Python Generator
  - Meaning - nghĩa: Hàm Python đặc biệt trả về một iterator có thể lặp qua, sinh ra các giá trị tuần tự bằng từ khóa `yield` thay vì kết thúc bằng `return`.
  - Why it matters - vì sao quan trọng: Cho phép truyền phát (stream) dữ liệu trạng thái xử lý trung gian ra bên ngoài mà không cần đợi toàn bộ tiến trình chạy xong.
  - Relationship - liên hệ với khái niệm khác: Hàm `run()` trong `ResearchManager` trả về các status updates cho Gradio.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng xử lý và truyền dữ liệu trong ResearchManager:
1. Nhận yêu cầu -> Khởi chạy hàm generator `run(query)`.
2. Planner Agent chạy -> `yield "Planning searches..."` -> Trả về kế hoạch tìm kiếm.
3. Search Agent chạy song song -> `yield f"Performing searches..."` -> Trả về tóm tắt web.
4. Writer Agent chạy -> `yield "Writing report..."` -> Trả về Markdown report.
5. Email Agent chạy -> `yield "Sending email..."` -> Gọi tool gửi email HTML.
6. Kết thúc tiến trình -> `yield "Finished!"`.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Yield-based UI status streaming
  - Purpose - mục đích: Truyền trạng thái xử lý nội bộ của Agent ra giao diện người dùng theo thời gian thực.
  - When to use - dùng khi nào: Khi lập trình các tác vụ Agent chạy đa bước tốn nhiều thời gian.
  - Trade-off - đánh đổi: Cần cấu trúc các hàm dưới dạng generator và xử lý lặp ở tầng giao diện.
  - Common mistake - lỗi dễ gặp: Quên sử dụng từ khóa `yield` khiến UI bị treo và chỉ hiển thị kết quả cuối cùng sau khi chạy xong toàn bộ.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [deep_research/research_manager.py](file:///G:/AIAgent_t7_2026/agents/2_openai/deep_research/research_manager.py)
- Purpose - mục đích: Lập trình lớp điều phối trung tâm ResearchManager sử dụng generator yield.
- Key logic - logic chính:
  - Dòng 36: Định nghĩa hàm async generator `run(self, query)`.
  - Dòng 40: yield trạng thái bắt đầu và link trace.
  - Dòng 45: yield trạng thái lập kế hoạch.
  - Dòng 51: yield trạng thái tìm kiếm song song.
  - Dòng 58: yield trạng thái viết báo cáo.
  - Dòng 65: yield trạng thái gửi email.
- Important lines / functions:
  - `async def run(self, query: str):` (Dòng 36)
  - `yield status_message` (Dòng 40, 45, 51, 58, 65)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  class ResearchManager:
      # Hàm generator bất đồng bộ để truyền trạng thái trực tiếp ra UI
      async def run(self, query: str):
          # Tạo link trace để hiển thị trên Gradio
          trace_url = f"https://platform.openai.com/traces"
          yield f"Investigation started. You can watch the trace here: {trace_url}"
          
          # Bước 1: Lập kế hoạch tìm kiếm
          yield "Planning searches..."
          plan = await self.plan_searches(query)
          searches = plan.searches
          
          # Bước 2: Thực hiện tìm kiếm song song
          yield f"Performing {len(searches)} searches in parallel..."
          search_results = await self.perform_searches(searches)
          
          # Bước 3: Viết báo cáo tổng hợp
          yield "Writing report..."
          report = await self.write_report(query, search_results)
          
          # Bước 4: Soạn và gửi email
          yield "Sending email..."
          await self.send_email(report)
          
          yield "Finished!"
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Sử dụng Python Generator (yield)
  - Pros: Cho phép UI cập nhật mượt mà tiến độ chạy của Agent, đem lại trải nghiệm người dùng rất tốt.
  - Cons: Code phức tạp hơn, đòi hỏi hàm gọi phải lặp qua generator bằng `async for`.
  - When to choose: Lựa chọn tốt nhất khi xây dựng giao diện UI (Gradio/Streamlit) cho Agent.
- Option: Hàm trả về thông thường (return)
  - Pros: Viết code cực kỳ đơn giản và quen thuộc.
  - Cons: UI sẽ bị treo đơ trong suốt quá trình Agent chạy (vài phút) và chỉ hiển thị kết quả một lượt ở cuối cùng.
  - When to choose: Thích hợp cho các script chạy ngầm (cron/CLI) không có giao diện tương tác trực tiếp với người dùng.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Ứng dụng bị sập do không nạp được các biến môi trường nhạy cảm khi import module.
  - Root cause: Quên gọi `load_dotenv()` trước khi import các file agent modules, khiến các biến như API Key hoặc Model Name bị trống (None).
  - Fix / prevention: Luôn gọi `load_dotenv(override=True)` ngay tại dòng đầu tiên của file chạy chính (như `app.py` hoặc `simple.py`) trước khi thực hiện bất kỳ lệnh import module cục bộ nào khác.

## 11. Knowledge Extension - Kiến thức mở rộng
- Từ khóa `yield from` trong Python có thể được dùng để chuyển tiếp kết quả yield từ một generator con lên generator cha một cách tự động, giúp tối ưu hóa cấu trúc code khi phân cấp các bộ điều phối.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Chuyển Jupyter notebook sang Python modules để dễ đóng gói.
2. Sử dụng `DEFAULT_MODEL_NAME` và `HOW_MANY_SEARCHES` từ `.env`.
3. Python Generator dùng `yield` để stream status updates ra UI.
4. Tránh hard-code API keys và model names trực tiếp trong file code.

### Self-check questions
1. Generator function khác hàm thông thường ở điểm cốt lõi nào?
2. Trình bày quy trình nạp biến môi trường an toàn trong cấu trúc mô-đun?

### Flashcards
- Q: Tác dụng của từ khóa `yield`?
  - A: Trả về một giá trị trung gian cho vòng lặp ngoài và tạm dừng thực thi hàm tại vị trí đó cho đến khi được gọi tiếp.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 53. Day 5 - Build a Gradio UI for Your Deep Research AI Agent

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`53. Day 5 - Build a Gradio UI for Your Deep Research AI Agent.txt`)
- Slide: Đã dùng (`FINAL Agents W2D5.pdf` - Trang 3)
- Code: Đã dùng (`deep_research/simple.py`, `deep_research/app.py`, `deep_research/styles.py`)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`, `day3_summary.md`, `day4_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Cơ chế tích hợp custom CSS thông qua styles.py để nâng cấp thẩm mỹ Gradio UI được mô tả đồng bộ.

## 2. Executive Summary - Tóm tắt cốt lõi
- Xây dựng giao diện đồ họa UI cho ứng dụng Deep Research bằng thư viện **Gradio**.
- Triển khai cơ bản: File `simple.py` định nghĩa giao diện Gradio mặc định (textbox nhập truy vấn, button Investigate, markdown output). Kết nối callback bằng cách lặp qua generator `ResearchManager.run()` để hiển thị trạng thái động.
- Nâng cấp thẩm mỹ giao diện (sizzle UI): Sử dụng năng lực của coding agents (như Claude Code) để viết mã nguồn CSS và HTML tùy biến cao lưu tại file `styles.py` và nạp vào đối tượng UI qua thuộc tính `css` của Gradio.
- Giao diện cao cấp sở hữu: Bảng màu sắc thương hiệu riêng biệt (curated color palette), các hiệu ứng hover mượt mà, bố cục khối vuông sắc cạnh hiện đại (sharp squares layout), hỗ trợ chế độ tối/sáng (dark/light mode) và định dạng in ấn báo cáo sạch sẽ (print view).
- Kiểm thử thực tế các truy vấn từ nghiên cứu kỹ thuật nghiêm túc đến câu hỏi vui nhộn (như "celebrities who don't like cheese" trích xuất Kim Kardashian, Joaquin Phoenix, v.v.).

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách Gradio xử lý generator callback để cập nhật giao diện thời gian thực.
  - Nắm vững tầm quan trọng của thẩm mỹ giao diện (UI aesthetics) trong ứng dụng Agent.
- Practical goals - mục tiêu thực hành:
  - Thực hành lập trình giao diện Gradio cơ bản.
  - Tích hợp CSS tùy biến qua styles.py.
  - Chạy thử nghiệm Gradio cục bộ.
- What learner should be able to explain - người học cần giải thích được:
  - Làm thế nào để tích hợp generator yield vào Gradio callback để hiển thị tiến độ chạy của Agent.

## 4. Previous Context - Liên hệ với bài trước
- Sử dụng class `ResearchManager` viết bằng generator yield ở bài 52 để làm engine xử lý chính đằng sau các tương tác nút bấm trên UI Gradio.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Gradio UI
  - Meaning - nghĩa: Thư viện Python mã nguồn mở giúp nhanh chóng xây dựng giao diện web tương tác cho các mô hình học máy và ứng dụng AI.
  - Why it matters - vì sao quan trọng: Giúp AI Engineer kiểm thử và trình diễn ứng dụng Agent một cách trực quan mà không cần viết code frontend phức tạp (HTML/CSS/JS).
  - Relationship - liên hệ với khái niệm khác: File `simple.py` và `app.py` sử dụng Gradio.
- Term - thuật ngữ: UI Sizzle (Thẩm mỹ giao diện cao cấp)
  - Meaning - nghĩa: Việc thiết kế giao diện sở hữu màu sắc, font chữ, bố cục hiện đại và các vi hiệu ứng (micro-animations) để mang lại trải nghiệm cao cấp cho người dùng.
  - Why it matters - vì sao quan trọng: Cải thiện đáng kể mức độ hài lòng và tính thương mại của sản phẩm AI.
  - Relationship - liên hệ với khái niệm khác: Định nghĩa qua CSS tùy biến trong `styles.py`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Luồng tương tác của Gradio UI:
1. Người dùng nhập câu hỏi vào textbox, nhấn nút "Investigate".
2. Gradio kích hoạt callback `run_callback(query)`.
3. Callback khởi tạo đối tượng `ResearchManager` và lặp qua generator `run(query)` bằng vòng lặp `async for`.
4. Tại mỗi lượt yield:
   - Gradio bắt giá trị text trạng thái (ví dụ: "Planning searches...").
   - Gradio tự động cập nhật text này lên giao diện mà không cần reload trang.
5. Khi tiến trình hoàn thành, báo cáo Markdown cuối cùng được hiển thị đầy đủ trên màn hình.
6. Email báo cáo được gửi ngầm tới hòm thư người dùng.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Gradio Generator Callback Integration
  - Purpose - mục đích: Cập nhật giao diện động theo tiến độ của tác vụ chạy ngầm.
  - When to use - dùng khi nào: Khi kết nối generator function Python với giao diện Gradio.
  - Trade-off - đánh đổi: Giao diện cần được cấu hình đúng để hiển thị giá trị trả về theo chuỗi.
  - Common mistake - lỗi dễ gặp: Quên sử dụng `async` cho hàm callback Gradio khiến ứng dụng bị nghẽn luồng đồng bộ.
- Technique - kỹ thuật: Custom CSS injection in Gradio
  - Purpose - mục đích: Vượt qua giao diện mặc định nhàm chán của Gradio để thiết lập giao diện thương hiệu riêng.
  - When to use - dùng khi nào: Khi muốn sản phẩm Agent trông premium và chuyên nghiệp.
  - Trade-off - đánh đổi: Đòi hỏi kiến thức viết CSS hoặc phải nhờ cậy coding agents tối ưu hóa.
  - Common mistake - lỗi dễ gặp: Định nghĩa sai selectors class của Gradio khiến CSS không thể đè lên giao diện mặc định.

## 8. Code Walkthrough - Phân tích code nếu có
- File / block: [deep_research/app.py](file:///G:/AIAgent_t7_2026/agents/2_openai/deep_research/app.py) và [deep_research/styles.py](file:///G:/AIAgent_t7_2026/agents/2_openai/deep_research/styles.py)
- Purpose - mục đích: Lập trình giao diện Gradio cao cấp tích hợp CSS stylesheet.
- Key logic - logic chính:
  - Dòng 22: Import các chuỗi CSS tùy biến từ `styles.py`.
  - Dòng 29: Hàm `run_callback` lặp qua generator và tích lũy trạng thái để hiển thị.
  - Dòng 44: Dựng khối giao diện `gr.Blocks(css=CSS_STYLES)`.
  - Dòng 54: Liên kết sự kiện click button Investigate với hàm callback.
- Important lines / functions:
  - `gr.Blocks(css=CSS_STYLES, theme=gr.themes.Default())` (Dòng 44)
  - `submit_btn.click(fn=run_callback, inputs=query_input, outputs=[status_box, report_markdown])` (Dòng 54)
- Vietnamese inline notes - ghi chú tiếng Việt để giải thích snippet:
  ```python
  # Hàm callback xử lý sự kiện nhấn nút trên UI
  async def run_callback(query):
      manager = ResearchManager()
      status_log = ""
      # Lặp qua generator để lấy từng cập nhật trạng thái động
      async for status in manager.run(query):
          status_log += status + "\n"
          # Cập nhật liên tục lên status box trên UI
          yield status_log, ""
          
      # Lấy báo cáo cuối cùng hiển thị dạng Markdown
      report = manager.last_report
      yield status_log, report
      
  # Tạo khối giao diện Gradio và nhúng CSS tùy biến từ styles.py
  with gr.Blocks(css=styles.CSS, theme=gr.themes.Default()) as demo:
      gr.HTML(styles.HEADER)  # Nhúng header HTML trang trí
      query_input = gr.Textbox(label="Enter your query")
      status_box = gr.Textbox(label="Status Log", interactive=False)
      report_markdown = gr.Markdown()
      
      # Liên kết sự kiện nhấn nút
      submit_btn.click(
          fn=run_callback, 
          inputs=query_input, 
          outputs=[status_box, report_markdown]
      )
  ```

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Giao diện Gradio tùy biến bằng CSS (app.py)
  - Pros: Giao diện cực kỳ đẹp mắt, chuyên nghiệp, mang màu sắc riêng biệt giúp tăng giá trị sản phẩm.
  - Cons: Đòi hỏi viết thêm file styles.py chứa hàng trăm dòng CSS/HTML.
  - When to choose: Giai đoạn hoàn thiện sản phẩm trình diễn (demo) cho khách hàng hoặc sếp.
- Option: Giao diện Gradio mặc định (simple.py)
  - Pros: Viết code cực nhanh, chỉ cần khoảng 15-20 dòng code Python là có ngay giao diện chạy được.
  - Cons: Trông thô sơ, mang đậm dấu ấn mặc định của Gradio, thiếu sự cuốn hút trực quan.
  - When to choose: Giai đoạn debug tính năng cơ bản ban đầu (development).

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Bố cục giao diện bị vỡ hoặc các nút bấm không nhận CSS.
  - Root cause: Gradio thay đổi các class tên CSS mặc định ở các phiên bản thư viện mới.
  - Fix / prevention: Sử dụng các selectors CSS chung hoặc nhờ coding agent cập nhật lại các selector cụ thể tương thích với phiên bản Gradio hiện tại đang cài đặt.

## 11. Knowledge Extension - Kiến thức mở rộng
- Gradio hỗ trợ chế độ tự động reload giao diện (hot reload) khi chạy qua lệnh `gradio app.py` trong terminal, giúp việc chỉnh sửa CSS và HTML hiển thị trực quan ngay lập tức mà không cần khởi động lại tiến trình Python.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Gradio dùng để dựng UI nhanh cho mô hình AI bằng Python.
2. Callback lặp generator qua `async for` để cập nhật UI không cần reload.
3. Nhúng CSS tùy biến qua tham số `css` trong `gr.Blocks`.
4. File `styles.py` chứa định dạng giao diện cao cấp.

### Self-check questions
1. Làm thế nào để Gradio cập nhật nội dung Textbox liên tục theo từng lượt yield của generator?
2. Cách cấu hình để ứng dụng Gradio hỗ trợ hiển thị đẹp mắt ở cả giao diện Print?

### Flashcards
- Q: Hàm dùng để khởi chạy web server Gradio?
  - A: `demo.launch()`.

## 13. Missing Inputs - Còn thiếu gì
- Không có.

---

# 54. Day 5 - Deploy Your Deep Research Gradio App to Hugging Face Spaces

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: Đã dùng (`54. Day 5 - Deploy Your Deep Research Gradio App to Hugging Face Spaces.txt`)
- Slide: Đã dùng (`FINAL Agents W2D5.pdf` - Trang 3, 4)
- Code: Đã dùng (`deep_research/app.py`, cấu hình settings trên Spaces)
- Summary lịch sử: Đã dùng (`day1_summary.md`, `day2_summary.md`, `day3_summary.md`, `day4_summary.md`)
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các quy trình deploy Gradio CLI lên Hugging Face và hạn chế bảo mật SMTP được đồng bộ chi tiết.

## 2. Executive Summary - Tóm tắt cốt lõi
- Triển khai ứng dụng Deep Research Gradio lên môi trường cloud miễn phí của **Hugging Face Spaces**.
- Quy trình triển khai:
  1. Đăng nhập Hugging Face qua CLI: `uvx huggingface_hub login` (hoặc `huggingface-cli login`).
  2. Chạy lệnh deploy tự động của Gradio: `gradio deploy` (hoặc `uv run gradio deploy`). Cung cấp thông tin tên Space, main file (`app.py`), và chọn gói hardware miễn phí.
  3. Khai báo các biến cấu hình bảo mật (secrets) trên giao diện Spaces (Settings -> Variables and Secrets): `OPENAI_API_KEY`, `USE_EMAIL=False` (hoặc `True`), `PUSHOVER_USER`, `PUSHOVER_TOKEN`.
  4. restart space để nạp lại biến môi trường.
- **Hạn chế mạng quan trọng**: Hugging Face Spaces chặn hoàn toàn các kết nối SMTP trực tiếp ra ngoài để ngăn chặn spam. Do đó, khi deploy lên Spaces phải thiết lập `USE_EMAIL=False` để fallback sang Pushover notification, hoặc chuyển sang dùng nhà cung cấp chuyên nghiệp (SendGrid/Resend) đã xác thực DNS domain.
- **Phân tích 3 Thử thách lớn (Big Challenges) để mở rộng hệ thống**:
  1. **Clarifying Questions (Câu hỏi làm rõ)**: Agent hỏi 3 câu hỏi làm rõ trước khi Planner lên kế hoạch, người dùng nhập câu trả lời trên UI và gửi đi.
  2. **Clarification-aware Searches (Tìm kiếm tích hợp)**: Cải tiến prompt để Planner và Search tích hợp các câu trả lời làm rõ này.
  3. **LLM Orchestration via Agents as Tools (Điều phối bằng LLM)**: Chuyển đổi sang sử dụng Manager Agent điều phối bằng LLM thông qua Tools/Handoffs để tự trị quyết định số lượt tìm kiếm động.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu rõ quy trình đóng gói và deploy ứng dụng Gradio lên Hugging Face Spaces.
  - Nắm vững cơ chế an toàn mạng (SMTP block) của Spaces.
- Practical goals - mục tiêu thực hành:
  - Thực hành deploy Gradio qua CLI.
  - Cấu hình secrets trên giao diện quản trị Spaces.
  - Thực hiện kiểm thử toàn bộ luồng chạy trên cloud.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao Hugging Face lại chặn SMTP cá nhân và cách khắc phục.
  - Phân tích lợi ích của việc thêm bước câu hỏi làm rõ.

## 4. Previous Context - Liên hệ với bài trước
- Đưa ứng dụng chạy cục bộ viết ở bài 53 lên internet chạy thực tế trên hạ tầng Hugging Face cloud.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Hugging Face Spaces
  - Meaning - nghĩa: Dịch vụ lưu trữ đám mây của Hugging Face cho phép người dùng dễ dàng deploy và chia sẻ các ứng dụng web học máy (Gradio, Streamlit) miễn phí.
  - Why it matters - vì sao quan trọng: Giúp đưa sản phẩm AI tiếp cận người dùng trên toàn thế giới mà không tốn chi phí thuê máy chủ.
  - Relationship - liên hệ với khái niệm khác: Deploy qua lệnh `gradio deploy`.
- Term - thuật ngữ: Cloud Port Block (Chặn cổng cloud)
  - Meaning - nghĩa: Chính sách an ninh mạng của các nhà cung cấp cloud (như Hugging Face) chặn các cổng mạng gửi thư (như cổng 587 hoặc 25) để tránh việc máy chủ bị lợi dụng để phát tán thư rác.
  - Why it matters - vì sao quan trọng: Giải thích tại sao SMTP cá nhân bị sập khi đưa lên cloud.
  - Relationship - liên hệ với khái niệm khác: Bắt buộc chuyển sang dùng API Pushover hoặc Resend/SendGrid.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình triển khai và thực thi trên Hugging Face Spaces:
1. Lập trình viên chạy lệnh deploy -> Gradio đẩy mã nguồn lên kho chứa Spaces.
2. Spaces tự động build Docker container chạy ứng dụng Gradio.
3. Lập trình viên truy cập Settings -> Add Secrets: `OPENAI_API_KEY`, `USE_EMAIL=False`, `PUSHOVER_USER`, `PUSHOVER_TOKEN`.
4. restart Space -> Ứng dụng hoạt động trực tuyến.
5. User truy cập URL công khai, nhập query -> Planner lập kế hoạch -> Tìm kiếm song song -> Viết báo cáo Markdown -> Gửi notification về điện thoại qua Pushover.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: CLI-based Gradio Deployment
  - Purpose - mục đích: Triển khai ứng dụng lên internet chỉ bằng một dòng lệnh terminal.
  - When to use - dùng khi nào: Khi muốn đưa Gradio app lên Hugging Face Spaces nhanh chóng.
  - Trade-off - đánh đổi: Gradio tự động quản lý repository Git trên Hugging Face, lập trình viên ít can thiệp cấu hình server.
  - Common mistake - lỗi dễ gặp: Quên cài đặt file `requirements.txt` đầy đủ các thư viện phụ thuộc (như `openai-agents`, `pydantic`), khiến build container bị thất bại trên Spaces.

## 8. Code Walkthrough - Phân tích code nếu có
Mã nguồn deploy CLI và cấu hình secrets trên Hugging Face.
- **Key logic**:
  - Sử dụng lệnh `gradio deploy` để đẩy code.
  - Cài đặt các biến secrets để bảo vệ API keys.
- **Important lines / functions**:
  - `gradio deploy` (CLI command)
  - `useEmail = False` (Secret configuration)

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Triển khai lên Hugging Face Spaces (Free CPU)
  - Pros: Hoàn toàn miễn phí, thiết lập cực kỳ nhanh qua Gradio CLI, hỗ trợ quản lý secrets bảo mật.
  - Cons: Tài nguyên CPU bị giới hạn, ứng dụng tự động đi vào trạng thái ngủ (sleep) nếu không có lượt truy cập sau một thời gian.
  - When to choose: Thử nghiệm, demo sản phẩm cá nhân hoặc portfolio.
- Option: Triển khai lên server riêng (AWS / GCP / VPS)
  - Pros: Toàn quyền kiểm soát tài nguyên phần cứng, cài đặt được kết nối SMTP không bị chặn, ứng dụng luôn online.
  - Cons: Chi phí duy trì cao, đòi hỏi kiến thức quản trị hệ thống và cấu hình Docker/mạng phức tạp.
  - When to choose: Hệ thống thương mại thực tế của doanh nghiệp.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Ứng dụng chạy trên Spaces bị báo lỗi không gửi được email SMTP.
  - Root cause: Hugging Face Spaces chặn cổng 587 kết nối tới smtp.gmail.com để tránh spam.
  - Fix / prevention: Cấu hình biến môi trường secret `USE_EMAIL=False` trên giao diện Spaces để bắt hệ thống chuyển sang gửi notification qua Pushover API.

## 11. Knowledge Extension - Kiến thức mở rộng
- Giao thức MCP (Model Context Protocol) có thể được ứng dụng để tạo ra một MCP Server tìm kiếm và trích xuất dữ liệu, giúp thay thế hoàn toàn Hosted WebSearchTool của OpenAI, giải quyết bài toán vendor lock-in và giảm chi phí chạy xuống bằng không.

## 12. Study Pack - Gói ôn tập
### Must remember
1. Deploy Gradio lên Hugging Face Spaces bằng lệnh `gradio deploy`.
2. Spaces chặn SMTP cá nhân, phải đổi sang dùng Pushover (`USE_EMAIL=False`).
3. Khai báo API keys trong phần Secrets của Settings trên Spaces.
4. Triển khai bằng LLM Orchestration qua Agents as Tools giúp tăng tính tự trị (autonomy) cho Planner.

### Self-check questions
1. Tại sao không được lưu trực tiếp file `.env` chứa API key lên Hugging Face Spaces?
2. Sự khác nhau giữa Handoffs và Agents-as-tools khi Manager tự điều phối?

### Flashcards
- Q: Lệnh kiểm tra tài khoản Hugging Face hiện tại?
  - A: `huggingface-cli whoami` (hoặc `uvx huggingface_hub whoami`).

## 13. Missing Inputs - Còn thiếu gì
- Không có.
