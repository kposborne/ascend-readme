---
title: update_write_connector
excerpt: Update a Write Connector in a Dataflow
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

| method                   | HTTP Request                                                                                    |
| :----------------------- | :---------------------------------------------------------------------------------------------- |
| `update_write_connector` | PATCH /api/v1/organizations/`{data_service_id}`/projects/`{dataflow_id}`/sinks/`{write_connector_id}` |

## Parameters

| Name                 | Type   | Description                                    | Required |
| -------------------- | ------ | ---------------------------------------------- | -------- |
| `data_service_id`    | string | Data service id.                               | True     |
| `dataflow_id`        | string | Dataflow id.                                   | True     |
| `write_connector_id` | string | The unique identifier of this write connector. | True     |
| `body`               | string | Write connector details.                       | True     |

## Response

Returns: [WriteConnectorResponse](#ascendprotosapiapi_pb2writeconnectorresponse)

| Name            | Type    | Description                                  | Required |
| --------------- | ------- | -------------------------------------------- | -------- |
| `request_uri`   | string  |                                              | False    |
| `response_code` | integer | http response code.                          | False    |
| `success`       | boolean | success defined by a 2xx http response code. | False    |
| `data`          | string  | Write connector details.                     | False    |