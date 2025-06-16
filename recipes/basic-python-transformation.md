---
title: Basic Python Transformation
description: Create a basic python transformation that calculates a new column.
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
"""
Setup:
* Create a data service, dataflow, and ingest some data. The data doesn't really matter.
* Make note of your schema. You will need to reference one of the columns
"""

from pyspark.sql import DataFrame, SparkSession
from typing import List
import pyspark.sql.types as T
import pyspark.sql.functions as F

def transform(spark_session: SparkSession, inputs: List[DataFrame], credentials=None) -> DataFrame:

  df0 = inputs[0]

  return df0 \
    .filter(df0.TIP_AMOUNT>1) \
    .withColumn("TIP_PERCENTAGE", df0.TIP_AMOUNT*100 / df0.FARE_AMOUNT) \
    .groupBy("PASSENGER_COUNT") \
    .agg(F.avg("TIP_PERCENTAGE").alias("AVG_TIP_PERCENTAGE"))
```

```json Response Example
{"success":true}
```

# Setup

<!-- python@1-5 -->

Let's do some pre-work so we can code a bit.

# Function import name

<!-- python@7-10 -->

Just to note, the platform creates some default imports because they are used quite a bit. Functions are imported with an alias of 'F'. You can change this if you like.

# Create the Transform

<!-- python@12 -->

On the UI, create a new transformation and select Spark. The platform will create the code template for you with this method signature.

# Select Dataframe

<!-- python@14 -->

Transforms can receive data from more than one upstream component. In this case, the data we want is in the first 'inputs' entry so we use a variable for that to make it easier to reference later. The name doesn't really matter so we called it 'df0'.

# Return

<!-- python@16 -->

The return value is the changed dataframe that represents the output data to write.

# Add a New Column

<!-- python@16-20 -->

Let's add a new column. In this case, we have a dataframe that has a numeric column called 'TIP_AMOUNT'. We'd like to calculate 'TIP_PERCENTAGE' and add that to the output dataframe. This is how that works.