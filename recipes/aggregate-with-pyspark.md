---
title: Aggregate with PySpark
description: >-
  This is a simple recipe that shows you how to aggregate data using PySpark.
  You might have something more difficult to do, but let's start here.
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
"""
I'm assuming you know how to ingest some data and that you have some data with a
numeric column you'd like to sum up. If not, head over to a recipe that can help
you do that. If you're ready to go, follow along!
"""

def transform(spark_session: SparkSession, inputs: List[DataFrame], credentials=None) -> DataFrame:
    
    df0 = inputs[0]

    return df0 \
        .select("grouping_column_name") \
        .groupBy("grouping_column_name") \
        .agg(F.sum("numeric_column").alias("my_grouped_sum"))
```

```json Response Example
{"success":true}
```

# Setup

<!-- python@1-5 -->

Some basic setup information here. This is going to be simple, so just find an easy data set to work with.

# Create the Transform

<!-- python@7 -->

The platform will create your transform method signature for you.

# Alias the input

<!-- python@9 -->

Just for ease of typing, let's alias the input dataframe. There can be more than one, but for this case, I'm assuming you only have a single input selected.

# Do the aggregation

<!-- python@13-14 -->

The input for this sample uses the "grouping_column_name" to group the data and sums up the data in the "numeric_column" column. We like the name "my_grouped_sum" so that's the alias we created.

If your data looks different, change the values to do what you need them to do.

# Return new schema

<!-- python@11-12,14 -->

We're returning df0 with a new column called "my_grouped_sum" and the "grouping_column_name". You'll see these columns in the output.