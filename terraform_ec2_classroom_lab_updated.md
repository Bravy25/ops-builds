# 🚀 Terraform + AWS EC2: Hands-On Classroom Lab

A beginner-friendly, step-by-step lab for learning how Terraform provisions and updates AWS EC2 infrastructure.

> **What you will build:** Two Amazon Linux 2023 EC2 instances, an AWS key pair, a security group, and an Nginx web server. You will use Terraform to create, update, verify, and destroy the infrastructure.

---

## 🎯 Learning objectives

By the end of this lab, you will be able to:

- Configure AWS credentials for Terraform using an IAM access key.
- Create an SSH key pair and register the public key in AWS.
- Write and initialize a Terraform configuration.
- Provision an EC2 instance.
- Update the configuration to create a second EC2 instance.
- Update a security group to allow HTTP traffic.
- Install and verify Nginx using EC2 user data.
- Inspect and destroy Terraform-managed infrastructure.

## 🧰 Prerequisites

- An AWS account with permission to create IAM access keys, EC2 instances, key pairs, and security groups.
- Windows 10/11 with PowerShell.
- Terraform CLI installed and available in `PATH`.
- AWS CLI installed and available in `PATH`.
- An SSH client. Windows OpenSSH is sufficient.
- A small amount of AWS budget. EC2, EBS, and public IPv4 usage may incur charges.

**Cost and safety note:** Use a lab or sandbox AWS account where possible. Check the current AWS pricing for your selected region and instance type. Always destroy resources when you finish.

---

## 1. ⚙️ Install and verify the tools

Open PowerShell and verify the installations:

```powershell
terraform version
aws --version
ssh -V
```

If a command is not recognised, install the relevant tool and reopen PowerShell.

## 2. 🔐 Create an IAM user and AWS access keys

Terraform needs credentials to call the AWS API. For this classroom exercise, create a dedicated IAM identity for the lab rather than using your AWS root account.

### 2.1 Open IAM in the AWS Console

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/).
2. Search for **IAM** and open the IAM service.
3. Select **Users** from the left navigation.
4. Choose **Create user**.
5. Enter a clear name, for example `terraform-lab-user`.
6. Continue through the setup.

### 2.2 Grant permissions

For a controlled classroom lab, attach permissions that allow the user to manage the EC2 resources used in this exercise. A simple teaching setup may use the AWS managed policy **AmazonEC2FullAccess**.

For a real environment, do not automatically grant broad permissions. Use a least-privilege custom policy scoped to the required actions and resources.

Complete the user creation process.

### 2.3 Create an access key

1. Open the newly created IAM user.
2. Select the **Security credentials** tab.
3. Find the **Access keys** section.
4. Choose **Create access key**.
5. Select the use case that best matches local development or CLI use, as presented by the console.
6. Acknowledge the recommendation and continue.
7. Create the access key.
8. Copy the **Access key ID** and **Secret access key**, or download the CSV.

⚠️ **Important security rules**

- The secret access key is shown only when it is created. Store it securely.
- Never share it in screenshots, classroom notes, GitHub, source code, or chat messages.
- Never commit AWS credentials to a Git repository.
- Do not use your AWS root account access keys.
- If a key is exposed, deactivate or delete it immediately and create a replacement.
- For production environments, prefer IAM roles, IAM Identity Center, or another supported short-lived credential method instead of long-lived IAM user keys.

### 2.4 Configure the AWS CLI

In PowerShell, run:

```powershell
aws configure
```

Enter the values when prompted:

```text
AWS Access Key ID [None]: PASTE_YOUR_ACCESS_KEY_ID
AWS Secret Access Key [None]: PASTE_YOUR_SECRET_ACCESS_KEY
Default region name [None]: ap-south-1
Default output format [None]: json
```

`ap-south-1` is the Mumbai region. You can choose another AWS region if required. Make sure you use the same region throughout the lab.

The AWS CLI stores the credentials in your local AWS configuration files, typically:

- `%UserProfile%\.aws\credentials`
- `%UserProfile%\.aws\config`

Terraform's AWS provider can use these credentials automatically through the standard AWS credential chain.

Verify that the credentials work:

```powershell
aws sts get-caller-identity
```

