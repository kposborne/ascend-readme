---
title: update_data_share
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

update data share in dataflow

Returns: [DataShareResponse](#ascendprotosapiapi_pb2datashareresponse)

#### Parameters

| Name              | Type                                          | Description                               | Required |
| ----------------- | --------------------------------------------- | ----------------------------------------- | -------- |
| data\_service\_id | string                                        | Data service id.                          | True     |
| dataflow\_id      | string                                        | Dataflow id.                              | True     |
| data\_share\_id   | string                                        | The unique identifier of this data share. | True     |
| body              | [DataShare](#ascendprotosapiapi_pb2datashare) | Data share details.                       | True     |
