# LangGraph Projects

A collection of hands-on notebooks exploring stateful AI agents and workflows built with **LangGraph**, **LangChain**, **Groq**, and **Tavily**.

## Project Structure

```text
langgraph/
├── 1-Basic-chatbot/
│   └── 1-basicchatbot.ipynb   # Basic chatbot, tool calling, ReAct agent, memory & streaming
├── 2-hitl/
│   └── humanintheloop.ipynb   # Human-in-the-Loop (HITL) workflows in LangGraph
├── src/
│   └── langgraph_app/         # Python package scaffold
├── pyproject.toml             # Project metadata & dependencies (uv)
├── requirements.txt           # Core package list
└── uv.lock                    # Locked dependency versions
```

## Topics Covered

### 1. Basic Chatbot & ReAct Agent (`1-Basic-chatbot/1-basicchatbot.ipynb`)
- **LangGraph Core Concepts**: `State`, `Nodes`, `Edges`, `Conditional Edges`, `StateGraph`, and `Checkpointer`
- **Basic Chatbot**: Building a conversational graph using Groq (`langchain-groq`)
- **Tool Calling**: Binding custom Python tools (`multiply`) and web search (`langchain-tavily`)
- **ReAct Agent**: Reasoning + Acting tool-calling loop with `ToolNode` and `tools_condition`
- **Memory**: Persisting conversation state across turns with a checkpointer
- **Streaming**: Streaming graph updates and responses

### 2. Human-in-the-Loop (`2-hitl/humanintheloop.ipynb`)
- Pausing and resuming graph execution for human review, approval, or input

## Setup

### Prerequisites
- Python **3.13+**
- [`uv`](https://docs.astral.sh/uv/) package manager
- API keys for **Groq** and **Tavily**

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Hamza9238/Langgraph.git
   cd Langgraph
   ```

2. Install dependencies with `uv`:
   ```bash
   uv sync
   ```

3. Create a `.env` file in the project root (ignored by Git):
   ```env
   GROQ_API_KEY=your_groq_api_key
   TAVILY_API_KEY=your_tavily_api_key
   ```

4. Open any `.ipynb` notebook in VS Code / Jupyter and select the `.venv` Python kernel.
