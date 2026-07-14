
---

## 🛰️ AWS Transit Gateway Hub‑and‑Spoke (Terraform IaC)

This example demonstrates a **hub‑and‑spoke AWS network architecture** using **Transit Gateway (TGW)**.  
The TGW acts as the **hub**, and multiple VPCs connect as **spokes**, enabling scalable multi‑VPC routing.

### 🔧 What This Code Shows
- Transit Gateway creation  
- Two VPCs (Hub + Spoke)  
- Subnets  
- Route tables  
- TGW attachments  
- TGW routing  
- Clean, production‑grade IaC structure  

---

### 🚀 **Terraform Code — Transit Gateway Hub‑and‑Spoke**

```hcl
###############################################################
# 🛰️ AWS TRANSIT GATEWAY — HUB & SPOKE ARCHITECTURE (Terraform)
###############################################################

provider "aws" {
  region = "us-east-1"
}

###############################################
# 🌐 HUB VPC (10.0.0.0/16)
###############################################
resource "aws_vpc" "hub" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "hub-vpc"
  }
}

resource "aws_subnet" "hub_subnet" {
  vpc_id            = aws_vpc.hub.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "us-east-1a"

  tags = {
    Name = "hub-subnet-a"
  }
}

###############################################
# 🌐 SPOKE VPC (10.1.0.0/16)
###############################################
resource "aws_vpc" "spoke" {
  cidr_block           = "10.1.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "spoke-vpc"
  }
}

resource "aws_subnet" "spoke_subnet" {
  vpc_id            = aws_vpc.spoke.id
  cidr_block        = "10.1.1.0/24"
  availability_zone = "us-east-1a"

  tags = {
    Name = "spoke-subnet-a"
  }
}

###############################################
# 🛰️ TRANSIT GATEWAY (TGW)
###############################################
resource "aws_ec2_transit_gateway" "tgw" {
  description = "Hub-and-Spoke Transit Gateway"

  tags = {
    Name = "main-tgw"
  }
}

###############################################
# 🔗 TGW ATTACHMENTS (Hub + Spoke)
###############################################
resource "aws_ec2_transit_gateway_vpc_attachment" "hub_attach" {
  transit_gateway_id = aws_ec2_transit_gateway.tgw.id
  vpc_id             = aws_vpc.hub.id
  subnet_ids         = [aws_subnet.hub_subnet.id]

  tags = {
    Name = "hub-attachment"
  }
}

resource "aws_ec2_transit_gateway_vpc_attachment" "spoke_attach" {
  transit_gateway_id = aws_ec2_transit_gateway.tgw.id
  vpc_id             = aws_vpc.spoke.id
  subnet_ids         = [aws_subnet.spoke_subnet.id]

  tags = {
    Name = "spoke-attachment"
  }
}

###############################################
# 🛣 TGW ROUTE TABLE
###############################################
resource "aws_ec2_transit_gateway_route_table" "tgw_rt" {
  transit_gateway_id = aws_ec2_transit_gateway.tgw.id

  tags = {
    Name = "tgw-route-table"
  }
}

###############################################
# 🔁 TGW ROUTE TABLE ASSOCIATIONS
###############################################
resource "aws_ec2_transit_gateway_route_table_association" "hub_assoc" {
  transit_gateway_attachment_id = aws_ec2_transit_gateway_vpc_attachment.hub_attach.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.tgw_rt.id
}

resource "aws_ec2_transit_gateway_route_table_association" "spoke_assoc" {
  transit_gateway_attachment_id = aws_ec2_transit_gateway_vpc_attachment.spoke_attach.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.tgw_rt.id
}

###############################################
# ➡️ TGW ROUTES (Hub ↔ Spoke)
###############################################
resource "aws_ec2_transit_gateway_route" "hub_to_spoke" {
  destination_cidr_block         = aws_vpc.spoke.cidr_block
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.tgw_rt.id
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.spoke_attach.id
}

resource "aws_ec2_transit_gateway_route" "spoke_to_hub" {
  destination_cidr_block         = aws_vpc.hub.cidr_block
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.tgw_rt.id
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.hub_attach.id
}
