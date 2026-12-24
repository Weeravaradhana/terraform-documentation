# 01 - Terraform Fundamentals

This section introduces the core concepts of Terraform. Understanding these concepts will help you understand how Terraform manages infrastructure.

## Topics Covered

1. [What is Terraform?](#what-is-terraform)
2. [What is Infrastructure as Code (IaC)?](#what-is-infrastructure-as-code-iac)
3. [What is HCL?](#what-is-hcl)
4. [How Terraform Works](#how-terraform-works)

---

## What is Terraform?

Terraform is an open-source Infrastructure as Code (IaC) tool developed by HashiCorp.

It allows you to build, change, and manage infrastructure using configuration files instead of creating resources manually.

For example, instead of manually creating an AWS EC2 instance through the AWS Console, you can write a Terraform configuration to describe the instance you need.

Terraform reads the configuration and communicates with the cloud provider to create and manage the required resources.

### Key Benefits

- **Consistency:** Helps create infrastructure with consistent configurations.
- **Multi-Cloud Support:** Supports multiple cloud providers, including AWS, Azure, and Google Cloud.
- **Version Control:** Infrastructure configurations can be stored and managed using Git.
- **Automation:** Reduces the need for manual infrastructure management.
- **Reusability:** Allows you to reuse configurations across different environments.

---

## What is Infrastructure as Code (IaC)?

Infrastructure as Code (IaC) is the practice of managing and provisioning IT infrastructure using configuration files instead of manually creating and configuring resources.

For example, you can define cloud resources such as servers, databases, and networks in code.

IaC makes infrastructure easier to manage, update, and reproduce.

### Main Approaches to IaC

There are two main approaches to managing infrastructure.

**1. Declarative Approach (What you want)**

In the declarative approach, you describe the desired final state of your infrastructure.

The tool checks the current state and determines what changes are needed to reach the desired state.

Terraform follows the declarative approach.

**2. Imperative Approach (How to do it)**

In the imperative approach, you define the exact steps or commands needed to create and manage infrastructure.

You tell the tool how to perform each operation.

### Benefits of IaC

- **Consistency:** Helps maintain the same infrastructure configuration across environments.
- **Version Control:** Infrastructure changes can be tracked using Git.
- **Automation:** Reduces manual work.
- **Reusability:** Configurations can be reused when creating new environments.
- **Faster Recovery:** Infrastructure can be recreated using existing configuration files.

---

## What is HCL?

HCL stands for **HashiCorp Configuration Language**.

It is the configuration language used to write Terraform configuration files.

HCL is designed to be easy for humans to read and write.

Terraform configuration files usually use the `.tf` file extension.

### Basic HCL Structure

HCL uses blocks, arguments, and expressions to define configurations.

**Example:**

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "my-example-bucket"
}
```

### Understanding the Example

- `resource`: Defines a resource that Terraform should manage.
- `aws_s3_bucket`: Specifies the resource type. In this example, it represents an AWS S3 bucket.
- `example`: The local name used to identify this resource inside the Terraform configuration.
- `bucket`: An argument that defines the S3 bucket name.
- `"my-example-bucket"`: The value assigned to the bucket argument.

This configuration tells Terraform that an AWS S3 bucket with the specified name should exist.

---

## How Terraform Works

Terraform follows a process to compare your configuration with the current infrastructure and determine what changes are required.

The main steps are:

**1. Write Configuration**

You write Terraform configuration files using HCL.

These files describe the infrastructure you want to create and manage.

**2. Initialize Terraform**

You run `terraform init` to initialize the working directory.

Terraform downloads the required providers and prepares the environment.

**3. Create an Execution Plan**

You run `terraform plan` to check what changes Terraform needs to make.

Terraform compares your configuration with the current infrastructure and its state information.

**4. Apply Changes**

You run `terraform apply` to execute the planned changes.

Terraform communicates with the cloud provider through its provider plugin and creates, updates, or deletes resources as required.

**5. Track Infrastructure State**

Terraform uses a state file to keep track of the resources it manages.

The state file helps Terraform understand the relationship between your configuration and the actual infrastructure.

### Terraform Workflow

```text
Write Configuration
        |
        v
terraform init
        |
        v
terraform plan
        |
        v
terraform apply
        |
        v
Infrastructure Created or Updated
        |
        v
Terraform State Updated
```

---

## Summary

In this section, we covered the fundamental concepts of Terraform.

- Terraform is an Infrastructure as Code tool.
- IaC allows you to manage infrastructure using configuration files.
- Terraform uses a declarative approach.
- HCL is the language used to write Terraform configurations.
- Terraform uses providers to communicate with infrastructure platforms.
- Terraform follows a workflow to create and manage infrastructure.

These concepts provide the foundation for understanding Terraform configuration files and commands in the next section.
