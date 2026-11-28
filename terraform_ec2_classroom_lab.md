# Terraform + AWS EC2 Classroom Lab

A beginner-friendly, incremental Terraform exercise for Windows
students. The class will create one EC2 instance, add a second instance,
then allow HTTP traffic and install Nginx on the first instance.

## Learning objectives

By the end of this lab, students will be able to:

1.  Install Terraform and AWS CLI on Windows.
2.  Configure AWS credentials.
3.  Generate an SSH key pair and register its public key with AWS.
4.  Create an EC2 instance using Terraform.
5.  Update Terraform configuration to add a second EC2 instance.
6.  Modify a security group to allow HTTP traffic.
7.  Use EC2 user data to install and start Nginx.
8.  Review Terraform plans and destroy resources when finished.

> **Cost warning:** EC2 instances, public IPv4 addresses, storage, and
> other AWS resources can incur charges. Use an account and instance
> type that are appropriate for your class, monitor the AWS billing
> dashboard, and run `terraform destroy` when finished.

------------------------------------------------------------------------

## Module 1: Install and configure the tools

### Step 1: Install Terraform

Open PowerShell or Command Prompt.

Using Windows Package Manager:

``` powershell
winget install --id Hashicorp.Terraform
```

Close the terminal, open a new one, and verify:

``` powershell
terraform --version
```

If `winget` is unavailable, install Terraform using the official
HashiCorp installation instructions:
https://developer.hashicorp.com/terraform/install

### Step 2: Install AWS CLI

``` powershell
winget install --id Amazon.AWSCLI
```

Open a new terminal and verify:

``` powershell
aws --version
```

### Step 3: Configure AWS credentials

Use an IAM identity with only the permissions required for this lab.
Avoid using AWS root-account access keys.

``` powershell
aws configure
```

Enter the access key, secret key, and default region. This lab uses:

``` text
Default region name: ap-southeast-1
Default output format: json
```

Verify the configured identity:

``` powershell
aws sts get-caller-identity
```

If this command fails, resolve the credentials or permissions issue
before continuing.

------------------------------------------------------------------------

## Module 2: Generate an SSH key pair

### Step 4: Create a key pair locally

Run in PowerShell:

``` powershell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\terraform_classroom"
```

You can press Enter to leave the passphrase empty for this disposable
classroom key, or set a passphrase if preferred.

The command creates:

-   `terraform_classroom` : private key. Keep this secret.
-   `terraform_classroom.pub` : public key. This is the key uploaded to
    AWS.

Copy only the public key into the Terraform project later. Never upload
or share the private key.

------------------------------------------------------------------------

## Module 3: Create the Terraform project

### Step 5: Create a working directory

``` powershell
mkdir C:\terraform-ec2-lab
cd C:\terraform-ec2-lab
Copy-Item "$env:USERPROFILE\.ssh\terraform_classroom.pub" .
```

The project directory should contain:

``` text
C:\terraform-ec2-lab
    main.tf
    terraform_classroom.pub
```

The private key remains in the user's `.ssh` directory.

> **AWS networking prerequisite:** This lab uses the account's default
> VPC and its default subnets. Confirm that a default VPC exists in
> `ap-southeast-1`. If your account does not have one, a VPC and subnet
> must be created or the EC2 networking configuration must be adapted.

------------------------------------------------------------------------

## Module 4: First deployment, one EC2 instance

### Step 6: Create the initial `main.tf`

Create a file named `main.tf` and paste the following complete
configuration:

