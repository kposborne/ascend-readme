---
title: Ingest Shapefile (AWS)
description: >-
  This recipe shows you how to read multiple files in a single read connector.
  In this case, we read a shapefile that is assembled from multiple files and
  contains geometry data. We want this geometry data loaded into a database so
  we can process spatial queries.
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
"""
Setup:
* Grab as set of files for a shape and load them into a bucket. There are usually
files with names ending in .shp, .dbf, .shx and others
* Add a set of credentials to Ascend that have access to the AWS bucket containing your files
* Create a new dataflow (or reuse one...doesn't matter)
* Create a python read connector and make sure you can use it in the flow
* Configure a new read connector using the credentials you created
** Select Bytes Connector Code
** Automatic content-based fingerprint
** json parser
"""
import io
import json
import re

import boto3 as boto3
import shapefile
from pygeoif import shape


def context(credentials: str):
  if credentials:
    key, secret = credentials.split(",")
    return {
      'client': boto3.client(
        's3',
        aws_access_key_id=key,
        aws_secret_access_key=secret
      )
    }


def list_objects(context: dict, metadata: dict):
  if 'client' in context:
    client = context['client']
    prefix = 'shapefiles/gadm41_USA_shp/'
    paginator = client.get_paginator('list_objects')
    page_iterator = paginator.paginate(
      Bucket=BUCKET,
      Prefix=prefix,
      PaginationConfig={'PageSize': 1000}
    )
    for page in page_iterator:
      for obj in page.get('Contents', []):
        if obj['Key'].endswith('.shp'):
          yield {'name': obj['Key'], 'fingerprint': obj['ETag'], 'is_prefix': False}


BUCKET = 'ascend-io-sample-data-read'


def read_bytes(context: dict, metadata: dict):
  if 'client' in context:
    client = context['client']
    shp_file = metadata['name']
    dbf_file = re.sub('\.shp$', '.dbf', shp_file)
    shx_file = re.sub('\.shp$', '.shx', shp_file)

    shp_data = io.BytesIO()
    dbf_data = io.BytesIO()
    shx_data = io.BytesIO()

    client.download_fileobj(BUCKET, shp_file, shp_data)
    client.download_fileobj(BUCKET, dbf_file, dbf_data)
    client.download_fileobj(BUCKET, shx_file, shx_data)
    sf = shapefile.Reader(shp=shp_data, dbf=dbf_data, shx=shx_data)

    for s in sf.shapeRecords():
      yield json.dumps({'file_name': shp_file,
                        'wkt': shape(s.shape).wkt,
                        'metadata': s.record.as_dict(date_strings=True)})

```

# Setup and Configuration

<!-- python@1-12 -->

You'll need to do some setup for this. Here are the instructions

# Create AWS boto3 client

<!-- python@21-32 -->

The AWS boto3 client is used to read data from a configured bucket. The credentials are loaded from the ingestion configuration.

# Credentials Format

<!-- python@24 -->

In this case, we created credentials as comma separated values so they are split apart here. We could have passed other formats too, like json or pipe delimited.

# Return a context object

<!-- python@25-31 -->

The return from this method becomes a dictionary object we see in later methods as 'context'. The 'client' key is where we decided to put the boto3 instance.

# List the objects

<!-- python@34-47 -->

This method is a generator so every 'yield' statement will return a record. Each 'yield' will invoke a 'read_bytes'

# Check for the client

<!-- python@35 -->

Sometimes, we check to make sure the client is available to account for some testing scenarios.

# Iterate the bucket

<!-- python@46 -->

We look for each .shp file as a proxy for how many files should be loaded as actual shapefile objects. We ignore other file extensions.

# This is our bucket

<!-- python@50 -->

This is a constant but could also be loaded into the context.

# Read the Shapefiles

<!-- python@53-73 -->

Given a context with the file name to load, load that file, and the other two files to create a complete shape file input.

# Import shapefile library

<!-- python@18 -->

We leave the hard work to the shapefile library. Don't forget to add this to the pip dependencies.

# Create the shapefile

<!-- python@64-67 -->

Assemble the shapefile from the individual data streams.

# Return a schema with data

<!-- python@70-72 -->

Each 'yield' will result in a record inserted into your data plane. In this case, our schema will have 'file_name', 'wkt', and 'metadata' columns. The code can add whatever data makes sense to you.

# WKT

<!-- python@71 -->

wkt == "Well Known Text"