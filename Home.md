Home

Constraint | Recommendation
-- | --
Data privacy (e.g., legal/medical) | 🟢 Local embeddings (Ollama, HuggingFace)
Budget limits | 🟢 Open-source / local models
Need for high accuracy | 🟢 Hosted embeddings like OpenAI or Cohere
Real-time performance | 🟢 Smaller models like MiniLM or hosted APIs with GPUs
Multilingual support | 🟢 LaBSE, Cohere, mBERT, USE (multilingual)
Custom domain knowledge | 🟢 Fine-tuned local embeddings or domain-specific models




Cloud 

Provider | Strengths | Example
-- | -- | --
OpenAI | Best-in-class accuracy, fast, easy to use | text-embedding-3-small
Cohere | Multilingual, competitive with OpenAI | embed-english-v3.0
Azure OpenAI | Enterprise-ready | Same models as OpenAI
Google Vertex AI | Integrated with GCP | textembedding-gecko


Local-

Tool | Strengths | Example
-- | -- | --
Ollama | Easy to run open LLMs locally | OllamaEmbeddings with mistral
Hugging Face Transformers | Wide model choice, local execution | sentence-transformers
Gensim / FastText | Lightweight, good for word-level | Word2Vec, GloVe



pdf_files = ["MYTDD.pdf"]

# Load documents from multiple PDF files
document_list = []
for pdf_file in pdf_files:
    loader = PyPDFLoader(pdf_file)
    document_list.extend(loader.load())

# Split the documents into chunks with a specified chunk size
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
all_splited_docs = text_splitter.split_documents(document_list)

# Store the document chunks into a vector store with a specific embedding model
my_faiss_vectorstore = FAISS.from_documents(all_splited_docs, HuggingFaceEmbeddings(model_name="sentence-transformers/all-mpnet-base-v2"))


Features of LangChain Framework-
Prompt Templates-
Tools Integration-
Retrieval-Augmented Generation (RAG)-
Helps retrieve relevant documents from a knowledge base (e.g., vector database) and inject them into the prompt.
Document Loaders- Load and parse documents from various formats and sources.

Text Splitters- Split large texts into manageable chunks for indexing and processing.

Embedding Models- Convert text into vector representations using embedding models (e.g., OpenAI, HuggingFace).




