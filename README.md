<picture>
  <source media="(max-width: 700px)" srcset="assets/cover-phone.svg">
  <img src="assets/cover.svg" width="100%" alt="Emoji Sentiment Prediction. Is an emoji negative, neutral or positive? 969 emojis, 14 models compared, best test accuracy 66.5%.">
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776ab?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-f7931e?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/TensorFlow-ff6f00?logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/XGBoost-1f7fdb" alt="XGBoost">
  <a href="Emoji_Sentiment.ipynb"><img src="https://img.shields.io/badge/open-the_notebook-12845a?logo=jupyter&logoColor=white" alt="Open the notebook"></a>
  <a href="A_Comparative_Study_of_Classical_ML_Models_for_Emoji_Sentiment_Prediction.pdf"><img src="https://img.shields.io/badge/read-the_paper-8a3ffc" alt="Read the paper"></a>
</p>

This project predicts whether people use an emoji in a negative, neutral or positive way.
It compares 14 models on the [Emoji Sentiment Ranking](https://www.clarin.si/repository/xmlui/handle/11356/1048),
a public dataset built from 1.6 million tweets in 13 European languages.

The best model, a linear SVM, gets **66.5%** of the test emojis right. Always guessing
"positive" would get 49.5%.

## How it works

<picture>
  <source media="(max-width: 700px)" srcset="assets/pipeline-phone.svg">
  <img src="assets/pipeline.svg" width="100%" alt="Five steps: load 969 emojis, label each with its most common sentiment, build features, train 14 models on 775 emojis, and test on 194 emojis kept out of training.">
</picture>

The dataset has no tweet text, so the models learn from the emoji itself:

| Features | What they hold |
|---|---|
| **Numbers** | How often the emoji appears, where in the tweet, its Unicode number, and the length of its name |
| **Text** | TF-IDF of words and letter groups in the Unicode name, such as `FACE WITH TEARS OF JOY` |
| **Emotion words** | How many of 18 positive and 18 negative word parts the name contains, such as `love` or `cry` |
| **Embeddings** | MiniLM sentence embeddings of the name |

## Results

<picture>
  <source media="(max-width: 700px)" srcset="assets/results-phone.svg">
  <img src="assets/results.svg" width="100%" alt="Bar chart of test accuracy for 14 models. The SVM with emotion words is best at 66.5%, and KNN is lowest at 48.5%.">
</picture>

<details>
<summary><b>See the results as a table</b></summary>

| Model | Features | Test accuracy |
|---|---|---|
| **SVM + lexicon** | Text, numbers and emotion words | **66.5%** |
| Hybrid SVM, tuned | Text and numbers | 64.9% |
| SVM + lexicon, grid search | Text, numbers and emotion words | 64.4% |
| SVM + sentence embeddings | Embeddings, numbers and emotion words | 64.4% |
| Voting ensemble (random forest + SVM) | Text and numbers | 61.3% |
| SVM on text, C = 0.1 | Text | 60.8% |
| SVM on text, tuned | Text | 60.8% |
| SVM on text, best n-grams | Text | 60.8% |
| XGBoost | 7 numbers | 59.8% |
| ANN | 2 numbers | 58.8% |
| Hybrid SVM, C = 1 | Text and numbers | 58.2% |
| CNN | 2 numbers | 57.2% |
| Logistic regression | 2 numbers | 54.6% |
| KNN | 2 numbers | 48.5% |

</details>

**What we learned**

- Better features helped more than bigger models. The ANN and CNN saw only two numbers and stayed under 59%.
- Negative emojis are the hardest. The best model finds 10 of the 22 in the test set, against 75 of the 96 positive ones.
- The top four models are only two points apart, which is about four emojis.

**How far to trust it:** the test set is small, and some settings were chosen by looking at
test accuracy. In 5-fold cross-validation on the training emojis, the best model averages 59.6%.

## A few emojis and their scores

The score is the share of positive tweets minus the share of negative ones, so it runs from -1 to 1.

| Emoji | Name | Times used | Score |
|:-:|---|--:|--:|
| ❤️ | Heavy black heart | 8,050 | 0.75 |
| 😍 | Smiling face with heart-shaped eyes | 6,359 | 0.68 |
| 👏 | Clapping hands | 2,336 | 0.52 |
| 😂 | Face with tears of joy | 14,622 | 0.22 |
| 😭 | Loudly crying face | 5,526 | -0.09 |
| 👿 | Imp | 70 | -0.56 |

## The paper

[**A Comparative Study of Classical ML Models for Emoji Sentiment Prediction**](A_Comparative_Study_of_Classical_ML_Models_for_Emoji_Sentiment_Prediction.pdf)
(PDF, 8 pages) covers the related work, the method, and an analysis of the errors.

## Run it yourself

1. Get the code and install the packages:

   ```sh
   git clone https://github.com/dnsakibss/emoji-sentiment-prediction.git
   cd emoji-sentiment-prediction
   pip install -r requirements.txt
   ```

2. Download the dataset from [CLARIN.SI](https://www.clarin.si/repository/xmlui/handle/11356/1048)
   and save it in this folder as `Emoji Sentiment Ranking 1.0.zip`.
3. Run `jupyter notebook Emoji_Sentiment.ipynb` and run the cells from top to bottom.

You can also upload the notebook and the zip to [Google Colab](https://colab.research.google.com/),
where the project was made. The ANN and CNN start from random weights, so their results can change a little.

## Team

A course project at American International University-Bangladesh.

| | Worked on |
|---|---|
| **[Nazmus Sakib Sami](https://github.com/dnsakibss)** | Building the models and running the experiments |
| **Kanij Fatima Bushra** | Concept and data preparation |
| **Syeda Faiza Nawar** | Literature review and error analysis |
| **Kotha Dhar** | Evaluation, charts, and paper review and editing |

## Dataset credit

Kralj Novak P, Smailović J, Sluban B, Mozetič I (2015). *Sentiment of Emojis*. PLoS ONE 10(12): e0144296.
[Read the paper](https://doi.org/10.1371/journal.pone.0144296)
