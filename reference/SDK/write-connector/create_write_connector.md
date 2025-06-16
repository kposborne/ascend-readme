---
title: create_write_connector
excerpt: Create Write Connector in Dataflow.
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

| Method                   | HTTP Request                                                              |
| ------------------------ | :------------------------------------------------------------------------ |
| `create_write_connector` | POST /api/v1/organizations/`{data_service_id}`/projects/`{dataflow_id}`/sinks |

## Parameters

| Name              | Type           | Description              | Required |
| ----------------- | -------------- | ------------------------ | -------- |
| `data_service_id` | string         | Data service id.         | True     |
| `dataflow_id`     | string         | Dataflow id.             | True     |
| `body`            | WriteConnector | Write connector details. | True     |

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