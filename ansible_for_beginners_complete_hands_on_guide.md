# 🚀 Ansible for Beginners: Complete Hands-On Automation Lab

**A practical, step-by-step guide to configuration management and automation with Ansible**

In this lab, you will build an Ansible environment with **one Ansible control node and three managed Linux nodes**. You will install and configure Ansible, prepare SSH access, create inventories and playbooks, install Apache, manage Linux users and groups, grant sudo permissions, deploy web content, and protect sensitive information with Ansible Vault.

---

## 📚 Table of contents

1. Learning objectives
2. Lab architecture and requirements
3. Understand Ansible
4. Prepare the four Linux machines
5. Install Ansible on the control node
6. Prepare SSH authentication
7. Create the Ansible project
8. Create the inventory
9. Configure `ansible.cfg`
10. Test connectivity
11. Ad-hoc commands
12. Your first playbook
13. Install and configure Apache
14. Create user accounts and groups
15. Grant sudo permissions
16. Deploy a custom web page
17. Variables, facts, loops, and conditions
18. Handlers and templates
19. Ansible Vault and secrets
20. Ansible roles
21. Tags, check mode, diff, and idempotency
22. Useful Ansible commands
23. Troubleshooting
24. Practice challenges
25. Cleanup and security checklist
26. Optional Red Hat extension


## 🖼️ Visual learning map

The diagrams in this guide use **Mermaid**. GitHub renders Mermaid diagrams directly inside Markdown files, so readers can view the diagrams on the repository page without downloading separate images.

```mermaid
flowchart TD
    A["Prepare 4 Ubuntu VMs"] --> B["Install Ansible on control node"]
    B --> C["Create ansible automation user on web01, web02, web03"]
    C --> D["Generate SSH key on control node"]
    D --> E["Copy public key to all managed nodes"]
    E --> F["Create inventory and ansible.cfg"]
    F --> G["Test connectivity with ansible all -m ping"]
    G --> H["Run ad-hoc commands"]
    H --> I["Create and run playbooks"]
    I --> J["Apache, users, groups and sudo"]
    J --> K["Variables, templates, handlers and Vault"]
    K --> L["Roles, validation and practice challenges"]
```

---

## 🎯 Learning objectives

By completing this lab, you will learn how to:

- Explain Ansible architecture and agentless automation.
- Distinguish the control node from managed nodes.
- Install Ansible on Ubuntu.
- Prepare Linux nodes for SSH-based management.
- Create and use an inventory.
- Configure `ansible.cfg`.
- Test connectivity using the `ping` module.
- Run ad-hoc commands.
- Write and execute YAML playbooks.
- Install Apache and manage Linux services.
- Create users and groups across multiple servers.
- Grant and validate sudo access.
- Deploy files and web content.
- Use variables, facts, loops, conditions, handlers, and templates.
- Encrypt sensitive data using Ansible Vault.
- Organize automation into reusable roles.
- Use tags, check mode, diff mode, and idempotency.
- Troubleshoot common Ansible problems.

## 🧰 Prerequisites

- Basic Linux command-line knowledge.
- Basic understanding of SSH, users, groups, permissions, and package management.
- A computer capable of running four Linux virtual machines.
- VirtualBox, VMware, KVM, or another virtualization platform.
- Internet access for package installation.
- At least 8 GB RAM recommended for a lightweight four-VM lab. More memory is helpful.
- A host-only or private virtual network connecting all four VMs.

> 💡 This guide uses Ubuntu Server 24.04 LTS for the control node and all three managed nodes. Keeping the same distribution makes the first Ansible exercises easier to follow. A later extension demonstrates how to add a Red Hat Enterprise Linux node.

---

# 🗺️ Lab Architecture and Requirements

## 1. Machines used in this lab

| Machine | Hostname | Example IP | Role |
|---|---|---:|---|
| VM 1 | `ansible-control` | `192.168.56.10` | Ansible control node |
| VM 2 | `web01` | `192.168.56.11` | Managed node 1 |
| VM 3 | `web02` | `192.168.56.12` | Managed node 2 |
| VM 4 | `web03` | `192.168.56.13` | Managed node 3 |

These are example addresses from a private lab network. Use the IP addresses assigned by your hypervisor. All four machines must be able to communicate over the lab network.

## 2. Architecture diagram

```mermaid
flowchart TB
    A["Your Laptop / Workstation"]
    A --> C["Ansible Control Node<br/>Ubuntu Server 24.04<br/>192.168.56.10"]
    C -->|SSH + Ansible modules| N1["Managed Node 1<br/>web01<br/>192.168.56.11"]
    C -->|SSH + Ansible modules| N2["Managed Node 2<br/>web02<br/>192.168.56.12"]
    C -->|SSH + Ansible modules| N3["Managed Node 3<br/>web03<br/>192.168.56.13"]
```

## 3. How Ansible works

Ansible is agentless. You install Ansible on the control node. Managed nodes do not need a continuously running Ansible agent. The control node connects over SSH, transfers and executes the required modules, and collects the results.

```mermaid
sequenceDiagram
    participant U as Administrator
    participant C as Ansible Control Node
    participant N as Managed Linux Node
    U->>C: Run ansible-playbook site.yml
    C->>N: Connect over SSH
    C->>N: Execute required module
    N-->>C: Return ok / changed / failed
    C-->>U: Display execution summary
```

## 4. Important Ansible components

| Component | Explanation |
|---|---|
| Control node | Machine where Ansible is installed and commands are executed. |
| Managed node | Linux server that Ansible manages. |
| Inventory | List of managed hosts and groups. |
| Module | Unit of work, such as installing a package or creating a user. |
| Playbook | YAML file describing automation tasks. |
| Task | One action inside a play. |
| Play | Maps tasks to one or more hosts. |
| Role | Reusable structure for organizing tasks, variables, handlers, templates, and files. |
| Ansible Vault | Encrypts sensitive data such as passwords and API tokens. |
| Handler | A task that runs when notified, commonly used to restart or reload a service. |

---

# 🧠 Module 1: Understand Ansible

## What is Ansible?

Ansible is an automation tool used to configure systems, deploy applications, manage users, install packages, and perform repeatable IT operations.

Typical use cases include:

- Installing and updating software.
- Managing Linux users and groups.
- Configuring sudo permissions.
- Managing services.
- Deploying application files.
- Configuring web servers.
- Applying standard configurations to many servers.
- Automating routine system administration.

## Why use Ansible?

Imagine that you need to install Apache on 50 Linux servers. Without automation, you may need to connect to each server, install Apache, enable the service, and verify the configuration manually.

With Ansible, you describe the desired configuration once and apply it to all 50 servers.

