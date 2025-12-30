# nvidia-nim-langchain-pdf-qa

A powerful Retrieval-Augmented Generation (RAG) application that enables intelligent question-answering from PDF documents using NVIDIA NIM's advanced language models and LangChain framework.

## 🌟 Features

- 📄 **PDF Document Processing** - Automatically ingest and process multiple PDF files
- 🤖 **AI-Powered Q&A** - Ask questions in natural language and get accurate answers
- 🔍 **Semantic Search** - FAISS vector store for fast similarity search
- 💡 **Context-Aware Responses** - Answers based only on document content
- 🎯 **Source Attribution** - View relevant document chunks used for answers
- 🖥️ **Web Interface** - Clean and intuitive Streamlit UI

## 🛠️ Tech Stack

- **LLM**: Meta Llama 3.3 70B (via NVIDIA NIM)
- **Embeddings**: NVIDIA NVIDIAEmbeddings
- **Vector Store**: FAISS
- **Framework**: LangChain
- **Frontend**: Streamlit
- **PDF Processing**: PyPDF

## 📋 Prerequisites

Before running this application, ensure you have:

- Python 3.8 or higher
- NVIDIA NIM API key ([Get it here](https://build.nvidia.com/meta/llama-3_3-70b-instruct/deploy))
- PDF documents to query


## **Create a virtual environment**
```bash
python -m venv myenv
source myenv/bin/activate  # On Windows: myenv\Scripts\activate
```

## **Install dependencies**
```bash
pip install -r requirements.txt
```


## 🎮 Usage
## **Start the application**
```bash
streamlit run app.py
```

## **Access the web interface**

Open your browser and navigate to:
```
http://localhost:8501
```

## **Create document embeddings**
<img width="1054" height="460" alt="Screenshot 2025-12-30 at 15 27 52" src="https://github.com/user-attachments/assets/b27ad387-17d0-40c3-bb3a-978012a68948" />

- Click the **"Documents Embedding"** button
- Wait for the vector database to be created
  
<img width="774" height="379" alt="Screenshot 2025-12-30 at 15 46 58" src="https://github.com/user-attachments/assets/60877277-415e-46b8-a6d3-cc3f7bd62ac1" />

## **Ask questions**
```
What is the DIFFERENCES IN THE UNINSURED RATE BY STATE IN 2022
```
<img width="1150" height="650" alt="Screenshot 2025-12-30 at 15 28 53" src="https://github.com/user-attachments/assets/53b092be-9bb7-4e11-9657-a5ab31087758" />

Go ahead by asking more questions from Documents loaded in the us_census (https://github.com/basapuram-kumar/nvidia-nim-langchain-pdf-qa/tree/master/us_census)  directory documents.
