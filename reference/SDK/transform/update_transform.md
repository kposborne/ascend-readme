---
title: update_transform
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

update transform in dataflow

Returns: [TransformResponse](#ascendprotosapiapi_pb2transformresponse)

#### Parameters

| Name              | Type                                          | Description                              | Required |
| ----------------- | --------------------------------------------- | ---------------------------------------- | -------- |
| data\_service\_id | string                                        | Data service id.                         | True     |
| dataflow\_id      | string                                        | Dataflow id.                             | True     |
| transform\_id     | string                                        | The unique identifier of this transform. | True     |
| body              | [Transform](#ascendprotosapiapi_pb2transform) | Transform details.                       | True     |
