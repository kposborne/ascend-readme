---
title: get_write_connector
excerpt: Get Write Connectors in a Dataflow.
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

| Method                | HTTP Request                                                                      |
| :-------------------- | :-------------------------------------------------------------------------------- |
| `get_write_connector` | **GET** /api/v1/organizations/`{data_service_id}`/projects/`{dataflow_id}`/sinks/`{id}` |

## Parameters

| Name              | Type   | Description      | Required |
| ----------------- | ------ | ---------------- | -------- |
| `data_service_id` | string | Data service id. | True     |
| `dataflow_id`     | string | Dataflow id.     | True     |
| `id`              | string | Component id.    | True     |

## Response

| Returns                                            |
| -------------------------------------------------- |
| `ascend.protos.api.api_pb2.WriteConnectorResponse` |

| Name            | Type           | Description                                  | Required |
| --------------- | -------------- | -------------------------------------------- | -------- |
| `request_uri`   | string         |                                              | False    |
| `response_code` | integer        | http response code.                          | False    |
| `success`       | boolean        | success defined by a 2xx http response code. | False    |
| `data`          | WriteConnector | Write connector details.                     | False    |