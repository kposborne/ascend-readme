---
title: delete_container_image
excerpt: Delete a container image definition by label.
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

| Method                   | HTTP Request                                      |
| :----------------------- | :------------------------------------------------ |
| `delete_container_image` | **DELETE** /api/v1/envs/container_images/`{label}` |

### Parameters

| Name  | Type   | Description      | Required |
| ----- | ------ | ---------------- | -------- |
| label | string | container label. | True     |

## Return

| ascend.protos.api.api_pb2.ContainerImageDeleteResponse |
| ------------------------------------------------------ |

| Name          | Type                                                                                                                         | Description                                  | Required |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                                                                                                       |                                              | False    |
| response_code | integer                                                                                                                      | http response code.                          | False    |
| success       | boolean                                                                                                                      | success defined by a 2xx http response code. | False    |
| data          | [ContainerImageDeleteResponse.ContainerImageStatus](#ascendprotosapiapi_pb2containerimagedeleteresponsecontainerimagestatus) | ContainerImage deletion status.              | False    |