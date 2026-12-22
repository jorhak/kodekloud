```
The Nautilus DevOps Team has received a new request from the Development Team to set up a new EC2 instance. This instance will be used to host a new application that requires a stable IP address. To ensure that the instance has a consistent public IP, an Elastic IP address needs to be associated with it. This setup will help the Development Team to have a reliable and consistent access point for their application.

1. Create an EC2 instance named devops-ec2 using any Linux AMI like Ubuntu.

2. Instance type must be t2.micro and associate an Elastic IP address named devops-eip with this instance.

3. Use the main.tf file (do not create a separate .tf file) to provision the EC2-Instance and Elastic IP.

4. Use the outputs.tf file and output the instance name using variable KKE_instance_name and the Elastic IP using variable KKE_eip.
   
Notes:

1. The Terraform working directory is /home/bob/terraform.

2. Right-click under the EXPLORER section in VS Code and select Open in Integrated Terminal to launch the terminal.
   
3. Before submitting the task, ensure that terraform plan returns No changes. Your infrastructure matches the configuration.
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
# Crear terraform.tfvars
```bash
cat << 'EOF' >> terraform.tfvars
KKE_instance_type = "t2.micro"
KKE_instance_name = "xfusion-ec2"
KKE_eip = "xfusion-eip"
EOF
```
# Crear variables.tf
```bash
cat << 'EOF' >> variables.tf
variable "KKE_instance_name" {
  description = "Nombre de la instancia"
  type        = string
  default     = "devops-ec2"
}

variable "KKE_eip" {
  description = "Nombre de elastic IP"
  type        = string
  default     = "devops-eip"
}

variable "KKE_instance_type" {
  description = "Tipo de instancia"
  type        = string
  default     = "t2.micro"
}
EOF
```
# Crear main.tf
```bash
cat << 'EOF' >> main.tf
# Imagen
data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-xenial-16.04-amd64-server-20170721"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }

  owners = ["099720109477"] # Canonical
}

# Instancia
resource "aws_instance" "instancia_eip" {
  ami                         = data.aws_ami.ubuntu.id
  instance_type               = var.KKE_instance_type

  tags = {
    Name = "${var.KKE_instance_name}"
  }
}

# Asociar Elastic IP
resource "aws_eip" "ec2_eip" {
  instance = aws_instance.instancia_eip.id
  domain   = "vpc"
  tags = {
    Name = "${var.KKE_eip}"
  }
}
EOF
```
# Crear outputs.tf
```bash
cat << 'EOF' >> outputs.tf
output "KKE_instance_name" {
  description = "Nombres de las instancia"
  value = aws_instance.instancia_eip.tags.Name
}

output "KKE_eip" {
  description = "Nombre de elastic IP"
  value = aws_eip.ec2_eip.public_ip
}
EOF
```
# Validar
```bash
terraform validate
terraform fmt
```
# Aplicar infraestructura
```bash
terraform plan
terraform apply -auto-approve
```
# Verificar
```bash
aws ec2 describe-instances \
  --filters Name=tag:Name,Values=xfusion-ec2 \
  --query "Reservations[].Instances[].{Nombre:Tags[?Key=='Name'].Value | [0],Estado:State.Name,IpPublica:PublicI>
  --output table
```
```bash
aws ec2 describe-addresses \
  --filters Name=tag:Name,Values=xfusion-eip \
  --query "Addresses[].{Nombre:Tags[?Key=='Name'].Value | [0],ID_Instancia:InstanceId,IpPublica:PublicIp,IpPriva>
  --output table
```
# Opcional: Buscar imagen
```bash
#Para imagenes de Ubuntu
aws ec2 describe-images \
  --owners "099720109477"
# Para imagenes de Amazon
aws ec2 describe-images \
  --owners amazon
```
# Crear Elastic IP
```bash
aws ec2 allocate-address
```
# Destruir infraestructura
```bash
terraform destroy -auto-approve
```