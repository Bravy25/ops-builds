# 🚀 Classroom Lab Guide: Infrastructure as Code (IaC) with Terraform & AWS

This guide walks through step-by-step how to install Terraform, configure AWS CLI credentials, generate local SSH keys, and iteratively build AWS EC2 infrastructure using **Terraform**.

---

## 🎯 Learning Objectives
1. Install and verify Terraform and AWS CLI on Windows.
2. Save persistent AWS credentials locally using `aws configure`.
3. Generate local SSH keys and attach them to EC2 instances.
4. **Iteratively update `main.tf`** to launch a single EC2 instance, add a second EC2 instance, and open HTTP web access.
5. Manage infrastructure using core Terraform commands (`init`, `plan`, `apply`, `destroy`).

---

## 🛠️ Module 1: Environment Setup & Tool Installation

### Step 1: Install Terraform on Windows

#### Option A: Using Windows Package Manager (`winget`) — Works in CMD & PowerShell
Open **Command Prompt (CMD)** or **PowerShell** and run:

```cmd
winget install --id Hashicorp.Terraform
```

#### Option B: Download & Extract via CMD (Command Line Only)
1. Open **CMD** and create a directory for Terraform:
   ```cmd
   mkdir C:\terraform
   cd C:\terraform
   ```
2. Download the official Terraform ZIP file using `curl`:
   ```cmd
   curl -O https://releases.hashicorp.com/terraform/1.9.3/terraform_1.9.3_windows_amd64.zip
   ```
3. Extract the ZIP file using PowerShell's expansion utility:
   ```cmd
   powershell -Command "Expand-Archive -Path terraform_1.9.3_windows_amd64.zip -DestinationPath C:\terraform"
   ```
4. Add `C:\terraform` to your User `PATH` permanently:
   ```cmd
   setx PATH "%PATH%;C:\terraform"
   ```
5. Close CMD and open a **new CMD or PowerShell window**.

#### Verify Installation:
```cmd
terraform --version
```

---

### Step 2: Install AWS CLI & Configure Credentials

1. Install AWS CLI:
   ```cmd
   winget install Amazon.AWSCLI
   ```
2. Open a new terminal window and configure persistent credentials:
   ```cmd
   aws configure
   ```
   Fill in your IAM Access Key ID, Secret Key, and default region (`ap-southeast-1` or `us-east-1`).

3. Verify connection:
   ```cmd
   aws sts get-caller-identity
   ```

---

## 🔑 Module 2: Generate Local SSH Key Pair

Run this command in PowerShell or CMD to generate an SSH key pair on your local machine:

```powershell
ssh-keygen -t rsa -b 2048 -f "$env:USERPROFILE\.ssh\id_rsa" -N '""'
```
* Generates **`id_rsa`** (Private Key) and **`id_rsa.pub`** (Public Key) in `C:\Users\<Username>\.ssh\`.

---

## 💻 Module 3: Step-by-Step Iterative Building of `main.tf`

Create a working directory for your Terraform project:
```cmd
mkdir C:\terraform-lesson
cd C:\terraform-lesson
```

---

### 📍 Step 3.1: Create Initial `main.tf` (1 EC2 + SSH Key + Port 22 Only)

Create a file named `main.tf` with the base provider, SSH key registration, security group (port 22 only), and **one EC2 instance**:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"
}

data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023*-x86_64"]
  }
}

# 1. Register Public SSH Key in AWS
resource "aws_key_pair" "demo_key" {
  key_name   = "classroom-ssh-key"
  public_key = file("~/.ssh/id_rsa.pub")
}

# 2. Security Group: Allow ONLY SSH (Port 22)
resource "aws_security_group" "demo_sg" {
  name        = "demo_security_group"
  description = "Allow SSH inbound traffic"

  ingress {
    description = "SSH Access"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# 3. Provision First EC2 Instance
resource "aws_instance" "server_1" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.demo_key.key_name
  vpc_security_group_ids = [aws_security_group.demo_sg.id]

  tags = {
    Name = "EC2-Instance-1"
  }
}

output "server_1_ssh" {
  value = "ssh -i ~/.ssh/id_rsa ec2-user@${aws_instance.server_1.public_ip}"
}
```

#### Commands to Execute:
```cmd
terraform init
terraform apply
```
*(Type `yes` when prompted and test SSH access in your terminal).*

---

### 📍 Step 3.2: Update `main.tf` to Add a Second EC2 Instance

Append the following code snippet to the bottom of `main.tf` to create a second EC2 instance:

```hcl
# -----------------------------------------------------------
# ADDITION 1: Second EC2 Instance Resource
# -----------------------------------------------------------
resource "aws_instance" "server_2" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.demo_key.key_name
  vpc_security_group_ids = [aws_security_group.demo_sg.id]

  tags = {
    Name = "EC2-Instance-2"
  }
}

output "server_2_ssh" {
  value = "ssh -i ~/.ssh/id_rsa ec2-user@${aws_instance.server_2.public_ip}"
}
```

#### Commands to Execute:
```cmd
terraform plan
terraform apply
```
* **Notice:** Terraform shows `Plan: 1 to add, 0 to change, 0 to destroy`. It creates only `server_2` while keeping `server_1` untouched!

---

### 📍 Step 3.3: Update `main.tf` to Open HTTP (Port 80) and Install Nginx

Now update the security group and `server_1` to turn it into an active web server.

#### 1. Add HTTP Ingress Rule to `aws_security_group.demo_sg`:
```hcl
  # ADD THIS BLOCK inside resource "aws_security_group" "demo_sg":
  ingress {
    description = "HTTP Access"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
```

#### 2. Add `user_data` script to `aws_instance.server_1`:
```hcl
# UPDATE resource "aws_instance" "server_1" by adding user_data:
resource "aws_instance" "server_1" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.demo_key.key_name
  vpc_security_group_ids = [aws_security_group.demo_sg.id]

  # Automated Web Server Installation
  user_data = <<-EOF
              #!/bin/bash
              dnf update -y
              dnf install -y nginx
              systemctl start nginx
              systemctl enable nginx
              echo "<h1>Hello from Terraform Web Server 1!</h1>" > /usr/share/nginx/html/index.html
              EOF

  tags = {
    Name = "EC2-Instance-1"
  }
}
```

#### 3. Add HTTP Output to `main.tf`:
```hcl
output "server_1_web_url" {
  value = "http://${aws_instance.server_1.public_ip}"
}
```

#### Commands to Execute:
```cmd
terraform apply
```
*(Type `yes` when prompted. Open the printed `server_1_web_url` in your browser to verify).*

---

## 🚀 Module 4: Cleanup

Tear down all provisioned resources to avoid cloud charges:

```cmd
terraform destroy
```

---

## 🚨 Common Student Troubleshooting

| Issue / Error | Cause | Resolution |
| :--- | :--- | :--- |
| `InvalidClientTokenId` | Active terminal session environment variables are overriding file credentials. | Run `aws configure` to verify credentials or clear session environment variables. |
| `InvalidParameterCombination` | Free tier issue with `t2.micro` in newer accounts. | Ensure `instance_type = "t3.micro"` is used. |
| `id_rsa.pub: no such file or directory` | SSH key pair was not generated prior to running Terraform. | Run `ssh-keygen -t rsa -b 2048 -f "$env:USERPROFILE\.ssh\id_rsa" -N '""'`. |
