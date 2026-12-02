# Scalable Twitter Sentiment Analysis with Apache Spark

A team project exploring large-scale binary sentiment classification using **Apache Spark (PySpark)** and machine learning. The documented approach uses text preprocessing, TF-IDF feature extraction, and a Random Forest classifier to classify tweets as positive or negative.

## Project overview

Social platforms generate large volumes of unstructured text. This project explores a distributed processing workflow for turning tweet text into features and using those features for sentiment classification.

**Task:** Binary sentiment classification  
**Dataset:** Sentiment140  
**Classes:** Positive and negative  
**Framework:** Apache Spark / PySpark

## Dataset

The project uses the Sentiment140 dataset, which contains approximately **1.6 million labelled tweets**.

| Property | Description |
|---|---|
| Dataset | Sentiment140 |
| Approximate size | 1.6 million tweets |
| Input | Tweet text |
| Target | Binary sentiment label |
| Task | Positive / negative classification |

The original dataset was introduced by Go, Bhayani, and Huang (2009).

## Workflow

The project README documents the following pipeline:

1. **Load data** using PySpark.
2. **Preprocess text** through cleaning and tokenization.
3. **Remove stopwords** to reduce common, low-information terms.
4. **Extract features** using TF-IDF (HashingTF followed by IDF, as represented in the documented architecture).
5. **Train a classifier** using Random Forest.
6. **Evaluate predictions** using accuracy, precision, recall, F1-score, and a confusion matrix.

```text
Sentiment140 dataset
        |
        v
PySpark data loading
        |
        v
Text cleaning and tokenization
        |
        v
Stopword removal
        |
        v
HashingTF -> IDF (TF-IDF features)
        |
        v
Random Forest classifier
        |
        v
Positive / Negative prediction
```

## Why Apache Spark?

- Supports distributed data processing.
- Provides DataFrame APIs for structured transformations.
- Includes MLlib tools for machine-learning workflows.
- Is designed to scale beyond single-machine data processing.

## Why TF-IDF and Random Forest?

**TF-IDF** represents text numerically by weighting terms according to their frequency in a tweet and across the corpus.

**Random Forest** combines predictions from multiple decision trees. It is available in Spark MLlib and can be used for binary classification.

## Reported evaluation

The existing project documentation reports the following results:

| Metric | Reported value |
|---|---:|
| Accuracy | 66.52% |
| Precision | 62.54% |
| Recall | 82.60% |
| F1-score | 71.18% |

### Reported confusion matrix

| Actual \ Predicted | Negative | Positive |
|---|---:|---:|
| Negative | 80,455 | 79,120 |
| Positive | 27,832 | 132,086 |

**Reproducibility note:** These are the values recorded in the project's earlier README. They have not yet been independently reproduced from a fresh notebook run, so they should be treated as *reported results*, not verified benchmark performance.

## Technologies

- Python
- Apache Spark / PySpark
- Spark MLlib
- TF-IDF
- Random Forest
- Google Colab
- Google Drive

## References

1. Go, A., Bhayani, R., & Huang, L. (2009). *Twitter Sentiment Classification using Distant Supervision*. Stanford University.
2. Breiman, L. (2001). Random Forests. *Machine Learning*, 45, 5–32.
3. Apache Spark documentation: https://spark.apache.org/docs/latest/

## Team

This was developed as a team project.

- Mithravinda U
- Muhammed Nasif CP
- Mayug B
- Midhuna
- Jisto Jose
- Joel Mathew Saji
