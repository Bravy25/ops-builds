# 🚀 Terraform and AWS EC2: Complete Hands-On Classroom Guide

**Learn Infrastructure as Code by building AWS EC2 infrastructure step by step with Terraform.**

> 🖼️ This guide includes Mermaid diagrams. GitHub renders these diagrams directly in Markdown, so the visual explanations appear when the community reads this file on GitHub.

In this practical lab, you will install the required tools, configure AWS credentials, create an SSH key pair, and use Terraform to build and update EC2 infrastructure. You will start with one EC2 instance, add a second instance, open HTTP access, and deploy an Nginx web server.

---

## 🎯 Learning objectives

By completing this lab, you will learn how to:

1. Install and verify Terraform and AWS CLI on Windows.
2. Create an IAM user and generate AWS access keys.
3. Configure AWS CLI credentials using `aws configure`.
4. Generate an SSH key pair and register the public key with AWS.
5. Create and initialize a Terraform project.
6. Provision the first EC2 instance.
7. Update Terraform configuration to create a second EC2 instance.
8. Update a security group to allow HTTP traffic.
9. Install and test Nginx using EC2 user data.
10. Inspect, manage, and destroy Terraform infrastructure.


## 🖼️ Visual learning map

The diagrams in this guide use **Mermaid**. GitHub renders Mermaid diagrams directly inside Markdown files, so readers can view them visually on the repository page.

```mermaid
flowchart TD
    A["Prepare Windows workstation"] --> B["Install Terraform and AWS CLI"]
    B --> C["Create IAM user and access keys"]
    C --> D["Configure AWS CLI credentials"]
    D --> E["Generate local SSH key pair"]
    E --> F["Create Terraform project"]
    F --> G["Write main.tf"]
    G --> H["terraform init"]
    H --> I["terraform fmt and validate"]
    I --> J["terraform plan"]
    J --> K["terraform apply"]
    K --> L["Create first EC2 instance"]
    L --> M["Add second EC2 instance"]
    M --> N["Allow HTTP and configure Nginx"]
    N --> O["Test web server"]
    O --> P["terraform destroy"]
```

## 🧰 Prerequisites

- An AWS account.
- A Windows 10/11 computer.
- Internet access.
- Permission to create IAM users/access keys and EC2 resources in your AWS account.
- An SSH client. Windows OpenSSH is sufficient.
- A small AWS budget. EC2, EBS storage, and public IPv4 usage may incur charges.

> 💡 **Important:** Use an AWS Free Tier eligible account or a dedicated training/sandbox account where possible. Check current AWS pricing for your region and instance type. Remember to destroy the lab resources after the session.

---


---

# 🧠 Terraform Fundamentals: Understand What You Are Building

Before running the lab, understand these core Terraform concepts. They explain why each file, command, and AWS resource is used.

## 1. What is Infrastructure as Code?

Infrastructure as Code (IaC) means defining infrastructure in files instead of creating every resource manually through a graphical console.

For example, instead of manually opening the AWS Console and creating an EC2 instance, you describe the desired EC2 configuration in Terraform HCL. Terraform reads that configuration and communicates with AWS to create the resource.

```mermaid
flowchart LR
    A["Terraform configuration<br/>main.tf"] --> B["Terraform CLI"]
    B --> C["AWS Provider"]
    C --> D["AWS APIs"]
    D --> E["AWS infrastructure<br/>EC2, security groups, key pair"]
```

**Why is IaC useful?**

- Repeatability: the same configuration can be used to create similar environments.
- Version control: infrastructure changes can be reviewed and tracked in Git.
- Automation: infrastructure can be created and updated through commands or pipelines.
- Consistency: reduces differences caused by manual configuration.
- Review: `terraform plan` shows proposed changes before they are applied.

## 2. Terraform is declarative

Terraform is primarily declarative. You describe the desired end state, and Terraform determines the actions needed to reach it.

