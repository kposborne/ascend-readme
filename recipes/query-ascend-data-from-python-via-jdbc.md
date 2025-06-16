---
title: Query Ascend Data from Python via JDBC
description: Recipe Description
hidden: false
recipe:
  color: '#018FF4'
  icon: ''
---
```python Python
import jaydebeapi as jdbc
import os

DRIVER_CLASS = 'org.apache.hive.jdbc.HiveDriver'
DRIVER_PATH = 'hive-jdbc-2.3.7-standalone.jar' # optional if JAR already on Classpath
ASCEND_ENV = 'trial'
CONN_URL = 'jdbc:hive2://{}.sql.ascend.io:10000/;ssl=true'.format(ASCEND_ENV)

user = os.environ['ASCEND_USERNAME']
pw = os.environ['ASCEND_PASSWORD']

conn = jdbc.connect(DRIVER_CLASS,
                    CONN_URL,
                    [user, pw],
                    DRIVER_PATH)

curs = conn.cursor()
curs.execute('SELECT * FROM Ascend_Demos.NYC_Taxi_Dataflow.Taxi_Cab_Rides')
print(curs.fetchall())

curs.close()
conn.close()

```

# Read in Credentials

<!-- python@9-10 -->

Generate credentials from Data Service -> Service Accounts -> Api Token. Here we are reading them in from environment variables.

# Create a Connection

<!-- python@12-15 -->

Connect to Ascend passing in the driver class, connection url, and username/password. If the driver JAR is not on the Classpath, it can be passed in here.

# Execute SQL Query

<!-- python@18 -->

Ascend interprets the SQL query with SparkSQL syntax. Each Ascend component is mapped to a table, following the syntax `<DataServiceId>.<DataflowId>.<ComponentId>`.

# Retrieve Results

<!-- python@19 -->

The results can be fetched through the cursor, which will natively handle paginating large result sets.