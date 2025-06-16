---
title: SQLServer
fullscreen: false
hidden: true
metadata:
  title: ''
  description: ''
---
## Creating a SQLServer Read Connector

## Prerequisites

* Access credentials
* SQLServer schema and table name

## Create new SQLServer connection

<Image title="Screen Shot 2021-03-19 at 12.15.27 PM.png" alt={1112} width="80%" src="https://files.readme.io/992e13a-Screen_Shot_2021-03-19_at_12.15.27_PM.png">
  Figure 1
</Image>

<Image title="Screen Shot 2021-03-19 at 12.03.23 PM.png" alt={551} width="80%" src="https://files.readme.io/74b6459-Screen_Shot_2021-03-19_at_12.03.23_PM.png">
  Figure 2
</Image>

In Figure 2 above:

* **Connection Name (required)**: The name to identify this connection with, such as 'SQLServer'.
* **Host (required)**: IP or the hostname of the SQLServer.
* **Port (required)**: Host server port number.
* **Database Name (required)**: Name of the database.
* **Choose Credentials (required)**: Choose from existing credentials or create new credential for connecting to SQLServer if 'Required Credentials' checkbox is selected.

<Image title="Screen Shot 2021-03-19 at 12.05.05 PM.png" alt={502} width="80%" src="https://files.readme.io/2417a62-Screen_Shot_2021-03-19_at_12.05.05_PM.png">
  Figure 3
</Image>

In Figure 3 above, create new credentials if the **Required Credentials** checkbox was selected and you do not want to use an existing credential. 

* **Credential Name (required)**: The name to identify this credential with, such as `sql-server-cred`.
* **User (required)**: SQLServer username to connect with.
* **Password (required)**: SQLServer password to connect with.

<Image title="Screen Shot 2021-03-19 at 12.08.37 PM.png" alt={552} width="80%" src="https://files.readme.io/9aaedfc-Screen_Shot_2021-03-19_at_12.08.37_PM.png">
  Figure 4
</Image>

In Figure 4 above, use *TEST CONNECTION* button to check whether credentials are correctly configured and If *SUCCESS*, click *CREATE AND USE CONNECTION* or *UPDATE CONNECTION* if you are updating an existing connection.

## Create New Read Connector

<Image title="Screen Shot 2021-03-19 at 12.10.34 PM.png" alt={636} width="80%" src="https://files.readme.io/a116cd1-Screen_Shot_2021-03-19_at_12.10.34_PM.png">
  Figure 5
</Image>

The first thing on the top (Figure 5 above) is a highlighted box with the SQLServer connection, with an *EDIT* button which can use to modify the connection.

**CONNECTOR INFO**

* **Name (required)**: The name to identify this connector with.
* **Description (optional)**: Description of what data this connector will read.

### Connector Configuration

<Image title="Screen Shot 2021-03-19 at 12.11.41 PM.png" alt={1131} width="80%" src="https://files.readme.io/c1347f6-Screen_Shot_2021-03-19_at_12.11.41_PM.png">
  Figure 6
</Image>

<Image title="Screen Shot 2021-03-19 at 12.12.13 PM.png" alt={487} width="80%" src="https://files.readme.io/f1e2940-Screen_Shot_2021-03-19_at_12.12.13_PM.png">
  Figure 7
</Image>

* **Browse Connection (required)**: Click this button to explore resource and locate assets to ingest. This will give you access to the SQL Server schema in a modal dialog (Figure 8), where you can navigate to the desired table to be imported. Select the table you want to ingest and press confirm.
* **Table Name**: Table to ingest data from
* **Schema Name**: Schema to select table and ingest data from

### Generate Schema

<Image width="80%" src="https://files.readme.io/c21cf35-Screen_Shot_2021-03-19_at_12.12.54_PM.png" />

Once you click on the **GENERATE SCHEMA** button, the parser will create a schema and a data preview will be populated as in the image below.

* **Add schema column**: Add a custom column to the generated schema

### Component Pausing

<Image width="80%" src="https://files.readme.io/782479a-Screen_Shot_2021-03-19_at_11.05.52_AM.png" />

Update the status of the read connector by marking it either Running to mark it active or Paused to pause the connector from running.

### Refresh Schedule

The refresh schedule specifies how often Ascend checks the data location to see if there's new data. Ascend will automatically kick off the corresponding big data jobs once new or updated data is discovered.

<Image width="80%" src="https://files.readme.io/7e1e8d9-Ascend_refresh.png" />

### Processing Priority (optional)

When resources are constrained, Processing Priority will be used to determine which components to schedule first. 

<Image width="80%" src="https://files.readme.io/5b753d4-Ascend_Processing_priority.png" />

Higher priority numbers are scheduled before lower ones. Increasing the priority on a component also causes all its upstream components to be prioritized higher. Negative priorities can be used to postpone work until excess capacity becomes available.
