# MCP + LangGraph

A LangGraph ReAct agent that discovers and calls tools from **multiple MCP (Model Context Protocol) servers** at once, over two different transports.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-000000)
![Groq](https://img.shields.io/badge/LLM-Groq-F55036)

## How it works

```mermaid
flowchart LR
    U[User question] --> A[LangGraph ReAct agent<br/>Groq LLM]
    A --> C[MultiServerMCPClient]
    C -- stdio --> M[Math server<br/>add, multiple]
    C -- streamable HTTP --> W[Weather server<br/>get_weather]
```

| File | Role |
|---|---|
| `client.py` | Connects to both servers, loads their tools and runs the agent |
| `mathserver.py` | Math tools over **stdio**, started automatically by the client |
| `weather.py` | Weather tool over **streamable HTTP** on port 8000 |

The weather tool returns a fixed response. It demonstrates the HTTP transport rather than serving real forecasts.

## Getting started

```bash
git clone https://github.com/Maher-Shamoon/MCP-LangGraph.git
cd MCP-LangGraph
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file with a [Groq API key](https://console.groq.com/keys):

```env
GROQ_API_KEY=your_key
```

Start the weather server, then run the client in a second terminal:

```bash
python weather.py
```

```bash
python client.py
```

## Author

**Shamoon Abbas**, AI Engineer · [LinkedIn](https://www.linkedin.com/in/shamoon-abbas) · [GitHub](https://github.com/Maher-Shamoon)
