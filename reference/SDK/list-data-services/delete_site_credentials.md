---
title: delete_site_credentials
excerpt: Delete site credentials by credential id.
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

| Method                    | HTTP Request                                                 |
| :------------------------ | :----------------------------------------------------------- |
| `delete_site_credentials` | **DELETE** /api/v1/credentials/vault/`{credential_id}`       |

## Parameters

| Name          | Type   | Description | Required |
| ------------- | ------ | ----------- | -------- |
| credential_id | string |             | True     |

## Return

| ascend.protos.api.api_pb2.DeleteCredentialsResponse |
| --------------------------------------------------- |

| Name          | Type                                        | Description                                  | Required |
| ------------- | ------------------------------------------- | -------------------------------------------- | -------- |
| request_uri   | string                                      |                                              | False    |
| response_code | integer                                     | http response code.                          | False    |
| success       | boolean                                     | success defined by a 2xx http response code. | False    |
| data          | DeleteCredentialsResponse.CredentialsStatus |                                              | False    |

| ascend.protos.api.api_pb2.DeleteCredentialsResponse.CredentialsStatus |
| --------------------------------------------------------------------- |

| Name          | Type   | Description | Required |
| ------------- | ------ | ----------- | -------- |
| credential_id | string |             | False    |
| status        | string |             | False    |