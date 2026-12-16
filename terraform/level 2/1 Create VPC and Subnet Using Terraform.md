```
To ensure proper resource provisioning order, the DevOps team wants to explicitly define the dependency between an AWS VPC and a Subnet. The objective is to create a VPC and then a Subnet that explicitly depends on it using Terraform's `depends_on` argument.

Please complete the following tasks:

1. Create a VPC named `nautilus-vpc`.
    
2. Create a Subnet named `nautilus-subnet`.
    
3. Ensure the Subnet uses the `depends_on` argument to explicitly depend on the VPC resource.
    
4. Create the `main.tf` file (do not create a separate `.tf` file) to provision a VPC and Subnet.
    
5. Use `variables.tf`, define the following variables:
    
    - `KKE_VPC_NAME` for the VPC name.
    - `KKE_SUBNET_NAME` for the Subnet name.
6. Use `terraform.tfvars` to input the names of the VPC and subnet.
    
7. In `outputs.tf`, output the following:
    
    - `kke_vpc_name`: The name of the VPC.
    - `kke_subnet_name`: The name of the Subnet.

  

**Notes:**

1. The Terraform working directory is `/home/bob/terraform`.
    
2. Right-click under the `EXPLORER` section in `VS Code` and select `Open in Integrated Terminal` to launch the terminal.
    
3. Before submitting the task, ensure that `terraform plan` returns `No changes. Your infrastructure matches the configuration.`
```
# Inicializar proyecto
```bash
terraform init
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
# Crear main.tf
```bash
vi main.tf
```

```bash
# Crear VPC
resource "aws_vpc" "main" {
  cidr_block       = "10.0.0.0/16"

  tags = {
    Name = "${var.KKE_VPC_NAME}"
  }
}

# Crear Subnet
resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"

  tags = {
    Name = "${var.KKE_SUBNET_NAME}"
  }
  
  depends_on = [ 
    aws_vpc.main
  ]
}
```
# Crear variable.tf
```bash
vi variables.tf
```

```bash
variable "KKE_VPC_NAME" {
  description = "Nombre de la VPC de prueba"
  type        = string
  default     = "devops-vpc"
}

variable "KKE_SUBNET_NAME" {
  description = "Nombre de la Subnet de prueba"
  type        = string
  default     = "devops-subnet"
}
```
# Crear terraform.tfvars
```bash
vi terraform.tfvars
```

```bash
KKE_VPC_NAME    = "datacenter-vpc"
KKE_SUBNET_NAME = "datacenter-subnet"
```
# Crear output.tf
```bash
vi outputs.tf
```

```bash
output "kke_vpc_name" {
  description = "Nombre de la Vpc de prueba"
  value       = aws_vpc.main.tags.Name
}

output "kke_subnet_name" {
  description = "Nombre de la Subnet de prueba"
  value       = aws_subnet.main.tags.Name
}
```
# Validar
```bash
terraform validate
terraform fmt
```
# Crear plan y ejecutar plan
```bash
terraform plan
terraform apply
```
#### Opcional
```bash
terraform plan --out main-plan.tfplan
terraform apply main-plan.tfplan
```
# Destruir despliegue
```bash
terraform destroy
```
#### Opcional
```bash
terraform plan -destroy --out main-destroy.tfdestroy
terraform apply main-destroy.tfdestroy
```
# Verificar
```bash
aws ec2 describe-vpcs \
  --filters Name=tag:Name,Values="datacenter-vpc" \
  --query "Vpcs[].{CIDR:CidrBlockAssociationSet[].CidrBlock,Nombre:Tags[?Key=='Name'].Value | [0],ID:VpcId,Estado:State }" \
  --region "us-east-1" \
  --output table
```

```bash
aws ec2 describe-subnets \
  --filters Name=tag:Name,Values="datacenter-subnet" \
  --query "Subnets[].{Nombre:Tags[?Key=='Name'].Value | [0],Estado:State,VpcID:VpcId,CIDR:CidrBlock,ID:SubnetId}" \
  --region "us-east-1" \
  --output table
```