``` hcl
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

# Find the latest Amazon Linux 2023 AMI in this region.
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023*-x86_64"]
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

# Register the locally generated public SSH key with AWS.
resource "aws_key_pair" "demo_key" {
  key_name   = "terraform-classroom-key"
  public_key = file("${path.module}/terraform_classroom.pub")
}

# Allow SSH access. Replace the example CIDR with your public IP.
resource "aws_security_group" "demo_sg" {
  name        = "terraform-classroom-sg"
  description = "Allow SSH access to classroom EC2 instances"

  ingress {
    description = "SSH from the instructor's public IP"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["YOUR_PUBLIC_IP/32"]
  }

  egress {
    description = "Allow outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "Terraform-Classroom-SG"
  }
}

# Create the first EC2 instance.
resource "aws_instance" "server_1" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.demo_key.key_name
  vpc_security_group_ids = [aws_security_group.demo_sg.id]

  tags = {
    Name = "EC2-Instance-1"
  }
}

output "server_1_public_ip" {
  description = "Public IP address of the first EC2 instance"
  value       = aws_instance.server_1.public_ip
}

output "server_1_ssh_command" {
  description = "SSH command for the first EC2 instance"
  value       = "ssh -i ~/.ssh/terraform_classroom ec2-user@${aws_instance.server_1.public_ip}"
}
```

**Before running Terraform:** Replace `YOUR_PUBLIC_IP/32` with the
instructor's public IPv4 address followed by `/32`, for example
`203.0.113.10/32`. Do not use the example address as your real IP.

### Step 7: Initialize Terraform

``` powershell
terraform init
```

This downloads and initializes the AWS provider.

### Step 8: Format and validate the configuration

``` powershell
terraform fmt
terraform validate
```

### Step 9: Review the execution plan

``` powershell
terraform plan
```

Explain to students that `terraform plan` previews the changes and does
not create the resources.

### Step 10: Create the first EC2 instance

``` powershell
terraform apply
```

Review the plan and type `yes` when prompted.

Expected result: Terraform creates the SSH key registration, security
group, and one EC2 instance.

Check the output:

``` powershell
terraform output
```

Connect from PowerShell using the private key:

``` powershell
ssh -i "$env:USERPROFILE\.ssh\terraform_classroom" ec2-user@PUBLIC_IP
```

Replace `PUBLIC_IP` with the first instance's actual public IP. The
first SSH connection may ask you to confirm the host fingerprint.

------------------------------------------------------------------------

## Module 5: Update `main.tf` to add a second EC2 instance

### Step 11: Add the second EC2 resource

Keep all existing configuration. Append this block to the bottom of
`main.tf`:

``` hcl
# Create the second EC2 instance.
resource "aws_instance" "server_2" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.demo_key.key_name
  vpc_security_group_ids = [aws_security_group.demo_sg.id]

  tags = {
    Name = "EC2-Instance-2"
  }
}

output "server_2_public_ip" {
  description = "Public IP address of the second EC2 instance"
  value       = aws_instance.server_2.public_ip
}

output "server_2_ssh_command" {
  description = "SSH command for the second EC2 instance"
  value       = "ssh -i ~/.ssh/terraform_classroom ec2-user@${aws_instance.server_2.public_ip}"
}
```

### Step 12: Review and apply the change

``` powershell
terraform fmt
terraform validate
terraform plan
```

Ask students to inspect the plan. It should show one resource to add,
with no changes or destruction to the existing first instance.

Apply the change:

``` powershell
terraform apply
```

Type `yes` when prompted.

Expected result: Terraform keeps the first EC2 instance and creates the
second one.

Check both outputs:

``` powershell
terraform output
```

------------------------------------------------------------------------

## Module 6: Open HTTP port 80 and install Nginx

At this point, two EC2 instances exist. The next change will open HTTP
access in the shared security group and install Nginx on the first
instance.

### Step 13: Add an HTTP ingress rule

Find the existing `aws_security_group` resource named `demo_sg` in
`main.tf`.

Inside that resource, add this second ingress block, keeping the
existing SSH ingress block:

``` hcl
  ingress {
    description = "Allow public HTTP traffic"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
```

HTTP is public in this demonstration. Do not expose administrative ports
such as SSH to the whole internet.

### Step 14: Add Nginx installation to the first EC2 instance

Find the existing `aws_instance` resource named `server_1`.

Add the following `user_data` and `user_data_replace_on_change`
arguments inside that resource. Keep its existing AMI, instance type,
key, security group, and tags.