For example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = "t3.micro"
}
```

This describes an EC2 instance that should exist with the specified configuration. You do not write a step-by-step script saying how to click through the AWS Console.

## 3. Understand providers, resources, and data sources

| Terraform concept | Meaning | Example in this lab |
|---|---|---|
| Provider | Plugin that lets Terraform interact with a platform or service. | `hashicorp/aws` |
| Resource | Infrastructure object Terraform creates or manages. | `aws_instance`, `aws_security_group`, `aws_key_pair` |
| Data source | Reads information about an existing or discoverable object without creating it. | `data "aws_ami"` |
| Variable | Input value used to make configuration reusable. | Region or instance type |
| Output | Value Terraform displays after applying configuration. | EC2 public IP or SSH command |
| State | Terraform's record of resources it manages and their attributes. | `terraform.tfstate` |

### Resource versus data source

A resource manages an object:

```hcl
resource "aws_instance" "server_1" {
  # Configuration for an EC2 instance
}
```

A data source reads information about an object:

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
}
```

In this lab, Terraform looks up an Amazon Linux 2023 AMI and then uses its ID when creating EC2 instances.

## 4. Understand Terraform state

Terraform state maps the resources in your configuration to the real resources in AWS. Terraform uses state to understand what it manages and what changes are needed.

```mermaid
flowchart TD
    A["main.tf<br/>Desired configuration"] --> C["Terraform compares configuration and state"]
    B["terraform.tfstate<br/>Tracked resource information"] --> C
    C --> D["Refresh and evaluate remote objects"]
    D --> E["Generate execution plan"]
    E --> F["Apply approved changes"]
    F --> B
```

Important state-file rules:

- `terraform.tfstate` can contain sensitive values and infrastructure details.
- Do not commit state files to a public Git repository.
- Do not manually edit the state file.
- For team environments, use a properly secured remote backend with state locking where supported.
- Back up and protect state according to your organization's requirements.

## 5. Understand the Terraform workflow

The usual Terraform workflow is:

```mermaid
flowchart TD
    A["Write or update .tf files"] --> B["terraform init"]
    B --> C["terraform fmt"]
    C --> D["terraform validate"]
    D --> E["terraform plan"]
    E --> F{"Review the plan"}
    F -->|Approved| G["terraform apply"]
    F -->|Needs changes| A
    G --> H["Infrastructure updated"]
    H --> I["Inspect outputs and test"]
```

| Command | What it does |
|---|---|
| `terraform init` | Initializes the directory and installs provider plugins. |
| `terraform fmt` | Formats Terraform files consistently. |
| `terraform validate` | Checks configuration structure and consistency. |
| `terraform plan` | Previews proposed changes. |
| `terraform apply` | Applies the approved changes. |
| `terraform output` | Displays output values. |
| `terraform destroy` | Destroys managed infrastructure. |

**Important:** `terraform validate` does not prove that AWS credentials, permissions, quotas, AMI availability, or network settings are correct. `terraform plan` and an actual deployment test help reveal those environment-specific issues.



# 🛠️ Module 1: Environment Setup and Tool Installation

## Step 1: Install Terraform on Windows

There are two ways to install Terraform on Windows. Choose either Option A or Option B.

### Option A: Install using Windows Package Manager (`winget`)

Open **Command Prompt (CMD)** or **PowerShell** and run:

```cmd
winget install --id Hashicorp.Terraform
```

After installation, close the terminal and open a new CMD or PowerShell window.

### Option B: Download and install Terraform manually using CMD

1. Open **Command Prompt (CMD)**.
2. Create a directory for Terraform:

```cmd
mkdir C:\terraform
cd C:\terraform
```

3. Download the Terraform ZIP file:

```cmd
curl -O https://releases.hashicorp.com/terraform/1.9.3/terraform_1.9.3_windows_amd64.zip
```

4. Extract the ZIP file:

```cmd
powershell -Command "Expand-Archive -Path terraform_1.9.3_windows_amd64.zip -DestinationPath C:\terraform"
```

5. Add `C:\terraform` to your user PATH:

