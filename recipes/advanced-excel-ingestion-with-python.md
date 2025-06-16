---
title: Advanced Excel Ingestion with Python
description: >-
  Ingest a complex Excel file and load data from specific sheets and cells into
  records.
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
"""
Getting Started:
* Locate or load an excel file into a bucket.
* Create an empty data flow.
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

from openpyxl import load_workbook


def parser_function(reader, on_next):
  wb = load_workbook(filename=reader, read_only=True, data_only=True, keep_links=False)

  sheet = wb['ADVANCED']
  # callback with parsed record
  on_next({'total_salary': sheet['B6'].value, 'average_bonus': sheet['B7'].value})

```

```json Response Example
{"success":true}
```

# Setup

<!-- python@1-5 -->

You'll need to do some stuff to get started.

# Start building the flow

<!-- python@8-16 -->

Follow the comments to build the flow and get started.

# Add Python Import

<!-- python@18 -->

A python library exists to that can do the heavy lifting. Let's use that.

Don't forget to add 'openpyxml' to the pip import list.

# Load the workbook

<!-- python@21-22 -->

Read the workbook stream into a workbook object so we can use it.

# Select a Sheet

<!-- python@24 -->

Pick the sheet we want to work with so we can begin working with the data.

# Read data from specific cells

<!-- python@26 -->

Read some data out of cells we care about. In this case, we're returning a record with a 'total_salary' column filled with data from cell B6 and a 'average_bonus' from cell B7.

We skipped data conversions here but you can do them if you like.