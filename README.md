# Credit risk and phishing detection projects

Two data projects in SQL and Python by Akanksha Yadav, M.Sc. Mathematics student at NIT Calicut. Both look at the same question: when a model makes mistakes, which mistakes matter most?

| Project | What it does | Main result |
|---|---|---|
| [Credit Card Default Risk](Credit_Card_Default_Risk.ipynb) | Finds which customers are likely to default | Defaulters caught rose from 35.6% to 79.8% after tuning the cutoff |
| [Phishing Email Detection](Phishing_Email_Detection.ipynb) | Sorts emails into phishing or safe | 0.967 F1-score on 3,508 unseen emails |

## 1. Credit Card Default Risk

**Tools:** SQL (SQLite), Pandas, Scikit-learn, Matplotlib

**What I did**
- Split the data for 30,000 customers into 3 SQL tables and analysed it with joins, a CTE and window functions.
- Compared Logistic Regression with Random Forest, using separate data for training, choosing the model and final testing.
- Chose the cutoff by cost, assuming a missed defaulter costs 5 times as much as a false alarm.

**What I found**
- 50.3% of customers who were late in September defaulted, against 13.8% of the rest.
- Random Forest did best, with a ROC-AUC of 0.784 on 6,000 unseen customers.

| Cutoff | Defaulters caught | Precision | False alarms | Cost |
|---|---|---|---|---|
| 0.50 | 35.6% | 68.3% | 220 | 4,490 |
| 0.15 | 79.8% | 34.6% | 1,999 | 3,339 |

The lower cutoff cuts the estimated cost by about 26%, but about 2 in 3 flagged customers would not have defaulted. It suits low-cost steps such as reminders, not refusing credit.

**Limits:** the data is from Taiwan in 2005, and the 5 to 1 cost is an assumption. I left sex, age, marriage and education out of the models on purpose.

## 2. Phishing Email Detection

**Tools:** Pandas, Scikit-learn (TF-IDF, Logistic Regression, Random Forest)

**What I did**
- Cleaned 18,650 emails, removing 1,114 blank or repeated entries.
- Turned the text into TF-IDF features and compared two models on 3,508 unseen emails.

**What I found**

| Model | F1-score (phishing) | Recall (phishing) | Phishing missed | False alarms |
|---|---|---|---|---|
| Logistic Regression | 0.967 | 96.4% | 47 | 38 |
| Random Forest | 0.965 | 97.4% | 34 | 60 |

The scores are close, so the choice depends on which mistake costs more. Random Forest misses less phishing, while Logistic Regression raises fewer false alarms.

**Limits:** some of the strongest phishing words are years, such as 2004 and 2005. The model may be partly learning when an email was sent, so it should be tested on newer emails before any real use.

## How to run

Open a notebook and click **Open In Colab** at the top, then choose **Runtime > Run all**. The data loads by itself.

## Data sources

- Default of Credit Card Clients, I-Cheng Yeh, [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients), CC BY 4.0
- Phishing Email Detection, Cyber Cop (Kaggle), [Hugging Face copy](https://huggingface.co/datasets/zefang-liu/phishing-email-dataset), LGPL-3.0
