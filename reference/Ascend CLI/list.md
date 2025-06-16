---
title: list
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
The `list` command can list all Data Services, Dataflows, and Components in Ascend. 
[block:parameters]
{
  "data": {
    "h-0": "Flags",
    "h-1": "Description",
    "h-2": "Example",
    "3-0": "`-r`\n`--recursive`\n*optional*",
    "3-1": "Recursively lists the children resources. \ne.g. Both Dataflows and Components are children resources to a Data Service.",
    "3-2": "ascend list -H trial.ascend.io Getting_Started_with_Ascend -r",
    "2-1": "Prints instructions and directions that will help you use this command.",
    "2-0": "`-h`\n`--help`\n*optional",
    "0-0": "`RESOURCE_PATH`\n*required*",
    "0-1": "Specifies which resource(s) to list.\n\nExample Paths\n- `Getting_Started_with_Ascend` refers to the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial` refers to the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Yield_Curve__Data_Feed_` refers to the Data Feed named \"Yield Curve [Data Feed]\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial.Green_Cab` refers to the Component named \"Green_Cab Read Connector\" in the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n*Note: If you are ever unsure about a resource's id, you can find the id in the URL for your resource.*",
    "1-0": "`-H HOST`\n`--host HOST`\n*required*",
    "1-1": "Specifies the Ascend environment URL.\ne.g.  `-H trial.ascend.io`."
  },
  "cols": 2,
  "rows": 4
}
[/block]
### Usage Examples

`ascend list -H <HOST> <RESOURCE_PATH>` - For Ascend environment `HOST`, list all resources that are immediately under `RESOURCE_PATH`

`ascend list -H <HOST> -r <RESOURCE_PATH>` - For Ascend environment `HOST`, recursively list all resources that are under `RESOURCE_PATH`

`ascend list -h` - Read more documentation around the `list` command
[block:code]
{
  "codes": [
    {
      "code": "demousers-MBP:cli_demo Kuang$ ascend list -H trial.ascend.io Getting_Started_with_Ascend.Advanced_Tutorial -r\nDataflow - Getting_Started_with_Ascend.Advanced_Tutorial\nReadConnector - Weather\nReadConnector - Yellow_Cabs\nReadConnector - Green_Cabs\nTransform - NYC_Cab_rides_on_rainy_days\nTransform - All_Cabs\nTransform - _clean_Green_Cabs\nTransform - _clean_Yellow_Cabs\nTransform - _clean_Weather",
      "language": "shell"
    }
  ],
  "sidebar": true
}
[/block]