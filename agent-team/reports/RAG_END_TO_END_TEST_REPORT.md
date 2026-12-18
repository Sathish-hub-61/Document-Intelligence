# RAG End-to-End Validation Report

**Generated:** 2026-12-17
**Project:** University Document Intelligence RAG System
**Validation mode:** Read-only against running services; isolated temporary stores for automated tests
**Production readiness:** **NOT READY**

## 1. Executive Summary

The existing backend and frontend are running, and selected isolated API, ingestion, retrieval, and security tests passed. The active backend returned a healthy response, the frontend rendered in a browser, a public student demo sign-in succeeded, and the student-facing admin guard denied access as expected.

This does **not** establish production readiness. No implemented website crawler was found; the requested website categories exist, but the application cannot crawl or preserve them. The workspace configuration resolves to SQLite, not PostgreSQL. The health endpoint's Chroma check only verifies a directory, so production vector-store readiness is not proven. Real-corpus retrieval quality, factual answer accuracy, citation grounding, incremental crawling, failure recovery, and RAG latency were not measured. Read-only security review also found release risks that require remediation.

**Automated tests:** 42 pytest cases completed with exit code 0; 41 feature checks are PASS and the reindex endpoint check is PARTIAL because its key assertions are conditional and branch execution was not evidenced. No pytest case failed. Both runs used verified temporary SQLite/Chroma/storage locations, a fake LLM, and offline embedding loading. These results do not validate PostgreSQL or a real LLM. No application source code was changed.

The detailed machine-readable records are in [RAG_TEST_RESULTS.json](./RAG_TEST_RESULTS.json).

## 2. Test Environment

- Windows; Python 3.12.6, pytest 8.3.3, Node.js 23.11.1.
- Docker CLI was present, but `docker info` failed because the Docker Desktop Linux engine was unavailable. No Docker-managed dependencies were started.
- Existing backend remained running on `127.0.0.1:8000`; no service was restarted.
- Port 3001 was not listening. The frontend was already serving on port 3000; it was not restarted.
- Tests ran with `--noconftest`, Python bytecode and pytest cache disabled, `LLM_PROVIDER=fake`, OCR disabled, and Hugging Face offline mode. The database, Chroma directory, and storage directory were verified to resolve under unique temporary directories before each completed test run. Those temporary directories were removed afterward.
- JSON `execution_method` values identify test selectors, not standalone commands. The 26 phase tests were run together across the phase0–phase5 modules, and the 16 security cases were run together from `test_production_suite.py`; both used `python -B -m pytest ... --noconftest -q -p no:cacheprovider` with `DATABASE_URL`, `CHROMA_PATH`, and `STORAGE_PATH` overridden to fresh temporary locations before process startup. See the JSON `test_execution` record; reruns must supply new isolated paths.
- The repository was already substantially modified before validation. Only the two requested report files were created for this task; no application source or production data was intentionally changed.
- No `.env` values, tokens, private document contents, or demo credential values are included in this report.

## 3. Application Health

| Component | Runtime evidence | Result |
|---|---|---|
| Backend | `GET /openapi.json` returned 200; title `University Document Intelligence API`, version `2.0.0`, 32 paths. The running process was identified as `backend.app.main:app`. | PASS |
| Backend health | `GET /api/health` returned `status=ok`, `database=ok`, `chroma=ok`, and `llm=configured (freellmapi)`. | PARTIAL |
| Frontend at requested port | Port 3001 was not listening. | PARTIAL |
| Frontend at actual port | Port 3000 returned HTTP 200 and rendered the `University Document Intelligence` app. | PASS |
| Database dialect | Workspace settings resolve to SQLite. The health route proves only that `SELECT 1` succeeded; it does not report the running process's database dialect. | PARTIAL |
| Chroma health | The health route only checks/creates the configured directory; it does not query Chroma. | NOT VERIFIED |
| LLM | Configuration was reported, but no real provider call was made. | NOT TESTED |

The application health response must not be interpreted as proof that Chroma is reachable or that the app is using PostgreSQL.

## 4. Agent Team Validation

Actual delegated tasks returned findings from these configured roles:

