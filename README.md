# RAG-Based Medical Advisor

A **Retrieval-Augmented Generation (RAG)** system that provides medical advice by retrieving relevant information from a medical dataset and generating responses using multiple language models.  

## 🚀 Features
- **Medical Question Answering** using a real medical corpus ([MedQuAD dataset](https://huggingface.co/datasets/lavita/MedQuAD))  
- **Retriever**: Encodes documents and queries using `SentenceTransformers`  
- **Vector Search**: FAISS for fast similarity search  
- **Generator**: Compares 3 LLMs (`GPT-2`, `Mistral-7B`, `NuExtract`) for answer quality  
- **Evaluation**: Judge model selects the best answer per query  

## 🛠️ Tech Stack
- **Data**: MedQuAD dataset  
- **Vector Encoding**: `sentence-transformers/all-MiniLM-L6-v2`  
- **Vector DB**: FAISS (L2 distance)  
- **LLMs**:  
  - GPT-2 (Hugging Face)  
  - Mistral-7B-Instruct  
  - NuExtract  
- **Evaluation**: LLM-based judge  

## 🏗️ Architecture
1. **Corpus Preparation** → Load & clean medical dataset  
2. **Encoding** → Convert docs & queries to embeddings  
3. **Retrieval** → FAISS retrieves top-k relevant docs  
4. **Generation** → LLM creates answers based on retrieved docs  
5. **Evaluation** → Judge model scores answers  