You should receive an account and identity response. If the command returns an authentication or access error, check the access key, secret key, region, and IAM permissions.

---

## 3. 🔑 Create an SSH key pair

In PowerShell, create an RSA key pair:

```powershell
ssh-keygen -t rsa -b 4096 -f "$env:USERPROFILE\.ssh\terraform-lab-key"
```

When prompted for a passphrase, you may set one for better protection or press Enter to leave it empty for this disposable lab.

This creates:

- Private key: `%UserProfile%\.ssh\terraform-lab-key`
- Public key: `%UserProfile%\.ssh\terraform-lab-key.pub`

⚠️ Never share or upload the private key. Only the `.pub` public key is registered with AWS.

---

## 4. 📁 Create the Terraform project

Create a working directory:

```powershell
mkdir terraform-ec2-lab
cd terraform-ec2-lab
```

Create a file named `main.tf`:

```powershell
notepad main.tf
```

Paste the following configuration.

### Stage 1: Create the first EC2 instance

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

# Find the latest Amazon Linux 2023 AMI for this region.
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Register the public SSH key with AWS.
resource "aws_key_pair" "lab_key" {
  key_name   = "terraform-lab-key"
  public_key = file(pathexpand("~/.ssh/terraform-lab-key.pub"))
}

# Allow SSH only from your current public IP.
# Replace the example address with your own public IP address.
resource "aws_security_group" "lab_sg" {
  name        = "terraform-lab-sg"
  description = "Security group for Terraform classroom lab"

  ingress {
    description = "SSH from my IP"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["203.0.113.10/32"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "terraform-lab-sg"
  }
}

resource "aws_instance" "web1" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.lab_key.key_name
  vpc_security_group_ids = [aws_security_group.lab_sg.id]

  tags = {
    Name = "Terraform-Web-Server-01"
  }
}

output "web1_public_ip" {
  value = aws_instance.web1.public_ip
}
```

**Before applying:** Replace `203.0.113.10/32` with your own public IPv4 address followed by `/32`. You can find your public IP using a trusted IP-checking service. Do not leave SSH open to the entire internet for a normal lab.

### Initialize and validate Terraform

```powershell
terraform init
terraform fmt
terraform validate
```

### Review the execution plan

```powershell
terraform plan
```

Read the plan. Terraform should indicate that it will create the key pair, security group, and first EC2 instance.

### Create the infrastructure

```powershell
terraform apply
```

Type `yes` when Terraform asks for confirmation.

After completion, Terraform prints the public IP address of the first EC2 instance.

### Connect to the first EC2 instance

Use the public IP shown in the Terraform output:

```powershell
ssh -i "$env:USERPROFILE\.ssh\terraform-lab-key" ec2-user@PUBLIC_IP
```

Replace `PUBLIC_IP` with the actual address. The default username for Amazon Linux 2023 is `ec2-user`.

Type `exit` to disconnect.

---

## 5. ➕ Update the configuration to create a second EC2 instance

Open `main.tf`:

```powershell
notepad main.tf
```

Add this resource below the first EC2 resource:

```hcl
resource "aws_instance" "web2" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.lab_key.key_name
  vpc_security_group_ids = [aws_security_group.lab_sg.id]

  tags = {
    Name = "Terraform-Web-Server-02"
  }
}

output "web2_public_ip" {
  value = aws_instance.web2.public_ip
}
```

Save the file and run:

```powershell
terraform fmt
terraform validate
terraform plan
```

Discuss the plan with the students. Terraform should identify that it needs to create one additional EC2 instance. It should not need to recreate the first instance.

Apply the change:

```powershell
terraform apply
```

Type `yes` when prompted.

You now have two EC2 instances.

---

## 6. 🌐 Open HTTP port 80

At this point, the security group allows SSH only. To make a web server reachable over HTTP, add this ingress rule inside the existing `aws_security_group "lab_sg"` resource:

```hcl
  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
