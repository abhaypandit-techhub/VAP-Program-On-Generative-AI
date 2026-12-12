# VAP Program - Generative AI

A practical, module-based repository for learning and implementing core concepts in Generative AI, Large Language Models (LLMs), LangChain, Retrieval-Augmented Generation (RAG), embeddings, vector databases, and AI agents.

This project was developed as part of a Value Added Program (VAP) and combines conceptual study materials with executable Python examples.

## Highlights

- Hands-on examples for Hugging Face and Google Gemini models
- Interactive LLM chatbot implementations
- LangChain prompt templates and model chains
- PDF and text document loading
- Recursive text splitting and chunking strategies
- Embeddings, FAISS vector search, and document retrieval
- Context-grounded RAG chatbot
- Tool-enabled AI agent with calculator and weather capabilities
- Course presentation and reference materials in PDF/PPTX format

## Learning Modules

| Module | Description |
| --- | --- |
| `01_LLM` | Introduction to LLM pipelines using Hugging Face Transformers and an interactive chatbot |
| `02_Langchain` | LangChain prompt templates, pipeline integration, and structured response chains |
| `03_RAG` | Document loading, text splitting, embeddings, vector storage, retrieval, and RAG |
| `04_Agent` | Gemini-powered conversational agent with LangChain tools |
| `Gen-AI-NOTES` | Study materials covering Generative AI, prompting, LLMs, LangChain, and RAG |

## Technology Stack

- **Language:** Python 3
- **LLM Framework:** LangChain
- **Models:** Google Gemini, Hugging Face Qwen, and Flan-T5
- **Machine Learning:** Hugging Face Transformers
- **Embeddings:** Google Generative AI Embeddings
- **Vector Database:** FAISS
- **Document Processing:** PyPDFLoader, LangChain text splitters
- **Environment Management:** python-dotenv

## Repository Structure

```text
VAP-Program-On-Generative-AI/
├── 01_LLM/
│   ├── llm.py
│   ├── llm2.py
│   └── requirements.txt
├── 02_Langchain/
│   ├── app.py
│   ├── prac1.py
│   └── prac2.py
├── 03_RAG/
│   ├── Doc_Loaders/
│   ├── Text_Splitters/
│   └── vector/
├── 04_Agent/
│   ├── first_agent.py
│   └── .env.example
├── Gen-AI-NOTES/
│   ├── 01_GEN  A  I .pptx
│   ├── 02_Prompt_Engineering.pptx
│   ├── 03_LLM.pdf
│   ├── 04_BERT_GPT_T5.pptx
│   ├── 05_Langchain.pdf
│   └── 06_RAG.pptx
├── Langrequirement.txt
└── README.md
```

## Prerequisites

- Python 3.10 or later
- `pip` or Conda
- Internet access for downloading Hugging Face models
- A Google AI API key for Gemini and Google Generative AI Embeddings
- Optional: a virtual environment or Conda environment

## Installation

Clone the repository:

```bash
git clone https://github.com/abhaypandit-techhub/VAP-Program-On-Generative-AI.git
cd VAP-Program-On-Generative-AI
```

Create and activate a virtual environment:

```bash
python -m venv .venv
```

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

Install the available dependency set:

```bash
pip install -r Langrequirement.txt
```

The LLM module also contains a separate requirements file:

```bash
pip install -r 01_LLM/requirements.txt
```

## Environment Configuration

Gemini and Google Embedding examples require an API key. Create a `.env` file in the directory containing the script and add:

```env
GOOGLE_API_KEY=your_api_key_here
```

Never commit real API keys or credentials to GitHub. Add `.env` files to `.gitignore` and rotate a key immediately if it is exposed.

## Running the Examples

### 1. Basic Hugging Face LLM

```bash
python 01_LLM/llm.py
```

Enter a question when prompted. The example uses `google/flan-t5-small`.

### 2. Interactive Hugging Face Chatbot

```bash
python 01_LLM/llm2.py
```

Type `exit` to stop the chatbot. This example uses `google/flan-t5-large`.

### 3. LangChain Teaching Assistant

```bash
cd 02_Langchain
python app.py
```

Enter a topic to receive a structured response containing a definition, explanation, and example.

### 4. Document RAG Chatbot

```bash
cd 03_RAG/vector
python com_rag.py
```

The script loads `mydocument.pdf`, creates document chunks, generates embeddings, builds a FAISS vector store, and answers questions only from the provided document context.

### 5. AI Agent

```bash
cd 04_Agent
python first_agent.py
```

The agent supports conversational queries and demonstrates tool usage for calculations and a sample city weather lookup.

## Key Concepts Demonstrated

- Transformer-based text generation
- Prompt templates and prompt chaining
- Retrieval-Augmented Generation
- Document loading and text splitting
- Semantic embeddings
- Similarity search with FAISS
- Context-grounded answer generation
- Tool-calling AI agent workflows
- Environment-based API credential management

## Responsible AI

- Validate outputs before using generated content in production systems.
- Keep users informed when interacting with AI-generated responses.
- Avoid using training or sample files that contain confidential or regulated data.
- Do not rely on demo weather data or agent responses as real-time authoritative sources.
- Apply appropriate human review, access controls, and observability for deployment scenarios.

## Learning Outcomes

By reviewing this repository, learners gain practical familiarity with:

- Building and running LLM applications in Python
- Connecting Hugging Face models through LangChain
- Creating prompts and structured chains
- Implementing a RAG pipeline
- Working with document loaders, splitters, embeddings, and vector stores
- Creating a basic tool-enabled AI agent

## Contributing

Contributions that improve examples, add documentation, or fix issues are welcome.

1. Fork the repository.
2. Create a focused feature branch.
3. Make and test your changes.
4. Submit a pull request with a clear description.

## Author

**Abhay Pandit**

GitHub: [@abhaypandit-techhub](https://github.com/abhaypandit-techhub)

## License

No license has been declared for this repository. Use and distribution of the project may require permission from the repository owner.
