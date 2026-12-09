# FA26-COMP-672-Lekkala

# Evidence-Grounded Question Answering:
## Does Semantic Retrieval Improve Answer Reliability?

**Student:** Greeshma Sai Priya Lekkala   

---

## 1. Project Overview

This project investigates whether semantic retrieval improves
the reliability of evidence-grounded question answering compared
with traditional TF-IDF retrieval.

The system accepts a natural language question, retrieves relevant
passages, extracts a potential answer, validates the extracted
evidence span, and returns an answer with a document citation or
abstains when no candidate satisfies the confidence requirement.

The project uses pretrained language models and a bounded
question-answering controller without requiring paid APIs.

## 2. Research Question and Hypothesis

Research Question:

Does semantic retrieval improve retrieval effectiveness and
supported answer accuracy compared with TF-IDF retrieval?

Success Criteria:

- Improve MRR@3 by at least 0.05.
- Maintain or improve supported answer accuracy.
- Evaluate both methods using identical experimental conditions.

## 3. Dataset

The project uses the Stanford Question Answering Dataset
(SQuAD 2.0).

Dataset sources:

- https://rajpurkar.github.io/SQuAD-explorer/
- https://huggingface.co/datasets/rajpurkar/squad_v2

Experimental configuration:

| Parameter | Value |
|---|---:|
| Retrieval corpus | 1,204 passages |
| Development questions | 100 |
| Held-out test questions | 200 |
| Development articles | 10 |
| Test articles | 25 |
| Paraphrased questions | 20 |
| Random seed | 42 |
| Top-K retrieval | 3 |
| Confidence threshold | 0.5 |
| Bootstrap samples | 10,000 |

The development and test questions are separated by source
article. Both retrieval methods use the same fixed corpus.

The development and test sets each contain equal numbers
of answerable and unanswerable questions.

Raw dataset files can be regenerated using Notebook 1.
The dataset fingerprint, article splits, and experiment
settings are recorded in configs/experiment_config.json.

SQuAD 2.0 is distributed under the CC BY-SA 4.0 license.

### Dataset Distribution

![Question Distribution](images/question_distribution.png)

### Context Length Distribution

![Context Length](images/context_length_distribution.png)

## 4. System Architecture

```mermaid
flowchart TD
    A[User Question] --> B{Retrieval Method}
    B --> C[TF-IDF Retrieval]
    B --> D[Semantic Retrieval]
    C --> E[Top 3 Passages]
    D --> E
    E --> F[Extractive QA Model]
    F --> G[Evidence Span Validation]
    G --> H{Confidence Threshold}
    H -->|Accepted| I[Answer and Citation]
    H -->|Rejected| J[Abstention]
```

The system performs one retrieval operation followed by
a maximum of three question-answering model calls.

The same QA model, controller, confidence threshold,
and corpus are used for both retrieval methods.

## 5. Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- PyTorch
- Hugging Face Transformers
- Sentence Transformers
- Matplotlib
- SciPy
- ipywidgets
- GitHub

### Models

Semantic retrieval:

- sentence-transformers/all-MiniLM-L6-v2
- 384-dimensional sentence embeddings
- Normalized embeddings
- Maximum sequence length: 256
- Cosine similarity through normalized dot products

Extractive question answering:

- deepset/minilm-uncased-squad2

Recorded model revisions:

- Embedding model:
  1110a243fdf4706b3f48f1d95db1a4f5529b4d41
- QA model:
  934656cdda79824eabf503ed56e15c01ddbdbe3f

Additional model settings and software versions are stored
in the configs directory.

## 6. Methodology

### TF-IDF Baseline

The baseline uses TF-IDF vectorization with unigram and
bigram features, English stop-word removal, sublinear
term-frequency scaling, and cosine similarity.

The three highest-ranked passages are returned for each
question.

### Semantic Retrieval

The proposed method uses pretrained MiniLM sentence
embeddings to represent questions and passages.

Normalized vector similarity is used to rank the passages
and retrieve the three most relevant candidates.

### Evidence-Grounded QA Controller

Each retrieved passage is processed by the same
extractive question-answering model.

The controller validates whether the extracted answer
appears at the predicted character offsets in the passage.

The highest-confidence valid candidate is returned if it
meets the selected confidence threshold.

Otherwise, the system abstains.

The confidence threshold was selected using development
data only and frozen before final test evaluation.

