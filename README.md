# Module 7 Week A — Integration Task: Domain-Shift Analysis

Apply a fine-tuned app-review sentiment classifier from Lab 7A to a tech / entertainment news corpus and analyze how it behaves under domain shift.

Full instructions: see the **Integration Task 7A guide** linked in TalentLMS.

## Model

Hugging Face Hub model URL: https://huggingface.co/osamaharrab/m7-app-review-sentiment

The model was trained for app-review sentiment classification with negative, neutral, and positive labels. That training domain is short consumer-review text where the sentiment target is usually direct: a user is praising, criticizing, or neutrally describing an app experience.

This integration task applies the same model to tech, entertainment, and digital-culture news articles. That is intentionally out of domain. News prose is longer, more factual, and often contains mixed signals: reported quotes, crime or legal events, product analysis, promotional celebrity coverage, and neutral background context. Applying the model here helps show where sentiment features transfer and where the model confuses event severity, writing tone, and actual opinion.

## Reproduce Predictions

Install dependencies, set the model id, and run the full prediction target:

```bash
cp .env.example .env       # then edit MODEL_HUB_ID
pip install -r requirements.txt
make apply
```

The expected local configuration is:

```bash
MODEL_HUB_ID=osamaharrab/m7-app-review-sentiment
```

`make apply` reads `MODEL_HUB_ID` from the environment or `.env`, applies the model to `data/tech_news_articles.csv`, and writes `predictions.csv` with one row per article.

## Quick Start

```bash
pip install -r requirements.txt
cp .env.example .env       # then edit MODEL_HUB_ID
make smoke                 # CI substitute model on 5-row fixture
make apply                 # real model on full 1,033-row tech-news corpus
pytest tests/ -v
```

## Outputs

The generated prediction file has four columns:

| Column | Description |
|---|---|
| `article_id` | Source article id from the input corpus. |
| `text_excerpt` | First 200 characters of the article text. |
| `predicted_label` | Label selected by the model from `model.config.id2label`. |
| `predicted_probability` | Max softmax probability for the predicted class. |

The domain-shift writeup is in `domain-shift-analysis.md` and summarizes prediction distribution, confidence distribution, qualitative examples, and production judgment.

## Submission

Open a PR from `integration-7a-domain-shift` into `main`. Paste the PR URL into TalentLMS → Module 7 → Integration Task 7A.

---

## License

This repository is provided for educational use only. See [LICENSE](LICENSE) for terms.

You may clone and modify this repository for personal learning and practice, and reference code you wrote here in your professional portfolio. Redistribution outside this course is not permitted.
