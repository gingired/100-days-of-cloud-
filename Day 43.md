# Day 43: Scaling and Managing Kubernetes Clusters with Amazon EKS

## Overview

In this lab, I provisioned and configured a private Amazon EKS cluster (`datacenter-eks`) running Kubernetes `1.30` within the default VPC across availability zones `a`, `b`, and `c`, supported by a dedicated cluster IAM role (`eksClusterRole`). By keeping the cluster endpoint private and distributing networking across three availability zones, I established a high-availability Kubernetes control plane aligned with security and scalability standards.

---

## Lab Requirements

* **Cluster Name:** `datacenter-eks`
* **Cluster IAM Role:** `eksClusterRole` (`AWS service` $\rightarrow$ `EKS - cluster`)
* **Kubernetes Version:** `1.30`
* **Networking:** Default VPC with subnets across availability zones `a`, `b`, and `c`
* **Cluster Endpoint Access:** `Private`
* **Verification Target:** Confirm cluster status reaches `Active` and remains ready after stabilization

---

## Step-by-Step Implementation

### Step 1: Create the IAM Role for the EKS Cluster (`eksClusterRole`)

* Opened the **IAM** dashboard and selected **Roles** from the navigation menu.
* Clicked **Create role**, chose **AWS service** as the trusted entity type, and selected **EKS - cluster** under the use case section.
* Proceeded to **Name, review, and create**, entered **`eksClusterRole`** as the role name, and clicked **Create role**.

### Step 2: Configure Cluster Name, Role, and Kubernetes Version

* Opened the **EKS** dashboard, selected **Clusters** from the navigation menu, and clicked **Create cluster**.
* Selected **Custom configuration** under configuration options.
* Entered **`datacenter-eks`** as the cluster name and selected **`eksClusterRole`** for the cluster IAM role.
* Under Kubernetes version settings, selected version **`1.30`** and proceeded to **Step 2: Specify networking**.

### Step 3: Configure Multi-AZ Networking and Private Endpoint Access

* Selected the **default** VPC along with the security group and three subnets spanning availability zones `a`, `b`, and `c`.
* Under **Cluster endpoint access**, selected **`Private`** to restrict API server traffic from public exposure.

### Step 4: Review Add-Ons, Create Cluster, and Verify Status

* Kept the default add-ons selected on **Step 4: Select add-ons** and progressed to **Step 6: Review and create**.
* Reviewed the cluster configuration settings and clicked **Create cluster**.
* Waited for the cluster status to transition to **`Active`** and allowed a stabilization window before verifying readiness for workloads.

---

## Verification & Results

* Confirmed **`eksClusterRole`** was created and assigned to **`datacenter-eks`**.
* Verified **`datacenter-eks`** was provisioned with Kubernetes **`1.30`**, **Private** endpoint access, and default VPC subnets across availability zones `a`, `b`, and `c`.
* Confirmed the cluster reached **`Active`** status and was ready for workloads.

---

## Key Takeaways

* **Private Endpoint Security:** Setting cluster endpoint access to `Private` keeps Kubernetes control plane communication internal to the VPC, reducing public attack surface exposure.
* **Multi-AZ Resilience & Provisioning Lead Time:** Distributing subnets across availability zones `a`, `b`, and `c` improves fault tolerance, while provisioning EKS control planes takes extra time and benefits from waiting past `Active` before running workloads.
