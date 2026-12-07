# Streaming in the query rewriting notebook

[Notebook](query_rewrite.ipynb) · [Setup and model requirements](README.md)

The notebook prints progress as retrieval and evaluation proceed. The generation node uses `chain.stream(...)` to display answer chunks while the model responds. The final graph invocation returns the completed state.

## How the verdict changes the output

| Verdict | Next steps | What to expect |
| --- | --- | --- |
| `CORRECT` | Refine local evidence, then generate | The answer can stream directly after refinement. |
| `INCORRECT` | Rewrite the question, search the web, refine, then generate | Search requires Tavily access. Generation follows web retrieval. |
| Other or ambiguous | Run the ambiguous branch and end | The graph exits before the generation loop. |

## Follow a run

1. Run the setup and indexing cells with your PDF. The `retrieve_node` function finds candidate passages.
2. Inspect `eval_each_doc_node` and `route_after_eval` for the document judgments and routing decision.
3. On the web branch, compare the rewritten search query with the original question. Inspect the evidence retained by `refine`.
4. In `generate`, follow the streamed chunks. After `app.invoke(...)` finishes, inspect `res["verdict"]`, `res["reason"]` and `res["answer"]`.

## If output is delayed

Check the selected branch first. Document evaluation and refinement can take time before the first answer chunk appears. If the web branch stops, check the Tavily configuration. If generation starts but the display updates in batches, inspect notebook output buffering and the local Ollama response. Compare the completed answer with the retained evidence.

---

**Amit Yadav** · [Portfolio](https://amityadav-portfolio.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/yadavamit10x) · [GitHub](https://github.com/Amityadav10x)
