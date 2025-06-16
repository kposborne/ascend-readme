---
title: update_data_feed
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

update data feed in dataflow

Returns: [DataFeedResponse](#ascendprotosapiapi_pb2datafeedresponse)

#### Parameters

| Name              | Type                                        | Description                              | Required |
| ----------------- | ------------------------------------------- | ---------------------------------------- | -------- |
| data\_service\_id | string                                      | Data service id.                         | True     |
| dataflow\_id      | string                                      | Dataflow id.                             | True     |
| data\_feed\_id    | string                                      | The unique identifier of this data feed. | True     |
| body              | [DataFeed](#ascendprotosapiapi_pb2datafeed) | Data feed details.                       | True     |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)
