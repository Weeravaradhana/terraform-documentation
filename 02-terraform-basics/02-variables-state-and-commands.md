# Terraform Variables, State and Commands

This document explains how to pass values into Terraform, retrieve useful information, understand Terraform state, and manage infrastructure using Terraform commands.

## 6. Input Variables

### Why Do We Need Variables?

Imagine creating an AWS resource with a hardcoded value:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

If you want to deploy the same infrastructure in another AWS region, you need to edit the configuration file.

This becomes difficult when the same value is used in multiple places.

**Input variables solve this problem by allowing us to provide values without changing the main configuration.**

### What Are Input Variables?

Input variables are values passed into Terraform configuration.

They help make configurations reusable and flexible.

### Example

First, define a variable in `variables.tf`:

```hcl
variable "aws_region" {
  description = "AWS region where resources will be created"
  type        = string
  default     = "us-east-1"
}
```

Then, use the variable in `main.tf`:

```hcl
provider "aws" {
  region = var.aws_region
}
```

### Explanation

| Configuration | Purpose |
|---|---|
| `variable` | Declares an input variable |
| `"aws_region"` | Variable name |
| `description` | Explains the variable |
| `type` | Defines the expected data type |
| `default` | Provides a fallback value |
| `var.aws_region` | References the variable value |

Terraform uses `var.variable_name` to access an input variable.

### Where Can We Provide Variable Values?

Terraform supports several ways to provide variable values.

For example, we can use a `terraform.tfvars` file:

```hcl
aws_region = "ap-south-1"
```

Terraform automatically loads a file named `terraform.tfvars`.

We can also provide a value directly through the command line:

```bash
terraform plan -var="aws_region=ap-south-1"
```

This allows us to use different values without modifying the main configuration files.

---

## 7. Output Values

### Why Do We Need Outputs?

After creating an AWS resource, we may need information about that resource.

For example:

- What is the S3 bucket name?
- What is the EC2 instance public IP?
- What is the database endpoint?

Instead of searching through resource details manually, Terraform outputs allow us to display useful information.

### What Are Output Values?

Output values expose selected information from Terraform configuration.

They are commonly used to retrieve important details after infrastructure is created.

### Example

Assume we have an S3 bucket resource:

```hcl
resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-unique-app-bucket-name"
}
```

We can define an output in `outputs.tf`:

```hcl
output "bucket_name" {
  description = "Name of the S3 bucket"
  value       = aws_s3_bucket.app_bucket.bucket
}
```

### Explanation

| Configuration | Purpose |
|---|---|
| `output` | Declares an output value |
| `"bucket_name"` | Output name |
| `description` | Explains the output |
| `value` | Defines the information to expose |
| `aws_s3_bucket.app_bucket.bucket` | Reads the bucket name from the resource |

After applying the configuration, we can retrieve the output:

```bash
terraform output
```

To retrieve one specific output:

```bash
terraform output bucket_name
```

### Input Variables vs Output Values

These two concepts work in opposite directions.

- **Input Variables:** Pass values into Terraform.
- **Output Values:** Expose useful information from Terraform.

```text
Input Variable
      |
      v
Terraform Configuration
      |
      v
AWS Resource
      |
      v
Output Value
```

---

## 8. Terraform State

### Why Does Terraform Need State?

Imagine creating an EC2 instance using Terraform.

Terraform creates the instance in AWS, but how does Terraform remember which AWS instance was created by which resource block in the configuration?

Terraform needs a way to track the infrastructure it manages.

**Terraform State solves this problem.**

### What Is Terraform State?

Terraform State is information maintained by Terraform to keep track of managed infrastructure.

It records information such as:

- Terraform resource addresses.
- The relationship between Terraform resources and real infrastructure objects.
- Resource attributes and metadata.

By default, Terraform stores this information in a local file named:

```text
terraform.tfstate
```

### Example

Consider this resource:

```hcl
resource "aws_s3_bucket" "app_bucket" {
  bucket = "my-unique-app-bucket-name"
}
```

Terraform identifies this resource using:

```text
aws_s3_bucket.app_bucket
```

After creating the bucket, Terraform records information about the real AWS bucket in its state.

This helps Terraform understand which real AWS resource belongs to this configuration block.

