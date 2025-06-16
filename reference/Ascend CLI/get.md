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
        Recursively downloads the children resources. e.g. Can recursively download every single Component and Dataflow within a particular Data Service.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-d`\
        `--directory`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Creates a directory structure for resources, and also separates resources from codes so both .py (or .sql) will be generated in addition to the .yaml files. When this option is set, the output parameter (see below) has to be set as well.\
        When this option is not set, all resources will be integrated together which means both Python and SQL code will be present in the YAML file as well.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `-o OUTPUT`\
        `--output OUTPUT`\
        *optional*
      </td>

      <td style={{ textAlign: "left" }}>
        Specifies the output folder. When this option is not provided, the output will go to stdout.
      </td>
    </tr>
  </tbody>
</Table>

### Usage Examples

`ascend get -H HOST -o OUTPUT -d -r RESOURCE_PATH` - For Ascend environment `HOST`, recursively retrieves the resource definitions under `RESOURCE_PATH`. Writes aforementioned resource definitions to the `OUTPUT` directory.

`ascend get -h` - Read more documentation around the `get` command.

```shell
demousers-MBP:cli_demo Kuang$ ascend get -d -H trial.ascend.io Getting_Started_with_Ascend -o Getting_Started_with_Ascend -r
credentials:
- function: {}
  id:
    value: AlphaVantage API Key
- function: {}
  id:
    value: FRED API key
- gcp:
    jsonKey: ''
  id:
    value: GCS Write
- gcp:
    jsonKey: ''
  id:
    value: training gcs
- aws:
    id: ...
  id:
    value: training s3
```
