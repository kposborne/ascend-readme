---
title: reset_write_connector_errors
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

reset write connector errors

Returns: [ComponentErrorsResetResponse](#ascendprotosapiapi_pb2componenterrorsresetresponse)

#### Parameters

| Name              | Type                                                                                             | Description      | Required |
| ----------------- | ------------------------------------------------------------------------------------------------ | ---------------- | -------- |
| data\_service\_id | string                                                                                           | Data service id. | True     |
| dataflow\_id      | string                                                                                           | Dataflow id.     | True     |
| id                | string                                                                                           | Component id.    | True     |
| body              | [ComponentErrorsResetRequest.Options](#ascendprotosapiapi_pb2componenterrorsresetrequestoptions) | Reset options.   | True     |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)