```cmd
setx PATH "%PATH%;C:\terraform"
```

6. Close CMD and open a **new CMD or PowerShell window**.

### Verify Terraform installation

Run:

```cmd
terraform --version
```

You should see the installed Terraform version.

## Step 2: Install AWS CLI

Open CMD or PowerShell and run:

```cmd
winget install Amazon.AWSCLI
```

Close the terminal and open a new one.

Verify the installation:

```cmd
aws --version
```

---

# 🔐 Module 2: Create AWS IAM User and Access Keys

Terraform needs AWS credentials to communicate with the AWS API and create infrastructure.

For this classroom exercise, create a dedicated IAM user for the lab. Do not use AWS root account access keys.

## Step 1: Open IAM in the AWS Console

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/).
2. Search for **IAM** using the AWS Console search bar.
3. Open the IAM service.
4. Select **Users** from the left-hand navigation menu.
5. Click **Create user**.

## Step 2: Create an IAM user

1. Enter a username, for example:

```text
terraform-student
```

2. Click **Next**.
3. In the permissions section, select the option to attach policies directly.
4. Search for the AWS managed policy:

```text
AmazonEC2FullAccess
```

5. Select the policy.
6. Click **Next**.
7. Review the details and create the user.

> ⚠️ `AmazonEC2FullAccess` grants broad EC2 permissions. It is used here to make the introductory lab easier to follow. Use a dedicated training account. In production, create a least-privilege policy that grants only the permissions required.

## Step 3: Create an access key

1. Open the IAM user you just created.
2. Select the **Security credentials** tab.
3. Scroll down to the **Access keys** section.
4. Click **Create access key**.
5. Select the use case that best matches local CLI or development-tool usage from the options shown by AWS.
6. Review the recommendation and acknowledge it to continue.
7. Click **Create access key**.
8. AWS displays two values:

   - **Access key ID**
   - **Secret access key**

9. Copy both values or download the CSV file.
10. Store them securely.

> 🔒 **Security rules**
>
> - The secret access key is displayed only when it is created. Store it securely.
> - Never share access keys in screenshots, classroom notes, GitHub, source code, or chat messages.
> - Never place AWS credentials directly inside `main.tf`.
> - Never create access keys for the AWS root user.
> - If a key is exposed, deactivate or delete it immediately and create a replacement.
> - For production environments, prefer IAM roles, IAM Identity Center, or another supported short-lived credential method instead of long-lived IAM user keys.

## Step 4: Configure AWS CLI credentials

Open CMD or PowerShell and run:

```cmd
aws configure
```

AWS CLI will ask for four values. Enter the values from the IAM access key you just created:

```text
AWS Access Key ID [None]: YOUR_ACCESS_KEY_ID
AWS Secret Access Key [None]: YOUR_SECRET_ACCESS_KEY
Default region name [None]: ap-southeast-1
Default output format [None]: json
```

For this lab, use:

```text
ap-southeast-1
```

This is the AWS Singapore region. Use the same region throughout the lab. If you choose another region, update the `region` value in `main.tf` as well.

AWS CLI normally stores the credentials locally in these Windows locations:

```text
%UserProfile%\.aws\credentials
%UserProfile%\.aws\config
```

Terraform's AWS provider can automatically read credentials configured through `aws configure`.

## Step 5: Verify AWS credentials

Run:

```cmd
aws sts get-caller-identity
```

If the configuration is successful, AWS returns information about the AWS account and IAM identity associated with your credentials.

If you receive an authentication or access error:

- Check that the Access Key ID and Secret Access Key were copied correctly.
- Confirm that the access key is active in IAM.
- Confirm that the IAM user has the permissions required for the lab.
- Confirm that the selected AWS region is correct.
- Check whether other AWS environment variables or credential sources are overriding the credentials configured with `aws configure`.

---

# 🔑 Module 3: Generate a Local SSH Key Pair

SSH keys allow you to connect securely to your EC2 instances.

Open **PowerShell** and run:

