# Day 47: Integrating AWS SQS and SNS for Reliable Messaging

## Overview

In this lab, I implemented a priority-based messaging architecture using Amazon SNS, Amazon SQS, AWS Lambda, and AWS CloudFormation (`xfusion-priority-stack`). By publishing messages to an SNS topic (`xfusion-Priority-Queues-Topic`) with message filter policies routed to dedicated high- and low-priority SQS queues (`xfusion-High-Priority-Queue` and `xfusion-Low-Priority-Queue`), and consuming them via a Python Lambda function (`xfusion-priorities-queue-function`), I enabled prioritized message handling and reliable decoupling.

---

## Lab Requirements

* **CloudFormation Template & Stack:** Template at `/root/xfusion-priority-stack.yml` deployed as stack `xfusion-priority-stack` with `--capabilities CAPABILITY_NAMED_IAM`
* **SQS Queues:** `xfusion-High-Priority-Queue` and `xfusion-Low-Priority-Queue`
* **SNS Topic & Subscriptions:** `xfusion-Priority-Queues-Topic` with SQS subscriptions filtered by `priority` (`high` and `low`) and queue policies permitting `SQS:SendMessage` from the topic
* **IAM Role:** `lambda_execution_role` (`lambda.amazonaws.com`) with `AWSLambdaBasicExecutionRole`, `AmazonSQSFullAccess`, and `AmazonSNSFullAccess`
* **Lambda Function:** `xfusion-priorities-queue-function` (`python3.9`, handler `index.lambda_handler`) using `function.zip` (`index.py`) staged in S3 and environment variables for both queues
* **Verification Target:** Confirm CloudFormation stack creation succeeds and verify message routing and processing order across high- and low-priority queues

---

## Step-by-Step Implementation

### Step 1: Package and Upload Lambda Code to S3

* Created an S3 bucket (`aws s3 mb s3://kklabsuser-352734`), zipped `/root/index.py` into `function.zip` (`zip function.zip index.py`), and uploaded the package to the bucket (`aws s3 cp function.zip s3://kklabsuser-352734`).

### Step 2: Author the CloudFormation Template (`/root/xfusion-priority-stack.yml`)

* Created `/root/xfusion-priority-stack.yml` defining `xfusion-High-Priority-Queue` and `xfusion-Low-Priority-Queue` (each with a `60`-second visibility timeout), `xfusion-Priority-Queues-Topic`, and SQS subscriptions using `FilterPolicy` on `priority` (`high` and `low`).
* Configured `AWS::SQS::QueuePolicy` resources allowing `SQS:SendMessage` conditioned on `aws:SourceArn` matching `!Ref PriorityQueuesTopic`.
* Defined `lambda_execution_role` with the required managed policies and provisioned `xfusion-priorities-queue-function` (`python3.9`, `index.lambda_handler`, `5`-second timeout) with `high_priority_queue` and `low_priority_queue` environment variables referencing `kklabsuser-352734` / `function.zip`.

### Step 3: Deploy the CloudFormation Stack and Test Priority Processing

* Deployed the stack via AWS CLI using `aws cloudformation create-stack --stack-name xfusion-priority-stack --template-body file:///root/xfusion-priority-stack.yml --capabilities CAPABILITY_NAMED_IAM`.
* Published messages with priority attributes to `xfusion-Priority-Queues-Topic`, invoked `xfusion-priorities-queue-function`, and observed message processing to verify high-priority messages were handled first.

---

## Verification & Results

* Confirmed **`xfusion-priority-stack`** provisioned the SQS queues (`xfusion-High-Priority-Queue`, `xfusion-Low-Priority-Queue`), SNS topic (`xfusion-Priority-Queues-Topic`) with priority filter policies, IAM role (`lambda_execution_role`), and Lambda function (`xfusion-priorities-queue-function`).
* Verified end-to-end messaging flow from SNS topic publication through filtered SQS queues and confirmed high-priority messages were processed first by the Lambda function.

---

## Key Takeaways

* **Fan-Out with SNS Filter Policies:** Routing a single SNS topic to separate SQS queues via `FilterPolicy` decouples producers from priority consumers without extra routing logic in the publisher.
* **Infrastructure-as-Code Reproducibility:** Defining queues, topic subscriptions, queue policies, IAM permissions, and Lambda configuration in CloudFormation makes priority messaging repeatable and auditable.
