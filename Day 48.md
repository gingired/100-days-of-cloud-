# Day 48: Automating Infrastructure Deployment with AWS CloudFormation

## Overview

In this lab, I automated the provisioning of an AWS Lambda function (`datacenter-lambda`) and its execution IAM role (`lambda_execution_role`) using an AWS CloudFormation template (`/root/datacenter-lambda.yml`) deployed as stack `datacenter-lambda-app`. Defining inline Python code and IAM permissions declaratively allowed the function to be deployed via CLI and verified to return HTTP status code `200` with the body `"Welcome to KKE AWS Labs!"`.

---

## Lab Requirements

* **CloudFormation Template & Stack:** Template at `/root/datacenter-lambda.yml` deployed as stack `datacenter-lambda-app` with `--capabilities CAPABILITY_NAMED_IAM`
* **IAM Role:** `lambda_execution_role` (`lambda.amazonaws.com`) with `AWSLambdaBasicExecutionRole` attached
* **Lambda Function:** `datacenter-lambda` (`python3.9`, handler `index.lambda_handler`, `5`-second timeout) returning `{"statusCode": 200, "body": "Welcome to KKE AWS Labs!"}`
* **Verification Target:** Confirm `aws lambda invoke` returns `StatusCode: 200` and `output.json` contains `{"statusCode": 200, "body": "Welcome to KKE AWS Labs!"}`

---

## Step-by-Step Implementation

### Step 1: Author the CloudFormation Template (`/root/datacenter-lambda.yml`)

* Created `/root/datacenter-lambda.yml` on the AWS client host defining `LambdaExecutionRole` (`AWS::IAM::Role`) named `lambda_execution_role` with `lambda.amazonaws.com` assume-role trust and `AWSLambdaBasicExecutionRole`.
* Defined `LambdaFunction` (`AWS::Lambda::Function`) named `datacenter-lambda` with runtime `python3.9`, handler `index.lambda_handler`, timeout `5`, and inline `ZipFile` code returning status code `200` and body `"Welcome to KKE AWS Labs!"`.

### Step 2: Deploy the CloudFormation Stack

* Deployed the stack from `/root/datacenter-lambda.yml` using `aws cloudformation create-stack --stack-name datacenter-lambda-app --template-body file:///root/datacenter-lambda.yml --capabilities CAPABILITY_NAMED_IAM`.

### Step 3: Invoke and Verify the Lambda Function

* Invoked `datacenter-lambda` via CLI using `aws lambda invoke --function-name datacenter-lambda output.json` and confirmed invocation `StatusCode` `200`.
* Inspected `output.json` (`cat output.json`) to verify the payload `{"statusCode": 200, "body": "Welcome to KKE AWS Labs!"}`.

---

## Verification & Results

* Confirmed stack **`datacenter-lambda-app`** provisioned **`lambda_execution_role`** and **`datacenter-lambda`**.
* Verified `aws lambda invoke` succeeded with `StatusCode` `200` and `output.json` returned `{"statusCode": 200, "body": "Welcome to KKE AWS Labs!"}`.

---

## Key Takeaways

* **Inline Lambda Code in CloudFormation:** Using `ZipFile` inside `AWS::Lambda::Function` lets lightweight functions and their IAM roles deploy together in a single stack without separate S3 artifact staging.
* **Named IAM Capabilities:** Passing `--capabilities CAPABILITY_NAMED_IAM` is required when a CloudFormation template specifies a custom `RoleName` such as `lambda_execution_role`.
