# Fake News Headline Classification

Compare five pretrained transformer models on a binary news-headline classification task. The notebooks clean the data, fine-tune each model, and compare saved accuracy, F1 scores and run times.

## Features

- English-headline filtering and dataset plots.
- BERT-Base, BERT-Large, DistilBERT, MobileBERT and TinyBERT experiments.
- Separate training, validation and test sets.
- Saved metrics and a [model comparison notebook](notebooks/compare_headline_models.ipynb).

Built with Python, PyTorch, Hugging Face Transformers and Datasets, pandas, scikit-learn, langid, Matplotlib and seaborn.

## Saved results

The notebooks report 19,174 rows after cleaning, split into 13,421 training, 2,877 validation and 2,876 test rows. Each model was trained for one epoch. F1 uses weighted averaging.

| Model | Test accuracy | Test F1 | Notebook |
|---|---:|---:|---|
| BERT-Large | 95.20% | 0.9520 | [Train](notebooks/train_bert_large_headlines.ipynb) |
| BERT-Base | 95.17% | 0.9517 | [Train](notebooks/train_bert_base_headlines.ipynb) |
| DistilBERT | 95.13% | 0.9513 | [Train](notebooks/train_distilbert_headlines.ipynb) |
| MobileBERT | 94.23% | 0.9423 | [Train](notebooks/train_mobilebert_headlines.ipynb) |
| TinyBERT | 93.22% | 0.9322 | [Train](notebooks/train_tinybert_headlines.ipynb) |

These are single-run results saved with the project. Training has not been reproduced in the documented setup. Hardware details are incomplete, so recorded times are not a controlled speed comparison. Whole-row duplicate removal does not guarantee distinct headlines across splits.

The models learn the dataset's labels: `0 = REAL`, `1 = FAKE`. They do not verify the truth of a news claim.

## Data

[data/fake_news.xlsx](data/fake_news.xlsx) contains 20,800 rows with `id`, `title`, `author`, `text` and `label` columns. The model input is `title`. Cleaning also removes rows with missing article text before dropping that column.

The dataset's source and reuse terms have not been established.

## Setup and use

Python 3.10 or newer is needed. Use a terminal in the project folder:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m jupyterlab
```

On macOS or Linux, use `.venv/bin/python` in place of `.venv\Scripts\python`.

Open `notebooks/compare_headline_models.ipynb` and run its cells to inspect the saved results. This notebook needs pandas and the supplied JSON files; it does not train a model.

To train a model, open its training notebook and run cells from top to bottom. The notebook must start in the project root or the `notebooks` folder. Training needs internet access to download pretrained files and suitable compute; a GPU is recommended. The dependency list is not a fully pinned environment, and the full training workflow has not been tested with it.

Each training run saves checkpoints and `metrics.json` under `runs/<model>/<timestamp>/`. The saved files in `results/` remain unchanged. To compare a new run, explicitly select its metrics instead of treating it as the same experiment.

Pretrained checkpoints used: `bert-base-uncased`, `bert-large-uncased`, `distilbert-base-uncased`, `google/mobilebert-uncased`, and `huawei-noah/TinyBERT_General_4L_312D`.

## Dataset visual

![Headline word counts by dataset label](assets/headline_length_by_label.png)

Headline lengths after cleaning, grouped by dataset label: `0 = REAL`, `1 = FAKE`.
