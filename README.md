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
- Existing IAM roles referenced in `main.tf`:
  - `arn:aws:iam::311672035292:role/Lambda_role_320664.72831781363212`
  - `arn:aws:iam::311672035292:role/SNS_role_320664.72831781363212`
- `lambda_function.zip` present in the repository root

## Files

- `main.tf` - Terraform configuration for the lab resources
- `variables.tf` - Terraform input variable definitions
- `terraform.tfvars` - Local variable values for AWS credentials and region
- `lambda_function.zip` - Lambda deployment package

## Usage

1. Review and update the IAM role ARNs in `main.tf` to match your AWS account.
2. Set AWS credentials in `terraform.tfvars` or via environment variables.
3. Initialize Terraform:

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
