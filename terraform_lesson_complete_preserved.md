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


---

# 🔐 Additional Beginner Guide: Create Your AWS IAM Access Keys

This section expands the AWS credential step in Module 1. Follow it before running `aws configure`.

## Step A: Sign in to AWS

1. Open the [AWS Management Console](https://console.aws.amazon.com/).
2. Sign in to your AWS account.
3. In the top search bar, type **IAM**.
4. Select **IAM** from the results.

## Step B: Create a dedicated IAM user

For this classroom lab, create a separate IAM user instead of using your AWS root account.

1. In the IAM navigation menu, select **Users**.
2. Click **Create user**.
3. Enter a username, for example:

   ```text
   terraform-student
   ```

4. Click **Next**.
5. In the permissions section, choose the option to attach policies directly.
6. Search for and select **AmazonEC2FullAccess** for this introductory lab.
7. Click **Next**, review the details, and create the user.

> ⚠️ `AmazonEC2FullAccess` grants broad EC2 permissions. Use it only in a controlled training account. In production, create a least-privilege policy with only the permissions required for the task.

## Step C: Create an access key for the IAM user

1. Open the IAM user you just created.
2. Select the **Security credentials** tab.
3. Find the **Access keys** section.
4. Click **Create access key**.
5. Choose the use case that best matches local CLI or development-tool usage in the options AWS displays.
6. Review the recommendation, acknowledge it, and continue.
7. Click **Create access key**.
8. AWS displays two values:

   - **Access key ID**
   - **Secret access key**

9. Copy both values or download the CSV file.
10. Store them securely. The secret access key is shown only at creation time.

> 🔒 Never share your secret access key. Do not paste it into `main.tf`, upload it to GitHub, include it in screenshots, or send it in classroom chat. Never create access keys for the AWS root user. If a key is exposed, deactivate or delete it immediately.

## Step D: Configure the AWS CLI on Windows

Now return to **CMD** or **PowerShell** on your computer. Run:

```cmd
aws configure
```

Enter the values from the access key you just created:

```text
AWS Access Key ID [None]: YOUR_ACCESS_KEY_ID
AWS Secret Access Key [None]: YOUR_SECRET_ACCESS_KEY
Default region name [None]: ap-southeast-1
Default output format [None]: json
```

Use `ap-southeast-1` to match the original `main.tf` in this lesson. This is the AWS Singapore region. If you choose a different region, update the `region` value in `main.tf` as well.

AWS CLI saves the credentials locally, normally in:

```text
%UserProfile%\.aws\credentials
%UserProfile%\.aws\config
```

Terraform's AWS provider can automatically use credentials configured through `aws configure`.

## Step E: Verify that the credentials work

Run:

```cmd
aws sts get-caller-identity
```

If successful, AWS returns information about the account and IAM identity associated with your credentials.

If you receive an error:

- Check that the Access Key ID and Secret Access Key were copied correctly.
- Confirm that the access key is active in IAM.
- Confirm that the IAM user has the permissions needed for the lab.
- Confirm that the AWS region is correct.
- Check whether other AWS environment variables or credential sources are overriding the credentials configured with `aws configure`.

## 👩‍🎓 Student checklist

- [ ] Signed in to the AWS Management Console
- [ ] Opened IAM
- [ ] Created a dedicated IAM user
- [ ] Attached the training permissions
- [ ] Created an access key
- [ ] Saved the access key securely
- [ ] Ran `aws configure` on Windows
- [ ] Successfully ran `aws sts get-caller-identity`

---

# 🛠️ Additional Windows Path Troubleshooting

The original Terraform example contains:

```hcl
public_key = file("~/.ssh/id_rsa.pub")
```

Terraform's `file()` function does not expand `~` like a command-line shell. If Terraform reports that it cannot find the public key file, change that line to:

```hcl
public_key = file(pathexpand("~/.ssh/id_rsa.pub"))
```

This is an additional troubleshooting tip. The original example is preserved above.

# 🌐 Additional SSH Security Tip

The original security group example allows SSH from `0.0.0.0/0`, which makes port 22 reachable from any IPv4 address. This is convenient for a quick demonstration but is not recommended for normal use.

For a safer lab, replace the SSH CIDR with your own public IP address in `/32` format:

```hcl
cidr_blocks = ["YOUR_PUBLIC_IP/32"]
```

Replace `YOUR_PUBLIC_IP` with your actual public IPv4 address. Do not use the placeholder literally.

# 🧹 Additional Cleanup Reminder

After the lesson, run the original cleanup command:

```cmd
terraform destroy
```

Confirm that the EC2 instances and other Terraform-managed resources are removed. Also deactivate and delete temporary IAM access keys that are no longer required. `terraform destroy` does not remove the AWS CLI credentials stored on your computer or your local SSH key files.
