# Resume RAG — Retrieval Quality and UI Enhancement Plan

## Purpose

Enhance the existing Resume RAG application with real LLM-assisted duplicate detection, reranking, optional candidate-fit summaries, complete pipeline integration, and clear result presentation.

This work extends the existing backend and React frontend. It must not replace the ingestion pipeline or break existing APIs and search behavior.

## Baseline at plan creation

The current application already has:

- Backend search endpoints:
  - `POST /v1/search/bm25`
  - `POST /v1/search/vector`
  - `POST /v1/search/hybrid` (debug response)
  - `POST /v1/search/rerank`
  - `POST /v1/search/summarize`
  - `POST /v1/search` (end-to-end)
- `GROQ_API_KEY` and `GROQ_MODEL` configuration in backend `ENV`.
- A retrieval service that merges BM25 and vector results, deduplicates by resume ID, and has reranking and optional summarization steps.
- A frontend that calls `/v1/search`, `/v1/search/vector`, and `/v1/search/bm25`, and displays ranked candidate cards and a profile modal.

Important gaps verified in the code:

- `LLMService.rerankCandidates` and `summarizeCandidateFit` currently use deterministic local logic; they do not call Groq.
- Existing deduplication removes repeated IDs, but does not detect duplicate resume records stored under different IDs.
- The end-to-end search currently runs BM25 and vector retrieval sequentially.
- Rerank and summary errors are caught, but fallback/degraded outcomes are not accurately reported.
- End-to-end response timing fields for reranking and summarization are currently reported as zero.
- The final end-to-end response omits some fields that frontend result cards can display, such as contact details and snippets.
- The frontend does not currently request summaries from the end-to-end API.

Relevant code to inspect before implementation:

- Backend: `HR_Resume_Reviewer/src/modules/retrieval/services/SearchService.ts`
- Backend: `HR_Resume_Reviewer/src/modules/retrieval/services/LLMService.ts`
- Backend: `HR_Resume_Reviewer/src/modules/retrieval/utils/deduplicate.ts`
- Backend: `HR_Resume_Reviewer/src/modules/retrieval/controllers/retrievalController.ts`
- Backend: `HR_Resume_Reviewer/src/modules/retrieval/routes/retrievalRoutes.ts`
- Backend: `HR_Resume_Reviewer/src/config/env.ts`
- Frontend: `recruitbot-web/src/lib/api/search.api.ts`
- Frontend: `recruitbot-web/src/hooks/use-search.ts`
- Frontend: `recruitbot-web/src/types/search.types.ts`
- Frontend: `recruitbot-web/src/features/chat/results/`

## Non-negotiable safeguards

1. Keep the existing backend and frontend projects. Do not recreate either project.
2. Do not change, remove, or repurpose ingestion routes, upload behavior, parsing, embedding, or storage.
3. Preserve existing BM25, vector, hybrid-debug, rerank, summarize, candidate-profile, and end-to-end endpoints. Prefer additive response fields.
4. Keep Groq credentials on the backend. Never expose API keys in frontend code, browser bundles, logs, test snapshots, or documentation.
5. Never read or print `.env` values during implementation. Use the existing environment configuration and report only whether required settings are present.
6. Before sending resume-derived content to an external provider, apply data minimization and redact direct identifiers (such as email, phone, and address). Follow the application's privacy/data policy.
7. Validate every LLM response against a strict schema and the IDs supplied to that request. Never trust model-generated IDs, scores, or markup without validation.
8. Treat external LLM responses as untrusted text. Render text safely; do not use `dangerouslySetInnerHTML`.
9. Surface fallback and partial failures in structured response metadata. Do not disguise a failed LLM call as a successful LLM result.
10. Keep fallback results usable and deterministic. A failed deduplication or reranking call must not silently discard otherwise valid search results.
11. Use mocked provider responses in automated tests. Do not require real API calls or credentials for ordinary test runs.
12. Run targeted tests, backend build, frontend lint/build, and browser checks at phase checkpoints.

---

# PHASE 0 — Baseline and Compatibility Contract

## Goal

Record current behavior and establish regression coverage before changing the pipeline.

## Tasks

- Inspect the endpoints, request validation, response types, UI flow, environment loading, and current tests listed above.
- Record request and response examples for existing search modes.
- Add or update tests to establish current behavior for ingestion, candidate lookup, BM25, vector, hybrid-debug, rerank, summarize, and `/v1/search`.
- Confirm current frontend mode mapping and result rendering.
- Record configuration *names* and presence requirements only; do not inspect or log secret values.

## Checkpoint

- Existing tests pass before feature work begins.
- Search and ingestion endpoint contracts are documented.
- Any proposed contract changes are additive or explicitly reviewed.

---

# PHASE 1 — Groq Provider Adapter and Failure Contract

## Goal

Replace placeholder LLM operations with backend-only Groq or OpenRouter calls, selected explicitly through `LLM_PROVIDER`, behind a small, testable service boundary.

## Tasks

- Verify the installed dependencies and current official Groq API/client documentation before selecting an SDK or request format. Do not assume an SDK is installed or invent a request shape.
- Use the existing backend `GROQ_API_KEY` and `GROQ_MODEL` configuration. Validate missing configuration explicitly without logging secrets.
- Implement a provider adapter with bounded request timeouts, clear error classification, and response parsing.
- Validate provider output against operation-specific schemas before returning it to application code.
- Add dependency injection or an equivalent test seam so tests can mock provider responses.
- Keep provider-specific code out of controllers and frontend modules.

## Checkpoint

- Unit tests cover successful responses, malformed responses, timeout, provider errors, and missing configuration.
- No live provider call is required by the test suite.
- A manual live-provider smoke test is optional and must be clearly identified as such.

