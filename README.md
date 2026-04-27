# EpicBook DevOps Deployment on Azure

## 📌 Project Overview

EpicBook is a multi-tier web application deployed on Microsoft Azure using modern DevOps practices.

This project demonstrates end-to-end automation using:

- Terraform for Infrastructure as Code
- Azure DevOps for CI/CD pipeline automation
- Ansible for configuration management
- Nginx as Reverse Proxy
- Node.js + Express.js application hosting
- MySQL database setup
- PM2 process manager for production runtime

---

## 🏗️ Architecture

User Browser  
↓  
Frontend VM (Nginx :80)  
↓ Reverse Proxy  
Backend VM (Node.js EpicBook :8080 via PM2)  
↓  
MySQL Database (bookstore)

---

## 🚀 Technologies Used

| Category | Tools |
|---------|------|
| Cloud | Microsoft Azure |
| IaC | Terraform |
| CI/CD | Azure DevOps |
| Config Mgmt | Ansible |
| Web Server | Nginx |
| Backend | Node.js / Express.js |
| Database | MySQL |
| Process Manager | PM2 |
| OS | Ubuntu Linux |

---

## ☁️ Infrastructure Provisioned with Terraform

- Resource Group
- Virtual Network
- Subnet
- Network Security Group
- Public IP Addresses
- Frontend Virtual Machine
- Backend Virtual Machine
- Azure MySQL Flexible Server

---

## 🔄 CI/CD Pipeline using Azure DevOps

- Azure Repos integration
- Self-hosted agent setup
- Terraform Init / Plan / Apply pipeline
- Automated provisioning workflow

---

## ⚙️ Configuration Management using Ansible

### Frontend Server

- Install Nginx
- Configure Reverse Proxy
- Restart Nginx

### Backend Server

- Install Node.js
- Install MySQL
- Create bookstore database
- Create DB user
- Import schema and seed data
- Clone EpicBook repository
- Install npm dependencies
- Configure application settings
- Deploy app using PM2
- Enable auto-start after reboot

---

## 🌐 Application Access

Frontend URL:
http://<Frontend-Public-IP>
http://52.242.90.145

---

## 📂 Repository Structure

- infra-epicbook → Terraform code
- theepicbook → Ansible playbooks
- epicbook-app → Application source code

---

## 🧠 Key Learnings

- Infrastructure provisioning in Azure
- CI/CD pipeline creation
- Linux server administration
- Reverse proxy architecture
- Configuration management
- Deployment troubleshooting
- Idempotent automation design

---

## 📈 Resume Impact

Designed and deployed a production-style multi-tier application on Azure using Terraform, Azure DevOps, and Ansible with automated CI/CD pipelines and reverse proxy architecture.

---

## 👤 Author

Uma Thota