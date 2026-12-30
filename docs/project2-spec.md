Project Specification: EU AI Act RAG Assistant


1. Problem and Users

Understanding the European Union Artificial Intelligence Act (Regulation (EU) 2024/1689) and determining when its rules apply is difficult due to dense legal language, cross-referenced articles, and role-dependent obligations. Users need a reliable system that clarifies the regulation's scope and identifies specific compliance requirements based on their context.
Target User Personas:
• AI Practitioners: Checking technical requirements for high-risk systems, data governance, transparency, human oversight, and model documentation.
• Businesses: Determining whether their AI use cases fall under prohibited, high-risk, or limited-risk categories, identifying role obligations (provider vs. deployer), and verifying applicable compliance timelines.

2. Corpus

• Document: EU Artificial Intelligence Act (Regulation (EU) 2024/1689 of 13 June 2024).
• Source: EUR-Lex consolidated HTML (CELEX:02024R1689-20260727), linked from eli/reg/2024/1689/oj/eng.
• Verified Consolidated Identifier & Date: 02024R1689 — EN — 27.07.2026 — 001.001 (header: Consolidated TEXT: 32024R1689 — EN — 27.07.2026). This snapshot combines the original Official Journal text (OJ L 1689 12.7.2024, p. 1) with the sole listed amendment on the page: Regulation (EU) 2026/1744 of 8 July 2026 (OJ L 1744, 24.7.2026, p. 1). All assistant responses reflect this exact snapshot.
• Non-Authentic Consolidated Text Notice: Per the disclaimer at the top of the EUR-Lex consolidated text page:"This text is meant purely as a documentation tool and has no legal effect..."
Only the acts published in the Official Journal of the European Union are authentic; accordingly, neither the underlying consolidated snapshot nor the assistant's answers constitute an official or authentic legal reading.
• Temporal & Amendment Limitation: Because the regulation was amended in July 2026 and remains subject to ongoing implementing acts, guidelines, and future legislative changes, answers are strictly bounded to the 27.07.2026 text and may not reflect subsequent updates.
• License & Reuse Terms: Not public domain. Copyright is held by the European Union (© European Union, https://eur-lex.europa.eu). Under the EUR-Lex Legal Notice and Commission Decision 2011/833/EU, commercial and non-commercial reuse is authorized provided the source is acknowledged and the original meaning is not distorted.
• Format & Size: Single legislative document (~1.20 MB raw text) parsed into structured text preserving hierarchical markers. Structural counts are logged programmatically upon extraction (in the 27.07.2026 consolidated text: 180 Recitals, 13 Chapters spanning Articles 1 to 113 plus inserted articles such as Art. 4a, 60a, and 75a–75d, and Annexes I to XIV).
• Ingestion Method: Attempt direct HTTP fetch in a Databricks notebook; if EUR-Lex blocks automated requests (e.g., JavaScript/bot verification) or is blocked by Databricks Free Edition's outbound internet allowlist, download the HTML/PDF locally and upload it manually to a Unity Catalog Volume for parsing. [1] (https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng), [2] (https://eur-lex.europa.eu/eli/reg/2024/1689/2026-07-27/eng), [3] (https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:02024R1689-20260727), [4] (https://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX%3A02024R1689-20260727), [5] (https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689)


3. Question Types & Guardrails

The system must handle diverse query patterns reflecting real-world technical and commercial compliance needs:
• Factual Lookup: Direct single-passage questions targeting specific definitions, timelines, penalties, or prohibitions (e.g., "What is the maximum administrative fine for non-compliance with prohibited AI practices?").
• Multi-Passage Synthesis: Questions requiring information combined across multiple articles, recitals, or annexes (e.g., "How do the transparency obligations for general-purpose AI models interact with the exemptions for open-source licenses?").
• Scenario / Applicability Queries: User-role-specific questions evaluating whether specific obligations apply to a given situation (e.g., "Does an AI team developing a system listed in Annex III need to complete a conformity assessment before placing it on the EU market?").
• Unanswerable / Out-of-Scope Questions: Queries asking about topics not covered in the 27.07.2026 text, national member-state laws outside the regulation, or post-cutoff events.
Mandatory Anti-Hallucination & Legal-Advice Guardrails:
Because scenario questions invite responses that resemble legal counsel, the generation prompt and post-processing rules must enforce three strict constraints:
1. Strict Text Grounding: Answer only using facts explicitly present in the retrieved passages.
2. Mandatory Article Citations: Every substantive claim must cite its supporting Article, Paragraph, Recital, or Annex.
3. Legal Disclaimer: Every response—especially scenario/applicability answers—must include an explicit disclaimer stating that the output is informational only and does not constitute legal advice.

4. Evaluation Set Plan

To measure system performance objectively before and after iteration, a curated evaluation dataset of 40 questions will be constructed:
• 30 Answerable Questions: Balanced across factual lookup, multi-passage synthesis, and business/practitioner scenario queries. Each question will be paired with ground-truth reference passages (exact Article/Annex citations) and a reference answer.
• 10 Unanswerable Questions: Designed to test hallucination resistance and boundary awareness (e.g., out-of-scope regulations, non-existent provisions, or false premises).
• (Note: Actual question authoring is deferred to the data preparation phase.)

5. Metrics

Given the small evaluation sample sizes (n = 30 answerable, n = 10 unanswerable), all metrics must be reported as exact integer counts alongside percentages.

Retrieval Metrics (n = 30 Answerable)

• Hit Rate@k: Count and percentage of answerable queries where at least one ground-truth reference passage appears within the top-\(k\) retrieved chunks.
• Mean Reciprocal Rank (MRR): Mean of \(1/\text{rank}\) for the first relevant reference passage across the 30 answerable queries.

Generation Metrics

• Answer Correctness (n = 30 Answerable): Count and percentage of responses that accurately answer the question relative to the ground-truth reference answer (verified via LLM-as-a-judge and human review).
• Groundedness / Faithfulness (n = 30 Answerable, RAG only): Count and percentage of responses where every claim is directly supported by the retrieved context without external extrapolation. (Not computed for closed-book baseline, which has no retrieved context.)
• Citation Correctness (n = 30 Answerable, RAG only): Count and percentage of responses where every cited Article/Annex actually exists in the retrieved context and supports the specific claim attached to it.
• Correct Refusal Rate (n = 10 Unanswerable): Count and percentage of unanswerable questions where the system appropriately declines to answer due to insufficient context rather than hallucinating.

Operational Metrics

• End-to-End Latency: Total wall-clock response time (retrieval + LLM generation) per query (p50 and p95 in seconds).
• Token Consumption: Mean input (prompt + context) and output tokens per query.

6. Baseline & Success Thresholds

• Baseline Configuration: The exact same LLM used in the RAG pipeline answering the 40-question evaluation set with no retrieval context ("closed-book").
• Comparison Scope: Closed-book and RAG are compared strictly on Answer Correctness (n = 30) and Correct Refusal Rate (n = 10), as Groundedness and Citation Correctness require retrieved source chunks.
• Explicit Success Criteria (Exit Thresholds): The RAG system is considered viable only if it meets all of the following thresholds:
	1. Answer Correctness: \(\ge 24/30\) (\(80\%\)) AND beats the closed-book baseline by at least \(+5\) questions (\(+16.7\) percentage points).
	2. Correct Refusal Rate: \(\ge 8/10\) (\(80\%\)) AND beats the closed-book baseline by at least \(+3\) questions.
	3. Groundedness & Citation Correctness (RAG): Both \(\ge 27/30\) (\(90\%\)).

7. Constraints & Fallback Architecture

The pipeline must operate within verified Databricks Free Edition platform limits:
• Compute & Network Limits: Serverless compute only (limited size/usage); no GPU serving endpoints; no provisioned throughput; no custom models on GPU or batch inference; outbound internet access is restricted to a limited set of trusted domains.
• Model Serving Rate Limits: Foundation Model API calls (embeddings, generation, and LLM-as-a-judge) are subject to workspace rate limits and fair-usage quotas (exceeding quotas suspends workspace compute for the rest of the day). Requires small batch sizes, exponential backoff, and sequential evaluation runs.
• AI Search (Vector Search) Limits: Databricks Free Edition allows one AI Search endpoint limited to 1 search unit (up to 2M vectors of dim 768 on standard units, which easily accommodates a single regulation of ~200–400 chunks), and Direct Vector Access is not supported (indexes must use Delta Sync).
• Plan B (In-Notebook Retrieval Fallback): Because a single EU regulation is small (<500 chunks), if the AI Search endpoint hits quota limits, provisioning delays, or Delta Sync restrictions, retrieval will run directly inside the serverless Python notebook using in-memory BM25 (rank_bm25) and/or dense cosine similarity over precomputed embedding arrays stored in NumPy / Delta tables.