``` hcl
  user_data_replace_on_change = true

  user_data = <<-EOF
              #!/bin/bash
              dnf update -y
              dnf install -y nginx
              systemctl enable --now nginx
              echo "<h1>Hello from Terraform Web Server 1!</h1>" > /usr/share/nginx/html/index.html
              EOF
```

`user_data_replace_on_change = true` tells Terraform to replace the
first EC2 instance if its user-data changes. This is useful for
demonstrating that the updated bootstrap script runs on a newly launched
instance. It can cause downtime and a new public IP address.

### Step 15: Add the web URL output

Add this output block to the bottom of `main.tf`:

``` hcl
output "server_1_web_url" {
  description = "HTTP URL of the first EC2 web server"
  value       = "http://${aws_instance.server_1.public_ip}"
}
```

### Step 16: Review and apply the changes

``` powershell
terraform fmt
terraform validate
terraform plan
```

Explain the plan before applying. Students should see the security group
being updated and the first EC2 instance being replaced because its user
data has changed. The second EC2 instance should remain.

Apply:

``` powershell
terraform apply
```

Type `yes` when prompted.

Wait a few minutes for the instance to launch and for the Nginx
installation to finish.

### Step 17: Test the web server

Display the URL:

``` powershell
terraform output -raw server_1_web_url
```

Open the resulting HTTP URL in a browser.

Expected page:

``` text
Hello from Terraform Web Server 1!
```

If the page does not load immediately, wait a little longer for the EC2
user-data script to complete. Check the instance's system log or
`/var/log/cloud-init-output.log` if troubleshooting is needed.

------------------------------------------------------------------------

## Module 7: Review and clean up

### Step 18: Review the final infrastructure

``` powershell
terraform state list
terraform output
```

Ask students to verify in the AWS Console:

-   Two EC2 instances exist.
-   The first instance has Nginx installed.
-   The security group allows SSH from the specified instructor IP.
-   The security group allows HTTP port 80.

### Step 19: Destroy the lab resources

When the exercise is complete:

``` powershell
terraform plan -destroy
terraform destroy
```

Review the destruction plan and type `yes` when prompted.

This removes the Terraform-managed EC2 instances, security group, and
AWS key-pair registration. The local SSH key files are not deleted.

------------------------------------------------------------------------

## Teaching checkpoints

  -----------------------------------------------------------------------
  Stage                               Expected infrastructure change
  ----------------------------------- -----------------------------------
  First `terraform apply`             Create the key pair registration,
                                      security group, and first EC2
                                      instance

  Second `terraform apply`            Add only the second EC2 instance

  Third `terraform apply`             Add HTTP ingress and replace the
                                      first EC2 instance to run updated
                                      user data

  `terraform destroy`                 Remove all Terraform-managed lab
                                      resources
  -----------------------------------------------------------------------

## Important notes for the instructor

-   The AWS region in this guide is `ap-southeast-1` (Singapore). The
    AMI lookup is dynamic and searches for the latest matching Amazon
    Linux 2023 image in that region.
-   The lab assumes a default VPC and default subnet are available. If
    not, configure networking explicitly.
-   `t3.micro` availability and pricing depend on the account, region,
    and current AWS offers. Check costs before the class.
-   The SSH ingress rule should use the instructor's public IP with
    `/32`. If students connect from different networks, update the rule
    to include the required trusted IP ranges.
-   HTTP port 80 is open to the public for this demonstration.
-   Terraform state can contain infrastructure details. Do not commit
    state files, private keys, or AWS credentials to source control.
-   Add a `.gitignore` file if the project will be placed in Git:

``` gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars
*.pem
terraform_classroom.pub
```

The public key is not a private secret, but excluding it from the
repository keeps the classroom project tidy. Never put the private key
in the project directory.

## Useful Terraform commands

``` powershell
terraform init       # Initialize the working directory
terraform fmt        # Format Terraform files
terraform validate   # Validate configuration
terraform plan       # Preview infrastructure changes
terraform apply      # Apply infrastructure changes
terraform output     # Display output values
terraform state list # List resources in state
terraform destroy    # Destroy managed infrastructure
```

**End of classroom lab.**
