# Config Ansible Role Webapp

## Overview

This repository provides a ready-to-use configuration to deploy the **Ansible role `webapp`** quickly without having to recreate all required deployment files.

It contains the necessary Ansible configuration files such as the inventory, playbook, variables, and role requirements.
This setup helps automate and standardize the deployment process.

The role itself is installed dynamically from a Git repository using **Ansible Galaxy**.

---

# Purpose

The goal of this repository is to simplify the deployment of the web application role by providing:

* An inventory file
* A deployment playbook
* Ansible configuration
* Role requirements
* Group variables

Instead of manually recreating these files for each project, users can simply clone this repository and run the deployment.

---

# Repository Structure

```
config-ansible-role-webapp/
│
├── ansible.cfg
├── deploy_webapp.yml
├── hosts.yml
├── requirements.yml
├── group_vars/
│   └── prod.yml
└── README.md
```

### File description

**ansible.cfg**
Contains Ansible configuration such as SSH behavior and privilege escalation settings.

**deploy_webapp.yml**
Main playbook used to deploy the web application using the Ansible role.

**hosts.yml**
Inventory file defining the target hosts where the role will be deployed.

**requirements.yml**
Defines the external Ansible roles that must be installed before running the playbook.

**group_vars/prod.yml**
Variables applied to the `prod` group of hosts.

---

# Prerequisites

Before running the deployment, ensure that the following requirements are met:

* Ansible installed on the control node
* SSH access to the target server
* Docker installed on the target host
* Python installed on the target host

---

# Installation

Clone this repository:

```bash
git clone https://github.com/<your-username>/config-ansible-role-webapp.git
```

Move into the project directory:

```bash
cd config-ansible-role-webapp
```

---

# Install Required Roles

Install the Ansible role defined in `requirements.yml`:

```bash
ansible-galaxy install -r requirements.yml
```

This will download the **webapp role** and install it in:

```
~/.ansible/roles/
```

---

# Inventory Configuration

Edit the `hosts.yml` file and update the target server IP address if necessary.

Example:

```
all:
  vars:
    ansible_user: admin

  children:
    prod:
      hosts:
        client:
          ansible_host: 10.0.22.5
```

---

# Deploy the Application

Run the deployment playbook:

```bash
ansible-playbook -i hosts.yml deploy_webapp.yml
```

The playbook will:

1. Connect to the target server
2. Install the required dependencies
3. Deploy the Docker container
4. Start the Apache web server

---

# Access the Application

After successful deployment, the web application will be accessible at:

```
http://<server-ip>:8080
```

Example:

```
http://10.0.22.5:8080
```

---

# SSH Configuration

Before running the playbook, configure SSH access between the Ansible control node and the target host.

Generate an SSH key:

```bash
ssh-keygen -t rsa
```

Copy the key to the target server:

```bash
ssh-copy-id admin@<server-ip>
```

---

# Author

Ulrich Kouatang

Industrial DevOps Engineer | Automation Engineer | IIoT Engineer

---