## Ansible is agentless

Ansible normally uses SSH to manage Linux nodes. You do not need to install an Ansible agent on every managed Linux server.

Managed nodes generally need:

- SSH server running.
- A reachable network connection.
- A user account Ansible can log in as.
- Python available for most POSIX modules.
- Sufficient privileges for the requested operation.

---

# 🧱 Module 2: Prepare the Four Linux Machines

Complete these steps on all four virtual machines.

## Step 1: Install Ubuntu Server

Install Ubuntu Server 24.04 LTS on each VM.

Suggested VM resources:

| Resource | Control node | Each managed node |
|---|---:|---:|
| CPU | 2 vCPU | 1-2 vCPU |
| RAM | 2 GB | 1-2 GB |
| Disk | 20 GB | 15-20 GB |
| Network | Host-only / private lab network | Same network |

These are lab suggestions, not production sizing requirements.

During installation:

- Set a hostname.
- Create an initial administrator account.
- Enable OpenSSH server if the installer offers the option.
- Configure the VM network.
- Record the IP address.

Suggested hostnames:

- Control node: `ansible-control`
- Managed node 1: `web01`
- Managed node 2: `web02`
- Managed node 3: `web03`

## Step 2: Check the IP address

Run on each machine:

```bash
ip -br address
```

You can also use:

```bash
hostname -I
```

Record the actual IP address of each VM.

## Step 3: Set the hostname

Run the appropriate command on each VM.

On the control node:

```bash
sudo hostnamectl set-hostname ansible-control
```

On managed node 1:

```bash
sudo hostnamectl set-hostname web01
```

On managed node 2:

```bash
sudo hostnamectl set-hostname web02
```

On managed node 3:

```bash
sudo hostnamectl set-hostname web03
```

Verify:

```bash
hostnamectl
```

## Step 4: Update the operating system

Run on all four VMs:

```bash
sudo apt update
sudo apt upgrade -y
```

## Step 5: Ensure SSH server is installed on the managed nodes

Run on `web01`, `web02`, and `web03`:

```bash
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

The SSH service should be active.

## Step 6: Check network connectivity

From the control node, test each managed node:

```bash
ping -c 4 192.168.56.11
ping -c 4 192.168.56.12
ping -c 4 192.168.56.13
```

Replace the example IP addresses with your actual addresses.

If ping is blocked by a firewall, SSH may still work. Test SSH directly in a later step.

---

# ⚙️ Module 3: Install Ansible on the Control Node

All commands in this module are executed on `ansible-control`.

## Step 1: Update package information

```bash
sudo apt update
```

## Step 2: Install Ansible

For this Ubuntu classroom lab:

```bash
sudo apt install ansible -y
```

This installs Ansible and its dependencies from the configured Ubuntu repositories.

## Step 3: Verify the installation

```bash
ansible --version
```

You should see the Ansible version, Python version, configuration file location, and module search paths.

Check Python:

```bash
python3 --version
```

Check Ansible's installation path:

```bash
which ansible
```

## Step 4: Understand the main commands

| Command | Purpose |
|---|---|
| `ansible` | Runs ad-hoc commands against inventory hosts. |
| `ansible-playbook` | Executes playbooks. |
| `ansible-inventory` | Displays and validates inventory information. |
| `ansible-config` | Displays Ansible configuration settings. |
| `ansible-doc` | Displays module documentation. |
| `ansible-galaxy` | Manages roles and collections. |
| `ansible-vault` | Creates and manages encrypted Ansible content. |

---

# 🔐 Module 4: Prepare SSH Authentication

The control node needs to connect to all three managed nodes.

For this lab, create a dedicated automation account named `ansible` on each managed node.

## Step 1: Create the automation user on each managed node

Run these commands locally on `web01`, `web02`, and `web03`:

```bash
sudo adduser ansible
```

Follow the prompts to set a password. You can leave optional profile fields blank.

For the initial setup, allow the automation user to use sudo:

```bash
sudo usermod -aG sudo ansible
```

Check group membership:

```bash
id ansible
```

> 🔐 The password created here is for the local Linux account. Ansible will use SSH public-key authentication in this lab. Do not reuse a personal or production password.

## Step 2: Create an SSH key on the control node

Return to `ansible-control`.

Create the SSH directory if required:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Generate an Ed25519 key pair:

```bash
ssh-keygen -t ed25519 -C "ansible-control-lab"
```

When prompted for a file location, press Enter to use the default:

```text
/home/<your-user>/.ssh/id_ed25519
```

You may set a passphrase for additional protection. For a disposable isolated lab, students sometimes leave it empty to simplify the first exercise. For real environments, protect private keys with a passphrase or an approved SSH agent/key-management solution.

Check the files:

```bash
ls -l ~/.ssh/
```

You should see:

- `id_ed25519`: private key.
- `id_ed25519.pub`: public key.

Never copy the private key to the managed nodes or share it with others.

## Step 3: Copy the public key to each managed node

From the control node, run:

```bash
ssh-copy-id ansible@192.168.56.11
ssh-copy-id ansible@192.168.56.12
ssh-copy-id ansible@192.168.56.13
```

Enter the `ansible` user's password for each node when prompted.

If `ssh-copy-id` is not installed on your control node, install the OpenSSH client utilities:

```bash
sudo apt install openssh-client -y
```

## Step 4: Test SSH manually

From the control node:

```bash
ssh ansible@192.168.56.11
```

Then:

```bash
exit
```

Repeat for the other two nodes:

```bash
ssh ansible@192.168.56.12
ssh ansible@192.168.56.13
```

If key authentication is working, you should be able to connect without entering the account password each time. If your private key has a passphrase, you may be prompted for that passphrase unless an SSH agent is being used.

## Step 5: Test sudo on a managed node

Connect to one node:

```bash
ssh ansible@192.168.56.11
```

Run:

```bash
sudo -v
sudo whoami
```

Expected output from `sudo whoami`:

```text
root
```

Exit:

```bash
exit
```

Ansible will use privilege escalation with `become: true` for tasks that require elevated privileges.

---

# 📁 Module 5: Create the Ansible Project

On the control node, create a project directory:

```bash
mkdir -p ~/ansible-lab
cd ~/ansible-lab
```

Create directories for the project:

```bash
mkdir -p inventory playbooks group_vars host_vars roles files templates vault
```

Your project will gradually look like this:

```text
ansible-lab/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── group_vars/
│   └── all.yml
├── host_vars/
├── playbooks/
│   ├── ping.yml
│   ├── apache.yml
│   ├── users.yml
│   ├── sudo.yml
│   └── web-content.yml
├── files/
├── templates/
├── vault/
└── roles/
```

| Directory / file | Purpose |
|---|---|
| `ansible.cfg` | Project-level Ansible configuration. |
| `inventory/` | Host and group definitions. |
| `group_vars/` | Variables shared by inventory groups. |
| `host_vars/` | Variables for individual hosts. |
| `playbooks/` | YAML automation playbooks. |
| `files/` | Static files copied to managed nodes. |
| `templates/` | Jinja2 templates. |
| `roles/` | Reusable automation roles. |
| `vault/` | Encrypted variable files or other encrypted lab content. |

---

# 🗂️ Module 6: Create the Inventory

An inventory tells Ansible which systems it can manage.

Create the file:

```bash
nano inventory/hosts.ini
```

Add:

```ini
[webservers]
web01 ansible_host=192.168.56.11
web02 ansible_host=192.168.56.12
web03 ansible_host=192.168.56.13

