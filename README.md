# 🤖 LangChain ReAct Agent with Web Search + Weather Tool

A multi-tool AI agent built using LangChain's **ReAct (Reasoning + Acting)** framework that can search the web and fetch real-time weather data to answer complex multi-step questions.

---

## 📌 What This Project Does

The agent receives a natural language question, then autonomously decides which tools to use and in what order to arrive at the final answer — without any hardcoded logic.

**Example:**
> *"Find the capital of Madhya Pradesh, then find its current weather condition."*

The agent will:
1. Use **DuckDuckGo** to search for the capital → finds "Bhopal"
2. Use **Weatherstack API** to fetch Bhopal's weather
3. Combine both results into a final answer

---

## 🔄 ReAct Loop

```
User Question
     │
  [Thought]  → LLM reasons: "I need to search for the capital first"
     │
  [Action]   → Calls: duckduckgo_search("capital of Madhya Pradesh")
     │
 [Observation] → "The capital is Bhopal"
     │
  [Thought]  → "Now I need to get weather for Bhopal"
     │
  [Action]   → Calls: get_weather_data("Bhopal")
     │
 [Observation] → "Temperature: 40°C, Partly Cloudy"
     │
 [Final Answer] → Combines both results
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| `LangChain` | Agent framework (ReAct, AgentExecutor) |
| `langchain/hub` | Pull standard ReAct prompt (`hwchase17/react`) |
| `ChatOpenAI` | LLM for reasoning |
| `DuckDuckGoSearchRun` | Free web search tool |
| `Weatherstack API` | Real-time weather data |
| `python-dotenv` | Secure API key management |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/langchain-react-agent.git
cd langchain-react-agent
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Set up API keys

You need two API keys:
- **OpenAI** → [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
- **Weatherstack** → [weatherstack.com/dashboard](https://weatherstack.com/dashboard) (free plan available)

Copy `.env.example` to `.env` and fill in your keys:
```bash
cp .env.example .env
```

```
OPENAI_API_KEY=your-openai-key
WEATHERSTACK_API_KEY=your-weatherstack-key
```

### 4. Run the notebook

Open `agents_in_langchain.ipynb` in Jupyter or Google Colab.

**For Google Colab:** Add both keys to Colab Secrets (🔑 icon in sidebar).

---

## 💡 Example Queries

```python
# Multi-step: search + weather
agent_executor.invoke({"input": "Find the capital of Madhya Pradesh and check its weather"})

# Pure search
agent_executor.invoke({"input": "Who is the current Prime Minister of India?"})

# Weather only
agent_executor.invoke({"input": "What is the weather in Mumbai right now?"})
```

---

## 🔑 Key LangChain Concepts Used

- **ReAct Agent** (`create_react_agent`): Combines reasoning and acting in a loop
- **AgentExecutor**: Runs the Thought → Action → Observation loop automatically
- **`@tool` decorator**: Converts a Python function into a LangChain-compatible tool
- **LangChain Hub** (`hub.pull`): Loads pre-built prompts from the LangChain community
- **Tool Chaining**: Agent autonomously decides which tool to use and when

---

## ⚠️ Important Notes

- Never commit your `.env` file or hardcode API keys in the notebook
- Weatherstack free plan has a monthly request limit
- `max_iterations=5` is set to prevent infinite loops in edge cases
- `handle_parsing_errors=True` makes the agent more robust to LLM formatting issues