```powershell
ssh-keygen -t rsa -b 2048 -f "$env:USERPROFILE\.ssh\id_rsa" -N '""'
```

This creates two files in your Windows user profile:

| File | Purpose |
|---|---|
| `id_rsa` | Private key. Keep it secure and never share it. |
| `id_rsa.pub` | Public key. Terraform will register this key with AWS. |

The files are normally located at:

```text
C:\Users\<Username>\.ssh\id_rsa
C:\Users\<Username>\.ssh\id_rsa.pub
```

> ⚠️ Never share or upload your private key. Only the `.pub` public key is registered with AWS.

If you already have an SSH key at this location, do not overwrite it unless you understand the consequences. You can choose a different filename and use that same filename consistently in the Terraform configuration and SSH command.

---

# 📁 Module 4: Create the Terraform Project

Create a working directory for the Terraform project.

Open CMD or PowerShell and run:

```cmd
mkdir C:\terraform-lesson
cd C:\terraform-lesson
```

Create a file named `main.tf`:

```cmd
notepad main.tf
```

You will now build the Terraform configuration in three stages.

---

# 💻 Module 5: Build the Infrastructure Step by Step

## 📍 Stage 1: Create the First EC2 Instance

In this first stage, you will create:

- AWS provider configuration.
- Dynamic Amazon Linux 2023 AMI lookup.
- AWS key pair using your SSH public key.
- Security group allowing SSH traffic on port 22.
- One EC2 instance.

Paste the following complete configuration into `main.tf`:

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

# Find the latest Amazon Linux 2023 AMI.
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

# 1. Register the public SSH key in AWS.
resource "aws_key_pair" "demo_key" {
  key_name   = "classroom-ssh-key"
  public_key = file(pathexpand("~/.ssh/id_rsa.pub"))
}

# 2. Security group: allow SSH access.
resource "aws_security_group" "demo_sg" {
  name        = "demo_security_group"
  description = "Allow SSH inbound traffic"

  ingress {
    description = "SSH Access"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_PUBLIC_IP/32"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "demo_security_group"
  }
}

# 3. Provision the first EC2 instance.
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

### Important: Update your public IP address

Replace:

```hcl
cidr_blocks = ["YOUR_PUBLIC_IP/32"]
```

with your own public IPv4 address followed by `/32`.

For example, if your public IP address is `198.51.100.25`, use:

```hcl
cidr_blocks = ["198.51.100.25/32"]
```

The example address above is for illustration only. Use your actual public IP address.

This limits SSH access to your own IP address. Avoid opening SSH to `0.0.0.0/0` in normal use.

### Understand the Terraform configuration

| Configuration | Purpose |
|---|---|
| `terraform` | Defines Terraform and provider requirements. |
| `provider "aws"` | Configures the AWS provider and region. |
| `data "aws_ami"` | Finds an Amazon Linux 2023 AMI dynamically. |
| `aws_key_pair` | Registers your public SSH key with AWS. |
| `aws_security_group` | Defines the inbound and outbound network rules. |
| `aws_instance` | Creates the EC2 instance. |
| `output` | Displays useful information after Terraform applies the configuration. |

### Initialize Terraform

Run:

```cmd
terraform init
```

Terraform downloads the required AWS provider and initializes the working directory.

### Format and validate the configuration

```cmd
terraform fmt
terraform validate
```

### Review the execution plan

```cmd
terraform plan
```

Read the plan. Terraform should indicate that it will create the SSH key pair, security group, and first EC2 instance.

### Create the infrastructure

```cmd
terraform apply
```

Type:

```text
yes
```

when Terraform asks for confirmation.

After the apply completes, Terraform displays the output containing the first EC2 instance's public IP and SSH command.

### Connect to the first EC2 instance

