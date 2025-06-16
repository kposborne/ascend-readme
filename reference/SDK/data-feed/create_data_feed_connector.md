---
title: create_data_feed_connector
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
create a data feed connector in dataflow

Returns: [DataFeedConnectorResponse](#ascendprotosapiapi_pb2datafeedconnectorresponse)

#### Parameters

| Name              | Type                                                          | Description                  | Required |
| ----------------- | ------------------------------------------------------------- | ---------------------------- | -------- |
| data\_service\_id | string                                                        | Data service id.             | True     |
| dataflow\_id      | string                                                        | Dataflow id.                 | True     |
| body              | [DataFeedConnector](#ascendprotosapiapi_pb2datafeedconnector) | Data feed connector details. | True     |