Evidence span validation confirms that the extracted
text occurs in the cited passage. It does not independently
establish that the answer is semantically correct.

## 7. Course Concept Alignment

The project applies concepts from Jurafsky and Martin's
Speech and Language Processing.

| Course Concept | Project Application |
|---|---|
| Chapter 2: Text normalization | Tokenization and answer normalization |
| Chapter 5: Vector semantics and embeddings | Dense MiniLM sentence representations |
| Chapter 11: Information retrieval | Passage ranking and retrieval evaluation |
| Bounded agent concepts | Controlled retrieval, QA calls, and abstention |

The project connects traditional lexical retrieval with
modern semantic representations and controlled
question-answering behavior.

## 8. Evaluation Metrics

- Mean Reciprocal Rank at 3 (MRR@3)
- Recall@3
- Precision@3
- Hit@1
- Exact Match
- Token F1
- Supported Answer Accuracy
- Abstention Accuracy
- Overall Reliability
- Answer Coverage
- Execution Time
- Tool Calls

Retrieval metrics are calculated using answerable questions.

Supported answer accuracy requires an exact answer match
and a citation to the annotated reference passage.

Overall reliability combines supported correct answers
on answerable questions and correct abstentions on
unanswerable questions.

## 9. Development Results

| Metric | TF-IDF | Semantic |
|---|---:|---:|
| MRR@3 | 0.8900 | 0.6867 |
| Recall@3 | 0.9200 | 0.7600 |
| Precision@3 | 0.3067 | 0.2533 |
| Hit@1 | 0.8600 | 0.6400 |

TF-IDF demonstrated stronger retrieval performance
on the development dataset.

![Development Retrieval](images/retrieval_performance_comparison.png)

### Confidence Threshold Selection

Nine thresholds ranging from 0.1 to 0.9 were evaluated.

A shared threshold of 0.5 was selected by maximizing
average development reliability across both methods.

![Threshold Selection](images/confidence_threshold_selection.png)

![Development QA](images/qa_development_comparison.png)

## 10. Final Held-Out Test Results

### Retrieval Performance

| Metric | TF-IDF | Semantic |
|---|---:|---:|
| MRR@3 | 0.810 | 0.675 |
| Recall@3 | 0.900 | 0.820 |
| Precision@3 | 0.300 | 0.273 |
| Hit@1 | 0.730 | 0.560 |

![Final Retrieval Results](images/final_test_retrieval_comparison.png)

### Question Answering Performance

| Metric | TF-IDF | Semantic |
|---|---:|---:|
| Supported Answer Accuracy | 55% | 48% |
| Abstention Accuracy | 78% | 81% |
| Overall Reliability | 66.5% | 64.5% |
| Exact Match | 67% | 65% |
| Token F1 | 0.6733 | 0.6533 |
| Answer Coverage | 43% | 38% |
| Average Retrieval Time | 10.04 ms | 29.20 ms |
| Average Execution Time | 0.723 s | 0.789 s |
| Average Tool Calls | 4 | 4 |

![Final QA Results](images/final_test_qa_comparison.png)

## 11. Statistical Analysis

A paired bootstrap analysis was performed using 10,000
resamples with source articles as the resampling unit.

Differences are calculated as Semantic minus TF-IDF.

| Metric | Difference | 95% Confidence Interval |
|---|---:|---|
| MRR@3 | -0.135 | [-0.231, -0.038] |
| Recall@3 | -0.080 | [-0.167, 0.009] |
| Supported Accuracy | -0.070 | [-0.131, -0.012] |
| Overall Reliability | -0.020 | [-0.059, 0.014] |

![Bootstrap Analysis](images/bootstrap_confidence_intervals.png)

The confidence intervals for MRR@3 and supported answer
accuracy favor TF-IDF. The intervals for recall and
overall reliability include zero.

## 12. Paraphrase Robustness Experiment

Twenty answerable test questions were randomly selected
using seed 42 and paraphrased with AI assistance.

Both retrieval methods were evaluated using the same
models, corpus, controller, and frozen threshold.

| Metric Change | TF-IDF | Semantic |
|---|---:|---:|
| MRR@3 | +0.0167 | -0.0333 |
| Recall@3 | 0.0000 | -0.0500 |
| Supported Accuracy | 0.0000 | -0.0500 |
| Token F1 | 0.0000 | +0.0200 |

