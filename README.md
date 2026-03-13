Ansible NGINX Installation Playbook
Overview
This repository contains an Ansible playbook that installs and configures NGINX on a target Linux server.

The goal of this project is to demonstrate basic infrastructure automation using Ansible and show how
repeatable server provisioning tasks can be executed reliably across environments.
What This Playbook Does
The playbook performs the following tasks:
• Installs NGINX on the target host
• Ensures the NGINX service is running
• Configures the server for basic web serving

This demonstrates how configuration management tools like Ansible can automate common infrastructure tasks.
Project Structure
.
├── install_nginx.ansible.yml
├── .ansible/
├── .vscode/
└── README.md

install_nginx.ansible.yml
Main playbook responsible for installing and starting NGINX.
Prerequisites
Before running the playbook, ensure the following are installed:

• Ansible
• SSH access to the target host
• Python installed on the target machine

Verify Ansible installation with:
ansible --version
Running the Playbook
Execute the playbook with:

ansible-playbook install_nginx.ansible.yml -i inventory

Example:

ansible-playbook install_nginx.ansible.yml -i hosts
Example Inventory
Example hosts file:

[webservers]
192.168.1.100
Verifying Installation
After the playbook runs successfully:

systemctl status nginx

You should also be able to access the web server in a browser:

http://<server-ip>
What This Demonstrates
• Infrastructure automation using Ansible
• Configuration management fundamentals
• Repeatable server provisioning
• Automated service installation
Making This Portfolio-Worthy
Installing NGINX alone is a basic Ansible exercise. To make this project stronger for a portfolio,
consider expanding it into a small infrastructure deployment system.

Ideas for improvements:

1. Deploy a Node.js or Python application behind NGINX.
2. Configure NGINX as a reverse proxy.
3. Automate firewall configuration.
4. Add environment configuration variables.
5. Deploy multiple hosts using inventory groups.
6. Add roles to structure the playbook professionally.

Example architecture:

Developer
   │
   ▼
Ansible Playbook
   │
 ├ Install NGINX
 ├ Deploy application
 ├ Configure reverse proxy
 ├ Start services
   │
   ▼
Production-ready server

Expanding the project this way demonstrates real-world DevOps and infrastructure automation capability.
Author
Jeff Maddow
Enterprise SaaS Implementation & Solutions Engineering

Portfolio
https://jeffmaddow-ops.github.io

GitHub
https://github.com/jeffmaddow-ops
