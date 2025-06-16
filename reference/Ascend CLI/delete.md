---
title: delete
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
The `delete` command can delete resources on Ascend.
[block:parameters]
{
  "data": {
    "h-0": "Parameter",
    "h-1": "Description",
    "2-1": "Prints instructions and directions that will help you use this command.",
    "2-0": "`-h`\n`--help`\n*optional*",
    "3-0": "`-r`\n`--recursive`\n*optional*",
    "3-1": "Recursively deletes the children resources. \ne.g. Can recursively delete every Dataflow within a particular Data Service.",
    "4-0": "`--dry-run`\n*optional*",
    "4-1": "Will print the dry run results as output, instead of deleting any actual resources in Ascend.",
    "0-0": "`RESOURCE_PATH`\n*required*",
    "0-1": "Specifies which resource(s) to apply.\n\nExample Paths\n- `Getting_Started_with_Ascend` refers to the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial` refers to the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Yield_Curve__Data_Feed_` refers to the Data Feed named \"Yield Curve [Data Feed]\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial.Green_Cab` refers to the Component named \"Green_Cab Read Connector\" in the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n*Note: If you are ever unsure about a resource's id, you can find the id in the URL for your resource.*",
    "1-0": "`-H HOST`\n`--host HOST`\n*required*",
    "1-1": "Specifies the Ascend environment URL.\ne.g.  `trial.ascend.io`."
  },
  "cols": 2,
  "rows": 5
}
[/block]
### Usage Examples

`ascend delete -H HOST RESOURCE_PATH` - Deletes the resource associated with `RESOURCE_PATH`

`ascend delete -H HOST -r RESOURCE_PATH` - Deletes the resource associated with `RESOURCE_PATH` and any children resources that are under `RESOURCE_PATH`

`ascend delete -h` - Read more documentation around the `delete` command
[block:code]
{
  "codes": [
    {
      "code": "demousers-MBP:cli_demo Kuang$ ascend delete -H trial.ascend.io My_Data_Service --recursive --dry-run\nINFO: DELETE ('My_Data_Service', None, None)",
      "language": "shell"
    }
  ],
  "sidebar": true
}
[/block]