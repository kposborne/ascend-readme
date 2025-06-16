---
title: Snowflake
excerpt: >-
  Learn the required and optional properties of creating an Snowflake
  Connection, Credential, Read Connector, and Write Connector
deprecated: false
hidden: false
metadata:
  title: ''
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
        "https://storage.googleapis.com/external-docs-assets/logos/snowflake.png",
        null,
        "Snowflake"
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

- Access credentials
- Snowflake account
- Warehouse and Database name

## **Connection Properties**

The following table describes the fields available when creating a new Snowflake Connection. Create a connection using the information below and [these step-by-step instructions](https://developer.ascend.io/docs/create-a-connection).

| Field                | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| -------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Access Type          | Required | This connection type is Read-Only, Write-Only, or Read-Write.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Connection Name      | Required | Input your desired name.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Description          | Optional | Add a description of this Connection.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Account              | Required | Specifies your account [identifier](https://docs.snowflake.com/en/user-guide/admin-account-identifier.html#account-identifiers "Account's Identifier"). It is common to use the ["Account Locator in a Region"](https://docs.snowflake.com/en/user-guide/admin-account-identifier.html#option-2-account-locator-in-a-region) which is a format that is a little bit more concise of the form `<account_locator>.<region_id>.<cloud>`, such as `companyaccount.europe-west4.gcp`.   DO NOT add the ".snowflakecomputing.com" suffix. |
| Warehouse            | Required | Name of the warehouse to use. Each individual read and write connector will be allowed to override which warehouse to use.                                                                                                                                                                                                                                                                                                                                                                                                          |
| Database Name        | Required | Name of the default database to use. Each individual read and write connector will be allowed to override which database to use.                                                                                                                                                                                                                                                                                                                                                                                                    |
| Optional Role Name   | Optional | A role to use for the connection to Snowflake. If not specified, this will use the default role for the user.                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Requires Credentials | Optional | Choose from existing credentials or create new credential for connecting to Snowflake if **Required Credentials** checkbox is selected.                                                                                                                                                                                                                                                                                                                                                                                             |

## **Credential Properties**

The following table describes the fields available when creating a new Snowflake credential. 

| Field           | Required | Description                                                                                                 |
| --------------- | -------- | ----------------------------------------------------------------------------------------------------------- |
| Credential Name | Required | The name to identify this credential with. This credential will be available as a selection for future use. |
| Credential Type | Required | This field will automatically populate with `Snowflake`.                                                    |
| User            | Required | Snowflake username to connect with.                                                                         |
| Password        | Required | Snowflake password to connect with.                                                                         |

> 📘 Warehouse, Database, and Role Name Overrides
> 
> If you have multiple Warehouse, Database, and Role Names within Snowflake that share a single credential, you can either 
> 
> - Create a new Connection and reuse the Credential, or
> - Use a single Connection and override the warehouse, database, and/or role name within each Read Connector and Write Connector.

## **Read Connector Properties**

The following table describes the fields available when creating a new Snowflake Read Connector. Create a new Read Connector using the information below and [these step-by-step instructions](https://developer.ascend.io/docs/create-read-connector).

| Field                       | Required | Description                                                                                                                                                                            |
| --------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                        | Required | Provide a name for your connector. We recommend using lowercase with underscores in place of spaces.                                                                                   |
| Description                 | Optional | Describes the connector. We recommend providing a description if you are ingesting information from the same source multiple times for different reasons.                              |
| Override Warehouse Name     | Optional | Controls which warehouse Ascend will use for ingestion of the source table. This will override the Connection warehouse.                                                               |
| Override Database Name      | Optional | Changes which database is used when reading that table.                                                                                                                                |
| Override Optional Role Name | Optional | Controls which database role is used when making the connection to read a specific table.                                                                                              |
| Table Name                  | Required | Name of the table to ingest. The table name is case-sensitive. Enclose it in double quotes if the table name is not all upper case.                                                    |
| Schema Name                 | Optional | The name of the Snowflake Schema.                                                                                                                                                      |
| Replication Strategy        | Optional | Full Resync, Filter by column range, or Incremental column name. See [Database Reading Strategies](https://developer.ascend.io/docs/database-loading-strategies) for more information. |
| Data Version                | Optional | A change to Data Version results in no longer using data previously ingested by this Connector, and a complete ingest of new data.                                                     |

> 📘 Case-sensitivity with Incremental Ingest
> 
> If you are using incremental ingest and your incremental column is case-sensitive, make sure that you have selected Keep Column Case option and that your Incremental Column exactly matches the column in your source table. 
> 
> [block:image]{"images":[{"image":["https://files.readme.io/d377e91-image.png",null,null],"align":"center","border":true}]}[/block]

## **Write Connector Properties**

The following table describes the fields available when creating a new Snowflake Write Connector.  Create a new Write Connector using the information below and [these step-by-step instructions](https://developer.ascend.io/docs/create-write-connector).

[block:parameters]
{
  "data": {
    "h-0": "Field",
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
    "2-2": "The name of the previous connector to pull data from.",
    "3-0": "Override Warehouse Name",
    "3-1": "Optional",
    "3-2": "Controls which database role is used when making the connection to write a specific table.",
    "4-0": "Override Database Name",
    "4-1": "Optional",
    "4-2": "Changes which database is used when writing that table.",
    "5-0": "Override Optional Role Name",
    "5-1": "Optional",
    "5-2": "Controls which database role is used when making the connection to read a specific table.",
    "6-0": "Table Name",
    "6-1": "Required",
    "6-2": "Name of the table to write to. The table name is case-sensitive. Enclose it in double quotes if the table name is not all upper case.",
    "7-0": "Schema Name",
    "7-1": "Optional",
    "7-2": "The name of the Snowflake Schema.",
    "8-0": "On Schema Mismatch",
    "8-1": "Optional",
    "8-2": "Select how you want Ascend to handle writing data if the schema indicated above does not match the schema of the table in Snowflake. Options are as follows:  \n  \n- Skip schema check  \n- Stop and display error  \n- Recreate table  \n- Alter table"
  },
  "cols": 3,
  "rows": 9,
  "align": [
    null,
    null,
    null
  ]
}
[/block]


### Schema Overrides

The following fields are used when overriding the schema of an existing table within Snowflake. 

| Field                                                | Required | Description                                                                                                                        |
| :--------------------------------------------------- | :------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| Clustering Keys                                      | Optional | Do not modify the column names to upper-case                                                                                       |
| Keep Column Case                                     | Optional | Do not modify the column names to upper-case. Column case will change to uppercase by default.                                     |
| Max Number of Parallel Ascend Partitions             | Optional | The max number of partitions Ascend will write in parallel.                                                                        |
| Load Timestamp Column Name                           | Optional | Add a column with the load timestamp when this field is provided.                                                                  |
| Disable Transactional Write                          | Optional | Transactional Write is enabled by default.                                                                                         |
| A SQL Statement for Ascend to Execute Before Writing | Optional | Execute a pre-processing script **before** writing to final table.                                                                 |
| A SQL Statement for Ascend to Execute After Writing  | Optional | Execute a pre-processing script **after** writing to final table.                                                                  |
| Data Version                                         | Optional | A change to Data Version results in no longer using data previously ingested by this Connector, and a complete ingest of new data. |