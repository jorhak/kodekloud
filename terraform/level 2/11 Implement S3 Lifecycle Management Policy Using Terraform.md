```
The Nautilus DevOps team is implementing lifecycle policies to manage object storage efficiently in AWS. They want to create an S3 bucket with a specific lifecycle rule that transitions objects to infrequent access (IA) storage after 30 days and deletes them after 365 days.

1. Create an S3 bucket named `devops-lifecycle-595218078`.
    
2. Enable the `S3 Versioning` on the bucket.
    
3. Add a lifecycle rule named `devops-lifecycle-rule` with:
    
    - Transition to `STANDARD_IA` storage class after `30 days`.
    - Expiration of objects after `365 days`.
4. Use the `main.tf` file (do not create a separate `.tf` file) to provision the S3 bucket.
    
5. Use the variable name `KKE_bucket_name` in the `outputs.tf` file to output the created bucket name.

  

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
variable "KKE_BUCKET_NAME" {
  description = ""
  type = string
  default = "devops-lifecycle-595218078"
}

variable "KKE_LIFECYCLE_NAME" {
  description = ""
  type = string
  default = "devops-lifecycle-rule"
}
EOF
```
# Crear terraform.tfvars
```bash
cat << 'EOF' > terraform.tfvars
KKE_BUCKET_NAME = "devops-lifecycle-614071011"
KKE_LIFECYCLE_NAME = "devops-lifecycle-rule"
EOF
```
# Crear main.tf
```bash
cat << 'EOF' > main.tf
resource "aws_s3_bucket" "registro" {
  bucket = var.KKE_BUCKET_NAME
}

resource "aws_s3_bucket_acl" "registro_acl" {
  bucket = aws_s3_bucket.registro.bucket
  acl    = "private"
}

resource "aws_s3_bucket_versioning" "versionado" {
  bucket = aws_s3_bucket.registro.bucket
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "bucket-config" {
  depends_on = [aws_s3_bucket_versioning.versionado]
  bucket = aws_s3_bucket.registro.bucket

  rule {
    id = var.KKE_LIFECYCLE_NAME

    expiration {
      days = 365
    }

    status = "Enabled"

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
  }
}
EOF
```
# Crear outputs.tf
```bash
cat << 'EOF' > outputs.tf
output "KKE_bucket_name" {
  description = "Nombre del bucket"
  value = aws_s3_bucket.registro.bucket
}
EOF
```
# Validar
```bash
terraform validate
terraform fmt
```
OUTPUT
```
Warning: Invalid Attribute Combination
│ 
│   with aws_s3_bucket_lifecycle_configuration.bucket-config,
│   on main.tf line 21, in resource "aws_s3_bucket_lifecycle_configuration" "bucket-config":
│   21:   rule {
│ 
│ No attribute specified when one (and only one) of [rule[0].prefix.<.filter] is required
│ 
│ This will be an error in a future version of the provider
╵
Success! The configuration is valid, but there were some validation warnings as shown above.
```
Vamos a omitir este mensaje, es una alerta que no impide que se creen los recursos.
# Aplicar
```bash
terraform plan
terraform apply -auto-approve
```
OUTPUT
```
Warning: Invalid Attribute Combination
│ 
│   with aws_s3_bucket_lifecycle_configuration.bucket-config,
│   on main.tf line 21, in resource "aws_s3_bucket_lifecycle_configuration" "bucket-config":
│   21:   rule {
│ 
│ No attribute specified when one (and only one) of [rule[0].prefix.<.filter] is required
│ 
│ This will be an error in a future version of the provider
│ 
│ (and one more similar warning elsewhere)
```
Vamos a omitir este mensaje, es una alerta que no impide que se creen los recursos.
# Verificar
```bash
BUCKET_PREFIX="devops"
BUCKET_NAME="${BUCKET_PREFIX}-lifecycle-614071011"
aws s3api list-buckets \
  --prefix ${BUCKET_PREFIX}
```

```bash
aws s3api get-bucket-versioning --bucket $BUCKET_NAME
```

```bash
aws s3api get-bucket-lifecycle-configuration --bucket $BUCKET_NAME
```