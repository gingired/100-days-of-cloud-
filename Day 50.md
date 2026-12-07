# Day 50: Expanding EC2 Instance Storage for Development Needs

## Overview

In this lab, I expanded the EBS root volume attached to development EC2 instance `nautilus-ec2` from `8 GiB` to `12 GiB` and extended the OS partition and filesystem without interrupting running workloads. After modifying the volume in the AWS console, connecting via SSH using `/root/nautilus-keypair.pem`, growing the `xvda1` partition with `growpart`, and expanding the `xfs` root filesystem with `xfs_growfs`, the full `12G` capacity became immediately available on `/`.

---

## Lab Requirements

* **Target EC2 Instance:** `nautilus-ec2`
* **SSH Key Pair:** `/root/nautilus-keypair.pem` on the `aws-client` host
* **EBS Volume Expansion:** Increase attached volume size from `8 GiB` to `12 GiB`
* **OS Partition & Filesystem:** Grow the root partition (`xvda1`) and filesystem mounted at `/` so `12G` is reflected and usable live
* **Verification Target:** Confirm volume modification status and verify `12G` size on `/` via `lsblk` and `df -hT`

---

## Step-by-Step Implementation

### Step 1: Identify Attached Volume and Modify Size to 12 GiB

* Opened the **Amazon EC2** console, selected **`nautilus-ec2`**, and inspected the attached EBS volume under the **Storage** tab.
* Selected the volume, chose **Actions $\rightarrow$ Modify volume**, increased the size from `8 GiB` to **`12 GiB`**, and confirmed the state transitioned to optimization (`In-use - optimizing`).

### Step 2: Connect via SSH and Inspect Block Devices and Filesystem

* Connected from the `aws-client` host to `nautilus-ec2` using `/root/nautilus-keypair.pem` (`cp nautilus-keypair.pem .ssh/id_rsa` and `ssh ec2-user@<nautilus-vm-pub-ip>`).
* Checked block devices with `sudo lsblk` to confirm disk `xvda` showed `12G` while partition `xvda1` still showed `8G`, and ran `df -hT` to inspect the `xfs` filesystem mounted on `/`.

### Step 3: Grow Partition and Expand the XFS Filesystem

* Extended partition `1` on `/dev/xvda` live using `sudo growpart /dev/xvda 1`, then ran `sudo lsblk` to confirm `xvda1` reflected `12G`.
* Grew the root filesystem with `sudo xfs_growfs -d /` and verified with `df -hT` that `/` reported `12G` total capacity.

---

## Verification & Results

* Confirmed the EBS volume for **`nautilus-ec2`** was resized to **`12 GiB`**.
* Verified via `lsblk` and `df -hT` that partition **`xvda1`** and the **`xfs`** filesystem mounted on **`/`** expanded from `8.0G` to **`12G`** without downtime.

---

## Key Takeaways

* **Two-Stage Live Expansion (Volume + OS):** Increasing an EBS volume in AWS only expands the virtual block device; you must also grow the partition (`growpart`) and expand the filesystem (`xfs_growfs` for XFS) inside the OS to use the added space.
* **Zero-Downtime Resizing:** Resizing EBS volumes and extending partitions/filesystems can be performed while an instance is running, avoiding service disruption during active development work.
