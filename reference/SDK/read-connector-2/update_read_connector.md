---
title: update_read_connector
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

update read connector in dataflow

Returns: [ReadConnectorResponse](#ascendprotosapiapi_pb2readconnectorresponse)

#### Parameters

| Name              | Type                                                  | Description                                   | Required |
| ----------------- | ----------------------------------------------------- | --------------------------------------------- | -------- |
| data_service_id   | string                                                | Data service id.                              | True     |
| dataflow_id       | string                                                | Dataflow id.                                  | True     |
| read_connector_id | string                                                | The unique identifier of this read connector. | True     |
| body              | [ReadConnector](#ascendprotosapiapi_pb2readconnector) | Read connector to be created/updated.         | True     |