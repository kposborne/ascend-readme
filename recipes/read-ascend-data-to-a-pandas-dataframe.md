---
title: Read Ascend Data to a Pandas DataFrame
description: >-
  Use Ascend's File-Based Access to directly read data from Ascend to a Pandas
  DataFrame
hidden: false
recipe:
  color: '#9948ab'
  icon: ''
---
```python Python
import pyarrow.parquet as pq
import s3fs

s3 = s3fs.S3FileSystem(
  key="<Ascend Access Key>", 
  secret="<Ascend Secret Key>", 
  client_kwargs={
    'endpoint_url': 'https://s3.ascend.io'
  },
  config_kwargs={
    's3': {'addressing_style': 'virtual'}
  },
)

pandas_dataframe = pq.ParquetDataset(
  'trial/ACME/NYC_Taxi/Weather', 
  filesystem=s3
).read_pandas().to_pandas()

```

# Import required libraries

<!-- python@1,2 -->

You will need to have installed pyarrow, s3fs, and pandas

# Instantiate s3fs with Ascend Configuration

<!-- python@4-13 -->

You may use either your Developer Key or a Service Account's Access Keys for access here

# Read in Data from Parquet Files

<!-- python@15-18 -->

The URI is of format s3://\<ascend-subdomain\>/\<data-service-id\>/\<dataflow-id\>/\<component-id\>