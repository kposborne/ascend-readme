---
title: update_component_group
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

update component group in dataflow

Returns: [ComponentGroupResponse](#ascendprotosapiapi_pb2componentgroupresponse)

#### Parameters

| Name               | Type                                                    | Description                                    | Required |
| ------------------ | ------------------------------------------------------- | ---------------------------------------------- | -------- |
| data_service_id    | string                                                  | Data service id.                               | True     |
| dataflow_id        | string                                                  | Dataflow id.                                   | True     |
| component_group_id | string                                                  | The unique identifier of this component group. | True     |
| body               | [ComponentGroup](#ascendprotosapiapi_pb2componentgroup) | Component group details.                       | True     |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)