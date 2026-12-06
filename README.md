# Evaluating AI: a hands-on workshop

[日本語版はこちら: README_ja.md](README_ja.md)

Materials for a two-hour introduction to evaluating large language models (LLMs), written for historians and other humanities researchers. No programming experience is needed: you run the cells one by one and, where invited, change something small.

Three small open models are given tasks related to historical information, in English and Japanese: checking whether historical statements are true, answering short questions, a published multiple-choice benchmark, reading text in images (OCR), and translation. We then evaluate their replies.

## The two notebooks

| Notebook | What it does | What it needs | Open in Colab |
|---|---|---|---|
| `eval_workshop_2_run_eval.ipynb` | **Start here.** Evaluates the saved model replies and explains each evaluation method. | No GPU. Runs in a few seconds. | [Open](https://colab.research.google.com/github/donaldsturgeon/evaluation_workshop/blob/main/eval_workshop_2_run_eval.ipynb) |
| `eval_workshop_1_run_models.ipynb` | Downloads the three models, runs them on the tasks, and saves their replies. Optional: come back to it to run your own experiments. | A GPU, and a download of about 6 GB of models. | [Open](https://colab.research.google.com/github/donaldsturgeon/evaluation_workshop/blob/main/eval_workshop_1_run_models.ipynb) |

You do **not** need to run notebook 1 first. The replies we produced with it are already in the `outputs` folder, so notebook 2 works on its own.

The two files ending in `_executed.ipynb` are the same notebooks after a complete run, with all results and charts shown. Open them on GitHub if you only want to read the results, or to compare them with your own.

## The two folders

| Folder | What is in it | Who made it |
|---|---|---|
| `inputs/` | The questions we ask and the gold (correct) answers: claims, questions, a published benchmark, OCR images, sentences to translate | People, before any model was run |
| `outputs/` | What the models actually replied, one row per reply | Notebook 1 |

You do not have to download these folders yourself. The first code cell of each notebook ("Get the workshop files") downloads them from this repository into the folder the notebook is running in. A file that is already there is never replaced, so replies you create yourself with notebook 1 are kept.

All the files are CSV tables. You can open them in a spreadsheet program to read the questions and the replies side by side.

## How to use the notebooks on Google Colab

1. Click **Open** next to notebook 2 in the table above. You need a Google account.
2. Paste your OpenRouter key into the cell **Setup 1: API key and packages**, between the quotation marks after `OPENROUTER_KEY =`. The key is used only in the last part of section 7 (LLM-as-judge). Everything else works without it.
3. Run the cells in order: click a cell and press **Shift+Enter**. Some cells show only a title; their code is hidden because it is not important for the workshop. They must still be run. Double-click the title if you want to see the code.
4. Cells marked **✏️ Your turn** invite you to change something and run the cell again.

To run notebook 1 on Colab, first choose **Runtime > Change runtime type > T4 GPU**. The first run downloads the models; after that the whole notebook takes roughly ten minutes.

### Keeping your own outputs on Colab

Each Colab notebook runs on its own temporary computer, and its files disappear when you close it. So by default, replies that you create in notebook 1 are **not** seen by notebook 2, which downloads the replies stored in this repository instead.

To use your own replies in notebook 2, set `USE_GOOGLE_DRIVE = True` in the first code cell of **both** notebooks (double-click the cell title "Get the workshop files" to see the code). The files are then kept in a folder called `evaluation_workshop` in your Google Drive, and both notebooks work there.

## How to use the notebooks on your own computer

1. Download the two notebooks (or the whole repository: **Code > Download ZIP**).
2. Install Python 3.10 or newer, then the packages:

   ```
   pip install jupyter pandas numpy matplotlib scikit-learn pillow requests "sacrebleu[ja]"
   ```

   For notebook 1, also:

   ```
   pip install torch torchvision "transformers>=5.2" accelerate
   ```

3. Start Jupyter (`jupyter lab`) in the folder that contains the notebooks, and open notebook 2.

The `inputs` and `outputs` folders are created next to the notebooks the first time you run one of them. If you downloaded the whole repository they are already there, and nothing is downloaded.

Notebook 1 needs an NVIDIA GPU or an Apple Silicon Mac. It also runs without either, but very slowly.

## What you need to know about the data

- **This is teaching material, not a benchmark.** The datasets are small and were written for this workshop. Do not use the numbers to draw conclusions about the models.
- **Claims and questions** (`claims.csv`, `qa.csv`, built from `facts.csv`) were drafted with AI assistance and checked against reference sources. Errors may remain.
- **Translation sentences** (`translation.csv`): the sentences and their reference translations were written with AI assistance (Claude) and have not been fully checked by human translators.
- **OCR images** (`inputs/ocr/`) were rendered from public-domain texts taken from Wikisource (the Gettysburg Address, the United States Declaration of Independence, the diary of Samuel Pepys, and 方丈記), using the fonts EB Garamond and Shippori Mincho (SIL Open Font License). Two images were altered on purpose; the notebooks explain why.
- **JMMLU** (`inputs/jmmlu_japanese_history.csv`, and the questions repeated in `outputs/jmmlu_runs.csv`): the Japanese-history part of the [JMMLU benchmark](https://github.com/nlp-waseda/JMMLU) by the Waseda University NLP group, licensed [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). The questions are unchanged; column names and question numbers were added. Non-commercial use only.
- **Model replies** in `outputs/` were produced by notebook 1 with the open models Qwen2.5-0.5B-Instruct, Qwen2.5-1.5B-Instruct and Qwen3.5-0.8B. If you run notebook 1 yourself, your replies may differ slightly, because results depend on the hardware.
- **The LLM judge** in notebook 2 sends the sentences it rates to an online model through OpenRouter. Do not use it for unpublished or sensitive material without thinking about this first.
