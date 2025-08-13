# Terraform Demo Project

## Overview

This project demonstrates provisioning a simple AWS environment using Terraform.

It includes:

-   VPC with a subnet
-   Security Group allowing SSH
-   EC2 instance running Ubuntu 22.04
-   S3 bucket

## Architecture

VPC → Subnet → EC2 Instance → Security Group → S3 Bucket (standalone)

## Setup Instructions

1. Clone the repo
2. Configure AWS credentials (via AWS CLI or environment variables)
3. Run Terraform commands:

```bash
terraform init
terraform plan
terraform apply
```

(Uses free-tier resources: t2.micro, small S3 bucket, single AZ subnet.)
