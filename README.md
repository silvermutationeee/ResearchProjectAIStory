# Does earlier story context help Qwen write the ending?

This project tests whether showing Qwen the first two setup sentences helps it write an ending closer to the original. For each of 1,000 stories, **Qwen2.5-1.5B-Instruct** generates one ending after reading sentences 3–4 and another after reading sentences 1–4. Both generations are scored against the human-written fifth sentence using BERTScore F1. [Qwen model card](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) · [BERTScore paper](https://arxiv.org/abs/1904.09675)

## Dataset

ROCStories is a collection of short English stories about everyday situations. The notebook loads the Winter 2017 Parquet file from Hugging Face, filters incomplete and duplicate rows, and samples 1,000 distinct stories with seed 42. The download in the notebook is pinned to revision `e23cf6b56e8bff71e3a157d450934b1bc2f4a73e`. The full corpus stays at its source. [Winter 2017 data file](https://huggingface.co/datasets/qikp/rocstories-cloze/blob/main/ROCStories_winter2017.parquet) · [Original dataset site](https://www.cs.rochester.edu/nlp/rocstories/) · [Mostafazadeh et al. (2016)](https://aclanthology.org/N16-1098/)

## Run in Google Colab

1. Open a fresh Colab runtime and use **File → Upload notebook** to open [`notebook/project.ipynb`](notebook/project.ipynb).
2. Use **Runtime → Change runtime type** to select a GPU, then choose **Runtime → Run all**. The setup cell installs the dependencies. The notebook fetches the public dataset and model files and draws the charts inline.
3. The default `RUN_MODE = "full"` runs all 1,000 story pairs. Set `RUN_MODE = "pilot"` for a quick check on 12 stories. The last cell exports the run files to a ZIP in Colab’s Files panel.

To run locally, use Python 3.10 or newer. A CUDA-enabled PyTorch install and a GPU make the full experiment faster.

```bash
python -m pip install -r requirements.txt
jupyter notebook notebook/project.ipynb
```

## Results

In the saved Colab run, mean BERTScore F1 rose from **0.8899** with two sentences to **0.8925** with four. The mean paired gain was **+0.0026**, with a 95% bootstrap confidence interval of **+0.0017 to +0.0036**. The four-sentence prompt scored higher on 555 stories, tied on 5, and scored lower on 440.

- [Evaluation metrics](results/evaluation.csv) include the paired gain, bootstrap interval, and exploratory correlations.
- [Representative outputs](results/representative_outputs.csv) contain both generations and the AI-assisted review ratings for seven stories. Read the original endings alongside them in Section 4 of the notebook.
- [Ending length histogram](results/figures/ending_length_histogram.png), [BERTScore comparison](results/figures/bertscore_comparison.png), and [correlation heatmap](results/figures/correlation_heatmap.png).
- [Project report (PDF)](report.pdf) summarizes the method, results, and limitations.
