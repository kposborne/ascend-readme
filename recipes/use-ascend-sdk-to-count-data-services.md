---
title: Use Ascend SDK to count Data Services
description: >-
  Using the Ascend Python SDK, make a call back to the platform to count the
  number of data services. This is a simple example to get you started!
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
"""
Setup:
* You'll need a login configured for an Ascend platform so you can build credentials.
* Add your credentials to the system. The format can be whatever you pick but we used
a json format here. Delimited works just as well.
"""

from pyspark.sql import DataFrame, SparkSession
from typing import List
import pyspark.sql.types as T
import pyspark.sql.functions as F

import glog as log
import json
import sys
import subprocess
subprocess.check_call([sys.executable, "-m", "pip", "install", "--target", "/tmp/pypkg", "ascend-io-sdk"])
sys.path.append("/tmp/pypkg")

from ascend.sdk.client import Client

output_schema = T.StructType([T.StructField("message", T.StringType())])

def infer_schema(spark: SparkSession, inputs: List[DataFrame], credentials=None) -> T.StructType:
    return output_schema

def transform(spark_session: SparkSession, inputs: List[DataFrame], credentials=None) -> DataFrame:
    # credentials passed in format of {"accessKey": "", "secretKey": ""}
    creds = json.loads(credentials)
    client = Client('databricks-demo.ascend.io', access_key=creds['accessKey'], secret_key=creds['secretKey'])

    services = client.list_data_services().data
    log.info(f'{services}')
    return spark_session.createDataFrame([{
            "message": f'{len(services)}'
        }], output_schema)

```

```json Response Example
{"success":true}
```

# Setup

<!-- python@1-5 -->

Let's setup some information to list services.

# Import the SDK

<!-- python@8-18 -->

This is how external modules are imported into the spark environment. We used this do install the ascend-io-sdk but you can use this pattern to install just about anything.

# Schema Inference

<!-- python@24-25 -->

Ascend will automatically discover your schema but, in this case, we chose to make the schema very specific. Using the infer_schema method tells the platform not to infer the schema by using the transform method.

# Configure the SDK

<!-- python@29-30 -->

The SDK Client needs credentials. We're loading the credentials out of the json we configured for the secrets and then instantiating the client. Json is a convenient format but you can use whatever you like.

# Use the SDK

<!-- python@32 -->

Per the documentation, we are listing all of the data services in the host we specified for the client. The 'data' attribute contains the list of services.

# Return the dataframe

<!-- python@34-36 -->

Finally, we want to return the number of data services as the data element in our schema. It's a single column.