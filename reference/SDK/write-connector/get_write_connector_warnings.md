---
title: get_write_connector_warnings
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

get write connector warnings

Returns: [ComponentWarningsResponse](#ascendprotosapiapi_pb2componentwarningsresponse)

#### Parameters

| Name              | Type   | Description                                   | Required |
| ----------------- | ------ | --------------------------------------------- | -------- |
| data\_service\_id | string | Data service id.                              | True     |
| dataflow\_id      | string | Dataflow id.                                  | True     |
| id                | string | Component id.                                 | True     |
| offset            | uint64 | Offset in errors list.                        | False    |
| limit             | uint64 | Upper limit of the number of errors returned. | True     |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)
