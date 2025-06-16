---
title: get_logs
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

get logs for component

Returns: [ComponentLogsResponse](#ascendprotosapiapi_pb2componentlogsresponse)

#### Parameters

| Name               | Type    | Description                                                      | Required |
| ------------------ | ------- | ---------------------------------------------------------------- | -------- |
| range\_start       | int64   | start time in nanoseconds.                                       | False    |
| range\_end         | int64   | end time in nanoseconds.                                         | False    |
| label              | string  | log label.                                                       | False    |
| backward           | boolean | log search direction, set to true to get most recent logs first. | False    |
| jwt                | string  | jwt for validation.                                              | False    |
| limit              | integer | max number of lines in result.                                   | False    |
| next\_page\_cursor | int64   | cursor to get next page.                                         | False    |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]][\\\[Back to Models\\\]]\(#models-documentation
