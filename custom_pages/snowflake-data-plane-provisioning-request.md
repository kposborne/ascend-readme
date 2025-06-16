---
title: SnowFlake Data Plane Provisioning Request
fullscreen: false
hidden: false
metadata:
  title: ''
  description: ''
---
[block:api-header]
{
  "title": "SnowFlake Data Plane Provisioning Request"
}
[/block]
In order to set up an Ascend Snowflake environment the following requirements are required to facilitate the creation of an environment:.

  * A New Warehouse
  * Specific Authorizations within that Warehouse.
  * A User Account
  * Secure Sharing of the credentials (We recommend keybase.io)

## Pre-Environment Creation Steps:
A New Warehouse:
A specific WAREHOUSE for the Ascend Environment to operate in.
[block:code]
{
  "codes": [
    {
      "code": "--create the ascend specific warehouse\nUSE ROLE SYSADMIN;\nCREATE WAREHOUSE ASCEND_WAREHOUSE warehouse_size=x-small auto_suspend=60 auto_resume=true;",
      "language": "sql"
    }
  ]
}
[/block]
## Specific Authorizations for a new Role:

A Role with the following permissions :
OPERATE, USAGE on the Warehouse Created in step 1

The following Code Sample can help with implementing these requirements:
[block:code]
{
  "codes": [
    {
      "code": "--create the ascend specific role\nUSE ROLE SECURITYADMIN;\nCREATE ROLE ASCEND_DB_ROLE;\nGRANT ROLE ASCEND_DB_ROLE TO ROLE SYSADMIN;\nGRANT OPERATE, USAGE ON WAREHOUSE ASCEND_WAREHOUSE TO ROLE ASCEND_DB_ROLE;",
      "language": "sql"
    }
  ]
}
[/block]
## Creation of an Ascend User within this Database

A new user called “ASCENDUSER” with Password and Email properties created.
[block:code]
{
  "codes": [
    {
      "code": "USE ROLE SECURITYADMIN;\nCREATE USER ASCENDUSER PASSWORD='***' EMAIL='<your ascend contact>' default_role='ASCEND_DB_ROLE' MUST_CHANGE_PASSWORD=true default_warehouse='ASCEND_WAREHOUSE';\nGRANT ROLE ASCEND_DB_ROLE TO USER ASCENDUSER;\n",
      "language": "sql"
    }
  ]
}
[/block]
## Grant the user/role access to create databases within the warehouse
[block:code]
{
  "codes": [
    {
      "code": "--give ascend role ability to create database\nUSE ROLE SYSADMIN;\nGRANT CREATE DATABASE ON ACCOUNT TO ROLE ASCEND_DB_ROLE;\n",
      "language": "sql"
    }
  ]
}
[/block]

[block:api-header]
{
  "title": "Securely send the credentials to us!"
}
[/block]
Please work with your contact at ascend to send the credentials of the encrypted password to our ascend team to kick off the provisioning process.


Please contact Ascend for any issues or clarifications on the above