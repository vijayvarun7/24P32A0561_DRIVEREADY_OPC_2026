# Task 6: Agentic AI Assistant with LangGraph, Groq and Wikipedia

A Google Colab notebook (exported as `task6.py`) that builds a small tool-using chatbot with **LangGraph**. A Groq-hosted LLM decides when it needs outside facts, calls a **Wikipedia** tool, and then answers in simple language based on what was retrieved.

## What it does

- Answers general questions and greetings directly.
- Calls the Wikipedia tool for factual questions about people, places or topics (for example "what is RLHF").
- Is instructed by the system prompt not to invent facts and to say so when the tool does not return enough information.

## Architecture

```
START -> chatbot -> (tool call needed?) -- yes --> tools (Wikipedia) -> chatbot
                         |
                         no
                         v
                        END
```

| Piece | Details |
|-------|---------|
| State | `State` with a `messages` list, merged using `add_messages` |
| LLM | `ChatGroq`, model `openai/gpt-oss-120b` |
| System prompt | Prepended to the conversation inside the `chatbot` node on every call |
| Tools | `WikipediaQueryRun` (top 1 result, content capped at 300 characters) |
| Routing | `tools_condition` sends the flow to the `tools` node when the model requests a tool, otherwise it ends |
| Tool execution | `ToolNode`, with an edge from `tools` back to `chatbot` so the model can use the result |

## Requirements

- Google Colab (uses `google.colab.userdata` for the API key)
- A [Groq API key](https://console.groq.com) saved as a Colab secret named `GROQ_API_KEY`
- Packages installed by the notebook:

```
langgraph langsmith langchain langchain_groq langchain_community wikipedia "arxiv<2.0.0"
```

## How to run

1. Open the notebook in Colab.
2. Add `GROQ_API_KEY` under Colab's Secrets (key icon) and enable notebook access.
3. Run the cells in order.
4. Change `user_input` in the last cells to ask your own question. The graph is run with `graph.stream(..., stream_mode="values")` and each message is printed with `pretty_print()`.

Example runs included in the notebook:

- `"Hi there!, My name is VIJAY"`: answered directly, no tool call.
- `"what is RLHF."`: the model calls Wikipedia and answers from the result.

## Troubleshooting notes

**Wikipedia returns non-JSON or a 403 error.** Wikipedia blocks requests without a descriptive User-Agent. The notebook includes a debug cell that reproduces the problem with `requests`, and the fix is:

```python
import wikipedia
wikipedia.set_user_agent("MyLangGraphAgent/1.0 (contact: your-email@example.com)")
```

Replace the placeholder contact address with your own, and run this before querying the agent.

**`No module named 'cgi'` on Python 3.13.** The older `feedparser`/`arxiv` packages need `cgi`, which was removed in Python 3.13. The notebook adds a small compatibility shim that registers a minimal `cgi` module (using `html.escape`) before importing the arxiv tools.

**Optional session restart.** A commented-out `os.kill(os.getpid(), 9)` line is included to restart the Colab runtime after changing package versions. Uncomment it only if needed.

## Known limitations

- The arXiv tool is created (`arxiv_tool`) but not added to `tools`, so the agent currently only uses Wikipedia. Use `tools = [wiki_tool, arxiv_tool]` to enable both.
- Wikipedia results are limited to one page and 300 characters, so answers can be thin. Increase `top_k_results` and `doc_content_chars_max` for more detail.
- No memory is kept between runs: each `graph.stream` call starts a new conversation unless you add a checkpointer.
- The graph diagram (`draw_mermaid_png`) needs extra dependencies and is skipped silently if they are missing.
- LLM answers should still be checked against the source, even with the "do not invent facts" instruction.

## Ideas for extension

- Bind both Wikipedia and arXiv tools so the agent can answer research-paper questions.
- Add a LangGraph checkpointer (for example `MemorySaver`) for multi-turn memory.
- Increase tool output size and add source links to the answers.
- Turn on LangSmith tracing to inspect tool calls.
