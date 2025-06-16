---
title: Connection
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

Connections in Ascend define the crucial links between the platform's data pipelines and external data sources or destinations. They encapsulate the details necessary for accessing, reading, and writing data, serving as the foundation for data movement within Ascend's ecosystem. Connections are versatile, supporting a wide range of external systems including databases, cloud storage services, and APIs.

## Key Features of Connections

1. **Versatile Linking**: Ascend's Connections support a broad spectrum of external data sources and destinations, from relational databases to cloud storage platforms, enabling seamless data ingestion and output.
2. **Configurable Settings**: They provide customizable configurations to match the specific requirements of different external systems, ensuring efficient and secure data access.
3. **Integration with Data Planes**: Beyond facilitating data movement, Connections also play a role in configuring Data Planes. They help determine where the data is stored and processed, optimizing for performance, cost, and compliance with data governance policies.

## How Connections Work

Connections are integral to the functioning of Ascend's data processing workflows. They are used not only for ingesting data from various sources into the platform but also play a crucial role in configuring the Data Planes where data processing occurs.

- **Ingestion and Output**: By defining the parameters for accessing external data sources and destinations, Connections ensure that data can be efficiently ingested into Ascend for processing and subsequently delivered to the desired external systems.
- **Data Plane Configuration**: Connections influence how Data Planes are set up, particularly in scenarios where data needs to be processed close to its storage location to optimize performance and reduce latency. This aspect of Connections is critical in designing efficient data workflows that leverage cloud-based storage and compute resources.

## Types of Connections

When designing the architecture of data pipelines in Ascend, understanding the multifaceted role of Connections is key. They are not just conduits for data movement but also influence the configuration and optimization of Data Planes.

- **Selecting the Right Connection**: The choice of Connection impacts the efficiency of data ingestion and output, as well as the overall performance of the data processing workflows. It's essential to select Connections that align with the technical requirements and the cloud ecosystem of the project.
- **Optimizing Data Processing**: By effectively configuring Connections, users can influence Data Plane settings, ensuring that data is processed in the most suitable environment. This includes considerations for data locality, processing requirements, and cost optimization.
- **Securing Data Access**: Connections are configured with security parameters that govern access to external data sources and destinations, ensuring compliance with data security standards and practices.


## Conclusion

Connections are a foundational component of Ascend's data engineering platform, enabling the seamless flow of data into and through the platform, and facilitating the configuration of Data Planes for optimal data processing. Their ability to interface with a diverse array of data sources and destinations, coupled with their role in optimizing data processing environments, makes Connections a critical element in the design and execution of efficient, secure, and scalable data pipelines in Ascend.

By understanding the strategic importance and operational implications of Connections, users are better equipped to leverage Ascend's capabilities for advanced data engineering tasks, ensuring that data workflows are not only efficient and scalable but also aligned with organizational data governance and security policies.