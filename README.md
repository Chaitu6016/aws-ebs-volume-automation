# aws-ebs-volume-automation  
# AWS EBS Volume Automation using AWS Lambda and EventBridge

## Project Overview

This project automates the modification of newly created Amazon EBS volumes using AWS Lambda and Amazon EventBridge.

Whenever a new EBS volume is created, EventBridge detects the event and automatically invokes a Lambda function. The Lambda function extracts the EBS Volume ID from the event ARN and modifies the volume type to `gp3` using Python Boto3.

## AWS Services Used

- **Amazon EC2:** EBS volume creation and management.
- **Amazon EventBridge:** Detects EBS volume creation events.
- **AWS Lambda:** Executes the automation code.
- **AWS IAM:** Provides the required permissions.
- **Amazon CloudWatch:** Monitors Lambda execution logs.
- **Python Boto3:** Interacts with AWS services.

## Architecture

```text
Create EBS Volume
       |
       v
Amazon EventBridge
       |
       v
Detect createVolume Event
       |
       v
AWS Lambda Function
(ebs_volume_check)
       |
       v
Extract Volume ID from ARN
       |
       v
Boto3 modify_volume()
       |
       v
Change Volume Type to gp3
```

## EventBridge Configuration

| Configuration | Value |
|---|---|
| Event source | AWS Services |
| AWS service | EC2 |
| Event type | EBS Volume Notification |
| Event | createVolume |
| Target | Lambda |
| Rule name | Ebs_rule1 |

### Event Pattern

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EBS Volume Notification"],
  "detail": {
    "event": ["createVolume"]
  }
}
```

## Lambda Function

The Lambda function receives the EventBridge event, extracts the Volume ID from the ARN, and modifies the EBS volume type to gp3.

See `lambda_function.py`.

## How It Works

1. Create a new EBS volume in Amazon EC2.
2. EventBridge detects the `createVolume` event.
3. EventBridge invokes the Lambda function.
4. Lambda receives the event containing the volume ARN.
5. Python extracts the Volume ID.
6. Boto3 calls the EC2 `modify_volume()` API.
7. The EBS volume modification begins.

## IAM Permissions

The Lambda execution role requires appropriate permissions, including:

- `ec2:ModifyVolume`
- CloudWatch Logs permissions

EventBridge also needs permission to invoke the Lambda function.

## Monitoring

CloudWatch Logs can be used to monitor Lambda execution and troubleshoot errors.

## Key Learnings

- AWS EventBridge event rules and patterns.
- AWS Lambda automation using Python.
- Extracting resource IDs from ARNs.
- AWS Boto3 SDK.
- IAM permissions and execution roles.
- CloudWatch monitoring and troubleshooting.

## Project Outcome

Automates EBS volume modification by changing newly created volumes to the `gp3` volume type without manually entering Volume IDs.

**Note:** Verify successful volume modification in the EC2 console. The modification API starting successfully does not necessarily mean the volume has finished modifying.
