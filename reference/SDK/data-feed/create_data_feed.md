---
title: create_data_feed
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
create data feed in dataflow

Returns: [DataFeedResponse](#ascendprotosapiapi_pb2datafeedresponse)

#### Parameters

| Name              | Type                                        | Description        | Required |
| ----------------- | ------------------------------------------- | ------------------ | -------- |
| data\_service\_id | string                                      | Data service id.   | True     |
| dataflow\_id      | string                                      | Dataflow id.       | True     |
| body              | [DataFeed](#ascendprotosapiapi_pb2datafeed) | Data feed details. | True     |
