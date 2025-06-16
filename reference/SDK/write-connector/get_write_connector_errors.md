---
title: get_write_connector_errors
excerpt: Get errors for a specific Write Connector of a Dataflow.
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

| Method                       | HTTP Request                                                                             |
| :--------------------------- | :--------------------------------------------------------------------------------------- |
| `get_write_connector_errors` | **GET** /api/v1/organizations/`{data_service_id}`/projects/`{dataflow_id}`/sinks/`{id}`/errors |

## Parameters

| Name            | Type   | Description      | Required |
| --------------- | ------ | ---------------- | -------- |
| data_service_id | string | Data service id. | True     |
| dataflow_id     | string | Dataflow id.     | True     |
| id              | string | Component id.    | True     |

## Response

| ascend.protos.api.api_pb2.ComponentErrorsResponse |
| ------------------------------------------------- |

| Name          | Type                                                                                       | Description                                  | Required |
| ------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------- | -------- |
| request_uri   | string                                                                                     |                                              | False    |
| response_code | integer                                                                                    | http response code.                          | False    |
| success       | boolean                                                                                    | success defined by a 2xx http response code. | False    |
| data          | [ComponentErrorsResponse.Response](#ascendprotosapiapi_pb2componenterrorsresponseresponse) | List of partition errors.                    | False    |