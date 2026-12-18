# 🚀 Automated MERN Stack Deployment using Ansible Roles on RHEL 9

## Overview

The hard part of infrastructure management isn't running commands on a single server—it's ensuring that every server reaches the **same desired state**, every time, without manual intervention or configuration drift.

That's exactly the problem **Ansible** solves.

This project demonstrates a complete **Infrastructure as Code (IaC)** approach for deploying a production-style **MERN Stack application** using **Ansible Roles** on **Red Hat Enterprise Linux 9 (RHEL 9)**.

Instead of relying on manual setup, every component of the application stack is provisioned automatically through reusable, modular, and idempotent Ansible roles.

---

# 🎯 Project Objectives

* Automate complete MERN Stack deployment
* Eliminate manual server configuration
* Build reusable and modular Ansible roles
* Implement production-style deployment practices
* Ensure deployments are repeatable and idempotent

---

# 🏗️ Architecture

```
                Internet
                     │
                     ▼
               Nginx Reverse Proxy
                     │
      ┌──────────────┴──────────────┐
      │                             │
      ▼                             ▼
 React Frontend               Node.js Backend
                                      │
                                      ▼
                                 MongoDB Database
```

---

# ⚙️ Technologies Used

* Ansible
* RHEL 9
* Node.js 20
* MongoDB
* React (Vite)
* Express.js
* PM2
* Nginx
* Firewalld
* SELinux
* Let's Encrypt (Certbot)
* Git & GitHub

---

# 📂 Project Structure

```
mern_deploy_role/

├── inventory/
│   └── inventory.ini
│
├── roles/
│   └── mern_deploy/
│       ├── defaults/
│       ├── handlers/
│       ├── tasks/
│       │   ├── part_a_base_prep.yml
│       │   ├── part_b_backend.yml
│       │   ├── part_c_frontend.yml
│       │   ├── part_d_nginx.yml
│       │   ├── part_e_firewall_selinux.yml
│       │   └── part_g_ssl.yml
│       │
│       ├── templates/
│       ├── vars/
│       └── meta/
│
└── site.yml
```

---

# 🚀 Deployment Workflow

The deployment is divided into logical stages.

### Part A — Base Preparation

* System package updates
* Base package installation
* Node.js installation
* MongoDB repository configuration
* MongoDB installation
* Firewalld configuration

---

### Part B — Backend Deployment

* Clone application repository
* Generate JWT secret
* Configure backend environment
* Install Node dependencies
* Configure PM2
* Start backend service

---

### Part C — Frontend Deployment

* Configure frontend environment
* Install dependencies
* Build React application
* Prepare production assets

---

### Part D — Nginx Configuration

* Install Nginx
* Configure Reverse Proxy
* Serve React frontend
* Configure API routing
* Apply SELinux file contexts

---

### Part E — Security Configuration

* Configure Firewalld
* Open HTTP/HTTPS services
* Configure SELinux booleans
* Enable backend connectivity

---

### Part G — SSL Configuration

* Install Certbot
* Configure Let's Encrypt
* Generate SSL certificate
* Configure HTTPS
* Verify certificate renewal

---

# 💡 Key Features

* Fully automated MERN Stack deployment
* Modular Ansible Role architecture
* Reusable Jinja2 templates
* Dynamic configuration management
* Production-ready Nginx reverse proxy
* PM2 process management
* Automated SSL certificate generation
* Firewalld configuration
* SELinux support
* Idempotent deployments

---

# 📚 What I Learned

This project significantly improved my understanding of real-world Infrastructure Automation.

### Modular Role Design

Instead of writing one large playbook, I organized the automation into reusable roles using:

* defaults/
* handlers/
* templates/
* tasks/
* vars/
* meta/

This makes the project easier to understand, maintain, and extend.

---

### Idempotent Automation

Every task was designed so it could be executed multiple times without producing unwanted changes.

Running the playbook repeatedly converges the server to the same desired state instead of duplicating work or causing failures.

---

### Jinja2 Templates

Configuration files are generated dynamically instead of being hardcoded.

Templates are used for:

* Backend environment variables
* Frontend environment variables
* MongoDB repository configuration
* Nginx Virtual Host configuration

---

### Handlers

Handlers ensure services restart **only when configuration changes**.

This keeps deployments efficient and avoids unnecessary service interruptions.

---

### Block / Rescue / Always

Critical deployment steps use structured error handling.

This allows failures to be handled gracefully while ensuring cleanup and status reporting always occur.

---

### Infrastructure as Code (IaC)

Every server configuration—from package installation to SSL—is described as code.

This makes deployments repeatable, version-controlled, and easy to reproduce.

---

# ▶️ Running the Deployment

```bash
ansible-playbook -i inventory/inventory.ini site.yml
```

---

# 📂 GitHub Repository

https://github.com/Pjoshi1818/ansible-mern-deployment

---

# 📌 Future Improvements

* Docker containerization
* Kubernetes deployment
* Jenkins CI/CD pipeline
* Terraform infrastructure provisioning
* GitHub Actions integration
* Monitoring with Prometheus & Grafana

---

# 👨‍💻 Author

**Pankaj Joshi**

Computer Science Student | RHCSA Certified | MERN Stack Developer | Aspiring DevOps Engineer

- GitHub: [Pjoshi1818](https://github.com/Pjoshi1818)
- LinkedIn: [Pankaj Joshi](https://linkedin.com/in/pankaj-joshi-684335299)

