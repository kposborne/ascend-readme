---
title: Create a Secret Vault using Environment Variables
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
In this guide, you will learn how to create a secret vault using environment variables in our SaaS product. This process involves setting up a vault that is powered by local environment variables.

## Prerequisites

* Visual Studio Code installed as your editor
* A folder to store your projects
* A virtual environment created
* `Ascend core` installed (follow our Getting Started Guide for installation instructions)

## Setting Up the Vault

1. **Create a new vault file:**
   * Open Visual Studio Code.
   * Create a new file in your project folder and name it `environment.yaml`.

2. **Define the vault in the file:**
   * Add the following content to `environment.yaml`:
     ```yaml
     apiVersion: v1
     kind: Vault
     spec:
       type: environment
     ```

3. **Save the file:**
   * Save the `environment.yaml` file.

## Using Environment Variables

1. **Set an environment variable:**
   * In your local shell, set an environment variable that contains your secret:
     ```sh
     export MY_SECRET=secret_password_123
     ```

2. **Access the secret:**
   * You can now access and use this secret in your application as needed.

## Summary

In this guide, you have learned how to create a secret vault using environment variables. This allows you to securely manage your secrets locally. For more examples and templates, visit our [Ascend Community GitHub repository](https://github.com/ascend-community).
