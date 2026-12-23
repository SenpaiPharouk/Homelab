# OWASP Juice Shop Deployment

## Project Overview

This project documents the deployment of OWASP Juice Shop in a controlled cybersecurity homelab environment.

OWASP Juice Shop is an intentionally vulnerable web application used as a target for web application security testing.

The application runs inside an Ubuntu Server virtual machine using Docker. Kali Linux is used as the testing machine.

## Lab Architecture

| Component | Role |
|---|---|
| Kali Linux | Attacker / testing machine |
| Ubuntu Server 26.04.1 LTS | Hosts the Juice Shop application |
| Docker Engine | Runs the Juice Shop container |
| OWASP Juice Shop | Web application testing target |
| VirtualBox | Virtualization platform |

## Network Configuration

The virtual machines communicate through a VirtualBox Internal Network named `intnet`.

| Virtual Machine | IP Address |
|---|---|
| Kali Linux | `192.168.50.10` |
| Ubuntu Server | `192.168.50.20` |
| Metasploitable 2 | `192.168.50.30` |

Ubuntu Server also uses a NAT adapter for internet connectivity.

## Deployment Process

### 1. Ubuntu Server Setup

Created a separate Ubuntu Server virtual machine in VirtualBox to host the web application.

### 2. Docker Installation

Installed Docker Engine inside the Ubuntu Server virtual machine.

### 3. Downloading the Juice Shop Image

Pulled the official Juice Shop Docker image:

```bash
sudo docker pull bkimminich/juice-shop
```

### 4. Running the Juice Shop Container

Started the application using:

```bash
sudo docker run -d \
  --name juice-shop \
  --restart unless-stopped \
  -p 3000:3000 \
  bkimminich/juice-shop
```

### 5. Container Verification

Checked that the container was running:

```bash
sudo docker ps
```

### 6. Application Verification

Tested the application from Ubuntu Server:

```bash
curl -I http://192.168.50.20:3000
```

The server returned an HTTP `200 OK` response, confirming that the application was responding.

### 7. Accessing Juice Shop from Kali Linux

Opened the application from the Kali Linux browser:

```text
http://192.168.50.20:3000
```

## Evidence and Screenshots

Screenshots documenting the deployment and verification process are stored in the `screenshots/` directory.

- Juice Shop homepage
- Docker container running
- HTTP response verification
- Virtual machine network configuration
- Lab network IP configuration

## Project Outcome

Successfully deployed OWASP Juice Shop inside an Ubuntu Server virtual machine using Docker and verified that it was accessible from the Kali Linux testing machine over the isolated VirtualBox network.

## Next Step

Proceed to the introduction and configuration of Burp Suite for web application traffic interception and analysis.
