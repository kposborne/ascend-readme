---
title: Create a Stored Procedure in BigQuery Using a Task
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
In this guide, we will learn how to use Ascend to create a stored procedure in BigQuery using a Task component. 

## Prerequisites

Before beginning, ensure you have the following:

* A BigQuery connection set up.
* A deployment pointing to the BigQuery connection as its data plane.

## Step 1: Create Your File

Start by creating your file. At the top, specify that this is a generic SQL task as shown below:

```sql
-- This is a generic SQL task
```

## Step 2: Write Your Stored Procedure

You can now write your stored procedure just like you would in BigQuery. The procedure begins with `BEGIN`, followed by your statements, and ends with `END`.

Here is an example:

```sql
BEGIN
  -- Your SQL statements here
END;
```

And just like that, you have created a stored procedure.

## Summary

In this guide, we have successfully created a stored procedure in BigQuery using Ascend. Make sure your BigQuery connection and deployment are properly set up before you begin. Now you can add more complex logic to your stored procedures as needed.
