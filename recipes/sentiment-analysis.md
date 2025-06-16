---
title: Sentiment Analysis
description: >-
  This advanced transformation uses the Vader sentiment tool to perform
  sentiment analysis on some text data. This guide shows you how to use third
  party libraries.
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
"""
Setup:
* A record sent to this transform in column 'value' requires sentiment analysis
* Setup a data service and data flow with your data
* Use this guide as a template for using third party libraries
"""
from pyspark.sql import DataFrame, SparkSession
from typing import List
import pyspark.sql.types as T
import pyspark.sql.functions as F

# Pip install additional python packages in the transform component
import sys
import subprocess
subprocess.check_call([sys.executable, "-m", "pip", "install", "--target", "/tmp/pypkg", "vaderSentiment"])
sys.path.append("/tmp/pypkg")

# Initialize the model
from vaderSentiment.vaderSentiment import SentimentIntensityAnalyzer
analyzer = SentimentIntensityAnalyzer()


# PySpark user defined functions to parallelize the sentiment encoding
@F.udf('string')
def get_sentiment(review: str):
    scores = analyzer.polarity_scores(review)
    return 'NEGATIVE' if scores.get('pos') < scores.get('neg') else 'POSITIVE'

def transform(spark_session: SparkSession, inputs: List[DataFrame], credentials=None) -> DataFrame:
    df = inputs[0]
    spark_session.sparkContext.addFile('/tmp/pypkg/vaderSentiment', recursive=True)
    
    return (df
            .withColumnRenamed('value', 'review')
            .withColumn('sentiment', get_sentiment(F.col('review')))
            .select('sentiment', 'review'))

```

```json Response Example
{"success":true}
```

# Setup

<!-- python@1-6 -->

We'll need to get a few things done before we can start. Let's review them.

# Install Vader

<!-- python@12-19 -->

These spark jobs run within containers imaged from a base format. If the base image does not include the library you are looking for, install it in this way.

# Setup the transform

<!-- python@29 -->

The platform will create the transform for you, as usual.

# Add spark context file

<!-- python@31 -->

The Vader sentiment tool requires a file in context. Add the file to the spark context so Vader can find it.

# User Defined Function

<!-- python@23-27 -->

Add a UDF to process the actual sentiment business rules. We do this as a user defined function so spark can parallel process the analysis.

# Return Records

<!-- python@33-36 -->

Return the sentiment analysis.