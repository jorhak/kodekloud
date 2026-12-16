```
The Nautilus DevOps team is expanding their AWS infrastructure and requires the setup of a private Virtual Private Cloud (VPC) along with a subnet. This VPC and subnet configuration will ensure that resources deployed within them remain isolated from external networks and can only communicate within the VPC. Additionally, the team needs to provision an EC2 instance under the newly created private VPC. This instance should be accessible only from within the VPC, allowing for secure communication and resource management within the AWS environment.

1. Create a VPC named `datacenter-priv-vpc` with the CIDR block `10.0.0.0/16`.
    
2. Create a subnet named `datacenter-priv-subnet` inside the VPC with the CIDR block `10.0.1.0/24` and `auto-assign` IP option must not be `enabled`.
    
3. Create an EC2 instance named `datacenter-priv-ec2` inside the subnet and instance type must be `t2.micro`.
    
4. Ensure the security group of the EC2 instance allows access only from within the VPC's CIDR block.
    
5. Create the `main.tf` file (do not create a separate `.tf` file) to provision the VPC, subnet and EC2 instance.
    
6. Use `variables.tf` file with the following variable names:
    
    - `KKE_VPC_CIDR` for the VPC CIDR block.
    - `KKE_SUBNET_CIDR` for the subnet CIDR block.
7. Use the `outputs.tf` file with the following variable names:
    
    - `KKE_vpc_name` for the name of the VPC.
    - `KKE_subnet_name` for the name of the subnet.
    - `KKE_ec2_private` for the name of the EC2 instance.

  

**Notes:**

1. The Terraform working directory is `/home/bob/terraform`.
    
2. Right-click under the `EXPLORER` section in `VS Code` and select `Open in Integrated Terminal` to launch the terminal.
    
3. Before submitting the task, ensure that `terraform plan` returns `No changes. Your infrastructure matches the configuration.`
```
Aqui podemos buscar las imagenes disponibles:
[AMI Amazon Machine Images](https://cloud-images.ubuntu.com/locator/ec2/)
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
  cidr_block       = "${var.KKE_VPC_CIDR}"

  tags = {
    Name = "${var.VPC_NAME}"
  }
}

# Crear Subnet
resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "${var.KKE_SUBNET_CIDR}"
  map_public_ip_on_launch = false
  availability_zone = "us-east-1a"
  
  tags = {
    Name = "${var.SUBNET_NAME}"
  }
  
  depends_on = [ 
    aws_vpc.main
  ]
}

# Crear Security Group
resource "aws_security_group" "permitir_red_interna" {
  name        = "permitir_trafico_vpc"
  description = "Perminte el acceso desde CIDR de la VPC"
  vpc_id      = aws_vpc.main.id
  
  tags = {
    Name = "${var.SG_NAME}"
  }
  
  ingress {
    description = "Permite trafico interno"
    from_port   = 0
    to_port     = 0
    protocol    = -1
    cidr_blocks = [aws_vpc.main.cidr_block]
  }
  
  egress {
    description = "Conexion internet"
    from_port   = 0
    to_port     = 0
    protocol    = -1
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Crear instancia EC2
resource "aws_instance" "instancia_ec2" {
  ami           = "ami-0bea84de378110048"
  instance_type = "t2.micro"
  subnet_id     = aws_subnet.main.id
  vpc_security_group_ids = [aws_security_group.permitir_red_interna.id]

  tags = {
    Name = "${var.INSTANCE_NAME}"
  }
}

```
# Crear variable.tf
```bash
cat << 'EOF' >> variables.tf
variable "KKE_VPC_CIDR" {
  description = "CIDR de VPC privada"
  type        = string
  default     = "10.0.0.0/16"
}

variable "KKE_SUBNET_CIDR" {
  description = "CIDR de SUBNET privada"
  type        = string
  default     = "10.0.1.0/24"
}

variable "VPC_NAME" {
  description = "Nombre de vpc"
  type        = string
  default     = "devops-priv-vpc"
}

variable "SUBNET_NAME" {
  description = "Nombre de subnet"
  type        = string
  default     = "devops-priv-subnet"
}

variable "SG_NAME" {
  description = "Nombre de security group"
  type        = string
  default     = "devops-sg"
}

variable "INSTANCE_NAME" {
  description = "Nombre de instancia"
  type        = string
  default     = "devops-instance"
}
EOF
```
# Crear terraform.tfvars

```bash
cat << 'EOF' >> terraform.tfvars
KKE_VPC_CIDR    = "10.0.0.0/16"
KKE_SUBNET_CIDR = "10.0.1.0/24"
INSTANCE_NAME   = "datacenter-priv-ec2"
VPC_NAME        = "datacenter-priv-vpc"
SUBNET_NAME     = "datacenter-priv-subnet"
SG_NAME         = "datacenter-sg"
EOF
```
# Crear outputs.tf
```bash
cat << 'EOF' >> outputs.tf
output "KKE_vpc_name" {
  description = "Nombre de Vpc privada"
  value       = aws_vpc.main.tags.Name
}

output "KKE_subnet_name" {
  description = "Nombre de Subnet privada"
  value       = aws_subnet.main.tags.Name
}

output "KKE_ec2_private" {
  description = "Nombre de EC2 privada"
  value       = aws_instance.instancia_ec2.tags.Name
}
EOF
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
# Verificar
```bash
aws ec2 describe-vpcs \
  --filters Name=tag:Name,Values="datacenter-priv-vpc" \
  --query "Vpcs[].{CIDR:CidrBlockAssociationSet[].CidrBlock,Nombre:Tags[?Key=='Name'].Value | [0],ID:VpcId,Estado:State }" \
  --region "us-east-1" \
  --output table
```

```bash
aws ec2 describe-subnets \
  --filters Name=tag:Name,Values="datacenter-priv-subnet" \
  --query "Subnets[].{Nombre:Tags[?Key=='Name'].Value | [0],Estado:State,VpcID:VpcId,CIDR:CidrBlock,ID:SubnetId}" \
  --region "us-east-1" \
  --output table
```

```bash
aws ec2 describe-instances \
  --filters Name=tag:Name,Values="datacenter-priv-ec2" \
  --query "Reservations[].Instances[].{IdVpc:VpcId,IdSubnet:SubnetId,IpPrivate:PrivateIpAddress,Nombre:Tags[?Key=='Name'].Value | [0],Estado:State.Name,Tipo:InstanceType}" \
  --region "us-east-1" \
  --output table
```

```bash
aws ec2 describe-vpcs \
  --filters Name=tag:Name,Values="datacenter-priv-vpc" \
  --region us-east-1 \
  --output table
```

```bash
aws ec2 describe-subnets \
  --filters Name=tag:Name,Values="datacenter-priv-subnet" \
  --region us-east-1 \
  --query 'Subnets[].{Name:Tags[?Key==`Name`].Value|[0],CIDR:CidrBlock,AutoPublicIP:MapPublicIpOnLaunch,VpcId:VpcId}' \
  --output table
```

```bash
aws ec2 describe-security-groups \
  --filters Name=tag:Name,Values=datacenter-sg \
  --region us-east-1 \
  --query 'SecurityGroups[].{Name:GroupName,VpcId:VpcId,Ingress:IpPermissions,Egress:IpPermissionsEgress}' \
  --output json
```
# Destruir
```bash
terraform destroy
```