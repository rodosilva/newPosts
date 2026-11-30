+++
date = '2026-11-22T19:49:45-05:00'
title = 'Terraform Profesional'
+++

## JOURNEY WITH TERRAFORM

### Set Up

```bash
export AWS_ACCESS_KEY_ID=<value you copied>
export AWS_SECRET_ACCESS_KEY=<value you copied>
```

```yaml
# terraform.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

# Configure the AWS Provider
provider "aws" {
  region = "us-east-1"
}
```

```bash
# providers.tf
# Configure the AWS Provider
provider "aws" {
  region = var.aws_region
}
```
You use the required_providers block to tell `Terraform` which providers you intend to

- eu-central-1 for Frankfurt 
- eu-west-1 for Ireland 
- us-east-1 for North Virginia 
- us-west-1 for North California

```yaml
# variables.tf
variable "aws_region" {
  type        = string
  description = "AWS region name"
  default     = "eu-west-1"
}

variable "vpc_cidr_block" {
  type        = string
  description = "CIDR block for the VPC network"
  default     = "10.0.0.0/16"
}
```

![](Pasted%20image%2020261122204722.png)

```yaml
# main.tf
resource "aws_vpc" "this" {
  cidr_block = var.vpc_cidr_block

  tags = {
    Name = "vpc-${var.aws_region}"
  }
}

resource "aws_subnet" "first" {
  vpc_id     = aws_vpc.this.id
  cidr_block = cidrsubnet(var.vpc_cidr_block, 8,1)
  availability_zone = data.aws_availability_zones.all.names[0]

  tags = {
    Name = "snet-${data.aws_availability_zones.all.names[0]}"
  }
```

How do you know how many availability zones are available in the AWS region you are using?
```yaml
data "aws_availability_zones" "all" {
  state = "available"
```

You would like to make sure that the subnet CIDR block is part of the VPC CIDR
```yaml
resource "aws_subnet" "first" {
  vpc_id            = aws_vpc.this.id
  cidr_block        = cidrsubnet(var.vpc_cidr_block, 8,1)
}
```
The value of **cidrsubnet(var.vpc_cidr_block, 8, 1)** will evaluate to 10.0.1.0/24 if the AWS VPC CIDR block has its default value of 10.0.0.0/16

**NOTE:** [Built-in Functions](https://developer.hashicorp.com/terraform/language/functions)

There are two options for loops: the **count** and the **for_each** meta argument. In this particular scenario it is easier to use the count meta argument because we just want to create one subnet per availability zone.

```yaml
resource "aws_subnet" "all" {
  count = length(data.aws_availability_zones.all.names)
  
  vpc_id            = aws_vpc.this.id
  cidr_block        = cidrsubnet(var.vpc_cidr_block, 8,count.index+1)
  availability_zone = data.aws_availability_zones.all.names[count.index]

  tags = {
    Name = "snet-${data.aws_availability_zones.all.names[count.index]}"
  }
```

```yaml
# Outputs.tf
output "aws_vpc_id" {
  description = "ID of the AWS VPC"
  value       = aws_vpc.this.id
}

output "aws_subnet_ids" {
  description = "IDs of all subnets in the VPC"
  value       = aws_subnet.all[*].id
}
```
You have used a splat expression `[*]` to reference all the subnets, and then selected the id attribute from each subnet.

- `terraform init`: This command downloads the providers you have specified in `terraform.tf`
- `terraform plan -out="actions.tfplan"`
- `terraform apply "actions.tfplan"`

### HCP Terraform

**Workflows***
- The version control workflow requires that the Terraform configuration is placed in a Git repository and that you connect this repository to HCP Terraform.
- The CLI-driven workflow allows you to run Terraform from anywhere where you have the CLI (e.g. your laptop or a CI/CD pipeline), but you can utilize HCP Terraform for state storage and other features.
- The API-driven workflow is similar to the CLI-driven workflow but does not require the use of the CLI, you use the API directly instead.

Workspaces in HCP Terraform are part of a project, and projects are part of an organization.
The state file is named `terraform.tfstate` by default.

Normally, you would initiate a state migration between two different backends with the command `terraform init -migrate-state`, however, HCP Terraform is a bit of a special case. You just run a regular terraform init and follow the prompts

you are certain that there are no changes to your infrastructure so you take a shortcut by issuing `terraform apply -auto-approve`

Specify that this should be an environment variable, give the variable the name `AWS_ACCESS_KEY_ID`, copy the value of the access key ID you saved from AWS earlier, mark the variable as sensitive and give the variable a description. Finally, click on Add variable.
Repeat the process for an environment variable named `AWS_SECRET_ACCESS_KEY` with the value of the secret access key.

`terraform destroy` is an alias for `terraform apply -destroy`, but you appreciate the clarity of the terraform destroy command.

## BASICS OF THE HASHICORP CONFIGURATION LANGUAGE

**HCL** consists of two primary constructs, **arguments** and **blocks**

### Arguments, Values and Expressions
- Argument: Is the assignment of a `value` to a named entity
```yaml
name = "value"
```

Values such as "one", 2, ["three", "four", "five"] are called literal values.
Values can also be expressions. An expression is something that in the end evaluates to a literal value
```yaml
exp1 = min(1,2,3,6,3,0,9)
exp2 = var.do_it ? "I did it" : "I did not do it"
exp3 = [for name in var.names : lower(name)]
exp4 =
```

### Blocks
A block is a piece of code with a type and zero or more labels. A block can contain arguments or other blocks (nested blocks).

A block containing a nested block looks like this:
```yaml
terraform {
  # a nested block
  required_providers {  
    # an argument with a complex value (an object)
    aws = {       
      source = "hashicorp/aws"
    }
  }
}
```

### Functions
Functions will always be used in expressions for a value.
Example
```yaml
name = join("-", ["foo", "bar",
```

### Terraform Specific BLocks
- Resource block: Infrastructure resources we want to
- data source block: these are existing resources you want to read attributes from
- Variable block: Input to our terraform configuration
- Output block: Outputs form our Terraform configuration
- Terraform block: Configure the required Terraform binary
- Provider block: Configure a given provider that we are using
- Module block: Reusable piece
- Locals block: Create local values


