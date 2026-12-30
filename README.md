# AI Engineering Lab
 
Learning-by-doing projects following *AI Engineering* (Chip Huyen), built on Databricks Free Edition and versioned in GitHub.
 
## Project 1: Intent classification for online banking queries
 
### Goal
 
Build a small LLM-powered classifier that reads an online banking customer query and returns a JSON object:
 
```json
{"summary": "<short summary>", "category": "<one of the 77 intents>"}
```
 
The question behind the project: **how far can prompting an open LLM get on a fine-grained classification task, and how does it compare with a classical model?**
 
- **Dataset:** [Banking77](https://huggingface.co/datasets/PolyAI/banking77) (PolyAI), 77 intents, licence CC BY 4.0.
- **Model:** `gemma-3-12b`, served through a Databricks pay-per-token endpoint (Free Edition).
- **Metrics:** accuracy, macro-F1, valid-JSON rate, invalid-category rate, latency and tokens per call.
 
### Data splits
 
| Set | Rows | Source | Use |
|---|---|---|---|
| `dev` | 1,000 | Sampled from `train` (stratified, fixed seed) | Prompt iteration (a fixed 200-row subset for prompt comparisons) |
| `test` | 500 | Sampled from the official `test` split (stratified, fixed seed) | Final numbers only |
| `train_full` | ~10,000 | Official `train` split | Baseline training and retrieval pool |
 
For the dev experiments, the retrieval pool excludes the dev rows to avoid leakage.
 
### Approaches
 
1. **Classical baseline.** TF-IDF (unigrams and bigrams) plus logistic regression, trained on either the 1,000 dev rows or the full train split.
2. **Retrieval only (no LLM).** For each query, take the label of the nearest training example (top-1) or the majority label among the 10 nearest (vote-10), using TF-IDF cosine similarity.
3. **LLM prompt v1, zero-shot.** Task description, closed list of the 77 intents, JSON output format, `temperature=0`.
4. **LLM prompt v2, intent descriptions.** v1 plus one-line descriptions of the easily confused intents. No effect on accuracy (see below).
5. **LLM prompt v3, dynamic few-shot.** v1 plus the 10 most similar labeled queries retrieved with TF-IDF for each incoming query, shown as `query → category` examples.
 
### Results
 
Final evaluation on the 500-row test set (prompts frozen before the run):
 
| Run | Accuracy | Macro-F1 | Valid JSON | Invalid category |
|---|---|---|---|---|
| TF-IDF + LR, trained on 1,000 rows | 0.666 | 0.653 | n/a | n/a |
| TF-IDF + LR, trained on full train (~10,000) | 0.900 | 0.898 | n/a | n/a |
| Retrieval only, top-1 | 0.752 | 0.745 | n/a | n/a |
| Retrieval only, vote-10 | 0.824 | 0.821 | n/a | n/a |
| LLM v1, zero-shot | 0.716 | 0.699 | 100% | 0% |
| **LLM v3, dynamic few-shot** | **0.862** | **0.856** | 100% | 0% |
 
Prompt iteration on the 200-row dev subset:
 
| Prompt | Accuracy | Avg. prompt tokens | Notes |
|---|---|---|---|
| v1 | 0.705 | 672 | Baseline prompt |
| v2 | 0.685 | 1,024 | 7 rows fixed, 11 broken vs v1: no real effect, 52% more tokens |
| v3 | 0.840 | 891 | 29 rows fixed, 2 broken vs v1; retrieval hit rate@10 = 0.97 |
 
Latency was about 0.5 s per call for all prompts.
 
### Findings
 
- **Retrieval provides most of the gain.** Retrieval alone moves accuracy from 0.716 (zero-shot) to 0.824 (vote-10). The LLM adds a further ~4 points on top.
- **Written definitions did not help** (v2); labeled examples did (v3). Banking77's label boundaries seem to be dataset conventions that examples convey better than descriptions.
- **With ~10,000 labeled examples, the plain TF-IDF classifier wins** (0.900 vs 0.862) and is far cheaper and faster than LLM calls.
- **Output format is reliable:** 100% valid JSON and no invented categories across 500 test queries, with both v1 and v3.
 
### Limitations
 
- **Small evaluation sets.** The 200-row dev comparisons carry roughly ±6 points of noise, and the 500-row test set roughly ±3. The v3 vs vote-10 gap (+3.8 points) has not been tested with a paired comparison.
- **Unequal data in the comparison.** v3 retrieves from ~10,000 labeled examples, so the fair reference is the full-train classifier, not the 1,000-row one. The experiment restricting v3's retrieval pool to 1,000 examples (the real test of the data-efficiency claim) was **not run**.
- **`summary` is not evaluated.** Only `category` has ground truth.
- **One model, one run per prompt.** Only `gemma-3-12b` at `temperature=0` was tested, with no repeated runs or model comparison.
- **Dev-set reuse.** Prompt versions were compared on the same 200 dev rows, which can make dev numbers optimistic. The test set was used only for the final run.
- **Baseline tuning.** The TF-IDF model uses mostly default settings and was not tuned.
- **Platform constraints.** Databricks Free Edition has no GPU, and the workspace rate limit (queries per second) forced a 1-second delay between calls. Costs were measured in tokens and latency, not in money.
- **Dataset scope.** Banking77 is English, single-domain and single-intent per query. Some intents overlap (for example the `top_up_*` family), which sets a ceiling on any model's accuracy.
 
### Repository layout
 
```
notebooks/   00_hello_databricks, 01_load_banking77, 02_baseline_tfidf,
             03_llm_hello, 04_zero_shot (prompt v2, v3, final evaluation)
prompts/     v1_zero_shot.txt, v2_descriptions.txt, v3_few_shot.txt
docs/        git-notes.md, roadmap.md, project1-spec.md
model_results/
```
 
Data and results live in Unity Catalog, schema `workspace.banking77`: tables `dev`, `test`, `train_full` and `results`.
 
### Reproducing
 
1. Run `01_load_banking77` to create the splits (fixed random seed).
2. Run the baseline notebook to train the TF-IDF models and log metrics to `results`.
3. Run the prompt notebooks against the dev subset, then the final evaluation notebook on `test`.
