```markdown
# Day 30: Enable Internet Access for Private EC2 using NAT Instance

## Overview

In this lab, I configured and deployed a custom **NAT Instance** (`xgingi-nat-instance`) within a new public subnet (`xgingi-pub-subnet`) inside an existing private VPC (`xgingi-priv-vpc`). By configuring kernel IP forwarding, `iptables` masquerading, disabling source/destination checks, and updating the private subnet route table, I successfully enabled secure outbound internet access for `xgingi-priv-ec2` to upload test files to an S3 bucket (`xgingi-nat-18335`).

---

## Lab Requirements

- **Existing VPC:** `xgingi-priv-vpc`
- **Existing Private Subnet:** `xgingi-priv-subnet` (`10.1.1.0/24`)
- **Existing Private Instance:** `xgingi-priv-ec2`
- **Target S3 Bucket:** `xgingi-nat-18335`
- **New Public Subnet:** `xgingi-pub-subnet`
- **NAT Instance:** `xgingi-nat-instance` (Amazon Linux 2023 kernel-6.18 AMI, deployed in `xgingi-pub-subnet` with Auto-assign public IP enabled)
- **Internet Gateway:** `xgingi-pub-vpc-igw` attached to `xgingi-priv-vpc`

---

## Step-by-Step Implementation

### Step 1: Create the Public Subnet and Configure Internet Gateway

- Opened the **VPC Console** and chose **Create subnet**, selecting `xgingi-priv-vpc`.
- Named the subnet **`xgingi-pub-subnet`** and assigned a non-overlapping CIDR block.
- Created a new Internet Gateway named **`xgingi-pub-vpc-igw`** and attached it to `xgingi-priv-vpc`.
- Created/updated the route table **`xgingi-pub-vpc-rtb-public`** under `xgingi-priv-vpc`, routing outbound internet traffic (`0.0.0.0/0`) to `xgingi-pub-vpc-igw`.
- Associated `xgingi-pub-subnet` with `xgingi-pub-vpc-rtb-public` to convert it into a fully functional public subnet.

### Step 2: Launch and Configure the NAT Instance (`xgingi-nat-instance`)

- Launched an EC2 instance named **`xgingi-nat-instance`** using an **Amazon Linux 2023 kernel-6.18** AMI in `xgingi-priv-vpc` within `xgingi-pub-subnet` with **Auto-assign public IP** enabled.
- Configured a custom security group with the following rules:
  - **Inbound Rules:** HTTP and HTTPS from the private subnet CIDR range, and SSH from your network's IP range.
  - **Outbound Rules:** HTTP and HTTPS destined for `0.0.0.0/0`.
- **Disabled Source/Dest Check:** Navigated to `Instance > Actions > Networking > Change source/destination check` and set it to **Stop/Disable** (critical for NAT instances to forward packets not addressed to them).

### Step 3: Configure OS-Level NAT and IP Tables

- Connected to the NAT instance via SSH and configured IP routing:
  ```bash
  sudo yum install iptables-services -y
  sudo systemctl enable iptables
  sudo systemctl start iptables

```

* Enabled IP forwarding in the kernel configuration:
```bash
echo "net.ipv4.ip_forward = 1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

```


* Configured `iptables` to masquerade traffic originating from the private subnet (`10.1.1.0/24`):
```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -s 10.1.1.0/24 -j MASQUERADE
sudo service iptables save

```



### Step 4: Update Private Subnet Route Table

* Updated the route table associated with the private subnet (`xgingi-priv-subnet`) by adding a default route:
* **Destination:** `0.0.0.0/0`
* **Target:** Instance $\rightarrow$ `xgingi-nat-instance`



---

## Verification & Results

* Verified that internet access was successfully routed from the private EC2 instance (`xgingi-priv-ec2`) through the NAT instance (`xgingi-nat-instance`).
* Confirmed successful operation by checking the target S3 bucket (`xgingi-nat-18335`) to ensure the test file `xgingi-test.txt` was uploaded successfully.

---

## Key Takeaways

* **Cost-Effective NAT Alternative:** NAT instances provide a budget-friendly alternative to managed NAT Gateways by leveraging standard EC2 instances configured with `iptables` and kernel IP forwarding.
* **Critical NAT Settings:** Disabling source/destination checks on the NAT instance network interface is mandatory; otherwise, AWS packet-filtering will drop all forwarded traffic originating from private instances.

```

```

<img width="1467" height="590" alt="image" src="https://github.com/user-attachments/assets/838f4cb0-2409-4c21-b3ef-8fcc78a2d38c" />
<img width="1194" height="399" alt="image" src="https://github.com/user-attachments/assets/c0a9da5b-2b3b-41d1-a42a-f8339b4f6df3" />
<img width="965" height="742" alt="image" src="https://github.com/user-attachments/assets/8b9c8bcb-3470-4f83-8e93-41d61b5991d6" />
<img width="1468" height="689" alt="image" src="https://github.com/user-attachments/assets/affbccc5-5e5f-47ef-b8c6-d845a719b5ef" />


