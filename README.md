# Assignment-Module-4
# 3-Tier Application Deployment Guide

## Architecture Overview

This project demonstrates a simple 3-tier architecture deployment using:

- Frontend Server (Nginx + SSL)
- Backend Server (Node.js + PM2)
- Database Server (PostgreSQL)

Infrastructure includes:

- VPC
- Public Subnet
- Private Subnet
- Security Groups
- EC2 Instances

---

# Step 1: Create VPC

Create a VPC with:

- Public Subnet
- Private Subnet

---
<img width="1795" height="968" alt="vpc-creation" src="https://github.com/user-attachments/assets/4fef9528-abc0-4a97-ba49-ebd0334485db" />


# Step 2: Create Security Groups
<img width="1795" height="968" alt="app-layer-sg" src="https://github.com/user-attachments/assets/c54b837a-8736-4d91-a372-76b9a5aea400" />
<img width="1795" height="968" alt="db-layer-sg" src="https://github.com/user-attachments/assets/b83449e6-e1b7-4cc1-bec1-67f9ac405d50" />
<img width="1795" height="968" alt="presentation-layer-sg" src="https://github.com/user-attachments/assets/91dea88e-7e34-4f99-b5f4-811918a37323" />

## Web Server Security Group

Allow:

| Type | Port | Source |
|------|------|--------|
| SSH | 22 | 0.0.0.0/0 |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

---

## Backend Server Security Group

Allow:

| Type | Port | Source |
|------|------|--------|
| SSH | 22 | MY_IP |
| Custom TCP | 3000 | Web Server Security Group |

---

## Database Server Security Group

Allow:

| Type | Port | Source |
|------|------|--------|
| SSH | 22 | MY_IP |
| PostgreSQL | 5432 | Backend Server Security Group |

---

# Step 3: Launch EC2 Instances

Launch 3 Ubuntu EC2 instances:

<img width="1795" height="968" alt="ec2-setup" src="https://github.com/user-attachments/assets/1a1f32ee-852f-45db-8c21-692a665484d1" />


| Server | Subnet |
|--------|--------|
| Web Server | Public Subnet |
| Backend Server | Private Subnet |
| Database Server | Private Subnet |

---

# Web Server Setup

## Update Packages

```bash
sudo apt update
```

---

## Install Nginx

```bash
sudo apt install nginx -y
```

---

## Create SSL Directory

```bash
sudo mkdir -p /etc/nginx/ssl
```

---

## Create Self-Signed SSL Certificate

```bash
sudo openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout /etc/nginx/ssl/selfsigned.key \
-out /etc/nginx/ssl/selfsigned.crt
```

---

## Create Frontend Directory

```bash
sudo mkdir -p /var/www/frontend
sudo chmod -R 755 /var/www/frontend
```

---

## Install Node.js and NPM

```bash
sudo apt install nodejs npm -y
```

---

## Clone Project Repository

```bash
git clone https://github.com/sarowar-alam/terraform-3-tier-different-servers.git
```

---

## Build Frontend Project

```bash
cd terraform-3-tier-different-servers/frontend

npm install
npm run build
```

---

## Move Dist Folder

```bash
sudo mv dist /var/www/frontend/
```

---

# Nginx Configuration

## Create Nginx Config File

```bash
sudo nano /etc/nginx/sites-available/app
```

Add the following configuration:

```nginx
server {
    listen 80;
    server_name 13.229.109.34;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/nginx/ssl/selfsigned.crt;
    ssl_certificate_key /etc/nginx/ssl/selfsigned.key;

    # FRONTEND
    root /var/www/frontend/dist;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    # BACKEND API
    location /api/ {
        proxy_pass http://10.0.134.96:3000/api/;

        proxy_http_version 1.1;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Enable Nginx Site

```bash
sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/
```

---

## Test Nginx Configuration

```bash
sudo nginx -t
```

---

## Restart Nginx

```bash
sudo systemctl restart nginx
```

---

## Verify Nginx Status

```bash
sudo systemctl status nginx
```

---

## Check Web Server IP

```bash
hostname -I
```

---

# Backend Server Setup
<img width="1923" height="1078" alt="backend-db-connected" src="https://github.com/user-attachments/assets/2c316905-9ac1-4669-ba23-12f692a63110" />


## Update Packages

```bash
sudo apt update
```

---

## Install Node.js and NPM

```bash
sudo apt install nodejs npm -y
```

---

## Clone Project Repository

```bash
git clone https://github.com/sarowar-alam/terraform-3-tier-different-servers.git
```

---

## Navigate to Backend Directory

```bash
cd terraform-3-tier-different-servers/backend
```

---

## Create Environment File

```bash
sudo nano .env
```

Add:

```env
PORT=3000
DATABASE_URL=postgresql://bmi_user:test@13.212.53.12:5432/bmidb
NODE_ENV=production
FRONTEND_URL=https://13.229.109.34
```

---

## Install Dependencies

```bash
sudo npm install
```

---

## Install PM2

```bash
sudo npm install -g pm2
```

---

## Run Backend Application

```bash
pm2 start npm -- run dev
```

---

## View PM2 Logs

```bash
pm2 logs
```

---

## Save PM2 Process

```bash
pm2 save
```

---

## Enable PM2 Startup

```bash
pm2 startup
```

Run the generated command.

---

## Check Backend Server IP

```bash
hostname -I
```

---

# Database Server Setup
<img width="1923" height="1078" alt="dbsetup" src="https://github.com/user-attachments/assets/161ae0e1-3dfe-4e2a-9621-f3b2155bd31e" />


## Update Packages

```bash
sudo apt update
```

---

## Install PostgreSQL

```bash
sudo apt install postgresql postgresql-contrib -y
```

---

## Clone Project Repository

```bash
git clone https://github.com/sarowar-alam/terraform-3-tier-different-servers.git
```

---

## Run Database Setup Script

```bash
sudo chmod +x ./terraform-3-tier-different-servers/database/setup-database.sh && \
./terraform-3-tier-different-servers/database/setup-database.sh
```

---

# Configure PostgreSQL Remote Access

## Edit PostgreSQL Configuration

```bash
sudo nano /etc/postgresql/*/main/postgresql.conf
```

Find:

```conf
#listen_addresses = 'localhost'
```

Replace with:

```conf
listen_addresses = '*'
```

---

## Configure pg_hba.conf

```bash
sudo nano /etc/postgresql/*/main/pg_hba.conf
```

Add:

```conf
host    all             all             0.0.0.0/0               md5
```

---

## Restart PostgreSQL

```bash
sudo systemctl restart postgresql
```

---

## Verify PostgreSQL Status

```bash
sudo systemctl status postgresql
```

---

## Check Database Server IP

```bash
hostname -I
```

---

# Useful Commands

## PM2 Commands

```bash
pm2 status
pm2 logs
pm2 restart all
pm2 stop all
```

---

## Nginx Commands

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl status nginx
```

---

## PostgreSQL Commands

```bash
sudo systemctl status postgresql
```

---

# Verify Application

## Frontend

Open browser:

```text
https://13.229.109.34
```

---

## Backend API

```bash
curl http://10.0.134.96:3000/api/
```

---

[working app.webm](https://github.com/user-attachments/assets/4d13b653-0772-43b3-b986-e72176cb0c7d)


# Repository

GitHub Repository:

https://github.com/sarowar-alam/terraform-3-tier-different-servers
