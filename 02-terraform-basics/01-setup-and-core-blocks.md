# Terraform Basics: Setup and Core Blocks

This guide introduces the basic building blocks of Terraform. It covers how to install Terraform, organize configuration files, configure providers, and define infrastructure resources.

## Topics Covered

1. [Terraform Installation](#1-terraform-installation)
2. [Terraform Configuration Files](#2-terraform-configuration-files)
3. [Terraform Blocks](#3-terraform-blocks)
4. [Providers](#4-providers)
5. [Resources](#5-resources)

---

## 1. Terraform Installation

Before writing Terraform configurations, you need to install Terraform on your computer.

Terraform is available for different operating systems. You can install it using a package manager or download it from the official HashiCorp website.

### Install Terraform on Ubuntu/Debian

Follow these steps to install Terraform using the official HashiCorp APT repository.

**Step 1: Install required packages**

These packages are needed to add the HashiCorp repository and verify its packages.

```bash
sudo apt-get update

sudo apt-get install -y \
  gnupg \
  software-properties-common \
  wget \
  lsb-release \
  ca-certificates
```

**Step 2: Add the HashiCorp GPG key**

The GPG key allows your system to verify packages from the HashiCorp repository.

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | \
  gpg --dearmor | \
  sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```

**Step 3: Add the HashiCorp repository**

This adds the official HashiCorp package repository to your system.

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list
```

**Step 4: Install Terraform**

Update the package list and install Terraform.

```bash
sudo apt-get update

sudo apt-get install terraform
```

### Verify Installation

After installation, check whether Terraform is available.

```bash
terraform -version
```

If the installation is successful, the command displays the installed Terraform version.

---

## 2. Terraform Configuration Files

Now that Terraform is installed, the next step is to understand where Terraform configurations are written and how they are organized.

Terraform configurations are written using HCL and usually saved in files with the `.tf` extension.

Terraform reads all top-level `.tf` and `.tf.json` configuration files in the current working directory and treats them as one configuration.

This means you do not need to write everything in a single file. You can split your configuration into multiple files to make it easier to read and maintain.

### Common File Structure

A simple Terraform project may use the following structure:

```text
terraform-project/
├── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

Each file has a specific purpose:

| File | Purpose |
|---|---|
| `providers.tf` | Contains Terraform settings and provider configurations. |
| `main.tf` | Contains the main infrastructure resources. |
| `variables.tf` | Defines input variables. |
| `outputs.tf` | Defines output values. |
| `terraform.tfvars` | Provides values for input variables. |

**Important:** These filenames are common naming conventions, not strict Terraform requirements. You can use different filenames if needed.

Terraform processes the configuration files together regardless of how you split them.

---

## 3. Terraform Blocks

Terraform uses blocks to define different parts of an infrastructure configuration.

Each block has a specific purpose. For example, one block can configure Terraform itself, while another can define an AWS resource.

### Basic Block Structure

A typical Terraform block looks like this:

```hcl
block_type "label" {
  argument = "value"
}
```

- `block_type`: Defines the type of block.
- `label`: Identifies the block. The number of labels depends on the block type.
- `argument`: Defines a configuration setting.

### Common Terraform Blocks

| Block | Purpose |
|---|---|
| `terraform` | Configures Terraform settings and requirements. |
| `provider` | Configures a provider. |
| `resource` | Defines infrastructure resources. |
| `variable` | Defines input variables. |
| `output` | Defines output values. |
| `data` | Reads information about existing resources. |
| `module` | Groups and reuses Terraform configurations. |

### The Terraform Block

The `terraform` block is used to configure Terraform itself.

For example, you can use it to specify the required Terraform version and provider dependencies.

**Example:**

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

**Understanding the configuration:**

- `required_version`: Specifies which Terraform versions are compatible with the configuration.
- `required_providers`: Lists the providers required by the configuration.
- `aws`: The local name used for the AWS provider.
- `source`: Identifies the provider's source address.
- `version`: Defines the acceptable provider version range.

When you run `terraform init`, Terraform uses these requirements to download the necessary provider plugins.

**Important:** The `terraform` block only defines Terraform settings. It does not create AWS resources.

---

## 4. Providers

Terraform needs a way to communicate with cloud platforms and external services.

This is where providers come in.

A **provider** is a plugin that allows Terraform to communicate with a specific platform or service.

For example:

- AWS provider communicates with Amazon Web Services.
- Azure provider communicates with Microsoft Azure.
- Google Cloud provider communicates with Google Cloud.

Providers also define which resource types and data sources Terraform can use.

### AWS Provider Example

The following configuration tells Terraform to use AWS and work with the `us-east-1` region.

```hcl
provider "aws" {
  region = "us-east-1"
}
```

**Understanding the configuration:**

- `provider`: Defines a provider configuration.
- `aws`: Specifies the AWS provider.
- `region`: Defines the AWS region used by this provider configuration.
- `us-east-1`: The selected AWS region.

### Provider Requirements vs Provider Configuration

These two blocks have different responsibilities.

**Provider requirement:**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

This tells Terraform which AWS provider to download and which versions are acceptable.

**Provider configuration:**

```hcl
provider "aws" {
  region = "us-east-1"
}
```

This configures the downloaded provider for use.

### AWS Authentication

Terraform needs valid AWS credentials to perform operations on AWS resources.

You can provide credentials using supported authentication methods such as:

- AWS CLI profiles
- Environment variables
- IAM roles

**Best Practice:** Never hardcode AWS access keys or secret keys inside Terraform configuration files.

---

## 5. Resources

After configuring a provider, you can define the infrastructure that Terraform should manage.

A **resource** is a Terraform block that describes an infrastructure object, such as an S3 bucket, EC2 instance, or DynamoDB table.

Each provider offers different resource types.

### AWS S3 Bucket Example

The following example defines an AWS S3 bucket.

```hcl
resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-unique-app-bucket-name"

  tags = {
    Name        = "App Bucket"
    Environment = "dev"
  }
}
```

This configuration tells Terraform that an S3 bucket with the specified settings should exist.

### Understanding the Resource Block

A resource block follows this structure:

```hcl
resource "RESOURCE_TYPE" "LOCAL_NAME" {
  argument = "value"
}
```

In the S3 example:

| Component | Value | Description |
|---|---|---|
| Block type | `resource` | Defines an infrastructure resource. |
| Resource type | `aws_s3_bucket` | Identifies the AWS S3 bucket resource. |
| Local name | `app_bucket` | Identifies the resource inside Terraform. |
| Argument | `bucket` | Defines the bucket name. |

### Resource Address

Terraform uses a resource address to identify a resource inside its configuration and state.

For the example above, the resource address is:

```text
aws_s3_bucket.app_bucket
```

You can use this address to reference the resource in other Terraform configurations.

For example:

```hcl
aws_s3_bucket.app_bucket.id
```

This expression accesses the ID attribute of the S3 bucket.

### Resource Tags

The example also includes tags:

```hcl
tags = {
  Name        = "App Bucket"
  Environment = "dev"
}
```

Tags are key-value pairs used to organize and identify AWS resources.

For example, the `Environment` tag helps identify resources that belong to the development environment.

**Note:** S3 bucket names must be globally unique within the AWS partition. The example name is a placeholder. You must choose an available bucket name before creating the resource.

---

## How These Blocks Work Together

The `terraform`, `provider`, and `resource` blocks have different responsibilities, but they work together to manage infrastructure.

The following diagram shows their basic relationship:

```text
        Terraform Configuration
                  |
                  v
          Terraform Block
          (Requirements)
                  |
                  v
           Provider Block
          (AWS Connection)
                  |
                  v
           Resource Block
          (S3 Bucket)
                  |
                  v
          AWS Infrastructure
```

- The `terraform` block defines the required Terraform version and provider dependencies.
- The `provider` block configures how Terraform communicates with AWS.
- The `resource` block describes the infrastructure Terraform should manage.

Together, these blocks form the foundation of a Terraform configuration.

---

## Summary

In this guide, we covered the first five Terraform basics topics.

- **Installation:** How to install and verify Terraform.
- **Configuration Files:** How Terraform files are organized and processed.
- **Terraform Blocks:** How blocks define different parts of a configuration.
- **Providers:** How Terraform communicates with external platforms.
- **Resources:** How Terraform defines infrastructure objects to manage.

These concepts provide the foundation for working with Terraform variables, outputs, state, and commands in the next guide.
