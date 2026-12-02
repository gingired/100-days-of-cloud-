# Day 45: Configure NAT Gateway for Internet Access in a Private VPC

## Overview

In this lab, I enabled outbound internet access for a private EC2 instance (`xfusion-priv-ec2`) running in `xfusion-priv-subnet` inside `xfusion-priv-vpc` by provisioning a public subnet (`xfusion-pub-subnet`), an Internet Gateway (`xfusion-ig`), a public route table (`xfusion-pub-rt`), and a managed NAT Gateway (`xfusion-natgw`). Routing default outbound traffic (`0.0.0.0/0`) from the private route table through `xfusion-natgw` allowed the private instance's scheduled cron job to reach the internet and upload a test file to S3 bucket `xfusion-nat-11088`.

---

## Lab Requirements

* **Existing VPC & Private Subnet:** `xfusion-priv-vpc` and `xfusion-priv-subnet`
* **Existing Private Instance:** `xfusion-priv-ec2` (configured with a cron job uploading a test file once internet access is available)
* **Target S3 Bucket:** `xfusion-nat-11088`
* **New Public Subnet:** `xfusion-pub-subnet` in `xfusion-priv-vpc`
* **Internet Gateway & Public Route Table:** `xfusion-ig` attached to `xfusion-priv-vpc`, and `xfusion-pub-rt` routing `0.0.0.0/0` to `xfusion-ig` and associated with `xfusion-pub-subnet`
* **NAT Gateway:** `xfusion-natgw` in `Zonal` mode inside `xfusion-pub-subnet` with an Elastic IP
* **Verification Target:** Confirm `xfusion-natgw` reaches `Available` status, update the private route table (`0.0.0.0/0` $\rightarrow$ `xfusion-natgw`), and verify the test file appears in `xfusion-nat-11088`

---

## Step-by-Step Implementation

### Step 1: Create the Public Subnet (`xfusion-pub-subnet`)

* Opened the **VPC** dashboard, navigated to **Subnets**, and clicked **Create subnet**.
* Selected **`xfusion-priv-vpc`**, entered **`xfusion-pub-subnet`** as the subnet name, and assigned a valid non-overlapping CIDR block.

### Step 2: Create and Attach the Internet Gateway (`xfusion-ig`)

* From the **VPC** dashboard, navigated to **Internet gateways** and created **`xfusion-ig`**.
* Viewed the internet gateways list, selected **`xfusion-ig`**, and chose **Actions $\rightarrow$ Attach to VPC** to attach it to **`xfusion-priv-vpc`**.

### Step 3: Create Public Route Table (`xfusion-pub-rt`) and Associate Public Subnet

* Created route table **`xfusion-pub-rt`** inside **`xfusion-priv-vpc`**.
* Edited routes on **`xfusion-pub-rt`** to route **`0.0.0.0/0`** to Internet Gateway **`xfusion-ig`**.
* Updated subnet associations so **`xfusion-pub-subnet`** is associated with **`xfusion-pub-rt`**, then checked the **`xfusion-priv-vpc`** resource map to confirm **`xfusion-pub-subnet`** is recognized as a public subnet.

### Step 4: Provision Elastic IP and Create NAT Gateway (`xfusion-natgw`)

* Allocated an Elastic IP (either beforehand under **Elastic IPs** or during NAT Gateway creation) and navigated to **NAT gateways $\rightarrow$ Create NAT gateway**.
* Entered **`xfusion-natgw`** as the name, selected **`Zonal`** availability mode and **`xfusion-pub-subnet`**, associated the Elastic IP, created the NAT Gateway, and waited until its status became **`Available`**.

### Step 5: Update Private Route Table and Verify S3 Upload

* Navigated to **VPC $\rightarrow$ Route tables**, identified the route table associated with **`xfusion-priv-subnet`**, and verified/updated its subnet association under **Edit subnet associations** if needed.
* Opened **Routes $\rightarrow$ Edit routes** on the private route table and added/updated **`0.0.0.0/0`** to target NAT Gateway **`xfusion-natgw`**.
* Waited a few minutes for the cron job on **`xfusion-priv-ec2`** to run, then opened **Amazon S3** and inspected general purpose bucket **`xfusion-nat-11088`** to confirm the test file was uploaded.

---

## Verification & Results

* Confirmed **`xfusion-ig`** was attached to **`xfusion-priv-vpc`** and **`xfusion-pub-subnet`** was associated with **`xfusion-pub-rt`** routing `0.0.0.0/0` to **`xfusion-ig`**.
* Verified **`xfusion-natgw`** reached **`Available`** status in **`xfusion-pub-subnet`** and **`0.0.0.0/0`** on the private route table pointed to **`xfusion-natgw`**.
* Confirmed the test file uploaded by **`xfusion-priv-ec2`** appeared inside S3 bucket **`xfusion-nat-11088`**.

---

## Key Takeaways

* **Managed NAT vs. Self-Managed NAT Instance:** A managed NAT Gateway (`xfusion-natgw`) handles packet translation, scaling, and high availability within its Availability Zone without manual OS `iptables` or IP forwarding configuration.
* **Public Subnet Placement Requirement:** A NAT Gateway must live in a public subnet whose route table sends `0.0.0.0/0` to an attached Internet Gateway so outbound traffic from private subnets can traverse the internet cleanly.