Use the SSH command printed by Terraform, or run the following command after replacing `PUBLIC_IP` with the actual public IP:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_rsa" ec2-user@PUBLIC_IP
```

The default username for Amazon Linux 2023 is `ec2-user`.

When you have finished testing the connection, disconnect:

```bash
exit
```

---

## 📍 Stage 2: Update `main.tf` to Add a Second EC2 Instance

Now you will update the existing Terraform configuration to create a second EC2 instance.

Open `main.tf`:

```cmd
notepad main.tf
```

Add the following resource to the bottom of the file, below the first EC2 instance resource:

```hcl
# -----------------------------------------------------------
# ADDITION 1: Second EC2 Instance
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

Save the file.

### Review the changes

Run:

```cmd
terraform fmt
terraform validate
terraform plan
```

Discuss the plan with the students.

Terraform should identify that it needs to create one additional EC2 instance. The expected summary is:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

This means Terraform will create `server_2` while keeping `server_1` untouched.

### Apply the changes

```cmd
terraform apply
```

Type `yes` when prompted.

You now have two EC2 instances managed by Terraform.

---

## 📍 Stage 3: Open HTTP Port 80 and Install Nginx

Now update the security group and the first EC2 instance to turn it into a web server.

### Step 1: Add an HTTP ingress rule

Open `main.tf` and locate the existing resource:

```hcl
resource "aws_security_group" "demo_sg"
```

Inside that resource, add the following ingress block below the existing SSH ingress block:

```hcl
ingress {
  description = "HTTP Access"
  from_port   = 80
  to_port     = 80
  protocol    = "tcp"
  cidr_blocks = ["0.0.0.0/0"]
}
```

The security group now allows:

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH administration |
| 80 | TCP | HTTP web traffic |

HTTP is open to all IPv4 addresses so that the demonstration website can be visited from a browser. For real applications, restrict access where appropriate and use HTTPS.

### Step 2: Add the Nginx installation script to the first EC2 instance

Find the existing `aws_instance.server_1` resource.

Add the following `user_data` and `user_data_replace_on_change` arguments inside the resource:

```hcl
  # Install and configure Nginx automatically.
  user_data = <<-EOF
              #!/bin/bash
              dnf update -y
              dnf install -y nginx
              systemctl start nginx
              systemctl enable nginx
              echo "<h1>Hello from Terraform Web Server 1!</h1>" > /usr/share/nginx/html/index.html
              EOF

  user_data_replace_on_change = true
```

Your complete `aws_instance.server_1` resource should now look like this:

```hcl
resource "aws_instance" "server_1" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.demo_key.key_name
  vpc_security_group_ids = [aws_security_group.demo_sg.id]

  # Install and configure Nginx automatically.
  user_data = <<-EOF
              #!/bin/bash
              dnf update -y
              dnf install -y nginx
              systemctl start nginx
              systemctl enable nginx
              echo "<h1>Hello from Terraform Web Server 1!</h1>" > /usr/share/nginx/html/index.html
              EOF

  user_data_replace_on_change = true

  tags = {
    Name = "EC2-Instance-1"
  }
}
```

**What does this script do?**

| Command | Purpose |
|---|---|
| `#!/bin/bash` | Runs the script using Bash. |
| `dnf update -y` | Updates installed packages. |
| `dnf install -y nginx` | Installs the Nginx web server. |
| `systemctl start nginx` | Starts Nginx. |
| `systemctl enable nginx` | Enables Nginx at system startup. |
| `echo ... > index.html` | Creates a simple web page. |

`user_data_replace_on_change = true` tells Terraform to replace the instance when its user data changes. This helps ensure the updated bootstrap script runs on a fresh instance. Review the plan carefully because replacement can cause downtime and a new public IP address.

### Step 3: Add an HTTP output

Add this output block to the bottom of `main.tf`:

```hcl
output "server_1_web_url" {
  value = "http://${aws_instance.server_1.public_ip}"
}
```

### Step 4: Apply the changes

Run:

```cmd
terraform fmt
terraform validate
terraform plan
```

Review the plan. Terraform should show the security group update and the planned EC2 instance replacement caused by the user data change.

Apply the changes:

```cmd
terraform apply
```

Type `yes` when prompted.

### Step 5: Test the web server

