# AWS CloudFormation File Upload System

An automated cloud-based file upload application built using **AWS CloudFormation, Amazon EC2, Amazon S3, AWS Lambda, Amazon SNS, and IAM**.

The project demonstrates how to deploy AWS infrastructure as code, upload files securely to Amazon S3, and send automated email notifications when a file is uploaded.

## Project Overview

This project provides a web-based interface where users can upload files to an Amazon S3 bucket.

After a successful upload:
1. The Flask application running on Amazon EC2 receives the file.
2. The application validates the file and uploads it to a private Amazon S3 bucket.
3. Amazon S3 generates an object-created event.
4. AWS Lambda processes the event and formats the upload details.
5. Amazon SNS sends an email notification containing the upload information.

The AWS infrastructure is provisioned using an AWS CloudFormation template.

## Architecture

```text
             User
               |
               v
        Web Application
          (Flask)
               |
               v
          Amazon EC2
               |
               v
        Private S3 Bucket
               |
        Object Created Event
               |
               v
          AWS Lambda
       (Notification Formatter)
               |
               v
          Amazon SNS
               |
               v
        Email Notification
```

## AWS Services Used

| Service | Purpose |
|---|---|
| AWS CloudFormation | Infrastructure deployment using YAML |
| Amazon EC2 | Hosts the Flask web application |
| Amazon S3 | Stores uploaded files |
| AWS Lambda | Processes S3 upload events |
| Amazon SNS | Sends email notifications |
| AWS IAM | Manages permissions and access |
| Amazon VPC | Provides network infrastructure |
| Amazon CloudWatch | Supports Lambda logging and monitoring |

## Features

- Web-based file upload interface.
- Private Amazon S3 bucket.
- Supports TXT, PDF, PNG, JPG and JPEG files.
- Maximum file size: 5 MiB.
- File validation and secure filename handling.
- Unique object names to avoid filename collisions.
- Automatic S3 event notifications.
- Lambda-based notification formatting.
- Email alerts through Amazon SNS.
- IAM-based access control.
- Infrastructure deployment using CloudFormation.
- Optional S3 bucket versioning.

## Repository Structure

```text
AWS-CloudFormation-File-Upload/
│
├── README.md
├── file-upload-v1.yaml
└── file-upload-v2.yaml
```

### CloudFormation Templates

**file-upload-v1.yaml**

Initial implementation using direct Amazon S3 event notifications to Amazon SNS.

**file-upload-v2.yaml**

Enhanced implementation using AWS Lambda to process and format S3 upload notifications before sending them through Amazon SNS.

Version 2 is the primary implementation of this project.

## Deployment

### Prerequisites

- An AWS account.
- Access to AWS CloudFormation.
- A valid email address for SNS notifications.
- A globally unique S3 bucket name.
- Your public IPv4 address for restricted HTTP access.

### Steps

1. Sign in to the AWS Management Console.
2. Open AWS CloudFormation.
3. Select **Create stack**.
4. Upload `file-upload-v2.yaml`.
5. Configure the required parameters.
6. Review the configuration and create the stack.
7. Wait for the stack creation to complete.
8. Confirm the SNS email subscription.
9. Open the application URL from the CloudFormation stack outputs.
10. Upload a test file and verify the S3 upload and email notification.

## Testing and Verification

The project was deployed and