### How Does Terraform Use State?

During a normal planning operation, Terraform uses:

1. The current configuration files.
2. The existing Terraform state.
3. Information retrieved from the infrastructure provider.

Terraform uses this information to determine what changes are required.

```text
Terraform Configuration
          |
          v
     Terraform
          ^
          |
    Terraform State
          |
          v
      AWS Provider
          |
          v
    AWS Infrastructure
```

### Important Notes About State

- Terraform State is not the actual AWS infrastructure.
- It is information Terraform uses to track managed infrastructure.
- State files may contain sensitive information.
- Do not manually edit Terraform State files.
- Do not commit local state files to GitHub.

Add the following entries to `.gitignore`:

```gitignore
*.tfstate
*.tfstate.*
```

For team environments, Terraform can also store state remotely using a remote backend.

---

## 9. Terraform Commands

Terraform provides commands to initialize configurations, check files, preview changes, and manage infrastructure.

### Common Terraform Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the working directory and downloads required providers and modules |
| `terraform fmt` | Formats Terraform configuration files |
| `terraform validate` | Checks whether the configuration is syntactically valid and internally consistent |
| `terraform plan` | Previews the infrastructure changes Terraform intends to make |
| `terraform apply` | Applies the planned changes |
| `terraform destroy` | Destroys infrastructure managed by the current Terraform configuration and state |
| `terraform output` | Displays output values |
| `terraform show` | Displays the current state or a saved plan |
| `terraform state list` | Lists resource addresses recorded in the state |

### Grouping Commands by Purpose

**1. Setup**

```bash
terraform init
```

Initializes the Terraform working directory.

**2. Code Quality**

```bash
terraform fmt
terraform validate
```

Formats configuration files and checks their validity.

**3. Preview Changes**

```bash
terraform plan
```

Shows the changes Terraform intends to make without applying them.

**4. Infrastructure Management**

```bash
terraform apply
terraform destroy
```

Creates, updates, or removes managed infrastructure.

**5. Information**

```bash
terraform output
terraform show
terraform state list
```

Displays outputs and information about the infrastructure tracked by Terraform.

---

## 10. Terraform Plan, Apply and Destroy

These three commands are important when managing infrastructure with Terraform.

### Terraform Plan

**Why do we need it?**

Before changing infrastructure, we should understand what Terraform intends to do.

The `terraform plan` command previews the proposed changes.

```bash
terraform plan
```

Example plan symbols:

| Symbol | Meaning |
|---|---|
| `+` | Create a resource |
| `~` | Update a resource in-place |
| `-` | Destroy a resource |
| `-/+` | Destroy and recreate a resource |

**Important:** `terraform plan` does not apply the changes. It only previews them.

### Terraform Apply

**What does it do?**

The `terraform apply` command executes the infrastructure changes.

```bash
terraform apply
```

Terraform normally displays the proposed plan and asks for confirmation before making changes.

After approval, Terraform communicates with the provider to create, update, or delete the required infrastructure.

It also updates the Terraform state to reflect the result.

### Terraform Destroy

**What does it do?**

The `terraform destroy` command removes infrastructure managed by the current Terraform configuration and state.

```bash
terraform destroy
```

Terraform displays the resources it intends to destroy and normally asks for confirmation.

**Important:** This command can permanently delete real infrastructure and its data. Always review the destruction plan before confirming.

### Understanding the Workflow

```text
Write Terraform Configuration
             |
             v
       terraform init
             |
             v
       terraform fmt
             |
             v
      terraform validate
             |
             v
       terraform plan
             |
             v
      Review the Changes
             |
             v
       terraform apply
             |
             v
    Infrastructure Created
             |
             v
      terraform destroy
             |
             v
    Infrastructure Removed
```

---

## Summary

In this document, we covered:

| Concept | What We Learned |
|---|---|
| Input Variables | How to pass values into Terraform configurations |
| Output Values | How to retrieve useful information from resources |
| Terraform State | How Terraform tracks managed infrastructure |
| Terraform Commands | Commands used to initialize, validate, and manage configurations |
| Plan, Apply and Destroy | How to preview, apply, and remove infrastructure changes |

These concepts are essential for working with Terraform and managing AWS infrastructure through Infrastructure as Code.
