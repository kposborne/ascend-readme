---
title: Query Ascend Data from Python via ODBC
description: ''
hidden: true
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
import os
import pyodbc

ODBC_DRIVER_PATH = '/Library/simba/spark/lib/libsparkodbc_sbu.dylib'

user = os.environ['ASCEND_USERNAME']
pw = os.environ['ASCEND_PASSWORD']

ASCEND_ENV = 'trial'
conn_details = {
    'Driver': "{{{}}}".format(ODBC_DRIVER_PATH),
    'HIVESERVERTYPE': '2',
    'HOST': '{}.sql.ascend.io'.format(ASCEND_ENV),
    'PORT': '10000',
    'UID': user,
    'PWD': pw,
    'AuthMech': '3',
    'SSL': 'true',
    'UseNativeQuery': 'true',
}

connection_str = ";".join(['{}={}'.format(x, conn_details[x]) for x in conn_details])
conn = pyodbc.connect(connection_str, AutoCommit=1)

cursor = conn.cursor()

cursor.execute('SELECT * FROM Ascend_Demos.NYC_Taxi_Dataflow.Taxi_Cab_Rides')
print(cursor.fetchall())

cursor.close()
conn.close()

```

# Reference the ODBC Driver Path

<!-- python@4 -->

Update this path with the location for where the ODBC driver is installed.

# Read in Credentials

<!-- python@6-7 -->

Generate credentials from Data Service -> Service Accounts -> Api Token. Here we are reading them in from environment variables.

# Create a Connection

<!-- python@23 -->

Connect to Ascend, passing in the configuration required (which includes the Driver location, Ascend host, and username/password.

# Execute SQL Query

<!-- python@27 -->

Ascend interprets the SQL query with SparkSQL syntax. Each Ascend component is mapped to a table, following the syntax `<DataServiceId>.<DataflowId>.<ComponentId>`.

# Retrieve Results

<!-- python@28 -->

The results can be fetched through the cursor, which will natively handle paginating large result sets.