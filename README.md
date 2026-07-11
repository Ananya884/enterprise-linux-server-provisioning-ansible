# Enterprise Linux Server Provisioning using Ansible

## Project Overview

This project automates Enterprise Linux server provisioning using Ansible roles. It installs required packages, creates users, configures services, deploys a web server, configures the firewall, and schedules automated backups.

## Features

- User and Group Management
- Apache Web Server Installation
- FTP Server Installation
- Service Management
- Firewall Configuration
- Dynamic Website Deployment using Jinja2 Templates
- Automated Website Backup using Cron
- Ansible Roles
- Variables using group_vars
- Ansible Vault
- Handlers

## Technologies

- Linux (Rocky Linux / RHEL)
- Ansible
- Apache (httpd)
- VSFTPD
- Firewalld
- Jinja2 Templates
- Cron

## Project Structure

```
enterprise/
├── ansible.cfg
├── inventory
├── site.yml
├── group_vars/
├── roles/
│   ├── users/
│   ├── packages/
│   ├── services/
│   ├── firewall/
│   ├── apache/
│   └── backup/
```

## Roles

### Users
Creates users and groups.

### Packages
Installs Apache and VSFTPD.

### Services
Starts and enables services.

### Firewall
Allows HTTP service.

### Apache
Deploys a dynamic web page using Jinja2.

### Backup
Creates a backup directory and schedules a daily backup.

## Verification

- Apache service running
- FTP service running
- Firewall configured
- Website accessible
- Backup scheduled
- Dynamic web page displayed

## Author

Ananya M S
