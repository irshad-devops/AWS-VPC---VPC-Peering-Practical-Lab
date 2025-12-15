# AWS VPC & VPC Peering – Practical Lab

This repository documents my **study and hands-on practical lab** on AWS networking concepts, including **VPC**, **public & private subnets**, **Internet Gateway**, **Route Tables**, **NAT Gateway**, and **VPC Peering**.

---

## 1. AWS VPC (Virtual Private Cloud)

A **VPC** is an isolated virtual network in AWS used for **security, IP management, and network segmentation**.

### Why VPC is Required

* AWS environments may host **multiple applications, databases, and services**
* Increases chances of:

  * IP conflicts
  * Security threats
* VPC allows:

  * Network isolation
  * Controlled internet access
  * Secure communication between resources

---

## 2. VPC Architecture Overview

* **Public Subnet**

  * Accessible from the internet
  * Uses **Internet Gateway (IGW)**
  * Instances have public IPv4 addresses

* **Private Subnet**

  * No direct internet access
  * Uses **NAT Gateway** for outbound internet traffic only

* **Route Table**

  * Controls traffic flow between subnets, gateways, and the internet

---

## 3. Practical: Create a VPC

### Step 1: Create VPC

1. Go to **VPC Dashboard**
2. Click **Create VPC**
3. Select **VPC only (Customize VPC)**
4. Add **IPv4 CIDR block** (example):

   * `10.0.0.0/24` or `192.168.0.0/24`
5. Add **Tags**:

   * Key: `Name`
   * Value: `<your-vpc-name>`
6. Create VPC

---

## 4. Create Subnets (Public & Private)

1. Click **Subnets → Create subnet**
2. Select your **VPC**
3. Enter **Subnet name**
4. Select **Availability Zone**
5. Add **IPv4 CIDR block**
6. Create subnet

Repeat for both **public** and **private** subnets

---

## 5. Configure Route Table

Route tables decide which subnet has internet access.

### Associate Subnet with Route Table

1. Open **Route Tables**
2. Select your route table
3. Go to **Subnet associations**
4. Click **Edit subnet associations**
5. Select your **public subnet**
6. Save associations

---

## 6. Enable Public IP for Public Subnet

1. Go to **Subnets**
2. Select public subnet
3. Click **Actions → Edit subnet settings**
4. Enable **Auto-assign public IPv4 address**
5. Save

---

## 7. Create and Attach Internet Gateway

1. Go to **Internet Gateways**
2. Click **Create Internet Gateway**
3. Name the gateway
4. Select **Actions → Attach to VPC**
5. Attach your created VPC

---

## 8. Add Internet Gateway Route

1. Open **Route Table**
2. Go to **Routes → Edit routes**
3. Add route:

   * Destination: `0.0.0.0/0`
   * Target: **Internet Gateway**
4. Save routes

---

## 9. Traffic Flow Summary

```
Internet → Internet Gateway → Route Table → Subnet → VPC → EC2 Instance
```

---

## 10. VPC Peering (Connect Two VPCs)

### Example

* `prod-vpc`
* `test-vpc`

Allows **private communication** between VPCs.

---

### Step 1: Security Group Configuration

On EC2 instance (prod-vpc):

1. Go to **Security Groups → Inbound rules**
2. Add rule:

   * Type: All ICMP – IPv4
   * Source: `192.168.0.0/16`
3. Add another rule:

   * Type: All ICMP – IPv4
   * Source: `10.0.0.0/16`
4. Save rules

---

### Step 2: Create VPC Peering Connection

1. Go to **VPC → Peering Connections**
2. Click **Create peering connection**
3. Enter name
4. Select **Requester VPC** (prod-vpc)
5. Select **Accepter VPC** (test-vpc)
6. Create peering connection
7. Accept peering request

---

### Step 3: Update Route Tables

For **both VPCs**:

1. Open Route Table
2. Add route:

   * Destination: CIDR of other VPC
   * Target: VPC Peering Connection
3. Save routes

After this, instances in both VPCs can **ping each other**.

---

## 12. Repository Purpose

* Demonstrates AWS VPC networking concepts
* Practical lab documentation
* Useful for:

  * Students
  * Beginners in AWS
  * Interview preparation

---

