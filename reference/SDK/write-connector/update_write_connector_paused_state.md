---
title: update_write_connector_paused_state
excerpt: Pause or unpause a Write Connector in a Dataflow.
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

| method                                | HTTP Request                                                                                       |
| :------------------------------------ | :------------------------------------------------------------------------------------------------- |
| `update_write_connector_paused_state` | POST /api/v1/organizations/`{data_service_id}`/projects/`{dataflow_id}`/sinks/`{id}`/paused-state |

## Parameters

| Name              | Type    | Description                                         | Required |
| ----------------- | ------- | --------------------------------------------------- | -------- |
| `data_service_id` | string  | Data service id.                                    | True     |
| `dataflow_id`     | string  | Dataflow id.                                        | True     |
| `id`              | string  | Component id.                                       | True     |
| `body`            |         |                                                     | True     |
| `paused`          | boolean | Set to true to pause, or false(default) to unpause. | False    |

## Response

| ascend.protos.api.api_pb2.PausedStateResponse |
| --------------------------------------------- |

| Name          | Type                                                                               | Description                                  | Required |
| ------------- | ---------------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                                                             |                                              | False    |
| response_code | integer                                                                            | http response code.                          | False    |
| success       | boolean                                                                            | success defined by a 2xx http response code. | False    |
| data          | [PausedStateResponse.Response](#ascendprotosapiapi_pb2pausedstateresponseresponse) |                                              | False    |