[all:vars]
ansible_user=ansible
ansible_python_interpreter=/usr/bin/python3
```

Replace the example IP addresses with the actual IP addresses of your managed nodes.

### Understand the inventory

- `[webservers]` creates an inventory group named `webservers`.
- `web01`, `web02`, and `web03` are inventory host names.
- `ansible_host` specifies the address Ansible connects to.
- `ansible_user` specifies the remote Linux account.
- `ansible_python_interpreter` specifies the Python interpreter on the managed node.

Display the inventory:

```bash
ansible-inventory -i inventory/hosts.ini --list
```

Display it as a graph:

```bash
ansible-inventory -i inventory/hosts.ini --graph
```

Expected group structure:

```text
@all:
  |--@ungrouped:
  |--@webservers:
     |--web01
     |--web02
     |--web03
```

---

# ⚙️ Module 7: Configure ansible.cfg

Ansible supports configuration through `ansible.cfg`.

From the project root, create the file:

```bash
nano ansible.cfg
```

Add:

```ini
[defaults]
inventory = ./inventory/hosts.ini
remote_user = ansible
host_key_checking = True
interpreter_python = auto_silent
retry_files_enabled = False
timeout = 30
forks = 10

[privilege_escalation]
become = False
become_method = sudo
become_user = root
become_ask_pass = False
```

Save the file.

| Setting | Purpose |
|---|---|
| `inventory` | Default inventory file for this project. |
| `remote_user` | Default SSH user. |
| `host_key_checking` | Verifies SSH host keys. Keep enabled for normal secure use. |
| `interpreter_python` | Lets Ansible discover the Python interpreter. |
| `retry_files_enabled` | Disables old retry-file creation. |
| `timeout` | Connection timeout in seconds. |
| `forks` | Maximum number of parallel worker processes. |
| `become_method` | Uses sudo for privilege escalation. |
| `become_user` | Escalates to root. |

Check which configuration file Ansible is using:

```bash
ansible --version
```

Show the effective configuration:

```bash
ansible-config dump --only-changed
```

> 🔎 Ansible searches for configuration files in a defined order. A project-local `ansible.cfg` is convenient for a classroom project. Avoid placing a writable configuration file in an untrusted directory and running Ansible from it.

---

# 📡 Module 8: Test Connectivity

## Step 1: Ping all managed nodes

From the project directory:

```bash
ansible all -m ping
```

Expected result:

```text
web01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
web02 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
web03 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

The Ansible `ping` module is not an ICMP network ping. It checks whether Ansible can connect to the managed node and execute the module successfully.

## Step 2: Test only the webservers group

```bash
ansible webservers -m ping
```

## Step 3: Test one host

```bash
ansible web01 -m ping
```

## Step 4: Check host availability

```bash
ansible all -m command -a "hostname"
```

You should see each managed node's hostname.

---

# ⚡ Module 9: Ansible Ad-Hoc Commands

Ad-hoc commands are useful for one-time operations without creating a playbook.

General syntax:

```bash
ansible <host-pattern> -m <module> -a "<arguments>"
```

## Activity 1: Check uptime

```bash
ansible all -m command -a "uptime"
```

## Activity 2: Check disk usage

```bash
ansible all -m command -a "df -h"
```

## Activity 3: Check memory

```bash
ansible all -m command -a "free -h"
```

## Activity 4: Check hostname

```bash
ansible all -m command -a "hostname"
```

## Activity 5: Gather operating system information

```bash
ansible all -m setup
```

Limit the facts to distribution information:

```bash
ansible all -m setup -a "filter=ansible_distribution*"
```

## Activity 6: Create a directory

```bash
ansible all -m file -a "path=/opt/ansible-demo state=directory mode=0755" --become
```

## Activity 7: Install Apache

```bash
ansible all -m apt -a "name=apache2 state=present update_cache=yes" --become
```

## Activity 8: Start and enable Apache

```bash
ansible all -m service -a "name=apache2 state=started enabled=yes" --become
```

## Activity 9: Check Apache service status

```bash
ansible all -m command -a "systemctl is-active apache2"
```

> 💡 Ad-hoc commands are excellent for quick checks and small operations. For repeatable system configuration, use playbooks.

---

# 📝 Module 10: Your First Playbook

A playbook is a YAML file containing one or more plays. Each play targets hosts and defines tasks.

## Step 1: Create a simple playbook

```bash
nano playbooks/first-playbook.yml
```

Add:

```yaml
---
- name: My first Ansible playbook
  hosts: all
  gather_facts: true

  tasks:
    - name: Display a welcome message
      ansible.builtin.debug:
        msg: "Hello from Ansible!"

    - name: Display the managed node hostname
      ansible.builtin.debug:
        msg: "This server is {{ inventory_hostname }}"

    - name: Display operating system distribution
      ansible.builtin.debug:
        msg: "Operating system: {{ ansible_distribution }}"
```

## Step 2: Check playbook syntax

```bash
ansible-playbook playbooks/first-playbook.yml --syntax-check
```

## Step 3: Execute the playbook

```bash
ansible-playbook playbooks/first-playbook.yml
```

| Keyword | Meaning |
|---|---|
| `name` | Human-readable play or task name. |
| `hosts` | Inventory group or host pattern targeted by the play. |
| `gather_facts` | Collects system information before tasks. |
| `tasks` | List of tasks to execute. |
| `debug` | Displays messages or variable values. |

YAML uses indentation to represent structure. Use spaces, not tabs. Consistent two-space indentation is a good convention.

---

# 🌐 Activity 1: Install and Configure Apache

**Goal:** Install Apache on all three managed nodes, ensure the service starts automatically, and verify the web server.

On Ubuntu, the Apache package and service are named `apache2`.

## Step 1: Create the Apache playbook