---

# PHASE 2 — Candidate Collection and Deterministic Deduplication

## Goal

Create a stable candidate pool from retrieval results before any LLM operation.

## Tasks

- Run BM25 and vector retrieval independently; run them concurrently where the existing service and error handling allow it.
- Preserve the source and original scores from each retrieval path.
- First remove exact repeated records using stable resume IDs.
- Define behavior for missing IDs and for records with conflicting fields or scores.
- Keep a candidate-ID-to-record mapping; only accept IDs that were present in the retrieved pool.
- Preserve candidate fields and provenance when a duplicate appears in both retrieval paths.

## Checkpoint

- Tests verify repeated IDs are emitted once, original provenance is retained, and unique results remain unchanged.
- Retrieval failures are represented explicitly; one path failing must not accidentally erase results from the other path.

---

# PHASE 3 — Conservative LLM-Assisted Duplicate Detection

## Goal

Identify likely duplicate resume records that have different database IDs, without losing distinct candidates.

## Safety and product decision

“Duplicate” must mean a duplicate resume record, not merely two candidates with similar skills or job titles. Before implementation, confirm the application's acceptable false-positive policy. The safe default is to preserve uncertain candidates.

## Tasks

- Apply exact ID deduplication from Phase 2 before calling the LLM.
- Send only the minimum redacted resume-derived fields needed for comparison. Do not send email, phone, address, embeddings, or unrelated profile data.
- Ask the model only to identify duplicate groups among supplied opaque candidate IDs and provide a short reason. The model must not create or rewrite IDs.
- Validate that every returned ID exists in the submitted candidate pool, groups are well-formed, and no candidate is assigned inconsistently.
- Use conservative rules: only collapse a group when the application's approved criteria are satisfied. If the result is ambiguous, retain the candidates and mark the ambiguity for diagnostics.
- Define which record survives and how useful fields and BM25/vector provenance are combined.
- If the call fails or output is invalid, keep deterministic ID-deduplicated results, mark the stage degraded, and continue the pipeline.

## Checkpoint

- Tests cover exact duplicates, different IDs with clearly duplicated resume content, similar-but-distinct profiles, invalid IDs, malformed groups, and provider failure.
- Uncertain records are preserved; no model response can remove an unsubmitted candidate or fabricate a candidate.

---

# PHASE 4 — LLM Reranking

## Goal

Rerank a bounded deduplicated candidate pool against the recruiter query.

## Tasks

- Send the query and only the redacted candidate fields needed for relevance evaluation.
- Bound the candidate pool and output size using validated server-side limits.
- Require a structured result containing supplied candidate IDs, ordering, and a concise evidence-based rationale. Preserve original candidate records by joining validated IDs back to the local pool.
- Do not use an LLM-generated score as a calibrated probability. Keep original retrieval scores distinct from any model ranking or score.
- Validate that the result contains no duplicate IDs, unknown IDs, or invalid ordering.
- Define deterministic fallback ordering using existing retrieval scores if the LLM fails; return accurate fallback/degraded metadata.
- Preserve stable ordering for ties.

## Checkpoint

- Tests verify reranking can change order for controlled mocked inputs, output is bounded, candidate fields survive, and provider failure returns usable fallback results with a warning.
- No test assumes the model is perfectly accurate.

---

# PHASE 5 — Optional Summaries of Final Results

## Goal

Generate grounded summaries only for candidates that remain after deduplication and reranking.

## Tasks

- Summarize only the selected final results, not the entire retrieval pool.
- Provide the recruiter query and relevant redacted candidate facts as grounding context.
- Instruct the provider not to infer missing qualifications, dates, skills, or experience.
- Validate response-to-candidate association and enforce configured output limits.
- Make summarization explicitly optional and preserve valid search results if a summary fails.
- Represent summary status per result or through documented warnings; do not substitute a success-shaped empty summary.
- Keep the existing `/v1/search/summarize` endpoint compatible.

## Checkpoint

- Tests verify summaries correspond to final candidate IDs, are absent when not requested, and summary failure does not remove search results.
- Tests check malformed and unsupported provider output.

---

# PHASE 6 — End-to-End Pipeline Integration

## Goal

Wire the stages into one predictable pipeline:

```text
BM25 + vector retrieval
    → merge
    → exact ID deduplication
    → conservative duplicate detection
    → reranking
    → final top-K selection
    → optional summaries
    → response with timings and stage status
```

## Implementation status

The listed retrieval-quality features are implemented additively:

- The backend supports a bounded Groq or OpenRouter chat-completions adapter, selected by backend-only `LLM_PROVIDER`, and validates provider output. If the selected provider fails, search returns deterministic results with stage status and actionable warnings; provider selection does not silently fail over to another service.
- BM25 and vector retrieval run concurrently for hybrid searches. Exact-ID merging retains source provenance and per-source scores; records without stable IDs remain separate and are marked as unavailable for profile lookup.
- Duplicate detection is conservative: only validated opaque IDs with high confidence and strong local text evidence are consolidated.
- Final results are reranked before selection. Optional summaries run only for selected results and report individual failures without removing candidates.
- `POST /v1/search` accepts a mode for BM25, vector, and hybrid pipeline searches. Existing mode-specific and debug endpoints remain available.
- The frontend exposes an optional summary control and displays stage status, warnings, rerank rationale, summaries, duplicate/provenance information, and source-specific hybrid scores.
- Automated tests use mocked provider responses; no live provider call is required. The selected provider is reported in pipeline metadata.

Scope note: the supplied plan ends after the Phase 6 pipeline sketch, before its task/checkpoint details or any later phase definitions. Implementation was limited to the explicit goals and safeguards in this file and the requested features; no unspecified later phases were invented.