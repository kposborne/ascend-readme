---
title: update_data_feed_connector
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

update data feed connector in dataflow

Returns: [DataFeedConnectorResponse](#ascendprotosapiapi_pb2datafeedconnectorresponse)

#### Parameters

| Name                   | Type                                                          | Description                                        | Required |
| ---------------------- | ------------------------------------------------------------- | -------------------------------------------------- | -------- |
| data_service_id        | string                                                        | Data service id.                                   | True     |
| dataflow_id            | string                                                        | Dataflow id.                                       | True     |
| data_feed_connector_id | string                                                        | The unique identifier of this data feed connector. | True     |
| body                   | [DataFeedConnector](#ascendprotosapiapi_pb2datafeedconnector) | Data feed connector details.                       | True     |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)