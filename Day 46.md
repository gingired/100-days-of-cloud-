# Day 46: Event-Driven Processing with Amazon S3 and Lambda

## Overview

In this lab, I implemented an automated event-driven file transfer and audit logging pipeline using Amazon S3, AWS Lambda, and Amazon DynamoDB. Uploading an object to a public S3 bucket (`nautilus-public-1663`) triggers a Python Lambda function (`nautilus-copyfunction`) backed by `lambda_execution_role` that copies the file into a private S3 bucket (`nautilus-private-11344`) and writes transfer metadata—source bucket, destination bucket, and object key—into a DynamoDB audit table (`nautilus-S3CopyLogs`).

---

## Lab Requirements

* **Public S3 Bucket:** `nautilus-public-1663` (general purpose, ACL enabled, public access allowed via bucket policy granting `s3:GetObject` on `arn:aws:s3:::nautilus-public-1663/*`)
* **Private S3 Bucket:** `nautilus-private-11344` (general purpose, Block all public access enabled)
* **DynamoDB Log Table:** `nautilus-S3CopyLogs` with partition key `LogID` (`String`)
* **IAM Execution Role:** `lambda_execution_role` for Lambda with `AmazonS3FullAccess`, `AmazonDynamoDBFullAccess`, and `AWSLambdaBasicExecutionRole`
* **Lambda Function:** `nautilus-copyfunction` (`Python 3.10`), configured with `/root/lambda-function.py` updated to reference `nautilus-S3CopyLogs` and `nautilus-private-11344`, triggered by `All object create events` on `nautilus-public-1663`
* **Verification Target:** Upload `/root/sample.zip` to `nautilus-public-1663`, confirm `sample.zip` appears in `nautilus-private-11344`, and verify a log entry in `nautilus-S3CopyLogs` recording `nautilus-public-1663`, `nautilus-private-11344`, and `sample.zip`

---

## Step-by-Step Implementation

### Step 1: Create Public and Private S3 Buckets

* Navigated to **Amazon S3** and created general purpose bucket **`nautilus-public-1663`** with ACLs enabled, adjusted Block all public access settings with acknowledgment, and added a bucket policy allowing `s3:GetObject` from `*` on `arn:aws:s3:::nautilus-public-1663/*`.
* Created general purpose bucket **`nautilus-private-11344`** while keeping Block all public access **enabled** to restrict public access.

### Step 2: Create the DynamoDB Audit Table (`nautilus-S3CopyLogs`)

* Opened **Amazon DynamoDB** and selected **Create table**.
* Entered table name **`nautilus-S3CopyLogs`** with partition key **`LogID`** of type **`String`**, left remaining settings at default, and waited for the table to become active.

### Step 3: Create IAM Role (`lambda_execution_role`) and Update Function Code

* In **IAM $\rightarrow$ Roles**, created role **`lambda_execution_role`** with trusted entity **AWS service** and use case **Lambda**, attaching `AmazonS3FullAccess`, `AmazonDynamoDBFullAccess`, and `AWSLambdaBasicExecutionRole`.
* On the AWS client host, edited `/root/lambda-function.py` to replace `REPLACE-WITH-YOUR-DYNAMODB-TABLE` with `nautilus-S3CopyLogs` and `REPLACE-WITH-YOUR-PRIVATE-BUCKET` with `nautilus-private-11344`.

### Step 4: Deploy Lambda Function (`nautilus-copyfunction`) and Configure S3 Trigger

* Created Lambda function **`nautilus-copyfunction`** from scratch using runtime **`Python 3.10`** and execution role **`lambda_execution_role`**.
* Packaged `/root/lambda-function.py` into `/root/lambda-function.zip` on the client host, deployed it with `aws lambda update-function-code`, verified via `aws lambda get-function`, and confirmed the handler under **Runtime settings**.
* Added an **S3** trigger under **Configuration $\rightarrow$ Triggers** on bucket **`nautilus-public-1663`** for **All object create events**, acknowledging the recursive invocation warning.

### Step 5: Test Object Upload and Verify Copy and DynamoDB Logs

* Uploaded `/root/sample.zip` to `s3://nautilus-public-1663/` from the client host using `aws s3 cp`.
* Checked **`nautilus-private-11344`** in the S3 console to confirm **`sample.zip`** was copied automatically.
* Opened **`nautilus-S3CopyLogs`** in DynamoDB under **Explore table items** to verify a log record containing source bucket `nautilus-public-1663`, destination bucket `nautilus-private-11344`, and object key `sample.zip`.

---

## Verification & Results

* Confirmed **`nautilus-public-1663`** and **`nautilus-private-11344`** were provisioned with their respective public-read and private-access configurations.
* Verified **`nautilus-copyfunction`** triggered on uploading `/root/sample.zip`, copied **`sample.zip`** to **`nautilus-private-11344`**, and persisted the transfer log entry in **`nautilus-S3CopyLogs`**.

---

## Key Takeaways

* **Event-Driven Automation & Observability:** Connecting S3 object-creation events to Lambda decouples file ingestion from storage movement while recording structured transfer logs in DynamoDB for traceability.
* **Least-Privilege Awareness & Guardrails:** Combining proper IAM permissions (`s3`, `dynamodb`, and CloudWatch logs), bucket access boundaries, and trigger event scoping keeps automated pipelines secure and predictable.
