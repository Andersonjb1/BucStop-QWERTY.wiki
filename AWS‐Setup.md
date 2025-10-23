# AWS EC2 Key Pair Setup

Key pairs are used to securely connect to your EC2 instances over SSH.  

---

## 1. What is a Key Pair?
- **Public key** → stored in AWS, attached to your instance.
- **Private key (.pem)** → downloaded **once** by you, used to prove your identity when connecting.
- Together, they form the secure handshake for SSH.

**Important:** If you lose the `.pem` file, you **cannot** SSH into your instance unless you replace the key pair. (Which is not easy)

---

## 2. Create a Key Pair

1. Go to **EC2 → Key Pairs** in the AWS Console.
2. Click **Create key pair**.
3. Enter a name (e.g., `BucStop`).
4. Select **RSA** or **ed25519** and **.pem** format.
5. Click **Create**.
6. A `.pem` file will be downloaded automatically — **store it securely**.

## 3. Already have a Key Pair? Import it.
1. Go to **EC2 → Key Pairs** in the AWS Console.
2. Click **Actions** → **Import Key Pair**
3. Enter a name → Click Browse and find your key.
4. Click **Import Key Pair**
5. The pair should be ready to use when creating an instance.

## 4. Using the Key Pair
1. Open a terminal 
2. Use the command below, adding your own key path and your instance's IP. 

```ssh -i <key path> ec2-user@<instance-public-ip>```

_This command can be found when clicking connect on an instance then clicking SSH_


# Security Group Setup for BucStop Web + Microservices

This guide explains how to configure an AWS Security Group so that:
- Only two CIDR blocks can reach the public website (ports 80/443).
- SSH access is restricted to a trusted IP.
- Microservices can communicate with each other internally (ports 8080–8084).

---

## Prerequisites
- AWS account with permissions to manage EC2 Security Groups.
- Security Group already created (or create a new one).
- Your own trusted IP address for SSH.

---

## Steps

### 1. Open Security Group in AWS Console
1. Navigate to **EC2 → Security Groups**.
2. Name the Security Group **BucStop**
3. Select the Security Group attached to your instance or create a new one.

---

### 2. Configure Inbound Rules

Add the following rules:

| Port(s)     | Protocol | Source            | Purpose                                      |
| ----------- | -------- | ----------------- | -------------------------------------------- |
| 22          | TCP      | `<your-ip>/32`    | Admin SSH access (replace with your IP)      |
| All Traffic | TCP      | `151.141.0.0/16`  | Allow web traffic from ETSU Wifi CIDR block  |
| All Traffic | TCP      | `216.145.70.0/23` | Allow web traffic from ETSU E-NET CIDR block |

---

### 3. Configure Outbound Rules
- Leave outbound rules as default (`All traffic → 0.0.0.0/0`).
- AWS Security Groups are **stateful**: return traffic is automatically allowed.

## 4. Make sure to save!
- When creating an instance your new security group should be available.


# BucStop EC2 Setup Guide

This document explains how to launch and configure the BucStop EC2 instance in AWS.  
It assumes you already have an AWS account, IAM permissions, a key pair, and a security group from the previous steps.

---

## 1. Launch the EC2 Instance

1. Go to **EC2 → Instances → Launch Instance**.
2. Name the instance: **BucStop**.
3. Choose an Ubuntu.
4. Select an instance type, `t3.micro` is the most up-to-date as of September 2025. **Currently, you have to use a `t3.large` instance for it to work.**
5. Attach a key pair:
   - Select existing BucStop keypair or see `1-Key-Pairs.md`.
6. Configure:
   - VPC: Leave as default.
   - Subnet: No Preference.
   - Availability Zone: No Preference.
   - Auto-assign Public IP: **Enabled**.
   - **Firewall**: Select Existing Security Group → BucStop or see `2-Security-Groups.md`
   - Storage: Leave as default.
7. Click **Launch**.

---

## 2. Connect to the Instance

1. Select the instance that was created.
2. Click **Connect** → **SSH Client**
3. Copy the example given, ie. ```ssh -i "BucStop.pem" ubuntu@ec2-54-224-120-40.compute-1.amazonaws.com```
4. From your terminal, enter what you just copied.
5. The server should use the key to log you in.

_Note: Make sure to cd into the location you saved your key or use the full path to the key in the command_

# AWS Elastic IP Setup Guide

An Elastic IP (EIP) provides a static public IPv4 address that persists across EC2 instance stops/starts and can be reassigned between instances.

## Why Use an Elastic IP?

- **Static IP**: Prevents your public IP from changing when you stop/start the instance
- **DNS Stability**: Allows you to point domain names to a fixed IP
- **High Availability**: Can quickly reassign to a backup instance during failures
- **Cost**: Free when attached to a running instance; $0.005/hour when unattached

## 1. Allocate an Elastic IP

### Via AWS Console
1. Navigate to **EC2 Dashboard** → **Network & Security** → **Elastic IPs**
2. Click **Allocate Elastic IP address**
3. Choose **Amazon's pool of IPv4 addresses** (default)
4. Add tags (optional):
   - Key: `Name`, Value: `BucStop-Production-EIP`
   - Key: `Environment`, Value: `Production`
5. Click **Allocate**
6. Note the allocated IP address (e.g., `3.82.21.195`)

## 2. Assign EIP with BucStop Instance

### In the AWS Console
1. Click into the EIP that was just created
2. Under **Resource Type** click instance
3. Move down the page, under **Instance** select the instance that was created for BucStop
4. Lastly, select the Private IP assigned to your instance

## All done
- See `5-Setting-Up-EC2-Environment` for the next steps


# Setting Up EC2 Environment

## 1. First Update the Server

```sudo apt update && sudo apt upgrade -y```

## 2. Install common tools

```sudo apt install -y git curl unzip```

## 3. Setup **Docker** (Copy & Paste Both Sets of Commands)
  *Link to official docs: https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository*

### 3.1 Add Docker's official GPG key:

sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

### 3.2 Add the repository to Apt sources:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

### 3.3 Install Docker Packages
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

### 3.4 Test if Docker is running
- Run the command: `sudo systemctl status docker`
- **Option 1:** If `docker.service` is enabled and active, you're good to continue (exit with q).
- **Option 2:** If `docker.service` is not enabled or active, run the following command:
  - ```sudo systemctl start docker```
- Now run a test container:
  - ```sudo docker run hello-world```
  - If all is well, you should get a _Hello from Docker!_ message.

# 4. Deploy Repo
1. ```git clone https://github.com/Andersonjb1/BucStop-QWERTY.git```
2. ```cd BucStop-QWERTY```

# 5. Setting Up Elastic IP
1. Under `Scripts > deploy.sh`, note the `PUBLIC_IP`
2. cd back into the BucStop-QWERTY directory
3. Run the following command, replacing PUBLIC_IP with the IP found in `deploy.sh` and ELASTIC_IP with the EIP you made in step 4 `4-Elastic-IP` - `grep -rl "[PUBLIC_IP]" . | xargs sed -i 's/[PUBLIC_IP]/[ELASTIC_IP]/g'`
   - _Note that in the `sed` command you must escape the "."_ (See example below)
   - EX Command: `grep -rl "3.232.16.65" . | xargs sed -i 's/3\.232\.16\.65/54.175.113.189/g'`

# 6. Build Application
```sudo env=containers docker compose up -d``` (-d runs the containers in the background)