```
The monitoring team wants to improve observability into the streaming infrastructure. Your task is to implement a solution using Amazon Kinesis and CloudWatch. The team wants to ensure that if write throughput exceeds provisioned limits, an alert is triggered immediately.

As a member of the Nautilus DevOps Team, perform the following tasks using `Terraform`:

1. **Create a Kinesis Data Stream:** Name the stream `datacenter-kinesis-stream` with a shard count of 1.
    
2. **Enable Monitoring:** Enable shard-level metrics for the stream to track ingestion and throughput errors.
    
3. **Create a CloudWatch Alarm:** Name the alarm `datacenter-kinesis-alarm` and monitor the `WriteProvisionedThroughputExceeded` metric. The alarm should trigger if the metric exceeds a threshold of 1.
    
4. **Ensure Alerting:** Configure the CloudWatch alarm to detect write throughput issues exceeding provisioned limits.
    
5. Create the `main.tf` file (do not create a separate `.tf` file) to provision the Kinesis stream, CloudWatch alarm, and ensure alerting.
    
6. Create the `outputs.tf` file with the following variable names to output:
    
    - `kke_kinesis_stream_name` for the Kinesis stream name.
        
    - `kke_kinesis_alarm_name` for the CloudWatch alarm name.
        

  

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
cat << 'EOF' >> variables.tf
variable "KKE_stream" {
  description = "Datacenter stream"
  type = string
  default = "datacenter-kinesis-stream"
}

variable "KKE_monitoring" {
  description = "Monitoring CloudWatch"
  type = string
  default = "datacenter-kinesis-alarm"
}
EOF
```
# Crear terraform.tfvars
```bash
cat << 'EOF' >> terraform.tfvars
KKE_stream = "nautilus-kinesis-stream"
KKE_monitoring = "nautilus-kinesis-alarm"
EOF
```
# Crear main.tf
```bash
cat << 'EOF' >> main.tf
resource "aws_kinesis_stream" "test_stream" {
  name             = var.KKE_stream
  shard_count      = 1
  retention_period = 48

  shard_level_metrics = [
    "WriteProvisionedThroughputExceeded",
    "IncomingBytes",
    "IncomingRecords",
    "ReadProvisionedThroughputExceeded",
  ]

  stream_mode_details {
    stream_mode = "PROVISIONED"
  }

  tags = {
    Environment = var.KKE_stream
  }
}

resource "aws_cloudwatch_metric_alarm" "foobar" {
  alarm_name                = var.KKE_monitoring
  comparison_operator       = "GreaterThanThreshold"
  evaluation_periods        = 1
  metric_name               = "WriteProvisionedThroughputExceeded"
  namespace                 = "AWS/Kinesis"
  period                    = 60
  statistic                 = "Sum"
  threshold                 = 1
  alarm_description         = "Metrica de cuando la escritura excede los limites"
  insufficient_data_actions = []
  dimensions = {
    StreamName = aws_kinesis_stream.test_stream.name
  }
}
EOF
```
# Crear outputs.tf
```bash
cat << 'EOF' >> outputs.tf
output "kke_kinesis_stream_name" {
  description = "Nombre de Kenies Stream"
  value = aws_kinesis_stream.test_stream.name
}

output "kke_kinesis_alarm_name" {
  description = "Nombre de CloudWatch"
  value = aws_cloudwatch_metric_alarm.foobar.alarm_name
}
EOF
```
# Aplicar infra
```bash
terraform plan
terraform apply -auto-approve
```
# Verificar
```bash
STREAM="nautilus-kinesis-stream"
MONITOR="nautilus-kinesis-alarm"
aws kinesis describe-stream \
  --stream-name $STREAM
```

```bash
aws cloudwatch describe-alarms \
  --alarm-names $MONITOR
```

```
Terraform plan is still showing pending changes, the resources may not have been updated or recreated as expected.
```
Para resolver este error volvimos a ejecutar **terraform plan** para ver si algun recurso estaba en estado _pending_ para luego ejecutar **terraform apply -auto-approve**. No debe haber ningun recurso en _pending_. 