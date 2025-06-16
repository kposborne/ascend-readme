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
        Specifies which resource(s) to list.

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
        e.g.  `-H trial.ascend.io`.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-h`\
        `--help`

        * optional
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
        Recursively lists the children resources.\
        e.g. Both Dataflows and Components are children resources to a Data Service.
      </td>
    </tr>
  </tbody>
</Table>

### Usage Examples

`ascend list -H <HOST> <RESOURCE_PATH>` - For Ascend environment `HOST`, list all resources that are immediately under `RESOURCE_PATH`

`ascend list -H <HOST> -r <RESOURCE_PATH>` - For Ascend environment `HOST`, recursively list all resources that are under `RESOURCE_PATH`

`ascend list -h` - Read more documentation around the `list` command

```shell
demousers-MBP:cli_demo Kuang$ ascend list -H trial.ascend.io Getting_Started_with_Ascend.Advanced_Tutorial -r
Dataflow - Getting_Started_with_Ascend.Advanced_Tutorial
ReadConnector - Weather
ReadConnector - Yellow_Cabs
ReadConnector - Green_Cabs
Transform - NYC_Cab_rides_on_rainy_days
Transform - All_Cabs
Transform - _clean_Green_Cabs
Transform - _clean_Yellow_Cabs
Transform - _clean_Weather
```
