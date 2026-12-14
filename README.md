Document Intelligence Chatbot (RAG)

An AI-powered document question-answering system that allows users to upload PDF documents and ask questions using natural language. The system retrieves relevant document content and generates answers using Retrieval-Augmented Generation (RAG).

**Features**

- Upload and process multiple PDF documents.
- Extract text from PDFs using PyMuPDF.
- Split documents into manageable text chunks.
- Generate semantic embeddings using Sentence Transformers.
- Perform similarity search using FAISS.
- Generate answers using FLAN-T5.
- Display document sources and page references.
- Includes a safeguard for certain unsupported person-related questions.
- Interactive chatbot interface built with Gradio.

**Technology Stack**

| Component | Technology |
|---|---|
| Programming Language | Python |
| PDF Processing | PyMuPDF |
| Embeddings | Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| Vector Database | FAISS |
| Language Model | FLAN-T5 Base |
| User Interface | Gradio |
| Development Environment | Google Colab |

**Architecture**

1. PDF document upload
2. Text extraction
3. Text chunking
4. Embedding generation
5. FAISS vector indexing
6. Semantic retrieval
7. Context-based answer generation
8. Source attribution and chatbot response

**Installation**

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/document-intelligence-chatbot.git
cd document-intelligence-chatbot
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook using Google Colab or Jupyter Notebook and execute the cells in order.

**Testing**

The chatbot was tested with questions about company information, employee count, sales performance, AI/ML projects, and unavailable information.

**Example results:**

| Question | Expected Result |
|---|---|
| When was ABC Technologies established? | 2020 |
| How many employees work at ABC Technologies? | 130 |
| What was the sales revenue in 2025? | ₹140 lakh |
| What are the company's AI/ML projects? | Retrieved from documents |
| Who is the CEO? | Information not found in the documents |

**Project Limitations**
- Answer quality depends on document quality and retrieval relevance.
- The current implementation uses a basic similarity search strategy.
- The person-question safeguard is heuristic-based, not a general hallucination detector.
- The Gradio public link is temporary when launched from Google Colab.

**Future Improvements**
- Add advanced retrieval and reranking.
- Improve citation accuracy.
- Support Word and text documents.
- Add conversation memory.
- Deploy using a persistent hosting platform.
- Implement more comprehensive hallucination evaluation.

**Author**

Ganjikunta Eswara Govindu.
