```
The Nautilus DevOps team wants to set up EC2 instances that securely upload application logs to S3 using IAM roles.

1. Create an EC2 instance named `devops-ec2` that can access an S3 bucket securely.
    
2. Create an S3 bucket named `devops-logs-654844625`.
    
3. Create an IAM role named `devops-role` with a policy named `devops-access-policy` allowing S3 PutObject on the above bucket.
    
4. Attach the IAM role to the EC2 instance to allow it to upload logs to the bucket.
    
5. Create the `main.tf` (do not create a separate `.tf` file) to provision the EC2, s3, role and policy.
    
6. Create the `variables.tf`file to declare the following:
    
    - `KKE_BUCKET_NAME`: name of the bucket.
    - `KKE_POLICY_NAME`: name of the policy.
    - `KKE_ROLE_NAME`: name of the role.
7. Create the `terraform.tfvars` file to assign values to variables.
    
8. Create a `data.tf` file to fetch the latest Amazon Linux 2 AMI.

  

**Notes:**

1. The Terraform working directory is `/home/bob/terraform`.
    
2. Right-click under the `EXPLORER` section in `VS Code` and select `Open in Integrated Terminal` to launch the terminal.
    
3. Before submitting the task, ensure that `terraform plan` returns `No changes. Your infrastructure matches the configuration.`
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
# Inicializar proyecto
```bash
terraform init
```
# Crear variables.tf
```bash
cat << 'EOF' > variables.tf
variable "KKE_BUCKET_NAME"{
  description = "Nombre del bucket"
  type = string
  default = "devops-logs-654844625"
}

variable "KKE_POLICY_NAME"{
  description = "Nombre de la politica"
  type = string
  default = "devops-access-policy"
}

variable "KKE_ROLE_NAME"{
  description = "Nombre del rol"
  type = string
  default = "devops-role"
}

variable "KKE_INSTANCE_TYPE" {
  description = "Tipo de instancia"
  type = string
  default = "t3.micro"
}

variable "KKE_INSTANCE_NAME" {
  description = "Nombre de la instancia"
  type = string
  default = "devops-ec2"
}
EOF
```
# Crear terraform.tfvars
```bash
cat << 'EOF' > terraform.tfvars
KKE_BUCKET_NAME = "datacenter-logs-841983736"
KKE_POLICY_NAME = "datacenter-access-policy"
KKE_ROLE_NAME = "datacenter-role"
KKE_INSTANCE_TYPE = "t2.micro"
KKE_INSTANCE_NAME = "datacenter-ec2"
EOF
```
# Crear data.tf
```bash
cat << 'EOF' > data.tf
data "aws_ami" "amazon_linux_2" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}
EOF
```
# Crear main.tf
```bash
cat << 'EOF' > main.tf
# BUCKET
resource "aws_s3_bucket" "registro" {
  bucket = var.KKE_BUCKET_NAME
}

# CREAR ROLE
resource "aws_iam_role" "rol" {
  name = var.KKE_ROLE_NAME

  # Terraform's "jsonencode" function converts a
  # Terraform expression result to valid JSON syntax.
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = "sts:AssumeRole"
        Effect = "Allow"
        Sid    = ""
        Principal = {
          Service = "ec2.amazonaws.com"
        }
      },
    ]
  })
}

# CREAR POLITICA
resource "aws_iam_policy" "politica" {
  name        = var.KKE_POLICY_NAME
  path        = "/"
  description = "La politica que le dice al rol que puede hacer"

  # Terraform's "jsonencode" function converts a
  # Terraform expression result to valid JSON syntax.
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Action = [
          "s3:PutObject",
        ]
        Effect   = "Allow"
        Resource = "${aws_s3_bucket.registro.arn}/*"
      },
    ]
  })
}

# ASOCIAR POLITICA CON EL ROL
resource "aws_iam_role_policy_attachment" "asociar_rol_politica" {
  role       = aws_iam_role.rol.name
  policy_arn = aws_iam_policy.politica.arn
}

# CREAR INSTANCE PROFILE
resource "aws_iam_instance_profile" "perfil" {
  name = "perfil"
  role = aws_iam_role.rol.name
}

# CREAR INSTANCIA
resource "aws_instance" "instancia" {
  ami                         = data.aws_ami.amazon_linux_2.id
  instance_type               = var.KKE_INSTANCE_TYPE
  iam_instance_profile        = aws_iam_instance_profile.perfil.name

  tags = {
    Name = var.KKE_INSTANCE_NAME
  }
}
EOF
```
# Validar
```bash
terraform validate
terraform fmt
```
# Aplicar
```bash
terraform plan
terraform apply -auto-approve
```
# Verificar
```bash
BUCKET_PREFIX="datacenter"
BUCKET_NAME="${BUCKET_PREFIX}-ec2"
aws ec2 describe-instances \
  --filters Name=tag:Name,Values=$BUCKET_NAME \
  --query "Reservations[].Instances[].{Nombre:Tags[?Key=='Name'].Value | [0],Estado:State.Name}" \
  --output table
```

```bash
aws s3api list-buckets \
  --prefix $BUCKET_PREFIX
```
