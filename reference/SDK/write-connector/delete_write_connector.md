---
title: delete_write_connector
excerpt: Delete a Write Connector in a Dataflow.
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

| Method                   | HTTP Request                                                                         |
| :----------------------- | :----------------------------------------------------------------------------------- |
| `delete_write_connector` | **DELETE** /api/v1/organizations/`{data_service_id}`/projects/`{dataflow_id}`/sinks/`{id}` |

## Parameters

| Name              | Type   | Description      | Required |
| ----------------- | ------ | ---------------- | -------- |
| `data_service_id` | string | Data service id. | True     |
| `dataflow_id`     | string | Dataflow id.     | True     |
| `id`              | string | Component id.    | True     |

## Response

| ascend.protos.api.api_pb2.DeleteResponse |
| ---------------------------------------- |

| Name            | Type    | Description                                  | Required |
| --------------- | ------- | -------------------------------------------- | -------- |
| `request_uri`   | string  |                                              | False    |
| `response_code` | integer | http response code.                          | False    |
| `success`       | boolean | success defined by a 2xx http response code. | False    |
| `data`          | string  | deleted resource.                            | False    |