# Corrective RAG

A Corrective Retrieval-Augmented Generation (CRAG) pipeline that answers questions from PDF books. It checks the quality of retrieved text before answering, and can fall back to web search.

## How it works
1. Load and chunk the PDFs, embed them with OpenAI, and index them in FAISS.
2. Retrieve the chunks most relevant to a question.
3. Grade the retrieved chunks for relevance.
4. If retrieval is weak, search the web with Tavily.
5. Generate an answer from the selected context.

## Tech stack
Python, Jupyter, LangChain, LangGraph, FAISS, OpenAI, Tavily

## Setup
```bash
git clone https://github.com/Saurabh28032001/corrective-rag.git
cd corrective-rag
python -m venv cr
cr\Scripts\activate          # macOS/Linux: source cr/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:
```
OPENAI_API_KEY=your_openai_key
TAVILY_API_KEY=your_tavily_key
```

The PDFs are not included in this repository. Add your own as `book1.pdf`, `book2.pdf` and `book3.pdf` in the project root.

## Run
Open `corrective_rag.ipynb` in Jupyter or VS Code and run all cells.
