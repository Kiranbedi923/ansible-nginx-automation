# Ansible Nginx Automation on AWS EC2

## Project Overview

This project demonstrates how to automate Nginx installation and configuration on multiple AWS EC2 instances using Ansible.

Instead of manually installing and configuring Nginx on each server, Ansible Playbooks automate the entire process from a single control node.

## Architecture

- **Control Node:** Ubuntu (WSL)
- **Worker Node 1:** Ubuntu EC2
- **Worker Node 2:** Red Hat EC2
- **Automation Tool:** Ansible
- **Web Server:** Nginx
- **Cloud Platform:** AWS EC2
- **Connection:** SSH

## Architecture Diagram

![Ansible Architecture](screenshots/ansible-architecture.png)

## Project Structure

```text
ansible-nginx-automation/
│
├── inventory.example.ini
├── nginx-install.yml
├── nginx-default.yml
├── deploy-nginx.yml
├── index.html
├── .gitignore
├── README.md
│
└── screenshots/
    ├── ansible-architecture.png
    ├── ansible-ping.png
    ├── nginx-installation.png
    ├── nginx-status.png
    └── nginx-browser.png
```

## Prerequisites

- AWS Account
- Two EC2 instances (Ubuntu and Red Hat)
- Ubuntu control node with Ansible installed
- SSH connectivity to both EC2 instances
- Git and GitHub account

## Implementation Steps

### 1. Configure Ansible Inventory

The inventory file contains the details of the worker servers.

Example:

```ini
[ubuntu]
ubuntu-worker ansible_host=YOUR_UBUNTU_PUBLIC_IP

[redhat]
redhat-worker ansible_host=YOUR_REDHAT_PUBLIC_IP
```

Note: Use your actual IP addresses and SSH configuration in your local inventory file. Never upload private keys or sensitive server details to GitHub.

### 2. Test Server Connectivity

```bash
ansible all -i inventory.ini -m ping
```

This verifies SSH connectivity and Ansible communication with both worker nodes.

### 3. Install Nginx

```bash
ansible-playbook -i inventory.ini nginx-install.yml
```

This playbook automates Nginx installation on the configured servers.

### 4. Configure Nginx Welcome Page

```bash
ansible-playbook -i inventory.ini nginx-default.yml
```

This playbook configures a custom Nginx welcome page.

### 5. Deploy Nginx

```bash
ansible-playbook -i inventory.ini deploy-nginx.yml
```

### 6. Verify Nginx Service

```bash
ansible all -i inventory.ini -m shell -a "systemctl
