# 🤖 Enterprise AI Knowledge Assistant

An AI-powered document assistant built using **Retrieval-Augmented Generation (RAG)**, **Large Language Models (LLMs)**, and **AI Agents**. The system allows users to upload multiple PDF documents and interact with them using natural language queries.

The assistant retrieves relevant information from documents using semantic search and generates accurate responses using Google Gemini.

---

## 🚀 Features

- 📄 Multiple PDF document upload
- 🔍 Semantic search using vector embeddings
- 🧠 Retrieval-Augmented Generation (RAG) pipeline
- 🤖 AI Agent workflow with tool selection
- 📚 Document question answering
- 📝 Document summarization
- 🔎 Context-aware information retrieval
- 📌 Source-aware responses
- 💬 Interactive chatbot interface using Gradio

---

## 🏗️ System Architecture

```
              User
               |
               ↓
        Upload PDF Documents
               |
               ↓
        Document Processing
               |
               ↓
     Text Splitting & Chunking
               |
               ↓
      Gemini Text Embeddings
               |
               ↓
        FAISS Vector Database
               |
               ↓
          AI Agent
               |
     ---------------------
     |         |         |
     ↓         ↓         ↓
 Search     Summary     QA
 Tool       Tool       Tool
     ---------------------
               |
               ↓
        Gemini LLM Response
               |
               ↓
       Answer + Sources
```

---

## 🛠️ Technologies Used

### Generative AI
- Google Gemini API
- Large Language Models (LLMs)
- Prompt Engineering

### RAG & Agent Framework
- LangChain
- LangChain Agents
- Retrieval-Augmented Generation (RAG)

### Vector Database
- FAISS
- Semantic Search
- Embeddings

### Document Processing
- PyPDF
- Recursive Character Text Splitter

### Interface
- Gradio

### Development Environment
- Google Colab
- Python

---

## ⚙️ How It Works

### 1. Document Upload
Users upload one or multiple PDF documents through the Gradio interface.

### 2. Document Processing
- PDFs are loaded using PyPDFLoader.
- Documents are divided into smaller chunks.
- Text chunks are converted into vector embeddings.

### 3. Knowledge Storage
FAISS stores embeddings and enables fast similarity search.

### 4. AI Agent Workflow

The AI Agent automatically decides which tool to use:

### 🔍 Document Search Tool
Retrieves relevant information from uploaded documents.

### 📝 Summary Tool
Creates concise summaries of document content.

### ❓ Question Answering Tool
Answers user questions using retrieved document context.

### 5. Response Generation
Google Gemini generates final responses based on retrieved information.

---

## 📂 Project Structure

```
Enterprise-AI-Knowledge-Assistant/

│
├── Enterprise_AI_Knowledge_Assistant.ipynb
├── README.md
├── requirements.txt
│
├── data/
│   └── sample_documents.pdf
│
└── screenshots/
    └── demo.png
```

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Enterprise-AI-Knowledge-Assistant.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🔑 API Configuration

Create a Google Gemini API key from Google AI Studio.

Set your API key:

```python
import os

os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY"
```

---

## ▶️ Usage

Run the notebook:

```
Enterprise_AI_Knowledge_Assistant.ipynb
```

or launch the Gradio application.

Steps:

1. Upload PDF documents
2. Click **Process Documents**
3. Ask questions
4. Get AI-generated answers

---

## 💡 Example Queries

```
Explain the main concepts in this document.

Summarize this PDF.

What is feature engineering?

Find information about machine learning algorithms.
```
## 🖥️ Output / Demo

### 📂 Upload Documents

The application allows users to upload multiple PDF documents. After uploading, the system processes documents, creates embeddings, and builds a FAISS vector database.


---

### 💬 AI Knowledge Assistant

Users can ask questions related to the uploaded documents. The AI Agent automatically selects the appropriate tool and generates responses using retrieved document context.

Example:

**User Query:**

```
What is Feature Engineering?
```

**AI Response:**

```
Feature engineering is the process of creating, selecting,
or transforming features from existing data to improve the
performance of a Machine Learning model.
```

**Tool Used:**

```
question_answering
```
---

### 🤖 Agent Workflow Output

The AI Agent dynamically selects tools based on user intent.

Example:

```
User:
Summarize this document.

Agent Decision:
→ summary_tool

Response:
Generated document summary
```

```
User:
Find information about Pandas indexing.

Agent Decision:
→ document_search

Response:
Relevant information retrieved from documents
```

---

### Demo Screenshots

<img width="1920" height="974" alt="image" src="https://github.com/user-attachments/assets/e7fc3a74-ed4e-47de-85cd-7e6233613c07" />
<img width="1920" height="928" alt="image" src="https://github.com/user-attachments/assets/44dc8331-c568-4d60-a4ab-4d761e5619ec" />
<img width="1919" height="924" alt="image" src="https://github.com/user-attachments/assets/177d6bb0-576a-4606-bd6e-8c134e6add3d" />


```
screenshots/
<img width="1920" height="974" alt="image" src="https://github.com/user-attachments/assets/e7fc3a74-ed4e-47de-85cd-7e6233613c07" />
<img width="1920" height="928" alt="image" src="https://github.com/user-attachments/assets/44dc8331-c568-4d60-a4ab-4d761e5619ec" />
<img width="1919" height="924" alt="image" src="https://github.com/user-attachments/assets/177d6bb0-576a-4606-bd6e-8c134e6add3d" />

```

The final application demonstrates:

✅ Multiple PDF processing  
✅ RAG-based question answering  
✅ AI Agent tool selection  
✅ Semantic document search  
✅ LLM-generated responses  
---

## 🎯 Key Skills Demonstrated

- Generative AI Application Development
- RAG Architecture
- LLM Integration
- AI Agents
- LangChain Framework
- Vector Databases
- Semantic Search
- Prompt Engineering
- Document Intelligence

---

## 🔮 Future Improvements

- Add chat memory
- Add user authentication
- Deploy on cloud
- Add document management system
- Add advanced citation highlighting
- Support more document formats

---

## 👩‍💻 Author

**Trupti Shashikant Panchwatkar**

B.Tech Electronics Engineering  
AI/ML & Generative AI Developer

GitHub: https://github.com/truptip2005


