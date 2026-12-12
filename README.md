# Search Engine with Tools & Agents

A LangChain project where an LLM agent picks the right tool to answer a question. It can search:

- **Wikipedia**, for general knowledge
- **arXiv**, for research papers
- **LangSmith docs**, through a custom RAG tool built on a FAISS vector store

The agent runs on Groq (`openai/gpt-oss-120b`) and uses the OpenAI tools-agent pattern with `AgentExecutor`.

## How it works

```
User question
     │
     ▼
 AgentExecutor ──► LLM (Groq) decides which tool to call
     │
     ├── Wikipedia tool   (WikipediaQueryRun)
     ├── arXiv tool       (ArxivQueryRun)
     └── LangSmith RAG    (WebBaseLoader → text splitter → HuggingFace embeddings → FAISS retriever)
     │
     ▼
 Final answer
```

1. **Built-in tools:** Wikipedia and arXiv wrappers from `langchain_community`.
2. **Custom RAG tool:** the [LangSmith observability docs](https://docs.langchain.com/langsmith/observability) are loaded, split into chunks of 1,000 characters (200 overlap), embedded with HuggingFace and stored in FAISS. The retriever is then wrapped with `create_retriever_tool`.
3. **Agent:** the `hwchase17/openai-functions-agent` prompt is pulled from the LangSmith Hub and combined with the LLM and tools in `create_openai_tools_agent`.
4. **Executor:** `AgentExecutor` runs the agent loop and shows each tool call when `verbose=True`.

## Project structure

```
.
├── tools_agents.ipynb   # Main notebook: tools, RAG retriever, agent and example queries
├── app.py               # Placeholder for an app version (empty for now)
├── requirements.txt     # Python dependencies
├── .env                 # API keys (not committed)
└── .gitignore
```

## Setup

1. **Clone the repo and create a virtual environment**

   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   ```

2. **Install the dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Add your API keys.** Create a `.env` file in the project root:

   ```env
   HF_TOKEN=your_huggingface_token
   GROQ_API_KEY=your_groq_api_key
   ```

   - Hugging Face token: https://huggingface.co/settings/tokens
   - Groq API key: https://console.groq.com/keys

4. **Run the notebook**

   Open `tools_agents.ipynb` in Jupyter or VS Code, select the `venv` kernel and run the cells in order.

## Example queries

```python
agent_executor.invoke({"input": "Tell me about langsmith"})            # → LangSmith RAG tool
agent_executor.invoke({"input": "What is Machine Learning"})           # → Wikipedia
agent_executor.invoke({"input": "whats the paper 1706.03762 about?"})  # → arXiv
```

## Notes

- The notebook sets up `Qwen/Qwen3-Embedding-0.6B` with `device="mps"` (Apple Silicon GPU). If that fails on your machine, use `"cpu"`.
- The FAISS index is built in memory every time the notebook runs. Nothing is saved to disk.

## Tech stack

LangChain · langchain-classic · langchain-community · langchain-groq · langchain-huggingface · FAISS · Wikipedia · arXiv · python-dotenv
