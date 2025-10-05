# RAG + Pinecone with Gemini

This project demonstrates the implementation of **Retrieval-Augmented Generation (RAG)** using the **Pinecone Vector Database** and **Google Gemini AI** to answer questions based on PDF documents.

## Features

- ✅ **Document Loading**: Loads PDF documents using `PyPDFLoader`
- ✅ **Text Splitting**: Splits the document into optimal chunks
- ✅ **Vector Embedding**: Uses HuggingFace `sentence-transformers`
- ✅ **Vector Storage**: Stores embeddings in the Pinecone Vector Database
- ✅ **Question Answering**: Uses Google Gemini 2.5 Flash for QA
- ✅ **Environment Variables**: Uses `.env` for the security of API keys

## Prerequisites

Before running this project, ensure you have:

- Python 3.8+
- A Google Gemini API Key
- A Pinecone API Key
- Jupyter Notebook or Google Colab

## Installation

### 1\. Clone the Repository

```bash
git clone <repository-url>
cd rag-pinecone
```

### 2\. Install Dependencies

```bash
pip install langchain langchain-community langchain-pinecone sentence-transformers pinecone pypdf python-dotenv
```

### 3\. Setup Environment Variables

Create a `.env` file in the root directory:

```env
GOOGLE_API_KEY=your_google_api_key_here
PINECONE_API_KEY=your_pinecone_api_key_here
```

**Important**: Never commit the `.env` file to the repository. This file has already been added to `.gitignore`.

## Project Structure

```
rag-pinecone/
├── rag-pinecone.ipynb      # Main notebook
├── .env                    # Environment variables (do not commit)
├── .gitignore              # Git ignore file
└── README.md               # Project documentation
```

## How to Use

### 1\. Open Jupyter Notebook

```bash
jupyter notebook rag-pinecone.ipynb
```

### 2\. Run the Cells Sequentially

1.  **Install Dependencies** - Install all required libraries
2.  **Import Libraries** - Import all Python modules
3.  **Setup API Keys** - Load environment variables from `.env`
4.  **Create Index & Load Document** - Create a Pinecone index and load the PDF
5.  **Setup LLM** - Initialize Google Gemini
6.  **Query Document** - Ask a question based on the document

### 3\. Example Query

```python
query = "Where will GEMASTIK 2025 be held?"
response = qa_chain.invoke({"query": query})
print(response["result"])
```

## 🔧 Configuration

### Pinecone Settings

- **Index Name**: `rag-gemini-pinecone`
- **Dimension**: 384 (to match the `sentence-transformers` model)
- **Metric**: `cosine`
- **Cloud**: AWS
- **Region**: `us-east-1`

### Text Splitting

- **Chunk Size**: 1000 characters
- **Chunk Overlap**: 100 characters

### Embedding Model

- **Model**: `sentence-transformers/all-MiniLM-L6-v2`
- **Dimension**: 384

### LLM Model

- **Model**: Google Gemini 2.5 Flash
- **Temperature**: 0 (for consistent results)

## How RAG Works

1.  **Document Loading**: The PDF is loaded and converted to text.
2.  **Text Chunking**: The text is broken down into smaller chunks.
3.  **Embedding**: Each chunk is converted into a vector embedding.
4.  **Vector Storage**: The embeddings are stored in Pinecone.
5.  **Retrieval**: When a query is received, the system searches for the most relevant chunks.
6.  **Generation**: Gemini uses the relevant chunks to generate an answer.

## 📚 Resources

- [LangChain Documentation](https://docs.langchain.com/)
- [Pinecone Documentation](https://docs.pinecone.io/)
- [Google Gemini API](https://ai.google.dev/)
- [Sentence Transformers](https://www.sbert.net/)

## Contributing

1.  Fork the repository
2.  Create a feature branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the branch (`git push origin feature/AmazingFeature`)
5.  Create a Pull Request

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Author

- **Your Name** - [@your-github](https://github.com/your-github)

## Acknowledgments

- The LangChain team for their powerful RAG framework
- Pinecone for their fast vector database
- Google for the Gemini AI model
- HuggingFace for the pre-trained embedding models

---
