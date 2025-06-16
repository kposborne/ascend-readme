---
title: Transform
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
## An Overview

Transforms in Ascend represent the heart of data processing. They enable users to apply business logic, perform data cleansing, shaping, and aggregation, and prepare data for analytics or operational use. Transforms can be created using SQL or Python, providing flexibility and power in processing data.

## Key Features of Transforms

1. **Flexibility**: Supports both SQL and Python, allowing users to choose the language best suited to their data transformation needs.
2. **Integration with Flows**: Seamlessly integrates into Ascend Flows, facilitating the orchestration of complex data pipelines.
3. **Efficiency**: Offers mechanisms such as partitioning and incremental processing to optimize resource usage and processing time.
4. **Testing and Validation**: Built-in support for testing, ensuring data quality and integrity throughout the transformation process.

## How Transforms Work

At their core, Transforms take data from one or more input components (such as Read Components or other Transforms), apply specified transformations, and produce output that can be consumed by other components in the pipeline, including Write Components. 

* **SQL Transforms**: Ideal for set-based operations and when working directly with data in relational formats. SQL Transforms are powerful for aggregating, filtering, and joining data.
* **Python Transforms**: Offer more flexibility and are particularly useful for complex logic that cannot be easily expressed in SQL, such as text processing, custom calculations, or calling external services.

## Types of Transforms in Ascend

Ascend categorizes Transforms based on the language used (SQL or Python) and the operational strategy (basic, incremental, or partitioned):

* **Basic Transforms**: These are the simplest form, where the entire dataset is processed each time the Transform runs. Suitable for small datasets or during initial development phases.
* **Incremental Transforms**: Optimized to process only new or changed data since the last run, reducing processing time and resource usage. Ideal for datasets that grow over time.
* **Partitioned Transforms**: Designed for large datasets, partitioned Transforms process data in chunks based on a partition key, significantly improving efficiency and scalability.

## Best Practices for Using Transforms

* **Choosing the Right Type**: Select the Transform type based on the data volume, complexity of the transformation logic, and performance requirements.
* **Optimization**: Utilize partitioning and incremental processing to optimize Transform performance, especially for large datasets.
* **Testing**: Implement thorough testing of Transforms to ensure data integrity and correctness of the transformation logic.
* **Monitoring and Tuning**: Continuously monitor Transform performance and resource usage, tuning as necessary to maintain optimal pipeline performance.

## Conclusion

Transforms are a pivotal element in Ascend's data engineering platform, providing the tools necessary for effective data transformation. Understanding the different types of Transforms, along with best practices for their use, enables users to efficiently process data, ensuring it is in the right form and quality for their analytical or operational needs. By leveraging SQL and Python, Ascend offers a robust and flexible environment for data transformation, catering to a wide range of use cases and complexity levels.
