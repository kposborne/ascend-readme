---
title: Spark Cluster Pool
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
## ascend.protos.api.api_pb2.SparkClusterPoolResponse

Spark cluster pool creation response.

| Name          | Type                                                                        | Description                                  | Required |
| ------------- | --------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                                                      |                                              | False    |
| response_code | integer                                                                     | http response code.                          | False    |
| success       | boolean                                                                     | success defined by a 2xx http response code. | False    |
| data          | [SparkClusterPool](#ascendprotosenvironmentenvironment_pb2sparkclusterpool) |                                              | False    |

## ascend.protos.api.api_pb2.SparkClusterPoolsResponse

Spark cluster pools response.

| Name          | Type                                                                               | Description                                  | Required |
| ------------- | ---------------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                                                             |                                              | False    |
| response_code | integer                                                                            | http response code.                          | False    |
| success       | boolean                                                                            | success defined by a 2xx http response code. | False    |
| data          | List&lt;[SparkClusterPool](#ascendprotosenvironmentenvironment_pb2sparkclusterpool)&gt; | list of Spark cluster pools.                 | False    |

## ascend.protos.api.api_pb2.SparkClusterPoolStatusResponse

Spark cluster pool status response.

| Name          | Type                                                                                                          | Description                                  | Required |
| ------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                                                                                        |                                              | False    |
| response_code | integer                                                                                                       | http response code.                          | False    |
| success       | boolean                                                                                                       | success defined by a 2xx http response code. | False    |
| data          | [SparkClusterPool.Status.Response](#ascendprotosspark_managerspark_manager_pb2sparkclusterpoolstatusresponse) | Spark cluster pool status.                   | False    |