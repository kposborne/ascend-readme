---
title: Cluster Pool Configuration FAQ
fullscreen: false
hidden: true
metadata:
  title: ''
  description: ''
---
We're rolling out a series of updates focused on giving our customers better, faster processing of their data! The first of these is new, greater control over Spark clusters and cluster pools. 
[block:callout]
{
  "type": "danger",
  "title": "",
  "body": "Cluster pool configuration updates **only** impacts BigQuery, Databricks, and Snowflake data planes. Spark data planes ***will not*** be affected by these updates."
}
[/block]
##How does Ascend use Spark?
These updates are part of a broader initiative that changes how Ascend launches and manages Spark clusters. Ascend uses Spark in all data planes to 
- Ingest data into the data plane from data sources via Read Connectors.
- Run Spark SQL and PySpark Transforms, and run schema inference in Read Connectors.
- Write data from the data plane to external services via Write Connectors.
- Preview records of Read Connectors, Transforms, and Data Feeds.
- SQL query DataFlows.

In Snowflake and BigQuery data plane environments, each of the above processes requires a separate backend service, with each service launching one or more Spark jobs. Databricks is a notable exception—Transforms and Spark SQL queries of DataFlows run directly on Databricks.

##How will these updates improve Ascend? 
These updates allow Ascend to pack Spark jobs onto clusters more efficiently, resulting in faster and more streamlined processing. All Spark workloads now run on consolidated Spark clusters, and each Spark cluster now runs multiple jobs and/or tasks concurrently. Users will also see lower latency for latency-sensitive requests such as records preview and schema inference when configuring Read Connectors. 

##What does this mean for the user?
Users now have more control over Spark clusters. Previously, users had very coarse-grained control over how these clusters ran by setting a max DFC limit. Now, users will have control over Spark **cluster pools**–elastic pools of multi-purpose Spark clusters. Users place upper limits on compute usage for a Data Service (and/or Dataflow). 

For example, when workloads have a higher data volume, spark jobs run slower. With , the size of the cluster pool scale to the user-defined upper limits.

##How do I configure clusters and cluster pools?
At the site level, users can configure scaling parameters at the individual Cluster level (min/max executors), and at the Cluster Pool level (min/max clusters in pool). In addition, users can configure driver and executor resources.

Here’s an example of a cluster pool configuration:
[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/7feacef-image2.png",
        "image2.png",
        1999,
        1102,
        "#000000"
      ],
      "border": true,
      "sizing": "80"
    }
  ]
}
[/block]
###Default Cluster Pools
There is only one default cluster pool per site. During the update, Ascend configured a default cluster pool with driver and executor sizes, and count to match your previous Max DFC setting. Users can update the default cluster pool, but not delete it. 

###Creating New Cluster Pools
New cluster pools can be configured at anytime as needed. Ascend only launches or scales the cluster pool based on demand. For example, if Ascend detects pipeline activity decreases or increases due to scheduled components or user activity, the cluster pool launches and/or scales. A cluster pool scales down when clusters within the pool idle longer than the ‘**Cluster Terminate After (minutes)**’ value. 

The only exception to this rule is when "**Min Clusters in Pool**" is set to `1`. In this case, one Spark cluster is always running in the cluster pool, regardless of activity. However, the number of executors in this ‘always-on’ cluster will scale up and down based on usage.

##Where do my Spark jobs run?
A cluster pool can be assigned to a Data Service (Dataflow assignments coming soon!). When a cluster pool is assigned to a Data Service, all Spark processing in that Data Service executes on clusters within the specified cluster pool. If a cluster pool isn’t assigned to a Data Service, the default cluster pool is used.


[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/3a86be9-image1.png",
        "image1.png",
        1999,
        1126,
        "#000000"
      ],
      "border": true,
      "sizing": "80"
    }
  ]
}
[/block]
Note: users can over-subscribe their Cloud compute resources (node pool) by configuring their cluster pools in a way that not all jobs can be scheduled. 

##What about DFC limits?
Because users now have finer-grained control over Spark clusters, we’re removing the DFC configuration option from the site admin page for data plane environments. Data plane users will see a pre-configured default cluster pool that matches the previously configured DFC limit. The total of the peak size of all the configured clusters determines how many nodes can be launched in the user’s environment.

???????????????????Shayaan, please help, not sure what is relevant here and what's superfluous. For example, consider an environment with a default cluster pool and a user-configured cluster pool. The default cluster pool has 16 executors. Each executor CPUs = 5; driver CPUs = 10; Max clusters in pool = 2.
At peak load, each cluster can utilize 6 standard nodes (16-core), which means that the peak usage for the whole cluster pool can be as many as 12 nodes.

The second user-configured cluster pool that has 16 executors, same driver and executor CPU count, Max clusters in pool = 1. At peak load, this cluster will utilize up to 6 Standard nodes.

In total, the user can expect to have as many as 18 nodes running in their environment for Spark tasks at peak load. Note - this assumes that both Cluster Pools have been assigned for processing to some Data Service (either explicitly or via the default setting). ?????????????????????????????????

##Can I expect any downtime for my environment?
You shouldn't experience any disruptions to your environment, but there are always exceptions. If you experience unusual slowness, failed jobs, or issues with your Ascend UI, please reach out via Slack.