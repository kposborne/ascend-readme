---
title: SQLServer
fullscreen: false
hidden: true
metadata:
  title: ''
  description: ''
---
[block:api-header]
{
  "title": "Creating a SQLServer Read Connector"
}
[/block]
## Prerequisites
   * Access credentials
   * SQLServer schema and table name

## Create new SQLServer connection
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/992e13a-Screen_Shot_2021-03-19_at_12.15.27_PM.png",
        "Screen Shot 2021-03-19 at 12.15.27 PM.png",
        1112,
        445,
        "#e9dedf"
      ],
      "caption": "Figure 1",
      "sizing": "80"
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/74b6459-Screen_Shot_2021-03-19_at_12.03.23_PM.png",
        "Screen Shot 2021-03-19 at 12.03.23 PM.png",
        551,
        530,
        "#f0f4f8"
      ],
      "caption": "Figure 2",
      "sizing": "80"
    }
  ]
}
[/block]
In Figure 2 above:
* **Connection Name (required)**: The name to identify this connection with, such as 'SQLServer'.
* **Host (required)**: IP or the hostname of the SQLServer.
* **Port (required)**: Host server port number.
* **Database Name (required)**: Name of the database.
* **Choose Credentials (required)**: Choose from existing credentials or create new credential for connecting to SQLServer if 'Required Credentials' checkbox is selected.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/2417a62-Screen_Shot_2021-03-19_at_12.05.05_PM.png",
        "Screen Shot 2021-03-19 at 12.05.05 PM.png",
        502,
        331,
        "#fafafb"
      ],
      "caption": "Figure 3",
      "sizing": "80"
    }
  ]
}
[/block]
In Figure 3 above, create new credentials if the **Required Credentials** checkbox was selected and you do not want to use an existing credential. 

* **Credential Name (required)**: The name to identify this credential with, such as `sql-server-cred`.
* **User (required)**: SQLServer username to connect with.
* **Password (required)**: SQLServer password to connect with.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/9aaedfc-Screen_Shot_2021-03-19_at_12.08.37_PM.png",
        "Screen Shot 2021-03-19 at 12.08.37 PM.png",
        552,
        456,
        "#f9f8f9"
      ],
      "caption": "Figure 4",
      "sizing": "80"
    }
  ]
}
[/block]
In Figure 4 above, use *TEST CONNECTION* button to check whether credentials are correctly configured and If *SUCCESS*, click *CREATE AND USE CONNECTION* or *UPDATE CONNECTION* if you are updating an existing connection.

## Create New Read Connector
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/a116cd1-Screen_Shot_2021-03-19_at_12.10.34_PM.png",
        "Screen Shot 2021-03-19 at 12.10.34 PM.png",
        636,
        543,
        "#f7f7f7"
      ],
      "caption": "Figure 5",
      "sizing": "80"
    }
  ]
}
[/block]
The first thing on the top (Figure 5 above) is a highlighted box with the SQLServer connection, with an *EDIT* button which can use to modify the connection.

** CONNECTOR INFO **

  * **Name (required)**: The name to identify this connector with.
  * **Description (optional)**: Description of what data this connector will read.

### Connector Configuration
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c1347f6-Screen_Shot_2021-03-19_at_12.11.41_PM.png",
        "Screen Shot 2021-03-19 at 12.11.41 PM.png",
        1131,
        728,
        "#fefefe"
      ],
      "caption": "Figure 6",
      "sizing": "80"
    }
  ]
}
[/block]

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f1e2940-Screen_Shot_2021-03-19_at_12.12.13_PM.png",
        "Screen Shot 2021-03-19 at 12.12.13 PM.png",
        487,
        181,
        "#f7f9f9"
      ],
      "caption": "Figure 7",
      "sizing": "80"
    }
  ]
}
[/block]
* **Browse Connection (required)**: Click this button to explore resource and locate assets to ingest. This will give you access to the SQL Server schema in a modal dialog (Figure 8), where you can navigate to the desired table to be imported. Select the table you want to ingest and press confirm.
* **Table Name**: Table to ingest data from
* **Schema Name**: Schema to select table and ingest data from

### Generate Schema
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c21cf35-Screen_Shot_2021-03-19_at_12.12.54_PM.png",
        "Screen Shot 2021-03-19 at 12.12.54 PM.png",
        509,
        384,
        "#f7f8f8"
      ],
      "sizing": "80"
    }
  ]
}
[/block]
Once you click on the **GENERATE SCHEMA** button, the parser will create a schema and a data preview will be populated as in the image below.

* **Add schema column**: Add a custom column to the generated schema

### Component Pausing
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/782479a-Screen_Shot_2021-03-19_at_11.05.52_AM.png",
        "Screen Shot 2021-03-19 at 11.05.52 AM.png",
        363,
        156,
        "#f6f7f7"
      ],
      "sizing": "80"
    }
  ]
}
[/block]
Update the status of the read connector by marking it either Running to mark it active or Paused to pause the connector from running.

### Refresh Schedule

The refresh schedule specifies how often Ascend checks the data location to see if there's new data. Ascend will automatically kick off the corresponding big data jobs once new or updated data is discovered.
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/7e1e8d9-Ascend_refresh.png",
        "Ascend refresh.png",
        815,
        322,
        "#f8f9f9"
      ],
      "sizing": "80"
    }
  ]
}
[/block]
### Processing Priority (optional)

When resources are constrained, Processing Priority will be used to determine which components to schedule first. 
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5b753d4-Ascend_Processing_priority.png",
        "Ascend Processing priority.png",
        224,
        123,
        "#f4f6f6"
      ],
      "sizing": "80"
    }
  ]
}
[/block]
Higher priority numbers are scheduled before lower ones. Increasing the priority on a component also causes all its upstream components to be prioritized higher. Negative priorities can be used to postpone work until excess capacity becomes available.