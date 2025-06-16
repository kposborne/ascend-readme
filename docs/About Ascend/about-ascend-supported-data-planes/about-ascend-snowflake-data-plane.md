---
title: Snowflake Data Plane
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
This is the recommended setup in Snowflake to support a Snowflake data plane:

* A new warehouse
* A role for Ascend
* Specific authorizations within that warehouse
* Rights to create databases in the Snowflake account
* A user account specific to Ascend

Once these are completed, you can connect to your Snowflake Data Plane within Ascend.

## Step 1: Create a new warehouse in Snowflake

When creating a new warehouse in Snowflake, follow the steps within Snowflake. 

> 📘 The size of your warehouse depends on the workload.  As it is relatively simple to change the size of the warehouse after creation, some customers choose to start with smaller warehouses by default.  The sample below illustrates an x-small warehouse, but customers should size warehouses according to expected data volume/processing.

Use the following SQL parameters:

```text SQL
--create the ascend specific warehouse
USE ROLE SYSADMIN;
CREATE WAREHOUSE ASCEND_WAREHOUSE warehouse_size=xsmall auto_suspend=60 auto_resume=true;
```

## Step 2: Create an authorized role for Ascend for the warehouse

Ascend requires an assigned role with OPERATE and USAGE authorization for the warehouse created in Step 1.

When creating a new role, the following code sample can help with implementing these requirements:

```text SQL
--create the ascend specific role
USE ROLE SECURITYADMIN;
CREATE ROLE ASCEND_DB_ROLE;
GRANT ROLE ASCEND_DB_ROLE TO ROLE SYSADMIN;
GRANT OPERATE, USAGE ON WAREHOUSE ASCEND_WAREHOUSE TO ROLE ASCEND_DB_ROLE;
```

## Step 3: Create an Ascend database user

Create a new user called “ASCENDUSER”, filling in the password with a random value and the email with an administrator email (whoever is responsible for managing the user):

```text SQL
USE ROLE SECURITYADMIN;
CREATE USER ASCENDUSER PASSWORD='***' EMAIL='<an administrator email address>' default_role='ASCEND_DB_ROLE' default_warehouse='ASCEND_WAREHOUSE';
GRANT ROLE ASCEND_DB_ROLE TO USER ASCENDUSER;
```

You'll also need to grant the user/role access to create databases within the Snowflake account. 

```text SQL
--give ascend role ability to create database
USE ROLE SYSADMIN;
GRANT CREATE DATABASE ON ACCOUNT TO ROLE ASCEND_DB_ROLE;
```

## Step 4: Create a Database & Schema

> 🚧 The database/schema must be created using the Ascend database user from Step 3.

```text SQL
CREATE DATABASE ASCEND_DB;
CREATE SCHEMA ASCEND_DB.ASCEND_SCHEMA;
```

## Step 5: Create a Snowflake Connection

The last step is to [create a connection](doc:snowflake-connection) in Ascend using the settings gathered above.
