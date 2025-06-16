---
title: Architecture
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
![Conceptual Architecture](https://storage.googleapis.com/external-docs-assets/v3/architecture/ascend-architecture-concepts.png)

### Ops (Data Operations Team)

* **Monitoring & Alerting**: Tracks system performance and health, and sends alerts for any issues.
* **Metering & Costing**: Measures resource usage and computes associated costs.
* **Logging**: Records system events and activities for debugging and analysis.
* **Usage Visualization**: Displays usage patterns and trends for better resource management.

### Control (Data Platform Team)

Ascend makes these capabilities **pluggable**.  Make the platform yours with your own implementation to fit any use case.

* **Automation Engine**: Handles automated tasks within the data platform.
* **Planner**: Plans the execution of your flows.
* **Optimizer**: Enhances performance by optimizing flow execution plans.
* **Runner**: Runs flows in isolation.
* **Runtime**: Provides the environment to start runners to support flows.
* **Vaults**: Securely interfaces with credential stores for sensitive data like credentials.
* **Data Tester**: Validates data integrity and quality.
* **Event Listener**: Monitor and react to platform events in real time.
* **Deployment Manager**: Manages the deployment of applications and services in different environments.
* **Task Manager**: Oversees task execution and lifecycle management.

### Build (Data & Analytics Eng Team)

* **Git Integration**: Integrates with Git for version control and collaboration.
* **Simplified Project Spec**: Offers a straightforward, file-based specification format for projects.
* **Local Dev Mode**: Allows developers to work on and run projects in a local development environment.
* **Parameterized Pipelines**: Supports pipelines that can be customized with parameters.
* **Open Component Framework**: Facilitates the use of components that can be shared and reused.
* **Multi-Language**: Supports development in multiple languages.
* **Generic Tasks**: Provides a set of generic tasks that can be reused across the platform.
* **API, CLI, SDK**: Offers various interfaces for interacting with the platform, including an Application Programming Interface (API), a Command Line Interface (CLI), and a Software Development Kit (SDK).
