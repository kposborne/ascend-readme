---
title: Oracle
fullscreen: false
hidden: true
metadata:
  title: ''
  description: ''
---
## Creating a Oracle Read Connector

## Prerequisites

* Access credentials
* Oracle schema and table name

## Create new Oracle connection

<Image title="Screen Shot 2021-03-19 at 12.20.30 PM.png" alt={956} width="80%" src="https://files.readme.io/ccafe71-Screen_Shot_2021-03-19_at_12.20.30_PM.png">
  Figure 1
</Image>

<Image title="Screen Shot 2021-03-19 at 12.22.24 PM.png" alt={540} width="80%" src="https://files.readme.io/02fc004-Screen_Shot_2021-03-19_at_12.22.24_PM.png">
  Figure 2
</Image>

In Figure 2 above:

* **Connection Name (required)**: The name to identify this connection with, such as 'Oracle'.
* **Host (required)**: IP or the hostname of the Oracle.
* **Port (optional)**: Host server port number.
* **Database Name (required)**: Name of the database.
* **Oracle SID (required)**: [Learn more](https://docs.oracle.com/cd/E11882_01/network.112/e41945/concepts.htm#NETAG176) Identifies the database instance (database name + instance number). So if your database name is somedb and your instance number is 3, then your SID is somedb3.
* **Choose Credentials (required)**: Choose from existing credentials or create new credential for connecting to Oracle if 'Required Credentials' checkbox is selected.

<Image title="Screen Shot 2021-03-19 at 12.25.04 PM.png" alt={484} width="80%" src="https://files.readme.io/1e9652f-Screen_Shot_2021-03-19_at_12.25.04_PM.png">
  Figure 3
</Image>

In Figure 3 above, create new credentials if the **Required Credentials** checkbox was selected and you do not want to use an existing credential. 

* **Credential Name (required)**: The name to identify this credential with, such as `oracle-cred`.
* **User (required)**: Oracle username to connect with.
* **Password (required)**: Oracle password to connect with.

<Image title="Screen Shot 2021-03-19 at 12.30.06 PM.png" alt={518} width="80%" src="https://files.readme.io/c65e31b-Screen_Shot_2021-03-19_at_12.30.06_PM.png">
  Figure 4
</Image>

In Figure 4 above, use *TEST CONNECTION* button to check whether credentials are correctly configured and If *SUCCESS*, click *CREATE AND USE CONNECTION* or *UPDATE CONNECTION* if you are updating an existing connection.

## Create New Read Connector

<Image title="Screen Shot 2021-03-19 at 12.31.24 PM.png" alt={637} width="80%" src="https://files.readme.io/b4f1313-Screen_Shot_2021-03-19_at_12.31.24_PM.png">
  Figure 5
</Image>

The first thing on the top (Figure 5 above) is a highlighted box with the Oracle connection, with an *EDIT* button which can use to modify the connection.

**CONNECTOR INFO**

* **Name (required)**: The name to identify this connector with.
* **Description (optional)**: Description of what data this connector will read.

### Connector Configuration

<Image title="Screen Shot 2021-03-19 at 12.32.00 PM.png" alt={1148} width="80%" src="https://files.readme.io/62d86e2-Screen_Shot_2021-03-19_at_12.32.00_PM.png">
  Figure 6
</Image>

<Image title="Screen Shot 2021-03-19 at 12.32.07 PM.png" alt={508} width="80%" src="https://files.readme.io/846382e-Screen_Shot_2021-03-19_at_12.32.07_PM.png">
  Figure 7
</Image>

* **Browse Connection (required)**: Click this button to explore resource and locate assets to ingest. This will give you access to the Oracle schema in a modal dialog (Figure 8), where you can navigate to the desired table to be imported. Select the table you want to ingest and press confirm.
* **Table Name (required)**: Table to ingest data from
* **Schema Name**: Schema to select table and ingest data from. Auto populates from the connection browser selection.

### Generate Schema

<Image width="80%" src="https://files.readme.io/58173fd-Screen_Shot_2021-03-19_at_12.33.17_PM.png" />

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
