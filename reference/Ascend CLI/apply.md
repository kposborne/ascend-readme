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

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Flags
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        `RESOURCE_PATH`
        *required*
      </td>

      <td style={{ textAlign: "left" }}>
        Specifies which resource(s) to apply.

        Example Paths

        * `Getting_Started_with_Ascend` refers to the Data Service named "Getting Started with Ascend"
        * `Getting_Started_with_Ascend.Tutorial` refers to the Dataflow named "Tutorial" in the Data Service named "Getting Started with Ascend"
        * `Getting_Started_with_Ascend.Yield_Curve__Data_Feed_` refers to the Data Feed named "Yield Curve [Data Feed]" in the Data Service named "Getting Started with Ascend"
        * `Getting_Started_with_Ascend.Tutorial.Green_Cab` refers to the Component named "Green\_Cab Read Connector" in the Dataflow named "Tutorial" in the Data Service named "Getting Started with Ascend"\
          *Note: If you are ever unsure about a resource's id, you can find the id in the URL for your resource.*
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-H HOST`\
        `--host HOST`\
        *required*
      </td>

      <td style={{ textAlign: "left" }}>
        Specifies the Ascend environment URL.\
        e.g.  `trial.ascend.io`.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-i INPUT`\
        `--input INPUT`\
        *required*
      </td>

      <td style={{ textAlign: "left" }}>
        Specifies the input file or directory path that contains Ascend resource definition(s).
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-h`\
        `--help`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Prints instructions and directions that will help you use this command.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-r`\
        `--recursive`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Recursively syncs the children resources.\
        e.g. Both Dataflows and Components are children resources to a Data Service.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-d`\
        `--delete`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        During `apply`, deletes components in Ascend that do not exist in the resource definition(s).\
        By default, `apply` does not delete any resources that do not exist in the resource definition(s) supplied when this option is not specified.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `--config CONFIG`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Specifies the yaml file to render resource definitions with Jinja.\
        By default it will be namespaced under `config`.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `--credentials CREDENTIALS`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Specifies the credentials file to use in order to successfully apply any resources that require credentials.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `--dry-run`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Will print the dry run results as output, instead of applying any actual resources in Ascend.
      </td>
    </tr>
  </tbody>
</Table>

### Usage Examples

`ascend apply -H <HOST> -i <INPUT> --recursive <RESOURCE_PATH>` - For Ascend environment `HOST`, recursively applies all resource definitions under `INPUT` to all matching resources under `RESOURCE_PATH`

`ascend apply -h` - Read more documentation around the `apply` command

```shell
demousers-MBP:cli_demo Kuang$ ascend apply -H trial.ascend.io My_Data_Service.My_Test_Dataflow -i My_Test_Dataflow.yaml --recursive --config config.yaml --dry-run
INFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', None)
INFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', 'GreenCab')
INFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', '_Clean__Green_Cab')
INFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', 'YellowCab')
INFO: APPLY: ('My_Data_Service', 'My_Test_Dataflow', '_Clean__Yellow_Cab')
```
