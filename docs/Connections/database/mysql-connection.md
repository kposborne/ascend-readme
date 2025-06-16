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
<Image align="left" width="10% " src="https://storage.googleapis.com/external-docs-assets/logos/mysql.png" />

##

##

## **Prerequisites**

* MySQL Server
* Access Credentials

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

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Field Name
      </th>

      <th>
        Required
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Name
      </td>

      <td>
        Required
      </td>

      <td>
        Provide a name for your connector. We recommend using lowercase with underscores in place of spaces.
      </td>
    </tr>

    <tr>
      <td>
        Description
      </td>

      <td>
        Optional
      </td>

      <td>
        Describes the connector. We recommend providing a description if you are ingesting information from the same source multiple times for different reasons.
      </td>
    </tr>

    <tr>
      <td>
        Upstream
      </td>

      <td>
        Required
      </td>

      <td>
        The name of the previous connector the Write Connector will pull data from.
      </td>
    </tr>

    <tr>
      <td>
        Table Name
      </td>

      <td>
        Required
      </td>

      <td>
        The name of the table that will be written to \{connection type name}.
      </td>
    </tr>

    <tr>
      <td>
        Write Strategy
      </td>

      <td>
        Required
      </td>

      <td>
        The strategy to copy data into \{connection type name}.  

        The **Full Load** strategy will replace the entire table's contents each time that the upstream transform has changed.  

        If the upstream data set contains multiple Ascend partitions and not all partitions are expected to change on each update, then the **Incremental By Partition** strategy allows for Ascend to only update/insert/delete the partitions of the MySQL table that have changed in Ascend.
      </td>
    </tr>

    <tr>
      <td>
        Max Number of Parallel Ascend Partitions
      </td>

      <td>
        Optional
      </td>

      <td>
        Ascend can write partitions in parallel. Ex.: If a transform has 2000 partitions and you set the max parallel to 100, Ascend will write partitions 100 at a time.
      </td>
    </tr>

    <tr>
      <td>
        A SQL Statement for Ascend to Execute Before Writing
      </td>

      <td>
        Optional
      </td>

      <td>
        Here, the user has the option to execute a pre-processing script before writing to final table.
      </td>
    </tr>

    <tr>
      <td>
        A SQL Statement for Ascend to Execute After Writing
      </td>

      <td>
        Optional
      </td>

      <td>
        Here, the user has the option to execute a pre-processing script after writing to final table.
      </td>
    </tr>

    <tr>
      <td>
        Schema Name
      </td>

      <td>
        Optional
      </td>

      <td>
        The name of the schema to match.
      </td>
    </tr>

    <tr>
      <td>
        On Schema Mismatch
      </td>

      <td>
        Optional
      </td>

      <td>
        Select what to do if the schema from the upstream component does not match the schema of the table name. Options are as follows:  

        * Skip schema check  
        * Stop and display error  
        * Recreate table  
        * Alter table
      </td>
    </tr>

    <tr>
      <td>
        Data Version
      </td>

      <td>
        Optional
      </td>

      <td>
        Assign a Data Version. A change to Data Version results in no longer using data previously ingested by this Connector, and a complete ingest of new data.
      </td>
    </tr>
  </tbody>
</Table>
