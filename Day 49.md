# Day 49: Centralized Audit Logging with VPC Peering

## Overview

In this lab, I implemented a centralized log aggregation pipeline linking an existing private VPC (`datacenter-priv-vpc`) to a new public VPC (`datacenter-pub-vpc`) via VPC peering (`datacenter-vpc-peering`) and forwarding `/var/log/boots.log` into a private Amazon S3 bucket (`datacenter-s3-logs-18009`). By routing traffic across peered route tables, enabling key-based SSH forwarding from `datacenter-priv-ec2` to `datacenter-pub-ec2`, attaching an S3 `PutObject` IAM role (`datacenter-s3-role`) to the public instance, and scheduling cron jobs on both hosts, logs are collected and archived under `datacenter-priv-vpc/boot/boots.log`.

---

## Lab Requirements

* **Existing Private Resources:** VPC `datacenter-priv-vpc`, subnet `datacenter-priv-subnet`, route table `datacenter-priv-rt`, and Ubuntu EC2 instance `datacenter-priv-ec2` using SSH key pair at `/root/.ssh/datacenter-key.pem`
* **Public VPC & Networking:** New VPC `datacenter-pub-vpc`, subnet `datacenter-pub-subnet` with auto-assign public IPv4 enabled, attached Internet Gateway, and route table `datacenter-pub-rt` routing `0.0.0.0/0` to the Internet Gateway
* **Public EC2 Instance & Security Group:** Ubuntu `t3.micro` instance `datacenter-pub-ec2` in `datacenter-pub-subnet` using the key pair and security group `datacenter-pub-ec2-sg` allowing SSH (`22`) from `datacenter-priv-vpc` CIDR (and client access as needed)
* **IAM Role & Private S3 Bucket:** IAM role `datacenter-s3-role` with `s3:PutObject` permission on `arn:aws:s3:::datacenter-s3-logs-18009/*` attached to `datacenter-pub-ec2`, and private S3 bucket `datacenter-s3-logs-18009` with Block all public access enabled
* **VPC Peering & Route Tables:** Peering connection `datacenter-vpc-peering` between `datacenter-priv-vpc` (requester) and `datacenter-pub-vpc` (accepter), accepted and routed between `datacenter-priv-rt` and `datacenter-pub-rt` for each other's CIDR blocks
* **Cron Log Forwarding:** Cron job on `datacenter-priv-ec2` copying `/var/log/boots.log` to `datacenter-pub-ec2` (`~/boot/boots.log`), and cron job on `datacenter-pub-ec2` uploading it to `s3://datacenter-s3-logs-18009/datacenter-priv-vpc/boot/boots.log`

---

## Step-by-Step Implementation

### Step 1: Create Public VPC, Subnet, Internet Gateway, and Public Route Table

* Created VPC **`datacenter-pub-vpc`**, then created subnet **`datacenter-pub-subnet`** within it and enabled auto-assign public IPv4 under **Edit subnet settings**.
* Created an Internet Gateway, attached it to **`datacenter-pub-vpc`**, created route table **`datacenter-pub-rt`**, added a `0.0.0.0/0` route pointing to the Internet Gateway, associated **`datacenter-pub-subnet`** with **`datacenter-pub-rt`**, and verified public subnet status in the VPC resource map.

### Step 2: Launch Public EC2 Instance (`datacenter-pub-ec2`) and Configure IAM & S3

* Launched Ubuntu **`t3.micro`** instance **`datacenter-pub-ec2`** in **`datacenter-pub-subnet`** using the key pair and security group **`datacenter-pub-ec2-sg`** allowing SSH (`22`) from the `datacenter-priv-vpc` CIDR.
* Created custom IAM policy granting `s3:PutObject` on `arn:aws:s3:::datacenter-s3-logs-18009/*`, attached it to IAM role **`datacenter-s3-role`**, and attached **`datacenter-s3-role`** to **`datacenter-pub-ec2`**.
* Created private S3 bucket **`datacenter-s3-logs-18009`** with Block all public access enabled and encryption configured.

### Step 3: Establish VPC Peering (`datacenter-vpc-peering`) and Update Route Tables

* Created VPC peering connection **`datacenter-vpc-peering`** with requester **`datacenter-priv-vpc`** and accepter **`datacenter-pub-vpc`**, then accepted the peering request.
* Updated **`datacenter-priv-rt`** to route **`datacenter-pub-vpc`**'s CIDR block to **`datacenter-vpc-peering`**, and updated **`datacenter-pub-rt`** to route **`datacenter-priv-vpc`**'s CIDR block to **`datacenter-vpc-peering`**.

### Step 4: Configure SSH Key Access and Cron Jobs for Log Forwarding

* Connected from the AWS client host to **`datacenter-pub-ec2`** using `/root/.ssh/datacenter-key.pem` and accessed **`datacenter-priv-ec2`** (via jump host or key access), generated an RSA key pair on **`datacenter-priv-ec2`**, added the public key to **`datacenter-pub-ec2`**'s `~/.ssh/authorized_keys`, and verified private-IP SSH connectivity.
* Configured a cron job on **`datacenter-priv-ec2`** to copy `/var/log/boots.log` to `datacenter-pub-ec2` (`~/boot/boots.log` via `scp` or `rsync`).
* Installed/verified AWS CLI on **`datacenter-pub-ec2`**, configured credentials/region as needed, and scheduled a cron job on **`datacenter-pub-ec2`** to upload `~/boot/boots.log` to `s3://datacenter-s3-logs-18009/datacenter-priv-vpc/boot/boots.log`, then verified the object appeared in S3.

---

## Verification & Results

* Confirmed **`datacenter-pub-vpc`**, **`datacenter-pub-subnet`**, **`datacenter-pub-rt`**, **`datacenter-pub-ec2`**, **`datacenter-s3-role`**, **`datacenter-s3-logs-18009`**, and **`datacenter-vpc-peering`** were provisioned and linked properly.
* Verified `/var/log/boots.log` transferred from **`datacenter-priv-ec2`** to **`datacenter-pub-ec2`** and landed in **`datacenter-s3-logs-18009`** at `datacenter-priv-vpc/boot/boots.log`.

---

## Key Takeaways

* **Private-to-Public Transport Over Peering:** VPC peering (`datacenter-vpc-peering`) plus bidirectional CIDR routes in `datacenter-priv-rt` and `datacenter-pub-rt` enables private-IP communication between VPCs without traversing the public internet.
* **Role-Based S3 Ingestion & Scheduled Pipelines:** Pairing EC2 IAM roles (`datacenter-s3-role`) scoped to `s3:PutObject` with automated cron jobs provides repeatable log collection while keeping destination S3 storage private.
