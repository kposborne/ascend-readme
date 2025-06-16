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

| Name            | Type                                          | Description                              | Required |
| --------------- | --------------------------------------------- | ---------------------------------------- | -------- |
| data_service_id | string                                        | Data service id.                         | True     |
| dataflow_id     | string                                        | Dataflow id.                             | True     |
| transform_id    | string                                        | The unique identifier of this transform. | True     |
| body            | [Transform](#ascendprotosapiapi_pb2transform) | Transform details.                       | True     |