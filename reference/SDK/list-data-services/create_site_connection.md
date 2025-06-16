---
title: create_site_connection
excerpt: Create a connection at the site level.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## Method

| Method                   |
| :----------------------- |
| `create_site_connection` |

## Parameters

| Name | Type                                          | Description | Required |
| ---- | --------------------------------------------- | ----------- | -------- |
| body | [Connection](#ascendprotosioio_pb2connection) |             | True     |

## Return

| ascend.protos.api.api_pb2.CreateConnectionResponse |
| -------------------------------------------------- |

| Name          | Type                                          | Description | Required |
| ------------- | --------------------------------------------- | ----------- | -------- |
| request_uri   | string                                        |             | False    |
| response_code | integer                                       |             | False    |
| success       | boolean                                       |             | False    |
| data          | [Connection](#ascendprotosioio_pb2connection) |             | False    |