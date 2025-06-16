---
title: delete_spark_cluster_pool
excerpt: ''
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

| Method                      | HTTP Request                                       |
| :-------------------------- | :------------------------------------------------- |
| `delete_spark_cluster_pool` | **DELETE** /api/v1/envs/spark_cluster_pools/`{uuid}` |

## Parameters

| Name | Type   | Description        | Required |
| ---- | ------ | ------------------ | -------- |
| uuid | string | cluster pool uuid. | True     |

## Response

| ascend.protos.api.api_pb2.SparkClusterPoolResponse |
| -------------------------------------------------- |

| Name          | Type                                                                        | Description                                  | Required |
| ------------- | --------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                                                      |                                              | False    |
| response_code | integer                                                                     | http response code.                          | False    |
| success       | boolean                                                                     | success defined by a 2xx http response code. | False    |
| data          | [SparkClusterPool](#ascendprotosenvironmentenvironment_pb2sparkclusterpool) |                                              | False    |