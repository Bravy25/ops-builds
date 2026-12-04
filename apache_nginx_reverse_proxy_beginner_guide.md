# Build a Five-App Web Lab with Apache and Nginx Reverse Proxy

### A complete beginner-friendly, OS-flexible hands-on guide

**Level:** Absolute beginner\
**Example operating system:** Oracle Linux 9 on both VMs\
**Backend:** Apache HTTP Server (`httpd`)\
**Frontend:** Nginx reverse proxy\
**Lab:** Two virtual machines and five sample web applications\
**Author:** Nuwan Kaushalya

------------------------------------------------------------------------

## 1. What are we building?

You will build a small web environment using two virtual machines. This guide demonstrates the lab on **Oracle Linux 9**, but Apache and Nginx are not limited to Oracle Linux. You can build the same architecture on other Linux distributions, including Ubuntu Server, Debian, Rocky Linux, AlmaLinux, and RHEL-compatible systems.

The concepts are the same across distributions, but some commands, package names, service names, configuration paths, firewall tools, and default security settings may differ. This guide uses Oracle Linux 9 commands throughout. If you choose another operating system, use that distribution's equivalent commands and configuration locations.

### Why are we using Oracle Linux 9 in this guide?

Oracle Linux 9 is simply the example operating system used to keep the instructions consistent. You can download its installation ISO directly from Oracle for free:

