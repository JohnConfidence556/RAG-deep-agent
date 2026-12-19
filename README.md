# RAG Deep Agents

A documentation Q&A system built with **LangChain Deep Agents, Retrieval-Augmented Generation (RAG), and multi-agent orchestration**.

The project retrieves relevant information from LangChain documentation, stores the retrieved chunks in an agent-accessible filesystem, and delegates document analysis to specialized subagents before synthesizing a final response.

## Overview

Large documentation collections can make it difficult to find accurate answers to specific technical questions.

This project explores how RAG and multi-agent systems can work together to solve that problem.

Rather than simply retrieving relevant document chunks and passing everything directly to one LLM, the system uses a Deep Agent as an orchestrator. It searches the documentation corpus, saves retrieved chunks as files, delegates their analysis to specialized subagents, and combines their findings into a response.

## How It Works

The system follows this workflow:

1. **Document Loading:** Fetches selected LangChain documentation pages.
2. **Text Splitting:** Breaks documents into smaller, overlapping chunks using `RecursiveCharacterTextSplitter`.
3. **Embedding Generation:** Converts document chunks into vector representations using a Hugging Face sentence-transformer model.
4. **Vector Indexing:** Stores embeddings and documents in an `InMemoryVectorStore`.
5. **Retrieval:** A custom `search_documentation` tool retrieves the most relevant chunks based on semantic similarity.
6. **File Storage:** Saves retrieved chunks to the Deep Agent's filesystem.
7. **Subagent Delegation:** The main agent delegates individual document chunks to specialized chunk-analyst subagents.
8. **Response Synthesis:** The main agent combines the subagents' findings into a final answer.

## Architecture

```text
                  User Query
                      |
                      v
              Main Deep Agent
                      |
                      v
             search_documentation
                      |
                      v
              Vector Store Search
                      |
                Top 4 Chunks
                      |
                      v
             Agent Filesystem
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Analyst 1   Analyst 2   Analyst 3
          |           |           |
          v           v           v
       Analysis    Analysis    Analysis
          |           |           |
          +-----------+-----------+
                      |
                      v
              Main Deep Agent
                      |
                      v
               Final Answer
```

*Architecture illustrates the intended workflow; the number of subagent tasks depends on the number of retrieved chunks and the orchestration instructions.*

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| LangChain | Document processing and LLM integration |
| LangChain Deep Agents | Agent orchestration and subagent delegation |
| Groq | LLM inference |
| Hugging Face | Text embeddings |
| Sentence Transformers | Semantic embedding model |
| InMemoryVectorStore | Vector storage and similarity search |
| LangSmith | LLM tracing and observability |
| Requests | Fetching documentation pages |

## Models

**Chat model**

- Provider: Groq
- Model: `openai/gpt-oss-120b`

**Embedding model**

- `sentence-transformers/all-MiniLM-L6-v2`

The project uses separate models for generation and embeddings. Groq handles language generation, while the Hugging Face model converts documents and queries into vector representations for semantic retrieval.

## Project Structure

```text
RAG-deep-agents/
│
├── agent.py
├── .env
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.11 or later
- A Groq API key
- A LangSmith account and API key

### 1. Clone the repository

```bash
git clone https://github.com/JohnConfidence556/RAG-deep-agent.git

cd RAG-deep-agents
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install deepagents langchain-groq langchain-text-splitters requests numpy sentence-transformers langchain-huggingface python-dotenv
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key

LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=rag-deep-agents
```

Keep your API keys private. Never commit your `.env` file.

### 5. Run the application

```bash
python agent.py
```

The application will:

- Load the selected LangChain documentation pages.
- Split and embed the documents.
- Build the in-memory vector index.
- Execute the example documentation query.
- Retrieve relevant chunks and delegate their analysis.

## Observability with LangSmith

LangSmith is configured to trace agent execution and provide visibility into the system's internal operations.

It can help inspect:

- LLM calls and responses.
- Tool invocations and their inputs/outputs.
- Agent execution traces.
- Subagent activity.
- Execution latency and errors.

Set `LANGSMITH_TRACING=true` and configure your API key to enable tracing.

Visit [LangSmith](https://smith.langchain.com/) to inspect recorded executions.

## Current Limitations

This is an experimental learning project, and it has some limitations:

- **In-memory vector storage:** The vector index is rebuilt when the application runs and is not persisted across restarts.
- **Documentation coverage:** Only selected LangChain documentation pages are indexed.
- **Retrieval quality:** Similarity search retrieves a fixed number of chunks, which may not always provide sufficient context.
- **Evaluation:** Retrieval relevance and answer quality still require systematic evaluation.
- **Execution model:** The current implementation uses synchronous agent invocation rather than live streaming.

## Learning Objectives

This project explores several important AI engineering concepts:

- Building RAG pipelines.
- Semantic search and vector embeddings.
- Agent orchestration with LangChain Deep Agents.
- Subagent delegation and parallel task execution.
- Agent filesystem and backend integration.
- LLM observability with LangSmith.
- Designing systems that separate retrieval, analysis, and synthesis.

## Future Improvements

- Introduce persistent vector storage.
- Implement proper streaming of agent and subagent events.
- Add retrieval and response evaluation.
- Improve source attribution and citation accuracy.
- Add a user-facing API with FastAPI.
- Expand the documentation corpus.

## Author

**John Confidence Bello**

AI/ML Engineer interested in building reliable LLM applications, RAG systems, and multi-agent architectures.

- GitHub: [@JohnConfidence556](https://github.com/JohnConfidence556)
- LinkedIn: [John Confidence Bello](https://www.linkedin.com/in/john-confidence-bello/)

---

*Built as a hands-on exploration of RAG, Deep Agents, and multi-agent orchestration.*