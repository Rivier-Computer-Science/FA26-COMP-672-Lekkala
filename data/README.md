# Dataset Information

## Data Source

This project uses the Stanford Question Answering Dataset (SQuAD 2.0), which contains answerable and unanswerable questions based on Wikipedia passages.

- Official website: https://rajpurkar.github.io/SQuAD-explorer/
- Hugging Face dataset: https://huggingface.co/datasets/rajpurkar/squad_v2
- Dataset license: CC BY-SA 4.0

## Experimental Dataset

| Component | Size |
|---|---:|
| Development questions | 100 |
| Test questions | 200 |
| Unique retrieval passages | 1,204 |
| Development articles | 10 |
| Test articles | 25 |
| Random seed | 42 |

Both evaluation datasets contain an equal distribution of answerable and unanswerable questions. Development and test articles are separated to prevent overlap between evaluation sets.

## Dataset Reproduction

Open and execute `notebooks/01_data_exploration.ipynb` from beginning to end in Google Colab.

The notebook generates the following files:

- `data/corpus.jsonl`
- `data/dev_questions.jsonl`
- `data/test_questions.jsonl`

The generated datasets are maintained locally rather than directly uploaded to this public repository. The experimental configuration is available in `configs/experiment_config.json`.

The test dataset is reserved for final evaluation and will not be used for model tuning.

## Limitations

Unanswerable questions in SQuAD 2.0 are defined relative to their original context passages. An answer may potentially exist in another passage within the retrieval corpus.
