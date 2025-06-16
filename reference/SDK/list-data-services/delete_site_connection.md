---
title: delete_site_connection
excerpt: Delete a site connection.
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

| Method                   | HTTP Request                                   |
| :----------------------- | :--------------------------------------------- |
| `delete_site_connection` | **DELETE** /api/v1/connections/`{connection_id}` |

## Parameters

| Name          | Type   | Description | Required |
| ------------- | ------ | ----------- | -------- |
| connection_id | string |             | True     |

## Response

| ascend.protos.api.api_pb2.DeleteResponse |
| ---------------------------------------- |

| Name          | Type                                    | Description                                  | Required |
| ------------- | --------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                  |                                              | False    |
| response_code | integer                                 | http response code.                          | False    |
| success       | boolean                                 | success defined by a 2xx http response code. | False    |
| data          | [Delete](#ascendprotosapiapi_pb2delete) | deleted resource.                            | False    |