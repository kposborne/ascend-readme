---
title: Vault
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
## Introduction

In modern software development and operations, managing secrets—such as passwords, tokens, keys, and certificates—is critical for maintaining security and operational integrity. Secrets must be stored securely but also be readily accessible to authorized applications and services. This is where vaults come in. Vaults are secure storage mechanisms that allow users to safely manage and access secrets.

## The Role of Vaults

Vaults play a pivotal role in safeguarding sensitive information from unauthorized access while ensuring that legitimate services can obtain the necessary data without exposing it to risks. The main advantages of using vaults include:

* **Encryption**: Secrets stored in vaults are encrypted, making them unreadable to anyone without the proper decryption key.
* **Access Control**: Vaults provide mechanisms to control who or what can access stored secrets, often through roles and policies.
* **Audit Trails**: Many vault solutions offer auditing capabilities, allowing administrators to track access and changes to secrets, enhancing security posture and compliance.
* **Secrets Rotation**: Some vaults can automatically rotate secrets, reducing the risk of secret compromise over time.

## Supported Vault Implementations

Ascend [integrates with several external vaults](./reference-vaults), catering to different environments and requirements:

* **Local File**: A simple solution for reading secrets from a local YAML file. This is suitable for small-scale applications or development environments where simplicity is key.
* **Environment Variables**: Leveraging environment variables for storing secrets, which can be a straightforward method in certain deployment scenarios, especially in containerized environments.
* **Credstash**: A secure option for AWS environments, using DynamoDB for storing secrets, emphasizing encryption and access control.
* **AWS Secrets Manager**: Offers a managed solution in AWS with features like automatic rotation and tight integration with other AWS services.
* **Azure Key Vault**: A comprehensive solution for applications deployed in Azure, focusing on managing secrets, keys, and certificates.
* **Google Cloud Secret Manager**: Designed for Google Cloud Platform (GCP) users, providing a secure and scalable way to store secrets.

## Choosing the Right Vault

Selecting the appropriate vault depends on several factors:

* **Environment**: Where your applications or services are hosted (on-premises, cloud, hybrid) significantly influences the choice of vault.
* **Integration**: How well the vault integrates with your existing infrastructure and services.
* **Security Requirements**: The level of security and compliance standards your organization needs to adhere to.
* **Operational Complexity**: Consider the operational overhead of managing the vault solution, including setup, maintenance, and secret rotation.

## Conclusion

Understanding the different types of vaults and their capabilities is crucial for implementing a secure and efficient secret management strategy. Each type of vault offers unique features and benefits suited to various environments and requirements. By carefully evaluating these options, organizations can ensure that their secrets—and by extension, their applications and data—are well-protected against unauthorized access.
