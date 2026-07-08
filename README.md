# NLP_RAG

This is a minimal implementation of a Retrieval-Augmented Generation (RAG) pipeline for intelligent question answering.

---

## 🛠️ Tech Stack & Dependencies

This project is built using a robust stack of Python libraries tailored for Natural Language Processing (NLP), Artificial Intelligence, and RAG architectures:

### 1. Web Frameworks & User Interfaces
- **FastAPI**: Used to build high-performance, asynchronous web APIs for backend services.
- **Uvicorn**: An ASGI server implementation used to run and serve the FastAPI application.
- **Streamlit**: Utilized for creating quick, interactive, and user-friendly web frontends to test the RAG pipeline.

### 2. AI Frameworks & Embeddings
- **Google GenAI**: Integrates advanced Gemini frontier models for generative text tasks.
- **Transformers (Hugging Face)**: Provides seamless access to state-of-the-art open-source LLMs.
- **Sentence-Transformers**: Used to generate dense vector embeddings for highly accurate text semantic search.
- **PyTorch & Torchvision**: The underlying deep learning framework powering tensor computations and model weights.

### 3. NLP & Vector Storage
- **ChromaDB**: An open-source, developer-friendly vector database used to store and retrieve document embeddings.
- **SpaCy**: Implemented for advanced Natural Language Processing tasks like tokenization and entity recognition.
- **PyPDF**: Used to extract clean text data from uploaded PDF documents.

### 4. Data Science & Environment Utilities
- **Pandas & NumPy**: Essential libraries leveraged for structural data manipulation, mathematical operations, and matrix array processing.
- **Scikit-Learn**: Used for supplemental machine learning tasks, data splitting, and statistical evaluation.
- **Matplotlib**: Integrated to plot data graphs, track training curves, or visualize data splits.
- **Python-Dotenv**: Manages configuration settings and sensitive API keys securely via environmental `.env` files.

---

## 🚀 Getting Started

1. To install all the required dependencies at once, run the following command in your terminal:
   ```bash
   python -m pip install -r requiremets.txt
   ```
## 🔑 Environment Variables Setup

Before running the application, you need to configure your environment variables for database connections and AI models.

1. Locate the `.env.example` file in the root directory.
2. Create a copy of this file and rename it to exactly `.env`:
   ```bash
   cp .env.example .env
   ```
3. Open the newly created `.env` file and fill in your actual credentials:
   - **Address_Name**: The host address for your database connection (e.g., `localhost` or your Docker container IP).
   - **API_Key**: Your official Google Gemini API Key to enable generative AI features.
   - **version**: The current version release of the application (e.g., `1.0.0`).

> ⚠️ **Important**: Never commit your `.env` file to GitHub. It contains sensitive keys and is already added to `.gitignore`.