- [Oracle Linux official ISO downloads](https://yum.oracle.com/oracle-linux-isos.html)
- [Oracle Linux downloads page](https://www.oracle.com/linux/technologies/oracle-linux-downloads.html)

Choose the Oracle Linux 9 image that matches your computer's CPU architecture, such as x86_64 for most Intel and AMD PCs. Attach the ISO to your virtual machine and install Oracle Linux 9 on both VMs.

You do not have to use Oracle Linux to learn reverse proxy concepts. If you already have another Linux distribution installed, you can adapt the lab to that operating system.

-   **VM 1: Apache backend.** Hosts five separate sample websites.
-   **VM 2: Nginx frontend.** Receives browser requests and forwards
    them to the correct Apache application.
-   **Client:** Your browser, which connects to Nginx.

When the lab is complete, these URLs will show five different pages:

  Browser URL               Result
  ------------------------- ---------------
  `http://NGINX_IP/app1/`   Application 1
  `http://NGINX_IP/app2/`   Application 2
  `http://NGINX_IP/app3/`   Application 3
  `http://NGINX_IP/app4/`   Application 4
  `http://NGINX_IP/app5/`   Application 5

Replace `NGINX_IP` with the real IP address of your Nginx VM.

You do not need previous Apache, Nginx, or Linux administration
experience. Follow the steps in order.

## 2. Understand the basics

### What is a web server?

A web server is software that receives requests from clients, such as
web browsers, and sends back web content.

For example:

1.  You open a browser.
2.  You enter a website address.
3.  The browser sends an HTTP request to a web server.
4.  The web server responds with the requested page.
5.  The browser displays the page.

### What is Apache?

Apache HTTP Server is a popular web server. On Oracle Linux, its
software package and service are named `httpd`.

In this lab, Apache hosts five sample websites.

### What is Nginx?

Nginx is a web server that can also work as a reverse proxy. It receives
requests from users and forwards those requests to another server.

### What is a reverse proxy?

Imagine the reception desk in an office. Visitors arrive at reception,
explain which department they need, and the receptionist directs them to
the correct department.

Nginx works in a similar way. It receives a request and forwards it to
the correct application hosted by Apache. The browser communicates with
Nginx, while Nginx communicates with Apache.

### What is an IP address?

An IP address identifies a device on an IP network. Each VM needs an
address that the other VM can reach.

Example addresses:

-   Apache VM: `192.168.56.10`
-   Nginx VM: `192.168.56.20`

These are examples only. Your addresses may be different.

### What is a port?

A port identifies a network service on a device.

-   TCP port 22 is commonly used for SSH.
-   TCP port 80 is used for HTTP.
-   TCP port 443 is used for HTTPS.

In this lab, Nginx listens on port 80 on VM 2. Apache also listens on
port 80, but on VM 1. This is normal because they are different machines
with different IP addresses.

## 3. Lab architecture

``` mermaid
flowchart TB
    User["User / Web Browser"]
    Nginx["VM 2: Oracle Linux 9<br/>Nginx Reverse Proxy<br/>TCP Port 80"]
    Apache["VM 1: Oracle Linux 9<br/>Apache HTTP Server<br/>TCP Port 80"]
    A1["Application 1<br/>/app1/"]
    A2["Application 2<br/>/app2/"]
    A3["Application 3<br/>/app3/"]
    A4["Application 4<br/>/app4/"]
    A5["Application 5<br/>/app5/"]
    User -->|"HTTP request"| Nginx
    Nginx -->|"Reverse proxy request"| Apache
    Apache --> A1
    Apache --> A2
    Apache --> A3
    Apache --> A4
    Apache --> A5
```

### VM specifications

  Setting            VM 1: Apache         VM 2: Nginx
  ------------------ -------------------- ------------------------
  Operating system   Oracle Linux 9       Oracle Linux 9
  Hostname           `apache-server`      `nginx-server`
  Role               Backend web server   Frontend reverse proxy
  Suggested CPU      2 vCPUs              1 or 2 vCPUs
  Suggested RAM      2 GB                 1 or 2 GB
  Suggested disk     20 GB                20 GB
  Service            `httpd`              `nginx`
  HTTP port          80                   80

These are small lab machines. Adjust the resources based on your
computer.

### Request flow

``` mermaid
sequenceDiagram
    participant B as Browser
    participant N as Nginx VM
    participant A as Apache VM
    participant F as Application 3 files
    B->>N: GET /app3/
    Note over N: Match location /app3/
    N->>A: Forward request to /app3/
    A->>F: Read index.html
    F-->>A: Return HTML
    A-->>N: HTTP response
    N-->>B: HTTP response
    Note over B: Browser displays Application 3
```

## 4. Plan the network

Both VMs must be able to communicate with each other.

You can use VirtualBox, VMware, KVM, or another virtualization platform.
Use a network mode that makes both VMs reachable from one another, such
as a host-only network or bridged networking. If you use NAT, you may
need to configure additional networking or port forwarding.

### Example network plan

  VM          Hostname          Example IP
  ----------- ----------------- -----------------
  Apache VM   `apache-server`   `192.168.56.10`
  Nginx VM    `nginx-server`    `192.168.56.20`

Use your actual IP addresses in all commands and configuration files.

### Find each VM's IP address

Run this command on each VM:

``` bash
ip -br address
```

Example output:

``` text
lo               UNKNOWN        127.0.0.1/8
enp0s3           UP             192.168.56.10/24
```

Your interface name and IP address may be different.

For more detail:

``` bash
ip address
```

### Test communication

From Apache VM, ping Nginx VM:

``` bash
ping -c 4 192.168.56.20
```

From Nginx VM, ping Apache VM:

``` bash
ping -c 4 192.168.56.10
```

Replace the example addresses. Successful replies show that ICMP
communication works. Some networks block ping, so a failed ping alone
does not always mean HTTP connectivity is unavailable.

## 5. Prepare both Oracle Linux VMs

Complete these steps on **both** machines.

### 5.1 Log in and check the operating system

Log in using the account you created during Oracle Linux installation.

Check your current user:

``` bash
whoami
```

Check the OS version:

``` bash
cat /etc/oracle-release
```

You should see an Oracle Linux 9 release description.

### 5.2 Update the operating system

``` bash
sudo dnf update -y
```

What the command means:

-   `sudo`: run with administrator privileges.
-   `dnf`: Oracle Linux package manager.
-   `update`: install available package updates.
-   `-y`: automatically answer yes to confirmation prompts.

### 5.3 Install useful tools

Run on both VMs:

``` bash
sudo dnf install -y curl wget vim nano firewalld
```

We will use `curl` to test web requests, `vim` or `nano` to edit files,
and `firewalld` to manage network access.

### 5.4 Set the hostnames

On the Apache VM:

``` bash
sudo hostnamectl set-hostname apache-server
```

On the Nginx VM:

``` bash
sudo hostnamectl set-hostname nginx-server
```

Check the hostname:

``` bash
hostnamectl
```

A hostname is a human-readable name for a machine.

## 6. Install and configure Apache

Now work on **VM 1**, `apache-server`.

### 6.1 Install Apache

``` bash
sudo dnf install -y httpd
```

The package and service are named `httpd`, although the software is
commonly called Apache HTTP Server.

### 6.2 Start Apache and enable it at boot

``` bash
sudo systemctl enable --now httpd
```

-   `systemctl` manages Linux services.
-   `enable` configures the service to start automatically when the VM
    boots.
-   `--now` starts it immediately.

Check its status:

``` bash
sudo systemctl status httpd
```

Look for:

``` text
Active: active (running)
```

Press `q` to exit the status screen.

### 6.3 Useful Apache service commands

``` bash
sudo systemctl start httpd
sudo systemctl stop httpd
sudo systemctl restart httpd
sudo systemctl reload httpd
sudo systemctl status httpd
```

  Command     Purpose
  ----------- ----------------------
  `start`     Start Apache
  `stop`      Stop Apache
  `restart`   Restart Apache
  `reload`    Reload configuration
  `status`    Check service status

### 6.4 Test Apache locally

On the Apache VM:

``` bash
curl http://localhost/
```

You should receive the default Apache test page HTML. It may be a long
output.

You can also open the Apache VM IP in a browser:

``` text
http://192.168.56.10/
```

Use your actual Apache IP address.

At this point Apache is running. Next, we will create five separate
sample applications.

## 7. Create five sample web applications

Apache commonly serves website files from:

``` text
/var/www/html/
```

This directory is called the **document root**. It is the directory from
which Apache serves website files.

We will create this structure:

``` text
/var/www/html/
├── app1/
│   └── index.html
├── app2/
│   └── index.html
├── app3/
│   └── index.html
├── app4/
│   └── index.html
└── app5/
    └── index.html
```

Each application has its own directory and its own `index.html` file.

### 7.1 Create the directories

Run on the Apache VM:

``` bash
sudo mkdir -p /var/www/html/app1
sudo mkdir -p /var/www/html/app2
sudo mkdir -p /var/www/html/app3
sudo mkdir -p /var/www/html/app4
sudo mkdir -p /var/www/html/app5
```

`mkdir` creates directories. The `-p` option creates parent directories
if needed and avoids an error if a directory already exists.

### 7.2 Create Application 1

``` bash
sudo tee /var/www/html/app1/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Application 1</title></head>
<body>
    <h1>Welcome to Application 1</h1>
    <p>This page is hosted on the Apache backend server.</p>
    <p>Application path: /app1/</p>
</body>
</html>
EOF
```

### 7.3 Create Application 2

``` bash
sudo tee /var/www/html/app2/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Application 2</title></head>
<body>
    <h1>Welcome to Application 2</h1>
    <p>This page is hosted on the Apache backend server.</p>
    <p>Application path: /app2/</p>
</body>
</html>
EOF
```

### 7.4 Create Application 3

``` bash
sudo tee /var/www/html/app3/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Application 3</title></head>
<body>
    <h1>Welcome to Application 3</h1>
    <p>This page is hosted on the Apache backend server.</p>
    <p>Application path: /app3/</p>
</body>
</html>
EOF
```

### 7.5 Create Application 4

``` bash
sudo tee /var/www/html/app4/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Application 4</title></head>
<body>
    <h1>Welcome to Application 4</h1>
    <p>This page is hosted on the Apache backend server.</p>
    <p>Application path: /app4/</p>
</body>
</html>
EOF
```

### 7.6 Create Application 5

``` bash
sudo tee /var/www/html/app5/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html>
<head><title>Application 5</title></head>
<body>
    <h1>Welcome to Application 5</h1>
    <p>This page is hosted on the Apache backend server.</p>
    <p>Application path: /app5/</p>
</body>
</html>
EOF
```

### 7.7 Understand the file creation command

For example:

``` bash
sudo tee /var/www/html/app1/index.html > /dev/null <<'EOF'
...
EOF
```

-   `sudo` runs the command as an administrator.
-   `tee` writes supplied text into a file.
-   `/var/www/html/app1/index.html` is the file being created.
-   `> /dev/null` prevents the page content from being printed to the
    terminal.
-   `<<'EOF'` starts a multi-line input block.
-   The final `EOF` ends that block.

### 7.8 Check the five files

``` bash
sudo find /var/www/html -maxdepth 2 -type f -name index.html
```

Expected files:

``` text
/var/www/html/app1/index.html
/var/www/html/app2/index.html
/var/www/html/app3/index.html
/var/www/html/app4/index.html
/var/www/html/app5/index.html
```

### 7.9 Set readable permissions

``` bash
sudo chmod -R 755 /var/www/html
```

This gives the owner read, write, and execute permissions, and gives
group and other users read and execute permissions. Directories need
execute permission so Apache can traverse them.

## 8. Test the applications directly on Apache

Before configuring Nginx, confirm Apache can serve each page.

Run on the Apache VM:

``` bash
curl http://localhost/app1/
curl http://localhost/app2/
curl http://localhost/app3/
curl http://localhost/app4/
curl http://localhost/app5/
```

Each request should return the HTML for the corresponding application.

For shorter output:

``` bash
curl -s http://localhost/app1/ | grep '<h1>'
curl -s http://localhost/app2/ | grep '<h1>'
curl -s http://localhost/app3/ | grep '<h1>'
curl -s http://localhost/app4/ | grep '<h1>'
curl -s http://localhost/app5/ | grep '<h1>'
```

Expected output:

``` text
<h1>Welcome to Application 1</h1>
<h1>Welcome to Application 2</h1>
<h1>Welcome to Application 3</h1>
<h1>Welcome to Application 4</h1>
<h1>Welcome to Application 5</h1>
```

If these tests fail, do not continue yet. Check that Apache is running
and the files exist in the correct directories.

## 9. Configure the Apache firewall

Apache is our backend server. Users should normally access the
applications through Nginx, not directly through Apache.

We will allow HTTP traffic to Apache only from the Nginx VM IP address.

### 9.1 Start firewalld

``` bash
sudo systemctl enable --now firewalld
```

### 9.2 Identify the active firewall zone

``` bash
sudo firewall-cmd --get-active-zones
```

Oracle Linux commonly uses the `public` zone for a typical lab
interface. If your active interface uses another zone, replace `public`
in the commands below with your actual zone.

### 9.3 Allow SSH access

``` bash
sudo firewall-cmd --permanent --zone=public --add-service=ssh
```

### 9.4 Allow HTTP only from the Nginx VM

Replace `192.168.56.20` with your actual Nginx VM IP:

``` bash
sudo firewall-cmd --permanent --zone=public --add-rich-rule='rule family="ipv4" source address="192.168.56.20/32" port port="80" protocol="tcp" accept'
```

This rule accepts IPv4 TCP traffic to port 80 only when the source is
the Nginx VM address.

If the `public` zone already has a general HTTP service rule, remove it
so Apache is not open to every source:

``` bash
sudo firewall-cmd --permanent --zone=public --remove-service=http
```

If it says the service is not enabled, that is fine.

Apply the configuration:

``` bash
sudo firewall-cmd --reload
```

Check the rules:

``` bash
sudo firewall-cmd --zone=public --list-all
```

**Important:** Do not lock yourself out of SSH. Keep administrative
access working while changing firewall rules. In production, restrict
SSH to trusted administrator networks.

## 10. Install and configure Nginx

Now switch to **VM 2**, `nginx-server`.

### 10.1 Install Nginx

``` bash
sudo dnf install -y nginx
```

### 10.2 Start Nginx and enable it at boot

``` bash
sudo systemctl enable --now nginx
```

Check:

``` bash
sudo systemctl status nginx
```

Look for:

``` text
Active: active (running)
```

### 10.3 Understand the Nginx configuration directories

Main configuration file:

``` text
/etc/nginx/nginx.conf
```

Additional configuration files are commonly stored in:

``` text
/etc/nginx/conf.d/
```

We will create:

``` text
/etc/nginx/conf.d/apache-apps.conf
```

This keeps our lab configuration separate from the main Nginx
configuration.

### 10.4 Create the reverse proxy configuration

Replace `192.168.56.10` with your actual Apache VM IP address in every
`proxy_pass` line.

``` bash
sudo tee /etc/nginx/conf.d/apache-apps.conf > /dev/null <<'EOF'
server {
    listen 80;
    server_name _;

    location = / {
        default_type text/plain;
        return 200 "Nginx reverse proxy is running. Visit /app1/ to /app5/.\n";
    }

    location /app1/ {
        proxy_pass http://192.168.56.10/app1/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /app2/ {
        proxy_pass http://192.168.56.10/app2/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /app3/ {
        proxy_pass http://192.168.56.10/app3/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /app4/ {
        proxy_pass http://192.168.56.10/app4/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /app5/ {
        proxy_pass http://192.168.56.10/app5/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF
```

**Do not forget:** Replace the example Apache IP address in all five
`proxy_pass` directives.

### 10.5 Understand the Nginx configuration

#### `server`

``` nginx
server {
    ...
}
```

A server block defines how Nginx handles requests for a listening socket
and server name.

#### `listen 80`

``` nginx
listen 80;
```

Nginx listens for HTTP requests on TCP port 80.

#### `server_name _`

``` nginx
server_name _;
```

This is a catch-all style server name for this simple IP-based lab. We
do not need to register a domain name.

#### `location /app1/`

``` nginx
location /app1/ {
    ...
}
```

A location block tells Nginx how to handle requests whose URL path
matches `/app1/`.

#### `proxy_pass`

``` nginx
proxy_pass http://192.168.56.10/app1/;
```

This is the key reverse proxy directive. It tells Nginx to forward
matching requests to the Apache server at `192.168.56.10`, using the
`/app1/` path.

Example:

``` text
Browser request:
http://192.168.56.20/app1/

Nginx forwards to:
http://192.168.56.10/app1/
```

The trailing slash matters when Nginx combines a matching location
prefix with the URI in `proxy_pass`. In this configuration, both paths
are deliberately the same.

#### `proxy_set_header`

These directives pass useful request information to the backend:

``` nginx
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

-   `Host` passes the original host header.
-   `X-Real-IP` passes the client's IP address.
-   `X-Forwarded-For` keeps a record of the client IP through proxies.
-   `X-Forwarded-Proto` tells the backend whether the original request
    used HTTP or HTTPS.

These headers are commonly used by applications behind reverse proxies.

### 10.6 Test the Nginx configuration

Before reloading Nginx, check the configuration:

``` bash
sudo nginx -t
```

Successful output includes:

``` text
syntax is ok
test is successful
```

If you receive an error, check the file name and line number. Correct
the configuration before continuing.

### 10.7 Reload Nginx

``` bash
sudo systemctl reload nginx
sudo systemctl status nginx
```

## 11. Configure the Nginx firewall

The Nginx VM is the frontend server. Clients need to connect to it over
HTTP.

Start firewalld:

``` bash
sudo systemctl enable --now firewalld
```

Allow SSH and HTTP:

``` bash
sudo firewall-cmd --permanent --zone=public --add-service=ssh
sudo firewall-cmd --permanent --zone=public --add-service=http
sudo firewall-cmd --reload
```

Check:

``` bash
sudo firewall-cmd --zone=public --list-all
```

If your network interface uses a zone other than `public`, use the
active zone instead.

## 12. Test the complete reverse proxy

Now test all five applications through Nginx.

### 12.1 Test from the Nginx VM

Run:

``` bash
curl http://localhost/
curl http://localhost/app1/
curl http://localhost/app2/
curl http://localhost/app3/
curl http://localhost/app4/
curl http://localhost/app5/
```

The root URL should return a short Nginx message. Each application URL
should return the matching HTML page from Apache.

### 12.2 Test from another machine

Open a browser on your host computer or another client machine that can
reach the Nginx VM.

Visit:

``` text
http://192.168.56.20/app1/
http://192.168.56.20/app2/
http://192.168.56.20/app3/
http://192.168.56.20/app4/
http://192.168.56.20/app5/
```

Replace `192.168.56.20` with your actual Nginx IP.

You should see five different pages.

### 12.3 Final request flow

``` mermaid
flowchart TD
    Browser["Browser<br/>http://NGINX_IP/app4/"]
    Nginx["Nginx<br/>VM 2, port 80"]
    Match{"Which URL path?"}
    Apache["Apache<br/>VM 1, port 80"]
    A1["/var/www/html/app1/"]
    A2["/var/www/html/app2/"]
    A3["/var/www/html/app3/"]
    A4["/var/www/html/app4/"]
    A5["/var/www/html/app5/"]
    Browser --> Nginx --> Match
    Match -->|/app1/| Apache
    Match -->|/app2/| Apache
    Match -->|/app3/| Apache
    Match -->|/app4/| Apache
    Match -->|/app5/| Apache
    Apache --> A1
    Apache --> A2
    Apache --> A3
    Apache --> A4
    Apache --> A5
```

For example, when you visit `/app4/`, Nginx matches the `/app4/`
location and forwards the request to Apache. Apache serves the `app4`
page, and Nginx returns the response to your browser.

## 13. Understand the logs

Logs help administrators understand what is happening on a server. They
are useful when a website is unavailable or a user reports an error.

### Apache logs

Apache logs are normally stored here:

``` text
/var/log/httpd/
```

  File           Purpose
  -------------- ------------------------------------------
  `access_log`   Records HTTP requests received by Apache
  `error_log`    Records Apache errors and warnings

Follow requests:

``` bash
sudo tail -f /var/log/httpd/access_log
```

Follow errors:

``` bash
sudo tail -f /var/log/httpd/error_log
```

Press `Ctrl + C` to stop following a log.

### Nginx logs

Nginx logs are normally stored here:

``` text
/var/log/nginx/
```

  File           Purpose
  -------------- ------------------------------------
  `access.log`   Records requests received by Nginx
  `error.log`    Records Nginx errors

Follow requests:

``` bash
sudo tail -f /var/log/nginx/access.log
```

Follow errors:

``` bash
sudo tail -f /var/log/nginx/error.log
```

### Follow one request through both servers

1.  On Apache VM, run `sudo tail -f /var/log/httpd/access_log`.
2.  On Nginx VM, run `sudo tail -f /var/log/nginx/access.log`.
3.  Visit `http://NGINX_IP/app3/` in your browser.
4.  Observe the request in the Nginx access log and the forwarded
    request in the Apache access log.

This demonstrates how a request travels through a reverse proxy.

## 14. Troubleshooting common problems

Do not panic if a page does not load. Troubleshooting is a normal part
of system administration.

### Problem 1: Nginx returns 502 Bad Gateway

**Meaning:** Nginx received the browser request but could not get a
valid response from Apache.

Check Apache:

``` bash
sudo systemctl status httpd
```

Check whether Apache is listening:

``` bash
sudo ss -lntp | grep ':80'
```

From the Nginx VM, test Apache directly:

``` bash
curl -v http://192.168.56.10/app1/
```

Replace the IP with your Apache address.

Possible causes:

-   Apache is stopped.
-   The Apache IP in `proxy_pass` is incorrect.
-   The VMs cannot communicate.
-   Apache firewall does not allow the Nginx VM.
-   Apache is not listening on port 80.

Check the Nginx error log:

``` bash
sudo tail -n 50 /var/log/nginx/error.log
```

### Problem 2: Nginx returns 404 Not Found

**Meaning:** The requested resource could not be found.

Check the file on Apache:

``` bash
ls -l /var/www/html/app1/index.html
```

Check that the URL path is correct:

``` text
/app1/
```

Check that the Nginx location and backend path match:

``` nginx
location /app1/ {
    proxy_pass http://192.168.56.10/app1/;
}
```

Remember that `/app1/` and `/app2/` are different paths.

### Problem 3: Connection refused

This usually means the target machine is reachable but no service is
accepting connections on the requested port, or a network device is
actively rejecting the connection.

Check the service:

``` bash
sudo systemctl status httpd
```

Check listening ports:

``` bash
sudo ss -lntp
```

Check the firewall:

``` bash
sudo firewall-cmd --list-all
```

### Problem 4: Nginx configuration test fails

Run:

``` bash
sudo nginx -t
```

Common causes:

-   Missing semicolon.
-   Missing closing brace.
-   Incorrect IP address.
-   Misspelled directive.
-   Incorrect configuration syntax.

Nginx directives generally end with semicolons. Each block must have
matching opening and closing braces.

### Problem 5: Apache is not starting

Check the service:

``` bash
sudo systemctl status httpd
```

Read recent service logs:

``` bash
sudo journalctl -u httpd -n 50 --no-pager
```

Check Apache configuration syntax:

``` bash
sudo httpd -t
```

A valid configuration should return:

``` text
Syntax OK
```

### Problem 6: Browser cannot reach Nginx

Check:

1.  Is Nginx running?
2.  Is the Nginx VM IP correct?
3.  Are the machines on reachable networks?
4.  Is TCP port 80 allowed by the Nginx firewall?
5.  Does `curl http://localhost/app1/` work on the Nginx VM?

Useful commands:

``` bash
sudo systemctl status nginx
sudo ss -lntp | grep ':80'
sudo firewall-cmd --list-all
curl -v http://localhost/app1/
```

## 15. Useful administration commands

### Apache

``` bash
sudo systemctl start httpd
sudo systemctl stop httpd
sudo systemctl restart httpd
sudo systemctl reload httpd
sudo systemctl status httpd
sudo httpd -t
sudo journalctl -u httpd -n 50 --no-pager
sudo tail -f /var/log/httpd/access_log
sudo tail -f /var/log/httpd/error_log
```

### Nginx

``` bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl status nginx
sudo nginx -t
sudo journalctl -u nginx -n 50 --no-pager
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

### Network and firewall

``` bash
ip -br address
ping -c 4 APACHE_IP
ping -c 4 NGINX_IP
sudo ss -lntp
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --reload
```

Replace `APACHE_IP` and `NGINX_IP` with actual addresses.

## 16. Practical activities

Try these tasks after completing the main lab.

### Activity 1: Add a sixth application

Create a directory:

``` bash
sudo mkdir -p /var/www/html/app6
```

Create a new `index.html` page for Application 6.

Test it directly on Apache:

``` bash
curl http://localhost/app6/
```

Then add a matching Nginx location block, test the Nginx configuration,
reload Nginx, and access `/app6/` through the browser.

### Activity 2: Change Application 2 content

Edit:

``` bash
sudo vim /var/www/html/app2/index.html
```

Change the heading and save the file. Refresh the browser and confirm
the updated page is displayed.

### Activity 3: Stop Apache

On the Apache VM:

``` bash
sudo systemctl stop httpd
```

Visit an application through Nginx. What error do you see? Check the
Nginx error log. Start Apache again:

``` bash
sudo systemctl start httpd
```

Refresh the browser.

### Activity 4: Stop Nginx

On the Nginx VM:

``` bash
sudo systemctl stop nginx
```

Try accessing the application through the browser. What happens when the
reverse proxy is unavailable?

Start Nginx again:

``` bash
sudo systemctl start nginx
```

### Activity 5: Investigate the logs

Open Application 5 several times. Find the requests in:

``` text
/var/log/nginx/access.log
/var/log/httpd/access_log
```

Can you identify the requested URL and HTTP status code?

### Activity 6: Restrict backend access

From a client machine that is not the Nginx VM, try to access:

``` text
http://APACHE_IP/app1/
```

The Apache firewall should prevent direct HTTP access from that client
if configured as described.

Then access the same application through:

``` text
http://NGINX_IP/app1/
```

It should work.

## 17. Knowledge check

Try answering these questions without looking at the earlier sections.

1.  What is the role of Apache in this lab?
2.  What is the role of Nginx?
3.  What is a reverse proxy?
4.  Which command checks whether Apache is running?
5.  Which command checks whether Nginx is running?
6.  Where are Apache access and error logs stored on Oracle Linux?
7.  Where are Nginx access and error logs stored?
8.  What does the `proxy_pass` directive do?
9.  Why should Apache normally accept HTTP traffic only from Nginx?
10. What does a 502 Bad Gateway response usually indicate?
11. What does `nginx -t` check?
12. What is the purpose of `firewalld`?

### Suggested answers

1.  Apache hosts and serves the five sample websites.
2.  Nginx receives client requests and forwards them to Apache.
3.  A reverse proxy receives requests on behalf of backend servers and
    forwards them.
4.  `sudo systemctl status httpd`
5.  `sudo systemctl status nginx`
6.  `/var/log/httpd/`
7.  `/var/log/nginx/`
8.  It forwards matching requests to the configured backend URL.
9.  To reduce direct exposure of the backend and make Nginx the
    controlled entry point.
10. Nginx could not get a valid response from the backend.
11. It checks Nginx configuration syntax and validity.
12. It controls which network traffic is allowed through the host
    firewall.

## 18. What you have learned

By completing this lab, you have practised:

-   Creating and preparing two Oracle Linux virtual machines.
-   Understanding IP addresses, ports, and basic network connectivity.
-   Installing and managing Apache.
-   Creating five independent static web applications.
-   Understanding Apache's document root.
-   Installing and managing Nginx.
-   Understanding reverse proxy architecture.
-   Configuring Nginx location blocks and `proxy_pass`.
-   Passing client information using proxy headers.
-   Managing firewall rules with `firewalld`.
-   Testing HTTP services with `curl`.
-   Reading Apache and Nginx logs.
-   Troubleshooting common web server and reverse proxy problems.

### Final architecture

``` mermaid
flowchart LR
    Client["Client Browser"]
    subgraph Frontend["VM 2: Oracle Linux 9"]
        Nginx["Nginx<br/>Reverse Proxy<br/>Port 80"]
    end
    subgraph Backend["VM 1: Oracle Linux 9"]
        Apache["Apache httpd<br/>Port 80"]
        Apps["Five static applications<br/>app1, app2, app3, app4, app5"]
        Apache --> Apps
    end
    Client -->|"HTTP :80"| Nginx
    Nginx -->|"HTTP :80, restricted to Nginx VM"| Apache
```

## 19. Next steps: extend the lab

Once the basic lab is working, extend it with more advanced topics:

1.  **HTTPS:** Configure TLS certificates on Nginx so browser traffic is
    encrypted.
2.  **Basic authentication:** Protect one application with a username
    and password.
3.  **Custom hostnames:** Use local DNS or a hosts file to access
    applications using names instead of IP addresses.
4.  **Load balancing:** Add another backend server and distribute
    requests across multiple servers.
5.  **Monitoring:** Monitor Apache and Nginx service availability and
    resource usage.
6.  **Log analysis:** Use command-line tools to analyse request volume,
    HTTP status codes, and errors.

Complete and understand the basic lab first.

## Important lab notes

-   Both virtual machines use Oracle Linux 9.
-   Apache serves five independent applications from separate URL paths
    on TCP port 80.
-   Nginx listens on TCP port 80 and forwards requests to Apache.
-   The Apache firewall rule allows HTTP from the Nginx VM only. Adapt
    the SSH rule to your trusted administration network.
-   IP addresses in this guide are examples. Replace them with the
    addresses assigned to your VMs.
-   This is a learning lab, not a production deployment blueprint.
    Production environments should also consider HTTPS, DNS, backups,
    patching, monitoring, access control, and high availability.
-   This guide intentionally does not cover SELinux.

------------------------------------------------------------------------

**Created by Nuwan Kaushalya**\
*Linux \| Infrastructure \| Systems Engineering*

If this guide helped you understand Apache and Nginx, share it with
someone starting their Linux and infrastructure journey.
