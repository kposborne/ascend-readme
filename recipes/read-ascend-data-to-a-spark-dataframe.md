---
title: Read Ascend Data to a Spark DataFrame
description: >-
  Use Ascend's File-Based Access to directly read data from Ascend to a Spark
  DataFrame
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
import pyspark
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .master("local[*]") \
    .appName("test_sdl") \
    .config("spark.jars.packages", "org.apache.hadoop:hadoop-aws:3.2.0,com.amazonaws:aws-java-sdk-bundle:1.11.375") \
    .getOrCreate()

sc = spark.sparkContext

sc._jsc.hadoopConfiguration().set("fs.s3a.impl", "org.apache.hadoop.fs.s3a.S3AFileSystem")
sc._jsc.hadoopConfiguration().set("fs.s3a.endpoint", "https://s3.ascend.io")
sc._jsc.hadoopConfiguration().set("fs.s3a.path.style.access", "false")
sc._jsc.hadoopConfiguration().set("fs.s3a.access.key", access_id)
sc._jsc.hadoopConfiguration().set("fs.s3a.secret.key", secret_key)

df = spark.read.parquet('s3a://trial/Getting_Started_with_Ascend/_DF__Clusters_w__Solar')

```

# Import required libraries

<!-- python@1,2 -->

You will need pyspark, Hadoop, and the Hadoop AWS JAR. Most environments with Spark will already have these dependencies.

# Create a Spark Session

<!-- python@4-8 -->



# Note: Hadoop AWS Jars

<!-- python@7 -->

If your Spark environment was installed through PySpark, you will need this line to include the Hadoop AWS jars (regardless of which cloud your Ascend is deployed to.) Note, the version of hadoop-aws must match the version of hadoop-common that Spark brought in.

# Set endpoint for S3 to Ascend's S3

<!-- python@13-14 -->

Keep in mind that it will be an S3 protocol regardless of which cloud Ascend is deployed to, the interface will pull data from the underlying cloud object store.

Also note that the Ascend URL is a virtual-hosted–style URL and fs.s3a.path.style.access must be set to false.

# Set Ascend Access Key + Secret

<!-- python@14-15 -->

These credentials can either be your Developer Access Key or an Access Key tied to a Service Account

# Read the Parquet Files to a Spark DataFrame

<!-- python@17 -->

Each component's records are available and can be addressed through the URI, of format s3a://\<ascend-subdomain\>/\<data-service-id\>/\<dataflow-id\>/\<component-id\>