```bash
nano playbooks/apache.yml
```

Add:

```yaml
---
- name: Install and configure Apache on all webservers
  hosts: webservers
  become: true
  gather_facts: true

  tasks:
    - name: Update APT package cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

    - name: Install Apache
      ansible.builtin.apt:
        name: apache2
        state: present

    - name: Ensure Apache is enabled and running
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true
```

## Step 2: Check the syntax

```bash
ansible-playbook playbooks/apache.yml --syntax-check
```

## Step 3: Run the playbook

```bash
ansible-playbook playbooks/apache.yml
```

Ansible connects to all three nodes and installs Apache.

## Step 4: Verify the service

```bash
ansible webservers -m command -a "systemctl is-active apache2"
```

## Step 5: Verify Apache from a browser

Open these URLs from a machine that can reach the lab network:

```text
http://192.168.56.11
http://192.168.56.12
http://192.168.56.13
```

Replace the example IP addresses with your actual node addresses.

If UFW is enabled on the managed nodes, allow HTTP traffic:

```bash
sudo ufw allow 80/tcp
```

### What did you learn?

- How to target an inventory group.
- How to use `become: true`.
- How to install packages with the `apt` module.
- How to manage services with the `service` module.
- How one playbook can configure multiple servers.

---

# 👥 Activity 2: Create User Accounts and Groups

**Goal:** Create user accounts and groups on all three managed nodes using Ansible.

For this activity, create:

- Group: `appadmins`
- User: `alice`
- User: `bob`
- User: `charlie`

## Step 1: Create the user-management playbook

```bash
nano playbooks/users.yml
```

Add:

```yaml
---
- name: Manage Linux users and groups
  hosts: webservers
  become: true
  gather_facts: false

  tasks:
    - name: Create the application administrators group
      ansible.builtin.group:
        name: appadmins
        state: present

    - name: Create Alice
      ansible.builtin.user:
        name: alice
        comment: Application Administrator
        shell: /bin/bash
        groups: appadmins
        append: true
        create_home: true
        state: present

    - name: Create Bob
      ansible.builtin.user:
        name: bob
        comment: Application Support
        shell: /bin/bash
        create_home: true
        state: present

    - name: Create Charlie
      ansible.builtin.user:
        name: charlie
        comment: Application Operator
        shell: /bin/bash
        create_home: true
        state: present
```

## Step 2: Run the playbook

```bash
ansible-playbook playbooks/users.yml
```

## Step 3: Verify users and groups

```bash
ansible webservers -m command -a "id alice" --become
ansible webservers -m command -a "id bob" --become
ansible webservers -m command -a "id charlie" --become
```

Check the group:

```bash
ansible webservers -m command -a "getent group appadmins"
```

Check home directories:

```bash
ansible webservers -m command -a "ls -ld /home/alice /home/bob /home/charlie"
```

### What did you learn?

- `group` creates and manages Linux groups.
- `user` creates and manages Linux user accounts.
- `groups` specifies supplementary groups.
- `append: true` adds the requested supplementary group without removing other supplementary group memberships.
- `create_home: true` creates the user's home directory.

> 🔐 This playbook creates accounts but does not set login passwords or distribute SSH keys. Passwords and authentication material should be handled separately and securely.

---

# 🛡️ Activity 3: Grant Sudo Permissions

**Goal:** Give selected users administrative access and verify the result.

This activity demonstrates two common methods:

1. Add a user to Ubuntu's `sudo` group.
2. Create a dedicated group and configure sudo permissions through `/etc/sudoers.d/`.

## Method A: Add Alice to the sudo group

On Ubuntu, members of the `sudo` group can use sudo according to the default sudoers configuration.

Create:

```bash
nano playbooks/sudo-group.yml
```

Add:

```yaml
---
- name: Grant sudo access to Alice
  hosts: webservers
  become: true
  gather_facts: false

  tasks:
    - name: Ensure Alice belongs to the sudo group
      ansible.builtin.user:
        name: alice
        groups: sudo
        append: true
        state: present
```

Run:

```bash
ansible-playbook playbooks/sudo-group.yml
```

Verify group membership:

```bash
ansible webservers -m command -a "id alice"
```

## Method B: Create a dedicated sudo group

Create a group named `linuxadmins` and grant members of that group sudo access.

Create:

```bash
nano playbooks/sudoers-group.yml
```

Add:

```yaml
---
- name: Configure dedicated Linux administrator group
  hosts: webservers
  become: true
  gather_facts: false

  tasks:
    - name: Create linuxadmins group
      ansible.builtin.group:
        name: linuxadmins
        state: present

    - name: Add Bob to linuxadmins
      ansible.builtin.user:
        name: bob
        groups: linuxadmins
        append: true
        state: present

    - name: Configure sudo access for linuxadmins
      ansible.builtin.copy:
        dest: /etc/sudoers.d/linuxadmins
        content: "%linuxadmins ALL=(ALL:ALL) ALL\n"
        owner: root
        group: root
        mode: "0440"
        validate: "/usr/sbin/visudo -cf %s"
```

Run:

```bash
ansible-playbook playbooks/sudoers-group.yml
```

The `validate` option checks the sudoers file with `visudo` before Ansible installs it.

## Verify sudo configuration

Check Bob's group membership:

```bash
ansible webservers -m command -a "id bob"
```

Check the sudoers file:

```bash
ansible webservers -m command -a "cat /etc/sudoers.d/linuxadmins" --become
```

Check sudo configuration syntax:

```bash
ansible webservers -m command -a "visudo -c" --become
```

### Test actual sudo access

A user's new supplementary group membership is applied to new login sessions. Open a fresh SSH session as Bob on one managed node:

```bash
ssh bob@192.168.56.11
```

If Bob has no SSH key or password configured, use an approved test authentication method or perform verification through a controlled lab account setup. Once logged in, run:

```bash
sudo whoami
```

Expected output after successful authentication:

```text
root
```

The `linuxadmins` rule requires a password by default. This is safer than granting passwordless sudo.

### Optional: Passwordless sudo for a disposable lab only

Passwordless sudo can be useful for a fully automated demonstration, but it weakens security. If you explicitly want to demonstrate it in an isolated disposable lab, the sudoers rule would be:

```text
%linuxadmins ALL=(ALL:ALL) NOPASSWD: ALL
```

Do not use this as a general production recommendation. Prefer narrow command permissions and normal sudo authentication.

### Important sudo lesson

Do not edit `/etc/sudoers` with a normal file-writing task without validation. A syntax error can break sudo access. Use a separate file in `/etc/sudoers.d/` and validate it with `visudo`.

---

