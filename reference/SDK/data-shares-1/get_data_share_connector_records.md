---
title: get_data_share_connector_records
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

get data share connector records

Returns: [ComponentRecordsResponse](#ascendprotosapiapi_pb2componentrecordsresponse)

#### Parameters

| Name            | Type    | Description                                      | Required |
| --------------- | ------- | ------------------------------------------------ | -------- |
| data_service_id | string  | Data service id.                                 | True     |
| dataflow_id     | string  | Dataflow id.                                     | True     |
| id              | string  | Component id.                                    | True     |
| stage           | string  |                                                  | False    |
| stage_index     | integer |                                                  | False    |
| offset          | uint64  | Record offset.                                   | False    |
| limit           | int64   | Upper limit of number of records to be returned. | True     |
| token           | string  |                                                  | False    |
| format          | string  |                                                  | False    |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)