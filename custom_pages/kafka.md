---
title: Kafka
fullscreen: false
hidden: true
metadata:
  title: ''
  description: ''
---
## Creating a Kafka Read Connector

## Prerequisites

* Access credentials
* Kafka topic, consumer configs
* Data Schema (column names and column type)

## Create new Kafka connection

See Figure 1.

<Image title="Screen Shot 2021-03-11 at 9.26.47 AM.png" alt={2094} src="https://files.readme.io/829ccf6-Screen_Shot_2021-03-11_at_9.26.47_AM.png">
  Figure 1
</Image>

In Figure 2 below:

* **Connection Name (required)**: The name to identify this connection with, such as `Kafka Sample Read Connection`.
* **Kafka Cluster Identifier (required)**:  Must be unique across all Ascend accounts. It lets Ascend store the data read from a specific Kafka cluster (e.g., dev cluster) into the correct location in Ascend identified by this identifier.
* **Bootstrap Servers (required)**:  A list of host/port pairs to use for establishing the initial connection to the Kafka cluster.
* **Consumer Group Id (optional)**: Consumers can join a consumer group by using group id. Ascend will assign a default one if this is not passed in.\
  IMPORTANT: Because we are sharing this consumer connection group at the Kafka connection level, they should not be consuming from the same topics with 2 different Read Connectors on the same connection because they will commit offsets on each other.
* **Consumer Configs (optional)**: Open set of configs in Kaka property style to pass down to the consumer, such as `security.protocol=SASL_SSL` ([https://docs.confluent.io/platform/current/installation/configuration/consumer-configs.html](https://docs.confluent.io/platform/current/installation/configuration/consumer-configs.html))

<Image title="Screen Shot 2021-03-11 at 10.48.18 AM.png" alt={1284} src="https://files.readme.io/d1ec67f-Screen_Shot_2021-03-11_at_10.48.18_AM.png">
  Figure 2
</Image>

Create new credentials if **Required Credentials**  checkbox was selected and you do not want to select from the already created ones. (Figure 3)

<Image title="Screen Shot 2021-03-11 at 11.06.52 AM.png" alt={1328} src="https://files.readme.io/6b71896-Screen_Shot_2021-03-11_at_11.06.52_AM.png">
  Figure 3
</Image>

Example SASL.JAAS.CONFIG below from [https://kafka.apache.org/documentation/#security\_sasl\_plain\_clientconfig](https://kafka.apache.org/documentation/#security_sasl_plain_clientconfig)

```text
sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required \
    username="alice" \
    password="alice-secret";
```

You can also choose to Edit an existing credentials by clicking the **EDIT** button next to each credentials. (Figure 4)

<Image title="Screen Shot 2021-03-11 at 10.43.31 AM.png" alt={1120} src="https://files.readme.io/2e11cf7-Screen_Shot_2021-03-11_at_10.43.31_AM.png">
  Figure 4
</Image>

(Figure 5) Use **TEST CONNECTION** button check if the connection is a **SUCCESS\* and then click** CREATE AND USE CONNECTION\*\*.

<Image title="Screen Shot 2021-03-11 at 11.14.37 AM.png" alt={1238} src="https://files.readme.io/bd9c5d0-Screen_Shot_2021-03-11_at_11.14.37_AM.png">
  Figure 5
</Image>

## Create New Read Connector

The first thing on the top is a highlighted box with the AWS S3 connection, with an **EDIT** button which can use to modify the connection.

**CONNECTOR INFO** (Figure 6)

* **Name (required)**: The name to identify this connector with.
* **Description (optional)**: Description of what data this connector will read.

<Image title="Screen Shot 2021-03-11 at 11.35.20 AM.png" alt={1492} src="https://files.readme.io/2913626-Screen_Shot_2021-03-11_at_11.35.20_AM.png">
  Figure 6
</Image>

## Connector Configuration

* **BROWSE CONNECTION**: Click this button (Figure 7) to explore resource and locate assets to ingest. This will give you access to the Kafka topics in a modal dialog. Select the topic you want to ingest and press confirm.

* **Starting Position**: You can chose to read all the messages from the beginning (Earliest) or just after the last one (Latest).

* **Consumer Configs**: Override the configs at the connection level for this connector. 

* **Subscription**: 
  * Single Topic: Topic to subscribe to
  * Multi-Topic: Provide a Topic Pattern to subscribe to all the topics matching the reg-ex.

* **Key/Value Deserializer**:  Before transmitting the entire message to the broker, to let the producer know how to convert the message into byte array we use serializers. Similarly, to convert the byte array back to the object we use the deserializers by the consumer.
  * String Deserializer: Convert byte array(containing string) to string
  * Binary Deserializer (B64 Encoded): Convert byte array (containing formats other than strings like AVRO) to Binary and then base64 encode it.

<Image title="Screen Shot 2021-03-11 at 12.24.31 PM.png" alt={1178} src="https://files.readme.io/e6da81f-Screen_Shot_2021-03-11_at_12.24.31_PM.png">
  Figure 7
</Image>

## Generate Schema

Once you click on the **GENERATE SCHEMA** button, the parser will create a schema and a data preview will be populated as in the image above. (Figure 8)

NOTE: Every Kafka connector will always have the same schema unlike some of the other connector types you may be aware of.

* **Add schema column**: Add a custom column to the generated schema

<Image title="Screen Shot 2021-03-11 at 12.44.47 PM.png" alt={392} src="https://files.readme.io/b455765-Screen_Shot_2021-03-11_at_12.44.47_PM.png">
  Figure 8
</Image>

## Refresh Schedule

The refresh schedule specifies how often Ascend checks the data location to see if there's new data. Ascend will automatically kick off the corresponding big data jobs once new or updated data is discovered.

## Processing Priority (optional)

When resources are constrained, Processing Priority will be used to determine which components to schedule first. 

Higher priority numbers are scheduled before lower ones. Increasing the priority on a component also causes all its upstream components to be prioritized higher. Negative priorities can be used to postpone work until excess capacity becomes available.

<Image title="Ascend Processing priority.png" alt={224} src="https://files.readme.io/3030161-Ascend_Processing_priority.png">
  Figure 9
</Image>
