# End-to-End Medical ChatBot

A production-ready medical question-answering chatbot powered by LangChain, Pinecone vector database, and OpenAI's GPT models. This application combines retrieval-augmented generation (RAG) with domain-specific medical knowledge to provide accurate, context-aware answers to medical queries.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [API Endpoints](#api-endpoints)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Features

- **Medical Knowledge Base**: Processes PDF documents containing medical information
- **Semantic Search**: Uses HuggingFace embeddings for intelligent document retrieval
- **RAG Pipeline**: Combines retrieval and generation for accurate, context-grounded responses
- **Web Interface**: User-friendly Flask-based chat UI for easy interaction
- **Scalable Architecture**: Built with LangChain for extensibility and LLM flexibility
- **Temperature Control**: Configurable response creativity (temperature = 0.4 for consistency)
- **Token Limiting**: Capped at 500 tokens per response for concise answers

## Architecture

```
User Input (Web UI)
    ↓
Flask Application (app.py)
    ↓
HuggingFace Embeddings (sentence-transformers/all-MiniLM-L6-v2)
    ↓
Pinecone Vector Store (Semantic Search)
    ↓
LangChain RAG Chain
    ├─ Document Retrieval (Top 3 similar documents)
    └─ OpenAI LLM (GPT with 0.4 temperature)
    ↓
Response Generation
    ↓
User Response (Web UI)
```

## Prerequisites

