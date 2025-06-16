---
title: Python Whole File Ingestion
description: >-
  Build a simple whole file ingestion using python. The entire file will be read
  into a single database column.
hidden: false
recipe:
  color: '#37b6b8'
  icon: ''
---
```python Python
"""
Getting Started:
* Locate or load a file into an object store you'd like to work with (S3, GCS, etc.). The contents can be anything you like: text, voice, binary, or whatever.
* Create an empty data flow.
* Add or assign a connector that can read the file.

Create a New Connector (if needed):
* Pick 'Read Connector' and create a new connection to the object storage for your example.
"""

# Start the recipe:
"""
Use the Connector
* Pick 'Use' a the read connector from the list of connections.
* Navigate to the file you would like to read. Let's make this simpler so pick a single file instead of a directory or expression based filter.
* On the next page:
Select 'Python Parser Function' from the 'Parser' options
Select 'Byte Stream w/Callback Function' from 'Parser Code Interface'
Select 'Automatic content-based fingerprint'
"""

# Cut and paste this function into the user iterface
def parser_function(reader, on_next):
  # callback with parsed record
  on_next({'my-column-of-data': reader.read()})

  
```

```json Response Example
{"success":true}
```

# Setup

<!-- python@2-8 -->

You'll need a file to load (any kind), a connection to read the file, and a data flow.

# Configure the Connector

<!-- python@17-19 -->

You'll need an instance of a connector to read the file. Using the UI, create the connector with these options.

# Read the file with Python

<!-- python@22-23 -->

Use this function that reads the byte stream and fires the on_next callback to the platform.

# Understand on_next

<!-- python@24-25 -->

The on_next() function returns data back to the platform. Each call to on_next() returns a list of columns and a single record. If your file contains multiple records, on_next() should be called once for each record.