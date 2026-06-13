# Automate EBS Snapshot creation with CloudWatch Event and get SNS notification Using Terraform

This repository contains a Terraform implementation for a Whizlabs lab titled:

"Automate EBS Snapshot create with CloudWatch Event and get SNS notification Using Terraform"

Link: https://business.whizlabs.com/labs/automate-ebs-snapshot-create-with-cloudwatch-event-and-get-sns-notification-using-terraform

## Lab overview

The Terraform configuration provisions AWS resources to automate an EBS snapshot workflow using CloudWatch Events and SNS notifications.

## Resources created

- `aws_security_group.ec2-sg`: Security group allowing SSH on port 22.
- `aws_instance.ec2`: EC2 instance launched with the provided AMI and security group.
- `aws_sns_topic.topic`: SNS topic for success/failure notifications.
- `aws_sns_topic_subscription.subscription`: SNS subscription configured for Lambda.
- `aws_lambda_function.lambda`: Lambda function deployed from `lambda_function.zip`.
- `aws_cloudwatch_event_rule.event`: CloudWatch EventBridge rule for EC2 `stopped` state-change notifications.
- `aws_cloudwatch_event_target.sns`: Event target sending matched events to SNS.
- `aws_cloudwatch_event_target.lambda`: Event target invoking the Lambda function.
- `aws_lambda_permission.allow_eventbridge`: Permission allowing EventBridge to invoke the Lambda function.
- `aws_lambda_function_event_invoke_config.sns`: Lambda invoke config with SNS destinations for success and failure.

## Prerequisites

- Terraform installed (recommended latest 1.x version)
- AWS account with permissions to create EC2, SNS, Lambda, CloudWatch/EventBridge, and IAM resources
- Existing IAM roles for Lambda execution and SNS feedback
- `lambda_function.zip` present in the repository root

## Terraform variables

The following variables are used in this configuration:

- `region` - AWS region (default `us-east-1`)
- `access_key` - AWS access key for Terraform provider authentication
- `secret_key` - AWS secret key for Terraform provider authentication
- `lambda_execution_role_arn` - ARN of the Lambda execution role
- `sns_feedback_role_arn` - ARN of the IAM role used by SNS for lambda success/failure feedback

## Files

- `main.tf` - Terraform configuration for the lab resources
- `variables.tf` - Terraform input variable definitions
- `terraform.tfvars` - Local variable values for AWS credentials, region, and IAM role ARNs
- `output.tf` - Terraform output definitions
- `lambda_function.zip` - Lambda deployment package

## Usage

1. Copy the example variable file and rename it to `terraform.tfvars`:

```bash
cp terraform.tfvars.example terraform.tfvars
```

2. Open `terraform.tfvars` and update the values to match your AWS account:
   - `access_key`
   - `secret_key`
   - `lambda_execution_role_arn`
   - `sns_feedback_role_arn`
3. Set AWS credentials in `terraform.tfvars` or via environment variables.
4. Initialize Terraform:

```bash
terraform init
```

4. Preview the planned resources:

```bash
terraform plan
```

5. Apply the configuration:

```bash
terraform apply
```

6. Destroy resources when finished:

```bash
terraform destroy
```

## Notes

- The lab is designed to trigger on an EC2 instance state change to `stopped`.
- The CloudWatch EventBridge rule targets both SNS and Lambda.
- If you reuse this lab, ensure the referenced IAM roles exist and the Lambda package is valid.

## Outputs

- `ec2` - EC2 instance ID
- `topic` - SNS topic ID
- `lambda` - Lambda function ID
- `rule` - CloudWatch Event rule ID