- Python 3.8 or higher
- Pinecone account and API key ([https://www.pinecone.io](https://www.pinecone.io))
- OpenAI API key ([https://platform.openai.com](https://platform.openai.com))
- HuggingFace account (optional, for custom embeddings)
- Medical PDF documents for the knowledge base

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd End-to-End-Medical-ChatBot
```

### 2. Create a Virtual Environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### Key Dependencies

- **langchain**: Framework for building LLM applications
- **flask**: Web framework for the chat interface
- **pinecone[grpc]**: Vector database for semantic search
- **sentence-transformers**: HuggingFace embeddings model
- **langchain-openai**: OpenAI integration with LangChain
- **pypdf**: PDF document loading and processing
- **python-dotenv**: Environment variable management

## Configuration

### 1. Create Environment Variables

Create a `.env` file in the project root:

```bash
PINECONE_API_KEY=your_pinecone_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
```

### 2. Prepare Medical Documents

Place your PDF files in the `Data/` directory:

```
End-to-End-Medical-ChatBot/
└── Data/
    ├── medical_doc1.pdf
    ├── medical_doc2.pdf
    └── ...
```

### 3. Set Up Pinecone Index

Create a Pinecone index named `medicalbot` with the following specifications:
- **Dimensions**: 384 (from the all-MiniLM-L6-v2 model)
- **Metric**: Cosine similarity

## Usage

### 1. Index Your Medical Documents

First, populate the Pinecone vector store with your medical documents:

```bash
python store_index.py
```

This process will:
- Load all PDFs from the `Data/` directory
- Split documents into 500-character chunks (with 20-character overlap)
- Generate embeddings using HuggingFace sentence-transformers
- Upload embeddings to your Pinecone index

### 2. Start the Flask Application

```bash
python app.py
```

The application will start on `http://localhost:8080`

### 3. Access the Web Interface

Open your browser and navigate to:
```
http://localhost:8080
```

### 4. Ask Medical Questions

Type your medical questions in the chat interface. The chatbot will:
1. Search your knowledge base for relevant documents
2. Retrieve the top 3 most similar medical references
3. Generate a concise answer (max 3 sentences, 500 tokens)

## Project Structure

```
End-to-End-Medical-ChatBot/
├── app.py                          # Flask application & main entry point
├── store_index.py                  # Script to index PDF documents in Pinecone
├── template.py                     # Template utilities
├── test.py                         # Test suite
├── requirements.txt                # Project dependencies
├── README.md                       # This file
├── LICENSE                         # Project license
├── Data/                           # Medical PDF documents
├── src/
│   ├── __init__.py                # Package initializer
│   ├── helper.py                  # Helper functions for PDF loading & embeddings
│   ├── prompt.py                  # System prompts for the LLM
│   └── prompt.py                  # LLM prompt templates
├── static/
│   └── style.css                  # CSS styling for web interface
├── templates/
│   └── chat.html                  # HTML template for chat UI
└── research/
    └── trials.ipynb               # Jupyter notebook for experimentation
```

## How It Works

### 1. Document Processing (`src/helper.py`)

- **PDF Loading**: Uses PyPDFLoader to extract text from medical documents
- **Text Chunking**: Splits documents into manageable 500-character chunks with 20-character overlap
- **Embeddings**: Converts text chunks into 384-dimensional vectors using HuggingFace's all-MiniLM-L6-v2 model

### 2. Vector Storage (Pinecone)

- Embeddings are stored in the Pinecone vector database
- Index name: `medicalbot`
- Supports fast semantic similarity search

### 3. Query Processing (LangChain RAG)

```python
# 1. Retrieve similar documents
retriever = docsearch.as_retriever(search_type="similarity", search_kwargs={"k":3})

# 2. Create RAG chain
question_answer_chain = create_stuff_documents_chain(llm, prompt)
rag_chain = create_retrieval_chain(retriever, question_answer_chain)

# 3. Invoke with user query
response = rag_chain.invoke({"input": user_query})
```

### 4. Response Generation

- Uses OpenAI GPT with temperature 0.4 (balanced, deterministic responses)
- Maximum 500 tokens per response
- System prompt ensures concise, factual medical answers

## API Endpoints

### `GET/POST /`
- **Description**: Serves the main chat interface
- **Response**: HTML page with chat UI

### `GET/POST /get`
- **Description**: Processes user queries
- **Parameters**:
  - `msg` (string): User's medical question
- **Response**: JSON string containing the chatbot's answer
- **Example**:
  ```bash
  curl -X POST http://localhost:8080/get -d "msg=What are the symptoms of diabetes?"
  ```

## Configuration Details

### LLM Settings

- **Model**: OpenAI GPT (default)
- **Temperature**: 0.4 (favors consistency over creativity)
- **Max Tokens**: 500 (concise responses)

### Retrieval Settings

- **Search Type**: Similarity search
- **Top K**: 3 (retrieves top 3 most relevant documents)
- **Embedding Model**: sentence-transformers/all-MiniLM-L6-v2

### System Prompt

The chatbot uses the following system prompt:
```
You are an assistant for question-answering tasks. Use the following pieces of 
retrieved context to answer the question. If you don't know the answer, say that 
you don't know. Use three sentences maximum and keep the answer concise.
```

## Troubleshooting

### Issue: Pinecone Connection Error
**Solution**: Verify that:
- `PINECONE_API_KEY` is correctly set in `.env`
- Pinecone account is active
- Index `medicalbot` exists and is accessible
- Network connectivity is available

### Issue: No Documents Found
**Solution**:
- Ensure PDF files are in the `Data/` directory
- Run `python store_index.py` to index documents
- Check Pinecone dashboard to confirm documents were uploaded

### Issue: OpenAI API Error
**Solution**:
- Verify `OPENAI_API_KEY` is valid and has available credits
- Check rate limits on your OpenAI account
- Ensure API key has permission for chat completions

### Issue: Slow Response Times
**Solution**:
- Reduce the number of chunks retrieved (modify `k` parameter)
- Use a lighter embedding model
- Optimize Pinecone index settings
- Consider caching frequent queries

### Issue: Poor Answer Quality
**Solution**:
- Improve source documents in the `Data/` directory
- Adjust the system prompt in `src/prompt.py`
- Tune the temperature parameter (higher for more creative, lower for deterministic)
- Increase the number of retrieved documents (`k` value)

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `PINECONE_API_KEY` | Your Pinecone API key | Yes |
| `OPENAI_API_KEY` | Your OpenAI API key | Yes |

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the LICENSE file in the repository.
