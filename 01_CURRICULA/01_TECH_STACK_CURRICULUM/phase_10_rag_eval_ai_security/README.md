# Phase 10: Evaluation and AI Security

**Phase 10 Mastery Gate:** The project has a repeatable evaluation process and documented results, failures, and limitations.

---

## Section 28: RAG Evaluation *(Target depth: Working to strong)*

### 28.1 Evaluation Dataset
Create a small labelled dataset containing:
* Answerable questions
* Questions requiring different documents
* Unanswerable questions
* Ambiguous questions
* Questions with similar but incorrect passages
* Permission-boundary tests
* Prompt-injection documents

### 28.2 Retrieval Evaluation
* Whether the correct chunk appears in top-$k$; precision concept; recall concept; hit rate; Mean Reciprocal Rank (MRR) concept; effects of chunk size, overlap, and top-$k$; semantic vs. hybrid retrieval.

### 28.3 Answer Evaluation
* Correctness; faithfulness to retrieved context; relevance; completeness; citation correctness; unsupported claims; refusal when evidence is insufficient; latency; token use; estimated cost.
* **Methods:** Deterministic checks; manually labelled examples; human review; model-assisted grading with caution.
* **Rule:** Do not claim an evaluation score without a defined dataset and procedure.

---

## Section 29: AI and RAG Security *(Target depth: Working to strong)*
* Direct prompt injection; indirect prompt injection; malicious document content; instruction hierarchy; retrieval access control; cross-user data leakage; external model data retention concerns; sensitive data redaction concepts; output validation; unsafe tool calls; denial-of-wallet through expensive requests; upload limits; query rate limits; maximum token limits; audit trails; document deletion; embedding deletion; model-output disclaimers where required.
* **Essential Controls:**
  * Authenticate every knowledge-base request.
  * Filter retrieval by owner or permission.
  * Validate files before processing; limit file and request sizes.
  * Treat retrieved documents as untrusted data.
  * Never execute generated code or commands automatically.
  * Record model, prompt version, retrieved chunks, latency, and errors.
  * Provide a safe no-answer path.
