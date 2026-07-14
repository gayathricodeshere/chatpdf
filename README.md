# 📄 ChatPDF — Chat with your Documents

ChatPDF is a Streamlit app that lets you upload a PDF and ask questions about its content. It uses semantic search (via ChromaDB) to retrieve relevant chunks from your document and Groq's LLaMA 3.3 70B model to generate grounded, page-cited answers.

## ✨ Features

- 📤 Upload any PDF and index it in seconds
- 🔍 Semantic search over document chunks using ChromaDB
- 💬 Chat interface with conversation history
- 📌 Answers are grounded strictly in the document content
- 🔢 Automatic page-number citations for every answer

## 🛠️ Tech Stack

- **Streamlit** — web UI
- **ChromaDB** — vector database for semantic search
- **LangChain** — PDF loading & text splitting
- **Groq API** (LLaMA 3.3 70B) — LLM for answer generation

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/gayathricodeshere/chatpdf.git
cd chatpdf
```

### 2. Create a virtual environment

```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # macOS/Linux
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up your API key

Create a `.env` file in the project root:

Get a free key at [console.groq.com](https://console.groq.com/keys).

### 5. Run the app

```bash
streamlit run app.py
```

Open **http://localhost:8501** in your browser.

## 📖 How to Use

1. Upload a PDF from the sidebar
2. Click **Index document** and wait for indexing to finish
3. Ask questions about the document in the chat box
4. Answers include page citations, e.g. *(p3)*

## 📂 Project Structure

## ⚠️ Notes

- The vector store is in-memory — indexed documents are lost on app restart.
- Answers are restricted to the uploaded document's content; the app will say "I don't know" if the answer isn't found.

## 📝 License

This project is open source and available under the MIT License.
