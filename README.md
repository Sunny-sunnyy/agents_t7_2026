# Learn AI Agent

Repository học và thực hành AI Engineering tập trung vào AI Agents, LLM apps, agent frameworks, LangGraph, CrewAI, MCP và các bài lab liên quan.

## Thông tin

- Mục tiêu: xây dựng nền tảng thực hành về AI Agents, OpenAI SDK, orchestration, tool use, memory, MCP và các framework agent hiện đại.
- Package manager: `uv`
- Python: `>=3.12`

## Cấu trúc chính

```text
1_foundations/              Nền tảng Python, LLM, async, agents cơ bản
2_openai/                   OpenAI SDK, tools, structured outputs, deep research
3_crewai/                   CrewAI projects và reference implementations
4_langchain_langgraph/      LangChain, LangGraph, workflows, sidekick agents
5_agent_frameworks/         Google ADK, Strands, Pydantic AI, Microsoft Agent Framework, Agno, Mastra
6_mcp/                      Model Context Protocol, MCP apps, frontend/backend demos
guides/                     Notebook hướng dẫn nền tảng kỹ thuật
setup/                      Ghi chú setup và troubleshooting
community_contributions/    Bài đóng góp tham khảo từ cộng đồng
```

## Cài đặt

```bash
uv sync
```

## Chạy notebook

```bash
uv run jupyter lab
```

## Chạy app Python

Tùy từng lab, chạy file app tương ứng bằng:

```bash
uv run python path/to/app.py
```

Ví dụ:

```bash
uv run python 6_mcp/app.py
```

## Ghi chú

- Một số bài lab cần API key trong file `.env`.
- Không commit `.env`, token, key hoặc credential lên repository.
- Các thư mục `tai_lieu/` chứa tài liệu tổng kết và ghi chú học tập theo từng ngày.
