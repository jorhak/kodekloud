```
The Nautilus DevOps team wants to provision multiple EC2 instances in AWS using Terraform. Each instance should follow a consistent naming convention and be deployed using a modular and scalable setup.

Use `Terraform` to:

1. Create 3 EC2 instances using the `count` parameter.
    
2. Name each EC2 instance with the prefix `nautilus-instance` (e.g., `nautilus-instance-1`).
    
3. Instances should be `t2.micro.`
    
4. The key named should be `nautilus-key`.
    
5. Create `main.tf` file (do not create a separate `.tf` file) to provision these instances.
    
6. Use `variables.tf` file with the following:
    
    - `KKE_INSTANCE_COUNT`: number of instances.
    - `KKE_INSTANCE_TYPE`: type of the instance.
    - `KKE_KEY_NAME`: name of key used.
    - `KKE_INSTANCE_PREFIX`: name of the instnace.
7. Use the `locals.tf` file to define a local variable named `AMI_ID` that retrieves the latest Amazon Linux 2 AMI using a data source.
    
8. Use `terraform.tfvars` to assign values to the variables.
    
9. Use `outputs.tf` file to output the following:
    
    - `kke_instance_names`: names of the instances created.

  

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
# Crear variables.tf
```bash
cat << 'EOF' >> variables.tf
variable "KKE_INSTANCE_COUNT" {
  description = "Cantidad de instancias"
  type        = number
  default     = 1
}

variable "KKE_INSTANCE_TYPE" {
  description = "Tipo de instancia" 
  type        = string
  default     = "m7i-flex.large"
}

variable "KKE_KEY_NAME" {
  description = "Nombre de la llave que va tener la instancia"
  type        = string
  default     = "nautilus-key"
}

variable "KKE_INSTANCE_PREFIX" {
  description = "Prefijo que va tener el nombre de la instancia"
  type        = string
  default     = "nautilus-instance"
}
EOF
```
# Crear terraform.tfvars
```bash
cat << 'EOF' >> terraform.tfvars
KKE_INSTANCE_COUNT  = 3
KKE_INSTANCE_TYPE   = "t2.micro"
KKE_KEY_NAME        = "xfusion-key"
KKE_INSTANCE_PREFIX = "xfusion-instance"
EOF
```
# Imagen
```bash
aws ssm get-parameters-by-path \
    --path /aws/service/ami-amazon-linux-latest \
    --query "Parameters[].Name"
```
#### Obtener ID de la imagen
Vamos a utilizar esta imagen ya que el enunciado pide Amazon Linux 2.
```bash
aws ssm get-parameter \
    --name /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2 \
    --query "Parameter.Value" \
    --output text
```

Esta es una version posterior asi que no la vamos a utilizar.
```bash
aws ssm get-parameter \
    --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
    --query "Parameter.Value" \
    --output text
```
#### Describir imagenes de Amazon (Opcional)
Esto es solo para saber buscar una imagen
```bash
aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
  --query "Images[].{ID:ImageId,Nombre:Name,Arquitectura:Architecture,Fecha:CreationDate}" \
  --output table
```

```bash
aws ssm get-parameters-by-path \
  --path /aws/service/ami-amazon-linux-latest/ \
  --query "Parameters[].{Parametro:Name,AMI_ID:Value}" \
  --output table
```
# Crear locals.tf
```bash
cat << 'EOF' >> locals.tf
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

locals {
  AMI_ID = data.aws_ami.amazon_linux_2.id
}
EOF
```
# Crear main.tf
```bash
cat << 'EOF' >> main.tf
# INSTANCIAS PRIVADAS 
resource "aws_instance" "instancias_ks" {
  count                       = var.KKE_INSTANCE_COUNT
  ami                         = local.AMI_ID
  instance_type               = var.KKE_INSTANCE_TYPE
  key_name                    = var.KKE_KEY_NAME

  tags = {
    Name = "${var.KKE_INSTANCE_PREFIX}-${count.index + 1}"
  }
}
EOF
```
# Crear outputs.tf
```bash
cat << 'EOF' >> outputs.tf
output "private_nodes" {
  description = "Nombres de las instancias"

  value = [
    for instance in aws_instance.instancias_ks :
      instance.tags.Name
  ]
}

output "kke_instance_names" {
  description = "Nombre de las instancias version 2"
  value = aws_instance.instancias_ks[*].tags.Name
}
EOF
```
# Validar
```bash
terraform validate
terraform fmt
```
# Ejecutar plan
```bash
terraform plan
terraform apply -auto-approve
```
# Verificar
```bash
aws ec2 describe-instances \
  --filters Name=tag:Name,Values="xfusion-instance*" \
  --query "Reservations[].Instances[].{IpPrivate:PrivateIpAddress,IpPublca:PublicIpAddress,Nombre:Tags[?Key=='Name'].Value | [0],Estado:State.Name,Tipo:InstanceType,Id:InstanceId}" \
  --region "us-east-1" \
  --output table
```
# Destruir
```bash
terraform destroy -auto-approve
```