After Terraform completes, copy the latest `server_1_web_url` output.

Open the URL in your browser:

```text
http://PUBLIC_IP
```

Replace `PUBLIC_IP` with the current public IP address shown by Terraform.

You should see:

```text
Hello from Terraform Web Server 1!
```

🎉 Congratulations! You have created and updated AWS infrastructure using Terraform and deployed a web server.

### Optional: Install Nginx on the second EC2 instance

You can also add the same `user_data` configuration to `aws_instance.server_2`.

Change the HTML heading to:

```html
<h1>Hello from Terraform Web Server 2!</h1>
```

Add the HTTP output for the second server if you want to display its URL:

```hcl
output "server_2_web_url" {
  value = "http://${aws_instance.server_2.public_ip}"
}
```

Run `terraform fmt`, `terraform validate`, `terraform plan`, and `terraform apply`. Review the plan carefully before applying.

---

# 🔍 Module 6: Useful Terraform Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the working directory and downloads required providers. |
| `terraform fmt` | Formats Terraform configuration files. |
| `terraform validate` | Checks configuration syntax and consistency. |
| `terraform plan` | Previews proposed infrastructure changes. |
| `terraform apply` | Applies the configuration and creates or updates resources. |
| `terraform show` | Displays the current state. |
| `terraform state list` | Lists resources tracked in the Terraform state. |
| `terraform output` | Displays output values. |
| `terraform destroy` | Removes Terraform-managed infrastructure. |

---

# 🚨 Module 7: Common Student Troubleshooting

| Issue / Error | Possible cause | Resolution |
|---|---|---|
| `InvalidClientTokenId` | Invalid credentials or terminal environment variables overriding file credentials. | Run `aws configure`, verify the credentials with `aws sts get-caller-identity`, and check for overriding AWS environment variables. |
| `InvalidParameterCombination` | An instance type is unavailable or unsuitable for the account or region. | Check instance type availability and use `t3.micro` if it is supported in your selected region. |
| `id_rsa.pub: no such file or directory` | The SSH key pair was not generated, or Terraform cannot find the public key file. | Generate the SSH key pair and check the path used in the `file()` function. |
| Terraform cannot find `~/.ssh/id_rsa.pub` | Terraform's `file()` function does not expand `~` like a shell. | Use `file(pathexpand("~/.ssh/id_rsa.pub"))`. |
| SSH connection times out | SSH ingress rule does not allow your current public IP, or the instance is not reachable. | Check the security group, public IP, route, and instance status. |
| Browser cannot open the website | HTTP port 80 is not allowed, Nginx is not running, or the instance has been replaced and its public IP changed. | Check the HTTP ingress rule, Nginx service, Terraform output, and current public IP. |
| AWS authentication fails | Access key is incorrect, inactive, or overridden by another credential source. | Check IAM access-key status, rerun `aws configure`, and verify with STS. |

### Windows SSH public-key path note

The Terraform `file()` function does not expand the `~` character in the same way as a command-line shell.

Use:

```hcl
public_key = file(pathexpand("~/.ssh/id_rsa.pub"))
```

This resolves the path under the current Windows user's home directory.

---

# 🧹 Module 8: Cleanup

When the lesson is complete, remove the infrastructure to avoid unnecessary AWS charges.

Run:

```cmd
terraform destroy
```

Terraform displays the resources it plans to remove.

Review the plan and type:

```text
yes
```

when prompted.

After the destroy operation completes:

1. Review the EC2 console and confirm that the lab instances have been terminated.
2. Confirm that the Terraform-managed security group and EC2 key pair have been removed.
3. Deactivate and delete temporary IAM access keys that are no longer required.
4. Keep or delete the local SSH key files according to your security requirements.

> 💡 `terraform destroy` removes Terraform-managed infrastructure. It does not remove the AWS CLI credentials stored on your computer, the IAM user, or your local SSH key files.

---

---


---

# 🧭 Terraform and AWS Visual Reference Diagrams

