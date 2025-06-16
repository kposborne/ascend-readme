---
title: get
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
The `get` command retrieves and downloads the resource definitions in (.yaml, .sql, and .py file formats) from Ascend.
[block:parameters]
{
  "data": {
    "h-0": "Parameter",
    "h-1": "Description",
    "2-0": "`-h`\n`--help`\n*optional*",
    "2-1": "Prints instructions and directions that will help you use this command.",
    "3-0": "`-r`\n`--recursive`\n*optional*",
    "3-1": "Recursively downloads the children resources. e.g. Can recursively download every single Component and Dataflow within a particular Data Service.",
    "4-0": "`-d`\n`--directory`\n*optional*",
    "4-1": "Creates a directory structure for resources, and also separates resources from codes so both .py (or .sql) will be generated in addition to the .yaml files. When this option is set, the output parameter (see below) has to be set as well.\nWhen this option is not set, all resources will be integrated together which means both Python and SQL code will be present in the YAML file as well.",
    "5-0": "`-o OUTPUT`\n`--output OUTPUT`\n*optional*",
    "5-1": "Specifies the output folder. When this option is not provided, the output will go to stdout.",
    "0-0": "`RESOURCE_PATH`\n*required*",
    "0-1": "Specifies which resource(s) to list.\n\nExample Paths\n- `Getting_Started_with_Ascend` refers to the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial` refers to the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Yield_Curve__Data_Feed_` refers to the Data Feed named \"Yield Curve [Data Feed]\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial.Green_Cab` refers to the Component named \"Green_Cab Read Connector\" in the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n*Note: If you are ever unsure about a resource's id, you can find the id in the URL for your resource.*",
    "1-0": "`-H HOST`\n`--host HOST`\n*required*",
    "1-1": "Specifies the Ascend environment URL.\ne.g.  `-H trial.ascend.io`."
  },
  "cols": 2,
  "rows": 6
}
[/block]
### Usage Examples

`ascend get -H HOST -o OUTPUT -d -r RESOURCE_PATH` - For Ascend environment `HOST`, recursively retrieves the resource definitions under `RESOURCE_PATH`. Writes aforementioned resource definitions to the `OUTPUT` directory.

`ascend get -h` - Read more documentation around the `get` command.
[block:code]
{
  "codes": [
    {
      "code": "demousers-MBP:cli_demo Kuang$ ascend get -d -H trial.ascend.io Getting_Started_with_Ascend -o Getting_Started_with_Ascend -r\ncredentials:\n- function: {}\n  id:\n    value: AlphaVantage API Key\n- function: {}\n  id:\n    value: FRED API key\n- gcp:\n    jsonKey: ''\n  id:\n    value: GCS Write\n- gcp:\n    jsonKey: ''\n  id:\n    value: training gcs\n- aws:\n    id: ...\n  id:\n    value: training s3",
      "language": "shell"
    }
  ],
  "sidebar": true
}
[/block]