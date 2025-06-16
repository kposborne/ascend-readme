---
title: create_spark_cluster_pool
excerpt: Create a Spark cluster pool.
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

| Method                     | HTTP Request                              |
| :------------------------- | :---------------------------------------- |
| `create_spark_cluste_pool` | **POST** /api/v1/envs/spark_cluster_pools |

## Parameters

| Name | Type                                                                        | Description | Required |
| ---- | --------------------------------------------------------------------------- | ----------- | -------- |
| body | [SparkClusterPool](#ascendprotosenvironmentenvironment_pb2sparkclusterpool) |             | True     |

## Return

| ascend.protos.api.api_pb2.SparkClusterPoolResponse |
| -------------------------------------------------- |

| Name          | Type                                                                        | Description                                  | Required |
| ------------- | --------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                                                      |                                              | False    |
| response_code | integer                                                                     | http response code.                          | False    |
| success       | boolean                                                                     | success defined by a 2xx http response code. | False    |
| data          | [SparkClusterPool](#ascendprotosenvironmentenvironment_pb2sparkclusterpool) |                                              | False    |