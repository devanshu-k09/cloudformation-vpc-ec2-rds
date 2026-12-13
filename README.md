# AWS CloudFormation Stack: VPC, EC2 Web Server, and RDS MySQL

## Overview
This CloudFormation template (`template.yaml`) provisions a complete networking, compute, and relational database environment in AWS:
- **Parameters:** `KeyName`, `DBPassword` (`NoEcho: true`), `InstanceType`, `DBInstanceClass`, `DBName`, `DBUsername`, `VpcCidr`, `PublicSubnet1Cidr`, `PublicSubnet2Cidr`, and SSM-resolved Amazon Linux 2023 AMI ID.
- **Networking:** Parameterized VPC (`10.0.0.0/16`), Internet Gateway, two public subnets across Availability Zones (`10.0.1.0/24`, `10.0.2.0/24`), public route table, `WebServerSecurityGroup` (ports `80` and `22`), and `DatabaseSecurityGroup` (port `3306` restricted to `WebServerSecurityGroup`).
- **Compute:** `WebServer` EC2 instance running Apache (`httpd`) installed and started via `UserData`.
- **Database:** `DBSubnetGroup` and `MySQLDatabase` (RDS MySQL 8.0) attached to the same VPC using `DBInstanceClass`, `DBName`, `DBUsername`, and `DBPassword`.
- **Outputs:** Exports `WebServerPublicDNS`, `WebServerURL`, and `RDSEndpoint`.

## Deploy via AWS CLI
```bash
aws cloudformation create-stack \
  --stack-name vpc-ec2-rds-stack \
  --template-body file://template.yaml \
  --region ap-south-1 \
  --parameters \
    ParameterKey=KeyName,ParameterValue=YOUR_KEY_PAIR_NAME \
    ParameterKey=DBPassword,ParameterValue=YOUR_STRONG_PASSWORD \
    ParameterKey=InstanceType,ParameterValue=t3.micro \
    ParameterKey=DBInstanceClass,ParameterValue=db.t3.micro \
    ParameterKey=DBUsername,ParameterValue=admin \
    ParameterKey=DBName,ParameterValue=appdb
