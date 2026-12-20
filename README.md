# terraform-aws-vpc-wrapper

Production-ready VPC wrapper around [terraform-aws-modules/vpc](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws) with opinionated defaults.

## Features

- Public and private subnets across multiple AZs
- Optional NAT Gateway (single or per-AZ)
- Public IP auto-assignment on public subnets
- DNS hostnames and support enabled
- Consistent tagging

## Usage

```hcl
module "vpc" {
  source  = "LAHNA1981/vpc-wrapper/aws"
  version = "1.0.0"

  name               = "my-app-dev"
  cidr               = "10.0.0.0/16"
  az_count           = 2
  enable_nat_gateway = false

  tags = {
    Environment = "dev"
    Project     = "my-app"
  }
}

Inputs
Name	           Description	                                   Type	  Default Required
name	            Name prefix for all resources	               string	n/a	   yes
cidr	            CIDR block for the VPC	                       string	n/a	   yes
az_count	        Number of availability zones	               number	2      no
enable_nat_gateway	Create NAT gateway for private subnet egress   bool	    false  no
tags	            Additional tags for all resources	           map(string)	{}	no


Outputs
Name	                Description
vpc_id	                  VPC ID
public_subnet_ids	    Public subnet IDs
private_subnet_ids	    Private subnet IDs
nat_gateway_ips	        NAT Gateway public IPs (empty if disabled)
