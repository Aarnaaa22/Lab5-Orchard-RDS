# Lab5-Orchard-RDS
# AWS RDS + Orchard Core CMS Deployment 🚀

## 📌 Objective
To deploy a web application using AWS EC2 and connect it with AWS RDS PostgreSQL database. Also perform CRUD operations using Orchard Core CMS.

---

## 🛠️ Technologies Used
- AWS EC2 (Ubuntu)
- AWS RDS (PostgreSQL)
- Orchard Core CMS (.NET)
- Nginx
- GitHub

---

## ⚙️ Steps Performed

### 1. EC2 Setup
- Created EC2 instance (Ubuntu 24.04)
- Connected using SSH
- Installed .NET SDK

### 2. Orchard Core Setup
- Created Orchard Core project
- Built and published application
- Configured systemd service to run app

### 3. AWS RDS Setup
- Created PostgreSQL RDS instance
- Allowed inbound traffic (port 5432)
- Connected EC2 to RDS

### 4. Database Configuration
- Created database:
  ```sql
  CREATE DATABASE orcharddb;
  Updated connection string in Orchard Core
5. Orchard CMS Setup
Completed setup page
Configured admin user
Connected to PostgreSQL database
6. CRUD Operations
Created Page content
Viewed (Read) content
Updated content
Deleted content