| Role | Executed responsibility | Outcome |
|---|---|---|
| Planner | Defined a safe test order and isolation requirements. | Completed |
| Codebase Researcher | Traced entrypoints, active graph, ingestion, retrieval, and test suites. | Completed |
| Crawler Engineer | Inspected crawler implementation and testability; did not issue another live-site request. | Completed |
| Database Engineer | Reviewed persistence/vector boundaries and test safety without connecting to production stores. | Completed |
| Retrieval Engineer | Reviewed ranking, filters, benchmark labels, and metric feasibility. | Completed |
| RAG Architect | Traced the active and legacy graphs and answer verification path. | Completed |
| Security Engineer | Performed read-only defensive code review; no exploit attempts. | Completed |
| QA and Evaluation Engineer | Audited test safety and recommended isolated execution. | Completed |
| Orchestrator | Consolidated findings and prioritized blockers. | Completed |
| Code Reviewer | Independently reviewed the report and JSON; three reporting precision corrections were applied. | Completed |

Delegated work is distinguished from direct runtime tests. Agents did not access the production database, production Chroma contents, private documents, or external LLM services.

## 5. Website Crawling Results

**Target:** [Alliance University downloads page](https://www.alliance.edu.in/downloads/)

- Read `https://www.alliance.edu.in/robots.txt` before the page. It disallows `/demo/` for all user agents and lists a sitemap; the requested `/downloads/` path is not disallowed.
- The requested page returned HTTP 200. Its title was “Downloads & Brochures | Alliance University”; the page metadata showed a modification date of 2026-09-15.
- One controlled page was inspected. No linked PDF/DOC/DOCX was downloaded.
- A basic static-page scan found 213 same-host document-link occurrences and 35 repeated href occurrences after removing fragments and trailing slashes. These are page occurrences, not confirmed unique documents; the scan is not the application's crawler.
- A browser accordion interaction was attempted without clicking document links. The page emitted JavaScript errors (`jQuery is not a function`, null `addEventListener`, and `krowd_data is not defined`) plus failed resource/telemetry requests. Content was visible, but successful accordion expansion behavior was not conclusively verified.
- No application crawler implementation, link-discovery implementation, robots enforcement, domain allowlist, or crawl-delay/rate limiter was found. The crawler material is design documentation only.

**Result:** Live-page access and category observation passed. Application website discovery, extraction, and controlled crawling failed because the feature is not implemented. The live page's script errors make dynamic expansion only partially verified.

## 6. Hierarchy Preservation Results

The current page visibly groups the following under **Admissions**:

| Observed category | Verified page relationship | Representative page item | Sample document URL |
|---|---|---|---|
| Fee Structure | Admissions → Fee Structure | AU-QUASAR M.Tech in CSE, 2027–29 | `https://www.alliance.edu.in/wp-content/uploads/2026/11/m-tech-in-cse-au-quasar-2027-29.pdf` |
| Prospectus | Admissions → Prospectus | AU-QUASAR Brochure | `https://www.alliance.edu.in/wp-content/uploads/2026/10/au-quasar-brochure.pdf` |
| Policies Related to Admissions | Admissions → Policies Related to Admissions | Admission Policy | `https://www.alliance.edu.in/wp-content/uploads/2026/02/admission-policy.pdf` |
| Scholarship Application Form | Admissions → Scholarship Application Form | Scholarship Application Form – 2027 | `https://www.alliance.edu.in/wp-content/uploads/2026/08/Scholarship-Application-Form-2027.pdf` |

The page's link elements preserve document URLs and the source page URL. No application crawl record was created, no document was downloaded, and no document metadata was persisted. Therefore, the required 100% sample classification, source-URL persistence, academic-year extraction, and duplicate-document guarantees are **NOT TESTED**. No category-document mapping is inferred beyond the relationships visible on the page.

## 7. Document Ingestion Results

The isolated test run exercised PDF and DOCX fixtures, extraction/chunking, the PDF upload API, background ingestion, and indexing in temporary stores.

| Capability | Evidence | Result |
|---|---|---|
| PDF extraction and page/chunk generation | `test_phase2_ingestion.py::test_pdf_extraction_and_chunking` passed. | PASS |
| DOCX extraction and heading/chunk generation | `test_phase2_ingestion.py::test_docx_extraction_and_chunking` passed. | PASS |
| PDF upload, role denial, job status, and student listing | `test_api_document_upload_and_role_access` passed against isolated stores. | PASS |
| Embedding generation and dimension | Local SentenceTransformer model loaded in offline mode; test asserted 384 dimensions. | PASS |
| Chroma indexing and role filtering | Isolated Chroma test passed; no production collection was queried. | PASS |
| HTML extraction | Source inspection found file ingestion limited to PDF/DOCX. | FAIL — unsupported |
| Table structure and program/fee relationships | No table-specific fixture was run; live PDFs were not downloaded. | NOT TESTED |
| Duplicate chunks, OCR fidelity, and table/page accuracy | No suitable isolated fixture or measurable assertion was run. | NOT TESTED |

Source review found a potential OCR path gap: OCR-marked PDF blocks are flagged `needs_ocr`, while the chunker skips such blocks. This was not reproduced at runtime.

## 8. Database Validation

- The running health endpoint's `database=ok` came from a successful `SELECT 1`.
- Workspace settings resolved to SQLite. The configured runtime is therefore not verified as PostgreSQL; the running health endpoint does not expose its dialect.
- A PostgreSQL process listened on port 5432, but `pg_isready` was unavailable. Docker was unavailable, so no Compose PostgreSQL instance was started.
- Isolated tests exercised SQLite persistence only. API upload, reindex, chat persistence/feedback, hybrid retrieval, and vector role filtering passed in disposable stores.
- No production database rows, schema catalogs, indexes, or referential-integrity queries were inspected.
- Chroma's production collection was not queried because constructing the app's persistent Chroma adapter creates a directory/collection. The health route's `chroma=ok` is only a path check.

Read-only specialist review identified risks requiring follow-up: no migration history was found; the standalone SQL script differs from the ORM; PostgreSQL full-text search references a `tsvector` column not defined in the inspected ORM model; and SQL/Chroma changes are not atomic.

**Result:** SQLite application connectivity passed; PostgreSQL and production Chroma validation are **BLOCKED / NOT VERIFIED**.

## 9. Retrieval Evaluation

- Isolated tests passed for RRF scoring, evidence-gate behavior, hybrid retrieval, and role/version filtering.
- The hybrid test used a temporary Chroma collection and SQLite keyword-search fallback; it was not run against production PostgreSQL or the production vector collection.
- No identical benchmark query set was run through vector-only, keyword-only, and hybrid retrieval against a verified corpus.
- The repository contains `backend/data/gold_benchmark.json` (60 records) and `backend/data/alliance_200_benchmark.json` (200 records). Specialist inspection found labels insufficient for reliable chunk-level relevance and the evaluation path can write results.

| Metric | Measured value |
|---|---:|
| Recall@5 | NOT MEASURED |
| Recall@10 | NOT MEASURED |
| MRR@10 | NOT MEASURED |
| NDCG@10 | NOT MEASURED |

No values are fabricated or inferred from unit tests. The RAGAS implementation was described by specialist review as heuristic, with hard-coded fallback values in some cases; its output is not treated as an empirical benchmark.

## 10. Answer Accuracy

The isolated chat test exercised the normal answer path with a fake LLM and test data. No real LLM request was made and no real university source document was used to score the ten requested questions. Each remains **NOT TESTED**:

| ID | Question |
|---|---|
| RAG-Q01 | What is the B.Tech CSE fee structure? |
| RAG-Q02 | What scholarships are available? |
| RAG-Q03 | What are the MBA admission requirements? |
| RAG-Q04 | Where can I find the scholarship form? |
| RAG-Q05 | What are the academic regulations? |
| RAG-Q06 | What is the latest academic calendar? |
| RAG-Q07 | Compare the fees for two programs. |
| RAG-Q08 | Summarize admission policies. |
| RAG-Q09 | What changed between document versions? |
| RAG-Q10 | What is the eligibility for a specific program? |

Numerical fee answers, academic-year correctness, program identification, policy summaries, and version comparisons are **NOT TESTED**. Unsupported questions and ambiguity behavior were not comprehensively scored against verified documents.

**Result:** Fake-LLM request flow passed; factual answer accuracy is **NOT MEASURED**.

## 11. Citation Verification

Citation-validation and abstention unit checks passed for supplied test chunks. The chat API test returned its expected response shape in isolation. No citation was checked against a downloaded, indexed Alliance University document, page number, or current document version. Evidence support for individual factual claims is not established by citation-index validation alone.

**Result:** Test-fixture citation rules passed; real-source citation correctness is **NOT TESTED**.

## 12. LangGraph Execution

- The isolated chat API test invoked the active graph using the fake LLM.
- Source inspection identified the active graph as six nodes: language → access control → retrieval → version conflict → answer generation → verification, with access denial routed to verification.
- Monitoring and evaluation are not nodes in that graph; monitoring runs separately. A distinct legacy graph exists under `backend/agents/orchestrator/`.
- No graph-level failure-injection test was run. Source inspection found no graph-level retry edges, but node implementations use `_run_with_retry` (including configured retries for retrieval and answer generation). Actual retry behavior remains untested. Specialist review also noted version-conflict/verification errors may not be propagated into the shared error list.

**Result:** Normal fake-LLM path passed; routing and failure/retry behavior are **PARTIAL / NOT TESTED**.

## 13. Security Test Results

**Isolated automated checks:** 16 passed, 0 failed. They covered role access matrices, student denial on admin APIs/conflicts, prompt-injection rejection, unauthenticated chat rejection, and masked LLM settings responses. The primary selected test run also passed authentication, JWT, document-role filtering, PII-redaction, and citation checks.

**Browser check:** Student demo sign-in succeeded; attempting `/admin` as that student displayed “Admin access required.” The session was cleared after the check. No credential values are included.

**Read-only code-review findings (not exploit repros):**

- Configurable LLM base URL lacks visible host validation and could create an SSRF/credential-forwarding risk.
- Empty or malformed upload role input may default to broad access.
- Stored chat history may return citations/snippets without rechecking current document permissions.
- A default JWT signing key and fixed demo/seed accounts are present in code; production use must be prevented.
- LLM API keys are stored in a plaintext database value field despite a secret marker/masking behavior.
- PII redaction is limited to selected query patterns; retrieved document text/output handling is not a general PII control.
- Prompt-injection filtering is pattern-based and does not visibly screen retrieved document content.
- Feedback updates were found without a message-ownership check.

These are source-review findings, not runtime-confirmed unauthorized disclosures. No penetration tests or access to protected document contents were performed.

## 14. Incremental Synchronization

No website crawler state, source-URL synchronization, conditional-fetch logic, or incremental crawl implementation was found. First/repeat/changed/failed/missing-document crawl scenarios were not run.

**Result:** FAIL — requested incremental crawler behavior is not implemented or verifiable.

## 15. Performance Measurements

Five sequential read-only `GET /api/health` requests produced:

| Measure | Value |
|---|---:|
| Samples (ms) | 1065.60, 8.45, 8.42, 8.71, 9.24 |
| Average | 220.08 ms |
| P50 (nearest sample) | 8.71 ms |
| P95 (nearest-rank, n=5) | 1065.60 ms |
| Backend process working set | 28.9 MB |

This is a very small health-endpoint sample with one cold outlier; it is **not** retrieval latency or an SLO result. Crawling time, document-processing time, embedding throughput, database query latency, LLM latency, total RAG latency, load error rate, and RAG resource utilization are **NOT MEASURED**.

## 16. Frontend Integration

- Browser rendering of the local frontend on port 3000 passed. Port 3001, the previously used endpoint, was not listening.
- Login screen rendered; the public student demo sign-in succeeded.
- Student navigation to `/admin` showed “Admin access required.”
- The chat interface and question input rendered. No live chat question was submitted because that would persist data in the running application's configured database.
- Admin upload controls, frontend website-ingestion controls, citation navigation, chat history, loading/error states, and full role-specific document rendering were not end-to-end tested.
- Browser emitted React Router future-flag warnings.

**Result:** Login/rendering and the student-side admin guard passed; complete frontend-to-real-RAG integration is **PARTIAL**.

## 17. Failed Tests

No pytest case failed at runner level: all 42 completed cases exited 0. Feature-level automated outcomes are 41 PASS and one PARTIAL (the reindex endpoint branch was not evidenced). Product/acceptance gaps classified as **FAIL**:

1. Application website crawling and incremental synchronization: no crawler implementation found.
2. HTML ingestion: inspected ingestion path supports PDF/DOCX, not HTML.

The live website browser emitted JavaScript/resource errors; accordion behavior is classified PARTIAL rather than a definitive application test failure.

## 18. Blocked Tests

- PostgreSQL schema, indexes, and referential-integrity validation: the application configuration resolves to SQLite and no approved isolated PostgreSQL target was available.
- Production Chroma connectivity, metadata, and SQL/vector reconciliation: no read-only production collection check was available; the health endpoint does not query it.
- Real answer accuracy, citations, and benchmark retrieval metrics: no approved isolated corpus with usable relevance labels and no real-LLM run.
- Live chat, document management, and citation/history UI flows: would write to the running database; no isolated browser-backed app stack was available.
- Incremental crawl/recovery tests: no crawler implementation or isolated crawler fixture target exists.

The full existing backend test target was not run because `backend/tests/conftest.py` attempts to delete database files relative to the test working directory and several modules seed the global application database at import time. A broad test attempt was stopped before a valid summary after its initial path-isolation check used incorrect Windows separator normalization. The corrected isolation check passed for the two completed, narrower runs; the interrupted attempt is not counted as a pass or failure.

## 19. Root Cause Analysis

1. The requested web crawler remains a design, not an implemented application component. Ingestion is upload-oriented and PDF/DOCX-based.
2. The workspace configuration defaults/resolves to SQLite; PostgreSQL runtime use and schema correctness are not established.
3. The health endpoint reports Chroma as healthy without contacting Chroma.
4. Benchmark files do not establish chunk-level relevance; no production-representative ranking results were generated.
5. Test fixtures can delete or seed shared databases when run conventionally, so isolated execution is mandatory.
6. Source-review security concerns and graph failure-path gaps remain independent of the passing fake-LLM tests.

## 20. Prioritized Fix Recommendations

1. **High — Secure production configuration and authorization:** require a strong non-default JWT secret; remove/gate fixed demo credentials; validate outbound LLM hosts; reject empty role policies; reauthorize history; enforce feedback ownership; protect API keys; strengthen PII and prompt-injection defenses.
2. **High — Establish the intended persistence target:** configure PostgreSQL deliberately if required, add migrations, reconcile ORM and SQL/full-text schemas, and make SQL/vector updates recoverable after partial failure.
3. **High — Implement the crawler before claiming web ingestion:** add robots-aware, same-host allowlisted, rate-limited fetching; page/category extraction; source URL and hierarchy persistence; document dedupe; and controlled incremental state/recovery.
4. **High — Build a trustworthy evaluation set:** curate document/chunk relevance and citation/page labels, run vector-only/keyword-only/hybrid comparisons, and report real Recall@K, MRR, and NDCG.
5. **Medium — Validate real answer and failure behavior:** use an approved isolated LLM and corpus, test graph routing/error propagation/abstention, citations, version handling, and end-to-end latency/load. Keep production data out of test runs.

## 21. Production Readiness Assessment

**Verdict: NOT READY.** The active service responds, and 42 isolated pytest cases completed without runner failure; 41 feature checks passed and one remains partial. This is useful functional evidence, not a production certification. The crawler and HTML ingestion requirements fail; PostgreSQL and production Chroma are not validated; retrieval/answer quality and RAG performance have no measured baseline; and security findings require remediation or risk acceptance before release.

`docs/TESTING_REPORT.md` claims 159 passing tests and a frontend build from an earlier report. Those claims were not reproduced by this validation and are not counted here.

**Machine-readable record totals (61 records):** 39 PASS, 10 PARTIAL, 3 FAIL, 7 BLOCKED, and 2 NOT TESTED. These record classifications include code-inspection findings and blocked acceptance tests; they are distinct from the 42 pytest runner outcomes above.
