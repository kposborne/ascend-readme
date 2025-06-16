---
title: SnowFlake Data Plane Provisioning Request
fullscreen: false
hidden: false
metadata:
  title: ''
  description: ''
---
## SnowFlake Data Plane Provisioning Request

In order to set up an Ascend Snowflake environment the following requirements are required to facilitate the creation of an environment:.

* A New Warehouse
* Specific Authorizations within that Warehouse.
* A User Account
* Secure Sharing of the credentials (We recommend keybase.io)

## Pre-Environment Creation Steps:

A New Warehouse:\
A specific WAREHOUSE for the Ascend Environment to operate in.

```sql
--create the ascend specific warehouse
USE ROLE SYSADMIN;
CREATE WAREHOUSE ASCEND_WAREHOUSE warehouse_size=x-small auto_suspend=60 auto_resume=true;
```

## Specific Authorizations for a new Role:

A Role with the following permissions :\
OPERATE, USAGE on the Warehouse Created in step 1

The following Code Sample can help with implementing these requirements:

```sql
--create the ascend specific role
USE ROLE SECURITYADMIN;
CREATE ROLE ASCEND_DB_ROLE;
GRANT ROLE ASCEND_DB_ROLE TO ROLE SYSADMIN;
GRANT OPERATE, USAGE ON WAREHOUSE ASCEND_WAREHOUSE TO ROLE ASCEND_DB_ROLE;
```

## Creation of an Ascend User within this Database

A new user called “ASCENDUSER” with Password and Email properties created.

```sql
USE ROLE SECURITYADMIN;
CREATE USER ASCENDUSER PASSWORD='***' EMAIL='<your ascend contact>' default_role='ASCEND_DB_ROLE' MUST_CHANGE_PASSWORD=true default_warehouse='ASCEND_WAREHOUSE';
GRANT ROLE ASCEND_DB_ROLE TO USER ASCENDUSER;
```

## Grant the user/role access to create databases within the warehouse

```sql
--give ascend role ability to create database
USE ROLE SYSADMIN;
GRANT CREATE DATABASE ON ACCOUNT TO ROLE ASCEND_DB_ROLE;
```

## Securely send the credentials to us!

Please work with your contact at ascend to send the credentials of the encrypted password to our ascend team to kick off the provisioning process.

Please contact Ascend for any issues or clarifications on the above
