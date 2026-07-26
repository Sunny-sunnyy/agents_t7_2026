# 117. Day 5 - The Agent Loop Project - Multi-Framework Agent Architecture

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([agent_loop.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/agent_loop.py), [config.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/config.py))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md), [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day3_summary.md), [day4_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day4_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Kiến trúc tích hợp đa framework và điểm khởi chạy trong `agent_loop.py` khớp hoàn hảo giữa tài liệu lý thuyết và mã nguồn.

## 2. Executive Summary - Tóm tắt cốt lõi
- Dự án capstone (dự án khóa học) cuối tuần: Xây dựng một website Arcade trò chơi giáo dục ngôn ngữ chạy local (cục bộ) do một nhóm gồm 5 agent frameworks (Strands, Pydantic AI, MAF, Agno, Mastra) cùng hợp tác xây dựng song song.
- Mô hình kiến trúc: **Nested Loop (Vòng lặp lồng nhau)** gồm một Orchestrator Agent (tác tử điều phối) vòng ngoài quản lý các Inner Loop Agents (tác tử vòng trong).
- Orchestrator Agent được xây dựng bằng Google ADK chịu trách nhiệm thiết lập curriculum (chương trình học), phân bổ goal, giám sát SQLite board, chạy QA test và sửa lỗi.
- 5 framework worker tự chủ nhận goal từ SQLite board, tự lên kế hoạch steps, tự sử dụng MCP filesystem server để viết mã nguồn HTML/JS/CSS cho trò chơi của mình, sau đó báo hoàn thành.
- Nhấn mạnh triết lý: Việc điều phối nhóm tác tử này dựa trên sự tự chủ của LLM kết hợp với to-do list tool, không cần sử dụng giao thức A2A (vì lập trình viên kiểm soát toàn bộ mã nguồn).
- Phân biệt giữa "Orchestrate with Code" (điều phối bằng mã nguồn cứng) và "Orchestrate with LLMs" (điều phối bằng mô hình ngôn ngữ). Dự án này chọn cách thứ hai để tăng tính linh hoạt và chứng minh sức mạnh của agent loop.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu kiến trúc Nested Loop (vòng lặp lồng nhau) trong hệ thống đa tác tử (multi-agent systems).
  - Nắm được sự khác biệt và tiêu chí lựa chọn giữa điều phối bằng code cứng vs điều phối bằng LLM tự chủ.
- Practical goals - mục tiêu thực hành:
  - Cấu hình được điểm chạy chính `agent_loop.py` và quản lý môi trường chạy cho các tác tử.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao giao thức A2A không cần thiết trong dự án này mặc dù có sự cộng tác của nhiều framework.
  - Cách SQLite whiteboard đồng bộ hóa hoạt động của 5 frameworks chạy song song.

## 4. Previous Context - Liên hệ with bài trước
Bài học này trực tiếp xâu chuỗi tất cả các worker độc lập đã xây dựng từ Day 1 đến Day 4 (ADK, Strands, Pydantic AI, MAF, Agno, Mastra) vào một dự án multi-agent hợp nhất quy mô lớn.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Nested Loop
  - Meaning - nghĩa: Vòng lặp lồng nhau.
  - Why it matters - vì sao quan trọng: Cấu trúc kiến trúc trong đó một tác tử cấp cao (outer loop) giám sát, điều phối và gọi các tác tử cấp thấp hơn (inner loop) có chu kỳ chạy tự chủ riêng.
  - Relationship - liên hệ với khái niệm khác: Tác tử điều phối (Orchestrator) chạy vòng lặp ngoài, các tác tử xây dựng game (workers) chạy vòng lặp trong.
- Term - thuật ngữ: Orchestrate with LLMs
  - Meaning - nghĩa: Điều phối bằng mô hình ngôn ngữ.
  - Why it matters - vì sao quan trọng: Cho phép LLM tự động đưa ra quyết định gọi tool nào, chạy tác tử nào tiếp theo dựa trên trạng thái động của hệ thống thay vì đi theo luồng code cố định.
  - Relationship - liên hệ với khái niệm khác: Trái ngược với Orchestrate with Code (điều phối bằng code tuần tự).
- Term - thuật ngữ: Whiteboard Substrate
  - Meaning - nghĩa: Lớp nền bảng chia sẻ.
  - Why it matters - vì sao quan trọng: Cơ sở dữ liệu SQLite chung đóng vai trò làm kênh truyền thông tin gián tiếp giúp các tác tử cập nhật tiến độ công việc mà không cần biết về sự tồn tại của nhau.
  - Relationship - liên hệ với khái niệm khác: Tương tác qua các board tools trong `board.py`.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình điều phối đa tác tử tổng thể của dự án:
1. Input: Lựa chọn ngôn ngữ cần học (ví dụ: Spanish) từ dòng lệnh của User.
2. Processing steps:
   - Reset board SQLite chung tại đường dẫn `BOARD_PATH`.
   - Khởi chạy Orchestrator Agent (Google ADK) đọc system prompt định hình mục tiêu dự án.
   - Orchestrator gọi tool quyết định gán 5 chủ đề ngữ pháp khác nhau cho 5 frameworks.
   - Kích hoạt 5 tiến trình worker chạy song song (in parallel) ghi nhận task con trên whiteboard.
   - Orchestrator chờ toàn bộ team hoàn thành, hiển thị bảng live board.
   - Gọi QA Agent kết nối Playwright mở trình duyệt ảo test từng game.
   - Orchestrator gọi CSS Agent viết common.css và tự viết index.html liên kết các game hoạt động tốt.
3. Output: Một thư mục website Arcade hoàn chỉnh chứa các game dịch thuật ngôn ngữ chạy local.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Parallel process spawning
  - Purpose - mục đích: Khởi chạy đồng thời 5 tác tử độc lập dưới dạng các tiến trình con (subprocesses) hệ điều hành để rút ngắn thời gian thực thi tổng thể.
  - When to use - dùng khi nào: Khi các tác tử thực hiện các nhiệm vụ độc lập không có phụ thuộc dữ liệu chéo lẫn nhau (ví dụ: mỗi framework xây dựng một trò chơi riêng).
  - Trade-off - đánh đổi: Gây tải CPU lớn đột biến trên máy chạy local do 5 tiến trình Python/Node.js cùng khởi động và gọi API đồng thời.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [agent_loop.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/agent_loop.py)
- Purpose - mục đích: Tệp khởi chạy chính thiết lập môi trường và cấu hình cho toàn bộ hệ thống multi-agent.
- Key logic - logic chính: Đọc tham số CLI, nạp dotenv, cấu hình database path và model chung làm biến môi trường để các tiến trình con thừa kế.
- Important lines / functions:
  - `sys.stdout.reconfigure(encoding="utf-8", errors="replace")` (L28-29): Ép terminal trên Windows sử dụng mã hóa UTF-8 để tránh crash (sập) chương trình khi in các ký tự đặc biệt hoặc emoji từ log của tác tử.
  - `os.environ["BOARD_PATH"] = str(BOARD_PATH)` & `os.environ["WORKER_MODEL"] = config.WORKER_MODEL` (L43-44): Đặt cấu hình database dùng chung và model của worker vào biến môi trường để các subprocess kế thừa tự động khi spawn.
  - `orchestrator.run(args.language, workers, SITE, BOARD_PATH)` (L74): Chuyển giao luồng điều khiển cho orchestrator thực thi.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Orchestrate with LLMs (Điều phối bằng LLM)
  - Pros: Rất linh hoạt, có thể tự động phục hồi lỗi (error recovery) bằng cách phân tích log và gọi lại worker sửa code, dễ dàng mở rộng sang các bài toán phức tạp không đoán trước được quy trình.
  - Cons: Không đảm bảo tính nhất quán (non-deterministic), đôi khi LLM gọi sai thứ tự tool dẫn đến lãng phí token hoặc treo luồng.
  - When to choose: Lựa chọn phù hợp cho các dự án nghiên cứu, lập kế hoạch động hoặc khi muốn tối đa hóa tính tự chủ của hệ thống AI.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Tiến trình chạy crash ngay lập tức trên Windows do lỗi ký tự đặc biệt.
  - Root cause: Terminal mặc định của Windows không hỗ trợ UTF-8, khi các tác tử in log chứa icon hoặc ký tự lạ sẽ gây lỗi encoding stdout.
  - Symptom: Xuất hiện traceback `UnicodeEncodeError` và chương trình dừng đột ngột.
  - Fix / prevention: Bắt buộc gọi `sys.stdout.reconfigure(encoding="utf-8")` ở đầu tệp khởi chạy chính (xem L28-29 của `agent_loop.py`).

## 11. Knowledge Extension - Kiến thức mở rộng
Triết lý "kiến trúc tác tử thực tế" khuyên các nhà phát triển nên giữ cho các hộp chức năng của tác tử càng nhỏ càng tốt. Thay vì thiết kế một agent khổng lồ làm mọi việc, chia nhỏ thành các agent chuyên biệt (như css_agent, qa_agent) chạy lồng nhau sẽ giúp tăng độ tin cậy của kết quả lên gấp nhiều lần.

## 12. Study Pack - Gói ôn tập
### Must remember
- Nested Loop bao gồm vòng lặp ngoài (orchestrator) và các vòng lặp trong (workers).
- SQLite database làm substrate trung gian điều phối đa tác tử đồng thời.
- Thiết lập UTF-8 cho stdout là bắt buộc để chạy đa tác tử an toàn trên Windows.
- Dự án này sử dụng mô hình điều phối bằng LLM thay vì code cứng để tăng tính tự chủ.

### Self-check questions
1. Giải thích khái niệm Nested Loop trong kiến trúc tác tử AI?
2. Tại sao dự án multi-agent này không sử dụng giao thức A2A để giao tiếp?
3. Ưu và nhược điểm của phương án điều phối bằng LLM (Orchestrate with LLMs) là gì?

### Flashcards
- Q: Lớp nền cơ sở dữ liệu dùng chung để đồng bộ hóa 5 frameworks tên là gì?
  A: SQLite whiteboard substrate.
- Q: Lệnh Python dùng để cấu hình lại encoding cho terminal trên Windows là gì?
  A: `sys.stdout.reconfigure(encoding="utf-8")`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên hay cấu hình.

---

# 118. Day 5 - Inside the Agent Loop - Orchestrator, QA and CSS Agents

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([orchestrator.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/orchestrator.py), [qa_agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/qa_agent.py), [css_agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/css_agent.py), [prompts.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/prompts.py))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md), [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day3_summary.md), [day4_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day4_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Các tệp tin phân rã vai trò điều phối, viết CSS và chạy thử nghiệm browser Playwright khớp hoàn toàn với kịch bản.

## 2. Executive Summary - Tóm tắt cốt lõi
- Phân tích chi tiết ba tác tử chuyên biệt viết bằng Google ADK cấu thành nên vòng lặp ngoài:
  1. **Orchestrator Agent:** Trái tim điều phối, vạch curriculum, gọi các tools khởi chạy/chờ đợi workers và tổng hợp website.
  2. **CSS Agent:** Viết file `common.css` định hình phong cách nghệ thuật dark theme đồng bộ cho toàn bộ Arcade.
  3. **QA Agent:** Kết nối máy chủ MCP Playwright mở trình duyệt thực tế, chơi thử game khoảng 5 bước, kiểm tra console log tìm lỗi và báo lại kết quả.
- Lớp `Team` trong `orchestrator.py` quản lý toàn bộ trạng thái trong-loop (discovered workers, objectives, pending processes) mà LLM không trực tiếp nhìn thấy để tiết kiệm token.
- Sử dụng block ngữ cảnh bất đồng bộ `async with` cho `MCPTools` bên trong QA Agent để đảm bảo đóng trình duyệt Playwright sạch sẽ.
- Thiết lập cơ chế giới hạn vòng lặp `_MAX_TURNS = 80` của Orchestrator để phòng ngừa lãng phí token do LLM bị lặp vô hạn.
- Có hệ thống "Safety net" (lưới an toàn) tự động sinh code CSS và hub index mặc định bằng template nếu Orchestrator gặp lỗi dừng sớm.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách chia nhỏ một hệ thống AI phức tạp thành các tác tử chuyên biệt (Orchestrator, CSS, QA).
  - Nắm được tầm quan trọng của việc quản lý trạng thái hệ thống bên ngoài bối cảnh LLM (lớp Team).
- Practical goals - mục tiêu thực hành:
  - Cấu hình và chạy được QA Agent sử dụng Playwright qua MCP.
  - Thiết lập cơ chế phòng vệ (max turns, subprocess termination, safety net) cho hệ thống multi-agent.
- What learner should be able to explain - người học cần giải thích được:
  - Tại sao cần tách biệt Prompt của các tác tử (như CSS_PROMPT, HUB_PROMPT) ra khỏi mã nguồn chính.
  - Cách QA Agent đánh giá một game là hoạt động (WORKS) hay bị lỗi (BROKEN).

## 4. Previous Context - Liên hệ với bài trước
Nối tiếp Bài 117, đi sâu vào phân tích mã nguồn chi tiết của ba tác tử ADK điều phối vòng ngoài, giải thích cơ chế tương tác hệ thống và kiểm thử tự động.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: State Management Separation
  - Meaning - nghĩa: Phân tách quản lý trạng thái.
  - Why it matters - vì sao quan trọng: Giữ các thông tin trạng thái thuần cơ học (danh sách tiến trình, đường dẫn database) ngoài bối cảnh của LLM, chỉ cung cấp cho LLM thông tin tóm tắt cần thiết để tiết kiệm token và tăng độ chính xác.
  - Relationship - liên hệ với khái niệm khác: Được thực thi thông qua lớp trợ giúp `Team` trong `orchestrator.py`.
- Term - thuật ngữ: QA Agent
  - Meaning - nghĩa: Tác tử kiểm thử chất lượng.
  - Why it matters - vì sao quan trọng: Một tác tử tự chủ được trang bị công cụ trình duyệt để tự đánh giá kết quả đầu ra của hệ thống, cung cấp cơ chế đóng vòng phản hồi (closed feedback loop).
  - Relationship - liên hệ với khái niệm khác: Sử dụng Playwright qua MCP để tương tác với UI.
- Term - thuật ngữ: Safety Net
  - Meaning - nghĩa: Lưới an toàn.
  - Why it matters - vì sao quan trọng: Đoạn mã code dự phòng chạy sau khi agent kết thúc để đảm bảo hệ thống luôn có kết quả chạy tối thiểu ngay cả khi LLM gặp sự cố API hoặc cạn kiệt token.

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình kiểm thử chất lượng tự động của QA Agent:
1. Input: Đường dẫn URI cục bộ của file `game.html` cần kiểm tra.
2. Processing steps:
   - Khởi tạo QA Agent với mô hình `gemini-3.5-flash` và `QA_PROMPT`.
   - Kết nối máy chủ Playwright MCP.
   - Gọi tool mở trình duyệt truy cập vào URI.
   - Chụp màn hình, thực hiện khoảng 5 thao tác click/interact ngẫu nhiên để xác định phản hồi của giao diện.
   - Đọc console log của trình duyệt để kiểm tra xem có lỗi JavaScript runtime nào không.
   - Gọi công cụ `report_game` báo cáo kết quả: WORKS (hoạt động tốt) hoặc BROKEN (lỗi) kèm theo ghi chú mô tả.
3. Output: Verdict (kết quả đánh giá) dạng JSON trả về cho Orchestrator để đưa ra quyết định có gửi trả lại worker sửa hay không.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Subprocess tree termination
  - Purpose - mục đích: Tiêu diệt toàn bộ cây tiến trình con (bao gồm tiến trình worker Python/Node.js, npx, và MCP servers ngầm) khi worker bị treo vượt quá thời gian timeout.
  - When to use - dùng khi nào: Khai báo trong hàm giải phóng `_terminate()` của orchestrator.
  - Trade-off - đánh đổi: Phải sử dụng các lệnh hệ thống đặc thù cho từng OS (`taskkill /F /T` trên Windows, `killpg` trên POSIX).

## 8. Code Walkthrough - Phân tích code nếu có
### File: [orchestrator.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/orchestrator.py)
- Purpose - mục đích: Lõi điều phối chính bọc các công cụ hệ thống thành closures cung cấp cho Orchestrator Agent.
- Key logic - logic chính: Quản lý trạng thái qua class `Team` và định nghĩa các công cụ chạy nền song song.
- Important functions:
  - `launch_worker(framework, objective)` (L150-173): Thêm goal vào board SQLite, gọi `_launch` để spawn tiến trình worker chạy ngầm, không block luồng chính.
  - `wait_for_team()` (L174-194): Sử dụng `Live()` để render live board công việc trên console, chạy vòng lặp sleep chờ các tiến trình hoàn tất hoặc tiêu diệt nếu quá timeout.
  - `test_game(slug)` (L195-225): Đọc file HTML, gọi bất đồng bộ `qa_agent.judge_game` khống chế bởi `asyncio.wait_for` để tránh treo luồng.
  - `relaunch_worker(framework, problem)` (L226-247): Ghi task sửa lỗi `FIX_TASK` lên board và spawn lại worker lỗi, ghi nhận vào tập hợp `team.fixed` để giới hạn tối đa 1 lần sửa lỗi.

### File: [qa_agent.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/qa_agent.py)
- Purpose - mục đích: Định nghĩa QA Agent kiểm thử website bằng Playwright.
- Key logic - logic chính: Kết nối máy chủ Playwright MCP qua stdio và bọc trong block context manager.
- Important lines / functions:
  - `async with MCPToolset(...) as browser:`: Khởi chạy trình duyệt Playwright MCP an toàn.
  - `report_game(works: bool, note: str)`: Tool của QA Agent để ghi nhận kết quả đánh giá.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Split agents for dedicated tasks (Chia nhỏ thành các tác tử chuyên biệt)
  - Pros: Tăng độ chính xác của prompt, LLM tập trung vào một nhiệm vụ duy nhất (ví dụ: chỉ viết CSS hoặc chỉ test game), code dễ bảo trì.
  - Cons: Tăng số lượng LLM call và chi phí token tổng thể của một lần chạy.
  - When to choose: Lựa chọn tối ưu cho các dự án agentic trong môi trường sản xuất yêu cầu độ tin cậy và chất lượng đầu ra cao.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Chương trình bị treo vĩnh viễn khi một worker gặp lỗi lặp vô hạn hoặc máy chủ MCP của QA bị kẹt.
  - Root cause: Không cài đặt timeout cho các cuộc gọi tiến trình con và các cuộc gọi bất đồng bộ.
  - Symptom: Tiến trình chạy agent loop chiếm dụng tài nguyên CPU và không bao giờ kết thúc.
  - Fix / prevention: Luôn bọc cuộc gọi tiến trình con bằng kiểm tra chênh lệch thời gian trong `wait_for_team` để chủ động gọi taskkill, và bọc cuộc gọi QA bằng `asyncio.wait_for(..., timeout=QA_TIMEOUT)`.

## 11. Knowledge Extension - Kiến thức mở rộng
Kỹ thuật "Human-in-the-loop" (con người tham gia kiểm soát) có thể được bổ sung vào MAF hoặc ADK bằng cách chèn thêm một tool tạm dừng tiến trình, gửi tin nhắn đến Slack/Discord của lập trình viên và chờ nhận phản hồi text phê duyệt trước khi tiếp tục chạy bước tiếp theo.

## 12. Study Pack - Gói ôn tập
### Must remember
- Lớp `Team` giữ các thông tin trạng thái kỹ thuật để tối ưu hóa bối cảnh của LLM.
- QA Agent sử dụng Playwright qua MCP để chơi thử và đọc console logs kiểm tra lỗi.
- Cài đặt timeout và giới hạn bước lặp (`_MAX_TURNS = 80`) là bắt buộc để bảo vệ token.
- Lưới an toàn (safety net) đảm bảo luôn sinh ra website chạy được ngay cả khi agent bị crash.

### Self-check questions
1. Tại sao cần tách biệt quản lý trạng thái (lớp Team) ra khỏi bối cảnh LLM của Orchestrator?
2. Tiêu chí của QA Agent để đánh giá một website là WORKS hay BROKEN là gì?
3. Mô tả cơ chế hoạt động của lưới an toàn (safety net) trong `orchestrator.py`?

### Flashcards
- Q: Lệnh dùng để khống chế bước chạy tối đa của Orchestrator Agent trong dự án là gì?
  A: `max_llm_calls=_MAX_TURNS`.
- Q: Công cụ nào được QA Agent dùng để mở trình duyệt ảo và click giao diện?
  A: Playwright qua máy chủ MCP.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình.

---

# 119. Day 5 - Run the Multi-Agent Loop - Six Frameworks Build in Parallel

Course domain: AI Agents
Course name: AI Engineer Agentic Track: The Complete Agent & MCP Course

## 1. Source Map - Bản đồ nguồn
- Transcript: đã dùng
- Slide: đã dùng
- Code: đã dùng ([agent_loop.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/agent_loop.py), [board.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/board.py), [live_board.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/live_board.py))
- Summary lịch sử: đã dùng ([day1_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day1_summary.md), [day2_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day2_summary.md), [day3_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day3_summary.md), [day4_summary.md](file:///G:/AIAgent_t7_2026/agents/tai_lieu/week5/day4_summary.md))
- Ghi chú về độ tin cậy hoặc mâu thuẫn giữa nguồn: Không có mâu thuẫn. Kết quả thực thi tạo ra trang index.html và 5 thư mục game hoạt động khớp hoàn toàn với mô tả.

## 2. Executive Summary - Tóm tắt cốt lõi
- Thực thi chạy dự án thành công bằng lệnh `uv run agent_loop.py` trên terminal.
- Theo dõi màn hình Live Board cập nhật trạng thái các task của 5 frameworks chạy song song một cách trực quan trên console.
- Chứng kiến luồng chạy hoàn chỉnh:
  - Author style (viết common.css).
  - Launch 5 workers song song.
  - Các worker vạch kế hoạch con, dùng MCP filesystem viết code HTML/CSS/JS.
  - Chạy QA test Playwright mở trình duyệt ảo test từng game.
  - Orchestrator viết Landing Page `index.html`.
- Kết quả tạo ra website Arcade giáo dục ngôn ngữ hoàn chỉnh gồm 5 mini-games sinh động (Color Match, Tapas Match, Numbers Guessing, Greetings, Verbs Arcade).
- Đưa ra bài học quan trọng về hiệu năng của mô hình lớn: Các mô hình nhỏ hơn có thể gặp khó khăn hoặc lỗi logic khi chạy tự chủ phức tạp, đòi hỏi phải tối ưu hóa qua prompt hoặc sử dụng mô hình mạnh (như gemini-3.5-flash và gpt-5.5).
- Định hướng phát triển: Xây dựng các vòng phản hồi có thể đo lường được (measurable feedback loops) kết hợp LLM as a judge để liên tục tự động sửa lỗi cho đến khi đạt điểm số yêu cầu.

## 3. Lesson Goals - Mục tiêu bài học
- Concept goals - mục tiêu kiến thức:
  - Hiểu cách thức hoạt động đồng thời của hệ thống multi-agent trong thực tế.
  - Hiểu tầm quan trọng của việc xây dựng vòng phản hồi định lượng (measurable feedback loop) để tối ưu hóa tác tử.
- Practical goals - mục tiêu thực hành:
  - Khởi chạy thành công dự án Arcade từ dòng lệnh CLI.
  - Tương tác thử nghiệm các mini-games được sinh ra bởi 5 frameworks.
- What learner should be able to explain - người học cần giải thích được:
  - Sự khác biệt về mặt kiến trúc giữa việc chạy các tác tử nối tiếp (sequential) và song song (parallel) trên SQLite board.
  - Cách thiết lập một thử thách tự phát triển hệ thống tác tử cho một bài toán thương mại thực tế.

## 4. Previous Context - Liên hệ với bài trước
Bài học này trực tiếp thực hiện và chạy kiểm thử cho toàn bộ hệ thống đã thiết kế trong Day 5, hoàn thành xuất sắc Week 5 về Agentic Frameworks.

## 5. Core Theory - Lý thuyết cốt lõi
- Term - thuật ngữ: Measurable Feedback Loop
  - Meaning - nghĩa: Vòng phản hồi có thể đo lường.
  - Why it matters - vì sao quan trọng: Thay vì chỉ đánh giá website định tính (tốt/xấu), thiết lập một bare-metal test suite (bộ kiểm thử vật lý) chấm điểm số cụ thể (0-100) giúp tác tử có mục tiêu rõ ràng để sửa lỗi cho đến khi vượt qua ngưỡng điểm.
  - Relationship - liên hệ với khái niệm khác: Là bước nâng cấp cho quy trình QA testing của tác tử.
- Term - thuật ngữ: Parallel Execution
  - Meaning - nghĩa: Thực thi song song.
  - Why it matters - vì sao quan trọng: Giảm thời gian chờ đợi của hệ thống bằng cách chạy đồng thời các tác vụ độc lập.
  - Relationship - liên hệ với khái niệm khác: Trái ngược với tuần tự (sequential execution).

## 6. Workflow / Pipeline - Quy trình / luồng hoạt động
Quy trình xây dựng vòng phản hồi đo lường nâng cao (Challenge):
1. Input: Game code do worker viết ra.
2. Processing steps:
   - Chạy bộ kiểm thử tự động (ví dụ: Jest/Playwright assertions) chấm điểm các tiêu chí: Có file CSS không (10đ), giao diện có nút bấm không (20đ), click có đổi điểm số không (30đ), console có lỗi không (40đ).
   - Tổng hợp điểm số (ví dụ đạt 70/100).
   - Nếu điểm dưới 90, gửi trả lại worker kèm theo log lỗi cụ thể của test suite.
   - Worker cập nhật code và chạy lại bộ kiểm thử.
   - Vòng lặp tiếp diễn cho đến khi điểm số vượt ngưỡng hoặc đạt giới hạn số lần thử.
3. Output: Trò chơi đạt chất lượng sản xuất tin cậy tối đa.

## 7. Techniques - Kỹ thuật sử dụng
- Technique - kỹ thuật: Live console rendering
  - Purpose - mục đích: Kết xuất trực tiếp trạng thái của cơ sở dữ liệu lên màn hình console của nhà phát triển theo thời gian thực mà không làm cuộn màn hình.
  - When to use - dùng khi nào: Khi chạy các hệ thống đa tác tử chạy ngầm và cần giao diện giám sát cho con người.
  - Trade-off - đánh đổi: Tốn tài nguyên hiển thị của terminal.

## 8. Code Walkthrough - Phân tích code nếu có
### File: [live_board.py](file:///G:/AIAgent_t7_2026/agents/5_agent_frameworks/5_agent_loop/live_board.py)
- Purpose - mục đích: Render giao diện bảng công việc SQLite thời gian thực trên terminal.
- Key logic - logic chính: Đọc dữ liệu từ SQLite qua `board.list_todos()` và format màu sắc cho các task (yellow cho in_progress, green gạch ngang cho done).
- Important functions:
  - `render(registry)` (L28-76): Nhận registry ánh xạ goal_id với worker tương ứng, vẽ bảng Rich Table hiển thị chi tiết tên tác tử, mục tiêu gán, và tiến độ hoàn thành các step nhỏ.

## 9. Options / Trade-offs - Bản đồ lựa chọn
- Option: Parallel worker execution (Chạy worker song song)
  - Pros: Tốc độ hoàn thành cực nhanh, tận dụng được sức mạnh đa nhân của CPU và tính bất đồng bộ của API LLM.
  - Cons: Dễ gây nghẽn cổ chai (rate limit) của nhà cung cấp API LLM do có quá nhiều request đồng thời, khó đọc log gỡ lỗi trên terminal nếu không tách luồng ghi.
  - When to choose: Lựa chọn khuyến nghị khi các tác vụ của tác tử hoàn toàn độc lập và tài khoản API có hạn mức (rate limit) đủ lớn.

## 10. Pitfalls - Lỗi / bẫy thường gặp
- Failure mode: Các tác tử chạy song song ném lỗi Rate Limit (giới hạn lượt gọi API).
  - Root cause: 5 agent frameworks cùng lúc gửi hàng chục request tới OpenAI/Gemini API khi khởi chạy song song dẫn đến vượt ngưỡng RPM (Requests Per Minute) hoặc TPM (Tokens Per Minute).
  - Symptom: Tiến trình con worker bị crash giữa chừng và ghi nhận lỗi `RateLimitError` trên board SQLite.
  - Fix / prevention: Sử dụng các tài khoản API có tier cao, đặt độ trễ nhỏ (jitter sleep) trước khi worker khởi chạy, hoặc cấu hình cơ chế tự động thử lại (retry logic) trong worker.

## 11. Knowledge Extension - Kiến thức mở rộng
Khi chạy dự án này trên môi trường sản xuất, thay vì chạy subprocess cục bộ, các tác tử có thể được đóng gói thành các Docker containers độc lập chạy trên hạ tầng Kubernetes và giao tiếp với orchestrator qua hàng đợi tin nhắn (Message Queue) như RabbitMQ hoặc Redis Pub/Sub để đạt khả năng mở rộng vô hạn.

## 12. Study Pack - Gói ôn tập
### Must remember
- Lệnh chạy dự án: `uv run agent_loop.py`.
- Tác tử QA test Playwright mở trình duyệt thực tế để đánh giá game.
- Mô hình lớn hơn (Gemini 3.5 Flash, GPT-5.5) là cần thiết để đảm bảo tính tự chủ chạy ổn định.
- Thử thách cuối tuần: Áp dụng kiến trúc này cho bài toán thương mại thực tế và xây dựng closed feedback loop.

### Self-check questions
1. Mô tả luồng hoạt động thực tế khi gõ lệnh chạy dự án `uv run agent_loop.py`?
2. Tại sao các mô hình LLM nhỏ lại khó chạy ổn định trong dự án multi-agent tự chủ này?
3. Hãy thiết kế một closed feedback loop định lượng chấm điểm tự động cho tác tử?

### Flashcards
- Q: Lệnh dùng để bỏ qua một framework (ví dụ agno) khi chạy dự án là gì?
  A: `uv run agent_loop.py --skip agno`.
- Q: Lớp thư viện Python nào được dùng để vẽ giao diện live bảng Table trên terminal?
  A: Lớp `Table` của thư viện `rich`.

## 13. Missing Inputs - Còn thiếu gì
Không thiếu tài nguyên học tập hay thông tin cấu hình.
