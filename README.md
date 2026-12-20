# RAG Document Q&A Chatbot

Upload PDFs and ask questions in natural language. The app retrieves the most relevant passages from your documents and an LLM answers using only that context, with source citations (file and page).

> **Status: in progress.** Core pipeline, Streamlit UI and REST API are implemented. Evaluation and deployment are ongoing (see Roadmap).

## How it works

```
PDF -> Load & chunk -> Embed (MiniLM) -> ChromaDB
                                            |
Question -> Embed -> Top-k similarity search -> Prompt + context -> LLM -> Answer + citations
```

1. **Ingestion:** `PyPDFLoader` reads pages; `RecursiveCharacterTextSplitter` makes overlapping chunks.
2. **Embeddings:** `sentence-transformers/all-MiniLM-L6-v2` (Hugging Face, runs locally, no API key).
3. **Vector store:** ChromaDB with cosine/semantic similarity search.
4. **Generation:** a prompt-engineered template forces answers grounded in the retrieved context and asks the model to say when the answer is not found. Works with Anthropic Claude or OpenAI.

## Tech stack

Python, LangChain, Hugging Face Sentence-Transformers, ChromaDB, Claude / OpenAI API, Streamlit, FastAPI

## Setup

```bash
git clone https://github.com/vedant1844/rag-document-qa-chatbot.git
cd rag-document-qa-chatbot
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # add your API key
```

## Usage

**Web app**
```bash
streamlit run app.py
```

**REST API** (interactive docs at http://localhost:8000/docs)
```bash
uvicorn api:app --reload
```
- `POST /upload`: upload one or more PDFs
- `POST /ask`: body `{"question": "...", "k": 4}`

**Retrieval evaluation**
```bash
python evaluate.py your_doc.pdf eval_questions.json
```
Reports hit rate @ k: how often the expected answer text appears in the retrieved chunks.

## Project structure

```
rag.py              # core RAG pipeline
app.py              # Streamlit UI
api.py              # FastAPI endpoints
evaluate.py         # retrieval hit-rate evaluation
eval_questions.json # sample eval format
```

## Roadmap

- [x] PDF ingestion, chunking and embeddings
- [x] ChromaDB retrieval with source citations
- [x] Streamlit UI
- [x] FastAPI endpoints
- [x] Retrieval evaluation script
- [ ] Evaluate on a real document set and record results here
- [ ] Compare chunk sizes and embedding models
- [ ] Add conversation memory
- [ ] Deploy demo (Streamlit Community Cloud / Hugging Face Spaces)
- [ ] Add screenshots / demo GIF

## Results

_To be added after evaluation._

## Author

Vedant Joshi - [LinkedIn](https://www.linkedin.com/in/vedantjoshi1844) | [GitHub](https://github.com/vedant1844)