# 🧾 Activity 4: Deploy a Custom Web Page

**Goal:** Replace the default Apache page with a custom page that identifies each managed node.

## Step 1: Create a web-content playbook

```bash
nano playbooks/web-content.yml
```

Add:

```yaml
---
- name: Deploy a custom Apache web page
  hosts: webservers
  become: true
  gather_facts: true

  tasks:
    - name: Deploy a host-specific index page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"
        content: |
          <!DOCTYPE html>
          <html>
          <head>
              <title>Ansible Automation Lab</title>
          </head>
          <body>
              <h1>Hello from {{ inventory_hostname }}</h1>
              <p>Managed by Ansible.</p>
              <p>Hostname: {{ ansible_hostname }}</p>
              <p>Operating System: {{ ansible_distribution }} {{ ansible_distribution_version }}</p>
          </body>
          </html>
      notify: Restart Apache

  handlers:
    - name: Restart Apache
      ansible.builtin.service:
        name: apache2
        state: restarted
```

## Step 2: Run the playbook

```bash
ansible-playbook playbooks/web-content.yml
```

## Step 3: Test each website

Open:

```text
http://192.168.56.11
http://192.168.56.12
http://192.168.56.13
```

Each web page should identify the server that delivered it.

### What is a handler?

A handler is a task that runs when another task notifies it. In this example, the Apache restart handler runs only when the web page file changes.

This avoids restarting Apache unnecessarily on every playbook run.

---

# 🧠 Module 11: Variables, Facts, Loops, and Conditions

## 1. Variables

Variables allow you to reuse values without repeating them throughout a playbook.

Create:

```bash
nano group_vars/all.yml
```

Add:

```yaml
---
apache_package: apache2
apache_service: apache2
web_root: /var/www/html
company_name: Example Training Lab
```

Use variables in a playbook:

```yaml
---
- name: Use variables to configure Apache
  hosts: webservers
  become: true

  tasks:
    - name: Install Apache package
      ansible.builtin.apt:
        name: "{{ apache_package }}"
        state: present

    - name: Ensure Apache service is running
      ansible.builtin.service:
        name: "{{ apache_service }}"
        state: started
        enabled: true
```

Run:

```bash
ansible-playbook playbooks/apache.yml
```

## 2. Facts

Facts are information collected from managed nodes, such as hostname, IP address, memory, operating system, and CPU details.

Create:

```bash
nano playbooks/facts.yml
```

Add:

```yaml
---
- name: Display managed node facts
  hosts: webservers
  gather_facts: true

  tasks:
    - name: Display hostname
      ansible.builtin.debug:
        var: ansible_hostname

    - name: Display distribution
      ansible.builtin.debug:
        var: ansible_distribution

    - name: Display IP addresses
      ansible.builtin.debug:
        var: ansible_all_ipv4_addresses

    - name: Display memory information
      ansible.builtin.debug:
        var: ansible_memtotal_mb
```

Run:

```bash
ansible-playbook playbooks/facts.yml
```

## 3. Loops

Loops let you perform the same task for multiple values.

Create:

```bash
nano playbooks/users-loop.yml
```

Add:

```yaml
---
- name: Create multiple Linux users using a loop
  hosts: webservers
  become: true

  vars:
    users_to_create:
      - alice
      - bob
      - charlie
      - david

  tasks:
    - name: Create users
      ansible.builtin.user:
        name: "{{ item }}"
        shell: /bin/bash
        create_home: true
        state: present
      loop: "{{ users_to_create }}"
```

Run:

```bash
ansible-playbook playbooks/users-loop.yml
```

## 4. Conditions

Conditions let Ansible execute tasks only when a condition is true.

Create:

```bash
nano playbooks/conditions.yml
```

Add:

```yaml
---
- name: Demonstrate Ansible conditions
  hosts: webservers
  gather_facts: true

  tasks:
    - name: Display Ubuntu message
      ansible.builtin.debug:
        msg: "This machine runs Ubuntu."
      when: ansible_distribution == "Ubuntu"

    - name: Display the operating system version
      ansible.builtin.debug:
        msg: "Ubuntu version is {{ ansible_distribution_version }}"
      when: ansible_distribution == "Ubuntu"
```

Run:

```bash
ansible-playbook playbooks/conditions.yml
```

---

# 🔔 Module 12: Handlers and Templates

## 1. Handlers

Handlers are useful for restarting or reloading services after a configuration change.

Example:

```yaml
---
- name: Configure Apache using a handler
  hosts: webservers
  become: true

  tasks:
    - name: Ensure Apache is installed
      ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true

    - name: Create a marker file
      ansible.builtin.copy:
        dest: /var/www/html/ansible-marker.txt
        content: "Managed by Ansible\n"
        mode: "0644"
      notify: Restart Apache

  handlers:
    - name: Restart Apache
      ansible.builtin.service:
        name: apache2
        state: restarted
```

## 2. Templates

Templates use Jinja2 syntax to create files with dynamic values.

Create a template:

```bash
nano templates/index.html.j2
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ page_title }}</title>
</head>
<body>
    <h1>Welcome to {{ inventory_hostname }}</h1>
    <p>Managed by Ansible.</p>
    <p>Environment: {{ environment_name }}</p>
    <p>Operating system: {{ ansible_distribution }}</p>
</body>
</html>
```

Create a playbook:

```bash
nano playbooks/template-web.yml
```

Add:

```yaml
---
- name: Deploy Apache page using a Jinja2 template
  hosts: webservers
  become: true
  gather_facts: true

  vars:
    page_title: Ansible Template Demo
    environment_name: Classroom Lab

  tasks:
    - name: Deploy the web page from a template
      ansible.builtin.template:
        src: ../templates/index.html.j2
        dest: /var/www/html/index.html
        owner: root
        group: root
        mode: "0644"
      notify: Reload Apache

  handlers:
    - name: Reload Apache
      ansible.builtin.service:
        name: apache2
        state: reloaded
```

Run:

```bash
ansible-playbook playbooks/template-web.yml
```

---

# 🔐 Module 13: Ansible Vault and Secrets

Ansible Vault encrypts sensitive information such as passwords, API tokens, and application credentials.

Never store real secrets in plain-text playbooks or public Git repositories.

## 1. Create an encrypted variables file

From the project directory:

```bash
mkdir -p vault
ansible-vault create vault/secrets.yml
```

Ansible prompts you to create a Vault password.

Inside the editor, add sample values:

```yaml
---
vault_database_username: appuser
vault_database_password: "CHANGE_THIS_TO_A_LAB_SECRET"
vault_api_token: "CHANGE_THIS_TO_A_LAB_TOKEN"
```

