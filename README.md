# AWS CloudFormation Stack: VPC, EC2 Web Server, and RDS MySQL

## Overview
This CloudFormation template (`template.yaml`) provisions a complete networking, compute, and relational database environment in AWS:
- **Parameters:** `KeyName`, `DBPassword` (`NoEcho: true`), `InstanceType`, `DBInstanceClass`, `DBName`, `DBUsername`, and SSM-resolved Amazon Linux 2023 AMI ID.
- **Networking:** Custom VPC (`10.0.0.0/16`), Internet Gateway, two public subnets across Availability Zones, public route table, and security groups for HTTP/SSH (`80`, `22`) and MySQL (`3306`).
- **Compute:** EC2 instance running Apache (`httpd`) installed automatically via `UserData`.
- **Database:** Amazon RDS MySQL 8.0 instance attached to the same VPC via a `DBSubnetGroup` and `DatabaseSecurityGroup`.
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
    ParameterKey=InstanceType,ParameterValue=t3.micro
