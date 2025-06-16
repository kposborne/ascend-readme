---
title: get_data_share_connector_partitions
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

get data share connector partitions

Returns: [ComponentPartitionsResponse](#ascendprotosapiapi_pb2componentpartitionsresponse)

#### Parameters

| Name            | Type    | Description                                         | Required |
| --------------- | ------- | --------------------------------------------------- | -------- |
| data_service_id | string  | Data service id.                                    | True     |
| dataflow_id     | string  | Dataflow id.                                        | True     |
| id              | string  | Component id.                                       | True     |
| stage           | string  |                                                     | False    |
| stage_index     | integer |                                                     | False    |
| offset          | integer | Offset in partition metadata list.                  | False    |
| limit           | integer | Upper limit of partition metadata results returned. | True     |
| start_ts        | int64   |                                                     | False    |
| end_ts          | int64   |                                                     | False    |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)