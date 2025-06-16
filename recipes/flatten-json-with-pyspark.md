---
title: Flatten json with PySpark
description: >-
  Let's flatten some json we've already read into a text column. This is how you
  might do it using out of the box pyspark.
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
"""
Let's propose that you've ingested some raw json and now you'd like to flatten it
into something more useful. Here's how.

For this recipe, we'll use a specific json document. You can use a different one, if you
like, and follow along.

I'm assuming you know how to ingest data at this point, so we'll skip that part. If you
have questions, skip to another recipe first.


{
    "before": "8881627846f054db5d694ca0e9892cbd10119123",
    "commits":
    [
        {
            "author":
            {
                "email": "8af56de68279cb6f5ed022f31af18b9fcdcc2e92@example.com",
                "name": "Evangel63"
            },
            "distinct": true,
            "message": "stuff",
            "sha": "fb4c7ba67e8b418bbb17b19dd554f0dbe4793fa1",
            "url": "https://api.github.com/repos/Evangel63/Human-Body-Simulator/commits/fb4c7ba67e8b418bbb17b19dd554f0dbe4793fa1"
        }
    ],
    "distinct_size": 1,
    "head": "fb4c7ba67e8b418bbb17b19dd554f0dbe4793fa1",
    "push_id": 554240493,
    "ref": "refs/heads/HBS",
    "size": 1
}

"""

from pyspark.sql import DataFrame, SparkSession
import pyspark.sql.functions as F
from pyspark.sql.types import *
from typing import List


payload_schema = StructType([
    StructField("push_id", StringType()),
    StructField("commits", ArrayType(
        StructType([
            StructField("sha", StringType()),
            StructField("author", StructType([
                StructField("email", StringType()),
                StructField("name", StringType())
            ])),
            StructField("message", StringType())
        ])
    ))
])

def transform(spark_session: SparkSession, inputs: List[DataFrame], credentials=None) -> DataFrame:
    df = inputs[0]
    return df \
        .where(F.col("type") == F.lit("FlattenMe")) \
        .withColumn("parsed_payload", F.from_json("payload", payload_schema)) \
        .select(
            F.col("created_at"),
            F.explode(F.col("parsed_payload.commits")).alias("commit"),
        ) \
        .select(
            F.col("commit.sha").alias("commit_sha"),
            "*",
            F.col("commit.message").alias("commit_message"),
      			F.explode(F.col("commit.author")).alias("author"),
        ) \
			  .select(
            "*",
            F.col("author.email").alias("author_email"),
      			F.explode(F.col("author.name")).alias("author_name"),
        ) \
        .drop("commit") \
  			.drop("author")
        
```

```json Response Example
{"success":true}
```

# Setup

<!-- python@1-10 -->

Some discussion about what it is we are going to do.

# Understand the json

<!-- python@12-33 -->

This is the json record we are going to flatten. It happens to be a git commit record but you can use whatever you like.

# Create the Transformation

<!-- python@57 -->

Create a pyspark transform as you normally would. The platform will create your method template for you so not a lot of work to do yet.

# Define a Schema

<!-- python@43-55 -->

Pyspark json works really well when a schema is defined. Since we know what data we have, we've created the schema here. Adjust yours as you need to.

# Only flatten the records we flagged

<!-- python@60 -->

Since the input contains things we don't want to flatten, let's only work on the ones marked "FlattenMe".

# Parse the json

<!-- python@61 -->

This line will load the raw json and convert it into something the dataframe can make sense of.

# Start shreding

<!-- python@64 -->

We start the shredding process and move down through the schema selecting out the fields we would like to have. The 'explode' command flattens nested json into more rows and columns.

# Drop the extras

<!-- python@77-78 -->

As work is exploded, spark will create extra columns with data in it that we no longer need. Since these are temporary, let's drop them so they don't get written out.

# Return the new schema

<!-- python@63,67,74,69 -->

The result of this is the schema we were looking for:
- created_at
- commit_sha
- commit_message
- author_email
- author_name

There will be a few other columns but we don't mind at the moment.