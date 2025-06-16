---
title: BigQuery Data Plane
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<!-- 
dataplane config

right now we have to use multi-region - “US” based data sets only or it doesn’t work.  I created a single-region dataset and it kept throwing:
NotFound: 404 POST 
https://bigquery.googleapis.com/bigquery/v2/projects/ascend-io-dev-jon/jobs?prettyPrint=false: Not found: 
Dataset ascend-io-dev-jon:inception_dp was not found in location US

permissions needed
- BigQuery Data Owner
- BigQuery Job User
- BigQuery Read Session User
//-->