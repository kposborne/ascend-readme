---
title: update_data_share_connector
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

update data share connector in dataflow

Returns: [DataShareConnectorResponse](#ascendprotosapiapi_pb2datashareconnectorresponse)

#### Parameters

| Name                       | Type                                                            | Description                                         | Required |
| -------------------------- | --------------------------------------------------------------- | --------------------------------------------------- | -------- |
| data\_service\_id          | string                                                          | Data service id.                                    | True     |
| dataflow\_id               | string                                                          | Dataflow id.                                        | True     |
| data\_share\_connector\_id | string                                                          | The unique identifier of this data share connector. | True     |
| body                       | [DataShareConnector](#ascendprotosapiapi_pb2datashareconnector) | Data share connector details.                       | True     |
