# Terraform AWS Infrastructure

## Overview
This Terraform configuration deploys a basic AWS infrastructure with:
- VPC
- IGW
- Public Subnets
- Private Subnets
- Database Subnets
- Public Route Tabels
- Private Route Tabels
- Database Route Tabels
- Public Route
- Elastic IP
- NAT gateway
- Private egress route through NAT
- Database egress route through NAT

---

## Resources
- **VPC**: Main virtual private cloud with DNS support  
- **Subnet**: Public subnet in the first availability zone  
- **Internet Gateway**: Enables internet connectivity  
- **EC2 Instance**: Ubuntu 20.04 (t2.micro)  
- **Key Pair**: SSH key for EC2 access  

---

## Prerequisites
- Terraform >= 1.0  
- AWS CLI configured  
- SSH public key file (`.pub`)  

---

## Usage

```bash
terraform init
terraform plan
terraform apply
```

---

## Variables

Define these in `terraform.tfvars`:

```hcl
aws_region = "us-east-1"
vpc_cidr   = "10.0.0.0/16"
subnet_cidr = "10.0.1.0/24"
```

---

## Outputs

```hcl
output "instance_public_ip" {
  value = aws_instance.my_instance.public_ip
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.public.id
}
```

## Architecture Diagram
![Architecture](roboshop.jpg)
