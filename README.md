# RAG with LangChain, evaluated with RAGAS

A small Retrieval-Augmented Generation (RAG) system that answers employee questions about a fictional company's IT policy, followed by a RAGAS evaluation of how well it does.

**Notebook:** [RAGAS_to_evaluate_RAG_with_LangChain.ipynb](RAGAS_to_evaluate_RAG_with_LangChain.ipynb)

## Stack

| Component | Choice |
|---|---|
| Orchestration | LangChain |
| Embeddings | `all-MiniLM-L6-v2` (Hugging Face) |
| Vector store | FAISS (top 2 chunks) |
| Generator LLM | `openai/gpt-oss-120b` on Groq |
| Judge LLM | OpenAI `gpt-5.4-mini` |
| Evaluation | RAGAS |

The judge is a different model from the generator, so the RAG does not grade its own answers.

## Evaluation

The test set has 7 questions with reference answers, including:

- an **edge case** that needs more than one policy to answer
- an **unanswerable** question, to check that the RAG does not make up an answer

| Metric | Mean score |
|---|---|
| Faithfulness | 0.81 |
| Answer correctness | 0.59 |
| Context precision | 0.86 |
| Context recall | 0.55 |

## Key findings

- **Retrieval precision is strong:** every answerable question scored 1.0 on context precision.
- **The unanswerable question was handled correctly:** the RAG did not invent an answer. It scores 0 on context precision and recall, which lowers those averages.
- **The edge case was only half answered:** the response covered the Wi-Fi/VPN rule but missed the phone OS requirement, which was not retrieved.
- **Next steps:** try query decomposition, multi-query retrieval or hybrid search to improve recall on multi-part questions.

## Run it

1. Open the notebook in Google Colab.
2. In Colab **Secrets**, add `groq_api_key` and `OPENAI_API_KEY`.
3. Run all cells.

Scores may vary slightly between runs.
