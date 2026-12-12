# Phase 8: Embeddings, Ingestion and `pgvector`

**Phase 8 Mastery Gate:** Uploading a document creates searchable chunks, and retrieval returns relevant passages without crossing user boundaries.

---

## Section 24: Embeddings *(Target depth: Strong)*
* What an embedding represents; dense vectors; embedding dimensions; semantic similarity; cosine similarity; dot product; Euclidean distance (conceptual); query and document embeddings; why the same embedding model should normally be used for both; batching; input limits; embedding cost; model versioning; re-embedding when models change; multilingual considerations; limitations of semantic similarity.
* **Core Rule:** Be able to explain why embeddings retrieve related meaning rather than exact keyword matches.

---

## Section 25: Document Ingestion and Chunking *(Target depth: Strong)*
* Upload validation (file type and file size); text extraction; preserving source metadata; page and section numbers; cleaning extracted text; whitespace normalisation; headers and document structure; fixed-size chunking; overlap; sentence-aware chunking; recursive/structure-aware chunking; chunk size trade-offs; embedding each chunk; content hashing; deduplication; ingestion status; partial failures; retries; reprocessing; deleting source documents and their chunks; storing original text and metadata.
* **Required Metadata:** `document_id`, `owner_id`/`user_id`, `file_name`, `page_number`, `section`, `chunk_sequence`, `creation_date`, `embedding_model`, `content_hash`.

---

## Section 26: `pgvector` *(Target depth: Strong)*
* Enabling the PostgreSQL extension (`CREATE EXTENSION vector`); `vector` column type; embedding dimensions; inserting embeddings; exact similarity search; distance operators (`<=>`, `<->`, `<#>`); ordering results by similarity; top-$k$ retrieval; similarity thresholds; metadata filters; ownership filters; combining relational and vector conditions; vector indexes; approximate-nearest-neighbour (ANN) concepts; HNSW concept and trade-offs; IVFFlat concept and trade-offs; index build and query trade-offs; inspecting retrieval results; Alembic migrations involving vector columns.
* **Critical Rule:** Every retrieval query must enforce document ownership or permitted access.
