---
title: update_spark_cluster_pool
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
### 

update a spark cluster pool

Returns: [SparkClusterPoolResponse](#ascendprotosapiapi_pb2sparkclusterpoolresponse)

#### Parameters

| Name | Type                                                                        | Description                                   | Required |
| ---- | --------------------------------------------------------------------------- | --------------------------------------------- | -------- |
| uuid | string                                                                      | Ascend-assigned unique identifier for cluster | True     |
| body | [SparkClusterPool](#ascendprotosenvironmentenvironment_pb2sparkclusterpool) |                                               | True     |