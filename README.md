# Host-a-Website-Using-AWS-EC2

## 📌 Project Overview

In this project, I launched a Linux-based virtual server using **Amazon EC2 (Elastic Compute Cloud)** and hosted a static website using **Apache HTTP Server**.

The main objective was to gain practical knowledge of AWS EC2, Linux server administration, networking, Security Groups, and website hosting in the AWS Cloud.

## 🎯 Project Objectives

- Understand Amazon EC2 and its functionality.
- Launch and configure a Linux EC2 instance.
- Understand AMI and EC2 instance types.
- Connect to a Linux server using SSH.
- Configure AWS Security Groups.
- Install and configure Apache Web Server.
- Create and host a custom HTML website.
- Access a website through an EC2 Public IPv4 address.

## 🛠️ Technologies & Services Used

| Technology / Service | Purpose |
|---|---|
| AWS EC2 | Virtual Linux server |
| Amazon Linux 2023 | Operating system |
| Apache HTTP Server | Web server |
| Security Groups | Network traffic control |
| SSH | Remote server connection |
| HTML | Website structure |
| CSS | Website styling |
| PowerShell | SSH connection from Windows |

## 🏗️ Project Architecture

**Architecture Flow:**

User Browser → Internet → Internet Gateway → VPC Route Table → Public Subnet → Security Group → EC2 Instance → Apache Web Server → HTML Website

## ⚙️ Implementation Steps

### Step 1: Launch EC2 Instance

- Opened the AWS Management Console.
- Navigated to Amazon EC2.
- Selected Amazon Linux 2023 AMI.
- Configured an eligible EC2 instance type.
- Created an RSA key pair and downloaded the `.pem` file.
- Configured EBS storage.

### Step 2: Configure Security Group

Created a Security Group with the following inbound rules:

| Type | Port | Source | Purpose |
|---|---|---|---|
| SSH | 22 | My IP | Remote Linux access |
| HTTP | 80 | 0.0.0.0/0 | Website access |

### Step 3: Connect to EC2 Using SSH

Connected to the EC2 Linux instance from Windows PowerShell.

```bash
ssh -i "MYINSTANCE2.pem" ec2-user@YOUR_PUBLIC_DNS
```

### Step 4: Update Linux Packages

```bash
sudo dnf update -y
```

### Step 5: Install Apache Web Server

```bash
sudo dnf install httpd -y
```

### Step 6: Start and Enable Apache

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

### Step 7: Create a Custom Website

Apache default document root:

```bash
/var/www/html/
```

Created an HTML file:

```bash
cd /var/www/html/
sudo nano index.html
```

Added custom HTML and CSS code to create a website.

### Step 8: Restart Apache

```bash
sudo systemctl restart httpd
```

### Step 9: Access the Website

Copied the EC2 Public IPv4 address and opened it in a web browser.

```text
http://YOUR_EC2_PUBLIC_IP
```

Successfully accessed the website hosted on AWS EC2.

## 🐧 Important Linux Commands

| Command | Description |
|---|---|
| `whoami` | Displays current user |
| `hostname -I` | Displays private IP addresses |
| `cat /etc/os-release` | Checks Linux distribution |
| `sudo dnf update -y` | Updates packages |
| `sudo dnf install httpd -y` | Installs Apache |
| `sudo systemctl start httpd` | Starts Apache |
| `sudo systemctl enable httpd` | Enables Apache at boot |
| `sudo systemctl status httpd` | Checks Apache status |
| `sudo systemctl restart httpd` | Restarts Apache |
| `curl -I http://localhost` | Checks HTTP response |
| `sudo ss -tulnp` | Checks listening ports |

## 📚 AWS Concepts Learned

1. **EC2:** Understanding virtual servers in AWS.
2. **AMI:** Understanding machine images used to launch instances.
3. **Instance Types:** Understanding CPU and memory configurations.
4. **Key Pairs:** Secure authentication using SSH.
5. **Security Groups:** Controlling inbound and outbound traffic.
6. **VPC:** Understanding virtual private networks.
7. **CIDR:** Understanding IP address ranges.
8. **Subnets:** Dividing a VPC into smaller networks.
9. **Internet Gateway:** Connecting a VPC to the internet.
10. **Route Tables:** Managing network traffic routes.
11. **Public and Private IP:** Understanding network communication.
12. **EBS:** Understanding persistent block storage.

## 📸 Project Screenshots

Screenshots demonstrate the actual implementation and successful deployment.

Add your screenshots inside the `screenshots/` directory.

Example:

### 1. EC2 Instance Running
![EC2 Instance](screenshots/01-ec2-instance.png)

### 2. Security Group Configuration
![Security Group](screenshots/02-security-group.png)

### 3. Linux Terminal
![Linux Terminal](screenshots/03-linux-terminal.png)

### 4. Apache Installation
![Apache Installation](screenshots/04-apache-installation.png)

### 5. Apache Service Running
![Apache Running](screenshots/05-apache-running.png)

### 6. Successfully Hosted Website
![Hosted Website](screenshots/06-live-website.png)

## 🔐 Security Best Practices

- Restricted SSH access to my own IP address.
- Allowed HTTP traffic for public website access.
- Kept the private SSH key secure.
- Did not upload AWS credentials or private keys to GitHub.
- Terminated unused EC2 resources after completing the project to avoid unnecessary charges.

## 🚀 What I Learned

Through this hands-on project, I gained practical experience in:

- Launching and managing AWS EC2 instances.
- Working with Linux servers.
- Connecting to cloud servers using SSH.
- Installing and managing Apache Web Server.
- Configuring network access through Security Groups.
- Understanding AWS VPC networking fundamentals.
- Hosting and accessing websites through public IP addresses.
- Managing and cleaning up AWS resources.

## 📝 Conclusion

Successfully deployed a static website using Amazon EC2 and Apache HTTP Server.

This project helped me build a strong foundation in AWS Cloud Computing, Linux Administration, and Networking, which are essential skills for a career in Cloud Computing and DevOps.

**Project Level:** Beginner  
**Category:** AWS | Cloud Computing | Linux | DevOps
