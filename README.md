# CodesInNotes — AI Engineering Course Notebooks

Practical Jupyter Notebooks (`CodesInNotes`) extracted from the **AI Engineering Course** at **Fireblaze AI School**, organized sequentially from foundational LLM engineering and AI-assisted development through RAG, autonomous agents, Model Context Protocol (MCP), and hands-on labs.

---

## Tech Stack & Environment

- **Runtime:** Python `3.11+` (isolated virtual environments such as `course_env`)
- **LLM & Model SDKs:** Groq Cloud (`https://api.groq.com/openai/v1`), OpenAI Python SDK
- **Validation & Orchestration:** Pydantic `v2`, LangChain `1.x`, LangGraph, LlamaIndex `0.14.x`
- **Retrieval & Search:** ChromaDB, `LocalHashEmbeddings` (`blake2b`), BM25, Reciprocal Rank Fusion (RRF), Cross-Encoder Reranking, Overlap Reranker, `pypdf`
- **Protocols, APIs & Testing:** Official MCP Python SDK `v2`, FastAPI, Uvicorn, SQLite, `pytest`, Frankfurter API, REST Countries API

---

## Repository Structure

```text
CodesInNotes/
├───Unit-1
│       Unit_01_Topic_01_LLM_Fundamentals.ipynb
│       Unit_01_Topic_02_Prompt_Engineering.ipynb
│       Unit_01_Topic_03_Structured_Outputs_and_Data_Validation.ipynb
│       Unit_01_Topic_04_Tool_and_Function_Calling.ipynb
│       Unit_01_Topic_05_Building_AI_Applications_with_Python.ipynb
│
├───Unit-2
│       Unit_02_Topic_01_AI_Coding_Assistant_Landscape.ipynb
│       Unit_02_Topic_02_Effective_AI_Assisted_Development_Workflows.ipynb
│       Unit_02_Topic_03_Spec_Driven_Development.ipynb
│       Unit_02_Topic_04_AI_for_Refactoring_Testing_Review_and_Documentation.ipynb
│       Unit_02_Topic_05_Rolling_Out_AI_Tools_in_a_Team.ipynb
│
├───Unit-3
│       Unit_03_Topic_01_Introduction_to_Retrieval_Augmented_Generation_RAG.ipynb
│       Unit_03_Topic_02_Document_Ingestion_and_Chunking.ipynb
│       Unit_03_Topic_03_Embeddings_and_Vector_Databases.ipynb
│       Unit_03_Topic_04_Retrieval_Quality_and_Optimization.ipynb
│       Unit_03_Topic_05_RAG_Frameworks.ipynb
│       Unit_03_Topic_06_Enterprise_RAG_Applications.ipynb
│       Unit_03_Topic_07_RAG_Evaluation_Fundamentals.ipynb
│
├───Unit-4
│       Unit_04_Topic_01_Fundamentals_of_AI_Agents.ipynb
│       Unit_04_Topic_02_Agent_Workflows_with_LangChain_and_LangGraph.ipynb
│       Unit_04_Topic_03_Model_Context_Protocol_MCP.ipynb
│       Unit_04_Topic_04_Multi_Agent_Systems_and_Orchestration.ipynb
│       Unit_04_Topic_05_Agentic_Software_Development_Lifecycle_SDLC.ipynb
│       Unit_04_Topic_06_Reliability_and_Human_in_the_Loop_Systems.ipynb
│
└───Unit-5
        Unit_05_Topic_01_LLM_and_Prompt_Engineering_Practical.ipynb
        Unit_05_Topic_02_Structured_Outputs_and_Function_Calling_Lab.ipynb
        Unit_05_Topic_03_AI_Assisted_Application_Development.ipynb
        Unit_05_Topic_04_RAG_Application_Development_Lab.ipynb
        Unit_05_Topic_05_Advanced_RAG_Implementation.ipynb
        Unit_05_Topic_06_AI_Agent_and_Multi_Agent_Development_Lab.ipynb
        Unit_05_Topic_07_MCP_Integration_and_Final_Mini_Project.ipynb
```

---

## Curriculum Index

