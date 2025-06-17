---
title: list_data_share_connectors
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

list data share connectors in a dataflow

Returns: [DataShareConnectorsResponse](#ascendprotosapiapi_pb2datashareconnectorsresponse)

#### Parameters

| Name            | Type    | Description                                                                                                                                                                                                                                                 | Required |
| --------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| data_service_id | string  | Data service id.                                                                                                                                                                                                                                            | True     |
| dataflow_id     | string  | Dataflow id.                                                                                                                                                                                                                                                | True     |
| deep            | boolean | If set to true, populate the detailed source/view/sink fields in Component response,<br />and not just top level Component fields.                                                                                                                            | False    |
| state           | string  | Comma-separated list of component states to filter on - valid values are<br />uptodate, running, outofdate, error.                                                                                                                                            | False    |
| kind            | string  | Comma-separated list of component types to filter on - valid values are<br />source, view, sink, pub, sub, group. Note - these are legacy names for<br />ReadConnector, Transform, WriteConnector, DataFeed, DataFeedConnector,<br />ComponentGroup respectively. | False    |
| summary         | boolean |                                                                                                                                                                                                                                                             | False    |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)