# Corrective retrieval-augmented generation

These five notebooks explore what a question-answering system can do when the first passages retrieved from a PDF provide weak evidence. The examples use LangGraph for routing, FAISS for retrieval and Ollama for embeddings and generation.

## Notebook guide

| Notebook | What to examine |
| --- | --- |
| [Basic RAG](basic-rag.ipynb) | Load a PDF, retrieve relevant chunks and generate an answer. |
| [Retrieval refinement](retrieval_refinement.ipynb) | Break retrieved text into sentences and filter the context before generation. |
| [Retrieval evaluation](retrieval_evaluator.ipynb) | Evaluate retrieved documents and route the question according to the verdict. |
| [Web search refinement](web_search_refinement.ipynb) | Use web results when local retrieval is judged incorrect. |
| [Query rewriting](query_rewrite.ipynb) | Rewrite the search query before web retrieval and stream the generated answer. |

## Run locally

Start Ollama and use a fresh Python environment. The dependencies below follow the notebook imports. Versions are unpinned.

```bash
git clone https://github.com/Amityadav10x/Corrective-Rag.git
cd Corrective-Rag
python -m pip install jupyterlab langgraph langchain-core langchain-community langchain-ollama langchain-text-splitters faiss-cpu pypdf pydantic python-dotenv tavily-python
ollama pull nomic-embed-text
ollama pull neural-chat
python -m jupyter lab
```

1. Supply your own PDF and change `file_path` in the notebook to its location.
2. For web-enabled notebooks, configure `TAVILY_API_KEY` in the kernel environment. Review the search configuration before running those cells. Web queries are sent to the external search service.
3. Run the setup, document loading, indexing and graph cells in order. Replace the example question in the invocation cell.
4. Compare the response with the passages that reached the generator. The evaluator's verdict is a model judgment.

## Compare the approaches

Use the same PDF and questions in each notebook. Try one question answered explicitly by the PDF, one with ambiguous wording and one outside its scope. Record the retrieved passages, selected route and whether the final answer is supported.

[Streaming and routing details](STREAMING_IMPLEMENTATION.md) · [License](LICENSE)

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
