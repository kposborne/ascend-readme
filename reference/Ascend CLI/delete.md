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

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Parameter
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
        Recursively deletes the children resources.\
        e.g. Can recursively delete every Dataflow within a particular Data Service.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `--dry-run`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Will print the dry run results as output, instead of deleting any actual resources in Ascend.
      </td>
    </tr>
  </tbody>
</Table>

### Usage Examples

`ascend delete -H HOST RESOURCE_PATH` - Deletes the resource associated with `RESOURCE_PATH`

`ascend delete -H HOST -r RESOURCE_PATH` - Deletes the resource associated with `RESOURCE_PATH` and any children resources that are under `RESOURCE_PATH`

`ascend delete -h` - Read more documentation around the `delete` command

```shell
demousers-MBP:cli_demo Kuang$ ascend delete -H trial.ascend.io My_Data_Service --recursive --dry-run
INFO: DELETE ('My_Data_Service', None, None)
```
