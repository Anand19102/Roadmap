# Phase 7: External APIs and LLM Integration

**Phase 7 Mastery Gate:** The application calls an LLM through a replaceable service layer, validates its response with Pydantic, and handles timeouts or malformed output gracefully.

---

## Section 21: API Integration *(Target depth: Strong)*
* Consuming external HTTP APIs; authentication headers; query parameters; JSON payloads; synchronous and asynchronous HTTP clients; timeouts; retries; status-code handling; response validation; pagination; rate limits; webhooks (working); idempotent webhook processing; API-version changes; mocking integrations in tests.
* **Core Rule:** LLM providers are external APIs and must be handled with the same engineering discipline.

---

## Section 22: Applied AI Foundations *(Target depth: Working)*

### 22.1 Concepts Required
* AI, ML, and deep learning distinctions; training vs. inference; model parameters; tokens and tokenisation; context window; transformer concept at high level; pretraining; instruction tuning; model input and output; temperature and sampling concepts; deterministic vs. variable responses; hallucination; model knowledge limitations; model latency; token-based cost; proprietary vs. open-weight models; local vs. hosted inference concepts. *(No transformer mathematics or model-training depth.)*

### 22.2 Practical Model Selection
* Compare models by: output quality; context size; latency; input and output cost; structured-output support; tool-calling support; privacy; rate limits; availability; model-version stability.
* **Core Rule:** Do not hardwire business logic around one provider's response shape.

---

## Section 23: LLM Application Engineering *(Target depth: Strong)*
* System, user, and assistant message roles; clear instruction design; delimiters and context separation; few-shot examples; output constraints; structured JSON outputs; schema validation using Pydantic; retrying malformed output; model timeouts; provider errors; rate limits; token budgeting; prompt versioning; storing model and prompt metadata; streaming output; conversation history; truncation and summarisation strategies; caching concepts; fallbacks; cost logging; safe user-input handling.

### 23.1 Tool Calling *(Target depth: Working)*
* Tool/function schemas; validating tool arguments; application-controlled execution; permission checks; limiting available tools; timeouts; audit logs; preventing generated commands from executing automatically; returning tool results to the model. *(Do not build autonomous agents as the core project.)*

### 23.2 LLM Testing
* Deterministic unit tests around your own code; mocking model responses; schema-validation tests; prompt regression datasets; human-reviewed examples; handling refusal and empty output; malformed-output tests; provider-failure tests.
