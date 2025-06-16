---
title: create_site_credentials
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
## Method

| Method                    | HTTP Request                       |
| :------------------------ | :--------------------------------- |
| `create_site_credentials` | **POST** /api/v1/credentials/vault |

## Parameters

| Name | Type                                              | Description | Required |
| ---- | ------------------------------------------------- | ----------- | -------- |
| body | [Credentials](#ascendprotosapiapi_pb2credentials) |             | True     |

## Return

| ascend.protos.io.io_pb2.Credentials |
| ----------------------------------- |

| Name            | Type                                                                         | Description | Required |
| --------------- | ---------------------------------------------------------------------------- | ----------- | -------- |
| id              | [Credentials.Id](#ascendprotosioio_pb2credentialsid)                         |             | False    |
| aws             | [Aws.Credentials](#ascendprotosioio_pb2awscredentials)                       |             | False    |
| redshift        | [Aws.Redshift.Credentials](#ascendprotosioio_pb2awsredshiftcredentials)      |             | False    |
| azure           | [Azure.Credentials](#ascendprotosioio_pb2azurecredentials)                   |             | False    |
| function        | [Function.Credentials](#ascendprotosioio_pb2functioncredentials)             |             | False    |
| gcp             | [Gcp.Credentials](#ascendprotosioio_pb2gcpcredentials)                       |             | False    |
| ms_sql_server   | [MsSqlServer.Credentials](#ascendprotosioio_pb2mssqlservercredentials)       |             | False    |
| mysql           | [Mysql.Credentials](#ascendprotosioio_pb2mysqlcredentials)                   |             | False    |
| snowflake       | [Snowflake.Credentials](#ascendprotosioio_pb2snowflakecredentials)           |             | False    |
| connection      | [Credentials](#ascendprotosconnectionconnection_pb2credentials)              |             | False    |
| docker_registry | [Docker.RegistryCredentials](#ascendprotosioio_pb2dockerregistrycredentials) |             | False    |