```

HTTP is intentionally open to all IPv4 addresses so that the demonstration website can be visited from a browser. For real applications, restrict access where appropriate and consider HTTPS.

Run:

```powershell
terraform fmt
terraform validate
terraform plan
terraform apply
```

Terraform should update the security group in place. The EC2 instances should not need to be replaced for this security group rule change.

---

## 7. 🖥️ Install Nginx on the first EC2 instance

Add a `user_data` argument to the `aws_instance "web1"` resource:

```hcl
  user_data = <<-EOF
              #!/bin/bash
              dnf update -y
              dnf install -y nginx
              systemctl enable nginx
              systemctl start nginx
              echo "<h1>Hello from Terraform EC2 Web Server 01</h1>" > /usr/share/nginx/html/index.html
              EOF

  user_data_replace_on_change = true
```

The `user_data_replace_on_change = true` setting tells Terraform to replace the instance when its user data changes. This is useful for demonstrating the bootstrap process, but it can cause downtime and a new public IP. In production, plan instance replacement carefully.

Run:

```powershell
terraform fmt
terraform validate
terraform plan
terraform apply
```

Terraform may replace the first EC2 instance because the user data has changed and replacement-on-change is enabled. Confirm the plan before applying.

When the apply completes, copy the latest `web1_public_ip` output and open this address in your browser:

```text
http://PUBLIC_IP
```

You should see the Nginx test page.

### Optional: Install Nginx on the second instance too

Add the same `user_data` configuration to `aws_instance "web2"`, but change the HTML heading to:

```html
<h1>Hello from Terraform EC2 Web Server 02</h1>
```

Then run `terraform plan` and `terraform apply`. Review the plan because the configured replacement behavior may recreate the second instance.

---

## 8. 🔍 Useful Terraform commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize the working directory and download providers |
| `terraform fmt` | Format Terraform files |
| `terraform validate` | Check configuration syntax and consistency |
| `terraform plan` | Preview proposed infrastructure changes |
| `terraform apply` | Apply the configuration |
| `terraform show` | Display the current state |
| `terraform state list` | List resources tracked in state |
| `terraform output` | Display output values |
| `terraform destroy` | Remove Terraform-managed infrastructure |

## 9. 🧹 Destroy the lab resources

When the lesson is complete, run:

```powershell
terraform destroy
```

Review the resources Terraform plans to remove, then type `yes`.

Also review the EC2 console and confirm that the lab instances and security group have been removed. The EC2 key pair registered in AWS is also managed by this configuration and should be removed by Terraform.

Your local SSH key files and AWS CLI credentials are not removed by `terraform destroy`. Keep or delete them according to your lab security requirements. If the IAM access key was created only for this class, deactivate and delete it from IAM when it is no longer needed.

---

## 🧑‍🏫 Suggested classroom discussion

Ask students:

1. What is the difference between `terraform plan` and `terraform apply`?
2. Why do we register the SSH public key with AWS instead of uploading the private key?
3. What does the `data "aws_ami"` block do?
4. Why does Terraform create the security group before the EC2 instance?
5. What happens when we add the second EC2 resource?
6. Why does changing a security group rule usually update the security group without replacing the EC2 instance?
7. What is EC2 user data, and when does it run?
8. What is the purpose of Terraform state?
9. What is the difference between `terraform destroy` and manually terminating an EC2 instance?

## ✅ Lab completion checklist

- [ ] AWS IAM user and access key created for the lab
- [ ] AWS CLI configured and identity verified
- [ ] SSH key pair generated
- [ ] Terraform project initialized
- [ ] First EC2 instance created
- [ ] Second EC2 instance created
- [ ] HTTP port 80 allowed in the security group
- [ ] Nginx installed and web page verified
- [ ] Lab resources destroyed

---

## 📌 Important notes for instructors

- The AMI is discovered dynamically, so the configuration can find a current Amazon Linux 2023 image in the selected region.
- The sample uses `t3.micro`. Confirm its availability and pricing in your chosen region and account.
- The security group uses a placeholder SSH source IP. Students must replace it with their own public IP in CIDR `/32` format.
- The lab assumes the default VPC is available in the selected region. If the account has no default VPC, create or select a VPC and subnet, then configure the EC2 network settings accordingly.
- Terraform state can contain sensitive infrastructure details. Do not publish `terraform.tfstate` or `.terraform` contents to a public repository.
- For shared classroom repositories, add at least these entries to `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
crash.log
```

- Never place AWS access keys or private SSH keys in `main.tf`, `.tfvars`, or Git.