### Unit 1 — AI Engineering Foundations
| Topic | Notebook |
| :--- | :--- |
| 1.1 LLM Fundamentals | [`Unit-1/Unit_01_Topic_01_LLM_Fundamentals.ipynb`](Unit-1/Unit_01_Topic_01_LLM_Fundamentals.ipynb) |
| 1.2 Prompt Engineering | [`Unit-1/Unit_01_Topic_02_Prompt_Engineering.ipynb`](Unit-1/Unit_01_Topic_02_Prompt_Engineering.ipynb) |
| 1.3 Structured Outputs and Data Validation | [`Unit-1/Unit_01_Topic_03_Structured_Outputs_and_Data_Validation.ipynb`](Unit-1/Unit_01_Topic_03_Structured_Outputs_and_Data_Validation.ipynb) |
| 1.4 Tool and Function Calling | [`Unit-1/Unit_01_Topic_04_Tool_and_Function_Calling.ipynb`](Unit-1/Unit_01_Topic_04_Tool_and_Function_Calling.ipynb) |
| 1.5 Building AI Applications with Python | [`Unit-1/Unit_01_Topic_05_Building_AI_Applications_with_Python.ipynb`](Unit-1/Unit_01_Topic_05_Building_AI_Applications_with_Python.ipynb) |

### Unit 2 — AI-Assisted Development Tools
| Topic | Notebook |
| :--- | :--- |
| 2.1 AI Coding Assistant Landscape | [`Unit-2/Unit_02_Topic_01_AI_Coding_Assistant_Landscape.ipynb`](Unit-2/Unit_02_Topic_01_AI_Coding_Assistant_Landscape.ipynb) |
| 2.2 Effective AI-Assisted Development Workflows | [`Unit-2/Unit_02_Topic_02_Effective_AI_Assisted_Development_Workflows.ipynb`](Unit-2/Unit_02_Topic_02_Effective_AI_Assisted_Development_Workflows.ipynb) |
| 2.3 Spec-Driven Development | [`Unit-2/Unit_02_Topic_03_Spec_Driven_Development.ipynb`](Unit-2/Unit_02_Topic_03_Spec_Driven_Development.ipynb) |
| 2.4 AI for Refactoring, Testing, Review and Documentation | [`Unit-2/Unit_02_Topic_04_AI_for_Refactoring_Testing_Review_and_Documentation.ipynb`](Unit-2/Unit_02_Topic_04_AI_for_Refactoring_Testing_Review_and_Documentation.ipynb) |
| 2.5 Rolling Out AI Tools in a Team | [`Unit-2/Unit_02_Topic_05_Rolling_Out_AI_Tools_in_a_Team.ipynb`](Unit-2/Unit_02_Topic_05_Rolling_Out_AI_Tools_in_a_Team.ipynb) |

### Unit 3 — RAG and Vector Databases
| Topic | Notebook |
| :--- | :--- |
| 3.1 Introduction to Retrieval-Augmented Generation (RAG) | [`Unit-3/Unit_03_Topic_01_Introduction_to_Retrieval_Augmented_Generation_RAG.ipynb`](Unit-3/Unit_03_Topic_01_Introduction_to_Retrieval_Augmented_Generation_RAG.ipynb) |
| 3.2 Document Ingestion and Chunking | [`Unit-3/Unit_03_Topic_02_Document_Ingestion_and_Chunking.ipynb`](Unit-3/Unit_03_Topic_02_Document_Ingestion_and_Chunking.ipynb) |
| 3.3 Embeddings and Vector Databases | [`Unit-3/Unit_03_Topic_03_Embeddings_and_Vector_Databases.ipynb`](Unit-3/Unit_03_Topic_03_Embeddings_and_Vector_Databases.ipynb) |
| 3.4 Retrieval Quality and Optimization | [`Unit-3/Unit_03_Topic_04_Retrieval_Quality_and_Optimization.ipynb`](Unit-3/Unit_03_Topic_04_Retrieval_Quality_and_Optimization.ipynb) |
| 3.5 RAG Frameworks | [`Unit-3/Unit_03_Topic_05_RAG_Frameworks.ipynb`](Unit-3/Unit_03_Topic_05_RAG_Frameworks.ipynb) |
| 3.6 Enterprise RAG Applications | [`Unit-3/Unit_03_Topic_06_Enterprise_RAG_Applications.ipynb`](Unit-3/Unit_03_Topic_06_Enterprise_RAG_Applications.ipynb) |
| 3.7 RAG Evaluation Fundamentals | [`Unit-3/Unit_03_Topic_07_RAG_Evaluation_Fundamentals.ipynb`](Unit-3/Unit_03_Topic_07_RAG_Evaluation_Fundamentals.ipynb) |

