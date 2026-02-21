# Lab-Statement-Introduction-to-Creating-RAGs-Retrieval-Augmented-Generators-
Lab para RAG

# Retrieval-Augmented Generation (RAG) – Local Implementation

This project implements a Retrieval-Augmented Generator (RAG) using LangChain, Ollama (llama3), HuggingFace embeddings, and Chroma as a local vector database. 

The system retrieves relevant document chunks from a vector store and provides them as context to a Large Language Model (LLM) to improve the factual accuracy of generated responses.

---

# Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

---

# Prerequisites

You need the following installed on your system:

- Python 3.10+
- Ollama
- Git
- pip (Python package manager)

### Install Python
Download from:
https://www.python.org/downloads/

### Install Ollama
Download from:
https://ollama.com/

After installation, verify:
## ollama --version

---

# Installing

Follow these steps to set up the development environment.

## 1. Clone the repository
git clone <your-repository-url>
cd <repository-folder>

## 2. Create a virtual environment
A virtual encivoment whith venv using phyton


## 4. Install dependencies
pip install -r requirements.txt

## 5. Download the LLM model
ollama pull llama3

## 6. Start Jupyter Notebook

Open `rag_local.ipynb` and execute all cells.

---

## Example Usage

After running the notebook, you can test queries like:
What is Retrieval-Augmented Generation?

The system retrieves relevant document chunks and generates a contextualized answer using the local LLM.

---

# Running the tests

This project does not include automated unit tests. However, functionality can be validated through end-to-end testing within the notebook.

---

## End-to-End Tests

These tests validate:

- Document loading
- Text splitting
- Embedding generation
- Vector storage
- Retrieval mechanism
- LLM response generation

Example test inside the notebook:
query = "Explain what RAG is."
qa.invoke(query)
![alt text](image.png)

This verifies that the entire RAG pipeline works correctly.

---

## Coding Style Tests

The project follows:

- Modular structure
- Clear separation of components
- Descriptive section headers in the notebook
- Python best practices


To check code style consistency.

---

# Deployment

This project is designed for local execution.

To deploy in a live system, you would need:

- A server with Ollama installed
- A production-ready API wrapper (e.g., FastAPI)
- A persistent vector database configuration

For academic purposes, local deployment is sufficient.

---

# Built With

- LangChain – LLM application framework
- Ollama – Local LLM runtime
- llama3 – Large Language Model
- HuggingFace Embeddings – Text embeddings
- Chroma – Vector database
- Jupyter Notebook – Interactive development environment

---

# Contributing

This is an academic project. Contributions are not currently open.

---

# Versioning

This project follows Semantic Versioning (SemVer).

Current version: 1.0.0

---

# Authors

Diego Rozo – Initial implementation

---

# License

This project is licensed under the MIT License.

---

# Acknowledgments

- LangChain documentation
- Ollama documentation
- Open-source LLM community
- Academic resources on Retrieval-Augmented Generation

