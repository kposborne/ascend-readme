---
title: apply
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
The `apply` command can syncs local resource definitions with the remote Ascend platform.
[block:parameters]
{
  "data": {
    "h-0": "Flags",
    "3-0": "`-h`\n`--help`\n*optional*",
    "3-1": "Prints instructions and directions that will help you use this command.",
    "h-1": "Description",
    "h-2": "Example",
    "5-0": "`-d`\n`--delete`\n*optional*",
    "5-1": "During `apply`, deletes components in Ascend that do not exist in the resource definition(s).\nBy default, `apply` does not delete any resources that do not exist in the resource definition(s) supplied when this option is not specified.",
    "6-0": "`--config CONFIG`\n*optional*",
    "6-1": "Specifies the yaml file to render resource definitions with Jinja. \nBy default it will be namespaced under `config`.",
    "7-0": "`--credentials CREDENTIALS`\n*optional*",
    "7-1": "Specifies the credentials file to use in order to successfully apply any resources that require credentials.",
    "8-0": "`--dry-run`\n*optional*",
    "8-1": "Will print the dry run results as output, instead of applying any actual resources in Ascend.",
    "4-1": "Recursively syncs the children resources. \ne.g. Both Dataflows and Components are children resources to a Data Service.",
    "4-0": "`-r`\n`--recursive`\n*optional*",
    "2-0": "`-i INPUT`\n`--input INPUT`\n*required*",
    "2-1": "Specifies the input file or directory path that contains Ascend resource definition(s).",
    "1-0": "`-H HOST`\n`--host HOST`\n*required*",
    "1-1": "Specifies the Ascend environment URL.\ne.g.  `trial.ascend.io`.",
    "0-0": "`RESOURCE_PATH`\n*required*",
    "0-1": "Specifies which resource(s) to apply.\n\nExample Paths\n- `Getting_Started_with_Ascend` refers to the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial` refers to the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Yield_Curve__Data_Feed_` refers to the Data Feed named \"Yield Curve [Data Feed]\" in the Data Service named \"Getting Started with Ascend\"\n- `Getting_Started_with_Ascend.Tutorial.Green_Cab` refers to the Component named \"Green_Cab Read Connector\" in the Dataflow named \"Tutorial\" in the Data Service named \"Getting Started with Ascend\"\n*Note: If you are ever unsure about a resource's id, you can find the id in the URL for your resource.*"
  },
  "cols": 2,
  "rows": 9
}
[/block]
### Usage Examples

`ascend apply -H <HOST> -i <INPUT> --recursive <RESOURCE_PATH>` - For Ascend environment `HOST`, recursively applies all resource definitions under `INPUT` to all matching resources under `RESOURCE_PATH`

`ascend apply -h` - Read more documentation around the `apply` command
[block:code]
{
  "codes": [
    {
      "code": "demousers-MBP:cli_demo Kuang$ ascend apply -H trial.ascend.io My_Data_Service.My_Test_Dataflow -i My_Test_Dataflow.yaml --recursive --config config.yaml --dry-run\nINFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', None)\nINFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', 'GreenCab')\nINFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', '_Clean__Green_Cab')\nINFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', 'YellowCab')\nINFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', '_Clean__Yellow_Cab')",
      "language": "shell"
    }
  ],
  "sidebar": true
}
[/block]