These diagrams summarize the hands-on stages in this lab. They are embedded as Mermaid source, which GitHub can render directly in the Markdown page.

## 1. AWS credential setup and authentication

```mermaid
flowchart TD
    A["AWS Management Console"] --> B["Create dedicated IAM lab user"]
    B --> C["Attach permissions for classroom exercise"]
    C --> D["Create access key"]
    D --> E["Configure AWS CLI with aws configure"]
    E --> F["Credentials stored in local AWS profile"]
    F --> G["Terraform AWS provider reads credentials"]
    G --> H["AWS API authentication"]
```

The access key ID identifies the credential. The secret access key proves possession of that credential. Treat the secret access key like a password. Do not put it in Terraform configuration, screenshots, Git, or shared class notes.

## 2. Terraform and AWS architecture

```mermaid
flowchart TB
    U["Student on Windows"] --> T["Terraform CLI"]
    T --> P["AWS Provider"]
    P --> API["AWS APIs"]
    API --> KP["EC2 Key Pair"]
    API --> SG["Security Group"]
    API --> EC1["EC2 Instance 1"]
    API --> EC2["EC2 Instance 2"]
    SG --> EC1
    SG --> EC2
    KP --> EC1
    KP --> EC2
```

## 3. SSH key-pair authentication

```mermaid
flowchart LR
    A["Windows workstation"] --> B["Generate SSH key pair"]
    B --> C["Private key<br/>id_rsa"]
    B --> D["Public key<br/>id_rsa.pub"]
    D --> E["Terraform registers public key in AWS"]
    E --> F["EC2 accepts matching public key"]
    C --> G["SSH client uses private key"]
    G --> F
    F --> H["Authenticated SSH session"]
```

The private key remains on your workstation. The public key is registered with AWS and placed into the instance's authorized access mechanism when EC2 launches.

## 4. Security group traffic flow

```mermaid
flowchart TD
    A["Internet / Student workstation"] --> B{"Inbound security group rules"}
    B -->|TCP 22 from YOUR_PUBLIC_IP/32| C["SSH administration"]
    B -->|TCP 80 from 0.0.0.0/0| D["HTTP web access"]
    C --> E["EC2 instance"]
    D --> E
    E --> F["Nginx web server"]
```

Port 22 is restricted to the student's public IP in this lab. Port 80 is opened to all IPv4 addresses for the public website demonstration. In production, review and restrict both ingress and egress rules according to the application requirements.

## 5. Stage 1: First EC2 instance

```mermaid
flowchart TD
    A["Stage 1 main.tf"] --> B["AWS provider and region"]
    B --> C["Look up Amazon Linux 2023 AMI"]
    C --> D["Register SSH public key"]
    D --> E["Create SSH security group"]
    E --> F["Create EC2 server_1"]
    F --> G["Display SSH connection output"]
```

## 6. Stage 2: Add a second EC2 instance

```mermaid
flowchart TD
    A["Existing Terraform configuration"] --> B["Add aws_instance.server_2"]
    B --> C["Run terraform fmt and validate"]
    C --> D["Run terraform plan"]
    D --> E{"Review proposed change"}
    E -->|One instance to add| F["terraform apply"]
    F --> G["server_1 remains managed"]
    F --> H["server_2 is created"]
```

The second stage demonstrates an important Terraform idea: you update the desired configuration, and Terraform calculates the difference. You do not need to recreate the first instance just because you added a second resource.

## 7. Stage 3: HTTP access and Nginx bootstrap

```mermaid
flowchart TD
    A["Update security group"] --> B["Allow inbound TCP 80"]
    C["Add user_data to server_1"] --> D["EC2 launches with bootstrap script"]
    D --> E["dnf installs Nginx"]
    E --> F["systemctl starts and enables Nginx"]
    F --> G["Create custom index.html"]
    B --> H["Browser can reach port 80"]
    G --> H
    H --> I["Test public web URL"]
```

## 8. Terraform user data execution

