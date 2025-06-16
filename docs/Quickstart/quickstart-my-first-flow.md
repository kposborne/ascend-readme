---
title: My First Flow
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
> 📘 These instructions assume you completed the steps in the [Quickstart Install guide](doc:quickstart-install).

## Set up Flow directory

Take a look at the files in your `my_first_project` subdirectory.

You should see a directory tree that resembles:

```
- ascend-out/
- connections/
- data/
- deployments/
- flows/
- runtimes/
- vaults/
- ascend_project.yaml - project config file
```

## Create your Flow

Create a subdirectory in the `flows` directory called `my_first_flow`.

Create a flow file `my_first_flow.yaml` in this new directory.

Add these contents to the `my_first_flow.yaml` file:

```yaml my_first_project/flows/my_first_flow/my_first_flow.yaml
flow:
  name: My First Flow
  description: The first flow I built using Ascend!
  version: 0.0.1
  runner: ascend
```

For more details on flow configuration check [the documentation](doc:concepts-flow).

## Running on the DuckDB Data Plane

This example runs your Flow on the DuckDB Data Plane.

This is configured in the `my_first_project/deployments/local.yaml` file.

For more details on what a Data Plane is and how it works, check out [this documentation](doc:concepts-data-plane).

## Create an AWS S3 Connection

Create an `s3.yaml` file in the `connections` subdirectory (inside `my_first_flow`) following these instructions. 

{/*- TODO: add later //-*/}

We've already pre-loaded some sample data into a public AWS S3 bucket that you can use for this tutorial.

Add the contents below to your `s3.yaml` connection file:

```yaml my_first_project/connections/s3.yaml
connection:
  s3:
    root: s3://ascend-io-sample-data-read/inception/
```

## Create your first Read Component

Create a subdirectory in the `my_first_flow` directory named `components`.

```shell
mkdir my_first_project/flows/my_first_flow/components
```

We have a sample parquet file in our S3 bucket that you can read in your read Component, `weather.parquet`.

The data in that `weather.parquet` file looks like this:

```Sample weather.csv data
Date,Weather,Precipitation
2012-01-01,Cloudy,0.9
2012-01-02,Sunny,0
2012-01-03,Rainy,0.87973448
2012-01-04,Pouring,1.698499491
2012-01-05,Cloudy,0
2012-01-06,Sunny,0
2012-01-07,Rainy,0.731317931
```

Add these contents to the file `weather.yaml`, which now looks like:

```yaml my_first_project/flows/my_first_flow/components/weather.yaml
read:
  connection: s3
  s3:
    path: /weather.parquet
    parser: auto
```

This also assumes that Ascend will auto detect the correct parser (`parquet`) type by default.

## Create a Transform

Since we are on the Snowflake Data Plane, we will create a simple Snowflake SQL transform.

In the `components` directory, create a file `rainy_weather.sql.jinja`.  This will contain the configuration for our first SQL transform.

Note the file has an *underscore* in the filename - this is required because the filename is used in the table name created in the Data Plane.  Therefore, the naming convention must be compatible with the underlying Data Plane table naming requirements/limitations.

Add these contents to the file `rainy_weather.sql.jinja`:

```sql my_first_project/flows/my_first_flow/components/rainy_weather.sql.jinja
SELECT
  *
FROM
  {{ ref("weather") }} AS w
WHERE
  TRIM(LOWER(w.WEATHER)) = 'rainy'
```

You will note that this uses a `jinja` template to render the SQL, and uses special "curly-brace" syntax to reference SQL tables.

These are very powerful capabilities for generating SQL dynamically, replacing parameters, etc. that you can use in more advanced use cases.

## Ready to Run?

Believe it or not, this is enough to run your Flow as a starting point (there is always more to learn)!

By this point, your filesystem directory should resemble this, assuming you followed the directions above:

```
└── my_first_project
    ├── ascend-out
    │   └── ...details omitted...
    ├── ascend_project.yaml
    ├── connections
    │   ├── s3.yaml
    │   ├── ..other ones..
    ├── data
    │   ├── README.md
    │   └── data.csv
    ├── deployments
    │   └── local.yaml
    ├── flows
    │   ├── README.md
    │   ├── my_first_flow
    │   │   ├── my_first_flow.yaml
    │   │   └── components
    │   │       ├── rainy_weather.sql.jinja
    │   │       └── weather.yaml
    │   └── my_flow
    │       ├── components
    │       │   ├── __pycache__
    │       │   │   └── ...details omitted...
    │       │   ├── lake_reader.yaml
    │       │   ├── my_python_transform.py
    │       │   └── sample_sql_transform.sql.jinja
    │       └── my_flow.yaml
    ├── runtimes
    │   └── local.yaml
    └── vaults
        └── README.md
```

## Run your Flow

Alright, let's do this:

```shell
ascend run flow my_first_project my_first_flow --deployment local
```

> 📘
>
> If you are not in the `examples` directory and incur a ` Provided path ... is not a project directory` error, then edit `my_first_project` with the appropriate path or navigate to `examples/`. For example, if you are sitting at the `ascend-core` directory level, you can edit to it to `examples/my_first_project`.

If all goes according to plan, you should see log messages print to the screen.  These messages show you exactly what was done during your flow execution.  Later, you will learn about how you can tap into many of these platform `events` to perform even more advanced orchestration.

Congratulations Ascender 🚀!  You've completed this tutorial.  Great work!
