---
title: create_component_group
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
create component group in dataflow

Returns: [ComponentGroupResponse](#ascendprotosapiapi_pb2componentgroupresponse)

#### Parameters

| Name            | Type                                                    | Description              | Required |
| --------------- | ------------------------------------------------------- | ------------------------ | -------- |
| data_service_id | string                                                  | Data service id.         | True     |
| dataflow_id     | string                                                  | Dataflow id.             | True     |
| body            | [ComponentGroup](#ascendprotosapiapi_pb2componentgroup) | Component group details. | True     |