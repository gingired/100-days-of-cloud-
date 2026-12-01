# Day 44: Implementing Auto Scaling for High Availability in AWS

## Overview

In this lab, I set up a highly available web application architecture in `us-east-1` combining an Application Load Balancer (`xfusion-alb`), a target group (`xfusion-tg`), an Auto Scaling Group (`xfusion-asg`), and an EC2 launch template (`xfusion-launch-template`) running Nginx. By chaining security groups from public HTTP traffic to EC2 instances, bootstrapping Nginx via User Data, and configuring CPU-based target tracking scaling alongside ELB health checks, I ensured resilient web serving and automatic capacity adjustment.

---

## Lab Requirements

* **Region:** `us-east-1` (N. Virginia) using the `default` VPC
* **Security Groups:** `xfusion-alb-sg` (HTTP port `80` from `0.0.0.0/0`) and `xfusion-ec2-sg` (HTTP port `80` from `xfusion-alb-sg`)
* **Launch Template:** `xfusion-launch-template` (`Amazon Linux 2023 (kernel-6.1)`, `t2.micro`, `xfusion-ec2-sg`, User Data installing, starting, and enabling `nginx`)
* **Target Group & ALB:** `xfusion-tg` and internet-facing `xfusion-alb` listening on port `80` across matching subnets
* **Auto Scaling Group:** `xfusion-asg` using `xfusion-launch-template` and `xfusion-tg`, with min `1`, desired `1`, max `2`, ELB health checks enabled, and target CPU utilization at `50%`
* **Verification Target:** Confirm `xfusion-alb` reaches `Active` status and its DNS name serves the default Nginx page

---

## Step-by-Step Implementation

### Step 1: Create Security Groups for the ALB and EC2 Instances

* Navigated to **EC2 $\rightarrow$ Security groups** in `us-east-1` and created two security groups under the `default` VPC.
* Created **`xfusion-alb-sg`** with description `Allow public HTTP access`, allowing inbound **HTTP** on port `80` from `0.0.0.0/0` and allowing all outbound traffic.
* Created **`xfusion-ec2-sg`** with description `Allow HTTP from ALB`, allowing inbound **HTTP** on port `80` from **`xfusion-alb-sg`** and allowing all outbound traffic.

### Step 2: Create Launch Template (`xfusion-launch-template`) with Nginx User Data

* Navigated to **EC2 $\rightarrow$ Launch templates** and clicked **Create launch template**.
* Named the template **`xfusion-launch-template`**, selected **Amazon Linux 2023 (kernel-6.1)** as the AMI, and set the instance type to **`t2.micro`**.
* Under **Network settings**, selected only **`xfusion-ec2-sg`** as the security group.
* In **Advanced details $\rightarrow$ User data**, added the startup script to update packages, install `nginx`, start the service, and enable it on boot (`dnf update -y`, `dnf install nginx -y`, `systemctl start nginx`, `systemctl enable nginx`), then created the launch template.

### Step 3: Create Target Group (`xfusion-tg`) and Application Load Balancer (`xfusion-alb`)

* Under **EC2 $\rightarrow$ Target groups**, created target group **`xfusion-tg`** with target type **Instance**, port `80`, `default` VPC, and `IPv4` address type.
* Under **EC2 $\rightarrow$ Load balancers**, created an **Application Load Balancer** named **`xfusion-alb`** with scheme **Internet-facing**, selected the `default` VPC and subnets, attached **`xfusion-alb-sg`**, and routed port `80` listener traffic to **`xfusion-tg`**.
* Waited for **`xfusion-alb`** to reach the **`Active`** state.

### Step 4: Create Auto Scaling Group (`xfusion-asg`) and Verify Web Access

* Navigated to **EC2 $\rightarrow$ Auto Scaling groups** and clicked **Create Auto Scaling group**.
* Named the group **`xfusion-asg`**, selected **`xfusion-launch-template`**, and chose the `default` VPC along with the same subnets used by **`xfusion-alb`**.
* Attached existing target group **`xfusion-tg`** and turned on **Elastic Load Balancer health check**.
* Configured capacity with minimum `1`, desired `1`, and maximum `2` instances, set a target tracking policy for average CPU utilization at **`50%`**, and created the Auto Scaling group.
* Located **`xfusion-alb`** in the load balancer dashboard and opened its DNS name in a browser to confirm the default Nginx page was served.

---

## Verification & Results

* Confirmed **`xfusion-alb-sg`**, **`xfusion-ec2-sg`**, **`xfusion-launch-template`**, **`xfusion-tg`**, **`xfusion-alb`**, and **`xfusion-asg`** were provisioned in `us-east-1` with matching subnets and port `80` routing.
* Verified **`xfusion-alb`** reached **`Active`** status and displayed the default Nginx landing page when accessed via its DNS name.

---

## Key Takeaways

* **Layered Security Group Chaining:** Allowing port `80` only from `xfusion-alb-sg` into `xfusion-ec2-sg` ensures web traffic reaches EC2 instances through the load balancer rather than bypassing it directly.
* **Automated Resilience & Scaling:** Pairing ELB health checks with CPU-based target tracking in an Auto Scaling Group keeps instances healthy and scales capacity between `1` and `2` nodes as demand shifts.