### Unit 4 — AI Agents, MCP and Multi-Agent Orchestration
| Topic | Notebook |
| :--- | :--- |
| 4.1 Fundamentals of AI Agents | [`Unit-4/Unit_04_Topic_01_Fundamentals_of_AI_Agents.ipynb`](Unit-4/Unit_04_Topic_01_Fundamentals_of_AI_Agents.ipynb) |
| 4.2 Agent Workflows with LangChain and LangGraph | [`Unit-4/Unit_04_Topic_02_Agent_Workflows_with_LangChain_and_LangGraph.ipynb`](Unit-4/Unit_04_Topic_02_Agent_Workflows_with_LangChain_and_LangGraph.ipynb) |
| 4.3 Model Context Protocol (MCP) | [`Unit-4/Unit_04_Topic_03_Model_Context_Protocol_MCP.ipynb`](Unit-4/Unit_04_Topic_03_Model_Context_Protocol_MCP.ipynb) |
| 4.4 Multi-Agent Systems and Orchestration | [`Unit-4/Unit_04_Topic_04_Multi_Agent_Systems_and_Orchestration.ipynb`](Unit-4/Unit_04_Topic_04_Multi_Agent_Systems_and_Orchestration.ipynb) |
| 4.5 Agentic Software Development Lifecycle (SDLC) | [`Unit-4/Unit_04_Topic_05_Agentic_Software_Development_Lifecycle_SDLC.ipynb`](Unit-4/Unit_04_Topic_05_Agentic_Software_Development_Lifecycle_SDLC.ipynb) |
| 4.6 Reliability and Human-in-the-Loop Systems | [`Unit-4/Unit_04_Topic_06_Reliability_and_Human_in_the_Loop_Systems.ipynb`](Unit-4/Unit_04_Topic_06_Reliability_and_Human_in_the_Loop_Systems.ipynb) |

### Unit 5 — AI Engineering Hands-on Labs & Projects
| Topic | Notebook |
| :--- | :--- |
| 5.1 LLM and Prompt Engineering Practical | [`Unit-5/Unit_05_Topic_01_LLM_and_Prompt_Engineering_Practical.ipynb`](Unit-5/Unit_05_Topic_01_LLM_and_Prompt_Engineering_Practical.ipynb) |
| 5.2 Structured Outputs and Function Calling Lab | [`Unit-5/Unit_05_Topic_02_Structured_Outputs_and_Function_Calling_Lab.ipynb`](Unit-5/Unit_05_Topic_02_Structured_Outputs_and_Function_Calling_Lab.ipynb) |
| 5.3 AI-Assisted Application Development | [`Unit-5/Unit_05_Topic_03_AI_Assisted_Application_Development.ipynb`](Unit-5/Unit_05_Topic_03_AI_Assisted_Application_Development.ipynb) |
| 5.4 RAG Application Development Lab | [`Unit-5/Unit_05_Topic_04_RAG_Application_Development_Lab.ipynb`](Unit-5/Unit_05_Topic_04_RAG_Application_Development_Lab.ipynb) |
| 5.5 Advanced RAG Implementation | [`Unit-5/Unit_05_Topic_05_Advanced_RAG_Implementation.ipynb`](Unit-5/Unit_05_Topic_05_Advanced_RAG_Implementation.ipynb) |
| 5.6 AI Agent and Multi-Agent Development Lab | [`Unit-5/Unit_05_Topic_06_AI_Agent_and_Multi_Agent_Development_Lab.ipynb`](Unit-5/Unit_05_Topic_06_AI_Agent_and_Multi_Agent_Development_Lab.ipynb) |
| 5.7 MCP Integration and Final Mini Project | [`Unit-5/Unit_05_Topic_07_MCP_Integration_and_Final_Mini_Project.ipynb`](Unit-5/Unit_05_Topic_07_MCP_Integration_and_Final_Mini_Project.ipynb) |

---

## Quick Start

1. **Create and activate a virtual environment** (Python `3.11+`):
   ```bash
   python -m venv course_env
   # Windows PowerShell
   .\course_env\Scripts\Activate.ps1
   # macOS / Linux
   source course_env/bin/activate
   ```
2. **Configure environment variables** (never commit real API keys or `.env` files):
   ```powershell
   $env:GROQ_API_KEY="your_groq_api_key_here"
   $env:GROQ_BASE_URL="https://api.groq.com/openai/v1"
   $env:GROQ_MODEL="openai/gpt-oss-20b"
   ```
3. **Launch Jupyter** and open any notebook from `Unit-1` through `Unit-5`:
   ```bash
   jupyter notebook
   ```