![Paraphrase Robustness](images/paraphrase_robustness_comparison.png)

The results suggest that TF-IDF remained competitive
under the selected wording changes. Because the sample
contains only 20 questions, these findings are exploratory.

## 13. Failure Analysis

| Outcome | TF-IDF | Semantic |
|---|---:|---:|
| Successful Supported Answer | 55 | 48 |
| Correct Abstention | 78 | 81 |
| Retrieval Failure | 10 | 18 |
| Incorrect Abstention | 27 | 27 |
| Incorrect Evidence Selection | 5 | 4 |
| Answer Extraction Failure | 3 | 3 |
| Answer on Unanswerable Question | 22 | 19 |

![Failure Analysis](images/failure_analysis_comparison.png)

Seven representative case studies are saved in:

results/failure_case_studies.jsonl

The analysis distinguishes failures caused by missing
reference passages from failures occurring after
successful retrieval.

### Representative Application Failure

Question:

What is the Polish name for the Saxon Garden?

Semantic retrieval output:

- Predicted answer: royal garden
- Correct answer: Ogród Saski
- Confidence: 0.669
- Threshold: 0.5
- Source article: Warsaw
- Tool calls: 4
- Execution time: 0.9772 seconds

The system retrieved a passage discussing the Saxon Garden
but extracted a phrase that did not answer the question.

This example demonstrates that model confidence and
the presence of an extracted evidence span do not
guarantee answer correctness.

## 14. Research Hypothesis Outcome

The predefined success criterion was not achieved.

- Required MRR@3 improvement: +0.05
- Observed MRR@3 difference: -0.135
- Supported answer accuracy difference: -0.07

TF-IDF achieved better retrieval performance and supported
answer accuracy in this experimental setting.

Semantic retrieval achieved slightly higher abstention
accuracy.

These findings suggest that traditional lexical retrieval
remains a competitive baseline for this dataset.

## 15. Interactive Application

Notebook 4 includes an interactive question-answering
interface implemented using ipywidgets.

Users can:

- Enter a natural language question.
- Select TF-IDF or semantic retrieval.
- Generate an answer or abstention.
- View model confidence.
- Examine the source article and document citation.
- Review the supporting passage.
- View execution time and tool calls.

The application does not require gold answers or
evaluation labels during inference.

## 16. Repository Structure

```text
FA26-COMP-672-Lekkala/
├── configs/
│   ├── experiment_config.json
│   ├── tfidf_config.json
│   ├── semantic_config.json
│   └── qa_config.json
├── data/
│   └── README.md
├── images/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_tfidf_baseline.ipynb
│   ├── 03_semantic_retrieval.ipynb
│   ├── 04_evidence_grounded_qa.ipynb
│   └── README.md
├── results/
├── requirements.txt
├── LICENSE
└── README.md
```

## 17. Installation and Reproduction

Clone the assigned repository:

```bash
git clone https://github.com/Rivier-Computer-Science/FA26-COMP-672-Lekkala.git
cd FA26-COMP-672-Lekkala
```

Install the required libraries:

```bash
python -m pip install -r requirements.txt
```

The notebooks were developed and executed in Google Colab.
The recommended reproduction environment is Google Colab
with a CPU runtime.

The final QA environment recorded:

- Python 3.13.18
- PyTorch 2.14.1+cpu
- Transformers 4.57.3
- Sentence Transformers 5.1.2
- Hugging Face Hub 0.36.2

The dependency file records the main requirements.
Earlier notebooks may contain their original installation
commands. Use the recorded final QA versions when running
Notebook 4 to avoid Transformers compatibility issues.

### Notebook Execution Order

1. Run 01_data_exploration.ipynb.
   Generate the fixed corpus, development and test datasets,
   experiment configuration, and dataset visualizations.

2. Run 02_tfidf_baseline.ipynb.
   Use the Day 1 artifacts to reproduce the TF-IDF baseline.

3. Run 03_semantic_retrieval.ipynb.
   Use the previous artifacts to reproduce semantic retrieval
   and development comparison results.

4. Run 04_evidence_grounded_qa.ipynb.
   Upload the earlier generated ZIP archives when requested.
   Execute development QA, threshold selection, final test
   evaluation, bootstrap analysis, paraphrase testing,
   failure analysis, and the interactive application.

The notebooks generate the following intermediate archives:

- day1_project_files.zip
- day2_tfidf_results.zip
- day3_semantic_results.zip
- day4_qa_results.zip
- final_project_results.zip

Saved predictions, metrics, and visualizations are available
in the results and images directories.

Use seed 42 and the recorded experiment configurations.
Do not adjust the confidence threshold using test results.

Runtime may vary depending on hardware, package versions,
model availability, and the Colab environment.

The notebooks contain the original experimental workflow.
A separate clean-environment reproduction has not been
independently verified.

## 18. Limitations

- The dataset is a limited English-language SQuAD subset.
- The test corpus contains only 1,204 passages.
- Pretrained embeddings may not capture every retrieval
  requirement effectively.
- Long passages may be truncated by the embedding model.
- Confidence scores are not calibrated probabilities.
- Evidence span validation does not guarantee factual
  or semantic correctness.
- SQuAD unanswerable labels are context-relative and do
  not establish that an answer is absent from the entire
  retrieval corpus.
- Reference passage matching is a strict evidence proxy
  that may exclude alternative valid supporting passages.
- Pretrained model exposure to benchmark data cannot be
  completely ruled out.
- The paraphrase experiment uses a small sample.
- Runtime measurements are environment-dependent.

## 19. Ethical Considerations

Question-answering systems can produce incorrect answers
with high confidence.

This project uses evidence citations and abstention to
improve transparency, but these mechanisms do not
eliminate misinformation.

The system should not be treated as a verified source
for medical, legal, financial, or other high-stakes
decisions.

Dataset attribution, reproducibility, transparent
reporting, and honest interpretation of negative
experimental results are important ethical considerations.

## 20. Future Improvements

- Hybrid lexical and semantic retrieval
- Cross-encoder passage reranking
- Retrieval-specific embedding models
- Improved confidence calibration
- Semantic evidence verification
- Larger and more diverse evaluation datasets
- More extensive paraphrase robustness testing

## 21. Conclusion

This project implemented and evaluated a complete
evidence-grounded question-answering pipeline.

The results show that semantic retrieval did not outperform
the TF-IDF baseline under the selected experimental
conditions.

TF-IDF achieved higher MRR@3, recall, and supported answer
accuracy, while semantic retrieval demonstrated slightly
better abstention accuracy.

The project highlights the importance of controlled
experiments, meaningful baselines, statistical analysis,
evidence validation, and detailed failure analysis when
evaluating language-processing applications.

## 22. Individual Contribution and AI Assistance

My project work included implementing and executing
the experimental notebooks, preparing dataset splits,
evaluating retrieval methods, implementing the QA
workflow, generating visualizations, testing the
interactive application, and maintaining the assigned
GitHub repository.

ChatGPT was used to assist with project planning,
code generation, debugging, paraphrase generation,
documentation, and interpretation of experimental results.

The reported performance values are based on the
saved notebook outputs and experimental result files.

Pretrained models and external Python libraries are
credited through their respective documentation.

## 23. References

1. Jurafsky, D., and Martin, J. H.
   Speech and Language Processing.
   https://web.stanford.edu/~jurafsky/slp3/

2. Rajpurkar, P., Jia, R., and Liang, P. (2018).
   Know What You Don't Know: Unanswerable Questions
   for SQuAD.
   https://arxiv.org/abs/1806.03822

3. Reimers, N., and Gurevych, I. (2019).
   Sentence-BERT: Sentence Embeddings using Siamese
   BERT-Networks.
   https://arxiv.org/abs/1908.10084

4. Scikit-learn Documentation.
   https://scikit-learn.org/

5. Hugging Face Transformers Documentation.
   https://huggingface.co/docs/transformers/

6. MiniLM Sentence Embedding Model.
   https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2

7. MiniLM Question Answering Model.
   https://huggingface.co/deepset/minilm-uncased-squad2

## 24. Project Status

- [x] Dataset exploration and preparation
- [x] TF-IDF baseline implementation
- [x] Semantic retrieval implementation
- [x] Evidence-grounded QA controller
- [x] Development threshold selection
- [x] Held-out test evaluation
- [x] Bootstrap confidence intervals
- [x] Paraphrase robustness experiment
- [x] Failure analysis
- [x] Interactive application
- [x] Experimental results and visualizations
- [x] Repository documentation
- [ ] Final report
- [ ] Final presentation
- [ ] Final submission

---

Developed as part of COMP-672, Fall 2026,
Rivier University.