Save and exit. The file is now encrypted.

> 🔒 Use fictional values for this exercise. Do not use a real production password or API token in a classroom repository.

## 2. View an encrypted file

```bash
ansible-vault view vault/secrets.yml
```

You will be asked for the Vault password.

## 3. Edit an encrypted file

```bash
ansible-vault edit vault/secrets.yml
```

## 4. Encrypt an existing file

```bash
ansible-vault encrypt group_vars/all.yml
```

Only do this if you intentionally want to encrypt that file. It will no longer be readable as normal YAML until decrypted or read through Vault-aware Ansible commands.

## 5. Decrypt a file

```bash
ansible-vault decrypt vault/secrets.yml
```

Decryption writes the file back in plain text. Avoid leaving decrypted secrets in a shared or public project.

## 6. Run a playbook using Vault

For a playbook that loads the encrypted file, include:

```yaml
vars_files:
  - ../vault/secrets.yml
```

Create:

```bash
nano playbooks/vault-demo.yml
```

Add:

```yaml
---
- name: Read encrypted values
  hosts: localhost
  connection: local
  gather_facts: false

  vars_files:
    - ../vault/secrets.yml

  tasks:
    - name: Display the database username
      ansible.builtin.debug:
        msg: "Database username is {{ vault_database_username }}"

    - name: Confirm that a secret value is loaded without printing it
      ansible.builtin.debug:
        msg: "The database password variable is available."
      when: vault_database_password is defined
```

Run:

```bash
ansible-playbook playbooks/vault-demo.yml --ask-vault-pass
```

The playbook confirms that the password variable is loaded without printing the secret itself.

## 7. Use a Vault password file

For automation, Ansible can read a Vault password from a file. Such a file must be protected and must not be committed to source control.

For a local demonstration:

```bash
mkdir -p ~/.ansible
nano ~/.ansible/vault-password
chmod 600 ~/.ansible/vault-password
```

Enter your Vault password in the file and save it.

Run:

```bash
ansible-playbook playbooks/vault-demo.yml --vault-password-file ~/.ansible/vault-password
```

Do not put this password file inside a public repository.

## 8. Add sensitive paths to .gitignore

Create or update `.gitignore` in the project root:

```gitignore
*.retry
vault-password
.vault_pass
*.decrypted
```

A `.gitignore` file is not a substitute for access controls. Check every file before committing it.

### Vault security reminders

- Vault encrypts data at rest in the encrypted file.
- Keep the Vault password separate from the encrypted file.
- Do not print secrets using `debug`.
- Do not commit Vault password files.
- Limit who can read decrypted files.
- Consider an external secrets manager for production systems.
- Encryption does not protect a secret after it has been decrypted on a compromised machine.

---

# 🧩 Module 14: Ansible Roles

Roles help organize automation into reusable components.

A role commonly contains:

```text
roles/
└── apache/
    ├── defaults/
    │   └── main.yml
    ├── files/
    ├── handlers/
    │   └── main.yml
    ├── meta/
    ├── tasks/
    │   └── main.yml
    ├── templates/
    ├── vars/
    │   └── main.yml
    └── README.md
```

## 1. Create the role structure

From the project directory:

```bash
ansible-galaxy role init roles/apache
```

Inspect the generated directories:

```bash
tree roles/apache
```

If `tree` is not installed:

```bash
sudo apt install tree -y
```

## 2. Configure role defaults

Edit:

```bash
nano roles/apache/defaults/main.yml
```

Add:

```yaml
---
apache_package_name: apache2
apache_service_name: apache2
```

## 3. Add role tasks

Edit:

```bash
nano roles/apache/tasks/main.yml
```

Add:

```yaml
---
- name: Update package cache
  ansible.builtin.apt:
    update_cache: true
    cache_valid_time: 3600

- name: Install Apache
  ansible.builtin.apt:
    name: "{{ apache_package_name }}"
    state: present

- name: Ensure Apache is enabled and running
  ansible.builtin.service:
    name: "{{ apache_service_name }}"
    state: started
    enabled: true
```

## 4. Create a playbook that uses the role

Create:

```bash
nano playbooks/role-apache.yml
```

Add:

```yaml
---
- name: Install Apache using an Ansible role
  hosts: webservers
  become: true

  roles:
    - apache
```

Run:

```bash
ansible-playbook playbooks/role-apache.yml
```

---

# 🏷️ Module 15: Tags, Check Mode, Diff, and Idempotency

## 1. Tags

Tags allow you to run selected tasks from a playbook.

Example:

```yaml
---
- name: Demonstrate tags
  hosts: webservers
  become: true

  tasks:
    - name: Install Apache
      ansible.builtin.apt:
        name: apache2
        state: present
      tags:
        - install

    - name: Ensure Apache is running
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true
      tags:
        - service
```

Save this as `playbooks/tags-demo.yml`.

Run only the installation task:

```bash
ansible-playbook playbooks/tags-demo.yml --tags install
```

Run only the service task:

```bash
ansible-playbook playbooks/tags-demo.yml --tags service
```

List available tags:

```bash
ansible-playbook playbooks/tags-demo.yml --list-tags
```

## 2. Check mode

Check mode previews many changes without applying them:

```bash
ansible-playbook playbooks/apache.yml --check
```

Check mode is a simulation. Some modules and tasks cannot fully predict changes in check mode, so review the output carefully.

## 3. Diff mode

Diff mode shows changes to files managed by supported modules:

```bash
ansible-playbook playbooks/web-content.yml --diff
```

You can combine the options:

```bash
ansible-playbook playbooks/web-content.yml --check --diff
```

Be careful when using diff mode with secrets because output may expose sensitive data.

## 4. Idempotency

Idempotency is one of Ansible's most important concepts.

A well-written Ansible task describes the desired state. If the system is already in that state, running the playbook again should not make unnecessary changes.

For example:

```yaml
- name: Ensure Apache is installed
  ansible.builtin.apt:
    name: apache2
    state: present
```

If Apache is already installed, the task should normally report `ok` rather than changing the system again.

Run the same playbook twice:

```bash
ansible-playbook playbooks/apache.yml
ansible-playbook playbooks/apache.yml
```

Observe the `changed` count. The second run should generally report no changes if the managed systems have not drifted.

---

# 📋 Module 16: Useful Ansible Commands

## Connectivity and inventory

```bash
ansible all -m ping
ansible webservers -m ping
ansible-inventory --list
ansible-inventory --graph
ansible-inventory --host web01
```

## Ad-hoc administration

```bash
ansible all -m command -a "hostname"
ansible all -m command -a "uptime"
ansible all -m command -a "df -h"
ansible all -m command -a "free -h"
ansible all -m setup
```

