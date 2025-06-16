---
title: update_data_service_credentials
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

update data service credentials

Returns: [CredentialsResponse](#ascendprotosapiapi_pb2credentialsresponse)

#### Parameters

| Name              | Type                                              | Description            | Required |
| ----------------- | ------------------------------------------------- | ---------------------- | -------- |
| data\_service\_id | string                                            | Data service id.       | True     |
| credential\_id    | string                                            | Credential id.         | True     |
| body              | [Credentials](#ascendprotosapiapi_pb2credentials) | Component credentials. | True     |
