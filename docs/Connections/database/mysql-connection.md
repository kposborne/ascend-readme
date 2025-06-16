---
title: MySQL
excerpt: >-
  Learn the required and optional properties of creating a MySQL Connection,
  Credential, Read Connector, and Write Connector.
deprecated: false
hidden: false
metadata:
  title: MySQL Connection
  description: ''
  robots: index
next:
  description: ''
---
[block:image]
{
  "images": [
    {
      "image": [
        "https://storage.googleapis.com/external-docs-assets/logos/mysql.png",
        null,
        "name of connection"
      ],
      "align": "left",
      "sizing": "10% "
    }
  ]
}
[/block]


## 

## 

## **Prerequisites**

- MySQL Server
- Access Credentials

## **Connection Properties**

The following table describes the fields available when creating a new MySQL Connection. Create a connection using the information below and [these step-by-step instructions](https://developer.ascend.io/docs/create-a-connection).

| Field                        | Required | Description                                                                                             |
| ---------------------------- | -------- | ------------------------------------------------------------------------------------------------------- |
| Access Type                  | Required | This connection type is Read-Only, Write-Only, or Read-Write.                                           |
| Connection Name              | Required | Input your desired name.                                                                                |
| Host                         | Required | IP or the hostname of the MySQL.                                                                        |
| Port                         | Optional | Host server port number.                                                                                |
| Database Name                | Required | Name of the database.                                                                                   |
| Custom Connection Properties | Optional | Formatted as `key=value` pair. Include additional properties you'd like to store within the Connection. |
| Requires Credentials         | Optional | Check this box to create a new credential or select an existing credential.                             |

## **Credential Properties**

The following table describes the fields available when creating a new MySQL credential. 

| Field             | Required | Description                                                                                                                                                                                                                                                    |
| ----------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Credential Name   | Required | The name to identify this credential with. This credential will be available as a selection for future use.                                                                                                                                                    |
| Credential Type   | Required | This field will automatically populate with `MySQL`.                                                                                                                                                                                                           |
| User              | Required | MySQL server username to connect with.                                                                                                                                                                                                                         |
| Password          | Optional | MySQL server password to connect with. Not required if you are connecting to a public server.                                                                                                                                                                  |
| Connect Using SSL | Optional | Enforce SSL usage when connecting to MySQL. Requires server certificate, client public key certificate, or client private key. See [Configuring MySQL to Use Encrypted Connections](https://dev.mysql.com/doc/refman/8.0/en/using-encrypted-connections.html). |

## **Read Connector Properties**

The following table describes the fields available when creating a new MySQL Read Connector. Create a new Read Connector using the information below and [these step-by-step instructions](https://developer.ascend.io/docs/create-read-connector).

> 📘 Change Data Capture (CDC) with MySQL
> 
> See [CDC with Ascend](https://developer.ascend.io/docs/cdc-ascend#mysql-cdc) to learn more about how to implement CDC with MySQL.

| Field                | Required | Description                                                                                                                                                                                                                                         |
| -------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                 | Required | Provide a name for your connector. We recommend using lowercase with underscores in place of spaces.                                                                                                                                                |
| Description          | Optional | Describes the connector. We recommend providing a description if you are ingesting information from the same source multiple times for different reasons.                                                                                           |
| Table Name           | Required | Name of the table being ingested. This can either be supplied manually or selected in [Step 2 of Create a Read Connector](https://developer.ascend.io/docs/create-read-connector#step-2-select-data-to-ingest).                                     |
| Replication Strategy | Optional | Full Resync, Full Resync in Parallel, Incremental Column, Table Snapshot, Table Snapshot in Parallel, or Change Data Capture. See [Database Reading Strategies](https://developer.ascend.io/docs/database-loading-strategies) for more information. |
| Data Version         | Optional | Assign a Data Version. A change to Data Version results in no longer using data previously ingested by this Connector, and a complete ingest of new data.                                                                                           |

## **Write Connector Properties**

The following table describes the fields available when creating a new MySQL Write Connector.  Create a new Write Connector using the information below and [these step-by-step instructions](https://developer.ascend.io/docs/create-write-connector).

[block:parameters]
{
  "data": {
    "h-0": "Field Name",
    "h-1": "Required",
    "h-2": "Description",
    "0-0": "Name",
    "0-1": "Required",
    "0-2": "Provide a name for your connector. We recommend using lowercase with underscores in place of spaces.",
    "1-0": "Description",
    "1-1": "Optional",
    "1-2": "Describes the connector. We recommend providing a description if you are ingesting information from the same source multiple times for different reasons.",
    "2-0": "Upstream",
    "2-1": "Required",
    "2-2": "The name of the previous connector the Write Connector will pull data from.",
    "3-0": "Table Name",
    "3-1": "Required",
    "3-2": "The name of the table that will be written to {connection type name}.",
    "4-0": "Write Strategy",
    "4-1": "Required",
    "4-2": "The strategy to copy data into {connection type name}.  \n  \nThe **Full Load** strategy will replace the entire table's contents each time that the upstream transform has changed.  \n  \nIf the upstream data set contains multiple Ascend partitions and not all partitions are expected to change on each update, then the **Incremental By Partition** strategy allows for Ascend to only update/insert/delete the partitions of the MySQL table that have changed in Ascend.",
    "5-0": "Max Number of Parallel Ascend Partitions",
    "5-1": "Optional",
    "5-2": "Ascend can write partitions in parallel. Ex.: If a transform has 2000 partitions and you set the max parallel to 100, Ascend will write partitions 100 at a time.",
    "6-0": "A SQL Statement for Ascend to Execute Before Writing",
    "6-1": "Optional",
    "6-2": "Here, the user has the option to execute a pre-processing script before writing to final table.",
    "7-0": "A SQL Statement for Ascend to Execute After Writing",
    "7-1": "Optional",
    "7-2": "Here, the user has the option to execute a pre-processing script after writing to final table.",
    "8-0": "Schema Name",
    "8-1": "Optional",
    "8-2": "The name of the schema to match.",
    "9-0": "On Schema Mismatch",
    "9-1": "Optional",
    "9-2": "Select what to do if the schema from the upstream component does not match the schema of the table name. Options are as follows:  \n  \n- Skip schema check  \n- Stop and display error  \n- Recreate table  \n- Alter table",
    "10-0": "Data Version",
    "10-1": "Optional",
    "10-2": "Assign a Data Version. A change to Data Version results in no longer using data previously ingested by this Connector, and a complete ingest of new data."
  },
  "cols": 3,
  "rows": 11,
  "align": [
    "left",
    "left",
    "left"
  ]
}
[/block]