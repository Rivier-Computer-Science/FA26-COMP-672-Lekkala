# FA26-COMP-672-Lekkala
# Evidence-Grounded Question Answering: Does Semantic Retrieval Improve Answer Reliability?

## Project Overview

This project investigates whether semantic retrieval using sentence embeddings can improve evidence retrieval and answer reliability compared to traditional TF-IDF retrieval. The system will retrieve relevant passages, extract answers supported by evidence, provide source citations, and abstain when sufficient evidence is unavailable.

## Research Question

Does semantic retrieval improve evidence retrieval and supported answer accuracy compared to TF-IDF retrieval, particularly when questions are expressed using different wording?

## Dataset

The project will use a subset of the SQuAD 2.0 dataset, which contains English-language passages with answerable and unanswerable questions.

Dataset source: https://rajpurkar.github.io/SQuAD-explorer/

Development and test questions will be separated by source article to reduce data leakage.

## Methodology

- Baseline: TF-IDF with cosine similarity.
- Proposed method: Semantic retrieval using pretrained sentence embeddings.
- Answer extraction: Pretrained extractive question-answering model.
- Bounded controller: Evidence validation, source citations, tool-call limits, and abstention.

Both retrieval approaches will use the same corpus, retrieval depth, and question-answering model to ensure a controlled comparison.

## Evaluation Metrics

- Mean Reciprocal Rank (MRR@3)
- Recall@3
- Supported answer accuracy
- Abstention accuracy
- Execution time
- Tool-call counts
- 95% paired bootstrap confidence intervals

The primary success criterion is an improvement of at least 0.05 in MRR@3 without reducing supported answer accuracy.

## Technologies

- Python
- Google Colab
- Scikit-learn
- Sentence Transformers
- Hugging Face Transformers
- NumPy
- Pandas
- Matplotlib

## Course Alignment

- Chapter 2: Text normalization and tokenization
- Chapter 5: Embeddings and vector representations
- Chapter 11: Information retrieval
- Lecture 12: Bounded agents and evidence validation

## Planned Project Structure

- notebooks/: Data exploration and experiments
- src/: Retrieval and question-answering implementation
- data/: Dataset instructions and split information
- configs/: Experimental configurations
- results/: Predictions and evaluation metrics
- images/: Experimental visualizations
- report/: Final project report
- presentation/: Final project presentation

## Development Progress

- [x] Project proposal approved
- [x] Instructor-assigned repository received
- [ ] Dataset exploration
- [ ] Data preprocessing and evaluation splits
- [ ] TF-IDF baseline implementation
- [ ] Semantic retrieval implementation
- [ ] Evidence-grounded question answering
- [ ] Controlled experiments
- [ ] Failure analysis and visualization
- [ ] Final report and presentation

## Responsible AI and Reproducibility

The project will use publicly available data according to its usage conditions. Experimental settings, dependencies, random seeds, predictions, and limitations will be documented to support reproducibility. External resources and generative AI assistance will be acknowledged.

## Project Status

Status: Completed

Implemented TF-IDF vectorization using unigram and bigram features.

Indexed 1,204 passages with 90,223 vocabulary features.

Implemented cosine similarity-based top-3 retrieval.

Evaluated retrieval performance using the development dataset.

Achieved MRR@3 of 0.890, Recall@3 of 0.920, and Hit@1 of 0.860.

Identified retrieval limitations through an initial failure example.

Saved evaluation predictions, metrics, configurations, and performance visualizations.
