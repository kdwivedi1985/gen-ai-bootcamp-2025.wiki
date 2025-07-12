Home
<html><head></head><body>
Constraint | Recommendation
-- | --
Data privacy (e.g., legal/medical) | 🟢 Local embeddings (Ollama, HuggingFace)
Budget limits | 🟢 Open-source / local models
Need for high accuracy | 🟢 Hosted embeddings like OpenAI or Cohere
Real-time performance | 🟢 Smaller models like MiniLM or hosted APIs with GPUs
Multilingual support | 🟢 LaBSE, Cohere, mBERT, USE (multilingual)
Custom domain knowledge | 🟢 Fine-tuned local embeddings or domain-specific models

</body></html>


Cloud 

<html><head></head><body>
Provider | Strengths | Example
-- | -- | --
OpenAI | Best-in-class accuracy, fast, easy to use | text-embedding-3-small
Cohere | Multilingual, competitive with OpenAI | embed-english-v3.0
Azure OpenAI | Enterprise-ready | Same models as OpenAI
Google Vertex AI | Integrated with GCP | textembedding-gecko

</body></html>

Local-

<html><head></head><body>
Tool | Strengths | Example
-- | -- | --
Ollama | Easy to run open LLMs locally | OllamaEmbeddings with mistral
Hugging Face Transformers | Wide model choice, local execution | sentence-transformers
Gensim / FastText | Lightweight, good for word-level | Word2Vec, GloVe

</body></html>