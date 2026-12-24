```
To ensure secure and accidental-deletion-proof storage, the DevOps team must configure an S3 bucket using Terraform with strict lifecycle protections. The goal is to create a bucket that is dynamically named and protected from being destroyed by mistake. Please complete the following tasks:

1. Create an S3 bucket named `datacenter-s3-592272515`.
    
2. Apply the `prevent_destroy` lifecycle rule to protect the bucket.
    
3. Create the `main.tf` file (do not create a separate `.tf` file) to provision a s3 bucket with `prevent_destroy` lifecycle rule.
    
4. Use the `variables.tf` file with the following:
    
    - `KKE_BUCKET_NAME`: name of the bucket.
5. Use the `terraform.tfvars` file to input the name of the bucket.
    
6. Use the `outputs.tf`file with the following:
    
    - `s3_bucket_name`: name of the created bucket.

  

**Notes:**

1. The Terraform working directory is `/home/bob/terraform`.
    
2. Right-click under the `EXPLORER` section in `VS Code` and select `Open in Integrated Terminal` to launch the terminal.
    
3. Before submitting the task, ensure that `terraform plan` returns `No changes. Your infrastructure matches the configuration.`
```
# provider.tr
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
cat << 'EOF' >> variables.tf
variable "KKE_BUCKET_NAME" {
  description = "Nombre del bucket protegido"
  type = string
  default = "datacenter-s3-592272515"
}
EOF
```
# Crear terraform.tfvars
```bash
cat << 'EOF' >> terraform.tfvars
KKE_BUCKET_NAME="xfusion-s3-421327253"
EOF
```
# Crear main.tf
```bash
cat << 'EOF' >> main.tf
resource "aws_s3_bucket" "example" {
  bucket = var.KKE_BUCKET_NAME
  
  lifecycle {
    prevent_destroy = true
  }
}
EOF
```
# Crear outputs.tf
```bash
cat << 'EOF' >> outputs.tf
output "s3_bucket_name" {
  description = "Nombre del Bucket protegido contro eliminacion"
  value = aws_s3_bucket.example.bucket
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
aws s3api list-buckets \
  --prefix "xfusion"
```
Volvemos a ejecutar **terraform plan** para validar que no quedo nada pendiente
# Destruir
```bash
terraform destroy
```
Nos va dar un mensaje de que no se puede destruir.