## Playbook operations

```bash
ansible-playbook playbooks/apache.yml
ansible-playbook playbooks/apache.yml --syntax-check
ansible-playbook playbooks/apache.yml --list-hosts
ansible-playbook playbooks/apache.yml --list-tasks
ansible-playbook playbooks/apache.yml --check
ansible-playbook playbooks/apache.yml --diff
```

## Configuration and documentation

```bash
ansible --version
ansible-config dump --only-changed
ansible-doc ansible.builtin.apt
ansible-doc ansible.builtin.user
ansible-doc ansible.builtin.service
ansible-doc ansible.builtin.copy
ansible-doc ansible.builtin.template
```

## Vault operations

```bash
ansible-vault create vault/secrets.yml
ansible-vault view vault/secrets.yml
ansible-vault edit vault/secrets.yml
ansible-vault encrypt vault/secrets.yml
ansible-vault decrypt vault/secrets.yml
```

---

# 🧯 Module 17: Troubleshooting

| Problem | Possible cause | What to check |
|---|---|---|
| `UNREACHABLE!` | Network, SSH, DNS, or host address problem. | Check IP address, routes, SSH service, and connectivity. |
| `Permission denied (publickey)` | Public key not installed for the remote user or wrong private key. | Check `ssh-copy-id`, remote username, and SSH key path. |
| `Host key verification failed` | SSH host key changed or host identity is not trusted. | Verify the node identity, then update the correct entry in `known_hosts`. Do not blindly disable host-key checking. |
| `sudo: a password is required` | Remote user needs sudo authentication. | Confirm the account's sudo configuration and use `--ask-become-pass` if appropriate. |
| `Missing sudo password` | Play uses `become` but Ansible has no way to authenticate sudo. | Configure the account appropriately or run with `-K` to prompt for the become password. |
| `No package matching apache2` | Wrong package name or package cache issue. | Confirm the node's distribution and package manager. |
| `Python interpreter not found` | Python is not installed or Ansible cannot locate it. | Install Python 3 on the managed node and set `ansible_python_interpreter` if needed. |
| YAML syntax error | Incorrect indentation, tabs, or invalid YAML structure. | Use spaces, check indentation, and run `--syntax-check`. |
| `Could not match supplied host pattern` | Inventory group or host name does not exist. | Check `ansible-inventory --graph` and the `hosts` value in the playbook. |
| Apache page is unreachable | Service stopped, firewall blocks port 80, or wrong IP. | Check service state, UFW, network, and the actual node IP. |
| `ansible.cfg` not loaded | Ansible was run from another directory or config path is wrong. | Run from the project directory and check `ansible --version`. |
| Vault decryption error | Wrong Vault password or incorrect encrypted file. | Verify the password and the file being loaded. |

### Useful troubleshooting commands

Check SSH service on a managed node:

```bash
sudo systemctl status ssh
```

Test SSH from the control node:

```bash
ssh -vvv ansible@192.168.56.11
```

Check Ansible connectivity:

```bash
ansible web01 -m ping -vvvv
```

Check inventory:

```bash
ansible-inventory --graph
```

Check non-interactive sudo:

```bash
ansible webservers -m command -a "sudo -n whoami"
```

This last command will fail if sudo requires a password, which may be the intended security configuration.

---

# 🧪 Module 18: Practice Challenges

Complete these activities after finishing the guided exercises.

## Challenge 1: Server information report

Write a playbook that collects and displays:

- Hostname.
- Distribution and version.
- IPv4 addresses.
- CPU count.
- Total memory.
- Root filesystem size.

## Challenge 2: User management

Create a playbook that:

- Creates a group named `developers`.
- Creates users `dev01`, `dev02`, and `dev03`.
- Adds all three users to `developers`.
- Creates home directories.
- Sets `/bin/bash` as their login shell.
- Verifies the users and group on all three nodes.

## Challenge 3: Sudo access

Create a group named `webadmins`.

- Add `dev01` to `webadmins`.
- Configure a file under `/etc/sudoers.d/`.
- Validate it with `visudo`.
- Verify group membership.
- Test sudo from a fresh login session.

Use password-required sudo unless your instructor explicitly asks for a disposable passwordless-sudo demonstration.

## Challenge 4: Apache configuration

Write a playbook that:

- Installs Apache.
- Enables and starts the service.
- Deploys a custom HTML page.
- Displays the node hostname.
- Uses a handler to reload Apache when the page changes.

## Challenge 5: Target selected nodes

Run Apache installation only on `web01` and `web02`.

Hint: use an inventory group or a host pattern.

## Challenge 6: Use Ansible Vault

- Create an encrypted file containing a sample database username and password.
- Load it into a playbook.
- Confirm the values are available without printing the password.
- Run the playbook using `--ask-vault-pass`.

## Challenge 7: Build an Apache role

Create an Apache role with:

- Default variables.
- Installation tasks.
- Service tasks.
- A handler.
- A Jinja2 template.

Use the role to configure all three managed nodes.

---

# 🧹 Module 19: Cleanup and Security Checklist

## Lab cleanup

If these VMs are dedicated to the Ansible lab, you can shut them down after completing the exercises.

If you want to remove the Apache package from the managed nodes, run:

```bash
ansible webservers -m apt -a "name=apache2 state=absent" --become
```

To stop and disable Apache:

```bash
ansible webservers -m service -a "name=apache2 state=stopped enabled=no" --become
```

If you created test users and groups, remove them only if they are no longer needed. Review each account before deleting it.

Example for a disposable lab account:

```bash
ansible webservers -m user -a "name=david state=absent remove=yes" --become
```

Do not remove the `ansible` automation account while you still need it to manage the nodes.

## Security checklist

- [ ] Use a dedicated automation account.
- [ ] Protect the SSH private key.
- [ ] Do not copy private keys to managed nodes.
- [ ] Keep SSH host-key checking enabled.
- [ ] Restrict SSH access to trusted networks.
- [ ] Use sudo with appropriate authentication.
- [ ] Validate sudoers files with `visudo`.
- [ ] Do not store plain-text passwords in playbooks.
- [ ] Use Ansible Vault or an approved secrets manager for sensitive values.
- [ ] Do not commit Vault password files or private keys to Git.
- [ ] Review playbook changes before applying them.
- [ ] Use `--check` and `--diff` when appropriate.
- [ ] Keep Ansible and managed operating systems updated.
- [ ] Review account permissions and remove temporary accounts when the lab is finished.

---

# 🌍 Optional Extension: Add a Red Hat Enterprise Linux Managed Node

After completing the Ubuntu lab, you can add a RHEL node to learn how Ansible manages different Linux distributions.

