# Naive Bayes Classifier using Spark MapReduce

A multinomial Naive Bayes text classifier for news articles (4 classes: World, Sports, Business, Sci/Tech), implemented with low-level RDD `map`/`reduceByKey`/`flatMap` operations rather than Spark's built-in ML classifier, to demonstrate the underlying MapReduce mechanics directly.

## Files
- `Naive_Bayes_Classifier_using_Spark_MapReduce.ipynb` — main notebook
- `data/` — expects `train_00000_of_00001.parquet` and `test_00000_of_00001.parquet` (see below)

## Approach
1. Load train/test data (`text`, `label` columns) from Parquet.
2. Preprocess: tokenize → remove stop words → stem (Porter stemmer via NLTK).
3. Train: compute class priors and word-given-class counts via RDD `reduceByKey`, broadcast the resulting lookup tables to workers.
4. Predict: for each test document, compute log-likelihood per class with Laplace smoothing and pick the argmax.
5. Evaluate: overall and per-class accuracy computed via RDD aggregation.

## Data
This project expects an AG News–style dataset with 4 classes (0=World, 1=Sports, 2=Business, 3=Sci/Tech). The parquet files are **not included** in this repo — add your own copies to `data/` before running, using these exact filenames:
- `data/train_00000_of_00001.parquet`
- `data/test_00000_of_00001.parquet`

## Running
```bash
jupyter notebook Naive_Bayes_Classifier_using_Spark_MapReduce.ipynb
```

## Output
Overall accuracy and a per-class accuracy breakdown printed at the end of the notebook.