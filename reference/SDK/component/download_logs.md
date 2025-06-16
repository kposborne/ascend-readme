---
title: download_logs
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

download log archive for component

Returns: object

#### Parameters

| Name             | Type    | Description                                                      | Required |
| ---------------- | ------- | ---------------------------------------------------------------- | -------- |
| range_start      | int64   | start time in nanoseconds.                                       | False    |
| range_end        | int64   | end time in nanoseconds.                                         | False    |
| label            | string  | log label.                                                       | False    |
| backward         | boolean | log search direction, set to true to get most recent logs first. | False    |
| jwt              | string  | jwt for validation.                                              | False    |
| limit            | integer | max number of lines in result.                                   | False    |
| next_page_cursor | int64   | cursor to get next page.                                         | False    |

[\[Back to top\]](#) [\[Back to API list\]](#ascend-client-method-summary) [\[Back to Models\]](#models-documentation)