For example, add a fourth managed node:

```ini
[rhelservers]
rhel01 ansible_host=192.168.56.14

[rhelservers:vars]
ansible_user=ansible
ansible_python_interpreter=/usr/bin/python3
```

On RHEL, ensure that:

- SSH server is installed and running.
- Python 3 is available.
- The `ansible` user exists.
- The automation account has appropriate sudo permissions.
- Firewall rules permit required management and application traffic.

Package and service names differ between distributions:

| Purpose | Ubuntu | RHEL |
|---|---|---|
| Apache package | `apache2` | `httpd` |
| Apache service | `apache2` | `httpd` |
| Package manager module | `apt` | `dnf` |
| Common admin group | `sudo` | `wheel` |
| Common firewall tool | UFW | firewalld |

A distribution-aware Apache play can use facts and conditions:

```yaml
---
- name: Install Apache on Ubuntu and RHEL
  hosts: all
  become: true
  gather_facts: true

  tasks:
    - name: Install Apache on Ubuntu
      ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true
      when: ansible_distribution == "Ubuntu"

    - name: Install Apache on Red Hat family systems
      ansible.builtin.dnf:
        name: httpd
        state: present
      when: ansible_os_family == "RedHat"

    - name: Start Apache on Ubuntu
      ansible.builtin.service:
        name: apache2
        state: started
        enabled: true
      when: ansible_distribution == "Ubuntu"

    - name: Start Apache on Red Hat family systems
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
      when: ansible_os_family == "RedHat"
```

This is an extension. Complete the three-node Ubuntu lab first so that the basic Ansible concepts are clear.

---


---

# 🧭 Ansible Visual Reference Diagrams

These diagrams provide a visual summary of the main concepts and activities covered in the lab. GitHub supports Mermaid blocks in Markdown, so the diagrams will appear when this file is viewed on GitHub.

## 1. SSH authentication flow

```mermaid
sequenceDiagram
    participant Admin as Administrator
    participant Control as Ansible Control Node
    participant Node as Managed Node
    Admin->>Control: Run Ansible command
    Control->>Control: Read private SSH key
    Control->>Node: Connect using SSH
    Node->>Node: Verify public key
    Node-->>Control: SSH authentication accepted
    Control->>Node: Execute Ansible module
    Node-->>Control: Return task result
    Control-->>Admin: Display result
```

## 2. Inventory group structure

```mermaid
flowchart TD
    A["all"] --> B["webservers"]
    B --> C["web01<br/>192.168.56.11"]
    B --> D["web02<br/>192.168.56.12"]
    B --> E["web03<br/>192.168.56.13"]
    A --> F["ungrouped"]
```

## 3. Playbook execution lifecycle

```mermaid
flowchart TD
    A["Run ansible-playbook"] --> B["Load ansible.cfg"]
    B --> C["Read inventory"]
    C --> D["Match hosts"]
    D --> E["Gather facts"]
    E --> F["Execute tasks in order"]
    F --> G{"Task changed state?"}
    G -->|Yes| H["Notify handler if configured"]
    G -->|No| I["Continue to next task"]
    H --> I
    I --> J{"More tasks?"}
    J -->|Yes| F
    J -->|No| K["Run notified handlers"]
    K --> L["Display recap: ok / changed / failed"]
```

## 4. Apache deployment workflow

```mermaid
flowchart LR
    A["Ansible Control Node"] -->|SSH| B["web01"]
    A -->|SSH| C["web02"]
    A -->|SSH| D["web03"]
    B --> E["Install apache2"]
    C --> F["Install apache2"]
    D --> G["Install apache2"]
    E --> H["Enable and start service"]
    F --> I["Enable and start service"]
    G --> J["Enable and start service"]
    H --> K["Serve web page"]
    I --> L["Serve web page"]
    J --> M["Serve web page"]
```

## 5. User and sudo permission workflow

```mermaid
flowchart TD
    A["Ansible user-management playbook"] --> B["Create Linux groups"]
    B --> C["Create user accounts"]
    C --> D["Add users to supplementary groups"]
    D --> E{"Which sudo method?"}
    E -->|Ubuntu standard| F["Add user to sudo group"]
    E -->|Dedicated admin group| G["Create linuxadmins group"]
    G --> H["Add selected user to linuxadmins"]
    H --> I["Create /etc/sudoers.d/linuxadmins"]
    I --> J["Validate with visudo"]
    F --> K["Verify group membership"]
    J --> K
    K --> L["Test sudo from a fresh login session"]
```

## 6. Ansible Vault secret-handling flow

```mermaid
flowchart TD
    A["Create secrets.yml"] --> B["Encrypt with ansible-vault"]
    B --> C["Store encrypted file in project"]
    D["Vault password"] --> E["Keep separate and protected"]
    C --> F["Run playbook with Vault password"]
    E --> F
    F --> G["Ansible decrypts values in memory as needed"]
    G --> H["Use secret in task without printing it"]
```

## 7. Ansible role structure

```mermaid
flowchart TD
    A["roles/apache/"] --> B["defaults/main.yml"]
    A --> C["tasks/main.yml"]
    A --> D["handlers/main.yml"]
    A --> E["templates/"]
    A --> F["files/"]
    A --> G["vars/main.yml"]
    B --> H["Reusable Apache role"]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["Called by a playbook"]
    I --> J["Configure web01, web02 and web03"]
```

## 8. Desired state and idempotency

```mermaid
flowchart TD
    A["Run playbook"] --> B["Ansible checks current system state"]
    B --> C{"Does actual state match desired state?"}
    C -->|Yes| D["No change required: OK"]
    C -->|No| E["Apply required change"]
    E --> F["Report CHANGED"]
    D --> G["Run playbook again"]
    F --> G
    G --> H["System should now match desired state"]
```

> 💡 Teaching tip: Ask students to explain each diagram in their own words before running the corresponding activity. This helps them connect the YAML configuration to what Ansible is doing over SSH.


# 📖 Recommended Documentation

- [Ansible Documentation](https://docs.ansible.com/ansible/latest/index.html)
- [Ansible Getting Started](https://docs.ansible.com/ansible/latest/getting_started/index.html)
- [Ansible Inventory Guide](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html)
- [Ansible Playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html)
- [Ansible Built-in Modules](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/)
- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html)
- [Ansible Roles](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)

---

## ✍️ About the Author

**Created by Nuwan Kaushalya**  
**Senior SRE - Unix**

[LinkedIn: https://www.linkedin.com/in/nuwankaushalya](https://www.linkedin.com/in/nuwankaushalya)

---

**Happy learning and happy automating! 🚀**
