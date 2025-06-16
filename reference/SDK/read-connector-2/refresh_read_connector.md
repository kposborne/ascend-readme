---
title: refresh_read_connector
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
### refresh read connector

Returns: [ReadConnectorRefreshResponse](#ascendprotosapiapi_pb2readconnectorrefreshresponse)

#### Parameters

| Name            | Type                                                                                             | Description                                   | Required |
| --------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------- | -------- |
| data_service_id | string                                                                                           | Data service id.                              | True     |
| dataflow_id     | string                                                                                           | Dataflow id.                                  | True     |
| id              | string                                                                                           | Component id.                                 | True     |
| body            | [RefreshReadConnectorRequest.Options](#ascendprotosapiapi_pb2refreshreadconnectorrequestoptions) |                                               | True     |
| resetErrors     | boolean                                                                                          | Set to true to reset all errors when refresh. | False    |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)