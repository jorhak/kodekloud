```
To test resilience and recreation behavior in Terraform, the DevOps team needs to demonstrate the use of the `-replace` option to forcefully recreate an EC2 instance without changing its configuration. Please complete the following tasks:

1. Use the Terraform CLI `-replace` option to destroy and recreate the EC2 instance `nautilus-ec2`, even though the configuration remains unchanged.
    
2. Ensure that the instance is recreated successfully.
    

  

**Notes:**

1. The new instance created using the `-replace` option should have a different `instance ID` than the previously provisioned instance.
    
2. The Terraform working directory is `/home/bob/terraform`.
    
3. Right-click under the `EXPLORER` section in `VS Code` and select `Open in Integrated Terminal` to launch the terminal.
    
4. Before submitting the task, ensure that `terraform plan` returns `No changes. Your infrastructure matches the configuration.`
```
# provider.tf
```bash
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
      version = "5.91.0"
    }
  }
}

provider "aws" {
  region                      = "us-east-1"
  skip_credentials_validation = true
  skip_requesting_account_id  = true
  s3_use_path_style = true

endpoints {
    ec2            = "http://aws:4566"
    apigateway     = "http://aws:4566"
    cloudformation = "http://aws:4566"
    cloudwatch     = "http://aws:4566"
    dynamodb       = "http://aws:4566"
    es             = "http://aws:4566"
    firehose       = "http://aws:4566"
    iam            = "http://aws:4566"
    kinesis        = "http://aws:4566"
    lambda         = "http://aws:4566"
    route53        = "http://aws:4566"
    redshift       = "http://aws:4566"
    s3             = "http://aws:4566"
    secretsmanager = "http://aws:4566"
    ses            = "http://aws:4566"
    sns            = "http://aws:4566"
    sqs            = "http://aws:4566"
    ssm            = "http://aws:4566"
    stepfunctions  = "http://aws:4566"
    sts            = "http://aws:4566"
    rds            = "http://aws:4566"
  }
}
```
# variables.tf
```bash
variable "ami_id" {
  description = "AMI ID to use"
  type        = string
}

variable "instance_type" {
  description = "Instance type"
  type        = string
  default     = "t2.micro"
}

variable "instance_name" {
  description = "EC2 instance name"
  type        = string
}
```
# terraform.tfvars
```bash
ami_id         = "ami-0c55b159cbfafe1f0"
instance_name  = "devops-ec2"
```
# outputs.tf
```bash
output "instance_id" {
  value = aws_instance.web_server.id
}
```
# main.tf
```bash
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = var.instance_name
  }
}
```
## Validar instancia
```bash
aws ec2 describe-instances \
  --filters Name=tag:Name,Values="devops-ec2" \
  --query "Reservations[].Instances[].{IdVpc:VpcId,IdSubnet:SubnetId,IpPrivate:PrivateIpAddress,IpPublca:PublicIpAddress,Nombre:Tags[?Key=='Name'].Value | [0],Estado:State.Name,Tipo:InstanceType,Id:InstanceId}" \
  --region "us-east-1" \
  --output table
```
Output
```bash
-------------------------------------------
|            DescribeInstances            |
+------------+----------------------------+
|  Estado    |  running                   |
|  Id        |  i-1d5fef7a3aafc8471       |
|  IdSubnet  |  subnet-76a2b4b738805a46a  |
|  IdVpc     |  vpc-8dbf32461221f12a1     |
|  IpPrivate |  10.60.202.5               |
|  IpPublca  |  54.214.246.112            |
|  Nombre    |  devops-ec2                |
|  Tipo      |  t2.micro                  |
+------------+----------------------------+
```
# Reemplazar
```bash
terraform apply -replace="aws_instance.web_server"
```
# Verificar
Volvemos a ejecutar **Validar Instancia** y luego ejecutamos
```bash
terraform apply
```
Output
```bash
aws_instance.web_server: Refreshing state... [id=i-390bdc0473928deed]

No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure against your configuration and found no differences, so no
changes are needed.

Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

Outputs:

instance_id = "i-390bdc0473928deed"
```