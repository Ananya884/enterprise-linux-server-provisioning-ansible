# Enterprise Linux Server Provisioning using Ansible

## Project Overview

This project automates the provisioning and configuration of an Enterprise Linux server using Ansible. It demonstrates Infrastructure as Code (IaC) principles by configuring a server with Apache, FTP, firewall rules, user management, and automated backups.

## Features

- Create Linux users and groups
- Install Apache HTTP Server
- Install VSFTPD (FTP Server)
- Start and enable required services
- Configure Firewall (HTTP and FTP)
- Deploy a custom web page
- Create backup directory
- Schedule automatic daily website backups using Cron
- Organized using reusable Ansible Roles

## Technologies Used

- Ansible
- Rocky Linux
- Apache HTTP Server
- VSFTPD
- Firewalld
- Cron

## Project Structure

```
enterprise/
├── group_vars/
├── inventory
├── roles/
│   ├── users/
│   ├── packages/
│   ├── services/
│   ├── firewall/
│   ├── apache/
│   └── backup/
├── site.yml
└── README.md
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/Ananya884/enterprise-linux-server-provisioning-ansible.git
```

Go to the project directory:

```bash
cd enterprise-linux-server-provisioning-ansible
```

Run the playbook:

```bash
ansible-playbook -i inventory site.yml
```

## Verification

Verify Apache:

```bash
systemctl status httpd
```

Verify FTP:

```bash
systemctl status vsftpd
```

Verify Firewall:

```bash
firewall-cmd --list-services
```

Verify Backup Cron Job:

```bash
crontab -l
```

## Sample Output

The deployed web page displays:

- Hostname
- IP Address
- Operating System
- Kernel Version
- Provisioned using Ansible

## Skills Demonstrated

- Linux Administration
- Configuration Management
- Infrastructure as Code (IaC)
- Ansible Roles
- Service Management
- Firewall Configuration
- Backup Automation
- Git & GitHub

## Author

**Ananya M S**

GitHub: https://github.com/Ananya884
