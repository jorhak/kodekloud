```
The Nautilus DevOps team needs to create an AMI from an existing EC2 instance for backup and scaling purposes. The following steps are required:

1. They have an existing EC2 instance named datacenter-ec2.

2. They need to create an AMI named datacenter-ec2-ami from this instance.

3. Additionally, they need to launch a new EC2 instance named datacenter-ec2-new using this AMI.

4. Update the main.tf file (do not create a different or separate.tf file) to provision an AMI and then launch an EC2 Instance from that AMI.
   
5. Create an outputs.tf file to output the following values:

   - KKE_ami_id for the AMI ID you created.
   - KKE_new_instance_id for the EC2 instance ID you created.

Notes:

1. The Terraform working directory is /home/bob/terraform.

2. Right-click under the EXPLORER section in VS Code and select Open in Integrated Terminal to launch the terminal.
   
3. Before submitting the task, ensure that terraform plan returns No changes. Your infrastructure matches the configuration.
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
variable "KKE_instance_name" {
  description = "Instancia a la que se le va crear una AMI"
  type = string
  default = "datacenter-ec2"
}

variable "KKE_new_instance_name" {
  description = "Nombre de la nueva instancia con la nueva AMI"
  type = string
  default = "datacenter-ec2-new"
}
variable "KKE_new_ami" {
  description = "Nombre de la nueva AMI"
  type = string
  default = "datacenter-ec2-ami"
}
EOF
```
# Crear terraforms.tfvars
```bash
cat << 'EOF' >> terraforms.tfvars
KKE_instance_name = "datacenter-ec2"
KKE_new_instance_name = "datacenter-ec2-new"
KKE_new_ami = "datacenter-ec2-ami"
EOF
```
# Ver estado de la instancia
```bash
INSTANCE_NAME="datacenter-ec2"
NEW_INSTANCE_NAME="datacenter-ec2-new"
NEW_AMI="datacenter-ec2-ami"
# Ver estado de la instancia
aws ec2 describe-instances \
  --filters Name=tag:Name,Values="$INSTANCE_NAME" \
  --query "Reservations[].Instances[].{ID:InstanceId,Nombre:Tags[?Key=='Name'].Value | [0],Estado:State.Name}" \
  --output table
```

```bash
# (OPCIONAL) Obtener ID
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values="$INSTANCE_NAME" \
  --query "Reservations[].Instances[].InstanceId" \
  --output text)
echo $INSTANCE_ID
```

```bash
# (OPCIONAL) Detener instancia
aws ec2 stop-instances \
  --instance-ids $INSTANCE_ID
```

```bash
# (OPCIONAL) Iniciar instancia
aws ec2 start-instances \
  --instance-ids $INSTANCE_ID
```
# main.tf
```bash
# Provision EC2 instance
resource "aws_instance" "ec2" {
  ami           = "ami-0c101f26f147fa7fd"
  instance_type = "t2.micro"
  vpc_security_group_ids = [
    "sg-f8b256bbbf543eeb5"
  ]

  tags = {
    Name = "datacenter-ec2"
  }
}
# Crear nueva AMI desde la instancia
resource "aws_ami_from_instance" "nueva_ami" {
  name               = var.KKE_new_ami
  source_instance_id = aws_instance.ec2.id

  tags = {
    Name = "${var.KKE_new_ami}"
  }
}
# Crear nueva instancia con nueva AMI
resource "aws_instance" "nueva_ec2" {
ami           = aws_ami_from_instance.nueva_ami.id
  instance_type = "t2.micro"

  tags = {
    Name = "${var.KKE_new_instance_name}"
  }
}
```
# Crear outputs.tf
```bash
cat << 'EOF' >> outputs.tf
output "KKE_ami_id" {
  description = "ID de nueva AMI"
  value = aws_ami_from_instance.nueva_ami.id
}

output "KKE_new_instance_id" {
  description = "ID de la nueva instancia"
  value = aws_instance.nueva_ec2.id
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
  --filters Name=tag:Name,Values="$INSTANCE_NAME,$NEW_INSTANCE_NAME" \
  --query "Reservations[].Instances[].{ID:InstanceId,Nombre:Tags[?Key=='Name'].Value | [0],Estado:State.Name,Ima>
  --output table
```

```bash
aws ec2 describe-images \
  --filters Name=tag:Name,Values="$NEW_AMI" \
  --query "Images[].{Nombre:Name,Tag:Tags[?Key=='Name'].Value | [0],Id:ImageId,Estado:State}" \
  --output table
```
# Destruir infraestructura
```bash
terraform destroy -auto-approve
```