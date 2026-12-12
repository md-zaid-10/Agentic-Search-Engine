# 🔍 **Search Engine with Tools and Agents**

<div align="center">

✨ *A multi-source search engine built with LangChain Tools & Agents, Groq, HuggingFace Embeddings, and FAISS* ✨  
Search • Retrieve • Reason • Answer — all through an intelligent agent

---

### 📚 **Wikipedia** • 📄 **ArXiv** • 🌐 Custom RAG Retriever • ⚡ Groq LLM • 🔡 HuggingFace Embeddings • 🗂️ FAISS • 📊 LangSmith

![Static Badge](https://img.shields.io/badge/Python-3.10+-blue)
![Static Badge](https://img.shields.io/badge/LangChain-Framework-orange)
![Static Badge](https://img.shields.io/badge/Groq-gpt--oss--120b-green)
![Static Badge](https://img.shields.io/badge/HuggingFace-Embeddings-yellow)
![Static Badge](https://img.shields.io/badge/FAISS-Vector%20Store-blueviolet)
![Static Badge](https://img.shields.io/badge/LangSmith-Hub%20%26%20Tracing-purple)
![Static Badge](https://img.shields.io/badge/Status-Active-brightgreen)

🔗 **GitHub Repository:**  
https://github.com/md-zaid-10/Agentic-Search-Engine

</div>

---

## 🌟 **Overview**

This project is a **search engine powered by tools and agents**. Instead of answering from memory, the LLM decides **which tool to call** for each question, then uses the result to write its answer.

It is built with:

- ⚡ **Groq** (`openai/gpt-oss-120b`) for fast inference and tool calling  
- 🔡 **HuggingFace Embeddings** to turn text into vectors  
- 🗂️ **FAISS** as the in-memory vector store  
- ⚙️ **LangChain Tools + Agents** (`create_openai_tools_agent` + `AgentExecutor`) to coordinate tool use  
- 📊 **LangSmith Hub** for the agent prompt (`hwchase17/openai-functions-agent`), with optional tracing  

The agent can search **Wikipedia**, **ArXiv**, and the **LangSmith documentation** (through a custom retriever tool).

---

## 🧰 **Tools Used**

### 1️⃣ 📚 Wikipedia Tool  
Built-in `WikipediaQueryRun` tool. It fetches short, general-knowledge summaries from Wikipedia.

### 2️⃣ 📄 ArXiv Tool  
Built-in `ArxivQueryRun` tool. It looks up research papers and their abstracts on ArXiv, by topic or by paper ID (e.g. `1706.03762`).

### 3️⃣ 🌐 Custom RAG Retriever Tool (`langsmit-search`)  
Turns the [LangSmith observability docs](https://docs.langchain.com/langsmith/observability) into a searchable knowledge base. It is built from:

- **WebBaseLoader** → loads the webpage content  
- **RecursiveCharacterTextSplitter** → splits it into chunks of 1,000 characters, with a 200-character overlap  
- **HuggingFace Embeddings** → turns each chunk into a vector  
- **FAISS** → stores the vectors so they can be searched by meaning  
- **create_retriever_tool** → wraps the retriever as a tool the agent can call  

---

## 🤖 **Agent Workflow**

```
        User Question
              │
              ▼
   ┌─────────────────────┐
   │    AgentExecutor    │
   │  (Groq LLM + Prompt)│
   └─────────┬───────────┘
             │  decides which tool to call
   ┌─────────┼─────────────────┐
   ▼         ▼                 ▼
Wikipedia   ArXiv     LangSmith RAG Retriever
   │         │                 │
   └─────────┴────────┬────────┘
                      ▼
                Final Answer
```

---

## ✨ **Key Features**

✔️ Searches several sources through one agent  
✔️ Wikipedia and ArXiv tools built in  
✔️ Custom RAG tool for meaning-based search over web docs  
✔️ FAISS vector store with HuggingFace embeddings  
✔️ Fast tool calling with Groq  
✔️ Agent prompt pulled from LangSmith Hub  
✔️ `verbose=True` shows each step the agent takes  
✔️ No OpenAI API key needed  

---

## 📦 **Installation**

### 1️⃣ Clone the repository

```bash
git clone https://github.com/md-zaid-10/Agentic-Search-Engine.git
cd Agentic-Search-Engine
```

### 2️⃣ Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
```

### 3️⃣ Install all dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Add your API keys

Create a `.env` file in the project root:

```bash
HF_TOKEN="Add your Hugging Face token here"
GROQ_API_KEY="Add your Groq API key here"

# Optional: LangSmith tracing
LANGCHAIN_API_KEY="Add your LangSmith API key here"
LANGCHAIN_TRACING_V2="true"
LANGCHAIN_PROJECT="Search Engine With Tools And Agents"
```

🔑 Get your keys here:
- Hugging Face → https://huggingface.co/settings/tokens  
- Groq → https://console.groq.com/keys  
- LangSmith → https://smith.langchain.com  

### 5️⃣ Run the notebook

Open `tools_agents.ipynb` in Jupyter or VS Code, select the `venv` kernel, and run the cells in order.

---

## 💬 **Example Queries**

```python
agent_executor.invoke({"input": "Tell me about langsmith"})            # 🌐 LangSmith RAG tool
agent_executor.invoke({"input": "What is Machine Learning"})           # 📚 Wikipedia tool
agent_executor.invoke({"input": "whats the paper 1706.03762 about?"})  # 📄 ArXiv tool
```

---

## 📁 **Project Structure**

```bash
├── tools_agents.ipynb      # Main notebook: tools, RAG retriever, agent and examples
├── app.py                  # App version (work in progress)
├── requirements.txt        # Dependencies
├── README.md               # Project documentation
├── .gitignore              # Keeps .env, venv/ and cache files out of git
└── .env                    # API keys (not committed)
```

---

## 🧠 **How the Search Engine Works**

### 📚 Wikipedia Tool
Answers general-knowledge questions with a short Wikipedia summary.

### 📄 ArXiv Tool
Finds research papers and their abstracts, by topic or by paper ID.

### 🌐 Custom RAG Retriever Tool
Turns a webpage into a space you can search:

- Loads the page with WebBaseLoader  
- Splits the text into chunks that overlap  
- Embeds the chunks with a HuggingFace model  
- Stores them in a FAISS vector index  
- Lets the agent query the retriever for the most relevant chunks  

### ⚡ Groq LLM (`openai/gpt-oss-120b`)
The reasoning engine behind the agent:

- Decides which tool to use, if any  
- Reads what the tools return  
- Writes the final answer  

### 📊 LangSmith
- Provides the `hwchase17/openai-functions-agent` prompt from the Hub  
- Can trace each tool call, reasoning step, latency, and input/output (add the optional keys above)  

---

## 📝 **Notes**

- The embedding model is set to `device="mps"` (Apple Silicon GPU). If that gives you an error, change it to `"cpu"`.  
- The FAISS index is built in memory every time the notebook runs. Nothing is saved to disk.  

---

### 🤝 **Contributing**

Issues and pull requests are welcome!
