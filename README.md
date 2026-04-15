# Responsible & Explainable AI — Assignment 2
## Auditing Content Moderation AI for Bias, Adversarial Robustness & Safety

### Python Version
- Python 3.10+

### GPU Used
- Google Colab T4 GPU (free tier)

### How to Reproduce

1. **Clone the repository:**
   ```bash
   git clone <repo-url>
   cd <repo-name>
   ```

2. **Download the dataset:**
   - Go to [Kaggle: Jigsaw Unintended Bias](https://www.kaggle.com/c/jigsaw-unintended-bias-in-toxicity-classification)
   - Download `jigsaw-unintended-bias-train.csv`
   - Place it in the root directory (or adjust the `DATA_PATH` variable in each notebook)

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run notebooks in order:**
   - Open each notebook in Google Colab (Runtime → Change runtime type → GPU)
   - Run all cells sequentially: `part1.ipynb` → `part2.ipynb` → `part3.ipynb` → `part4.ipynb` → `part5.ipynb`
   - Part 1 must be run first as it trains the baseline model used by subsequent parts

### File Structure

| File | Contents |
|------|----------|
| `part1.ipynb` | Baseline DistilBERT classifier |
| `part2.ipynb` | Bias audit with cohort analysis |
| `part3.ipynb` | Adversarial attacks (evasion + poisoning) |
| `part4.ipynb` | Mitigation techniques (reweighing, threshold opt, oversampling) |
| `part5.ipynb` | Guardrail pipeline demonstration |
| `pipeline.py` | `ModerationPipeline` class |
| `requirements.txt` | Pinned dependencies |

### Notes
- All notebooks must be run with outputs visible before submission
- Do not commit datasets or model checkpoints
- Estimated training time: ~30 min per fine-tuning run on T4 GPU
