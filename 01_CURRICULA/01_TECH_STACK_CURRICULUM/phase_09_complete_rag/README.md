# Phase 9: Complete RAG

**Phase 9 Mastery Gate:** Answers cite actual retrieved passages, refuse unsupported answers, and remain isolated by user permissions.

---

## Section 27: Retrieval-Augmented Generation *(Target depth: Strong)*

### 27.1 Complete 17-Step RAG Pipeline
1. Accept and validate a document
2. Extract text
3. Clean and split the text
4. Attach source metadata
5. Generate embeddings
6. Store chunks and embeddings
7. Accept a user question
8. Validate the user and scope
9. Embed the question
10. Retrieve relevant chunks
11. Optionally rerank or filter them
12. Assemble context
13. Instruct the LLM to answer from supplied context
14. Generate an answer
15. Return citations
16. Log retrieval and generation metadata
17. Evaluate the result

### 27.2 Retrieval Techniques
* Semantic retrieval; keyword/full-text retrieval; metadata filtering; hybrid retrieval; top-$k$ selection; similarity thresholds; deduplication; diversity of retrieved chunks; parent-document context concept; reranking concept; query rewriting (working); multi-query retrieval (awareness); no-answer behaviour.
* *(Start with straightforward semantic retrieval. Add hybrid search only after the baseline is measurable.)*

### 27.3 Context Construction
* Context limits; ranking chunks; removing duplicates; preserving source labels; token budgeting; separating trusted instructions from retrieved text; requesting grounded answers; asking the model to admit insufficient evidence; citation mapping; avoiding unsupported citations.

### 27.4 Conversation and Memory *(Target depth: Working)*
* Conversation records; stateless vs. stateful requests; storing messages; recent-message window; summarising old conversation; rewriting follow-up questions; user-controlled history deletion; separating conversational memory from the knowledge base. *(Do not implement unlimited raw chat history.)*

---

## Section 30: Framework Use for RAG *(Target depth: Awareness to working)*
* Learn the RAG pipeline manually enough to understand every stage before using orchestration frameworks.
* May later use a framework selectively for: document loaders; text splitters; retrievers; tool schemas; tracing.
* **Must still explain:** What enters each stage; what is stored; what query runs; which chunks were retrieved; how citations were created; how errors are handled. Avoid making a framework's abstractions the architecture of the entire project.