```mermaid
sequenceDiagram
    participant T as Terraform
    participant AWS as AWS EC2 API
    participant EC2 as EC2 Instance
    participant OS as Amazon Linux
    T->>AWS: Create or replace instance with user_data
    AWS->>EC2: Launch instance
    EC2->>OS: Run cloud-init user-data script
    OS->>OS: Update packages and install Nginx
    OS->>OS: Enable and start Nginx
    OS->>OS: Write index.html
    OS-->>T: Instance provisioning API operation completes
    Note over T,OS: Terraform does not automatically verify that the web application is ready
```

User data normally runs during the instance's first boot. Terraform completing an EC2 create operation does not necessarily mean the operating system bootstrap or Nginx installation has finished. Allow time for initialization and verify the service separately.

## 9. Terraform dependency graph

```mermaid
flowchart TD
    A["AWS provider"] --> B["AMI data lookup"]
    A --> C["EC2 key pair"]
    A --> D["Security group"]
    B --> E["EC2 server_1"]
    C --> E
    D --> E
    B --> F["EC2 server_2"]
    C --> F
    D --> F
    E --> G["SSH and web outputs"]
    F --> H["SSH and optional web outputs"]
```

Terraform infers dependencies from references. For example, the EC2 instance references the security group ID and key-pair name, so Terraform knows those objects must exist before it can create the instance.

## 10. Terraform destroy lifecycle

```mermaid
flowchart TD
    A["terraform destroy"] --> B["Terraform reads state and configuration"]
    B --> C["Build destruction plan"]
    C --> D["Review resources to be removed"]
    D --> E{"Confirm with yes?"}
    E -->|Yes| F["Delete EC2 instances"]
    F --> G["Delete security group and key pair"]
    G --> H["Terraform-managed lab infrastructure removed"]
    E -->|No| I["Cancel destruction"]
```

Destroying Terraform-managed infrastructure does not delete the IAM user, AWS CLI credentials on the workstation, or local SSH key files. Review the destroy plan before confirming.

## 11. Full classroom deployment lifecycle

```mermaid
flowchart TD
    A["Install Terraform and AWS CLI"] --> B["Create IAM access key"]
    B --> C["Configure AWS CLI"]
    C --> D["Generate SSH key pair"]
    D --> E["Write Stage 1 configuration"]
    E --> F["Create first EC2 instance"]
    F --> G["Add second EC2 instance"]
    G --> H["Open HTTP port 80"]
    H --> I["Add Nginx user data"]
    I --> J["Test website"]
    J --> K["Review resources and costs"]
    K --> L["terraform destroy"]
    L --> M["Verify cleanup"]
```

> 💡 **Teaching tip:** Before each `terraform apply`, ask students to predict what Terraform will add, change, replace, or destroy. Then compare their predictions with the actual `terraform plan` output.


# 📌 Additional Notes for Instructors

- The AMI is discovered dynamically, so Terraform can find a current Amazon Linux 2023 image in the selected region.
- The sample uses `t3.micro`. Confirm its availability and pricing in your selected region and AWS account.
- The security group uses a placeholder SSH source IP. Students must replace it with their own public IP in `/32` format.
- This lab assumes a default VPC is available in the selected region. If the account has no default VPC, create or select a VPC and subnet, then configure the EC2 network settings accordingly.
- Terraform state can contain sensitive infrastructure details. Do not publish `terraform.tfstate` or `.terraform` contents to a public repository.
- Never place AWS access keys or private SSH keys in `main.tf`, `.tfvars`, or Git.

For a shared classroom repository, add a `.gitignore` file with at least the following entries:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfplan
crash.log
```

## 🌟 Final reminder

Always review `terraform plan` before applying changes, protect your AWS credentials and SSH private key, and destroy lab resources when the exercise is complete.

Happy learning and happy building! 🚀

---

## ✍️ About the Author

**Created by Nuwan Kaushalya**  
**Senior SRE - Unix**

[LinkedIn: https://www.linkedin.com/in/nuwankaushalya](https://www.linkedin.com/in/nuwankaushalya)
